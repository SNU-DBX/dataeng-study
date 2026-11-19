# 06 · Condition variable

!!! abstract 목표
    "어떤 조건이 참이 될 때까지 기다린다"를 위한 장치인 condition variable(CV)을 이해한다. 래치만으로는 부족한 경우가 무엇인지, CV를 쓰는 루프의 정해진 모양, `ConditionVariableSleep()`의 첫 호출이 자지 않고 돌아오는 이유, 그리고 조건을 바꾸는 쪽이 지켜야 하는 순서를 본다.

## 1 · 래치만으로는 부족한 경우

[§05](05-latch.md)의 래치로 누군가를 깨우려면 **누구를 깨울지** 알아야 한다. bgwriter나 checkpointer처럼 서버에 하나뿐인 프로세스라면 쉽다. 그 프로세스가 자기 proc 번호를 공유 메모리에 적어 두면 된다.

그런데 반대 방향은 그렇지 않다. 체크포인트를 요청한 백엔드가 "체크포인트가 끝나기를" 기다린다고 하자. 요청한 백엔드는 하나일 수도 열일 수도 있다. checkpointer는 체크포인트를 끝냈을 때 **지금 누가 기다리고 있는지** 알아야 그들의 래치를 올릴 수 있다. 그러려면 기다리는 프로세스들의 목록이 필요하다.

Condition variable은 바로 그 목록이다.

```c title="src/include/storage/condition_variable.h"
/*
 * ...
 * A condition variable is a method of waiting until a certain condition
 * becomes true.  Conventionally, a condition variable supports three
 * operations: (1) sleep; (2) signal, which wakes up one process sleeping
 * on the condition variable; and (3) broadcast, which wakes up every
 * process sleeping on the condition variable.  In our implementation,
 * condition variables put a process into an interruptible sleep (so it
 * can be canceled prior to the fulfillment of the condition) ...
 */
typedef struct
{
	slock_t		mutex;			/* spinlock protecting the wakeup list */
	proclist_head wakeup;		/* list of wake-able processes */
} ConditionVariable;
```

구조체는 **기다리는 프로세스의 목록**(`wakeup`)과 그 목록을 지키는 **스핀락**(`mutex`)이 전부다. 기다리려는 프로세스는 목록에 자기를 넣고 자기 래치에서 잔다. 조건을 바꾼 프로세스는 목록에 있는 프로세스들의 래치를 올린다. CV는 래치 위에 만든 장치다.

이름과 달리 CV 안에는 "조건"이 들어 있지 않다. 조건은 공유 메모리의 다른 값들로 표현되고, 그것을 확인하는 것은 쓰는 쪽의 일이다. CV는 "그 조건이 바뀌었을지 모르니 다시 확인해 보라"는 알림을 전달할 뿐이다.

## 2 · ⭐️⭐️⭐️ 기다리는 쪽의 루프

```c title="src/include/storage/condition_variable.h"
/*
 * To sleep on a condition variable, a process should use a loop which first
 * checks the condition, exiting the loop if it is met, and then calls
 * ConditionVariableSleep.  Spurious wakeups are possible, but should be
 * infrequent.  After exiting the loop, ConditionVariableCancelSleep must
 * be called to ensure that the process is no longer in the wait list for
 * the condition variable.
 */
extern void ConditionVariableSleep(ConditionVariable *cv, uint32 wait_event_info);
extern bool ConditionVariableCancelSleep(void);
```

```c title="src/backend/storage/lmgr/condition_variable.c"
/*
 * ...
 * This should be called in a predicate loop that tests for a specific exit
 * condition and otherwise sleeps, like so:
 *
 *	 ConditionVariablePrepareToSleep(cv);  // optional
 *	 while (condition for which we are waiting is not true)
 *		 ConditionVariableSleep(cv, wait_event_info);
 *	 ConditionVariableCancelSleep();
 * ...
 */
```

모양은 세 부분이다.

1. **루프 안에서 조건을 확인한다.** 참이면 루프를 나간다.
2. 거짓이면 **`ConditionVariableSleep()`** 을 부른다. 돌아오면 루프의 처음으로 가서 조건을 다시 확인한다.
3. 루프를 나온 뒤에는 **`ConditionVariableCancelSleep()`** 으로 대기 목록에서 빠진다.

