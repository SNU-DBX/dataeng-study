# 04 · LWLock

!!! abstract 목표
    LWLock을 **쓰는 쪽**의 관점에서 이해한다. SHARED와 EXCLUSIVE 두 모드를 어떻게 나누어 쓰는지, 기다리는 동안과 쥐고 있는 동안 프로세스에 어떤 제약이 걸리는지, 오류가 났을 때 무슨 일이 일어나는지, 그리고 서버의 고정 목록을 고치지 않고 새 LWLock을 만드는 방법을 본다.

## 1 · 구현은 이미 보았다

LWLock의 내부는 [PA2 §05](../pa2-study/05-pin-lock-lwlock.md)에서 읽었다. 32비트 `state` 하나에 공유 락의 개수와 배타 락 표시를 함께 담고, 경합이 없으면 CAS 한 번으로 잡으며, 기다려야 하면 대기 큐에 들어가 세마포어에서 잠든다. 버퍼의 내용 락(`content_lock`)과 버퍼 테이블의 파티션 락이 LWLock이었다.

이 문서는 그 위에서, LWLock을 새로 하나 만들어 쓰려는 사람이 알아야 하는 것을 다룬다. 락 개요 문서의 설명에서 출발한다.

```text title="src/backend/storage/lmgr/README"
* Lightweight locks (LWLocks).  These locks are typically used to
interlock access to datastructures in shared memory.  LWLocks support
both exclusive and shared lock modes (for read/write and read-only
access to a shared object). There is no provision for deadlock
detection, but the LWLock manager will automatically release held
LWLocks during elog() recovery, so it is safe to raise an error while
holding LWLocks.  Obtaining or releasing an LWLock is quite fast (a few
dozen instructions) when there is no contention for the lock.  When a
process has to wait for an LWLock, it blocks on a SysV semaphore so as
to not consume CPU time.  Waiting processes will be granted the lock in
arrival order.  There is no timeout.
```

이 문단의 문장 하나하나가 아래 절의 주제다.

## 2 · 두 모드

```c title="src/include/storage/lwlock.h"
typedef enum LWLockMode
{
	LW_EXCLUSIVE,
	LW_SHARED,
	...
} LWLockMode;
```

```c
LWLockAcquire(lock, LW_SHARED);      /* 또는 LW_EXCLUSIVE */
...
LWLockRelease(lock);
```

두 모드가 함께 잡힐 수 있는지는 다음과 같다.

| | 이미 SHARED로 잡혀 있음 | 이미 EXCLUSIVE로 잡혀 있음 |
|---|---|---|
| SHARED를 요청 | 바로 얻는다 | 기다린다 |
| EXCLUSIVE를 요청 | 기다린다 | 기다린다 |

SHARED끼리는 몇이든 함께 들어갈 수 있고, EXCLUSIVE는 혼자만 들어간다. 스핀락과의 가장 큰 차이다.

흔히 "읽을 때는 SHARED, 쓸 때는 EXCLUSIVE"라고 설명하지만, 더 정확한 기준은 **서로 함께 있어도 되는가**이다.

* **SHARED**는 "내가 여기 있는 동안 이 구조가 지금 모습 그대로 있어야 한다"는 쪽이다. 같은 요구를 가진 프로세스는 서로 방해하지 않으므로 여럿이 함께 들어간다.
* **EXCLUSIVE**는 "이 구조를 바꾸려 한다"는 쪽이다. 바꾸는 동안에는 위의 요구를 가진 프로세스가 하나도 없어야 한다.

버퍼 테이블의 파티션 락이 이렇게 쓰인다. 페이지를 찾아 핀하는 쪽은 SHARED다([§02](02-critical-section.md)의 `BufferAlloc()`).

```c title="src/backend/storage/buffer/bufmgr.c — BufferAlloc()"
	LWLockAcquire(newPartitionLock, LW_SHARED);  /* ← 획득 */
	existing_buf_id = BufTableLookup(&newTag, newHash);
	if (existing_buf_id >= 0)
	{
		...
		valid = PinBuffer(buf, strategy);

		/* Can release the mapping lock as soon as we've pinned it */
		LWLockRelease(newPartitionLock);  /* ← 해제 */
```

