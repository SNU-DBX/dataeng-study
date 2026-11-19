# 03 · 스핀락

!!! abstract 목표
    PostgreSQL의 스핀락(`slock_t`)을 어떻게 쓰고, 그것이 어떻게 구현되어 있으며, 어떤 규율 아래에서 쓰이는지 이해한다. 먼저 스핀락을 공유 구조체에 넣고 초기화해서 여러 값을 한꺼번에 바꾸는 패턴을 보고, 그 다음에 구현, 규율을 어겼을 때 일어나는 일(stuck spinlock), 그리고 스핀락이 메모리 순서를 강제하는 지점이기도 하다는 것을 본다.

## 1 · 스핀락은 이미 만났다

[PA2 §04](../pa2-study/04-buffer-state.md)에서 본 버퍼 헤더 락(`LockBufHdr()`)이 스핀락이었다. 다만 그것은 `state` 워드 안의 비트 하나(`BM_LOCKED`)를 락으로 쓰는 특별한 모양이었다. PostgreSQL에는 그와 별개로, 아무 공유 구조체에나 넣어 쓸 수 있는 **일반 스핀락** `slock_t`가 있다. 쓰는 법은 세 매크로가 전부다.

```c title="src/include/storage/spin.h"
/*
 * ...
 *	void SpinLockInit(volatile slock_t *lock)
 *		Initialize a spinlock (to the unlocked state).
 *
 *	void SpinLockAcquire(volatile slock_t *lock)
 *		Acquire a spinlock, waiting if necessary.
 *		Time out and abort() if unable to acquire the lock in a
 *		"reasonable" amount of time --- typically ~ 1 minute.
 *
 *	void SpinLockRelease(volatile slock_t *lock)
 *		Unlock a previously acquired lock.
 * ...
 */
```

구조체를 처음 만들 때 `SpinLockInit()`으로 초기화하고, 임계 구역의 앞뒤에서 `SpinLockAcquire()`와 `SpinLockRelease()`를 부른다. 모드는 없다. 잡았거나 안 잡았거나 둘 중 하나다.

## 2 · 사용 패턴 — 여러 값을 한 번에

스핀락의 전형적인 쓰임은 [§02](02-critical-section.md)의 "여러 값이 함께 바뀌어야 한다"이다. 체크포인트를 요청하는 코드가 좋은 예다. 체크포인트는 **checkpointer**라는 별도의 프로세스가 수행하고, 백엔드는 그 프로세스에게 요청만 한다. 이 코드를 따라가며 스핀락을 쓰는 세 단계를 차례로 본다. 공유 구조체에 **넣고**, 한 번 **초기화하고**, 필요할 때마다 **잡았다 푼다.**

### 2.1 · 공유 구조체에 넣는다

checkpointer와 백엔드들이 함께 쓰는 공유 구조체는 이렇게 생겼다.

```c title="src/backend/postmaster/checkpointer.c"
typedef struct
{
	pid_t		checkpointer_pid;	/* PID (0 if not started) */

	slock_t		ckpt_lck;		/* protects all the ckpt_* fields */

	int			ckpt_started;	/* advances when checkpoint starts */
	int			ckpt_done;		/* advances when checkpoint done */
	int			ckpt_failed;	/* advances when checkpoint fails */

	int			ckpt_flags;		/* checkpoint flags, as defined in xlog.h */

	ConditionVariable start_cv; /* signaled when ckpt_started advances */
	ConditionVariable done_cv;	/* signaled when ckpt_done advances */
	...
} CheckpointerShmemStruct;
```

스핀락 하나(`ckpt_lck`)가 `ckpt_`로 시작하는 네 필드를 지킨다. 스핀락은 자기가 지키는 값들과 함께 **공유 메모리 안에** 있어야 한다. 모든 프로세스가 같은 락을 보아야 하기 때문이다. 주석이 **어떤 락이 어떤 필드를 지키는지**를 밝혀 둔 것도 눈여겨보자. 공유 구조체에 락을 넣을 때는 이것을 적어 두는 것이 관례다.

### 2.2 · 한 번 초기화한다

스핀락은 쓰기 전에 `SpinLockInit()`으로 "풀려 있음" 상태로 만들어 두어야 한다. 구조체를 공유 메모리에 처음 만드는 함수가 이 일을 한다.