버퍼 관리자에 이 모양 그대로의 코드가 있다. 다른 프로세스가 어떤 버퍼에 대해 하고 있는 I/O가 끝나기를 기다리는 `WaitIO()`다. 버퍼 기술자마다 CV가 하나씩 있다([PA2 §03](../pa2-study/03-buffermanagershmeminit.md)에서 `ConditionVariableInit()`으로 초기화하던 것이다).

```c title="src/backend/storage/buffer/bufmgr.c"
static void
WaitIO(BufferDesc *buf)
{
	ConditionVariable *cv = BufferDescriptorGetIOCV(buf);

	ConditionVariablePrepareToSleep(cv);  /* ← 목록에 자기 추가 */
	for (;;)
	{
		uint32		buf_state;
		...
		/*
		 * It may not be necessary to acquire the spinlock to check the flag
		 * here, but since this test is essential for correctness, we'd better
		 * play it safe.
		 */
		buf_state = LockBufHdr(buf);
		...
		UnlockBufHdr(buf, buf_state);

		/* no IO in progress, we don't need to wait */
		if (!(buf_state & BM_IO_IN_PROGRESS))
			break;
		...
		/* wait on BufferDesc->cv, e.g. for concurrent synchronous IO */
		ConditionVariableSleep(cv, WAIT_EVENT_BUFFER_IO);  /* ← cv에 대해 깨울 때 까지 잠듬 */
	}
	ConditionVariableCancelSleep();  /* ← 목록에서 자기를 제거 */
}
```

조건은 "`BM_IO_IN_PROGRESS`가 꺼져 있다"이다. 그 비트는 헤더 스핀락이 지키므로, 스핀락을 잡고 읽은 뒤 **풀고 나서** 판단한다. 스핀락을 쥔 채 `ConditionVariableSleep()`을 부르는 일은 없다([§03](03-spinlock.md)의 규율).

[§03](03-spinlock.md)과 [§05](05-latch.md)에서 본 체크포인트 요청의 마지막 부분도 같은 모양이다. 요청한 백엔드가 체크포인트가 **시작되기를** 기다린다.

```c title="src/backend/postmaster/checkpointer.c — RequestCheckpoint()"
		/* Wait for a new checkpoint to start. */
		ConditionVariablePrepareToSleep(&CheckpointerShmem->start_cv);  /* ← 목록에 자기 추가 */
		for (;;)
		{
			SpinLockAcquire(&CheckpointerShmem->ckpt_lck);
			new_started = CheckpointerShmem->ckpt_started;
			SpinLockRelease(&CheckpointerShmem->ckpt_lck);

			if (new_started != old_started)
				break;

			ConditionVariableSleep(&CheckpointerShmem->start_cv,
								   WAIT_EVENT_CHECKPOINT_START);
		}
		ConditionVariableCancelSleep();  /* ← 목록에서 자기 제거 */
```

조건은 "`ckpt_started`가 내가 요청할 때 읽어 둔 값과 다르다"이다. 역시 스핀락 안에서 값을 읽어 나온 뒤 비교하고, 아니면 잔다.

## 3 · 첫 호출은 자지 않는다

위의 두 예는 루프 앞에서 `ConditionVariablePrepareToSleep()`을 불렀다. 주석에 "optional"이라고 되어 있듯 이 호출은 생략할 수 있다. 생략하면 `ConditionVariableSleep()`이 대신 한다.

```c title="src/backend/storage/lmgr/condition_variable.c — ConditionVariableTimedSleep()"
	/*
	 * If the caller didn't prepare to sleep explicitly, then do so now and
	 * return immediately.  The caller's predicate loop should immediately
	 * call again if its exit condition is not yet met.  This will result in
	 * the exit condition being tested twice before we first sleep.  ...
	 */
	if (cv_sleep_target != cv)
	{
		ConditionVariablePrepareToSleep(cv);
		return false;
	}
```

준비가 안 되어 있으면 **준비만 하고 자지 않은 채 돌아온다.** 호출한 쪽은 루프의 처음으로 가서 조건을 한 번 더 확인하고, 여전히 거짓이면 다시 `ConditionVariableSleep()`을 부른다. 이번에는 준비가 되어 있으므로 실제로 잔다.

