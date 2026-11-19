---
icon: lucide/clipboard-list
---

# PA3 — 비동기 flush worker와 Copy-on-Seal

**선행 문서**: [PA3 Setup](setup.md) (개발 환경 준비), [PA2 Phase 2](../pa2-spec/phase2.md) (Step 2-3의 설계)

**제출물**: `pa3.patch` + `NOTES.md` + Step 3-5의 그래프 이미지(3개 이내)

---

## 전체 그림

PA2의 Step 2-3에서 데이터 풀은 교체 없이 채워지다가 임계치(90%)에서 seal되고, **backend 자신이** 그 풀을 디스크에 쓰고 비운 뒤 다음 풀로 넘어갔다. Step 2-4의 측정에서 보았듯이 이 설계에는 분명한 비용이 있다. 풀 하나(2048 프레임 중 1844장)를 한꺼번에 쓰는 동안 그 `INSERT`는 멈춰 있고, 지연 분포의 꼬리가 주기적으로 길게 튄다.

PA3의 목표는 **그 쓰기를 backend에서 떼어 내어 별도의 프로세스에게 맡기는 것**이다.

```text
 PA2 (Step 2-3)
   backend:  할당 직전 확인 → seal → [풀 전체를 디스크에 쓰고 비움] → 다음 풀에서 계속
                               ~~~~~~~~~~~~~~~~~~~~~~~~~~~~ 여기서 멈춤

 PA3
   backend:  할당 직전 확인 → seal → worker를 깨움 → 다음 풀에서 바로 계속
   worker:   깨어남 → sealed 풀을 디스크에 쓰고 비움 → READY로 되돌림 → 다시 잠듦
```

이 한 줄의 변화가 생각보다 많은 것을 바꾼다. PA2 명세는 "backend가 하나뿐이므로 새로운 락이 필요 없다", "어떤 경우에도 기다리지 않는다"라고 했다. 그 전제는 **버퍼 풀을 건드리는 프로세스가 하나**라는 것이었다. 이제 backend와 worker, 두 개의 프로세스가 같은 풀을 건드린다. 그래서 둘이 공유하는 상태를 보호하는 락, 서로를 깨우는 신호, 그리고 "기다리는 쪽"이 생긴다.

| | PA2 (Step 2-3) | PA3 |
|---|---|---|
| 누가 sealed 풀을 쓰고 비우나 | backend. 다음 할당 직전에 자기가 한다 | **flush worker** (background worker 프로세스) |
| seal 뒤 backend는 | 내 pin이 없으면 바로 비우고, 있으면 두고 간다 | worker의 latch를 올리고 바로 다음 풀로 간다 |
| SEALED 풀이 아직 남아 있는데 또 seal해야 하면 | `ERROR` | 그 풀에 내 pin이 없으면 worker가 비우기를 **기다린다**(Condition Variable, CV). 내 pin이 있으면 PA2처럼 `ERROR` |
| SEALED 풀의 페이지에 접근하면 | 그 자리에서 쓴다 | seal 전부터 내가 pin하고 있던 페이지만 그 자리에서 접근한다. 그 외에는 활성 풀로 **복사**해서 접근한다 (Copy-on-Seal, Step 3-4) |
| 공유 상태를 지키는 장치 | 없음 | spinlock `pool_lock`, LWLock `SealedPoolLock`, condition variable `pool_ready_cv`, worker의 latch |
| 기다리는 일 | 어떤 경우에도 없음 | backend는 CV에서 worker를, worker는 pin이 빠지기를 기다린다 |

PA3는 다음 step으로 나누어 진행한다. 각 step은 앞 step 위에 쌓이며, 3-1부터 3-4까지가 코드 작업이다.

| Step | 내용 |
|---|---|
| 3-1 | background worker의 뼈대: 등록하고, 띄우고, 재시작시키기 |
| 3-2 | backend와 worker가 공유할 상태: 제어 구조체의 새 필드, worker의 proc 번호, 관찰 함수 |
| 3-3 | 비동기 flush: 락, condition variable, latch를 써서 worker가 sealed 풀을 쓰고 비운다 |
| 3-4 | Copy-on-Seal: sealed 풀의 페이지는 복사해서 쓴다 |
| 3-5 | 워크로드로 측정하고 PA2와 비교하기 (코드 작성 없음, `NOTES.md`) |

