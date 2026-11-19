# 09 · Background writer

!!! abstract 목표
    PostgreSQL이 이미 가지고 있는 "뒤에서 dirty 페이지를 써 주는 프로세스"인 background writer의 구조를 읽는다. 주 루프의 모양, 일이 없을 때 자는 방법, 백엔드가 그것을 깨우는 방법, 오류와 종료를 다루는 방법을 본다. Part I에서 따로따로 본 장치들(시그널 처리, 스핀락, 래치)이 프로세스 하나 안에서 함께 쓰이는 모습이기도 하다. PA3의 flush worker가 같은 구조를 가진다.

## 1 · 왜 있는가

[PA2 §08](../pa2-study/08-buffer-alloc.md)에서 본 것처럼, 백엔드가 새 페이지를 올리려는데 희생양으로 고른 프레임이 dirty면 **그 백엔드가 직접** 디스크에 써야 한다(`GetVictimBuffer()` 안의 `FlushBuffer()`). 쿼리를 실행하던 프로세스가 남이 고친 페이지를 쓰느라 멈추는 것이다.

Background writer(이하 bgwriter)는 이 일을 미리 대신 해 두는 프로세스다.

```text title="src/backend/storage/buffer/README"
The background writer is designed to write out pages that are likely to be
recycled soon, thereby offloading the writing work from active backends.
To do this, it scans forward circularly from the current position of
nextVictimBuffer (which it does not change!), looking for buffers that are
dirty and not pinned nor marked with a positive usage count.  It pins,
writes, and releases any such buffer.
```

클럭 스윕의 시곗바늘(`nextVictimBuffer`)보다 조금 앞을 훑으면서, 곧 희생양이 될 dirty 페이지를 써서 clean하게 만들어 둔다. 그러면 백엔드가 그 프레임에 도착했을 때는 쓰지 않고 바로 가져갈 수 있다. 이 훑기를 한 번 하는 함수가 `BgBufferSync()`다([PA2 Phase 2](../pa2-spec/phase2.md)에서 0번 풀만 보도록 손댄 함수다).

"쓰는 일을 쿼리를 실행하는 프로세스에서 떼어 낸다"는 생각은 PA3의 flush worker와 같다. 다른 것은 무엇을 쓰느냐뿐이다. bgwriter는 곧 교체될 프레임 몇 개를, flush worker는 sealed 풀 전체를 쓴다.

## 2 · ⭐️⭐️⭐️ 주 루프

bgwriter는 [§08](08-postgres-processes.md)에서 본 보조 프로세스이고, 시작 함수는 `BackgroundWriterMain()`이다. 초기화를 마치면 끝나지 않는 루프에 들어간다. 부가적인 일을 걷어 내면 루프의 뼈대는 다음과 같다.

```c title="src/backend/postmaster/bgwriter.c — BackgroundWriterMain()"
	for (;;)
	{
		bool		can_hibernate;
		int			rc;

		/* Clear any already-pending wakeups */
		ResetLatch(MyLatch);

		ProcessMainLoopInterrupts();

		/*
		 * Do one cycle of dirty-buffer writing.
		 */
		can_hibernate = BgBufferSync(&wb_context);

		/* Report pending statistics to the cumulative stats system */
		pgstat_report_bgwriter();
		...

		/*
		 * Sleep until we are signaled or BgWriterDelay has elapsed.
		 */
		rc = WaitLatch(MyLatch,
					   WL_LATCH_SET | WL_TIMEOUT | WL_EXIT_ON_PM_DEATH,
					   BgWriterDelay /* ms */ , WAIT_EVENT_BGWRITER_MAIN);
		...
	}
```

한 바퀴는 네 단계다.

| 단계 | 코드 | 하는 일 |
|---|---|---|
| 1 | `ResetLatch(MyLatch)` | 지금까지 온 "깨어나라" 신호를 지운다 |
| 2 | `ProcessMainLoopInterrupts()` | 설정 다시 읽기, 종료 요청 등 밀린 요청을 처리한다 (5절) |
| 3 | `BgBufferSync()` 등 | **할 일을 한다** |
| 4 | `WaitLatch(..., BgWriterDelay, ...)` | 신호가 오거나 `bgwriter_delay`(기본 200 ms)가 지날 때까지 잔다 |

1단계와 4단계는 [§05](05-latch.md)의 3절에서 본 **내리고(`ResetLatch`) → 확인하고 → 잔다(`WaitLatch`)** 의 모양 그대로다. 일하는 도중에 온 신호는 지워지지 않고 남아 있어서 `WaitLatch()`가 곧바로 돌아온다. 그래서 신호를 놓치고 잠드는 일이 없다.

