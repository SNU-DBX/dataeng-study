# 05 · 래치

!!! abstract 목표
    "일이 생길 때까지 자다가, 일이 생기면 곧바로 깨어난다"를 구현하는 장치인 래치(latch)를 이해한다. 세 가지 연산, 깨우기 신호를 잃지 않는 루프의 순서, 깨우는 쪽이 지켜야 하는 순서, 그리고 타임아웃과 폴링의 자리를 본다.

## 1 · 문제 — 기다리는 방법

서버 뒤에서 도는 프로세스는 대부분의 시간을 "할 일이 생기기를 기다리며" 보낸다. 가장 단순한 방법은 주기적으로 깨어나 확인하는 것, 즉 폴링이다.

```c
for (;;)
{
	if (work_to_do)
		do_work();
	pg_usleep(100000L);		/* 0.1초 */
}
```

이 방법에는 피할 수 없는 tradeoff가 있다. 주기를 길게 잡으면 일이 생긴 뒤 알아채기까지 오래 걸리고, 짧게 잡으면 할 일이 없는데도 계속 깨어나 CPU를 쓴다. 원하는 것은 둘 다, 즉 **일이 없으면 한 번도 깨어나지 않고, 일이 생기면 즉시 깨어나는 것**이다. 그러려면 일을 만든 쪽이 자는 쪽을 깨워 주어야 한다.

래치가 그 장치다. 헤더 파일의 첫 주석이 동기를 설명한다.

```c title="src/include/storage/latch.h"
/*
 * ...
 * A latch is a boolean variable, with operations that let processes sleep
 * until it is set. A latch can be set from another process, or a signal
 * handler within the same process.
 *
 * The latch interface is a reliable replacement for the common pattern of
 * using pg_usleep() or select() to wait until a signal arrives, where the
 * signal handler sets a flag variable. Because on some platforms an
 * incoming signal doesn't interrupt sleep, and even on platforms where it
 * does there is a race condition if the signal arrives just before
 * entering the sleep, the common pattern must periodically wake up and
 * poll the flag variable. ... Latches are designed to
 * overcome these limitations, allowing you to sleep without polling and
 * ensuring quick response to signals from other processes.
 * ...
 */
```

## 2 · 세 가지 연산

```c title="src/include/storage/latch.h"
/*
 * ...
 * There are three basic operations on a latch:
 *
 * SetLatch		- Sets the latch
 * ResetLatch	- Clears the latch, allowing it to be set again
 * WaitLatch	- Waits for the latch to become set
 * ...
 */
```

래치는 **불리언 값 하나**다. 올라가 있거나(set) 내려가 있다.

| 연산 | 누가 | 하는 일 |
|---|---|---|
| `SetLatch(latch)` | 누구나. 다른 프로세스도, 시그널 처리기도 | 래치를 올린다. 주인이 자고 있으면 깨운다 |
| `ResetLatch(latch)` | 주인만 | 래치를 내린다 |
| `WaitLatch(latch, ...)` | 주인만 | 래치가 올라갈 때까지 잔다. **이미 올라가 있으면 바로 돌아온다** |

모든 프로세스는 자기 래치를 하나 가지고 있다. 프로세스는 시작할 때 공유 메모리의 `PGPROC` 배열에서 자리 하나를 받는데([§01](01-signals-and-exit.md)의 6절), 래치는 그 구조체 안의 `procLatch`다. 프로세스 안에서는 전역 변수 `MyLatch`가 자기 래치를 가리키고, 자기 자리의 번호(**proc 번호**)는 `MyProcNumber`에 들어 있다. 래치가 공유 메모리에 있으므로, 다른 프로세스도 proc 번호만 알면 그 래치를 찾아 올릴 수 있다(4절).

불리언이라는 점이 중요하다. 래치는 **몇 번 올렸는지 세지 않는다.** 이미 올라가 있는 래치를 또 올려도 달라지는 것이 없다. 그러므로 래치가 전하는 뜻은 "일이 하나 생겼다"가 아니라 "**확인해 볼 것이 생겼을지도 모른다**"이다. 실제로 무슨 일이 있는지는 래치가 아니라 다른 곳, 대개 공유 메모리의 값에 적혀 있어야 하고, 깨어난 쪽이 그것을 직접 읽어 판단한다.

