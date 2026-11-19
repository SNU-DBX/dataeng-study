# 01 · 시그널, 오류, 종료

!!! abstract 목표
    PostgreSQL의 프로세스가 바깥에서 온 요청을 받는 방법과, 오류를 만났을 때와 끝날 때 일어나는 일을 이해한다. 먼저 시그널이 무엇이고 처리기가 왜 조심스러워야 하는지를 보고, 시그널을 안전한 지점에서 처리하는 방법(`die`, `CHECK_FOR_INTERRUPTS()`), `ERROR`·`FATAL`·`PANIC`의 차이, 프로세스 하나의 종료와 서버 전체 재시작의 차이, 그리고 프로세스가 나가면서 공유 메모리에 남긴 것을 치우는 방법을 본다. 뒤의 모든 문서가 이 내용을 바탕으로 한다.

!!! note "이 문서에 나오는 프로세스들"
    [PA2 §02](../pa2-study/02-shared-memory.md)에서 본 것처럼 PostgreSQL 서버는 프로세스 여러 개로 이루어져 있다. **postmaster**가 먼저 뜨고, 클라이언트의 쿼리를 처리하는 **백엔드**와 뒤에서 도는 프로세스들(checkpointer, background writer 등)을 `fork()`로 만든다. 모두 같은 공유 메모리를 본다.

    이 문서의 예에는 뒤에서 도는 프로세스 가운데 **logical replication launcher**가 자주 나온다. 지금은 "서버가 켜져 있는 동안 뒤에서 도는 프로세스 하나"라고만 알아 두면 된다. 이런 프로세스들의 종류와 만들어지는 방법은 [§08](08-postgres-processes.md)–[§10](10-registering-a-worker.md)에서 다룬다.

## 1 · 시그널이란 { #what-is-a-signal }