`WaitLatch()`의 두 번째 인자는 깨어날 조건들이다. `WL_LATCH_SET`과 `WL_TIMEOUT`은 [§05](05-latch.md)에서 보았다. `WL_EXIT_ON_PM_DEATH`는 조건이라기보다 안전장치로, 자는 동안 **postmaster가 죽으면 이 프로세스도 즉시 종료**하게 한다. 부모 없이 남은 자식이 공유 메모리를 계속 건드리지 않게 하기 위한 것으로, 백그라운드 프로세스의 `WaitLatch()`에는 거의 항상 붙는다.

마지막 인자 `WAIT_EVENT_BGWRITER_MAIN`은 자는 동안 `pg_stat_activity`의 `wait_event`에 보일 이름이다. [§08](08-postgres-processes.md)의 출력에서 bgwriter가 `Activity | BgwriterMain`으로 보인 것이 이 `WaitLatch()`에서 자고 있었기 때문이다.

## 3 · 일이 없으면 길게 잔다 — hibernate

bgwriter는 200 ms마다 깨어난다. 서버가 아무 일도 하지 않을 때에도 초당 5번 깨어나는 것은 낭비다. 그래서 할 일이 없다고 판단되면 훨씬 길게 잔다. 위 루프에서 생략한 뒷부분이다.

```c title="src/backend/postmaster/bgwriter.c — BackgroundWriterMain()"
		/*
		 * If no latch event and BgBufferSync says nothing's happening, extend
		 * the sleep in "hibernation" mode, where we sleep for much longer
		 * than bgwriter_delay says.  Fewer wakeups save electricity.  When a
		 * backend starts using buffers again, it will wake us up by setting
		 * our latch.
		 */
		if (rc == WL_TIMEOUT && can_hibernate && prev_hibernate)
		{
			/* Ask for notification at next buffer allocation */
			StrategyNotifyBgWriter(MyProcNumber);
			/* Sleep ... */
			(void) WaitLatch(MyLatch,
							 WL_LATCH_SET | WL_TIMEOUT | WL_EXIT_ON_PM_DEATH,
							 BgWriterDelay * HIBERNATE_FACTOR,
							 WAIT_EVENT_BGWRITER_HIBERNATE);
			/* Reset the notification request in case we timed out */
			StrategyNotifyBgWriter(-1);
		}

		prev_hibernate = can_hibernate;
```

`BgBufferSync()`는 "최근에 버퍼 할당이 없었고 더 쓸 것도 없다"면 `true`를 돌려준다. 두 바퀴 연속으로 그랬다면 `BgWriterDelay * HIBERNATE_FACTOR`, 즉 200 ms × 50 = 10초 동안 잔다.

그런데 그 10초 사이에 백엔드가 다시 버퍼를 쓰기 시작하면 bgwriter는 바로 일을 시작해야 한다. 그래서 잠들기 전에 **"다음에 누가 버퍼를 할당하면 나를 깨워 달라"** 는 요청을 남긴다. `StrategyNotifyBgWriter(MyProcNumber)`가 그것이다.

## 4 · ⭐️⭐️⭐️ 백엔드가 bgwriter를 깨우는 방법

요청을 남기는 쪽(bgwriter)과 깨우는 쪽(백엔드)의 코드는 모두 `freelist.c`에 있다.

```c title="src/backend/storage/buffer/freelist.c"
void
StrategyNotifyBgWriter(int bgwprocno)
{
	/*
	 * We acquire buffer_strategy_lock just to ensure that the store appears
	 * atomic to StrategyGetBuffer.  The bgwriter should call this rather
	 * infrequently, so there's no performance penalty from being safe.
	 */
	SpinLockAcquire(&StrategyControl->buffer_strategy_lock);
	StrategyControl->bgwprocno = bgwprocno;
	SpinLockRelease(&StrategyControl->buffer_strategy_lock);
}
```

bgwriter는 **자기의 proc 번호**를 공유 메모리(`StrategyControl->bgwprocno`)에 적는다. [§05](05-latch.md)에서 본 대로, proc 번호만 알면 누구든 그 프로세스의 래치(`procLatch`)를 찾아 올릴 수 있다. checkpointer가 자기 번호를 `ProcGlobal->checkpointerProc`에 적어 두던 것과 같은 방식이다.

백엔드는 희생양 프레임을 고를 때마다(`StrategyGetBuffer()`) 그 번호를 확인한다.