```c title="src/backend/postmaster/checkpointer.c"
void
CheckpointerShmemInit(void)
{
	Size		size = CheckpointerShmemSize();
	bool		found;

	CheckpointerShmem = (CheckpointerShmemStruct *)
		ShmemInitStruct("Checkpointer Data",
						size,
						&found);

	if (!found)
	{
		/*
		 * First time through, so initialize.  ...
		 */
		MemSet(CheckpointerShmem, 0, size);
		SpinLockInit(&CheckpointerShmem->ckpt_lck);  /* ← 초기화 */
		CheckpointerShmem->max_requests = Min(NBuffers, MAX_CHECKPOINT_REQUESTS);
		ConditionVariableInit(&CheckpointerShmem->start_cv);
		ConditionVariableInit(&CheckpointerShmem->done_cv);
	}
}
```

[PA2 §03](../pa2-study/03-buffermanagershmeminit.md)에서 본 `ShmemInitStruct()`의 모양 그대로다. `found`가 `false`이면 이 구조체를 지금 처음 만든 것이므로 내용을 채우고, 그 안에서 `SpinLockInit()`을 부른다. 눈여겨볼 점이 둘 있다.

* **한 번만 한다.** 초기화는 구조체를 처음 만들 때에만 한다. 누군가 쥐고 있는 스핀락에 `SpinLockInit()`을 다시 부르면 그 락이 풀려 버린다.
* **0으로 채웠어도 따로 부른다.** 바로 윗줄에서 구조체 전체를 0으로 채웠는데도 `SpinLockInit()`을 부른다. "풀려 있음"이 어떤 값인지는 스핀락의 구현이 정하는 것이므로, 초기화는 항상 이 매크로로 한다.

### 2.3 · 잡고, 몇 줄 하고, 푼다

백엔드가 체크포인트를 요청할 때(`CHECKPOINT` 명령 등)는 요청 플래그를 세우면서, 동시에 지금까지의 카운터를 읽어 둔다.

```c title="src/backend/postmaster/checkpointer.c — RequestCheckpoint()"
	/*
	 * Atomically set the request flags, and take a snapshot of the counters.
	 * When we see ckpt_started > old_started, we know the flags we set here
	 * have been seen by checkpointer.
	 */
	SpinLockAcquire(&CheckpointerShmem->ckpt_lck);  /* ← 획득 */
	old_failed = CheckpointerShmem->ckpt_failed;
	old_started = CheckpointerShmem->ckpt_started;
	CheckpointerShmem->ckpt_flags |= (flags | CHECKPOINT_REQUESTED);
	SpinLockRelease(&CheckpointerShmem->ckpt_lck);  /* ← 해제 */
```

checkpointer는 요청을 가져가면서 "시작했다"는 카운터를 올린다.

```c title="src/backend/postmaster/checkpointer.c — CheckpointerMain()"
			/*
			 * Atomically fetch the request flags to figure out what kind of a
			 * checkpoint we should perform, and increase the started-counter
			 * to acknowledge that we've started a new checkpoint.
			 */
			SpinLockAcquire(&CheckpointerShmem->ckpt_lck);  /* ← 획득 */
			flags |= CheckpointerShmem->ckpt_flags;
			CheckpointerShmem->ckpt_flags = 0;
			CheckpointerShmem->ckpt_started++;
			SpinLockRelease(&CheckpointerShmem->ckpt_lck);  /* ← 해제 */
```

두 구간 모두 세 줄이다. 읽기 두 번과 쓰기 한 번, 또는 읽기 한 번과 쓰기 두 번. 함수 호출도, 조건문도, 오류 보고도 없다. 두 주석이 똑같이 "Atomically"로 시작하는 것은 이 세 줄이 밖에서 볼 때 **한 번에 일어난 일**이기 때문이다. 백엔드가 플래그를 세우는 것과 checkpointer가 플래그를 가져가며 카운터를 올리는 것이 서로 끼어들 수 없으므로, "내가 세운 플래그를 checkpointer가 보았다면 `ckpt_started`가 내가 읽어 둔 값보다 커져 있다"는 추론이 성립한다.

이 코드는 [§05](05-latch.md)과 [§06](06-condition-variable.md)에서 다시 본다. 요청한 백엔드가 checkpointer를 깨우고, 체크포인트가 끝나기를 기다리는 뒷부분이 남아 있다.

## 3 · 구현 — test-and-set과 바쁜 대기

이제 `SpinLockAcquire()`와 `SpinLockRelease()`의 안을 본다. 2절의 임계 구역이 왜 세 줄뿐이어야 하는지가 여기서 나온다.