## 3 · ⭐️⭐️⭐️ 신호를 잃지 않는 순서

기다리는 쪽의 루프에는 정해진 모양이 있다.

```c title="src/include/storage/latch.h"
/*
 * ...
 * The correct pattern to wait for event(s) is:
 *
 * for (;;)
 * {
 *	   ResetLatch();
 *	   if (work to do)
 *		   Do Stuff();
 *	   WaitLatch();
 * }
 *
 * It's important to reset the latch *before* checking if there's work to
 * do. Otherwise, if someone sets the latch between the check and the
 * ResetLatch call, you will miss it and Wait will incorrectly block.
 * ...
 */
```

background writer의 주 루프가 이 모양이다([§09](09-bgwriter.md)에서 읽는다). 핵심은 **내리고(`ResetLatch`) → 확인하고 → 잔다(`WaitLatch`)** 의 순서다. 왜 이 순서여야 하는지는 순서를 바꿔 보면 드러난다. 확인을 먼저 하고 그 다음에 내리는 루프를 생각해 보자.

```text
   기다리는 쪽 (틀린 순서)                    깨우는 쪽
   ──────────────────────                    ────────
   if (work to do) → 없음
                                             공유 메모리에 일을 적는다
                                             SetLatch()            래치: 올라감
   ResetLatch()                              　                    래치: 내려감  ← 신호가 지워졌다
   WaitLatch() ... 잠듦
                                             (더 깨워 줄 사람이 없다)
```

확인과 `ResetLatch()` 사이에 도착한 신호를 `ResetLatch()`가 지워 버린다. 일은 공유 메모리에 적혀 있는데, 기다리는 쪽은 그것을 보지 못한 채 잠든다. 올바른 순서에서는 이런 틈이 없다.

```text
   기다리는 쪽 (올바른 순서)                  깨우는 쪽
   ────────────────────────                  ────────
   ResetLatch()                              　                    래치: 내려감
   if (work to do) → 없음
                                             공유 메모리에 일을 적는다
                                             SetLatch()            래치: 올라감
   WaitLatch() → 이미 올라가 있다. 바로 돌아온다
   ResetLatch()
   if (work to do) → 있음 → Do Stuff()
```

`ResetLatch()` **뒤에** 온 신호는 지워지지 않고 남아 있으므로 `WaitLatch()`가 곧바로 돌아온다. `ResetLatch()` **앞에** 온 신호는 지워지지만, 그 신호가 알리려던 일은 바로 다음의 확인에서 발견된다(깨우는 쪽이 일을 먼저 적고 래치를 올렸으므로). 어느 시점에 신호가 오든 놓치지 않는다.

헤더는 올바른 모양을 하나 더 든다.

```c title="src/include/storage/latch.h"
/*
 * ...
 * Another valid coding pattern looks like:
 *
 * for (;;)
 * {
 *	   if (work to do)
 *		   Do Stuff(); // in particular, exit loop if some condition satisfied
 *	   WaitLatch();
 *	   ResetLatch();
 * }
 *
 * ...
 * What must be avoided is placing any checks for asynchronous events after
 * WaitLatch and before ResetLatch, as that creates a race condition.
 * ...
 */
```

[§01](01-signals-and-exit.md)의 3절에서 본 launcher의 루프가 이쪽이었다. `WaitLatch()` 바로 다음에 `ResetLatch()`를 하고 루프의 처음으로 돌아가 확인한다. 두 모양에 공통된 규칙은 하나다. **`ResetLatch()`와 그 다음 `WaitLatch()` 사이에 확인이 있어야 한다.** 내린 뒤에 확인하지 않고 자면 안 된다.

## 4 · 깨우는 쪽의 순서

깨우는 쪽에도 지켜야 할 순서가 있다.

```c title="src/include/storage/latch.h"
/*
 * ...
 * To wake up the waiter, you must first set a global flag or something
 * else that the wait loop tests in the "if (work to do)" part, and call
 * SetLatch *after* that. SetLatch is designed to return quickly if the
 * latch is already set.
 * ...
 */
```