프레임을 테이블에서 지우는 쪽은 EXCLUSIVE다.

```c title="src/backend/storage/buffer/bufmgr.c — InvalidateBuffer()"
retry:
	/*
	 * Acquire exclusive mapping lock in preparation for changing the buffer's
	 * association.
	 */
	LWLockAcquire(oldPartitionLock, LW_EXCLUSIVE);  /* ← 다시 획득 */
```

찾는 백엔드가 여럿이어도 서로 기다리지 않는다. 지우는 쪽은 찾고 있는 백엔드가 모두 나갈 때까지 기다렸다가 혼자 들어간다. 그리고 지우는 동안에는 아무도 그 테이블에서 무언가를 찾아 핀할 수 없다.

SHARED를 쥔 쪽이 꼭 "읽기만" 하는 것은 아니라는 점도 여기서 보인다. `PinBuffer()`는 프레임의 `refcount`를 **고친다.** 그래도 SHARED인 것은, 핀하는 백엔드들끼리는 함께 있어도 되기 때문이다(`refcount` 자체는 원자적 연산이 지킨다). 락의 모드는 락이 지키는 대상, 여기서는 "테이블의 어느 항목이 어느 프레임을 가리키는가"에 대해 정한다.

## 3 · 기다리는 동안, 쥐고 있는 동안

LWLock을 얻지 못한 프로세스는 스핀락처럼 돌지 않고 **잠든다.** 그래서 스핀락보다 긴 구간에 쓸 수 있다. 다만 "길다"에는 한계가 있다. `LWLockAcquire()`의 앞부분이다.

```c title="src/backend/storage/lmgr/lwlock.c"
/*
 * LWLockAcquire - acquire a lightweight lock in the specified mode
 *
 * If the lock is not available, sleep until it is.  Returns true if the lock
 * was available immediately, false if we had to sleep.
 *
 * Side effect: cancel/die interrupts are held off until lock release.
 */
bool
LWLockAcquire(LWLock *lock, LWLockMode mode)
{
	...
	/*
	 * Lock out cancel/die interrupts until we exit the code section protected
	 * by the LWLock.  This ensures that interrupts will not interfere with
	 * manipulations of data structures in shared memory.
	 */
	HOLD_INTERRUPTS();
```

`HOLD_INTERRUPTS()`는 [§01](01-signals-and-exit.md)에서 본 `CHECK_FOR_INTERRUPTS()`를 **막는다.** LWLock을 잡으려는 순간부터 풀 때까지, 즉 기다리는 동안과 쥐고 있는 동안 모두, 쿼리 취소(`Ctrl-C`)와 종료 요청(`SIGTERM`)이 처리되지 않는다. 공유 자료구조를 고치는 도중에 그만두는 일이 없게 하기 위해서다. 락 개요 문서는 여기서 결론을 끌어낸다.

```text title="src/backend/storage/lmgr/README"
Acquisition of either a spinlock or a lightweight lock causes query
cancel and die() interrupts to be held off until all such locks are
released. No such restriction exists for regular locks, however.  Also
note that we can accept query cancel and die() interrupts while waiting
for a regular lock, but we will not accept them while waiting for
spinlocks or LW locks. It is therefore not a good idea to use LW locks
when the wait time might exceed a few seconds.
```

LWLock을 기다리는 프로세스는 **취소할 수 없다.** 그러므로 누군가를 몇 초 이상 기다리게 만들 수 있는 방식으로 LWLock을 쥐어서는 안 된다. 여기서 두 가지 지침이 나온다.

* **LWLock을 쥔 채 오래 걸리는 일을 하지 않는다.** 디스크 I/O 수천 번을 LWLock 하나로 감싸면, 그동안 그 락을 기다리는 프로세스는 취소도 종료도 되지 않는다.
* **LWLock을 쥔 채 다른 무언가를 기다리지 않는다.** 그 무언가가 끝내 오지 않으면, 이 락을 기다리는 프로세스들도 함께 영원히 멈춘다([§07](07-deadlock.md)).