"준비"가 하는 일은 대기 목록에 자기를 넣는 것이다.

```c title="src/backend/storage/lmgr/condition_variable.c"
void
ConditionVariablePrepareToSleep(ConditionVariable *cv)
{
	int			pgprocno = MyProcNumber;
	...
	/* Record the condition variable on which we will sleep. */
	cv_sleep_target = cv;

	/* Add myself to the wait queue. */
	SpinLockAcquire(&cv->mutex);
	proclist_push_tail(&cv->wakeup, pgprocno, cvWaitLink);
	SpinLockRelease(&cv->mutex);
}
```

왜 이렇게 번거롭게 할까. **목록에 들어간 뒤에 조건을 확인해야** 알림을 놓치지 않기 때문이다. 순서를 반대로 하면 다음과 같은 틈이 생긴다.

```text
   기다리는 쪽 (틀린 순서)                    조건을 바꾸는 쪽
   ──────────────────────                    ───────────────
   조건 확인 → 거짓
                                             조건을 참으로 바꾼다
                                             Broadcast: 목록이 비어 있다. 아무도 안 깨운다
   목록에 들어간다
   잔다 ... (깨워 줄 사람이 없다)
```

목록에 먼저 들어가면 이 틈이 없다. 목록에 들어간 **뒤에** 조건이 바뀌면 broadcast가 나를 찾아 래치를 올리고, 들어가기 **전에** 바뀌었다면 바로 다음의 확인에서 내가 직접 발견한다. [§05](05-latch.md)의 "내리고 → 확인하고 → 잔다"와 같은 구조의 논리이고, [PA2 §05](../pa2-study/05-pin-lock-lwlock.md)에서 LWLock이 대기 큐에 들어간 뒤 락을 한 번 더 시도하던 것(Phase 3)과도 같다. **기다리겠다고 등록한 뒤에, 정말 기다려야 하는지 다시 확인한다.**

그래서 "조건 확인 → `ConditionVariableSleep()`"이라는 루프 모양만 지키면, `PrepareToSleep()`을 직접 부르든 말든 올바르게 동작한다. 직접 부르는 것은 조건 확인을 한 번 줄이는 최적화일 뿐이다. 조건이 처음부터 참일 가능성이 높으면 부르지 않는 편이 낫다. 목록에 넣었다 빼는 일을 하지 않아도 되기 때문이다.

## 4 · 실제로 자는 부분

준비가 된 뒤의 `ConditionVariableSleep()`은 다음과 같이 잔다.

```c title="src/backend/storage/lmgr/condition_variable.c — ConditionVariableTimedSleep()"
	while (true)
	{
		bool		done = false;

		/*
		 * Wait for latch to be set.  (If we're awakened for some other
		 * reason, the code below will cope anyway.)
		 */
		(void) WaitLatch(MyLatch, wait_events, cur_timeout, wait_event_info);

		/* Reset latch before examining the state of the wait list. */
		ResetLatch(MyLatch);

		/*
		 * If this process has been taken out of the wait list, then we know
		 * that it has been signaled by ConditionVariableSignal (or
		 * ConditionVariableBroadcast), so we should return to the caller. But
		 * that doesn't guarantee that the exit condition is met, only that we
		 * ought to check it.  So we must put the process back into the wait
		 * list, to ensure we don't miss any additional wakeup occurring while
		 * the caller checks its exit condition.  ...
		 */
		SpinLockAcquire(&cv->mutex);
		if (!proclist_contains(&cv->wakeup, MyProcNumber, cvWaitLink))
		{
			done = true;
			proclist_push_tail(&cv->wakeup, MyProcNumber, cvWaitLink);
		}
		SpinLockRelease(&cv->mutex);

		/*
		 * Check for interrupts, and return spuriously if that caused the
		 * current sleep target to change ...
		 */
		CHECK_FOR_INTERRUPTS();
		...
		/* We were signaled, so return */
		if (done)
			return false;
		...
	}
```