```c title="src/backend/storage/buffer/freelist.c — StrategyGetBuffer()"
	bgwprocno = INT_ACCESS_ONCE(StrategyControl->bgwprocno);
	if (bgwprocno != -1)
	{
		/* reset bgwprocno first, before setting the latch */
		StrategyControl->bgwprocno = -1;

		/*
		 * Not acquiring ProcArrayLock here which is slightly icky. It's
		 * actually fine because procLatch isn't ever freed, so we just can
		 * potentially set the wrong process' (or no process') latch.
		 */
		SetLatch(&ProcGlobal->allProcs[bgwprocno].procLatch);
	}
```

번호가 -1이 아니면 요청이 있다는 뜻이다. 요청을 지우고(-1), 그 번호의 `PGPROC`을 찾아 래치를 올린다. 전체 흐름은 다음과 같다.

```text
   bgwriter                               공유 메모리                      백엔드
   ────────                               ──────────                      ──────
   할 일이 없다
   StrategyNotifyBgWriter(MyProcNumber) ─▶ bgwprocno = 7
   WaitLatch(10초) ... 잠듦
                                                                          INSERT ... 새 프레임이 필요
                                                                          StrategyGetBuffer()
                                           bgwprocno == 7 ◀────────────── 읽는다
                                           bgwprocno = -1 ◀────────────── 요청을 지운다
                                           allProcs[7].procLatch ◀─────── SetLatch()
   깨어남 ◀─────────────────────────────── (래치가 올라감)
   StrategyNotifyBgWriter(-1)
   루프의 처음으로: ResetLatch → BgBufferSync → ...
```

이 패턴에서 눈여겨볼 점이 세 가지 있다.

1. **깨우는 쪽은 기다리지 않는다.** `SetLatch()`는 신호를 올리고 바로 돌아온다. 백엔드는 bgwriter가 실제로 깨어났는지, 일을 했는지 확인하지 않고 자기 일을 계속한다.
2. **깨울 대상을 공유 메모리에 적힌 번호로 찾는다.** 백엔드는 bgwriter의 pid를 모른다. 알 필요도 없다. 깨워 달라는 쪽이 자기 번호를 적어 두면 된다.
3. **번호가 낡았을 수 있다.** 코드의 주석이 말하듯, bgwriter가 번호를 적어 둔 채 죽으면 그 `PGPROC` 자리는 나중에 다른 프로세스가 쓰게 되고, 백엔드는 엉뚱한 프로세스의 래치를 올릴 수 있다. `procLatch`는 공유 메모리에 고정되어 있어서 이것 때문에 서버가 망가지지는 않는다. 엉뚱한 프로세스가 한 번 쓸데없이 깨어날 뿐이다. 래치는 "이유 없이 깨어나는 것"을 허용하도록 설계되어 있고, 그래서 깨어난 쪽은 항상 **할 일이 정말 있는지 스스로 다시 확인**한다(2절 루프의 3단계).

## 5 · 시그널과 종료

`BackgroundWriterMain()`은 루프에 들어가기 전에 시그널 처리기를 정한다.

```c title="src/backend/postmaster/bgwriter.c — BackgroundWriterMain()"
	pqsignal(SIGHUP, SignalHandlerForConfigReload);
	pqsignal(SIGINT, SIG_IGN);
	pqsignal(SIGTERM, SignalHandlerForShutdownRequest);
```

두 처리기는 놀랄 만큼 짧다.

```c title="src/backend/postmaster/interrupt.c"
void
SignalHandlerForConfigReload(SIGNAL_ARGS)
{
	ConfigReloadPending = true;
	SetLatch(MyLatch);
}

void
SignalHandlerForShutdownRequest(SIGNAL_ARGS)
{
	ShutdownRequestPending = true;
	SetLatch(MyLatch);
}
```

**처리기는 표시만 하고, 자기 래치를 올려 주 루프를 깨운다.** 실제 일은 루프의 2단계에서 한다.

```c title="src/backend/postmaster/interrupt.c"
void
ProcessMainLoopInterrupts(void)
{
	...
	if (ConfigReloadPending)
	{
		ConfigReloadPending = false;
		ProcessConfigFile(PGC_SIGHUP);
	}

	if (ShutdownRequestPending)
		proc_exit(0);
}
```

[§01](01-signals-and-exit.md)의 2절에서 본 방식 그대로다. 처리기에서는 플래그만 세우고, 프로세스가 **안전한 지점**(루프의 맨 앞)에 왔을 때 처리한다. 자고 있었다면 `SetLatch(MyLatch)`가 `WaitLatch()`를 깨워 곧바로 그 지점으로 가게 한다. 다른 것은 이름뿐이다. 백엔드와 launcher는 `die`와 `CHECK_FOR_INTERRUPTS()`를 쓰고, bgwriter는 자기 플래그(`ShutdownRequestPending`)와 `ProcessMainLoopInterrupts()`를 쓴다. 종료 요청을 받은 bgwriter는 `proc_exit(0)`으로 끝난다.