x86-64에서 `slock_t`는 1바이트다. 0이면 풀려 있고 1이면 잡혀 있다. 락을 잡는 기본 동작은 **test-and-set**(TAS), 즉 "1을 쓰면서 원래 값을 돌려받는" 원자적 명령이다.

```c title="src/include/storage/s_lock.h"
typedef unsigned char slock_t;

#define TAS(lock) tas(lock)

static __inline__ int
tas(volatile slock_t *lock)
{
	slock_t		_res = 1;

	__asm__ __volatile__(
		"	lock			\n"
		"	xchgb	%0,%1	\n"
:		"+q"(_res), "+m"(*lock)
:		/* no inputs */
:		"memory", "cc");
	return (int) _res;
}
```

`xchgb`는 레지스터의 값(1)과 메모리의 값을 맞바꾼다. 돌려받은 값이 0이면 내가 0을 1로 바꾼 것이므로 락을 얻었다. 1이면 이미 누가 잡고 있었다(그리고 1을 1로 덮어썼으니 달라진 것은 없다). [PA0 §18](../pa0/18-concurrency.md)에서 본 원자적 명령이 그대로 락이 된다.

`SpinLockAcquire()`는 먼저 TAS를 한 번 해 보고, 실패했을 때만 함수 `s_lock()`으로 들어간다.

```c title="src/include/storage/s_lock.h"
#define S_LOCK(lock) \
	(TAS(lock) ? s_lock((lock), __FILE__, __LINE__, __func__) : 0)
```

```c title="src/backend/storage/lmgr/s_lock.c"
int
s_lock(volatile slock_t *lock, const char *file, int line, const char *func)
{
	SpinDelayStatus delayStatus;

	init_spin_delay(&delayStatus, file, line, func);

	while (TAS_SPIN(lock))
	{
		perform_spin_delay(&delayStatus);
	}

	finish_spin_delay(&delayStatus);

	return delayStatus.delays;
}
```

락을 얻을 때까지 `while` 루프를 돈다. 대기 큐도 없고, 운영체제에 "깨워 달라"고 부탁하지도 않는다. 그저 계속 시도한다. 이름 그대로 제자리에서 도는(spin) 락이다. 락을 쥔 쪽이 몇십 나노초 안에 풀 것이라고 믿기 때문에 이렇게 한다. 잠들었다 깨어나는 비용이 그 시간보다 훨씬 크다.

풀 때는 0을 쓰면 된다.

```c title="src/include/storage/s_lock.h"
#define S_UNLOCK(lock)	\
	do { __asm__ __volatile__("" : : : "memory");  *(lock) = 0; } while (0)
```

## 4 · ⭐️⭐️⭐️ 믿음이 깨지면 — stuck spinlock

그런데 쥔 쪽이 금방 풀지 않으면 어떻게 될까. `perform_spin_delay()`가 그 경우를 다룬다.

```c title="src/backend/storage/lmgr/s_lock.c"
#define NUM_DELAYS			1000
#define MIN_DELAY_USEC		1000L
#define MAX_DELAY_USEC		1000000L
...
void
perform_spin_delay(SpinDelayStatus *status)
{
	/* CPU-specific delay each time through the loop */
	SPIN_DELAY();

	/* Block the process every spins_per_delay tries */
	if (++(status->spins) >= spins_per_delay)
	{
		if (++(status->delays) > NUM_DELAYS)
			s_lock_stuck(status->file, status->line, status->func);

		if (status->cur_delay == 0) /* first time to delay? */
			status->cur_delay = MIN_DELAY_USEC;
		...
		pg_usleep(status->cur_delay);
		...
		/* increase delay by a random fraction between 1X and 2X */
		status->cur_delay += (int) (status->cur_delay *
									pg_prng_double(&pg_global_prng_state) + 0.5);
		/* wrap back to minimum delay when max is exceeded */
		if (status->cur_delay > MAX_DELAY_USEC)
			status->cur_delay = MIN_DELAY_USEC;

		status->spins = 0;
	}
}
```

일정 횟수를 돌아도 얻지 못하면 잠깐 잔다(`pg_usleep`). 처음에는 1 ms, 그 뒤로는 점점 길게, 최대 1초까지. 그렇게 자는 횟수가 `NUM_DELAYS`(1000)를 넘으면 포기한다.

```c title="src/backend/storage/lmgr/s_lock.c"
static void
s_lock_stuck(const char *file, int line, const char *func)
{
	...
	elog(PANIC, "stuck spinlock detected at %s, %s:%d",
		 func, file, line);
}
```