**일을 먼저 적고, 그 다음에 래치를 올린다.** 반대로 하면 기다리는 쪽이 깨어나 확인했을 때 아직 아무것도 적혀 있지 않아 다시 잠들고, 그 뒤에 적힌 일은 아무도 알려 주지 않는다.

[§03](03-spinlock.md)에서 본 체크포인트 요청의 뒷부분이 이 순서를 따른다. 스핀락 안에서 요청 플래그를 세운 **다음에** checkpointer의 래치를 올린다.

```c title="src/backend/postmaster/checkpointer.c — RequestCheckpoint()"
	SpinLockAcquire(&CheckpointerShmem->ckpt_lck);  /* ← 획득 */
	old_failed = CheckpointerShmem->ckpt_failed;
	old_started = CheckpointerShmem->ckpt_started;
	CheckpointerShmem->ckpt_flags |= (flags | CHECKPOINT_REQUESTED);  /* ← 플래그 수정 */
	SpinLockRelease(&CheckpointerShmem->ckpt_lck);  /* ← 해제 */

	/*
	 * Set checkpointer's latch to request checkpoint.  It's possible that the
	 * checkpointer hasn't started yet, so we will retry a few times if
	 * needed.  ...  The checkpointer should see the request
	 * when it does start, with or without the SetLatch().
	 */
	for (ntries = 0;; ntries++)
	{
		volatile PROC_HDR *procglobal = ProcGlobal;
		ProcNumber	checkpointerProc = procglobal->checkpointerProc;

		if (checkpointerProc == INVALID_PROC_NUMBER)
		{
			...
		}
		else
		{
			SetLatch(&GetPGProcByNumber(checkpointerProc)->procLatch);  /* ← 래치 올림 */
			/* notified successfully */
			break;
		}
		...
	}
```

눈여겨볼 점이 셋 있다.

1. **깨울 대상을 proc 번호로 찾는다.** checkpointer는 시작할 때 자기 번호를 공유 메모리에 적어 둔다(`ProcGlobal->checkpointerProc = MyProcNumber`). 백엔드는 그 번호로 `PGPROC`을 찾아(`GetPGProcByNumber()`) 그 안의 `procLatch`를 올린다. 백엔드가 background writer를 깨울 때도 같은 방식을 쓴다([§09](09-bgwriter.md)).
2. **대상이 아직 없을 수 있다.** 번호가 `INVALID_PROC_NUMBER`면 checkpointer가 아직 뜨지 않았거나 재시작 중이라는 뜻이다. 이때는 래치를 올릴 곳이 없다.
3. **그래도 요청은 사라지지 않는다.** 주석의 마지막 문장이다. 요청은 래치가 아니라 공유 메모리의 `ckpt_flags`에 적혀 있다. checkpointer는 뜨면 루프의 첫 바퀴에서 그것을 확인한다. 래치는 "지금 확인해 보라"고 재촉하는 수단일 뿐, 일 자체를 전달하는 수단이 아니다. 2절에서 말한 "래치는 확인해 볼 것이 생겼을지도 모른다는 뜻"이 여기서 값을 한다.

## 5 · `SetLatch()`의 구현

```c title="src/backend/storage/ipc/latch.c"
void
SetLatch(Latch *latch)
{
	...
	/*
	 * The memory barrier has to be placed here to ensure that any flag
	 * variables possibly changed by this process have been flushed to main
	 * memory, before we check/set is_set.
	 */
	pg_memory_barrier();

	/* Quick exit if already set */
	if (latch->is_set)
		return;

	latch->is_set = true;

	pg_memory_barrier();
	if (!latch->maybe_sleeping)
		return;

	...
	owner_pid = latch->owner_pid;
	if (owner_pid == 0)
		return;
	else if (owner_pid == MyProcPid)
		WakeupMyProc();
	else
		WakeupOtherProc(owner_pid);
	...
}
```

