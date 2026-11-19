# 08 · PostgreSQL의 프로세스들

!!! abstract 목표
    PostgreSQL 서버를 이루는 프로세스의 종류를 구별한다. 특히 서버가 고정으로 가지고 있는 **보조 프로세스(auxiliary process)** 와, 등록만 하면 postmaster가 대신 관리해 주는 **background worker**의 차이를 이해한다. PA3에서 만들 프로세스가 어느 쪽인지 알기 위해 필요한 내용이다.

## 1 · 서버는 프로세스 여러 개다

[PA2 §02](../pa2-study/02-shared-memory.md)에서 본 것처럼 PostgreSQL은 스레드가 아니라 프로세스를 쓴다. 서버를 켜면 **postmaster**가 먼저 뜨고, 나머지는 모두 postmaster가 `fork()`한 자식이다. 아무도 접속하지 않은 서버에서 프로세스 목록을 보면 다음과 같다.

```shell
ps -o pid,ppid,args --ppid $(head -1 $PGBASE/pgdata/postmaster.pid) --pid $(head -1 $PGBASE/pgdata/postmaster.pid)
#     PID    PPID COMMAND
# 1294020       1 /.../pgsql/bin/postgres -D /.../pgdata        ← postmaster
# 1294025 1294020 postgres: checkpointer
# 1294026 1294020 postgres: background writer
# 1294029 1294020 postgres: walwriter
# 1294030 1294020 postgres: logical replication launcher
```

네 프로세스의 부모(`PPID`)가 모두 postmaster다. Part I의 예에 나왔던 checkpointer와 logical replication launcher가 여기에 있다. 여기에 `psql`로 접속하면 그 연결을 맡는 **백엔드**가 하나 더 생긴다. 백엔드는 클라이언트가 시킨 쿼리를 실행하는 프로세스이고, 나머지 넷은 클라이언트 없이 뒤에서 자기 일을 하는 프로세스다. 이 가이드에서는 뒤쪽을 통틀어 **백그라운드 프로세스**라고 부르겠다.

그런데 위의 넷은 한 종류가 아니다. 앞의 셋(checkpointer, background writer, walwriter)과 마지막 하나(logical replication launcher)는 만들어지는 방식이 다르다.

## 2 · `BackendType` — 프로세스의 종류

PostgreSQL의 모든 프로세스는 자기가 어떤 종류인지를 전역 변수 `MyBackendType`에 가지고 있다. 가능한 값은 다음과 같다.

```c title="src/include/miscadmin.h"
typedef enum BackendType
{
	B_INVALID = 0,

	/* Backends and other backend-like processes */
	B_BACKEND,
	B_DEAD_END_BACKEND,
	B_AUTOVAC_LAUNCHER,
	B_AUTOVAC_WORKER,
	B_BG_WORKER,
	B_WAL_SENDER,
	B_SLOTSYNC_WORKER,

	B_STANDALONE_BACKEND,

	/*
	 * Auxiliary processes. These have PGPROC entries, but they are not
	 * attached to any particular database, and cannot run transactions or
	 * even take heavyweight locks. There can be only one of each of these
	 * running at a time, except for IO workers.
	 */
	B_ARCHIVER,
	B_BG_WRITER,
	B_CHECKPOINTER,
	B_IO_WORKER,
	B_STARTUP,
	B_WAL_RECEIVER,
	B_WAL_SUMMARIZER,
	B_WAL_WRITER,

	/*
	 * Logger is not connected to shared memory and does not have a PGPROC
	 * entry.
	 */
	B_LOGGER,
} BackendType;
```

주석이 세 묶음으로 나누고 있다. 백엔드와 그 비슷한 것들, 보조 프로세스(auxiliary process), 그리고 logger다. 종류마다 그 프로세스가 `fork()`된 뒤 실행할 함수가 정해져 있다.

```c title="src/backend/postmaster/launch_backend.c"
static child_process_kind child_process_kinds[] = {
	[B_BACKEND] = {"backend", BackendMain, true},
	[B_AUTOVAC_LAUNCHER] = {"autovacuum launcher", AutoVacLauncherMain, true},
	[B_AUTOVAC_WORKER] = {"autovacuum worker", AutoVacWorkerMain, true},
	[B_BG_WORKER] = {"bgworker", BackgroundWorkerMain, true},
	...
	[B_BG_WRITER] = {"bgwriter", BackgroundWriterMain, true},
	[B_CHECKPOINTER] = {"checkpointer", CheckpointerMain, true},
	[B_WAL_WRITER] = {"wal_writer", WalWriterMain, true},
	...
};
```

세 번째 값 `true`는 "공유 메모리에 붙는다"는 뜻이다. 앞의 `ps` 출력과 맞춰 보면 다음과 같다.