## 6 · 오류가 나면

bgwriter가 일하다가 `ereport(ERROR, ...)`를 만나면 어떻게 될까? 예를 들어 디스크가 가득 차서 쓰기가 실패한 경우다. `BackgroundWriterMain()`은 루프 앞에 오류가 났을 때 돌아올 자리를 만들어 둔다.

```c title="src/backend/postmaster/bgwriter.c — BackgroundWriterMain()"
	if (sigsetjmp(local_sigjmp_buf, 1) != 0)
	{
		...
		/* Report the error to the server log */
		EmitErrorReport();

		/*
		 * These operations are really just a minimal subset of
		 * AbortTransaction().  We don't have very many resources to worry
		 * about in bgwriter, but we do have LWLocks, buffers, and temp files.
		 */
		LWLockReleaseAll();
		ConditionVariableCancelSleep();
		pgaio_error_cleanup();
		UnlockBuffers();
		ReleaseAuxProcessResources(false);
		AtEOXact_Buffers(false);
		...
		/*
		 * Sleep at least 1 second after any error.  A write error is likely
		 * to be repeated, and we don't want to be filling the error logs as
		 * fast as we can.
		 */
		pg_usleep(1000000L);
	}

	/* We can now handle ereport(ERROR) */
	PG_exception_stack = &local_sigjmp_buf;
```

[§01](01-signals-and-exit.md)의 4절에서 본 대로 `ereport(ERROR)`를 부르면 실행이 `PG_exception_stack`이 가리키는 `sigsetjmp()` 자리로 건너뛴다. 백엔드에서는 그 자리가 "쿼리를 실패시키고 트랜잭션을 abort한 뒤 다음 쿼리를 기다리는 곳"이다. bgwriter에는 트랜잭션이 없으므로 그 일을 직접 한다. 오류가 난 순간에 쥐고 있던 것들, 즉 LWLock(`LWLockReleaseAll()`. 버퍼의 내용 락도 LWLock이므로 여기서 풀린다)과 핀(`ReleaseAuxProcessResources()`)을 풀고, 1초 쉰 뒤, 아래로 내려가 다시 루프에 들어간다. **bgwriter는 오류가 나도 죽지 않는다.**

이 정리 목록은 "오류로 빠져나갈 때 무엇을 치워야 하는가"의 목록이기도 하다. 버퍼를 다루는 프로세스가 오류 지점에서 쥐고 있을 수 있는 것은 LWLock, 핀, condition variable의 대기 등록이다. 스핀락은 이 목록에 없다. 스핀락을 쥔 채로는 애초에 오류를 내서는 안 되기 때문이다([§03](03-spinlock.md)의 규율).

## 7 · PA3 관점에서

flush worker는 bgwriter의 구조를 거의 그대로 가진다.

| | Background writer | PA3 flush worker |
|---|---|---|
| 쓰는 대상 | 곧 희생양이 될 프레임 일부 | sealed 풀의 dirty 페이지 전부 |
| 주 루프 | `ResetLatch` → 일 → `WaitLatch` | 같은 모양이다 |
| 평소에 깨어나는 계기 | 주기(200 ms) | 백엔드가 풀을 seal했을 때 |
| 깨울 대상을 찾는 방법 | 공유 메모리의 `bgwprocno` | 백엔드에게도 worker를 찾을 방법이 필요하다 |
| 프로세스 종류 | 보조 프로세스 | background worker ([§10](10-registering-a-worker.md)) |
| `ERROR`가 나면 | 정리하고 루프로 복귀 | 프로세스가 끝나고 postmaster가 다시 띄운다 ([§10](10-registering-a-worker.md)) |

마지막 두 줄이 다르다. flush worker는 보조 프로세스가 아니라 background worker로 만들기 때문이다. 다음 문서에서 그 차이를 본다.

!!! question "생각해 볼 거리"
    * bgwriter는 hibernate에서 깨어난 직후 `StrategyNotifyBgWriter(-1)`로 요청을 스스로 지운다. 백엔드가 이미 지웠을 텐데 왜 또 지울까? (힌트: `WaitLatch()`가 돌아오는 이유는 하나가 아니다.)
    * 4절의 백엔드 코드는 `bgwprocno`를 스핀락 없이 읽는다. bgwriter가 번호를 쓰는 순간과 겹치면 어떤 일이 생길 수 있을까? 최악의 경우는 무엇이고, 그것이 왜 받아들일 만한가?
    * bgwriter가 주기 없이 **오직 래치로만** 깨어나도록 바꾼다면, 백엔드는 언제 래치를 올려야 할까? 매번 올리면 어떤 비용이 생길까?