* 첫 줄의 **메모리 배리어**와 그 주석이 4절의 순서를 뒷받침한다. "이 프로세스가 바꾼 플래그 변수들"이 먼저 메모리에 반영된 뒤에 래치를 본다. [§02](02-critical-section.md)의 순서 문제가 여기서 실제로 다루어진다.
* 이미 올라가 있으면 바로 돌아온다. 그래서 `SetLatch()`는 여러 번 불러도 싸다.
* 올린 뒤에는 주인이 자고 있을 때만(`maybe_sleeping`) 실제로 깨운다. 깨우는 방법은 그 프로세스에 시그널을 보내는 것이다. 주인이 깨어서 일하는 중이면 `is_set`만 올려 두면 된다. 다음 `WaitLatch()`가 그것을 보고 바로 돌아온다.

`SetLatch()`는 오류를 내지 않고, 기다리지도 않는다. 그래서 시그널 처리기 안에서도 부를 수 있다. [§01](01-signals-and-exit.md)의 `die`가 플래그를 세운 뒤 `SetLatch(MyLatch)`를 부른 것이 4절의 순서 그대로다. 시그널 처리기가 "깨우는 쪽", 주 루프가 "기다리는 쪽"이다.

## 6 · `WaitLatch()`의 인자

```c title="src/backend/storage/ipc/latch.c"
/*
 * Wait for a given latch to be set, or for postmaster death, or until timeout
 * is exceeded. 'wakeEvents' is a bitmask that specifies which of those events
 * to wait for. If the latch is already set (and WL_LATCH_SET is given), the
 * function returns immediately.
 *
 * The "timeout" is given in milliseconds. It must be >= 0 if WL_TIMEOUT flag
 * is given.  ...  Note that some extra overhead
 * is incurred when WL_TIMEOUT is given, so avoid using a timeout if possible.
 * ...
 * Returns bit mask indicating which condition(s) caused the wake-up. Note
 * that if multiple wake-up conditions are true, there is no guarantee that
 * we return all of them in one call, but we will return at least one.
 */
int
WaitLatch(Latch *latch, int wakeEvents, long timeout,
		  uint32 wait_event_info)
```

| 인자 | 뜻 |
|---|---|
| `latch` | 자기 래치. 대개 `MyLatch` |
| `wakeEvents` | 깨어날 조건의 비트 조합. `WL_LATCH_SET`(래치가 올라감), `WL_TIMEOUT`(시간이 지남), `WL_EXIT_ON_PM_DEATH`(postmaster가 죽으면 이 프로세스도 종료) |
| `timeout` | `WL_TIMEOUT`을 줄 때의 시간(ms) |
| `wait_event_info` | 자는 동안 `pg_stat_activity`의 `wait_event_type`·`wait_event`에 보일 값 |

반환값은 깨어난 이유의 비트 조합이다. `rc & WL_LATCH_SET`이면 래치 때문에, `rc & WL_TIMEOUT`이면 시간이 다 되어 깨어난 것이다.

마지막 인자에 대해 한 가지 알아 둘 것이 있다. [§01](01-signals-and-exit.md)의 launcher 루프에 나온 `WAIT_EVENT_LOGICAL_LAUNCHER_MAIN` 같은 이름은 서버의 고정 목록(`wait_event_names.txt`)에 있는 것이다. [§04](04-lwlock.md)의 LWLock 이름처럼, 새 이름을 더하려면 그 목록을 고쳐야 한다. 목록을 고칠 수 없는 코드를 위해 `PG_WAIT_EXTENSION`이라는 값이 마련되어 있다. 이것을 넘기면 자는 동안 `wait_event_type = 'Extension'`, `wait_event = 'Extension'`으로 보인다.

## 7 · 타임아웃과 폴링의 자리

래치가 있으면 타임아웃은 필요 없을 것 같지만, 실제 코드는 대부분 `WL_TIMEOUT`을 함께 준다. 이유는 둘이다.

**안전망.** 깨우기 신호가 어떤 이유로든 오지 않았을 때 영원히 잠들지 않게 한다. background writer는 할 일이 없어 길게 잘 때에도 10초의 타임아웃을 둔다([§09](09-bgwriter.md)). 그 주석이 이유를 밝힌다. "we mitigate any possible consequences of a missed wakeup by not hibernating forever". 4절에서 본 것처럼 깨울 대상이 아직 없어 래치를 올리지 못하는 순간도 있다.