| `ps`에 보이는 이름 | `BackendType` | 시작 함수 | 하는 일 |
|---|---|---|---|
| `checkpointer` | `B_CHECKPOINTER` | `CheckpointerMain()` | 주기적으로 모든 dirty 페이지를 디스크에 쓴다 |
| `background writer` | `B_BG_WRITER` | `BackgroundWriterMain()` | 곧 교체될 dirty 페이지를 미리 써 둔다 ([§09](09-bgwriter.md)) |
| `walwriter` | `B_WAL_WRITER` | `WalWriterMain()` | WAL 버퍼를 주기적으로 디스크에 쓴다 |
| `logical replication launcher` | **`B_BG_WORKER`** | `BackgroundWorkerMain()` | 논리 복제를 받는 worker들을 띄운다 |
| (접속하면 생김) | `B_BACKEND` | `BackendMain()` | 클라이언트의 쿼리를 실행한다 |

logical replication launcher에는 자기만의 `BackendType`이 없다. `B_BG_WORKER`라는 **공용 종류**를 쓰고, 시작 함수도 공용인 `BackgroundWorkerMain()`이다. 이것이 두 방식의 차이다.

## 3 · 보조 프로세스 — 서버에 고정된 프로세스

checkpointer, background writer, walwriter 같은 보조 프로세스는 **종류마다 하나씩, 서버 코드에 고정되어 있다.** postmaster는 이들을 하나하나 이름으로 알고 있고, 없으면 띄운다.

```c title="src/backend/postmaster/postmaster.c — LaunchMissingBackgroundProcesses()"
	/*
	 * The checkpointer and the background writer are active from the start,
	 * until shutdown is initiated.
	 */
	if (pmState == PM_RUN || pmState == PM_RECOVERY ||
		pmState == PM_HOT_STANDBY || pmState == PM_STARTUP)
	{
		if (CheckpointerPMChild == NULL)
			CheckpointerPMChild = StartChildProcess(B_CHECKPOINTER);
		if (BgWriterPMChild == NULL)
			BgWriterPMChild = StartChildProcess(B_BG_WRITER);
	}
```

`BgWriterPMChild`는 postmaster가 background writer 하나를 위해 따로 가지고 있는 변수다. 자식이 죽었을 때의 처리도 종류마다 따로 적혀 있다.

```c title="src/backend/postmaster/postmaster.c — process_pm_child_exit()"
		/*
		 * Was it the bgwriter?  Normal exit can be ignored; we'll start a new
		 * one at the next iteration of the postmaster's main loop, if
		 * necessary.  Any other exit condition is treated as a crash.
		 */
		if (BgWriterPMChild && pid == BgWriterPMChild->pid)
		{
			ReleasePostmasterChildSlot(BgWriterPMChild);
			BgWriterPMChild = NULL;
			if (!EXIT_STATUS_0(exitstatus))
				HandleChildCrash(pid, exitstatus,
								 _("background writer process"));
			continue;
		}
```

보조 프로세스의 성격을 정리하면 다음과 같다.

* 어느 데이터베이스에도 접속하지 않는다. 트랜잭션을 실행할 수 없다(`BackendType` 주석).
* 그래도 `PGPROC` 항목은 가진다. 즉 공유 메모리에 붙어 LWLock을 잡고 버퍼를 읽고 쓸 수 있다.
* 종류를 하나 추가하려면 `BackendType`, `child_process_kinds[]`, postmaster의 시작·종료 처리, 보조 프로세스 개수(`NUM_AUXILIARY_PROCS`) 등 서버의 여러 곳을 함께 고쳐야 한다.

마지막 항목 때문에 보조 프로세스는 서버 개발자가 신중하게 추가하는 것이지, 가볍게 하나 더 만들 수 있는 것이 아니다.

## 4 · Background worker — 등록하면 관리해 주는 틀

**Background worker**는 "postmaster가 띄우고 관리하는 프로세스"를 누구나 만들 수 있게 해 둔 일반적인 틀이다. 헤더 파일의 첫 주석이 이를 설명한다.

```c title="src/include/postmaster/bgworker.h"
/*
 * ...
 * A background worker is a process able to run arbitrary, user-supplied code,
 * including normal transactions.
 *
 * Any external module loaded via shared_preload_libraries can register a
 * worker.  Workers can also be registered dynamically at runtime.  In either
 * case, the worker process is forked from the postmaster and runs the
 * user-supplied "main" function.  This code may connect to a database and
 * run transactions.  Workers can remain active indefinitely, but will be
 * terminated if a shutdown or crash occurs.
 * ...
 */
```

worker를 만드는 쪽은 "이런 이름의 worker를, 이 함수로, 이때 시작하고, 죽으면 몇 초 뒤에 다시 띄워 달라"는 내용을 구조체 하나에 적어 **등록**한다([§10](10-registering-a-worker.md)). 그러면 postmaster가 알아서 `fork()`하고, 죽었는지 지켜보고, 정해진 시간 뒤에 다시 띄운다. postmaster의 코드는 한 줄도 고칠 필요가 없다. postmaster는 등록된 worker들을 목록 하나(`BackgroundWorkerList`)로 가지고 있고, 모두 같은 코드로 다룬다.