**`PANIC`이다.** 파일 첫머리의 주석에 따르면 여기까지 대략 1~2분이 걸린다. 스핀락을 몇십 나노초 쥐는 것이 정상인 세계에서 1분은 "영원"이다. 그만큼 기다려도 안 풀린다면 쥔 쪽이 풀지 않고 사라졌거나 무언가 심각하게 잘못된 것이다. 누가 쥐고 있는지 알아낼 방법도, 대신 풀어 줄 방법도 없다. 그래서 [§01](01-signals-and-exit.md)에서 본 대로 `PANIC`으로 서버 전체를 다시 시작한다.

## 5 · 규율

이 구현에서 스핀락의 규율이 나온다. PostgreSQL의 락 개요 문서가 한 문단으로 적어 두었다.

```text title="src/backend/storage/lmgr/README"
* Spinlocks.  These are intended for *very* short-term locks.  If a lock
is to be held more than a few dozen instructions, or across any sort of
kernel call (or even a call to a nontrivial subroutine), don't use a
spinlock. Spinlocks are primarily used as infrastructure for lightweight
locks. They are implemented using a hardware atomic-test-and-set
instruction, if available.  Waiting processes busy-loop until they can
get the lock. There is no provision for deadlock detection, automatic
release on error, or any other nicety.  There is a timeout if the lock
cannot be gotten after a minute or so (which is approximately forever in
comparison to the intended lock hold time, so this is certainly an error
condition).
```

풀어 쓰면 다음과 같다. [PA2 §04](../pa2-study/04-buffer-state.md)의 헤더 락 규율과 같은 내용이고, 이유도 같다.

| 스핀락을 쥔 채로 | 하면 안 되는 이유 |
|---|---|
| 수십 개 명령어를 넘는 일 | 기다리는 쪽이 그동안 CPU를 태운다 |
| 시스템 콜, 디스크 I/O, 잠들기 | 얼마나 걸릴지 알 수 없다 |
| `ereport(ERROR)`, `elog(ERROR)` | **오류로 빠져나가도 스핀락은 자동으로 풀리지 않는다.** 영원히 잡힌 채로 남는다 |
| `CHECK_FOR_INTERRUPTS()` | 종료 요청을 처리하면 `ereport(FATAL)`이 불린다. 위와 같다 |
| 메모리 할당(`palloc`) | 메모리가 부족하면 `ERROR`가 난다 |
| 다른 스핀락이나 LWLock 잡기 | 기다리게 될 수 있고, 교착을 탐지해 주지도 않는다 |

가운데 세 줄이 같은 이야기다. LWLock은 오류가 나면 쥐고 있던 것이 자동으로 풀리지만([§01](01-signals-and-exit.md)의 `LWLockReleaseAll()`, [§04](04-lwlock.md)), 스핀락에는 그런 장치가 없다. 스핀락을 쥔 채 `elog(ERROR)`를 부른 프로세스는 다른 곳으로 건너뛰고, 스핀락은 1인 채로 남는다. 그 뒤에 같은 스핀락을 잡으려는 프로세스는 4절의 루프를 1~2분 돌다가 `PANIC`을 낸다.

그래서 오류를 보고해야 한다면 **먼저 풀고 나서** 한다. 스핀락 안에서는 값을 지역 변수로 읽어 내거나 몇 개 필드를 쓰는 일만 하고, 판단과 보고는 밖에서 한다.

```c
/* 틀림 */
SpinLockAcquire(&shared->lock);
if (shared->state != EXPECTED)
	elog(ERROR, "unexpected state");		/* 스핀락을 쥔 채 건너뛴다 */
...
SpinLockRelease(&shared->lock);

/* 맞음 */
SpinLockAcquire(&shared->lock);
state = shared->state;
SpinLockRelease(&shared->lock);
if (state != EXPECTED)
	elog(ERROR, "unexpected state");
```

버퍼 헤더 락도 같다. 헤더 락을 쥔 채 `elog(ERROR)`를 부르면 그 프레임의 헤더 락이 영원히 잡힌 채 남는다. `UnlockBufHdr()`를 먼저 해야 한다.

## 6 · 순서를 강제하는 지점