기다리는 프로세스는 `pg_stat_activity`에서 `wait_event_type = 'LWLock'`으로 보이고, `wait_event`에 그 락의 이름이 나온다(5절).

## 4 · 오류가 나면 자동으로 풀린다

스핀락과의 두 번째 큰 차이다. LWLock을 쥔 채 `ereport(ERROR)`가 나도 된다. 프로세스는 자기가 쥔 LWLock을 모두 기억하고 있고(`held_lwlocks[]`), 오류 처리 과정에서 한꺼번에 푼다.

```c title="src/backend/storage/lmgr/lwlock.c"
/*
 * LWLockReleaseAll - release all currently-held locks
 *
 * Used to clean up after ereport(ERROR). ...
 */
void
LWLockReleaseAll(void)
{
	while (num_held_lwlocks > 0)
	{
		HOLD_INTERRUPTS();		/* match the upcoming RESUME_INTERRUPTS */

		LWLockRelease(held_lwlocks[num_held_lwlocks - 1].lock);
	}

	Assert(num_held_lwlocks == 0);
}
```

이 함수가 불리는 곳은 여럿이다. 백엔드의 트랜잭션 abort, 프로세스가 끝날 때의 `shmem_exit()`([§01](01-signals-and-exit.md)의 6절), 그리고 background writer가 오류에서 주 루프로 복귀하는 자리([§09](09-bgwriter.md))다. 어느 길로 빠져나가든 LWLock은 풀린다.

단 **풀린다는 것과 자료구조가 온전하다는 것은 다르다.** EXCLUSIVE를 쥐고 구조체의 절반만 고친 상태에서 오류가 나면, 락은 풀리지만 구조체는 절반만 고쳐진 채로 남는다. 그래서 LWLock 안에서도 "오류가 날 수 있는 일을 모두 끝낸 뒤에 공유 상태를 고친다"는 순서를 지키는 것이 좋다.

## 5 · ⭐️⭐️⭐️ 새 LWLock 만들기

LWLock 하나는 작은 구조체다.

```c title="src/include/storage/lwlock.h"
typedef struct LWLock
{
	uint16		tranche;		/* tranche ID */
	pg_atomic_uint32 state;		/* state of exclusive/nonexclusive lockers */
	proclist_head waiters;		/* list of waiting PGPROCs */
	...
} LWLock;
```

`state`와 `waiters`는 PA2에서 본 것이다. 처음 보는 것은 `tranche`다. **Tranche**는 LWLock의 종류를 나타내는 번호이고, 번호마다 이름이 붙어 있다. 그 이름이 `pg_stat_activity`의 `wait_event`에 나온다. 버퍼의 내용 락을 기다리는 프로세스가 `LWLock | BufferContent`로 보이는 것은, 모든 버퍼의 `content_lock`이 `BufferContent`라는 이름의 tranche에 속하기 때문이다.

tranche가 정해지는 방법은 셋이다.

```c title="src/backend/storage/lmgr/lwlock.c"
/*
 * There are three sorts of LWLock "tranches":
 *
 * 1. The individually-named locks defined in lwlocklist.h each have their
 * own tranche.  We absorb the names of these tranches from there into
 * BuiltinTrancheNames here.
 *
 * 2. There are some predefined tranches for built-in groups of locks.
 * These are listed in enum BuiltinTrancheIds in lwlock.h, and their names
 * appear in BuiltinTrancheNames[] below.
 *
 * 3. Extensions can create new tranches, via either RequestNamedLWLockTranche
 * or LWLockRegisterTranche.  The names of these that are known in the current
 * process appear in LWLockTrancheNames[].
 *
 * All these names are user-visible as wait event names, so choose with care
 * ... and do not forget to update the documentation's list of wait events.
 */
```

1번과 2번은 서버에 고정된 목록이다. 1번은 `ProcArrayLock`처럼 하나씩 이름이 있는 락이고, 다음 파일에 모여 있다.