!!! warning "실제 동작 테스트는 Step 3-4까지 끝낸 뒤에 한 번에 한다"
    채점기(로컬, Gradescope)의 항목은 step별로 묶여 있어서 **구현한 step까지는 점수가 나온다.** 각 step의 "테스트" 절도 그 step까지의 구현으로 확인할 수 있게 짜여 있다. 하지만 Step 3-3까지만 구현한 상태에는 [한계](#step33-limit)가 있다. seal 직후 sealed 풀의 페이지를 읽으면 worker가 `ERROR`로 끝나고 재시작한다. 그래서 3-3까지는 테스트가 정한 순서를 벗어나면 오류가 보일 수 있다. 쿼리를 자유롭게 섞어 보거나 워크로드를 돌려 보는 등 **정상 동작 확인은 Step 3-4까지 모두 끝낸 뒤에 한다.**

---

## 가정 { #assumptions }

[PA2의 가정](../pa2-spec/phase1.md#assumptions)은 그대로 유지된다. 거기에 다음을 더한다.

- **backend는 여전히 하나다.** 하지만 PA3에서는 그 backend 외에 **flush worker**가 데이터 버퍼 풀을 건드린다. 즉 "데이터 버퍼 풀을 건드리는 프로세스가 둘 이상"이라는 것이 PA3의 새로운 전제다.
- **flush worker는 하나다.** 둘 이상을 띄우지 않는다.
- **Step 3-3까지는 커서를 쓰지 않는다.** 커서는 한 문장(statement)이 끝난 뒤에도 pin을 쥐고 있다. 3-3까지는 그런 긴 pin이 없다고 가정하고, 3-3까지의 구현이 커서를 견디지 못한다는 것과 3-4가 그것을 어떻게 해결하는지는 [Step 3-4의 커서 실험](#cursor-experiment)에서 직접 확인한다.
- **실험과 채점은 `shared_buffers = 16MB`, `buffer_pools = 3`에서 한다.** 풀마다 2048 프레임, 임계치는 1844다.
- **`SEALED` 풀은 많아야 하나**(PA2와 같음). 이 불변식이 "두 번째 seal은 기다린다"의 근거다.

---

## Step 3-1. Background worker의 뼈대

PostgreSQL에는 postmaster가 띄우고 관리하는 **background worker**라는 프로세스 종류가 있다. autovacuum launcher나 logical replication launcher가 그렇고, 확장 모듈도 자기 worker를 등록할 수 있다. 이 step에서는 아직 아무 일도 하지 않는 worker를 하나 만들어, postmaster가 그것을 띄우고 죽으면 다시 띄우는 것까지만 확인한다.

### 목표

서버가 시작되면 `snudbx flush worker`라는 프로세스가 하나 뜬다. `SIGTERM`으로 죽이면 postmaster가 1초 뒤에 다시 띄운다. default 빌드에는 없다.

* **요구사항**
    - 새 파일 `src/backend/storage/snudbx_buffer/flush_worker.c`(뼈대 제공)의 다음 두 함수를 구현하고, `buf_internals.h`의 `#ifdef SNUDBX` 안에 선언한다.

    ```c
    void FlushWorkerRegister(void);     /* postmaster가 시작할 때 한 번 부른다 */
    void FlushWorkerMain(Datum main_arg);   /* worker 프로세스의 본문 */
    ```

    - worker의 **이름과 종류는 모두 "snudbx flush worker"로 고정**한다(`bgw_name`, `bgw_type`).
    - worker가 `pg_stat_activity`에 **한 행**으로 보여야 한다.
    - worker가 종료되면 postmaster가 **1초 뒤** 다시 띄운다(`bgw_restart_time = 1`). `SIGTERM`은 정상 종료로 처리해야 하며, 서버 전체를 재시작시키면 안 된다.
    - 등록은 `PostmasterMain()`에서 한 번만 한다.

### 구현

worker 자체(`flush_worker.c`)를 먼저 만들고, 서버가 그것을 알게 한다. 선언(`buf_internals.h`)과 빌드 등록(`Makefile`)을 한 뒤, postmaster가 worker를 등록하고(`postmaster.c`) 본문 함수를 찾을 수 있게(`bgworker.c`) 한다. 뒤의 두 파일은 코드를 그대로 제공한다.

#### (TODO) `src/backend/storage/snudbx_buffer/flush_worker.c` — worker 자체

먼저 아래 뼈대를 `src/backend/storage/snudbx_buffer/flush_worker.c`로 저장한다. 이 파일은 `snudbx_buffer/` 안이므로 `#ifdef SNUDBX`가 필요 없다. 저장한 후에는 뼈대의 두 함수를 채운다.

```c
/*-------------------------------------------------------------------------
 *
 * flush_worker.c
 *	  background worker that writes out and empties sealed data pools
 *
 * The flush worker is a static background worker, registered by the
 * postmaster at startup (FlushWorkerRegister) and started once recovery is
 * finished.  It takes the writing and emptying of a SEALED data pool off the
 * backend, which only seals and goes on.
 *
 * IDENTIFICATION
 *	  src/backend/storage/snudbx_buffer/flush_worker.c
 *
 *-------------------------------------------------------------------------
 */
#include "postgres.h"

#include "miscadmin.h"
#include "postmaster/bgworker.h"
#include "postmaster/interrupt.h"
#include "storage/buf_internals.h"
#include "storage/ipc.h"
#include "storage/pmsignal.h"
#include "tcop/tcopprot.h"

/*
 * FlushWorkerRegister -- register the flush worker with the postmaster
 *
 * Called once from PostmasterMain(), before shared_preload_libraries get a
 * chance to take the background worker slots.  The worker needs shared
 * memory and, like the logical replication launcher, a connection to no
 * database at all: that is what makes it appear in pg_stat_activity.  If it
 * exits, the postmaster starts it again after one second.
 */
void
FlushWorkerRegister(void)
{
	/* launcher.c의 ApplyLauncherRegister() 참고 */
}

/*
 * FlushWorkerMain -- entry point of the flush worker
 *
 * For now the worker only wakes up once a second and goes back to sleep; it
 * touches no buffer.
 */
void
FlushWorkerMain(Datum main_arg)
{
	/* launcher.c의 ApplyLauncherMain() 참고 */

    for (;;)
    {

    }
}
```

**`FlushWorkerRegister()`**: `BackgroundWorker` 구조체를 채워 `RegisterBackgroundWorker()`에 넘긴다. 값은 다음과 같이 고정한다.

| 필드 | 값 | 뜻 |
|---|---|---|
| `bgw_flags` | `BGWORKER_SHMEM_ACCESS \| BGWORKER_BACKEND_DATABASE_CONNECTION` | 공유 메모리를 쓰고, 데이터베이스 연결 절차를 거친다 |
| `bgw_start_time` | `BgWorkerStart_RecoveryFinished` | 복구가 끝난 뒤에 띄운다 |
| `bgw_restart_time` | `1` | 종료 1초 뒤 다시 띄운다 |
| `bgw_library_name` | `"postgres"` | 서버 안의 함수 |
| `bgw_function_name` | `"FlushWorkerMain"` | 아래 `bgworker.c`의 `InternalBGWorkers[]`에서 찾는 이름 |
| `bgw_name`, `bgw_type` | `"snudbx flush worker"` | `ps`와 `pg_stat_activity`에 보이는 이름 |
| `bgw_notify_pid` | `0` | 시작·종료를 알릴 backend 없음 |
| `bgw_main_arg` | `(Datum) 0` | 인자 없음 |

문자열 필드는 `snprintf(bgw.bgw_name, BGW_MAXLEN, "...")`처럼 채운다(`bgw_library_name`의 크기는 `MAXPGPATH`). 구조체는 `memset(&bgw, 0, sizeof(bgw))`로 먼저 비운다. `src/backend/replication/logical/launcher.c`의 `ApplyLauncherRegister()`를 참고하면 거의 같은 모양이다.

**`FlushWorkerMain()`**: worker 프로세스가 되어 실행되는 본문이다. 이 step에서는 1초마다 깨어나 아무 일도 하지 않고 다시 잔다. 다음 순서로 만든다.

1. 시그널 처리기를 건다([PA3 Study §01](../pa3-study/01-signals-and-exit.md#what-is-a-signal)의 1절 참고). `SIGHUP` 시그널을 수신한 경우에는 `SignalHandlerForConfigReload`(설정 다시 읽기)를 수행해야 하고, `SIGTERM` 시그널을 수신한 경우에는 `die`(종료)를 실행해야 한다. 그런 다음 `BackgroundWorkerUnblockSignals()`로 시그널을 받기 시작한다.
2. `BackgroundWorkerInitializeConnection(NULL, NULL, 0)`을 부른다. 어느 데이터베이스에도 접속하지 않는 연결이고, 이것이 `pg_stat_activity`에 worker를 등록한다(아래 info).
3. 끝나지 않는 루프를 돈다. 루프마다 `CHECK_FOR_INTERRUPTS()`를 부르고, postmaster가 죽었으면(`!PostmasterIsAlive()`) `proc_exit(1)`로 나가며, 그렇지 않은 경우에는 `pg_usleep(1000000L)`로 1초 잔다. `SIGTERM`은 postmaster가 살아 있을 때 보내 주는 것이고, postmaster가 갑자기 죽으면 아무도 시그널을 보내지 않는다. `pg_usleep()`은 postmaster가 죽어도 깨어나지 않으므로 이 확인을 직접 한다.

!!! info "`die`, `CHECK_FOR_INTERRUPTS()`, 그리고 재시작"
    `die`는 PostgreSQL이 제공하는 `SIGTERM` 시그널 처리기다. 시그널을 받는 즉시 끝내지 않고 "종료 요청이 왔다"는 표시만 해 두고, 프로세스가 `CHECK_FOR_INTERRUPTS()`를 부르는 안전한 지점에서 `FATAL: terminating ... due to administrator command`라는 출력을 내보내며 `proc_exit(1)`을 호출하여 종료된다. 그래서 루프마다 `CHECK_FOR_INTERRUPTS()`가 있어야 한다..

!!! info "`BGWORKER_BACKEND_DATABASE_CONNECTION`을 쓰는 이유"
    `BGWORKER_SHMEM_ACCESS`만으로도 공유 메모리의 버퍼 풀은 볼 수 있다. 그러나 `BackgroundWorkerInitializeConnection()`을 거치지 않으면 backend 상태 배열에 등록되지 않아 `pg_stat_activity`에 나타나지 않고, `pg_stat_io`에 I/O 통계를 보고할 수도 없다. 데이터베이스 이름을 `NULL`로 주면 어느 DB에도 접속하지 않은 채 그 절차만 거친다. logical replication launcher가 같은 방식이다.

#### (TODO) `src/include/storage/buf_internals.h` — 선언

PA2에서 넣은 `FlushAndResetBufferPool()` 선언 아래, 같은 `#ifdef SNUDBX` 블록 안에 위의 두 함수를 선언한다.

#### (TODO) `src/backend/storage/snudbx_buffer/Makefile` — 새 파일 등록

`OBJS`에 `flush_worker.o`를 알파벳 순서 자리에 넣는다.

#### (TODO) `src/backend/postmaster/postmaster.c` — 등록

이 파일은 공용 파일이므로 추가하는 줄은 모두 `#ifdef SNUDBX` 안에 둔다. 두 곳을 고친다. include 목록의 끝(`#include "storage/pg_shmem.h"` 블록 다음)에 헤더를 넣고, `PostmasterMain()`에서 `ApplyLauncherRegister();`를 부르는 줄 바로 아래에 우리 등록 함수를 부른다.

```c
#ifdef SNUDBX
#include "storage/buf_internals.h"
#endif
```

```c
	ApplyLauncherRegister();        /* 원래 있던 줄 */

#ifdef SNUDBX
	/* Register the flush worker, for the same reason. */
	FlushWorkerRegister();
#endif
```

!!! info "왜 여기서 등록하는가"
    `RegisterBackgroundWorker()`는 postmaster 프로세스 안에서, 공유 메모리를 만들기 **전에만** 부를 수 있다. `PostmasterMain()`의 이 자리가 그 구간이고, logical replication launcher가 바로 위에서 같은 일을 한다. 공유 메모리를 초기화하는 함수(`BufferManagerShmemInit()` 등) 안에 두면 처음 켤 때는 되는 것처럼 보인다. 그러나 어떤 프로세스가 crash해서 postmaster가 공유 메모리를 다시 만들 때 등록 함수가 또 불리고, 그때는 정적 등록이 허용되지 않아 오류가 난다(`cannot register background worker ... after shmem init`). 자세한 것은 [PA3 Study §10](../pa3-study/10-registering-a-worker.md)에 있다.

#### (TODO) `src/backend/postmaster/bgworker.c` — 진입점 목록

worker의 본문 함수는 `bgw_library_name`과 `bgw_function_name`으로 찾는다. 확장 모듈의 worker는 공유 라이브러리에서 찾지만, 서버 안에 컴파일된 함수는 라이브러리 이름을 `"postgres"`로 주고 `bgworker.c`의 `InternalBGWorkers[]` 배열에서 찾는다. 이 배열의 마지막 항목(`TablesyncWorkerMain`) 다음에 우리 함수를 넣는다. include도 추가한다.

```c
#ifdef SNUDBX
#include "storage/buf_internals.h"
#endif
```

```c
	{
		"TablesyncWorkerMain", TablesyncWorkerMain
	},                          /* 원래 마지막 항목. 뒤에 쉼표를 붙인다 */
#ifdef SNUDBX
	{
		"FlushWorkerMain", FlushWorkerMain
	},
#endif
```

### 테스트

서버를 다시 빌드·설치하고 재시작한 뒤 본다([Setup 5절](setup.md#rebuild)).

```sql
SELECT pid, backend_type, state FROM pg_stat_activity
 WHERE backend_type = 'snudbx flush worker';
--   pid   |    backend_type     | state
-- --------+---------------------+-------
--  412345 | snudbx flush worker |
```

`state`가 비어 있는 것이 정상이다(쿼리를 실행하는 프로세스가 아니다). `ps`에서도 같은 이름이 보인다.

```bash
ps -o pid,args -C postgres | grep "flush worker"
#  412345 postgres: snudbx flush worker
```

worker를 죽이면 1초 뒤 다른 pid로 다시 뜬다. 서버 로그에는 `FATAL: terminating background worker "snudbx flush worker" due to administrator command`가 찍히고, 다른 프로세스는 영향을 받지 않는다.

```bash
WPID=$(psql -Atd postgres -c "SELECT pid FROM pg_stat_activity WHERE backend_type = 'snudbx flush worker'")
kill -TERM $WPID
sleep 2
psql -Atd postgres -c "SELECT pid FROM pg_stat_activity WHERE backend_type = 'snudbx flush worker'"   # 다른 pid
tail -3 $PGBASE/pgdata/log/postgresql.log
```

`terminating any other active server processes`가 로그에 보이면 worker가 crash로 처리된 것이다. exit code와 시그널 처리기를 확인한다. default 빌드 서버(`pgsql-default`)에는 이 worker가 없어야 한다.

---

## Step 3-2. 공유 상태

이 step에서는 backend와 worker가 함께 쓸 **공유 상태를 만든다.** 제어 구조체에 필드 넷을 더해 초기화하고, worker가 자기 proc 번호를 거기에 적고, 그 값들을 SQL에서 볼 수 있게 한다. 새 필드를 실제로 쓰는 것은 Step 3-3이다. worker는 여전히 아무 일도 하지 않고, sealed 풀을 쓰고 비우는 것은 PA2처럼 backend가 한다. 그래서 이 step이 끝나도 서버의 동작은 PA2와 같아야 한다.

### 목표

* **요구사항**
    - `BufferPoolControl`(`buf_internals.h`)에 아래 네 필드를 **이 이름으로, `active_pool` 앞에** 추가한다. PA2가 고정한 `active_pool`, `sealed_pool`, `generation`, `pools[]`의 이름과 순서는 그대로 둔다.

    ```c
    typedef struct BufferPoolControl
    {
        slock_t             pool_lock;          /* 풀 상태 전환을 보호한다 */
        ConditionVariable   pool_ready_cv;      /* 풀이 READY가 될 때 broadcast */
        LWLock              sealed_pool_lock;   /* SHARED: sealed 풀의 페이지 사용, EXCLUSIVE: 그 풀 비우기 */
        ProcNumber          flush_worker_proc;  /* flush worker. 없으면 INVALID_PROC_NUMBER */
        int                 active_pool;        /* 이하 PA2 그대로 */
        int                 sealed_pool;
        uint64              generation;
        BufferPoolDesc      pools[FLEXIBLE_ARRAY_MEMBER];
    } BufferPoolControl;

    #define SealedPoolLock  (&BufferPoolCtl->sealed_pool_lock)
    ```

    - `sealed_pool_lock`의 tranche 이름은 `SnudbxSealedPool`로 고정한다. 이 락을 기다리는 프로세스가 `pg_stat_activity`의 `wait_event`에 이 이름으로 보인다.
    - worker는 시작할 때 자기 proc 번호를 `flush_worker_proc`에 적고, 종료할 때 `INVALID_PROC_NUMBER`로 되돌린다.
    - `contrib/snudbx`에 관찰 함수 셋을 추가한다. 셋 모두 위 구조체의 **동작에 쓰이는 변수 값을** 보여 준다.

    | SQL 시그니처 | 반환값 |
    |---|---|
    | `snudbx_sealed_pool() → integer` | `sealed_pool`. SEALED 풀의 번호, 없으면 -1 |
    | `snudbx_pool_state(pool_id integer) → text` | `pools[pool_id].state`를 `'READY'`, `'ACTIVE'`, `'SEALED'`로 |
    | `snudbx_flush_worker_pid() → integer` | `flush_worker_proc`가 가리키는 프로세스의 pid. worker가 없으면 NULL |

### 구현

공유 상태를 만들고(구조체, 초기화), worker가 거기에 자기 번호를 적고, 관찰 함수로 그 상태를 본다. 락과 condition variable은 이 step에서는 만들어 두기만 한다. worker가 `flush_worker_proc`를 쓸 때의 `pool_lock`만 여기서 쓴다. 네 필드를 각각 어디에 쓰는지는 [Step 3-3](#why-devices)에서 다룬다.

#### (TODO) `src/include/storage/buf_internals.h` — 구조체와 매크로

위 목표의 구조체대로 네 필드를 추가하고 `SealedPoolLock` 매크로를 넣는다. `ConditionVariable`은 `storage/condition_variable.h`, `slock_t`는 `storage/s_lock.h`, `LWLock`은 `storage/lwlock.h`, `ProcNumber`는 `storage/procnumber.h`에 있다. `buf_internals.h`가 이미 include하는 것도 있으니 컴파일 오류를 보며 필요한 것만 추가한다.

#### (TODO) `src/backend/storage/snudbx_buffer/buf_init.c` — 초기화

`BufferPoolCtl`을 **처음 만들 때**, 즉 PA2에서 `active_pool`, `sealed_pool`, `generation`을 초기화한 자리에서 네 필드도 초기화한다.

```c
    // BufferPoolCtl의 pool_lock을 init
    // BufferPoolCtl의 pool_ready_cv를 init
    // BufferPoolCtl의 sealed_pool_lock을 LWLockNewTrancheId()로 init
    // BufferPoolCtl의 flush_worker_proc을 INVALID_PROC_NUMBER로 설정
```

그 후에 함수 본문 부분에, 공유 메모리에 붙는 모든 프로세스가 지나가는 자리에서 tranche 이름을 등록한다. 이름은 `"SnudbxSealedPool"`로 한다.

```c
    LWLockRegisterTranche(BufferPoolCtl->sealed_pool_lock.tranche, "SnudbxSealedPool");
```

!!! info "LWLock을 `lwlocklist.h`에 추가하지 않는 이유"
    PostgreSQL의 고정 LWLock 목록은 `src/include/storage/lwlocklist.h`에 있고, 거기에 넣으면 `wait_event_names.txt`와의 일치 검사를 통과해야 한다. 그 파일은 패치 허용 경로 밖이다. 대신 확장 모듈이 쓰는 방식, 즉 `LWLockNewTrancheId()`로 번호(tranche)를 하나 받아 공유 메모리의 `LWLock`을 `LWLockInitialize()`하고, 그 번호에 이름을 붙이는 `LWLockRegisterTranche()`를 쓴다. 이름 표는 프로세스마다 따로 있기 때문에 등록은 모든 프로세스에서 해야 한다. 이 이름이 `pg_stat_activity`의 `wait_event`에 보인다.

#### (TODO) `src/backend/storage/snudbx_buffer/flush_worker.c` — proc 번호 회수와 설정

proc 번호 회수: worker가 나갈 때 불릴 콜백 `FlushWorkerOnExit()`를 만든다. `pool_lock`을 잡고 `flush_worker_proc`를 `INVALID_PROC_NUMBER`로 되돌린다. 인자 `(int code, Datum arg)`는 종료 콜백이 따라야 하는 형식이며, `code`는 종료될 때 반환할 값이고, `arg`는 등록할 때 넘긴 값이다. 여기서는 둘 다 쓰지 않는다. 등록은 아래 `FlushWorkerMain()`에서 한다.

```c
static void
FlushWorkerOnExit(int code, Datum arg)
{
    // pool_lock 획득
    // BufferPoolCtl의 flush_worker_proc을 INVALID_PROC_NUMBER로 설정
    // pool_lock 해제
}
```

proc 번호 설정: `BackgroundWorkerInitializeConnection()` 다음에 `before_shmem_exit()`을 호출하여 `FlushWorkerOnExit()`을 종료 시의 콜백으로 등록한다. 그 이후에는 `pool_lock`을 잡고 `flush_worker_proc`를 `MyProcNumber`로 설정해 준다.

```c
void
FlushWorkerMain(Datum main_arg)
{
    ...

    BackgroundWorkerInitializeConnection(NULL, NULL, 0);

    before_shmem_exit(FlushWorkerOnExit, (Datum) 0);
    // pool_lock 획득
    // BufferPoolCtl의 flush_worker_proc을 MyProcNumber로 설정
    // pool_lock 해제

    for (;;)
    {
        ...
    }
}
```

!!! info "나갈 때 왜 되돌리는가"
    `flush_worker_proc`는 `PGPROC` 배열의 인덱스다. worker가 나가면 그 자리는 다음에 접속하는 아무 프로세스에게 재사용된다. 번호를 남겨 두면 3-3에서 만들 `WakeFlushWorker()`가 엉뚱한 backend의 latch를 올리고, `snudbx_flush_worker_pid()`는 그 backend의 pid를 worker라고 보고한다. 자기가 공유 메모리에 올려 둔 자기 정보를 나갈 때 거두는 것은 PostgreSQL 프로세스의 기본 방식이다(`ProcKill` 등이 같은 일을 한다). `before_shmem_exit` 콜백은 `SIGTERM`을 `die`로 받아 `proc_exit()`로 나갈 때 실행된다.

#### (TODO) `contrib/snudbx/` — 관찰 함수 셋

관찰 함수는 이 과제에서 배우려는 내용이 아니므로 코드를 그대로 준다. 아래를 복사해 붙여 넣는다.

**`contrib/snudbx/snudbx--1.0.sql`**: 파일 끝에 추가한다.

```sql
CREATE FUNCTION snudbx_sealed_pool()
RETURNS integer
AS 'MODULE_PATHNAME', 'snudbx_sealed_pool'
LANGUAGE C STRICT;

CREATE FUNCTION snudbx_pool_state(pool_id integer)
RETURNS text
AS 'MODULE_PATHNAME', 'snudbx_pool_state'
LANGUAGE C STRICT;

CREATE FUNCTION snudbx_flush_worker_pid()
RETURNS integer
AS 'MODULE_PATHNAME', 'snudbx_flush_worker_pid'
LANGUAGE C STRICT;
```

**`contrib/snudbx/snudbx.c`**: 세 군데에 추가한다. 먼저 파일 위쪽의 `#include`들 사이에 두 줄을 넣는다.

```c
#include "storage/proc.h"		/* GetPGProcByNumber() */
#include "utils/builtins.h"		/* cstring_to_text() */
```

PA2의 `PG_FUNCTION_INFO_V1(...)` 줄들 아래에 세 줄을 넣는다.

```c
PG_FUNCTION_INFO_V1(snudbx_sealed_pool);
PG_FUNCTION_INFO_V1(snudbx_pool_state);
PG_FUNCTION_INFO_V1(snudbx_flush_worker_pid);
```

파일 끝에 함수들을 넣는다.

```c
/*
 * SEALED인 데이터 풀의 번호. 없으면 -1.
 */
Datum
snudbx_sealed_pool(PG_FUNCTION_ARGS)
{
	PG_RETURN_INT32(BufferPoolCtl->sealed_pool);
}

/*
 * pool_id번 풀의 상태를 글자로: READY, ACTIVE, SEALED.
 */
Datum
snudbx_pool_state(PG_FUNCTION_ARGS)
{
	int			pool_id = PG_GETARG_INT32(0);
	const char *name;

	if (pool_id < 0 || pool_id >= NBufferPools)
		ereport(ERROR,
				(errcode(ERRCODE_INVALID_PARAMETER_VALUE),
				 errmsg("pool_id %d is out of range (0 .. %d)",
						pool_id, NBufferPools - 1)));

	switch (pg_atomic_read_u32(&BufferPoolCtl->pools[pool_id].state))
	{
		case POOLSTATE_READY:
			name = "READY";
			break;
		case POOLSTATE_ACTIVE:
			name = "ACTIVE";
			break;
		case POOLSTATE_SEALED:
			name = "SEALED";
			break;
		default:
			name = "UNKNOWN";
			break;
	}
	PG_RETURN_TEXT_P(cstring_to_text(name));
}

/*
 * flush worker의 pid. worker가 떠 있지 않으면 NULL.
 */
Datum
snudbx_flush_worker_pid(PG_FUNCTION_ARGS)
{
	ProcNumber	procno = BufferPoolCtl->flush_worker_proc;

	if (procno == INVALID_PROC_NUMBER)
		PG_RETURN_NULL();
	PG_RETURN_INT32(GetPGProcByNumber(procno)->pid);
}
```

세 함수는 제어 구조체의 값을 읽기만 한다. `snudbx_flush_worker_pid()`는 worker가 적어 둔 proc 번호로 그 프로세스의 `PGPROC`을 찾아 pid를 읽는다.

확장을 다시 빌드하고 `DROP EXTENSION snudbx; CREATE EXTENSION snudbx;`로 다시 등록한다([Setup 6절](setup.md#extension)).

### 테스트

서버를 막 켠 상태에서 공유 상태의 초기값과 worker의 등록을 본다.

```sql
SELECT snudbx_sealed_pool(), snudbx_pool_state(0), snudbx_pool_state(1), snudbx_pool_state(2);
--  snudbx_sealed_pool | snudbx_pool_state | snudbx_pool_state | snudbx_pool_state
-- --------------------+-------------------+-------------------+-------------------
--                  -1 | ACTIVE            | ACTIVE            | READY

SELECT snudbx_flush_worker_pid() = (SELECT pid FROM pg_stat_activity WHERE backend_type = 'snudbx flush worker');
-- t
```

worker를 죽이면 그 사이에는 NULL이고, 다시 뜨면 새 pid가 보인다.

```bash
kill -TERM $(psql -Atd postgres -c "SELECT snudbx_flush_worker_pid()")
psql -Atd postgres -c "SELECT snudbx_flush_worker_pid() IS NULL"      # t (1초 안에)
sleep 2
psql -Atd postgres -c "SELECT snudbx_flush_worker_pid()"              # 새 pid
```

PA2 Step 2-3의 시나리오가 그대로 통과해야 한다. 이 step에서는 아직 backend가 비우므로 숫자도 PA2와 같다.

```sql
CREATE TABLE t3 (id int, pad text);
INSERT INTO t3 SELECT g, repeat('x', 80) FROM generate_series(1, 50000) g;
SELECT snudbx_active_pool(), snudbx_generation(), snudbx_pool_usage(1, 't3') AS pool1, snudbx_pool_usage(2, 't3') AS pool2;
--  1 | 1 |  715 | 0
INSERT INTO t3 SELECT g, repeat('x', 80) FROM generate_series(50001, 100000) g;
SELECT snudbx_active_pool(), snudbx_generation(), snudbx_pool_usage(1, 't3') AS pool1, snudbx_pool_usage(2, 't3') AS pool2;
--  1 | 1 | 1429 | 0
INSERT INTO t3 SELECT g, repeat('x', 80) FROM generate_series(100001, 150000) g;
SELECT snudbx_active_pool(), snudbx_generation(), snudbx_pool_usage(1, 't3') AS pool1, snudbx_pool_usage(2, 't3') AS pool2;
--  2 | 2 |    0 | 300
SELECT snudbx_pool_state(1), snudbx_sealed_pool();
--  READY | -1
SELECT count(*), sum(id) FROM t3;
--  150000 | 11250075000
DROP TABLE t3;
```

**다시 해 보려면**: 숫자는 서버를 막 켠 상태(활성 풀 1, generation 1)에서 시작해야 같다. `DROP TABLE t3` 뒤 서버를 다시 켜고 처음부터 한다.

---

## Step 3-3. 비동기 flush

이제 sealed 풀을 쓰고 비우는 일을 worker에게 넘긴다. backend는 seal하고 latch를 올린 뒤 바로 다음 풀에서 계속한다. 이 step이 끝나면 `pg_stat_io`에서 backend의 쓰기가 0이 되고, 그 쓰기가 모두 worker 쪽으로 옮겨 간 것을 볼 수 있다. 같은 풀을 두 프로세스가 건드리게 되므로, 3-2에서 만들어 둔 락과 condition variable, latch를 이 step에서 쓴다.

### 목표

* **요구사항**
    - `SealBufferPool()`: `sealed_pool`이 -1이 아닐 때, 그 풀에 **내 pin이 있으면 PA2처럼 `ERROR`**, 없으면 **`pool_ready_cv`에서 풀이 비워지기를 기다린 뒤 다시 확인**한다. 끝에 worker의 latch를 올려 기다리고 있던 worker를 깨운다.
    - `CheckDataPoolSeal()`: seal만 한다. PA2의 "sealed 풀이 있고 내 pin이 0이면 비운다"(1단계)와 "seal 직후 내 pin이 0이면 바로 비운다"(3단계)를 지운다.
    - `FlushBufferPool()`: 프레임마다 **pin이 모두 빠질 때까지 기다린 뒤** 본다. 기다리는 동안 10 ms 간격으로 다시 확인한다.
    - `FlushAndResetBufferPool()`: PA2의 "내 pin이 남아 있으면 `ERROR`"는 지운다(worker는 backend의 pin 수를 볼 수 없고, 프레임 단위 대기가 그 역할을 대신한다). invalidate 루프에서 dirty인 프레임을 만나면 버리지 않고, 헤더 락을 푼 뒤(`UnlockBufHdr()`) `ERROR`를 낸다. 풀을 비운 뒤 `READY`로 되돌리고 `pool_ready_cv`를 broadcast한다.
    - 풀 상태를 읽고 쓰는 곳과 sealed 풀의 페이지를 찾는 곳은 모두 [두 락의 약속](#why-devices)을 지킨다. **락을 어디에서 잡고 어디에서 풀지는 스스로 정한다.**
    - worker 루프: latch에서 잔다. 깨어나면 sealed 풀이 있는 동안 `FlushAndResetBufferPool()`을 부르고, 다시 잔다. 1초 timeout을 둔다.
    - backend는 어떤 경우에도 자기 손으로 풀 전체를 쓰지 않는다. 풀을 쓰는 것은 worker다.

### 두 락의 약속 { #why-devices }

PA2에서는 backend 혼자 풀의 상태를 바꾸고 읽었다. 이제 worker가 "비웠다"고 쓰고 backend가 그것을 읽는다. 두 프로세스가 공유 메모리의 같은 값을 읽고 쓸 때 생기는 문제는 두 가지다.

- 하나는 **순서**다. worker가 `next_free_slot = 0`, `state = READY`, `sealed_pool = -1`을 차례로 쓴다고 해서 backend에게 그 순서로 보이는 것은 아니다. `sealed_pool = -1`만 먼저 보이면 backend는 아직 거의 가득 찬 풀을 "비어 있는 새 풀"로 알고 쓰기 시작한다.
- 다른 하나는 **구간**이다. backend가 sealed 풀의 해시 테이블에서 프레임을 찾은 다음 pin하기까지의 사이에 worker가 그 프레임을 비워 버리면, backend는 사라진 페이지를 pin하게 된다.

이 두 문제를 3-2에서 만들어 둔 락 둘로 막는다. 각 락이 **무엇을 보호하는지**는 아래에 정해 둔다. **어디에서 잡고 어디에서 풀지는 정해 주지 않는다.** 아래 구현 절에는 락에 관한 지시가 없다. 이 약속이 지켜지도록, 필요한 자리를 스스로 찾아 락을 넣는다.

| 락 | 쥐고 있는 동안 보장되는 것 | 쥐어야 하는 때 |
|---|---|---|
| `pool_lock` (spinlock) | 풀 상태가 바뀌는 도중의 모습이 다른 프로세스에 보이지 않는다. 풀 상태는 `BufferPoolControl` 구조체에 정의되어 있으며, `active_pool`, `sealed_pool`, `generation`, 각 풀의 `state`, 풀을 비울 때의 `next_free_slot`이다. `flush_worker_proc`도 이 락이 지킨다 | 이 값들을 **바꿀 때는 항상.** 함께 바뀌어야 하는 값들은 한 번 잡은 동안에 모두 바꾼다. 읽을 때는, 낡은 값을 읽어도 괜찮은지 따져 보고 정한다 |
| `SealedPoolLock` **SHARED** | sealed 풀이 invalidate 되지 않는다. 그 풀의 해시 테이블과 프레임이 그대로 있다 | sealed 풀에서 페이지를 찾기 시작해서, 찾은 프레임을 안전하게 쓸 수 있게 될 때까지. 3-3에서는 pin할 때까지, 3-4에서는 복사가 끝날 때까지다 |
| `SealedPoolLock` **EXCLUSIVE** | 아무도 sealed 풀에서 페이지를 찾고 있지 않다 | sealed 풀의 프레임을 invalidate하기 시작해서, 그 풀의 `state`가 `READY`로 변경될 때까지 |

SHARED는 여럿이 함께 쥘 수 있고, EXCLUSIVE는 혼자만 쥔다. EXCLUSIVE를 쥔 동안에는 SHARED를 잡으려는 쪽이 기다린다.

락을 넣을 때 지켜야 할 규칙은 다음과 같다.

1. **spinlock은 몇 줄만 쥔다.** `pool_lock`을 쥔 채로 다른 함수를 부르거나, `ERROR`를 내거나, 다른 락을 잡거나, 기다리지 않는다([PA3 Study §03](../pa3-study/03-spinlock.md)).
2. **락 없이 확인한 것은 락을 잡은 뒤에 다시 확인한다.** 확인과 획득 사이에 값이 바뀌었을 수 있다.
3. **모든 출구에서 푼다.** 함수를 나가는 길이 여럿이면 길마다 푼다. `ERROR`로 나갈 때 LWLock은 PostgreSQL이 풀어 주지만 spinlock은 풀어 주지 않는다.
4. **깨우는 일은 락을 푼 뒤에 한다.** worker의 latch를 올리는 것과 `pool_ready_cv`의 broadcast가 그렇다.
5. **잡는 순서는 한 방향이다.** `SealedPoolLock`을 쥔 채 buffer mapping 파티션 락, 버퍼 헤더 락, `pool_lock`을 잡을 수는 있지만, 그 반대 순서로는 잡지 않는다([PA3 Study §07](../pa3-study/07-deadlock.md)).

이 약속과 관련된 코드는 `SealBufferPool()`, `FlushAndResetBufferPool()`, `BufferAlloc()`의 sealed 풀 조회, worker의 루프에 있다.

!!! question "락을 넣으면서 답해 볼 것"
    * `SealBufferPool()`이 `sealed_pool`을 읽어 기다릴지 정할 때 락이 필요한가? 이 값을 -1에서 풀 번호로 바꾸는 것은 누구이고, -1로 되돌리는 것은 누구인가?
    * `BufferAlloc()`은 PA2에서 `sealed_pool`이 -1이 아닌 것을 보고 sealed 풀을 찾으러 들어간다. 그 값은 락을 잡은 뒤에도 믿을 수 있는가?
    * worker가 풀을 비우는 일 가운데 어디부터 어디까지가 backend와 겹치면 안 되는가? 디스크에 쓰는 동안은 어떤가?
    * worker가 세 값을 따로따로 바꾸면 backend는 어떤 중간 상태를 볼 수 있는가?

락은 아니지만 두 프로세스가 서로를 깨우는 데 쓰는 장치가 둘 더 있다. 이 둘을 쓰는 자리는 아래 구현 절에 적혀 있다.

| 장치 | 쓰는 곳 | 역할 |
|---|---|---|
| **condition variable** `pool_ready_cv` | backend가 "SEALED 풀이 READY가 되기"를 기다릴 때 | 어떤 조건이 참이 되기를 기다리는 표준 패턴. 조건을 바꾼 쪽이 broadcast로 깨운다 |
| **latch** (worker의 `procLatch`) | backend가 seal 직후 worker를 깨울 때 | 프로세스마다 하나씩 있는 깨우기 신호. 신호를 보낸 쪽은 기다리지 않는다 |

### 구현

backend가 seal하는 쪽(`WakeFlushWorker()`, `SealBufferPool()`, `CheckDataPoolSeal()`), sealed 풀을 쓰고 비우는 함수(`FlushBufferPool()`, `FlushAndResetBufferPool()`), backend가 sealed 풀의 페이지를 찾는 쪽(`BufferAlloc()`), 마지막으로 그 함수들을 부르는 worker의 루프 순서로 간다. 아래 절들은 각 함수가 **무슨 일을 하는지**만 적는다. `pool_lock`과 `SealedPoolLock`은 [두 락의 약속](#why-devices)에 따라 스스로 넣는다.

PA2에서 `FlushBufferPool()`과 `CheckDataPoolSeal()`은 선택 사항이었다. 함수로 따로 두지 않았다면, 같은 일을 하는 자기 코드(dirty 페이지를 쓰는 루프, 할당 직전의 확인)에 아래 내용을 적용한다.

일부만 고친 상태에서는 서버가 올바르게 동작하지 않는다. 예를 들어 `CheckDataPoolSeal()`까지만 고치면 backend는 더 이상 풀을 비우지 않는데 worker도 아직 비우지 않는다. 일곱 군데를 모두 고친 뒤에 빌드하고 테스트한다.

#### (TODO) `src/backend/storage/snudbx_buffer/bufmgr.c` — `WakeFlushWorker()`

worker의 latch를 올리는 static 함수를 만든다. 3-2에서 worker가 적어 둔 `flush_worker_proc`를 읽어, 유효하면 `GetPGProcByNumber()`로 그 프로세스의 `PGPROC`을 찾아 `procLatch`에 `SetLatch()`한다. 유효하지 않으면(worker가 아직 안 떴거나 재시작 중) 아무것도 하지 않는다. `storage/proc.h`가 필요하다.

```c
...

#include "storage/bufmgr.h"
#include "storage/fd.h"
#include "storage/ipc.h"
#include "storage/latch.h" /* 추가 */
#include "storage/lmgr.h"
#include "storage/proc.h"

...

static void ReservePrivateRefCountEntry(void);
static PrivateRefCountEntry *NewPrivateRefCountEntry(Buffer buffer);
static PrivateRefCountEntry *GetPrivateRefCountEntry(Buffer buffer, bool do_move);
static inline int32 GetPrivateRefCount(Buffer buffer);
static void ForgetPrivateRefCountEntry(PrivateRefCountEntry *ref);
static void WakeFlushWorker(void); /* 추가 */

...

static void
WakeFlushWorker(void)
{
	ProcNumber	procno = /* flush_worker_proc */

	if (procno != INVALID_PROC_NUMBER)
		/* SetLatch 호출 */
}
```

#### (TODO) `src/backend/storage/snudbx_buffer/bufmgr.c` — `SealBufferPool()` { #seal-buffer-pool }

PA2에서는 seal도, sealed 풀을 비우는 일도 backend 자신이 했다. 그래서 seal하려는 순간 `sealed_pool`이 -1이 아니라는 것은 "내가 그 풀의 페이지를 아직 pin하고 있어서 비우지 못했다"는 뜻이었고, 곧바로 `ERROR`였다. 이 step부터는 풀을 비우는 것이 worker의 일이다. 그러면 `sealed_pool`이 -1이 아닌 것은 **worker가 그 풀을 아직 다 비우지 못했다**는 뜻일 수도 있고, 그때는 실패할 것이 아니라 worker를 기다리면 된다. 그래서 `SealBufferPool()`의 동작을 다음 동작으로 바꾼다.

1. `sealed_pool`이 -1이면 기다릴 것이 없다. 3으로 간다.
2. `sealed_pool`이 어떤 풀을 가리키면, 그 풀에 **내 pin이 남아 있는지** `PoolPinCount`로 확인한다.
    - 하나라도 남아 있으면 PA2와 같은 `ERROR`(메시지도 PA2 그대로)를 낸다. 기다리지 않는 이유는 아래 박스에 있다.
    - 없으면 `pool_ready_cv`에서 잠들어, worker가 그 풀을 비우고 `sealed_pool`을 -1로 되돌리기를 기다린다. 깨어나면 1부터 다시 확인한다.
3. PA2의 상태 전환(지금 풀은 SEALED, 다음 풀은 ACTIVE, `sealed_pool`, `active_pool`, `generation`)을 한다.
4. `WakeFlushWorker()`로 worker를 깨운다.

구현할 때 알아 둘 것은 다음과 같다.

* **condition variable로 기다리는 법.** `ConditionVariableSleep()`으로 기다리고, 2단계까지 끝나면 `ConditionVariableCancelSleep()`으로 기다림을 끝낸다(`condition_variable.h`의 설명).
* `ConditionVariableSleep()`의 두 번째 인자는 기다리는 동안 `pg_stat_activity`에 보일 wait event다. 우리만의 이벤트를 만들려면 `wait_event_names.txt`를 고쳐야 하므로, 확장 모듈용으로 마련된 `PG_WAIT_EXTENSION`을 쓴다. 기다리는 backend는 `wait_event_type = 'Extension'`으로 보인다.

!!! info "내 pin이 있으면 왜 기다리지 않고 `ERROR`인가"
    worker는 pin이 모두 빠진 프레임만 쓴다(아래의 `FlushBufferPool()`). 내가 sealed 풀에 pin을 쥔 채로 그 풀이 비워지기를 기다리면, worker는 내 pin이 빠지기를 기다리고 나는 worker를 기다리는 교착이 된다. 내 pin은 지금 문장이 끝나야 풀리므로, PA2처럼 문장을 실패시켜 트랜잭션을 끝내는 것이 유일한 출구다. `InvalidateBuffer()`가 자기 pin을 발견하면 기다리지 않고 `ERROR`를 내는 것과 같은 원리이다([PA3 Study §07](../pa3-study/07-deadlock.md)의 4절 "나 자신을 기다리게 된다면 오류를 낸다"). 3-3까지는 커서를 쓰지 않으므로 이 분기가 실행되지 않지만, 3-4에서 커서를 쓰면 실제로 실행된다([Step 3-4의 테스트](#cursor-tests)).

#### (TODO) `src/backend/storage/snudbx_buffer/bufmgr.c` — `CheckDataPoolSeal()`

활성 풀이 `PoolShouldSeal()`이면 `SealBufferPool()`을 부르는 것만 남긴다. sealed 풀을 비우는 코드는 모두 지운다. 비우는 것은 worker의 일이다.

#### (TODO) `src/backend/storage/snudbx_buffer/bufmgr.c` — `FlushBufferPool()`의 pin 대기

PA2에서는 backend가 이 함수를 실행했다. 이제는 flush worker가 실행한다(`FlushAndResetBufferPool()`이 이 함수를 부르고, 그 함수를 worker의 루프가 부른다). worker가 풀을 쓰는 동안에도 backend는 그 풀의 페이지를 pin하고 있을 수 있다.

PA2에서는 `FlushRelationBuffers()`의 루프를 따라, 프레임마다 헤더 락을 잡고 곧바로 유효하고 dirty인지 보았다. 이제는 그 프레임의 **pin이 모두 빠진 것을 확인한 뒤에** 본다. 헤더 락을 잡는 부분을 다음 동작으로 바꾼다.

1. 헤더 락을 잡고 refcount를 본다(`BUF_STATE_GET_REFCOUNT(buf_state)`).
2. 0이면 헤더 락을 쥔 채로 PA2의 나머지 코드(dirty 검사와 쓰기)로 간다.
3. 0이 아니면 헤더 락을 풀고, `WaitLatch()`로 10 ms 기다린 뒤, 1로 돌아간다.

구현할 때 알아 둘 것은 다음과 같다.

* 기다리기 전에 **헤더 락을 먼저 푼다.** 헤더 락은 spinlock이라, 쥔 채로 잠들면 그 프레임의 pin을 풀려는 backend가 멈춘다.
* `WaitLatch()`의 인자는 차례로 다음과 같다.
    - `MyLatch`: 이 프로세스의 latch.
    - `WL_LATCH_SET | WL_TIMEOUT | WL_EXIT_ON_PM_DEATH`: latch가 올라가거나 timeout이 지나면 돌아온다. postmaster가 죽으면 프로세스를 끝낸다.
    - `10L`: timeout. ms 단위이므로 10 ms다.
    - `PG_WAIT_EXTENSION`: 기다리는 동안 `pg_stat_activity`에 보일 wait event. `SealBufferPool()`에서 쓴 것과 같다.
* timeout이 지나면 latch를 내리고(`ResetLatch()`) `CHECK_FOR_INTERRUPTS()`를 불러 확인한 뒤, 다시 돌아와서 refcount를 확인한다.
* `pg_usleep()`이 아니라 `WaitLatch()`인 이유는 종료 요청(`die`는 latch를 올린다)이나 postmaster의 죽음에 바로 깨기 위해서다.

#### (TODO) `src/backend/storage/snudbx_buffer/bufmgr.c` — `FlushAndResetBufferPool()`

PA2에서는 backend가 `CheckDataPoolSeal()`에서 이 함수를 불렀다. 이제는 flush worker가 자기 루프에서 부른다(아래의 worker 루프).

PA2의 구조는 그대로다. 함수의 위에서 아래로 다음과 같다.

1. 맨 앞의 "내 pin이 남아 있으면 `elog(ERROR, ...)`" 검사는 지운다. `PoolPinCount`는 backend가 자기 pin을 센 것이라 worker에게는 의미가 없다. 그 역할은 프레임 단위 대기(위의 `FlushBufferPool()`)가 대신한다.
2. dirty 페이지를 디스크에 쓴다(`FlushBufferPool()`). PA2 그대로다.
3. PA2의 invalidate 루프(`BM_TAG_VALID`인 프레임마다 `InvalidateBuffer()`)는 그대로 둔다. 다만 `InvalidateBuffer()`를 부르기 전에 그 프레임이 dirty인지 본다. dirty라면 `FlushBufferPool()`이 지나간 뒤에 다시 고쳐진 페이지이므로 버리면 안 된다. 헤더 락을 풀고 `ERROR`를 낸다(락을 먼저 푸는 이유는 아래 박스). **오류 메시지는 프레임 번호와 풀 번호를 넣어 `buffer N is still dirty after flushing pool P`로 한다.** 이 문서의 뒤쪽 실험들이 서버 로그에서 `still dirty`를 찾는다.
4. 풀을 빈 풀로 되돌린다. 이 풀의 `next_free_slot`은 0으로, 상태는 `READY`로, `sealed_pool`은 -1로 한다.
5. `pool_ready_cv`를 broadcast해서, `SealBufferPool()`에서 기다리던 backend를 깨운다.

!!! warning "헤더 락을 쥔 채 `ERROR`를 내면 안 된다"
    `LockBufHdr()`는 버퍼 헤더의 상태 워드에 있는 비트 하나를 spinlock으로 쓴다. 이 락을 쥔 채 `ERROR`가 나면 아무도 그것을 풀어 주지 않는다. 다음에 그 프레임을 `LockBufHdr()`하는 프로세스가 영원히 돌다가 `PANIC: stuck spinlock`으로 서버 전체를 재시작시킨다. `UnlockBufHdr()` 한 줄을 먼저 두면 `ERROR`는 LWLock을 모두 풀고 worker만 끝낸다. postmaster가 1초 뒤 다시 띄운 worker는 아직 SEALED인 풀을 처음부터 다시 쓴다. 데이터는 잃지 않는다.

#### (TODO) `src/backend/storage/snudbx_buffer/bufmgr.c` — `BufferAlloc()`의 sealed 풀 조회

PA2에서 넣은 "활성 풀에 없으면 sealed 풀의 해시 테이블을 본다" 부분은 이제 worker와 겹칠 수 있다. backend가 sealed 풀에서 프레임을 찾은 뒤 pin하기 전에 worker가 그 풀을 비우면, backend는 사라진 페이지를 pin하게 된다. 이 구간을 [두 락의 약속](#why-devices)대로 보호한다. 이 절에서 고칠 것은 그것뿐이다.

#### (TODO) `src/backend/storage/snudbx_buffer/flush_worker.c` — 루프

우선 필요한 헤더들을 먼저 include한다.

```c
#include "postgres.h"

#include "miscadmin.h"
#include "postmaster/bgworker.h"
#include "postmaster/interrupt.h"
#include "storage/buf_internals.h"
#include "storage/ipc.h"
#include "storage/latch.h" /* pmsignal.h에서 latch.h로 변경 */
#include "tcop/tcopprot.h"
#include "utils/guc.h" /* 추가 */
#include "utils/resowner.h" /* 추가 */
```

루프에 들어가기 전에 `CreateAuxProcessResourceOwner()`를 한 줄 더한다(`utils/resowner.h`). 버퍼를 pin하려면 resource owner가 있어야 하고, 이것이 있으면 `ERROR`로 나갈 때 쥐고 있던 pin도 함께 풀린다.

```c
	BackgroundWorkerInitializeConnection(NULL, NULL, 0);

	CreateAuxProcessResourceOwner(); /* 추가 */

	before_shmem_exit(FlushWorkerOnExit, (Datum) 0);
```

루프에서는 3-1의 `PostmasterIsAlive()`를 확인하고 `pg_usleep()`으로 잠들었던 부분을 `WaitLatch()`로 교체한다. 자세히는, 루프는 다음 네 가지를 이 순서로 되풀이한다.

1. `CHECK_FOR_INTERRUPTS()`를 부른다.
2. sealed 풀이 있는 동안 그 풀을 비운다. `sealed_pool`을 읽어, -1이 아니면 그 풀에 `FlushAndResetBufferPool()`을 부르고, 이어서 `pgstat_report_stat(true)`를 부른 뒤, `sealed_pool`을 다시 읽는다. -1이면 3으로 간다.
3. `WaitLatch()`로 자고, 반환값을 `int` 변수 `rc`에 받는다.
4. 깨어난 뒤의 처리를 하고 1로 돌아간다. 이 부분은 아래 코드를 그대로 넣는다.

```c
    for (;;)
    {
        /* 1. CHECK_FOR_INTERRUPTS()를 부른다. */
        int rc;
        CHECK_FOR_INTERRUPTS();

        /* 2. sealed 풀이 있는 동안 그 풀을 비운다. */
        /* TODO */

        /* 3. WaitLatch()로 자고, 반환값을 rc에 받는다. (PostmasterIsAlive(), pg_usleep() 제거) */
        rc = WaitLatch(/* TODO */);

        /* 4. 깨어난 뒤의 처리를 하고 1로 돌아간다. */
		if (rc & WL_LATCH_SET)
		{
			ResetLatch(MyLatch);
			CHECK_FOR_INTERRUPTS();
		}

		if (ConfigReloadPending)
		{
			ConfigReloadPending = false;
			ProcessConfigFile(PGC_SIGHUP);
		}
    }
```

구현할 때 알아 둘 것은 다음과 같다.

* `pgstat_report_stat(true)`는 worker가 쌓아 둔 I/O 통계를 넘기는 호출이다. 이것이 없으면 `pg_stat_io`에 worker의 쓰기가 보이지 않는다.
* `WaitLatch()`의 인자는 `FlushBufferPool()`에서 쓴 것과 같고, timeout만 `1000L`(1초)이다. 반환값은 왜 깨어났는지를 알려 준다. latch가 올라와서 깬 것이면 `WL_LATCH_SET`이 들어 있다.
* 4단계의 첫 `if`는 latch가 올라와서 깬 경우에 latch를 내린다. 둘째 `if`는 설정을 다시 읽는다. 3-1에서 건 `SignalHandlerForConfigReload`는 `SIGHUP`이 오면 `ConfigReloadPending` 표시와 latch만 올리고, 설정 파일을 실제로 다시 읽는 것은 루프의 일이다. `ApplyLauncherMain()`의 루프가 같은 모양이다.

`storage/latch.h`와 `utils/guc.h`가 필요하고, `PostmasterIsAlive()`와 `pmsignal.h`는 더 이상 쓰지 않는다(`WL_EXIT_ON_PM_DEATH`가 postmaster의 죽음을 처리한다).

!!! info "`ResetLatch` → 확인 → `WaitLatch`의 순서"
    latch는 "올라갔다/내려갔다" 두 상태만 있는 신호다. `SetLatch()`가 와도 이미 올라가 있으면 아무 변화가 없다. 그래서 **먼저 내리고, 그 다음 상태를 확인하고, 그 다음 기다린다**. 위 루프에서는 깨어난 직후에 내리고(4단계), 돌아가서 확인하고(2단계), 그 다음 기다린다(3단계). 확인과 기다림 사이에 `SetLatch()`가 오면 latch가 올라가 있어 `WaitLatch()`가 바로 돌아온다. 순서를 바꾸면(확인 → 내림 → 기다림) 확인과 내림 사이에 온 신호가 사라져 1초 timeout까지 기다리게 된다. 1초 timeout은 그래도 놓친 신호가 있을 때를 위한 보험이다.

### 테스트

이 절의 테스트와 실험은 모두 `ERROR` 없이, worker의 재시작 없이 지나가야 한다. 3-3까지만 구현했을 때 worker가 `ERROR`로 끝나는 경우는 그 뒤에 따로 본다([이 step의 한계](#step33-limit)).

150k행을 넣으면 1번 풀이 seal되고, backend는 바로 2번 풀로 넘어가 나머지를 넣는다. worker는 그 사이에 1번 풀을 쓴다. 다 비워질 때까지 기다린 뒤 보려면 다음 블록을 쓴다. `snudbx_*` 함수는 카탈로그만 읽으므로 데이터 풀에 영향을 주지 않는다.

```sql
CREATE TABLE t3 (id int, pad text);
SELECT pg_stat_reset_shared('io');
INSERT INTO t3 SELECT g, repeat('x', 80) FROM generate_series(1, 150000) g;

DO $$ BEGIN FOR i IN 1..600 LOOP EXIT WHEN snudbx_sealed_pool() = -1; PERFORM pg_sleep(0.01); END LOOP; END $$;

SELECT snudbx_active_pool(), snudbx_generation(), snudbx_sealed_pool(),
       snudbx_pool_state(1), snudbx_pool_state(2),
       snudbx_pool_usage(1, 't3') AS pool1, snudbx_pool_usage(2, 't3') AS pool2;
--  2 | 2 | -1 | READY | ACTIVE | 0 | 299
```

2번 풀에 300이 아니라 **299**가 들어 있다. PA2에서는 seal 직후 backend가 1번 풀을 비웠으므로 `INSERT`가 다음에 쓴 페이지(seal 전까지 쓰던 마지막 페이지)를 디스크에서 다시 읽어 2번 풀에 넣었다. 지금은 1번 풀이 아직 SEALED인 채 남아 있어서 그 페이지를 1번 풀에서 찾아 제자리에서 썼다. 비동기 flush의 효과가 숫자로 드러나는 지점이다.

누가 디스크에 썼는지 본다.

```sql
SELECT backend_type, writes FROM pg_stat_io
 WHERE object = 'relation' AND context = 'normal' AND writes > 0;
--     backend_type    | writes
-- -------------------+--------
--  background worker |   1844
```

`client backend` 행이 없다(쓰기 0). PA2에서 같은 것을 했다면 1844가 `client backend`에 있었을 것이다. worker 행이 보이지 않으면 `pgstat_report_stat(true)`를 빠뜨린 것이다.

worker가 실제로 디스크에 썼는지는 테이블의 파일에서 직접 본다. 서버는 그대로 둔 채, [PA1](../pa1/06-reading-a-page-by-hand.md)에서처럼 `pg_relation_filepath()`로 파일을 찾아 `hexdump`로 첫 페이지의 마지막 80바이트를 찍는다.

```bash
F=$PGBASE/pgdata/$(psql -Atd postgres -c "SELECT pg_relation_filepath('t3')")
hexdump -C -s $((8192 - 80)) -n 80 $F
# 00001fb0  78 78 78 78 78 78 78 78  78 78 78 78 78 78 78 78  |xxxxxxxxxxxxxxxx|
# *
# 00001ff0  78 78 78 78 78 78 78 78  78 78 78 78 78 00 00 00  |xxxxxxxxxxxxx...|
# 00002000
psql -d postgres -c "DROP TABLE t3"
```

페이지의 끝에는 그 페이지에 처음 넣은 행이 있고, 그 행의 `x`들이 보인다(`*`는 앞 줄과 같은 내용이 반복된다는 뜻이다). 이 테이블은 방금 만들어 행을 넣은 것이므로, 이 페이지가 한 번도 디스크에 쓰이지 않았다면 파일의 이 자리는 0뿐이다. 내용이 보인다는 것은 첫 페이지가 flush되었다는 뜻이고, 그 쓰기가 worker의 것임은 위의 `pg_stat_io`가 보여 준다.

**다시 해 보려면**: 위 숫자들은 서버를 막 켠 상태(활성 풀 1, generation 1)에서 시작해야 같다. `DROP TABLE t3` 뒤 서버를 다시 켜고 처음부터 한다.

#### 실험: worker를 멈춰 놓고 보기

worker를 잠시 멈추면(`SIGSTOP`) seal된 풀이 비워지지 않고 SEALED로 남는다. 이것을 이용해 이 step에서 바뀐 두 가지를 차례로 본다. 풀이 비어 있는 상태에서 시작하도록 **서버를 먼저 재시작한다.** 풀이 이미 차 있으면 첫 실험에서 seal이 두 번 필요해질 수 있고, 그러면 `INSERT`가 멈춘 worker를 기다리며 끝나지 않는다(둘째 실험이 일부러 만드는 상황이다).

**첫째, backend는 seal만 하고 계속 간다.** worker를 멈춘 채 150k행을 넣는다. PA2에서는 backend가 1번 풀을 직접 쓰고 비운 다음에야 나머지 행을 넣었다. 이제는 worker가 멈춰 있어도 `INSERT`가 끝난다. 1번 풀은 아무도 쓰지 않은 채 SEALED로 남아 있고, worker를 다시 살리면(`SIGCONT`) 그때 비워진다.

```bash
pg_ctl -D $PGBASE/pgdata -l $PGBASE/pgdata/log/postgresql.log restart
WPID=$(psql -Atd postgres -c "SELECT snudbx_flush_worker_pid()")
psql -Atd postgres -c "SELECT snudbx_sealed_pool()"          # -1 일 때만 멈춘다
kill -STOP $WPID
psql -d postgres -c "CREATE TABLE t3 (id int, pad text)" \
                 -c "INSERT INTO t3 SELECT g, repeat('x', 80) FROM generate_series(1, 150000) g"
sleep 1
psql -d postgres -c "SELECT snudbx_sealed_pool(), snudbx_pool_state(1), snudbx_pool_usage(1, 't3'), snudbx_pool_usage(2, 't3')"
#  1 | SEALED | 1844 | 299        ← INSERT는 끝났고, 1번 풀은 쓰이지 않은 채 남아 있다
kill -CONT $WPID
sleep 1
psql -d postgres -c "SELECT snudbx_sealed_pool(), snudbx_pool_state(1), snudbx_pool_usage(1, 't3')"
#  -1 | READY | 0                 ← worker가 깨어나 비웠다
```

**둘째, sealed 풀이 남아 있는데 활성 풀이 또 차면 backend는 기다린다.** worker를 다시 멈추고 300k행을 더 넣는다. 먼저 2번 풀(지금 299)이 차서 seal된다. sealed 풀이 없었으므로 여기서는 기다리지 않고, backend는 비어 있는 1번 풀로 넘어간다. 1번 풀까지 차면 seal을 한 번 더 해야 하는데, worker가 멈춰 있어 2번 풀이 아직 SEALED다. PA2에서는 이 자리가 `ERROR`였고, 이제는 `SealBufferPool()`이 `pool_ready_cv`에서 **기다린다**. `INSERT`를 백그라운드로 돌려 놓고 그 상태를 본 다음 worker를 살린다.

```bash
kill -STOP $WPID
psql -d postgres -c "INSERT INTO t3 SELECT g, repeat('x', 80) FROM generate_series(150001, 450000) g" &  # background로 실행
sleep 3
psql -d postgres -c "SELECT snudbx_sealed_pool(), snudbx_active_pool(), snudbx_pool_usage(1, 't3'), snudbx_pool_usage(2, 't3')"
#  2 | 1 | 1844 | 1844            ← 2번 풀은 SEALED인 채이고, 활성인 1번 풀도 찼다
psql -d postgres -c "SELECT wait_event_type, state FROM pg_stat_activity WHERE query LIKE 'INSERT INTO t3%'"
#  Extension | active             ← INSERT는 끝나지 않고 기다리는 중이다
kill -CONT $WPID
wait                              # INSERT 0 300000이 끝나기를 기다림: worker가 2번 풀을 비우자 이어서 끝난다
psql -d postgres -c "DROP TABLE t3"
```

!!! warning "`kill -STOP`은 worker가 쉬고 있을 때만, 그리고 꼭 `kill -CONT`"
    worker가 풀을 비우는 중(`SealedPoolLock` EXCLUSIVE를 쥔 중)에 멈추면 backend가 SHARED를 기다리며 멈춘다. `snudbx_sealed_pool() = -1`일 때만 멈춘다. 그리고 멈춘 채로 `pg_ctl stop`을 하면 종료가 끝나지 않으므로, 실험이 끝나면 반드시 `kill -CONT`한다.

### 이 step의 한계 { #step33-limit }

worker가 데이터 풀을 flush할 때 프레임 X의 pin이 0인 것을 보고 지나간 뒤, backend가 X를 다시 pin하고 dirty로 만들 수 있을까? 가능하다. sealed 풀의 페이지를 backend가 **제자리에서** 쓰기 때문이다. 쓰기 경로(`INSERT`가 sealed 풀의 페이지를 다시 건드리는 일)는 이 과제의 워크로드에서 거의 생기지 않지만, **읽기 경로**에서 생긴다. seal 직후 그 테이블을 `SELECT`하면 PostgreSQL이 읽은 행에 hint bit를 세우고(`MarkBufferDirtyHint`), 이것이 worker가 이미 지나간 프레임을 다시 dirty로 만든다([PA3 Study §11](../pa3-study/11-two-facts-for-copy-on-seal.md)의 1절). 그러면 worker는 invalidate 단계에서 그 프레임을 만나 `FlushAndResetBufferPool()`의 `ERROR`로 끝나고, 1초 뒤 재시작해서 다시 쓴다. 로그에는 `ERROR: buffer N is still dirty after flushing pool P`와 재시작이 남지만 데이터는 정상이다.

직접 본다. 150k행을 넣고, 1번 풀이 비워진 뒤에 행을 센다.

```bash
pg_ctl -D $PGBASE/pgdata -l $PGBASE/pgdata/log/postgresql.log restart
WPID=$(psql -Atd postgres -c "SELECT snudbx_flush_worker_pid()")
grep -c "still dirty" $PGBASE/pgdata/log/postgresql.log                # 지금까지의 수
psql -d postgres -c "CREATE TABLE t3 (id int, pad text)" \
                 -c "INSERT INTO t3 SELECT g, repeat('x', 80) FROM generate_series(1, 150000) g"
sleep 1
psql -Atd postgres -c "SELECT snudbx_sealed_pool(), snudbx_pool_usage(2, 't3')"
#  -1|299        ← 1번 풀은 비워졌고, 테이블의 마지막 299페이지가 2번 풀에 있다
F=$PGBASE/pgdata/$(psql -Atd postgres -c "SELECT pg_relation_filepath('t3')")
tail -c 80 $F | hexdump -C             # 파일의 마지막 80바이트, 즉 마지막 페이지의 끝
#  00000000  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
#  *
#  00000050      ← 0뿐이다. 마지막 페이지는 2번 풀에만 있고 아직 한 번도 쓰이지 않았다
psql -Atd postgres -c "SELECT count(*) FROM t3"
#  150000
sleep 3
grep -c "still dirty" $PGBASE/pgdata/log/postgresql.log                # 1 늘었다
grep "still dirty" $PGBASE/pgdata/log/postgresql.log | tail -1
#  ... ERROR:  buffer 4096 is still dirty after flushing pool 2      (2번 풀의 첫 프레임)
psql -Atd postgres -c "SELECT snudbx_flush_worker_pid() = $WPID, snudbx_sealed_pool()"
#  f|-1          ← worker는 ERROR로 끝나 새로 떴고(pid가 다르다), 새 worker가 2번 풀을 다시 써서 비웠다
tail -c 80 $F | hexdump -C
#  00000000  78 78 78 78 78 78 78 78  78 78 78 78 78 78 78 78  |xxxxxxxxxxxxxxxx|
#  *
#  00000040  78 78 78 78 78 78 78 78  78 78 78 78 78 00 00 00  |xxxxxxxxxxxxx...|
#  00000050      ← 내용이 있다. 2번 풀의 페이지도 디스크에 쓰였다
psql -d postgres -c "DROP TABLE t3"
```

읽기만 했는데 seal도 `ERROR`도 생겼다. `count(*)`는 테이블을 앞에서부터 읽어 활성 풀(2번)에 올리고, 그 페이지들로 2번 풀이 차서 seal된다. worker가 그 풀을 앞 프레임부터 쓰는 동안, 스캔은 테이블의 끝에 이르러 2번 풀에 있던 마지막 299페이지를 만난다. 이제는 sealed 풀의 페이지이므로 제자리에서 읽고, worker가 방금 쓰고 지나간 프레임에 hint bit를 적는다.

worker가 `ERROR`로 끝나도 잃는 것은 없다. dirty인 프레임을 버리지 않고 멈췄고, 새로 뜬 worker가 그 풀을 다시 썼기 때문이다. 마지막 `hexdump`가 그것을 보여 준다. `count(*)` 전에는 0뿐이던 마지막 페이지에 이제 내용이 있다.

이것이 **Step 3-3까지만 구현한 상태의 한계**이고, Step 3-4의 Copy-on-Seal이 없애는 것이다(복사하면 원본은 다시 dirty가 되지 않는다). 3-4를 구현한 뒤 같은 것을 다시 해 본다([Step 3-4의 테스트](#limit-gone)).

---

## Step 3-4. Copy-on-Seal

3-3에서 본 한계의 원인은 backend가 **sealed 풀의 페이지를 제자리에서** 쓰는 것이다. worker가 이미 지나간 프레임에 pin과 dirty가 다시 생기면, worker는 그 프레임을 다시 봐야 하고(3-3은 보지 않고 `ERROR`를 낸다), 지나간 자리에 pin이 오래 남으면 backend와 worker가 서로를 기다리는 교착도 생긴다(아래의 커서 실험). 이 step에서는 그 접근 자체를 없앤다. **sealed 풀에서 페이지를 찾으면 활성 풀로 복사해서 쓴다.** 원본은 그대로 두고 worker가 풀 전체와 함께 치운다.

### 시작하기 전에: 커서 실험 { #cursor-experiment }

3-4를 구현하기 **전에**, 3-3까지 구현한 빌드로 다음 실험을 해 본다. 커서는 문장이 끝난 뒤에도 pin을 쥐고 있으므로, sealed 풀의 프레임을 제자리에서 쓰는 3-3에서는 **worker가 이미 지나간 프레임에 긴 pin**을 만들 수 있다. 그 결과를 직접 본다.

터미널 둘을 쓴다. 풀이 비어 있는 상태에서 시작하도록 서버를 재시작한다.

```bash
# 터미널 2 (bash)
pg_ctl -D $PGBASE/pgdata -l $PGBASE/pgdata/log/postgresql.log restart
WPID=$(psql -Atd postgres -c "SELECT snudbx_flush_worker_pid()")
```

```sql
-- 터미널 1 (psql -d postgres)
CREATE TABLE tc (id int, pad text);
INSERT INTO tc SELECT g, repeat('x', 80) FROM generate_series(1, 100000) g;
SELECT count(*) FROM tc;                     -- seal 전에 hint bit를 세워 둔다 (아래 설명)
```

```bash
# 터미널 2
kill -STOP $WPID
```

```sql
-- 터미널 1
INSERT INTO tc SELECT g, repeat('x', 80) FROM generate_series(100001, 150000) g;
SELECT snudbx_sealed_pool(), snudbx_pool_state(1);
--  1 | SEALED
BEGIN;
DECLARE c1 CURSOR FOR SELECT id FROM tc WHERE ctid >= '(1700,1)';
FETCH 1 FROM c1;                             -- (가) 1번 풀 뒤쪽의 페이지를 pin
```

```bash
# 터미널 2
kill -CONT $WPID
```

```sql
-- 터미널 1
SELECT snudbx_sealed_pool();
--  1                                        ← worker는 (가)의 프레임 앞에서 pin이 빠지기를 기다린다
DECLARE c2 CURSOR FOR SELECT id FROM tc;
FETCH 1 FROM c2;                             -- (나) worker가 이미 지나간 앞쪽 페이지를 pin
CLOSE c1;                                    -- (가)의 pin을 놓는다
SELECT pg_sleep(1);                          -- worker가 나머지를 쓰고 invalidate를 시작할 때까지 기다린다
SELECT snudbx_sealed_pool();
--  1
SELECT count(*) FROM tc;                     -- 돌아오지 않는다
```

마지막 `SELECT`는 끝나지 않는다. `Ctrl-C`도 듣지 않는다. 터미널 2에서 두 프로세스를 보면 다음과 같다.

```bash
psql -d postgres -c "SELECT backend_type, wait_event_type, wait_event, state FROM pg_stat_activity
                     WHERE backend_type IN ('client backend', 'snudbx flush worker') AND pid <> pg_backend_pid()"
#     backend_type     | wait_event_type |    wait_event    | state
#  client backend      | LWLock          | SnudbxSealedPool | active
#  snudbx flush worker |                 |                  |
ps -o pid,stat,pcpu,args -p $WPID
#  ... R  95.5 postgres: snudbx flush worker        ← 기다리는 것이 아니라 돌고 있다
```

교착이다.

1. worker는 (나)의 프레임을 pin이 0일 때 지나갔다. 그 뒤에 c2가 그 프레임을 제자리에서 pin했다.
2. (가)의 pin이 빠지자 worker는 invalidate를 하기 위해 `SealedPoolLock`을 EXCLUSIVE로 잡았다. 그리고 invalidate 루프에서 (나)의 프레임을 만났다. `InvalidateBuffer()`는 pin이 빠질 때까지 재시도를 반복한다.
3. backend의 `count(*)`는 sealed 풀을 찾아보려고 `SealedPoolLock`을 SHARED로 기다린다.

worker는 락을 쥔 채 pin을 기다리고, backend는 pin을 쥔 채 락을 기다린다([PA3 Study §07](../pa3-study/07-deadlock.md)의 5절). LWLock 대기는 교착 탐지기가 보지 않고 `Ctrl-C`도 듣지 않으므로, 빠져나오려면 서버를 즉시 종료해야 한다.

```bash
# 터미널 2
pg_ctl -D $PGBASE/pgdata stop -m immediate
pg_ctl -D $PGBASE/pgdata -l $PGBASE/pgdata/log/postgresql.log start
psql -d postgres -c "DROP TABLE tc"
```

맨 앞의 `count(*)`를 빼고 하면 교착 대신 [3-3의 한계](#step33-limit)에서 본 `still dirty` `ERROR`가 난다. (나)의 `FETCH`가 그 페이지에 hint bit를 세우기 때문이다. 겉모습은 달라도 원인은 같다. **worker가 이미 지나간 프레임을 backend가 제자리에서 다시 쓴 것**이다. 3-4를 구현한 뒤 같은 실험을 하면 마지막 `SELECT`가 끝난다([테스트](#cursor-tests)).

### 생각: sealed 풀은 worker의 것, backend는 복사본을 쓴다 { #cos-idea }

worker가 지나간 프레임을 backend가 건드리지 못하게 락으로 막을 수도 있다. 그러나 그러면 backend가 worker를 기다리게 되고, 쓰는 일을 backend에서 떼어 낸 보람이 없다. 그래서 반대로 한다. **sealed 풀의 프레임은 worker의 것으로 두고, backend는 복사본을 쓴다.**

| 질문 | Copy-on-Seal의 답 |
|---|---|
| 언제 복사하는가 | backend가 필요한 페이지를 활성 풀에서 찾지 못하고 **sealed 풀에서 찾았을 때** |
| 복사한 뒤 누가 어느 쪽을 보는가 | backend는 **활성 풀의 복사본**을 쓴다. 페이지를 찾을 때 활성 풀을 먼저 보므로, 그 뒤로는 복사본이 먼저 찾힌다. worker는 원본을 본다 |
| 원본은 언제 사라지는가 | worker가 sealed 풀 전체를 비울 때. 다른 프레임들과 함께 invalidate된다 |

```text
   seal 직후               backend가 P를 읽거나 고치려 한다            worker가 풀을 비운 뒤
   ─────────              ──────────────────────────────        ───────────────────
   SEALED   [ P Q R S ]    SEALED   [ P  Q R S ]   ← 원본         READY    [ . . . . ]
   ACTIVE   [ . . . . ]    ACTIVE   [ P' . . . ]   ← 복사본       ACTIVE   [ P' . . . ]
                                      │
                           이후의 접근은 활성 풀에서 P'를 찾는다
```

**읽기도 복사한다.** 이유는 둘이다.

* 버퍼 풀은 호출한 쪽이 읽으려는지 쓰려는지 모른다. `ReadBuffer()`에는 그런 인자가 없고, 복사할지는 프레임을 내주는 시점에 정해야 한다.
* PostgreSQL에서는 읽기도 페이지를 dirty로 만든다. 제자리에서 읽으면 hint bit가 원본에 적혀, worker가 지나간 프레임이 다시 dirty가 된다([PA3 Study §11](../pa3-study/11-two-facts-for-copy-on-seal.md)의 1절).

**같은 페이지가 두 프레임에 있게 된다.** 복사한 순간부터 worker가 풀을 비울 때까지다. backend는 항상 활성 풀을 먼저 찾으므로 진짜는 복사본이고, 원본은 더 이상 바뀌지 않는다. 다만 두 프레임이 모두 dirty라면 둘 다 디스크에 쓰이고 나중에 쓰인 쪽이 남는다. 이 문제는 아래의 [먼저 쓰고 복사한다는 규칙](#rule-a)이 막는다.

### 목표

* **요구사항**
    - `BufferAlloc()`에서 활성 풀에 없고 sealed 풀에 있는 페이지는 다음 규칙으로 처리한다. 아래에서 **S**는 sealed 풀에서 찾은 그 페이지의 프레임(원본)이고, **D**는 활성 풀에 새로 만드는 복사본 프레임이다. 복사가 끝날 때까지가 `SealedPoolLock` SHARED로 보호해야 하는 구간이다([두 락의 약속](#why-devices)).

    | S(sealed 풀에서 찾은 원본 프레임)의 상태 | 하는 일 |
    |---|---|
    | 이 호출 전부터 **내가 이미 pin하고 있던** 페이지 | PA2처럼 그 자리에서 쓴다 (복사하면 한 페이지가 둘로 갈라진다) |
    | 유효(`BM_VALID`)하고 내 pin이 없음 | **복사**한다. 활성 풀의 새 프레임 D에 내용을 옮기고, D를 pin된 hit로 돌려준다 |
    | 유효하지 않음(seal 전에 읽기가 실패해 태그만 남음), 내 pin 없음 | S의 pin을 풀고 **miss처럼** 디스크에서 활성 풀로 읽는다. S는 worker가 치운다 |

    - "내 pin"은 pin을 꽂은 **뒤에** 자신이 이 프레임에 꽂은 pin이 기존에 있었는지(`GetPrivateRefCount(S) > 1`) 확인하여 판정한다. 공유 refcount는 worker나 checkpointer의 pin이 섞여 있어 쓸 수 없다.
    - **원본이 dirty인 채로 복사하지 않는다.** 복사 전에 원본이 dirty면 먼저 디스크에 쓴다(`FlushBuffer`). 그런 다음 복사하고, 복사본은 **clean**인 채로 둔다([이유](#rule-a)).
    - 복사본의 태그는 내용을 다 옮긴 **뒤에** 해시 테이블에 넣고 `BM_VALID`로 공개한다. 내용이 없는 복사본을 누구도 찾을 수 없어야 한다.
    - 읽기도 복사한다. `ReadBuffer` 시점에는 읽을지 쓸지 알 수 없다.
    - `FlushBufferPool()`, `FlushAndResetBufferPool()`, worker 루프는 **바꾸지 않는다.** 3-3의 dirty `ERROR`는 안전장치로 남는다(이 step 뒤에는 나지 않는다).

!!! info "이미 pin한 페이지는 왜 복사하지 않는가"
    복사하면 한 backend가 같은 페이지의 프레임 둘을 동시에 쓰게 된다. 그 페이지를 훑던 스캔이나 커서는 원본을 가리키고 있는데, 같은 backend의 다른 코드는 복사본을 받는다. 한쪽의 변경이 다른 쪽에 보이지 않는다. 그대로 써도 worker와 얽히지 않는 것은 그 pin이 **seal 전부터** 있었기 때문이다. worker는 pin된 프레임 앞에서 기다리므로, 이 프레임은 worker가 아직 지나가지 않은 프레임이다.

!!! info "왜 이제 worker는 프레임을 다시 보지 않아도 되는가"
    3-4 뒤에 backend가 sealed 풀의 프레임을 건드리는 길은 둘뿐이다. seal 전부터 pin하고 있던 프레임을 제자리에서 쓰는 것과, 복사하는 동안의 순간적인 pin이다. 앞의 것은 worker가 pin이 빠지기를 **기다린** 뒤 지나가므로 지나간 프레임에는 생기지 않는다. 뒤의 것은 원본을 바꾸지 않고 곧 pin을 푼다. 그래서 worker가 지나간 프레임에는 긴 pin도 dirty도 다시 생기지 않고, 3-3의 worker 코드가 그대로 맞다. 유효하지 않은 프레임을 제자리에서 다시 읽지 않는 것도 이 때문이다.

### 규칙: 먼저 쓰고, 복사한다 { #rule-a }

복사하기 전에 원본부터 쓰는 것(아래 `CopyOnSeal()`의 1단계)은 다음 규칙에서 나온다.

> **원본이 dirty면, 복사하기 전에 원본을 디스크에 쓴다.**
> 그런 다음 복사하고, 복사본은 clean인 채로 둔다.

원본이 dirty인 채로 복사한 뒤 복사본을 고치면, 같은 페이지의 dirty 프레임이 둘이 된다. 원본에는 옛 내용이, 복사본에는 새 내용이 있다. dirty 프레임은 언젠가 디스크에 쓰이고, 둘은 디스크의 같은 자리에 쓰이므로 **나중에 쓰인 쪽이 남는다.** 옛 내용이 나중에 쓰이면 갱신이 사라진다. 프레임을 디스크에 쓰는 프로세스는 worker만이 아니어서(checkpointer도 쓴다), 어느 쪽이 나중에 쓰일지는 보장할 수 없다([PA3 Study §11](../pa3-study/11-two-facts-for-copy-on-seal.md)의 2절).

규칙을 지키면 복사가 끝난 순간 원본, 복사본, 디스크가 모두 같은 내용이다. 그 뒤 backend가 고치는 것은 복사본뿐이고, 원본은 다시 찾히지 않으므로 다시 dirty가 되지 않는다. 그래서 다음이 항상 성립한다.

> 한 페이지의 프레임은 둘일 수 있지만, **dirty인 프레임은 많아야 하나**다.

비용은 디스크 쓰기 한 번이고, worker가 먼저 쓰고 지나간 원본이면 그것도 없다.

### 구현

#### (TODO) `src/backend/storage/snudbx_buffer/bufmgr.c` — `BufferAlloc()`

3-3에서 수정한 sealed 풀 조회 블록 안의 "찾았으면 pin하고 돌려준다" 부분을 위 표대로 바꾼다. 순서가 중요하다.

1. sealed 풀에서 찾은 프레임 S를 pin하고, sealed 풀의 파티션 락을 푼다. `PinBuffer()`의 반환값은 S가 유효한지를 알려 준다.
2. pin한 **뒤에** S에 대한 내 pin 수를 본다(`GetPrivateRefCount()`). 1보다 크면 이 호출 전부터 내가 pin하고 있던 페이지다. 1의 "유효한지"를 `*foundPtr`에 담아 S를 그대로 돌려준다.
3. 내 pin이 방금 것 하나뿐이고 S가 유효하면 복사한다. `CopyOnSeal()`로 복사본 D를 받고, S의 pin을 풀고, `*foundPtr`을 참으로 해서 D를 돌려준다.
4. 내 pin이 하나뿐인데 S가 유효하지 않으면 S의 pin만 푼다. 그다음은 sealed 풀에서 찾지 못했을 때와 같이 아래의 miss 경로(희생 프레임을 받아 읽기)로 간다.

`CopyOnSeal()`은 활성 풀의 태그 해시(`newHash`)와 파티션 락(`newPartitionLock`)을 인자로 받는다. 둘은 이 함수 앞부분에서 이미 계산되어 있다. 파일 위쪽의 static 함수 선언 목록에 `CopyOnSeal()`을 추가한다.

```c
/* CopyOnSeal() 선언 추가 */
static BufferDesc *CopyOnSeal(int pool_id, BufferDesc *src, BufferTag *tag,
							  uint32 hash, LWLock *partitionLock,
							  char relpersistence, ForkNumber forkNum,
							  BufferAccessStrategy strategy,
							  IOContext io_context);
static void FindAndDropRelationBuffers(RelFileLocator rlocator,
									   ForkNumber forkNum,
									   BlockNumber nForkBlock,
									   BlockNumber firstDelBlock);
```

#### (TODO) `src/backend/storage/snudbx_buffer/bufmgr.c` — `CopyOnSeal()`

PostgreSQL에는 페이지를 통째로 복사하는 코드가 이미 있다(`bufmgr.c`의 `RelationCopyStorageUsingBuffer()`). 원본을 pin하고 content 락을 SHARED로 잡은 채 8 KB를 `memcpy()`한다. Copy-on-Seal도 복사하는 순간에는 같은 일을 한다. 다른 점은 복사본을 dirty로 표시하지 않는다는 것이다([이유](#rule-a)).

복사 함수의 이름은 `CopyOnSeal()`로 한다(static). S는 호출자가 pin했고 `SealedPoolLock` SHARED를 쥐고 있으므로, 복사하는 동안 S의 내용은 바뀌지 않고 S가 속한 풀도 비워지지 않는다.

`CopyOnSeal()`은 원본 프레임 S와, 그 페이지의 태그, ACTIVE 풀에서의 해시 값과 파티션 락을 받아 다음 순서로 일한다.

1. **원본이 dirty면 먼저 쓴다.** S의 상태를 헤더 락 아래에서 읽는다. dirty면 S를 디스크에 쓴다. 쓰는 방법은 `FlushBufferPool()`에서와 같다. S의 content 락을 SHARED로 잡고 `FlushBuffer()`를 부른 뒤 푼다. S는 이미 pin되어 있다.
2. **ACTIVE 풀에서 새 프레임 D를 받는다.** `BufferAlloc()`이 miss일 때 프레임을 받는 함수(`GetVictimBuffer()`)를 그대로 쓴다. pin된, 태그 없는 프레임이 온다. 데이터 풀이므로 `next_free_slot` 자리의 프레임이다.
3. **내용을 옮긴다.** S의 content 락을 SHARED로 잡은 채, S의 페이지 8 KB를 D의 페이지로 `memcpy()`한다. 프레임의 페이지 주소는 `BufHdrGetBlock()`으로 얻는다.
4. **다 옮긴 뒤에 D를 공개한다.** ACTIVE 풀의 파티션 락을 EXCLUSIVE로 잡고, ACTIVE 풀의 해시 테이블에 태그를 넣는다(`BufTableInsert()`). 이미 들어 있다는 답이 오면 있을 수 없는 일이므로 `ERROR`를 낸다. 이어서 D의 헤더 락 아래에서 D에 태그를 적고, 상태에 태그 유효(`BM_TAG_VALID`), 내용 유효(`BM_VALID`), usage count 1(`BUF_USAGECOUNT_ONE`)을 표시한다. `relpersistence`가 PERMANENT이거나 init 포크의 페이지면 `BM_PERMANENT`도 표시한다. dirty 표시는 하지 않는다. 끝으로 파티션 락을 푼다.
5. **D를 돌려준다.** S의 pin을 푸는 것은 호출한 쪽(`BufferAlloc()`)의 일이다.

`BufferAlloc()`의 끝부분, 희생 프레임을 받아 태그를 붙이는 코드가 4단계와 거의 같은 일을 하므로 참고한다. 3단계의 content 락은 형식적인 것이다. 아무도 S를 바꾸지 않고, worker나 checkpointer가 S를 쓰는 중이라도 그것은 읽기여서 충돌하지 않는다.

들어갈 때 호출 조건 둘, 즉 `SealedPoolLock`을 SHARED로 쥐고 있다는 것과 S에 대한 내 pin이 하나뿐이라는 것을 `Assert`로 확인해 두면 조건이 어긋났을 때 바로 드러난다. 3단계에서 내용을 옮긴 직후에 원본이 dirty가 아니라는 것도 `Assert`로 확인해 두면 먼저 쓰고 복사한다는 규칙을 어겼을 때 알 수 있다.

!!! info "seal을 일으킨 `INSERT` 자체가 복사를 한 번 한다"
    테이블을 늘리는 `INSERT`는 마지막으로 쓰던 페이지에 행을 채워 넣는다. 그 페이지가 seal 직전 1번 풀의 마지막 페이지였다면, seal 뒤의 다음 행은 그 페이지를 sealed 풀에서 찾아 **복사**해 간다. 그래서 seal 한 번에 복사 한 번, 그리고 원본이 dirty였으므로 backend의 쓰기 한 번(`pg_stat_io`의 `client backend writes = 1`)이 생긴다. 정상 동작이며, 3-3의 299가 3-4에서 300으로 돌아오는 이유다(복사본이 2번 풀에 한 장 더 있다).

### 테스트

#### 복사가 일어나는지

worker를 멈춰 두면 sealed 풀이 그대로 남아, 복사를 하나씩 셀 수 있다. 복사는 ACTIVE 풀의 `pool_usage`가 1 늘고 sealed 풀은 그대로인 것으로, 원본의 선행 쓰기는 `pg_stat_io`의 `client backend writes`가 1 느는 것으로 보인다. backend는 자기 I/O 통계를 바로 넘기지 않으므로, 같은 세션에서 곧바로 보려면 `pg_stat_force_next_flush()`를 먼저 부른다. 아래 숫자는 서버를 막 켠 상태에서 시작해야 같다.

```bash
pg_ctl -D $PGBASE/pgdata -l $PGBASE/pgdata/log/postgresql.log restart
WPID=$(psql -Atd postgres -c "SELECT snudbx_flush_worker_pid()")
psql -d postgres -c "CREATE TABLE t4 (id int PRIMARY KEY, pad text)" -c "SELECT pg_stat_reset_shared('io')"
kill -STOP $WPID
psql -d postgres -c "INSERT INTO t4 SELECT g, repeat('x', 80) FROM generate_series(1, 150000) g"
```

```sql
SELECT snudbx_sealed_pool(), snudbx_pool_state(1), snudbx_pool_usage(1, 't4') AS pool1, snudbx_pool_usage(2, 't4') AS pool2,
       (SELECT sum(writes) FROM pg_stat_io WHERE backend_type = 'client backend' AND object = 'relation' AND context = 'normal') AS backend_writes;
--  1 | SEALED | 1844 | 300 | 1          ← 300 = 299 + seal 직후 복사된 마지막 페이지, 그 원본을 한 번 씀

UPDATE t4 SET pad = 'y' WHERE id = 10000;              -- 1번 풀의 페이지를 고친다
SELECT pg_stat_force_next_flush();                     -- 이 세션의 I/O 통계를 다음 문장 전에 넘긴다
SELECT snudbx_pool_usage(1, 't4') AS pool1, snudbx_pool_usage(2, 't4') AS pool2,
       (SELECT sum(writes) FROM pg_stat_io WHERE backend_type = 'client backend' AND object = 'relation' AND context = 'normal') AS backend_writes;
--  1844 | 301 | 2                       ← 복사 1 (2번 풀 +1), 원본은 dirty였으므로 먼저 썼다 (+1)

SELECT pad FROM t4 WHERE id = 10000;                   -- y: 읽는 것은 복사본이다
UPDATE t4 SET pad = 'z' WHERE id = 10000;              -- 이번엔 활성 풀에서 바로 찾는다
SELECT pg_stat_force_next_flush();
SELECT snudbx_pool_usage(2, 't4'),
       (SELECT sum(writes) FROM pg_stat_io WHERE backend_type = 'client backend' AND object = 'relation' AND context = 'normal');
--  301 | 2                              ← 변화 없음

SELECT length(pad) FROM t4 WHERE id = 20000;           -- 다른 sealed 페이지를 읽기만 한다
SELECT pg_stat_force_next_flush();
SELECT snudbx_pool_usage(2, 't4'),
       (SELECT sum(writes) FROM pg_stat_io WHERE backend_type = 'client backend' AND object = 'relation' AND context = 'normal');
--  302 | 3                              ← 읽기도 복사한다 (원본이 dirty였으므로 +1 쓰기)
```

```bash
kill -CONT $WPID
sleep 1
psql -d postgres -c "SELECT snudbx_sealed_pool(), snudbx_pool_state(1), snudbx_pool_usage(1, 't4')"   # -1 | READY | 0
psql -d postgres -c "SELECT (SELECT pad FROM t4 WHERE id = 10000), count(*), sum(id) FROM t4"    # z | 150000 | 11250075000
psql -d postgres -c "DROP TABLE t4"
```

#### 3-3의 한계가 사라졌는지 { #limit-gone }

[3-3의 한계](#step33-limit)에서 한 것을 처음부터 끝까지 그대로 다시 한다. 달라지는 것은 다음 세 줄이고, 나머지 출력은 같다.

```bash
psql -Atd postgres -c "SELECT snudbx_sealed_pool(), snudbx_pool_usage(2, 't3')"
#  -1|300        ← 299 + seal 직후 복사된 마지막 페이지
grep -c "still dirty" $PGBASE/pgdata/log/postgresql.log                # 늘지 않았다 (tail -1에 보이는 것은 3-3 때의 줄이다)
psql -Atd postgres -c "SELECT snudbx_flush_worker_pid() = $WPID, snudbx_sealed_pool()"
#  t|-1          ← worker는 그대로다
```

`count(*)`는 이번에도 2번 풀을 seal시키고 그 풀에 있던 페이지를 만난다. 하지만 제자리에서 읽지 않고 활성 풀로 복사해 가므로 hint bit는 복사본에 적힌다. worker가 지나간 원본은 다시 dirty가 되지 않고, worker는 `ERROR` 없이 풀을 비운다.

#### 커서 { #cursor-tests }

[커서 실험](#cursor-experiment)을 같은 순서로 다시 한다. 이번에는 끝까지 간다. 터미널 둘을 쓰고, 서버를 재시작한 뒤에 시작한다.

```bash
# 터미널 2 (bash)
pg_ctl -D $PGBASE/pgdata -l $PGBASE/pgdata/log/postgresql.log restart
WPID=$(psql -Atd postgres -c "SELECT snudbx_flush_worker_pid()")
```

```sql
-- 터미널 1 (psql -d postgres)
CREATE TABLE tc (id int, pad text);
INSERT INTO tc SELECT g, repeat('x', 80) FROM generate_series(1, 100000) g;
SELECT count(*) FROM tc;
--  100000
```

```bash
# 터미널 2
kill -STOP $WPID
```

```sql
-- 터미널 1
INSERT INTO tc SELECT g, repeat('x', 80) FROM generate_series(100001, 150000) g;
SELECT snudbx_sealed_pool(), snudbx_pool_state(1);
--  1 | SEALED
BEGIN;
DECLARE c1 CURSOR FOR SELECT id FROM tc WHERE ctid >= '(1700,1)';
FETCH 1 FROM c1;                             -- (가) 이번에는 1번 풀의 페이지를 복사해 와서 복사본을 pin한다
```

```bash
# 터미널 2
kill -CONT $WPID
```

```sql
-- 터미널 1
SELECT snudbx_sealed_pool();
--  -1                                       ← (가)가 pin한 것은 복사본이라, worker는 기다리지 않고 1번 풀을 비웠다
DECLARE c2 CURSOR FOR SELECT id FROM tc;
FETCH 1 FROM c2;
CLOSE c1;
SELECT pg_sleep(1);
SELECT snudbx_sealed_pool();
--  -1
SELECT count(*) FROM tc;
--  150000                                   ← 이번에는 돌아온다
COMMIT;
DROP TABLE tc;
```

seal 뒤에 연 커서는 sealed 풀에서 페이지를 찾으면 복사본을 pin한다. 그래서 worker가 지나간 프레임에 새 pin이 생기지 않는다. 남은 경우는 **seal 전부터** 커서가 pin하고 있던 페이지다. 이 페이지는 worker가 아직 지나가지 않은 프레임이므로, worker는 거기서 pin이 빠지기를 기다린다(3-3의 `FlushBufferPool()`). 그 페이지를 고치면 제자리에서 고쳐진다(목표의 표 첫 줄). 이 상태에서 seal이 한 번 더 필요해지면 [3-3의 `ERROR`](#seal-buffer-pool)가 난다. 서버를 재시작한 뒤 한 세션에서 해 본다.

```sql
CREATE TABLE td (id int, pad text);
INSERT INTO td SELECT g, repeat('x', 80) FROM generate_series(1, 50000) g;
BEGIN;
DECLARE c CURSOR FOR SELECT id FROM td;
FETCH 1 FROM c;                              -- 1번 풀(아직 활성)의 페이지를 pin
INSERT INTO td SELECT g, repeat('x', 80) FROM generate_series(50001, 150000) g;   -- 1번 풀 seal
SELECT pg_sleep(1);
SELECT snudbx_sealed_pool(), snudbx_pool_state(1);        --  1 | SEALED: worker가 c의 pin을 기다린다
UPDATE td SET pad = 'c' WHERE ctid = '(0,1)';             -- c가 pin한 페이지: 제자리에서 고친다
CLOSE c;
SELECT pg_sleep(0.5);
SELECT snudbx_sealed_pool(), snudbx_pool_state(1), snudbx_pool_usage(1);   --  -1 | READY | 0
COMMIT;

BEGIN;
DECLARE c CURSOR FOR SELECT id FROM td;
FETCH 1 FROM c;
INSERT INTO td SELECT g, repeat('x', 80) FROM generate_series(1, 400000) g;
-- ERROR:  all data buffer pools are in use      (문구는 PA2에서 자기가 정한 것이 나온다)
ROLLBACK;
SELECT pg_sleep(0.5);
SELECT snudbx_sealed_pool();                                        --  -1
SELECT (SELECT pad FROM td WHERE id = 1), count(*) FROM td;         --  c | 150000
DROP TABLE td;
```

두 번째 트랜잭션에서는 c가 pin한 풀이 seal되어 `SEALED`로 남는다. 그 상태에서 다음 풀까지 임계치를 넘기면, 기다릴 수 없으므로(worker는 c의 pin을 기다린다) 문장이 실패한다. `ROLLBACK`으로 pin이 풀리면 worker가 그 풀을 비운다. 그동안 worker의 pid는 바뀌지 않아야 한다.

#### hot update 워크로드

Step 3-5의 `hot_workload`(아래)를 돌리면 append와 hot 행의 `UPDATE`가 섞인다. 3-4가 맞게 구현되었다면 실행 중 worker가 한 번도 재시작하지 않고(pid가 그대로, 로그에 `still dirty` 없음), `hot updates kept`의 두 수가 같다(워밍업 50개를 포함해 3050).

```bash
WPID=$(psql -Atd postgres -c "SELECT snudbx_flush_worker_pid()")
~/2026-2-data-engineering/pa3/workloads/hot_workload -n 3000
# ...
# hot updates kept: 3050 / 3050
psql -Atd postgres -c "SELECT snudbx_flush_worker_pid() = $WPID"     # t
grep -c "still dirty" $PGBASE/pgdata/log/postgresql.log             # 3-4 이후로는 늘지 않는다
```

---

## Step 3-5. 워크로드로 측정하고 비교하기

Step 3-4까지의 구현을 PA2와 같은 워크로드로 측정해 PA2에서 얻은 결과와 비교한다. 코드는 작성하지 않는다. 결과와 분석은 `NOTES.md`에 쓴다.

PA3는 PA2의 소스 트리를 그 자리에서 고치므로 PA2 서버는 다시 띄우지 않는다. PA2의 결과로는 PA2 Step 2-4에서 같은 설정으로 만든 `pa2/workloads/latency_snudbx.csv`(`append_workload`)를 쓴다. 지웠다면 PA2 그래프와 `NOTES.md`에 적어 둔 숫자를 쓴다.

### 워크로드

코스 레포의 `pa3/workloads/`에 실행 파일 둘이 있다. `append_workload`는 PA2 Step 2-4에서 쓴 것과 같은 프로그램으로, 테이블 하나에 행을 덧붙이기만 한다. `hot_workload`는 새로 제공하는 것으로, 행을 덧붙이면서 **자주 고쳐지는 행(hot 행) 몇 개를 계속 고친다.** 로그를 쌓으면서 카운터 몇 개를 갱신하는 상황을 흉내 낸다.

| 항목 | `append_workload` (PA2와 같은 것) | `hot_workload` (새로 제공) |
|---|---|---|
| 트랜잭션 | `INSERT` 하나(행 200개)가 트랜잭션 하나다. 1만 개를 하나씩 차례로 실행한다 | `INSERT` 하나(행 200개)와, hot 행 100개 중 하나를 골라 고치는 `UPDATE` 하나가 트랜잭션 하나다. 1만 개를 하나씩 차례로 실행한다(개수는 `-n`으로 바꾼다) |
| 테이블 | 시작할 때 만들고, 끝나면 지운다. 실행 중에는 읽지 않는다 | 행을 덧붙이는 테이블과 hot 행 100개가 든 테이블, 둘이다. 시작할 때 만들고, 끝나면 지운다 |
| 측정 | 트랜잭션마다 보내고 결과를 받기까지의 시간(지연)을 잰다. 시작 전에 50개를 측정 없이 먼저 돌린다 | 왼쪽과 같다. 끝나면 `UPDATE`가 하나도 사라지지 않았는지도 확인해 `hot updates kept: N / N`으로 알려 준다(측정 없이 돌린 50개를 포함한 수다) |
| 접속 | 지금 떠 있는 서버(`PGHOST`, `PGPORT`를 따른다)의 `postgres` 데이터베이스. 다른 데이터베이스는 `-d`로 준다 | 왼쪽과 같다 |
| 출력 | `latency_<빌드>.csv`. PA3 서버에서도 PA2 때처럼 `latency_snudbx.csv`가 되므로, PA2의 파일과 섞이지 않게 **`-o`로 이름을 준다** | `latency_hot_<빌드>.csv`. PA3 서버에서는 `latency_hot_pa3.csv`가 된다. 다른 이름은 `-o`로 준다 |
| 시간과 공간 | 한 번에 10초 정도 걸린다. 실행 중 `pgdata`가 1GB 가까이 커질 수 있다 | 왼쪽과 같다 |

실행 파일만 제공하고 소스는 공개하지 않는다. 실행 중에 `Ctrl-C`로 멈추면 그때까지의 결과를 저장하고 테이블을 지운 뒤 끝난다.

`append_workload`의 결과는 PA2의 결과와 비교한다. `hot_workload`는 PA2에 없던 워크로드라 비교할 결과가 없고, Copy-on-Seal이 일하는 모습을 보는 데 쓴다. append만 있는 워크로드에서는 sealed 풀의 페이지를 다시 고치는 일이 거의 없어 3-4의 효과가 드러나지 않는다. hot 행은 매 트랜잭션마다 고쳐지므로 seal이 일어날 때마다 sealed 풀에 남아 있다가 복사된다.

### 실행

지금 떠 있는 PA3 서버에서 두 워크로드를 돌린다. 설정은 PA2 Step 2-4 때와 같아야 한다(`shared_buffers = 16MB`, `buffer_pools = 3`, autovacuum off). 두 실행 파일 모두 autovacuum이 꺼져 있지 않으면 실행을 거부하고, `shared_buffers`가 16MB가 아니면 경고를 낸다.

```bash
cd ~/2026-2-data-engineering/pa3/workloads
./append_workload -o latency_pa3.csv        # PA2의 pa2/workloads/latency_snudbx.csv와 비교한다
./hot_workload                              # latency_hot_pa3.csv
```

실행하면 서버 정보가 먼저 나온다. `hot_workload`의 `build:` 줄이 `pa3`인지 확인한다. `append_workload`는 PA2 때와 같은 프로그램이라 `snudbx`라고 나온다.

```
server:          18.4
build:           pa3
shared_buffers:  16MB
buffer_pools:    3
running 10000 transactions ...
  1000 / 10000
  ...
hot updates kept: 10050 / 10050
wrote 10000 rows to latency_hot_pa3.csv
```

CSV의 형식은 PA2와 같다(`txn`, `start_ms`, `latency_us`). 두세 번 돌려 경향이 같은지 확인한다.

### 관찰 힌트

그래프와 표는 직접 만든다(pandas, matplotlib 등).

* **분포:** PA2의 `latency_snudbx.csv`와 PA3의 `latency_pa3.csv`의 지연 CDF를 겹쳐 그린다. 차이가 꼬리에 있다면 x축을 로그로, 또는 y축을 0.99 이상으로 확대한다. p50, p95, p99, p99.9, 최댓값을 표로 비교한다. 두 파일은 서로 다른 날 잰 것이므로 median의 작은 차이보다 꼬리를 본다.
* **시간에 따른 변화:** `start_ms`를 x축으로 지연을 찍어 본다. PA2에서 주기적으로 튀던 트랜잭션이 PA3에서는 어떻게 되는지, 그 간격과 `generation`의 증가가 어떻게 대응하는지 본다.
* **누가 썼는가:** 워크로드 전후에 다른 psql로 `pg_stat_io`를 본다. 실행 전 `SELECT pg_stat_reset_shared('io');`로 0으로 만든다. `client backend`와 `background worker`의 `writes`를 보고(PA2에서는 모든 쓰기가 `client backend`의 것이었다), PA3에서 `client backend`의 쓰기가 남아 있다면 그것이 무엇인지 생각해 본다(3-4의 `CopyOnSeal()` 1단계).

    ```sql
    SELECT backend_type, context, reads, writes, extends, hits
      FROM pg_stat_io
     WHERE object = 'relation' AND (reads > 0 OR writes > 0 OR extends > 0);
    ```

* **풀의 회전:** `snudbx_generation()`을 전후로 비교하면 seal 횟수를 알 수 있다. `snudbx_flush_worker_pid()`가 전후로 같은지도 본다. 다르면 worker가 도중에 재시작한 것이고, 그 원인이 로그에 있다.

### `NOTES.md`

측정 결과와 분석, 그리고 설계에 대한 질문의 답은 코스 레포 `pa3/NOTES.md` 양식에 쓴다. 표는 `NOTES.md`에 직접 넣고, 그래프는 이미지 파일(PNG 등, 3개 이내)로 `NOTES.md`와 함께 제출한다. 어느 그래프를 말하는지 파일 이름으로 알 수 있게 한다.

---

## 제출 { #submit }

PA3는 Step 3-5까지 끝낸 뒤 **한 번만** 제출한다. 모든 변경을 담은 패치 하나와 `NOTES.md`, Step 3-5의 그래프 이미지를 Gradescope에 한 번에 올린다.

| 파일 | 내용 |
|---|---|
| `pa3.patch` | 소스 트리의 모든 변경. 이름은 반드시 `pa3.patch` |
| `NOTES.md` | 코스 레포 `pa3/NOTES.md` 양식에 답한 것 |
| 그래프 이미지 | Step 3-5의 그래프. PNG 등, 3개 이내 |

### 패치 만들기

PA2와 같은 명령이고, 기준도 PA2와 같은 `pa2-base`(코스 레포에서 PA2 소스 트리를 처음 올린 커밋)다. 따라서 패치에는 PA3의 변경뿐 아니라 **PA2에서 한 변경도 모두 들어간다.** PA3의 변경만 따로 내지 않는다. 패치는 소스 트리 안에서 만들되, 파일은 소스 트리 밖(`$PGBASE`)에 저장한다.

```bash
cd $PGBASE/postgres-18
git add -A .
git diff --relative pa2-base > $PGBASE/pa3.patch
```

- `git add -A .`의 `.`은 소스 트리 안의 변경만 대상으로 한다는 뜻이다. 새로 만든 파일(`flush_worker.c`)은 `git add`를 해야 패치에 들어간다. `git add`는 커밋이 아니다. 커밋은 하지 않는다.
- 패치에 `flush_worker.c`가 들어갔는지 확인한다: `grep '^diff --git' $PGBASE/pa3.patch`의 목록에 `src/backend/storage/snudbx_buffer/flush_worker.c`가 있어야 한다.
- 문서에서 복사해 넣은 코드(`postmaster.c`, `bgworker.c`의 등록 줄)도 패치에 들어가야 한다.

패치가 건드릴 수 있는 경로는 PA2의 여섯에 `postmaster.c`와 `bgworker.c`가 더해진 다음 여덟이다. 그 밖의 파일이 포함되면 채점 없이 반려된다.

```
src/include/**
src/backend/utils/init/globals.c
src/backend/utils/misc/guc_tables.c
src/backend/storage/lmgr/lwlock.c
src/backend/storage/snudbx_buffer/**
src/backend/postmaster/postmaster.c
src/backend/postmaster/bgworker.c
contrib/snudbx/**
```

### 내기 전에 확인하기

1. **로컬 채점기를 돌린다.** 모두 통과해야 한다.

    ```bash
    cd ~/2026-2-data-engineering/pa3/local-grader
    ./run_local.sh $PGBASE/postgres-18
    ```

2. **만든 패치가 `pa2-base` 트리에 깨끗이 적용되는지 본다.** Gradescope는 `pa2-base` 상태의 소스 트리에 이 패치를 적용해 채점한다. 작업 중인 트리는 건드리지 않고 임시 디렉터리에 따로 꺼내 확인한다.

    ```bash
    rm -rf /tmp/pa3check && mkdir -p /tmp/pa3check
    git -C ~/2026-2-data-engineering archive pa2-base pa2/PostgreSQL/postgres-18 | tar -x -C /tmp/pa3check
    cd /tmp/pa3check/pa2/PostgreSQL/postgres-18
    git apply --check $PGBASE/pa3.patch && echo "patch OK"
    ```

3. **각 step의 "테스트" 절을 직접 해 본다.** 로컬 채점기에는 기초 항목만 들어 있고, Gradescope는 훨씬 많은 항목으로 채점한다.

### Gradescope에서 보이는 것

- 점수는 step별로 한 줄씩(Step 3-1 … Step 3-4) 보인다. 항목별 결과와 실패 이유는 보이지 않는다.
- 패치가 반려되었거나(허용 경로 밖, 적용 실패) 빌드가 실패하면 그 이유가 보인다. 두 빌드 중 하나라도 실패하면 모든 step이 0점이다.
- 이 문서가 고정한 이름(`BufferPoolControl`의 필드, `SealedPoolLock`, tranche 이름 `SnudbxSealedPool`, `POOL_SEAL_THRESHOLD` 등)이 다르면 관련 항목이 모두 실패한다. 헤더에 있는 이름이 다르면 `Instructor checks`가 실패했다는 줄도 보인다.
- `NOTES.md`와 이미지는 자동 채점하지 않고 따로 채점한다.