[§02](02-critical-section.md)에서 본 대로 스핀락의 획득과 해제는 메모리 배리어다. 락 안에서 쓴 값들은 락이 풀리기 전에 모두 실행되고, 락을 잡은 뒤의 읽기는 락을 얻은 뒤에 실행된다. 2절의 예에서 백엔드가 락 안에서 읽은 `ckpt_started`와 `ckpt_failed`는 같은 순간의 값이고, checkpointer가 쓴 `ckpt_flags = 0`과 `ckpt_started++`는 다음에 락을 잡는 프로세스에게 함께 보인다.

`spin.h`는 컴파일러 쪽의 보장도 적어 두었다.

```c title="src/include/storage/spin.h"
/*
 * ...
 *	Load and store operations in calling code are guaranteed not to be
 *	reordered with respect to these operations, because they include a
 *	compiler barrier.  (Before PostgreSQL 9.5, callers needed to use a
 *	volatile qualifier to access data protected by spinlocks.)
 * ...
 */
```

3절의 `S_UNLOCK()`에서 0을 쓰기 전에 있던 빈 `__asm__ ... "memory"`가 그 컴파일러 배리어다. 컴파일러에게 "여기서 메모리가 바뀔 수 있으니, 앞의 쓰기를 뒤로 미루거나 뒤의 읽기를 앞으로 당기지 말라"고 알린다.

정리하면 스핀락은 두 가지를 한 번에 준다. **한 번에 한 프로세스만 들어간다**(상호 배제)는 것과, **안에서 한 일이 밖에서는 한꺼번에 보인다**(순서)는 것이다.

## 7 · 스핀락을 쓸 곳과 쓰지 않을 곳

| | 원자적 연산 | 스핀락 | LWLock ([§04](04-lwlock.md)) |
|---|---|---|---|
| 지키는 대상 | 값 하나 | 값 몇 개 | 자료구조 |
| 쥐는 시간 | (쥐지 않는다) | 명령어 몇 개 | I/O가 없는 짧은 작업까지 |
| 기다리는 방식 | 기다리지 않는다 | CPU를 쓰며 돈다 | 잠든다 |
| 읽는 쪽 여럿이 동시에 | 가능 | 불가능 | 가능 (SHARED) |
| 쥔 채 `ERROR` | 해당 없음 | **안 된다** | 된다. 자동으로 풀린다 |

"풀을 seal한다"처럼 필드 몇 개를 함께 바꾸는 일에는 스핀락이 맞다. "풀의 프레임 2000개를 하나씩 무효화한다"처럼 오래 걸리는 일을 스핀락으로 감싸면 안 된다.

## 8 · PA3 관점에서

PA3에서는 풀 제어 구조체의 값 몇 개를 백엔드와 worker가 함께 바꾸고 읽는다. 2절의 체크포인트 요청과 같은 모양의 문제다.

| 이 문서 | PA3에서 |
|---|---|
| 여러 값을 한 번에 (2절) | 풀을 seal할 때, 그리고 비운 풀을 다시 쓸 수 있게 되돌릴 때 |
| 순서를 강제하는 지점 (6절) | worker가 풀을 비운 뒤 쓴 값들을 백엔드가 한꺼번에, 쓴 순서대로 보아야 한다 |
| 쥔 채 오류를 내면 안 된다 (5절) | worker가 버퍼 헤더 락을 쥔 채 예상하지 못한 상태를 발견하면, 락을 먼저 놓고 오류를 내야 한다 |
| stuck spinlock (4절) | 위를 어기면 그 락을 다음에 잡으려는 프로세스가 1~2분 돌다가 `PANIC`을 내고, 서버 전체가 재시작된다 |

!!! question "생각해 볼 거리"
    * 2절의 `RequestCheckpoint()`는 스핀락 안에서 카운터를 **지역 변수로 복사**해 나온다. 스핀락 밖에서 `CheckpointerShmem->ckpt_started`를 직접 읽어 비교하면 무엇이 달라질까?
    * `TAS_SPIN()`은 x86-64에서 `(*(lock) ? 1 : TAS(lock))`로 정의되어 있다. 락이 잡혀 있어 보이면 TAS를 시도조차 하지 않는다. 무조건 TAS를 하는 것보다 이것이 나은 이유는 무엇일까? (힌트: `lock xchgb`는 실패하더라도 그 캐시 라인에 **쓰기**를 한다.)
    * 스핀락을 쥔 프로세스가 `kill -9`로 죽으면 그 스핀락은 어떻게 될까? 서버가 1~2분 뒤가 아니라 곧바로 재시작되는 이유를 [§01](01-signals-and-exit.md)에서 찾아보자.