* 자는 것은 자기 래치에 대한 `WaitLatch()`다. 깨어나면 래치를 내리고, **자기가 아직 목록에 있는지** 본다. 없다면 누군가 broadcast로 꺼낸 것이므로 호출한 쪽으로 돌아간다. 있다면 래치가 다른 이유로 올라간 것이므로([§05](05-latch.md)의 "이유 없이 깨어나는 것은 정상이다") 다시 잔다.
* 돌아가기 전에 **자기를 목록에 다시 넣는다.** 호출한 쪽이 조건을 확인했는데 아직 거짓이어서 또 자야 할 수 있기 때문이다. 그래서 루프를 완전히 나온 뒤에는 `ConditionVariableCancelSleep()`으로 목록에서 빠져야 한다.
* `CHECK_FOR_INTERRUPTS()`가 들어 있다. **CV에서 자는 프로세스는 취소할 수 있다.** `Ctrl-C`나 `SIGTERM`이 오면 `die`가 래치를 올리고, 깨어나 여기서 처리된다. [§04](04-lwlock.md)의 LWLock 대기와 정반대다. 얼마나 걸릴지 모르는 것을 기다릴 때 LWLock이 아니라 CV를 쓰는 이유다.

마지막 인자 `wait_event_info`는 [§05](05-latch.md)의 `WaitLatch()`에 그대로 넘어간다. 고정 목록에 없는 이름이 필요하면 여기서도 `PG_WAIT_EXTENSION`을 쓴다.

## 5 · 조건을 바꾸는 쪽

조건을 바꾸는 쪽은 `ConditionVariableBroadcast()`(모두 깨움) 또는 `ConditionVariableSignal()`(하나만 깨움)을 부른다. 하는 일은 목록에서 프로세스를 꺼내 그 래치를 올리는 것이다.

```c title="src/backend/storage/lmgr/condition_variable.c — ConditionVariableBroadcast()"
	SpinLockAcquire(&cv->mutex);
	...
	if (!proclist_is_empty(&cv->wakeup))
	{
		proc = proclist_pop_head_node(&cv->wakeup, cvWaitLink);
		...
	}
	SpinLockRelease(&cv->mutex);

	/* Awaken first waiter, if there was one. */
	if (proc != NULL)
		SetLatch(&proc->procLatch);
	...
```

2절의 두 예에서 짝이 되는 코드를 보자. 버퍼의 I/O를 끝내는 쪽은 헤더 락 안에서 `BM_IO_IN_PROGRESS`를 끄고, 락을 푼 뒤 broadcast한다.

```c title="src/backend/storage/buffer/bufmgr.c — TerminateBufferIO()"
	buf_state |= set_flag_bits;
	UnlockBufHdr(buf, buf_state);
	...
	ConditionVariableBroadcast(BufferDescriptorGetIOCV(buf));  /* ← buf의 IO를 기다리는 proc들을 전부 깨움 */
```

checkpointer는 스핀락 안에서 카운터를 올리고, 풀고 나서 broadcast한다.

```c title="src/backend/postmaster/checkpointer.c — CheckpointerMain()"
			SpinLockAcquire(&CheckpointerShmem->ckpt_lck);
			flags |= CheckpointerShmem->ckpt_flags;
			CheckpointerShmem->ckpt_flags = 0;
			CheckpointerShmem->ckpt_started++;
			SpinLockRelease(&CheckpointerShmem->ckpt_lck);

			ConditionVariableBroadcast(&CheckpointerShmem->start_cv);  /* ← start_cv를 기다리는 proc들을 전부 깨움 */
```

두 곳 모두 같은 순서다.

1. 락을 잡고 **조건을 바꾼다.**
2. **락을 푼다.**
3. **broadcast한다.**

1과 3의 순서는 [§05](05-latch.md)의 "일을 먼저 적고 래치를 올린다"와 같은 이유다. 깨어난 프로세스가 확인했을 때 조건이 이미 바뀌어 있어야 한다. 2와 3의 순서는 스핀락의 규율 때문이다. `ConditionVariableBroadcast()`는 자기 안에서 다른 스핀락(`cv->mutex`)을 잡으므로 스핀락을 쥔 채 부를 수 없다. LWLock을 쥔 채 부르는 것은 가능하지만, 깨어난 프로세스가 곧바로 그 LWLock을 잡으려다 다시 잠들 수 있으니 풀고 나서 부르는 편이 낫다.

기다리는 프로세스가 없을 때의 broadcast는 스핀락을 한 번 잡았다 푸는 것으로 끝난다. 그러니 "기다리는 사람이 있는지" 따로 확인할 필요 없이, 조건을 바꿀 때마다 부르면 된다.