**알려 줄 사람이 없는 조건.** 기다리는 조건을 바꾸는 쪽이 래치를 올려 주지 않는 경우다. 예를 들어 "어떤 프레임의 핀이 0이 되기"를 기다린다고 하자. 핀을 푸는 코드(`UnpinBuffer()`)는 서버의 모든 곳에서 불리고, 풀 때마다 "혹시 누가 기다리나"를 확인하게 하려면 그 경로를 고쳐야 한다. 이럴 때는 짧은 타임아웃으로 `WaitLatch()`를 부르고 깨어날 때마다 조건을 다시 확인하는 것이 현실적인 선택이다. 폴링이지만 `pg_usleep()`보다 낫다. 자는 동안에도 `SIGTERM`(`die`가 래치를 올린다)과 postmaster의 죽음에는 즉시 반응하기 때문이다.

```c
/* 조건을 알려 줄 사람이 없을 때의 폴링 */
for (;;)
{
	if (condition)
		break;
	(void) WaitLatch(MyLatch, WL_LATCH_SET | WL_TIMEOUT | WL_EXIT_ON_PM_DEATH,
					 10L, PG_WAIT_EXTENSION);
	ResetLatch(MyLatch);
	CHECK_FOR_INTERRUPTS();
}
```

!!! note "이유 없이 깨어나는 것은 정상이다"
    `procLatch`는 프로세스의 **유일한** 래치이고, 여러 용도가 함께 쓴다. 시그널 처리기도, condition variable([§06](06-condition-variable.md))도, 다른 프로세스의 낡은 proc 번호도 이 래치를 올릴 수 있다. 그러므로 `WaitLatch()`가 돌아왔다는 사실만으로 "내가 기다리던 일이 일어났다"고 판단해서는 안 된다. 깨어나면 항상 조건을 다시 확인한다. 3절의 루프가 그렇게 생긴 이유다.

## 8 · PA3 관점에서

| 이 문서 | PA3에서 |
|---|---|
| 내리고 → 확인하고 → 잔다 (3절) | worker의 주 루프. 확인하는 것은 "비울 sealed 풀이 있는가"다 |
| 일을 먼저 적고 래치를 올린다 (4절) | 백엔드는 seal을 마치고 공유 메모리에 적은 **뒤에** worker를 깨워야 한다 |
| proc 번호로 대상을 찾는다 (4절) | 백엔드가 worker를 깨우려면 worker의 proc 번호를 알아야 한다. worker가 아직 뜨지 않았을 때 생긴 일도 사라지면 안 된다 |
| 안전망으로서의 타임아웃 (7절) | worker가 재시작하는 사이처럼 깨우는 신호를 놓칠 수 있는 때가 있다 |
| 알려 줄 사람이 없는 조건 (7절) | worker가 다른 프로세스의 핀이 빠지기를 기다려야 할 때 |
| `PG_WAIT_EXTENSION` (6절) | 직접 만든 worker가 자는 동안에도 `pg_stat_activity`에서 그 모습을 볼 수 있다 |

!!! question "생각해 볼 거리"
    * worker의 주 루프가 "sealed 풀이 있으면 비운다"를 `if`가 아니라 `while`로 확인한다면(비우고 나서 또 확인), `if`일 때와 무엇이 달라질까? 3절의 올바른 순서에서는 `if`여도 일을 놓치지 않는다. 그 이유를 설명해 보자.
    * 4절에서 깨우는 쪽이 순서를 바꿔 `SetLatch()`를 먼저 하고 플래그를 나중에 세우면, 구체적으로 어떤 순서에서 일이 영원히 처리되지 않을까? 기다리는 쪽이 타임아웃을 두었다면 결과가 어떻게 달라질까?
    * 7절의 폴링 루프에서 `ResetLatch(MyLatch)`를 빼면 어떤 일이 생길까? (힌트: 누군가 래치를 한 번 올린 뒤의 `WaitLatch()`는 어떻게 동작하는가?)