이 틀은 확장 모듈을 위해 만들어졌지만 서버 자신도 쓴다.

| Background worker | 누가 등록하나 |
|---|---|
| logical replication launcher | postmaster가 시작할 때 (`ApplyLauncherRegister()`) |
| logical replication apply worker, tablesync worker | launcher가 실행 중에 |
| parallel query worker | 병렬 쿼리를 실행하는 백엔드가 실행 중에 |
| 확장 모듈의 worker (예: `pg_prewarm`의 autoprewarm) | 확장 모듈이 로드될 때 |

PA2와 PA3에서 `max_parallel_workers = 0`으로 꺼 둔 병렬 쿼리의 worker도 background worker다.

!!! note "정적 등록과 동적 등록"
    등록에는 두 가지가 있다. postmaster가 시작할 때 미리 등록해 두는 **정적 등록**(`RegisterBackgroundWorker()`)과, 실행 중인 백엔드가 필요할 때 요청하는 **동적 등록**(`RegisterDynamicBackgroundWorker()`)이다. launcher는 정적으로, parallel worker는 동적으로 등록된다. 서버가 켜져 있는 내내 하나가 떠 있어야 하는 프로세스에는 정적 등록이 맞다. 이 가이드는 정적 등록만 다룬다.

## 5 · 둘의 비교

| | 보조 프로세스 | Background worker |
|---|---|---|
| 종류 | 서버 코드에 고정된 몇 가지 | 등록하는 만큼 |
| `BackendType` | 종류마다 하나 (`B_BG_WRITER` 등) | 모두 `B_BG_WORKER` |
| postmaster가 아는 방식 | 종류마다 전용 변수와 전용 처리 | 등록 목록 하나, 공통 처리 |
| 시작 함수 | `child_process_kinds[]`에 고정 | 등록할 때 이름으로 지정 |
| 죽었을 때 | 종류마다 정해져 있다 (대개 crash로 취급) | 등록한 `bgw_restart_time` 뒤에 다시 띄운다 ([§10](10-registering-a-worker.md)) |
| 데이터베이스 접속 | 하지 않는다 | 원하면 한다 |
| 추가하려면 | postmaster와 여러 헤더를 고친다 | 구조체를 채워 등록한다 |

## 6 · `pg_stat_activity`에서 보기

서버 안에서는 `pg_stat_activity` 뷰로 같은 프로세스들을 볼 수 있다.

```sql
SELECT pid, backend_type, wait_event_type, wait_event, state
  FROM pg_stat_activity ORDER BY backend_type;
--    pid   |         backend_type         | wait_event_type |     wait_event      | state
-- ---------+------------------------------+-----------------+---------------------+--------
--  1294026 | background writer            | Activity        | BgwriterMain        |
--  1294025 | checkpointer                 | Activity        | CheckpointerMain    |
--  1294040 | client backend               |                 |                     | active
--  1294030 | logical replication launcher | Activity        | LogicalLauncherMain |
--  1294029 | walwriter                    | Activity        | WalWriterMain       |
```

* `backend_type`은 `BackendType`을 사람이 읽는 이름으로 바꾼 것이다. 다만 background worker는 모두 `B_BG_WORKER`이므로, 종류 이름 대신 **등록할 때 적은 이름**(`bgw_type`)이 보인다. launcher가 `logical replication launcher`로 보이는 이유다.
* `wait_event`는 그 프로세스가 **지금 무엇을 기다리며 자고 있는지**다. 네 백그라운드 프로세스는 모두 자기 주 루프에서 다음 일을 기다리고 있다(`...Main`). 쿼리를 실행 중인 `client backend`는 아무것도 기다리지 않으므로 비어 있다.
* `state`는 쿼리를 실행하는 프로세스에만 의미가 있어 백그라운드 프로세스에서는 비어 있다.

`wait_event`는 PA3에서 "이 프로세스가 정말 자고 있는가, 무엇을 기다리는가"를 확인하는 주된 도구가 된다.

## 7 · PA3 관점에서

PA3에서 만들 **flush worker**는 sealed 풀의 dirty 페이지를 디스크에 쓰는 프로세스다. 하는 일은 background writer와 닮았다. 뒤에서 dirty 페이지를 대신 써 주고, 일이 없으면 자다가, 일이 생기면 백엔드가 깨운다. 그래서 [§09](09-bgwriter.md)에서 background writer의 구조를 먼저 읽는다.

그러나 만드는 방법은 background writer를 따르지 않는다. 보조 프로세스를 하나 추가하려면 서버의 여러 곳을 고쳐야 하기 때문이다. flush worker는 **background worker로 등록**하고, 그 본보기는 서버가 스스로 등록하는 유일한 정적 worker인 logical replication launcher다([§10](10-registering-a-worker.md)).