## 6 · 한눈에 보기

체크포인트 요청의 전체 흐름에 지금까지 본 장치가 모두 들어 있다.

```text
   백엔드 (RequestCheckpoint)             공유 메모리                    checkpointer
   ──────────────────────────             ──────────                    ────────────
   스핀락: 플래그를 세우고                                                WaitLatch() ... 잠듦
           ckpt_started를 읽어 둔다   ──▶ ckpt_flags |= REQUESTED
   SetLatch(checkpointer의 procLatch) ──────────────────────────────▶   깨어남
   CV(start_cv)의 목록에 들어간다                                         ResetLatch → 확인
   조건 확인: ckpt_started가 그대로다                                     스핀락: 플래그를 가져가고
   ConditionVariableSleep() ... 잠듦      ckpt_started++           ◀──          ckpt_started++
                                                                        Broadcast(start_cv)
   깨어남 ◀───────────────────────────────────────────────────────────  (내 래치를 올림)
   조건 확인: ckpt_started가 바뀌었다
   ConditionVariableCancelSleep()                                       ... 체크포인트 수행 ...
```

| 장치 | 여기서의 역할 |
|---|---|
| 스핀락 `ckpt_lck` | 플래그와 카운터를 한 번에 읽고 쓴다 |
| 래치 | 하나뿐인 checkpointer를 깨운다. 대상은 proc 번호로 찾는다 |
| CV `start_cv` | 누가 몇 명 기다리는지 모르는 백엔드들을 깨운다 |

방향에 따라 장치가 다르다는 점을 눈여겨보자. **깨울 대상이 정해져 있으면 래치, 기다리는 쪽이 누구인지 모르면 CV**다.

## 7 · PA3 관점에서

PA3에는 이런 기다림이 하나 있다. 백엔드가 풀을 seal하려는데 이전에 seal한 풀이 아직 비워지지 않았다면, 그 풀이 다 비워지기를 기다려야 한다.

| 이 문서 | PA3에서 |
|---|---|
| 조건은 CV 밖에 있다 (1절) | 기다리는 조건은 "이전 sealed 풀이 다 비워졌다"이고, 그 사실은 공유 메모리에 있다 |
| 조건 확인 → `Sleep` → 다시 확인 (2절) | 백엔드가 기다리는 루프의 모양 |
| 루프를 나오면 `CancelSleep` (2, 4절) | 루프를 나오는 모든 길에서 부른다. `ERROR`로 빠져나가는 길도 포함이다 |
| 조건을 바꾸고 → 락을 풀고 → broadcast (5절) | worker는 풀을 다 비웠다고 적은 **뒤에** 알린다 |
| CV에서 자는 프로세스는 취소할 수 있다 (4절) | worker가 멈춰 있어 백엔드가 오래 기다리게 되어도 `Ctrl-C`로 빠져나올 수 있다 |
| `wait_event_info` (4절) | 기다리는 백엔드도 `pg_stat_activity`에서 무엇을 기다리는지 보인다 |
| 깨울 대상이 정해져 있으면 래치, 모르면 CV (6절) | 백엔드가 worker를 깨울 때와 worker가 백엔드에게 알릴 때, 각각 이 기준으로 고른다 |

!!! question "생각해 볼 거리"
    * 2절의 루프를 `while` 대신 `if`로 쓰면(조건이 거짓이면 한 번 자고, 깨어나면 조건이 참이라고 믿고 진행하면) 어떤 경우에 틀릴까? 3절과 4절에서 "깨어났지만 조건은 아직 거짓"일 수 있는 경우를 모두 찾아보자.
    * 5절에서 checkpointer가 순서를 바꿔 broadcast를 먼저 하고 그 다음에 `ckpt_started`를 올리면, 기다리는 백엔드는 어떻게 될까?
    * PA3에서는 백엔드가 하나뿐이라 이 CV에서 기다리는 프로세스도 많아야 하나다. 그렇다면 worker가 그 백엔드의 proc 번호를 받아 래치를 직접 올리는 방식으로도 만들 수 있다. CV를 쓰는 쪽이 나은 점은 무엇일까? 백엔드가 여럿이 되면 두 방식은 어떻게 달라질까?