**시그널(signal)** 은 커널이 프로세스에게 전하는 아주 짧은 알림이다. 담긴 내용은 "몇 번 시그널이 왔다"는 번호 하나뿐이다. 다른 프로세스가 보낼 수도 있고([`kill(2)`](https://man7.org/linux/man-pages/man2/kill.2.html) 시스템 콜, 셸의 `kill` 명령), 커널이 스스로 보낼 수도 있다. 잘못된 주소를 건드리면 `SIGSEGV`가, 자식 프로세스가 끝나면 부모에게 `SIGCHLD`가 온다.

```shell
kill -TERM 1294030        # 1294030번 프로세스에게 SIGTERM을 보낸다
kill -15 1294030          # 같은 뜻. 이름 대신 번호로
kill -l 15
# TERM
```

### 1.1 · 받은 프로세스가 하는 일

시그널마다 **기본 동작**이 정해져 있다. 대부분은 "프로세스를 끝낸다"이고, 몇몇은 "무시한다", "멈춘다", "다시 움직인다"이다. 프로세스는 시그널마다 이 기본 동작을 바꿀 수 있다. 무시하게 하거나(`SIG_IGN`), 자기 함수, 즉 **시그널 처리기(signal handler)** 를 부르게 하는 것이다.

예외가 둘 있다. `SIGKILL`과 `SIGSTOP`은 처리기를 달 수도, 무시할 수도 없다. 프로세스의 코드는 한 줄도 실행되지 않고 커널이 곧바로 끝내거나 멈춘다. 그래서 `kill -9`로 죽은 프로세스는 **아무것도 정리하지 못한다**(5절).

PA3에서 만나는 시그널은 다음과 같다. 번호는 리눅스(x86-64, arm64) 기준이다.

| 시그널 | 번호 | 기본 동작 | PostgreSQL에서의 쓰임 |
|---|---|---|---|
| `SIGHUP` | 1 | 끝낸다 | "설정 파일을 다시 읽어라". `pg_ctl reload`가 보낸다 |
| `SIGINT` | 2 | 끝낸다 | 백엔드에게는 "지금 쿼리를 취소하라"(`pg_cancel_backend()`, psql의 `Ctrl-C`). postmaster에게는 fast shutdown 요청이다(`pg_ctl stop`의 기본) |
| `SIGQUIT` | 3 | 끝낸다(+코어 덤프) | "정리 없이 당장 나가라". crash가 났을 때나 `pg_ctl stop -m immediate`에서 postmaster가 자식들에게 보낸다 |
| `SIGKILL` | 9 | 끝낸다 (바꿀 수 없음) | PostgreSQL은 거의 쓰지 않는다. 실험에서 crash를 만들 때 쓴다 |
| `SIGUSR1` | 10 | 끝낸다 | 정해진 뜻이 없는 "사용자용" 시그널이다. PostgreSQL은 프로세스끼리 여러 종류의 요청을 전하는 데 쓴다 |
| `SIGTERM` | 15 | 끝낸다 | "끝내라". fast shutdown에서 postmaster가 자식들에게 보낸다. `pg_terminate_backend()`도 이것이다 |
| `SIGCHLD` | 17 | 무시한다 | 자식이 끝나면 커널이 부모에게 보낸다. postmaster가 자식의 exit code를 거두는 계기다(5절) |
| `SIGCONT` | 18 | 다시 움직인다 | 멈춘 프로세스를 다시 움직인다 |
| `SIGSTOP` | 19 | 멈춘다 (바꿀 수 없음) | PostgreSQL은 쓰지 않는다. 실험에서 worker를 멈춰 둘 때 쓴다 |

기본 동작이 "끝낸다"인 시그널이 많은데, PostgreSQL의 프로세스는 거의 모든 시그널에 처리기를 달아 기본 동작이 일어나지 않게 한다. 프로세스가 끝날지는 처리기와 그 뒤의 코드가 정한다.

### 1.2 · 처리기는 아무 데서나 끼어든다

처리기는 평범한 C 함수다. 도착한 시그널의 번호를 `int` 인자 하나로 받고, 돌려주는 값은 없다. 어느 시그널에 어느 함수를 처리기로 쓸지는 [`sigaction(2)`](https://man7.org/linux/man-pages/man2/sigaction.2.html)로 커널에 등록한다. PostgreSQL에서는 이것을 감싼 `pqsignal()`을 쓴다.

```c title="src/include/port.h"
extern void pqsignal(int signo, pqsigfunc func);
```

| 인자 | 뜻 |
|---|---|
| `signo` | 어느 시그널에 대한 등록인가. `SIGTERM`, `SIGHUP` 등 |
| `func` | 그 시그널이 왔을 때 **부를 함수**, 즉 처리기다. 함수 대신 `SIG_IGN`(무시한다)이나 `SIG_DFL`(기본 동작으로 되돌린다)을 줄 수도 있다 |

사용하는 모양은 다음과 같다.

```c
pqsignal(SIGTERM, foo);        /* SIGTERM이 오면 foo()를 부른다 */
pqsignal(SIGHUP, SIG_IGN);     /* SIGHUP은 무시한다 */
```

이름 뒤에 괄호가 없다는 점에 주의하자. 지금 `foo()`를 부르는 것이 아니라, 나중에 불러 달라고 **함수의 주소를 넘기는** 것이다.

`pqsignal()`의 안은 받은 두 인자를 `sigaction()`에 넘기는 것이 거의 전부다.

```c title="src/port/pqsignal.c"
void
pqsignal(int signo, pqsigfunc func)
{
	struct sigaction act;
	...
	act.sa_handler = func;
	sigemptyset(&act.sa_mask);
	act.sa_flags = SA_RESTART;
	...
	if (sigaction(signo, &act, NULL) < 0)
		Assert(false);			/* probably indicates coding error */
}
```

`act.sa_handler = func`가 "이 함수를 처리기로 쓰겠다"이고, `sigaction(signo, &act, NULL)`이 "`signo` 시그널에 대해 그렇게 등록해 달라"는 커널에 대한 요청이다. 이 호출 뒤로는 그 시그널이 와도 기본 동작이 일어나지 않고, 대신 `func`가 실행된다. (실제 코드는 생략한 부분에서 `func`를 얇은 함수로 한 번 감싸서 등록한다. 시그널이 오면 결국 `func`가 불린다는 점은 같다.)

시그널이 오면 커널은 프로세스를 **실행하던 명령어에서 멈추고** 등록된 처리기를 부른다. 처리기가 돌아오면 멈췄던 자리에서 이어서 실행한다. 프로세스의 입장에서는 코드의 아무 두 줄 사이에 함수 호출이 하나 끼어드는 셈이다.

```text
   주 코드                          처리기 (등록해 둔 func)
   ───────                          ──────────────────────
   x = shared->count;
   x = x + 1;
                 ◀── SIGTERM 도착
                 ─────────────────▶ func(SIGTERM)
                                      ...
                 ◀───────────────── return
   shared->count = x;              ← 아무 일 없었다는 듯 이어서 실행
```

끼어드는 순간 주 코드는 무엇을 하던 중이었을지 모른다. 락을 쥐고 있었을 수도, 공유 구조체를 절반만 고쳤을 수도, `malloc()`이나 `printf()`의 내부에 있었을 수도 있다. 이때 처리기가 같은 락을 잡거나 같은 함수를 다시 부르면 무슨 일이 생기는지는 [PA0 §18](../pa0/18-concurrency.md)의 "시그널 핸들러에서 `printf`" 예에서 보았다. 스스로를 기다리는 데드락이다.

그래서 처리기 안에서는 할 수 있는 일이 아주 적다. 처리기에서 불러도 되는 함수는 따로 정해져 있고([`signal-safety(7)`](https://man7.org/linux/man-pages/man7/signal-safety.7.html)), 가장 안전한 것은 **전역 플래그 하나를 세우고 바로 돌아오는 것**이다. PostgreSQL의 플래그들이 모두 `volatile sig_atomic_t`로 선언되어 있는 이유가 이것이다. 처리기와 주 코드 사이에서 쪼개지지 않고 읽고 쓸 수 있는 타입이다.

```c title="src/include/miscadmin.h"
extern PGDLLIMPORT volatile sig_atomic_t InterruptPending;
extern PGDLLIMPORT volatile sig_atomic_t QueryCancelPending;
extern PGDLLIMPORT volatile sig_atomic_t ProcDiePending;
```

플래그를 세운 다음 실제 일은 주 코드가 안전한 자리에 왔을 때 한다. 2절에서 볼 PostgreSQL의 방식이 바로 이것이다.

### 1.3 · 막아 두기와 보류

프로세스는 시그널을 잠시 **막아(block)** 둘 수 있다([`sigprocmask(2)`](https://man7.org/linux/man-pages/man2/sigprocmask.2.html)). 막힌 시그널은 버려지지 않는다. 커널이 **보류(pending)** 상태로 들고 있다가, 막힌 것이 풀리는 순간 전달한다. 보류 중에 같은 시그널이 여러 번 오면 하나로 합쳐진다. 시그널은 몇 번 왔는지를 세지 않고, "적어도 한 번 왔다"는 것만 전한다. 플래그 하나로 받아도 충분한 이유다.

postmaster는 이 장치를 써서 자식을 만든다. 막아 둔 채로 `fork()`하면, 자식은 처리기를 자기 것으로 바꾸기 전에는 시그널을 받지 않는다.

```c title="src/backend/postmaster/fork_process.c — fork_process()"
	/*
	 * We start postmaster children with signals blocked.  This allows them to
	 * install their own handlers before unblocking, to avoid races where they
	 * might run the postmaster's handler and miss an important control
	 * signal. With more analysis this could potentially be relaxed.
	 */
	sigprocmask(SIG_SETMASK, &BlockSig, &save_mask);
	result = fork();
```

그래서 자식 프로세스는 처리기를 정한 뒤 스스로 막힌 것을 풀어야 한다. 2절의 코드에 그 호출이 나온다.

**멈춘 프로세스**도 시그널을 처리하지 못한다. `SIGSTOP`으로 멈추면 코드가 전혀 돌지 않으므로, 그동안 온 시그널은 보류된 채 `SIGCONT`를 기다린다.

```shell
sleep 100 &  P=$!
kill -STOP $P;  ps -o pid,stat,args -p $P
#    PID STAT COMMAND
# 303695 T    sleep 100          ← T: 멈춤(stopped)
kill -TERM $P;  ps -o pid,stat,args -p $P
#    PID STAT COMMAND
# 303695 T    sleep 100          ← 아직 살아 있다. SIGTERM은 보류 중이다
kill -CONT $P;  wait $P;  echo $?
# 143                             ← 움직이자마자 SIGTERM의 기본 동작으로 끝났다
```

셸은 시그널로 끝난 프로세스의 종료 상태를 "128 + 시그널 번호"로 보여 준다. 143은 15번, 즉 `SIGTERM`이다.

PA3의 실험에서는 `kill -STOP`으로 프로세스 하나를 멈춰 둘 일이 있다. 그때 이 점을 기억해야 한다. 멈춘 프로세스는 서버를 끌 때 postmaster가 보내는 `SIGTERM`도 처리하지 못한다. 그래서 서버가 꺼지지 않는다. 기본 서버에서 logical replication launcher를 멈춰 놓고 확인하면 다음과 같다.

```shell
kill -STOP <launcher pid>
pg_ctl -D $PGDATA -t 10 stop
# waiting for server to shut down............. failed
# pg_ctl: server does not shut down
kill -CONT <launcher pid>          # ← 보류됐던 SIGTERM이 이제 전달된다
```

```text title="서버 로그"
13:16:48.079 LOG:  received fast shutdown request
13:16:48.080 LOG:  aborting any active transactions
13:16:58.191 LOG:  background worker "logical replication launcher" (PID 308380) exited with exit code 1
13:16:58.196 LOG:  database system is shut down
```

종료 요청은 13:16:48에 왔지만, launcher는 10초 뒤 `SIGCONT`를 받고 나서야 끝났다. 서버는 그때까지 기다렸다.

## 2 · 시그널은 표시만 한다

1절에서 본 대로, 처리기 안에서 안전하게 할 수 있는 일은 플래그 하나를 세우는 정도다. PostgreSQL의 프로세스는 거의 모두 이 방식을 따른다. **처리기는 "요청이 왔다"는 표시만 하고, 실제 일은 주 코드가 안전한 자리에 왔을 때 한다.**

logical replication launcher를 예로 보자. 이 프로세스는 본문 함수의 첫머리에서 시그널 처리기를 이렇게 정한다.

```c title="src/backend/replication/logical/launcher.c — ApplyLauncherMain()"
	/* Establish signal handlers. */
	pqsignal(SIGHUP, SignalHandlerForConfigReload);
	pqsignal(SIGTERM, die);
	BackgroundWorkerUnblockSignals();
```

처리기 둘을 정한 다음, 마지막 줄에서 막혀 있던 시그널을 푼다(1.3절). 이 호출을 빠뜨리면 프로세스는 `SIGTERM`을 영영 받지 못한다.

`SIGTERM`은 "끝내라"는 요청이다. `pg_ctl stop`으로 서버를 끌 때 postmaster가 자식들에게 보내는 것도, 관리자가 `kill`로 보내는 것도 이 시그널이다. 그 처리기 `die`를 보자. 백엔드도 같은 처리기를 쓴다.

```c title="src/backend/tcop/postgres.c"
void
die(SIGNAL_ARGS)
{
	/* Don't joggle the elbow of proc_exit */
	if (!proc_exit_inprogress)
	{
		InterruptPending = true;
		ProcDiePending = true;
	}
	...
	/* If we're still here, waken anything waiting on the process latch */
	SetLatch(MyLatch);
	...
}
```

"종료 요청이 왔다"(`ProcDiePending`)와 "처리할 요청이 있다"(`InterruptPending`)를 표시하고, 자고 있을지 모르는 자신을 래치로 깨운다. **래치(latch)** 는 자고 있는 프로세스를 깨우는 장치이고 [§05](05-latch.md)에서 다룬다. 여기서는 `SetLatch(MyLatch)`가 "자고 있다면 깨어나라"는 뜻이라는 것만 알면 된다.

처리기는 프로세스를 끝내지 않는다. 끝내는 것은 프로세스가 스스로 다음 매크로를 부를 때다.

```c title="src/include/miscadmin.h"
#define INTERRUPTS_PENDING_CONDITION() \
	(unlikely(InterruptPending))

/* Service interrupt, if one is pending and it's safe to service it now */
#define CHECK_FOR_INTERRUPTS() \
do { \
	if (INTERRUPTS_PENDING_CONDITION()) \
		ProcessInterrupts(); \
} while(0)
```

평소에는 전역 변수 하나를 읽는 것이 전부라 비용이 거의 없다. 그래서 PostgreSQL의 코드는 오래 도는 루프마다 이 매크로를 넣어 둔다. 요청이 있으면 `ProcessInterrupts()`가 그것을 처리한다. 종료 요청이라면 프로세스의 종류에 따라 메시지만 다를 뿐, 하는 일은 같다.

```c title="src/backend/tcop/postgres.c — ProcessInterrupts()"
	if (ProcDiePending)
	{
		ProcDiePending = false;
		...
		else if (AmBackgroundWorkerProcess())
			ereport(FATAL,
					(errcode(ERRCODE_ADMIN_SHUTDOWN),
					 errmsg("terminating background worker \"%s\" due to administrator command",
							MyBgworkerEntry->bgw_type)));
		...
		else
			ereport(FATAL,
					(errcode(ERRCODE_ADMIN_SHUTDOWN),
					 errmsg("terminating connection due to administrator command")));
	}
```

마지막 `else`가 보통의 백엔드다. `FATAL`은 프로세스를 정리하고 끝낸다(4절). 즉 시그널이 온 시점과 프로세스가 실제로 끝나는 시점은 다르다.

```text
   kill -TERM <pid>
        │
        ▼
   die()                          시그널 처리기: 무엇을 하던 중이든 끼어든다
     InterruptPending = true
     ProcDiePending = true
     SetLatch(MyLatch)            자고 있었다면 깨어난다
        │
        ▼  ... 하던 일을 마저 한다 ...
        │
   CHECK_FOR_INTERRUPTS()         프로세스가 고른 안전한 지점
     ProcessInterrupts()
       ereport(FATAL, "terminating ... due to administrator command")
         proc_exit(1)
```

`pg_sleep(30)`을 실행 중인 백엔드에 `SIGTERM`을 보내면 이 과정을 볼 수 있다. `pg_sleep()`도 안에서 `CHECK_FOR_INTERRUPTS()`를 부르기 때문에 30초를 다 기다리지 않고 곧바로 끝난다.

```shell
kill -TERM 3296999                 # ← pg_sleep(30)을 실행 중인 백엔드의 pid
```

```text title="그 백엔드에 접속해 있던 psql"
FATAL:  terminating connection due to administrator command
server closed the connection unexpectedly
```

```text title="서버 로그"
[3296999] FATAL:  terminating connection due to administrator command
[3296999] STATEMENT:  SELECT pg_sleep(30)
```

그 백엔드만 끝났고 서버는 그대로다. 다른 세션은 계속 쿼리를 실행할 수 있다.

쿼리 취소(`Ctrl-C`)도 같은 길을 간다. `SIGINT`의 처리기가 `QueryCancelPending`을 세우고, 다음 `CHECK_FOR_INTERRUPTS()`가 `ERROR`를 낸다. 그래서 **`CHECK_FOR_INTERRUPTS()`에 도달하지 못하는 프로세스는 취소할 수도, `SIGTERM`으로 끝낼 수도 없다.** 이 사실은 락을 기다리는 방법을 다룰 때 다시 중요해진다([§04](04-lwlock.md), [§07](07-deadlock.md)).

## 3 · `CHECK_FOR_INTERRUPTS()`는 어디에 두는가

launcher의 주 루프를 보면 이 매크로가 두 번 나온다. `WaitLatch()`는 래치가 올라가거나 정해진 시간이 지날 때까지 자는 함수다([§05](05-latch.md)).

```c title="src/backend/replication/logical/launcher.c — ApplyLauncherMain()"
	for (;;)
	{
		...
		CHECK_FOR_INTERRUPTS();

		/* 할 일 */
		...

		/* Wait for more work. */
		rc = WaitLatch(MyLatch,
					   WL_LATCH_SET | WL_TIMEOUT | WL_EXIT_ON_PM_DEATH,
					   wait_time,
					   WAIT_EVENT_LOGICAL_LAUNCHER_MAIN);

		if (rc & WL_LATCH_SET)
		{
			ResetLatch(MyLatch);
			CHECK_FOR_INTERRUPTS();
		}
		...
	}
```

루프의 맨 앞과, 래치 때문에 깨어난 직후다. 두 자리 모두 **아무것도 쥐고 있지 않은 지점**이다. 락도, 핀도 없고, 하던 일의 중간도 아니다. 여기서 끝나면 치울 것이 없다.

`die`가 `SetLatch(MyLatch)`를 하는 이유도 이 루프에서 드러난다. 프로세스가 `WaitLatch()`에서 자고 있을 때 `SIGTERM`이 오면, 래치가 올라가 `WaitLatch()`가 곧바로 돌아오고, 바로 아래의 `CHECK_FOR_INTERRUPTS()`가 종료를 처리한다. 래치를 올리지 않았다면 프로세스는 `wait_time`이 다 지나서야 종료 요청을 알아챘을 것이다.

반대로 이 매크로를 두면 안 되는 곳도 있다. 스핀락을 쥔 구간이다. `ProcessInterrupts()`는 `ereport()`를 부를 수 있고, 스핀락을 쥔 채로는 그럴 수 없다([PA2 §04](../pa2-study/04-buffer-state.md)).

## 4 · `ERROR`, `FATAL`, `PANIC`

PostgreSQL의 `ereport()`는 심각도에 따라 하는 일이 다르다. 프로세스의 운명을 가르는 것은 다음 셋이다.

| 수준 | 뜻 | 일어나는 일 |
|---|---|---|
| `ERROR` | 지금 하던 일을 계속할 수 없다 | `longjmp()`로 `PG_exception_stack`이 가리키는 자리로 건너뛴다 |
| `FATAL` | 이 프로세스를 계속할 수 없다 | 정리하고 `proc_exit(1)` |
| `PANIC` | 공유 상태를 믿을 수 없다 | `abort()` |

`FATAL`과 `PANIC`의 처리는 `ereport()`의 끝에 그대로 적혀 있다.

```c title="src/backend/utils/error/elog.c — errfinish()"
	if (elevel == FATAL)
	{
		...
		/*
		 * Do normal process-exit cleanup, then return exit code 1 to indicate
		 * FATAL termination.  The postmaster may or may not consider this
		 * worthy of panic, depending on which subprocess returns it.
		 */
		proc_exit(1);
	}

	if (elevel >= PANIC)
	{
		/*
		 * Serious crash time. Postmaster will observe SIGABRT process exit
		 * status and kill the other backends too.
		 */
		fflush(NULL);
		abort();
	}
```

`ERROR`가 어디로 건너뛰는지는 프로세스마다 다르다.

| 프로세스 | `ERROR`가 건너뛰는 곳 | 그 뒤 |
|---|---|---|
| 백엔드 | `PostgresMain()`의 `sigsetjmp()` | 트랜잭션을 abort하고 **다음 쿼리를 기다린다** |
| Background writer ([§09](09-bgwriter.md)) | `BackgroundWriterMain()`의 `sigsetjmp()` | 쥐고 있던 것을 풀고 **주 루프로 복귀** |
| Background worker ([§10](10-registering-a-worker.md)) | `BackgroundWorkerMain()`의 `sigsetjmp()` | 오류를 로그에 남기고 **`proc_exit(1)`** |

첫 줄은 이미 겪어 본 것이다. psql에서 쿼리가 `ERROR`로 실패해도 연결은 끊기지 않고, 다음 쿼리를 계속 보낼 수 있었다. 뒤의 두 줄은 각 문서에서 본다. 여기서 알아 둘 것은 **`ERROR`가 그 프로세스의 끝일 수도 있다**는 점이다. 프로세스가 돌아올 자리를 어떻게 마련해 두었는가에 달려 있다.

## 5 · ⭐️⭐️⭐️ 프로세스 하나의 종료와 서버 전체의 재시작

자식 프로세스가 끝나면 커널이 postmaster에게 `SIGCHLD`를 보내고, postmaster는 `waitpid()`로 그 프로세스의 exit status를 받는다. postmaster가 가장 먼저 가르는 것은 "깨끗하게 끝났는가"다.

```c title="src/backend/postmaster/postmaster.c — CleanupBackend()"
	/*
	 * If a backend dies in an ugly way then we must signal all other backends
	 * to quickdie.  If exit status is zero (normal) or one (FATAL exit), we
	 * assume everything is all right and proceed to remove the backend from
	 * the active child list.
	 */
	if (!EXIT_STATUS_0(exitstatus) && !EXIT_STATUS_1(exitstatus))
		crashed = true;
	...
	if (crashed)
	{
		HandleChildCrash(bp_pid, exitstatus, procname);
		return;
	}
```

| 끝나는 방식 | exit status | postmaster가 보는 뜻 |
|---|---|---|
| `proc_exit(0)` | 0 | 정상 종료 |
| `FATAL`, `proc_exit(1)` | 1 | 이 프로세스만 끝났다. 공유 메모리는 멀쩡하다 |
| `PANIC`, `Assert` 실패, `SIGSEGV`, `kill -9` 등 | 그 밖 | **crash.** 서버의 모든 프로세스를 끝내고 다시 시작한다 |

2절에서 `SIGTERM`을 받은 백엔드는 `FATAL`을 거쳐 exit code 1로 끝났고, 서버는 그대로였다. 위 표의 둘째 줄이다.

이 코드와 표는 백엔드와 background worker에 대한 것이다. 세부는 프로세스의 종류에 따라 다르다. 끝난 백엔드는 다시 띄우지 않고, background worker는 등록할 때 정한 대로 다시 띄운다([§10](10-registering-a-worker.md)). checkpointer 같은 보조 프로세스는 더 엄격해서, exit code가 0이 아니면 모두 crash로 다룬다([§08](08-postgres-processes.md)). 어느 종류든 변하지 않는 것은 셋째 줄이다. **공유 메모리에 붙어 있던 프로세스가 하나라도 `proc_exit()`를 거치지 않고 죽으면 서버 전체가 다시 시작된다.**

### 직접 보기

이번에는 프로세스 하나를 `kill -9`로 죽여 본다. logical replication launcher에게 보냈다.

```shell
kill -KILL 1294867
```

```text title="서버 로그"
LOG:  background worker "logical replication launcher" (PID 1294867) was terminated by signal 9: Killed
LOG:  terminating any other active server processes
LOG:  all server processes terminated; reinitializing
LOG:  database system was interrupted; last known up at ...
LOG:  database system was not properly shut down; automatic recovery in progress
...
LOG:  database system is ready to accept connections
```

postmaster가 checkpointer, bgwriter, 접속해 있던 백엔드까지 **모든 자식을 끝내고, 공유 메모리를 처음부터 다시 만들고, 복구를 거쳐** 서버를 다시 올린다. 접속해 있던 클라이언트는 모두 연결이 끊긴다.

### 왜 crash는 서버 전체를 다시 시작하는가

exit code 0이나 1로 끝난 프로세스는 `proc_exit()`를 거쳤다. 즉 자기가 쥐고 있던 락을 풀고, 공유 메모리에 남긴 것을 치우고 나갔다(6절). 반면 `kill -9`나 `SIGSEGV`로 죽은 프로세스는 **아무것도 치우지 못했다.** 스핀락을 쥔 채였을 수도, 공유 구조체를 절반만 고친 상태였을 수도 있다. postmaster는 그 프로세스가 죽는 순간 무엇을 하고 있었는지 알 방법이 없다. 그래서 가장 안전한 쪽을 택한다. 공유 메모리 전체를 믿지 않고 버린 다음, 디스크에 남은 것으로부터 다시 시작한다.

프로세스를 만드는 쪽에서 보면 이것은 분명한 기준이 된다. **프로세스가 끝나야 한다면 반드시 `proc_exit()`를 거쳐서 끝나야 한다.** `FATAL`은 그렇게 끝난다. 그 밖의 방식으로 죽으면 프로세스 하나의 문제가 서버 전체의 재시작이 된다.

## 6 · 나가면서 치우기

`proc_exit()`는 프로세스를 끝내기 전에 등록된 정리 함수(callback)들을 부른다. 공유 메모리와 관련된 정리는 `shmem_exit()`가 맡는다.

```c title="src/backend/storage/ipc/ipc.c — shmem_exit()"
	/*
	 * Release any LWLocks we might be holding before callbacks run. This
	 * prevents accessing locks in detached DSM segments and allows callbacks
	 * to acquire new locks.
	 */
	LWLockReleaseAll();

	/*
	 * Call before_shmem_exit callbacks.
	 *
	 * These should be things that need most of the system to still be up and
	 * working, such as cleanup of temp relations, which requires catalog
	 * access.
	 */
	while (--before_shmem_exit_index >= 0)
		before_shmem_exit_list[before_shmem_exit_index].function(code,
																 before_shmem_exit_list[before_shmem_exit_index].arg);
	...
	/*
	 * Call on_shmem_exit callbacks.
	 *
	 * These are generally releasing low-level shared memory resources.  ...
	 */
	while (--on_shmem_exit_index >= 0)
		on_shmem_exit_list[on_shmem_exit_index].function(code,
														 on_shmem_exit_list[on_shmem_exit_index].arg);
```

순서는 다음과 같다.

1. **쥐고 있던 LWLock을 모두 푼다.** `ERROR`가 LWLock을 쥔 채로 났더라도 여기서 풀린다. 그래서 LWLock을 쥔 구간에서는 `ERROR`를 내도 된다. 스핀락은 이런 장치가 없다.
2. **`before_shmem_exit` callback**을 등록의 역순으로 부른다. 아직 시스템의 대부분이 살아 있을 때 해야 하는 정리다. LWLock이 이미 풀렸으므로 callback 안에서 락을 새로 잡아도 된다.
3. **`on_shmem_exit` callback**을 부른다. 저수준 자원을 돌려주는 정리다. 프로세스는 시작할 때 공유 메모리의 `PGPROC` 배열에서 자리 하나를 받는데, 그 자리를 반납하는 `ProcKill()`이 여기서 불린다.

프로세스는 `before_shmem_exit()`로 자기만의 정리 함수를 등록할 수 있다. launcher가 그렇게 한다.

```c title="src/backend/replication/logical/launcher.c"
static void
logicalrep_launcher_onexit(int code, Datum arg)
{
	LogicalRepCtx->launcher_pid = 0;
}

void
ApplyLauncherMain(Datum main_arg)
{
	...
	before_shmem_exit(logicalrep_launcher_onexit, (Datum) 0);

	Assert(LogicalRepCtx->launcher_pid == 0);
	LogicalRepCtx->launcher_pid = MyProcPid;
	...
```

launcher는 시작하면서 공유 메모리(`LogicalRepCtx->launcher_pid`)에 자기 pid를 적는다. 다른 백엔드가 launcher를 깨울 때 이 값을 본다. 그리고 그보다 **먼저**, 나갈 때 그 값을 0으로 되돌릴 callback을 등록해 둔다.

되돌리지 않으면 어떻게 될까. launcher가 끝난 뒤에도 공유 메모리에는 "launcher는 이 pid"라고 적혀 있다. 그런데 그 pid는 이제 아무 프로세스도 아니거나, 운영체제가 나중에 **다른 프로세스**에게 다시 준 번호일 수 있다. launcher를 깨우려던 신호가 엉뚱한 프로세스에게 간다. pid 대신 `PGPROC` 자리의 번호(proc 번호)를 적어 두는 경우도 같다. 3번에서 반납된 자리는 다음에 뜨는 프로세스가 다시 쓴다. **자기가 공유 메모리에 적어 둔 자기 정보는 나갈 때 스스로 지운다**는 것이 규칙이다.

callback을 먼저 등록하고 값을 나중에 적는 순서에도 이유가 있다. 반대로 하면 "값은 적었는데 callback은 아직 없는" 순간이 생기고, 그 사이에 프로세스가 끝나면 값이 남는다.

이 callback은 exit code 0과 1의 경우에 모두 불린다. crash에서는 불리지 않지만, 그때는 공유 메모리 전체가 다시 만들어지므로 상관없다.

## 7 · PA3 관점에서

PA3에서는 서버 뒤에서 도는 프로세스(**flush worker**)를 하나 새로 만든다. 그 프로세스도 이 문서의 규칙을 그대로 따른다.

| 이 문서 | PA3에서 |
|---|---|
| 멈춘 동안 시그널은 보류된다 (1절) | `kill -STOP`으로 멈춘 worker는 `kill -CONT`를 받기 전까지 서버 종료를 막는다 |
| `die` + `CHECK_FOR_INTERRUPTS()` (2, 3절) | flush worker도 `SIGTERM`을 안전한 지점에서 처리해야 한다. worker가 오래 머무는 루프마다 그런 지점이 있어야 한다 |
| `ERROR`가 프로세스의 끝일 수도 있다 (4절) | worker가 일하던 중에 `ERROR`를 내면 어떻게 되는지는 [§10](10-registering-a-worker.md)에서 본다 |
| crash는 서버 전체 재시작 (5절) | 로그에 `terminating any other active server processes`가 보이면 어떤 프로세스가 `proc_exit()`를 거치지 않고 죽은 것이다 |
| `before_shmem_exit` (6절) | worker가 공유 메모리에 자기에 대한 정보를 남겼다면, 나갈 때 되돌려야 한다 |

!!! question "생각해 볼 거리"
    * 긴 루프를 도는 코드에 `CHECK_FOR_INTERRUPTS()`가 하나도 없다면, 그 코드를 실행 중인 백엔드에게 `Ctrl-C`나 `pg_terminate_backend()`는 어떻게 보일까? `pg_ctl stop`은 어떻게 될까?
    * 프로세스가 스핀락을 쥔 채 `elog(ERROR)`를 부르면 어떤 일이 생길까? `shmem_exit()`는 LWLock은 풀어 주지만 스핀락은 풀어 주지 않는다. 그 스핀락을 잡으려는 다음 프로세스는 어떻게 될까? ([§03](03-spinlock.md)에서 답을 본다.)
    * `kill -STOP`으로 멈춘 프로세스에게 `kill -9`를 보내면 어떻게 될까? `SIGTERM`은 보류되는데 `SIGKILL`은 왜 다를까? (1.1절의 "바꿀 수 없음"을 떠올려 보자.)