```c title="src/include/storage/lwlocklist.h"
/*
 * Some commonly-used locks have predefined positions within MainLWLockArray;
 * these are defined here.  If you add a lock, add it to the end to avoid
 * renumbering the existing locks; ...  Also, do not forget to update the section
 * WaitEventLWLock of src/backend/utils/activity/wait_event_names.txt.
 */
PG_LWLOCK(1, ShmemIndex)
PG_LWLOCK(2, OidGen)
PG_LWLOCK(3, XidGen)
PG_LWLOCK(4, ProcArray)
...
```

여기에 한 줄을 더하면 새 락이 생기지만, 주석대로 `wait_event_names.txt`도 함께 고쳐야 한다. 두 파일이 맞지 않으면 빌드가 실패한다. 서버의 고정 목록에 무언가를 더하는 일은 이렇게 여러 파일에 걸친다.

3번은 **고정 목록을 건드리지 않고** 새 tranche를 만드는 방법이다. 확장 모듈을 위한 것이지만 누구나 쓸 수 있다. 필요한 것은 세 함수다.

```c title="src/backend/storage/lmgr/lwlock.c"
/*
 * Allocate a new tranche ID.
 */
int
LWLockNewTrancheId(void)
{
	...
	/* We use the ShmemLock spinlock to protect LWLockCounter */
	SpinLockAcquire(ShmemLock);
	result = (*LWLockCounter)++;
	SpinLockRelease(ShmemLock);

	return result;
}

/*
 * Register a dynamic tranche name in the lookup table of the current process.
 * ...
 * The tranche name will be user-visible as a wait event name, so try to
 * use a name that fits the style for those.
 */
void
LWLockRegisterTranche(int tranche_id, const char *tranche_name)

void
LWLockInitialize(LWLock *lock, int tranche_id)
{
	pg_atomic_init_u32(&lock->state, LW_FLAG_RELEASE_OK);
	...
	lock->tranche = tranche_id;
	proclist_init(&lock->waiters);
}
```

* `LWLockNewTrancheId()`는 공유 메모리의 카운터에서 **새 번호**를 하나 받는다. 서버 전체에서 한 번만 한다.
* `LWLockInitialize()`는 `LWLock` 구조체를 초기화하고 그 번호를 적는다. 락이 들어 있는 공유 구조체를 처음 만들 때 한 번 한다.
* `LWLockRegisterTranche()`는 그 번호에 **이름**을 붙인다. 주석의 "in the lookup table of the current process"가 중요하다. 번호와 이름의 대응표는 공유 메모리가 아니라 **프로세스마다 따로** 가지고 있다. 따라서 이름 등록은 그 락을 쓰는 모든 프로세스가 각자 해야 한다.

서버와 함께 배포되는 확장 모듈 `pg_prewarm`이 이 방식을 쓴다.

```c title="contrib/pg_prewarm/autoprewarm.c"
static void
apw_init_state(void *ptr)
{
	AutoPrewarmSharedState *state = (AutoPrewarmSharedState *) ptr;

	LWLockInitialize(&state->lock, LWLockNewTrancheId());
	state->bgworker_pid = InvalidPid;
	state->pid_using_dumpfile = InvalidPid;
}

static bool
apw_init_shmem(void)
{
	bool		found;

	apw_state = GetNamedDSMSegment("autoprewarm",
								   sizeof(AutoPrewarmSharedState),
								   apw_init_state,
								   &found);
	LWLockRegisterTranche(apw_state->lock.tranche, "autoprewarm");

	return found;
}
```

공유 구조체 `AutoPrewarmSharedState` 안에 `LWLock lock`이 들어 있다. `apw_init_state()`는 그 구조체가 **처음 만들어질 때 한 번만** 불리고, 거기서 새 번호를 받아 락을 초기화한다. `apw_init_shmem()`은 이 구조체에 붙는 **모든 프로세스**가 부르고, 구조체에 적혀 있는 번호(`apw_state->lock.tranche`)에 자기 프로세스의 표에서 이름을 붙인다. 번호는 공유 메모리의 락 안에 들어 있으므로, 나중에 붙는 프로세스도 그 번호를 읽어 올 수 있다.

```text
   공유 메모리                               프로세스 A의 메모리     프로세스 B의 메모리
   ──────────                               ─────────────────     ─────────────────
   AutoPrewarmSharedState                   LWLockTrancheNames    LWLockTrancheNames
     lock.tranche = N    ◀─ 처음 한 번        [N] = "autoprewarm"   [N] = "autoprewarm"
     lock.state                                   ▲                     ▲
     lock.waiters                                 └── 각자 등록 ─────────┘
```

등록을 빠뜨린 프로세스에서도 락은 정상적으로 동작한다. 다만 그 프로세스가 이 락을 기다릴 때 `wait_event`에 이름 대신 `extension`이 나온다.

## 6 · LWLock과 스핀락을 함께 쓸 때

한 구조체에 스핀락과 LWLock이 함께 들어 있는 경우는 흔하다. 맡는 일이 다르기 때문이다.

| | 스핀락 | LWLock |
|---|---|---|
| 지키는 것 | 필드 몇 개의 값 | "이 구조가 지금 이 모습이다"라는 사실 |
| 구간 | 명령어 몇 개 | 찾기, 핀하기, 프레임 여러 개 훑기 |
| 동시에 들어가는 수 | 하나 | SHARED는 여럿 |
| 쥔 채 `ERROR` | 안 된다 | 된다 |
| 쥔 채 다른 락 | 안 된다 | 된다. 단 순서를 정해 두어야 한다 ([§07](07-deadlock.md)) |

둘을 겹쳐 잡아야 한다면 순서는 하나뿐이다. **LWLock을 먼저 잡고, 그 안에서 스핀락을 잠깐 잡았다 푼다.** 스핀락을 쥔 채 LWLock을 잡으려 하면, LWLock을 기다리며 잠드는 동안 스핀락을 쥐고 있게 된다.

## 7 · PA3 관점에서

PA3에는 "읽는 쪽이 여럿이어도 되지만, 바꾸는 동안에는 아무도 보면 안 되는" 대상이 생긴다. 백엔드가 페이지를 찾아 쓰는 sealed 풀과, 그 풀을 비우는 worker의 관계다.

| 이 문서 | PA3에서 |
|---|---|
| SHARED는 "지금 모습 그대로 있어야 한다" (2절) | 백엔드가 sealed 풀의 페이지를 쓰는 동안에는 그 풀이 비워지면 안 된다 |
| EXCLUSIVE는 "바꾸려 한다" (2절) | worker가 sealed 풀을 비우는 동안에는 아무도 그 풀을 보면 안 된다 |
| 쥔 채 오래 걸리는 일을 하지 않는다 (3절) | 디스크 쓰기처럼 오래 걸리는 일을 락 아래에서 하면, 기다리는 백엔드도 그만큼 멈춘다 |
| 기다리는 프로세스는 취소할 수 없다 (3절) | Step 3-4 앞의 커서 실험에서 멈춘 `SELECT`에 `Ctrl-C`가 듣지 않는 이유다 |
| 새 tranche (5절) | PA3에서 만드는 LWLock도 서버의 고정 목록에 없는 새 락이다 |
| LWLock 안에서 스핀락 (6절) | 두 장치를 함께 쓴다면, 잡는 순서를 정해 두고 모든 코드가 그 순서를 따라야 한다 |

!!! question "생각해 볼 거리"
    * 2절의 `InvalidateBuffer()`는 파티션 락을 EXCLUSIVE로 잡은 뒤 프레임의 `refcount`를 확인하고, 0이 아니면 **락을 풀고** 다시 시도한다. 락을 쥔 채 `refcount`가 0이 되기를 기다리면 안 되는 이유는 무엇일까? (3절의 두 번째 지침과 2절의 `BufferAlloc()`을 함께 보자.)
    * 5절에서 `LWLockRegisterTranche()`를 `apw_init_state()` 안으로 옮기면(즉 구조체를 처음 만드는 프로세스만 등록하면) 무엇이 달라질까?
    * SHARED를 쥔 프로세스가 같은 락을 EXCLUSIVE로 "올려" 잡으려고 `LWLockAcquire(lock, LW_EXCLUSIVE)`를 또 부르면 어떻게 될까? [PA2 §05](../pa2-study/05-pin-lock-lwlock.md)의 "같은 버퍼에 락을 두 번 잡을 수 없다"를 떠올려 보자.
