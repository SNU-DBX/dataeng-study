# 10 · Background worker 등록하기

!!! abstract 목표
    Background worker 하나가 등록되어 실행되고, 끝나고, 다시 뜨기까지의 과정을 logical replication launcher를 따라가며 읽는다. 등록에 쓰는 구조체의 각 필드, 등록할 수 있는 시점, postmaster가 worker를 띄우는 조건, worker 프로세스가 본문 함수에 도착하기 전에 일어나는 일, "데이터베이스 없는 연결", 그리고 exit code에 따라 postmaster가 worker를 다시 띄우는 규칙을 이해한다.

## 1 · 등록에 쓰는 구조체

worker를 등록한다는 것은 `BackgroundWorker` 구조체를 채워 postmaster에게 넘기는 것이다.

```c title="src/include/postmaster/bgworker.h"
typedef struct BackgroundWorker
{
	char		bgw_name[BGW_MAXLEN];
	char		bgw_type[BGW_MAXLEN];
	int			bgw_flags;
	BgWorkerStartTime bgw_start_time;
	int			bgw_restart_time;	/* in seconds, or BGW_NEVER_RESTART */
	char		bgw_library_name[MAXPGPATH];
	char		bgw_function_name[BGW_MAXLEN];
	Datum		bgw_main_arg;
	char		bgw_extra[BGW_EXTRALEN];
	pid_t		bgw_notify_pid; /* SIGUSR1 this backend on start/stop */
} BackgroundWorker;
```

| 필드 | 뜻 |
|---|---|
| `bgw_name` | 프로세스 이름. `ps`에 `postgres: <bgw_name>`으로 보인다 |
| `bgw_type` | worker의 종류 이름. `pg_stat_activity.backend_type`과 로그 메시지에 쓰인다. 같은 종류의 worker가 여럿이면 `bgw_name`은 서로 달라도 `bgw_type`은 같다 |
| `bgw_flags` | worker가 필요로 하는 것 (아래) |
| `bgw_start_time` | 서버가 어떤 상태가 되었을 때 띄울지 (4절) |
| `bgw_restart_time` | 죽은 뒤 몇 초 후에 다시 띄울지. `BGW_NEVER_RESTART`(-1)면 다시 띄우지 않는다 (7절) |
| `bgw_library_name`, `bgw_function_name` | worker의 본문 함수가 들어 있는 라이브러리와 함수의 **이름** (3절) |
| `bgw_main_arg` | 본문 함수에 넘길 인자 |
| `bgw_notify_pid` | worker의 시작·종료를 `SIGUSR1`로 알려 줄 백엔드의 pid. 동적 등록에서만 쓴다. 정적 등록에서는 0 |

`bgw_flags`에 넣을 수 있는 값은 다음 둘이다.

```c title="src/include/postmaster/bgworker.h"
/*
 * Pass this flag to have your worker be able to connect to shared memory.
 * This flag is required.
 */
#define BGWORKER_SHMEM_ACCESS						0x0001

/*
 * This flag means the bgworker requires a database connection.  The connection
 * is not established automatically; the worker must establish it later.
 * It requires that BGWORKER_SHMEM_ACCESS was passed too.
 */
#define BGWORKER_BACKEND_DATABASE_CONNECTION		0x0002
```

`BGWORKER_SHMEM_ACCESS`는 필수다. `BGWORKER_BACKEND_DATABASE_CONNECTION`은 "이 worker는 데이터베이스에 연결할 것"이라는 선언이다. 주석이 말하듯 플래그를 준다고 연결이 저절로 되는 것은 아니고, worker가 본문에서 직접 연결해야 한다(6절).

## 2 · Logical replication launcher의 등록

서버가 스스로 등록하는 정적 worker인 logical replication launcher의 등록 함수는 다음이 전부다.

```c title="src/backend/replication/logical/launcher.c"
void
ApplyLauncherRegister(void)
{
	BackgroundWorker bgw;

	...
	memset(&bgw, 0, sizeof(bgw));
	bgw.bgw_flags = BGWORKER_SHMEM_ACCESS |
		BGWORKER_BACKEND_DATABASE_CONNECTION;
	bgw.bgw_start_time = BgWorkerStart_RecoveryFinished;
	snprintf(bgw.bgw_library_name, MAXPGPATH, "postgres");
	snprintf(bgw.bgw_function_name, BGW_MAXLEN, "ApplyLauncherMain");
	snprintf(bgw.bgw_name, BGW_MAXLEN,
			 "logical replication launcher");
	snprintf(bgw.bgw_type, BGW_MAXLEN,
			 "logical replication launcher");
	bgw.bgw_restart_time = 5;
	bgw.bgw_notify_pid = 0;
	bgw.bgw_main_arg = (Datum) 0;

	RegisterBackgroundWorker(&bgw);
}
```

구조체를 0으로 비우고, 필드를 채우고, `RegisterBackgroundWorker()`를 부른다. 읽어 보면 다음과 같다. 공유 메모리를 쓰고 데이터베이스 연결 절차를 거친다. 복구가 끝난 뒤에 시작한다. 본문 함수는 서버(`"postgres"`) 안의 `ApplyLauncherMain`이다. `ps`와 `pg_stat_activity`에 `logical replication launcher`로 보인다([§08](08-postgres-processes.md)의 출력). 죽으면 5초 뒤에 다시 띄운다.

구조체에는 본문 함수의 주소가 아니라 **이름 문자열**을 적는다. 문자열 필드는 고정 크기 배열이므로 대입(`=`)이 아니라 `snprintf()`로 채운다.

## 3 · ⭐️⭐️⭐️ 언제, 어디서 등록하는가

이 함수를 부르는 곳은 한 군데, postmaster의 `main` 격인 `PostmasterMain()`이다.

```c title="src/backend/postmaster/postmaster.c — PostmasterMain()"
	/*
	 * Register the apply launcher.  It's probably a good idea to call this
	 * before any modules had a chance to take the background worker slots.
	 */
	ApplyLauncherRegister();

	/*
	 * process any libraries that should be preloaded at postmaster start
	 */
	process_shared_preload_libraries();
```

정적 등록에는 시점의 제약이 있다. `RegisterBackgroundWorker()`의 앞부분이 그것을 검사한다.

```c title="src/backend/postmaster/bgworker.c"
/*
 * Register a new static background worker.
 *
 * This can only be called directly from postmaster or in the _PG_init
 * function of a module library that's loaded by shared_preload_libraries;
 * otherwise it will have no effect.
 */
void
RegisterBackgroundWorker(BackgroundWorker *worker)
{
	...
	/*
	 * Static background workers can only be registered in the postmaster
	 * process.
	 */
	if (IsUnderPostmaster || !IsPostmasterEnvironment)
	{
		...
		return;
	}

	/*
	 * Cannot register static background workers after calling
	 * BackgroundWorkerShmemInit().
	 */
	if (BackgroundWorkerData != NULL)
		elog(ERROR, "cannot register background worker \"%s\" after shmem init",
			 worker->bgw_name);
	...
```

조건은 둘이다.

1. **postmaster 프로세스 안에서** 불러야 한다. 자식 프로세스(`IsUnderPostmaster`)에서 부르면 아무 일도 일어나지 않는다.
2. **공유 메모리가 만들어지기 전에** 불러야 한다. 등록된 worker들은 postmaster의 목록(`BackgroundWorkerList`)에 쌓였다가, 공유 메모리를 만들 때(`BackgroundWorkerShmemInit()`) 공유 메모리의 worker 자리(slot)로 복사된다. 그 뒤에는 정적 등록을 받지 않는다.

`PostmasterMain()`에서 `ApplyLauncherRegister()`가 불리는 자리가 바로 이 두 조건이 성립하는 구간이다. 설정 파일은 읽었고 공유 메모리는 아직 만들지 않았다. 확장 모듈이 `_PG_init()`에서 worker를 등록하는 것(`process_shared_preload_libraries()`)도 바로 다음 줄, 같은 구간에서 일어난다. 서버에 정적 worker를 하나 더 넣는다면 그 등록 함수를 부를 자리는 이 근처밖에 없다.

## 4 · Postmaster가 worker를 띄울 때

등록된 worker는 곧바로 뜨지 않는다. postmaster는 주 루프를 돌 때마다 목록을 훑어, 아직 떠 있지 않은 worker 가운데 **지금 띄워도 되는 것**을 띄운다(`maybe_start_bgworkers()`). "지금 띄워도 되는가"는 `bgw_start_time`과 서버의 현재 상태(`pmState`)로 정한다.

```c title="src/backend/postmaster/postmaster.c"
static bool
bgworker_should_start_now(BgWorkerStartTime start_time)
{
	switch (pmState)
	{
		...
		case PM_RUN:
			if (start_time == BgWorkerStart_RecoveryFinished)
				return true;
			/* fall through */

		case PM_HOT_STANDBY:
			if (start_time == BgWorkerStart_ConsistentState)
				return true;
			/* fall through */

		case PM_RECOVERY:
		case PM_STARTUP:
		case PM_INIT:
			if (start_time == BgWorkerStart_PostmasterStart)
				return true;
			/* fall through */
	}

	return false;
}
```

| `bgw_start_time` | 띄우는 때 |
|---|---|
| `BgWorkerStart_PostmasterStart` | postmaster가 뜨자마자. 데이터가 아직 복구 중일 수 있다 |
| `BgWorkerStart_ConsistentState` | 복구가 읽기 가능한 지점까지 진행된 뒤 |
| `BgWorkerStart_RecoveryFinished` | 복구가 끝나 서버가 정상 운영 상태(`PM_RUN`)가 된 뒤 |

`PM_RUN`은 서버 로그에 `database system is ready to accept connections`가 찍힌 뒤의 상태다. 서버가 비정상 종료된 뒤 다시 켜지면 디스크의 데이터를 일관된 상태로 되돌리는 **복구(recovery)** 과정을 거치는데, 그동안에는 일반 백엔드도 접속하지 못한다. 데이터 페이지를 읽고 쓰는 worker라면 백엔드와 마찬가지로 복구가 끝난 뒤에 시작하는 것이 안전하다. launcher가 `BgWorkerStart_RecoveryFinished`를 쓰는 이유다.

## 5 · Worker 프로세스가 본문에 도착하기까지

postmaster가 `fork()`한 worker 프로세스는 [§08](08-postgres-processes.md)의 표대로 `BackgroundWorkerMain()`에서 시작한다. 모든 background worker가 공통으로 지나는 함수다. 등록한 본문 함수는 이 함수의 끝에서 불린다. 그 전에 일어나는 일을 추리면 다음과 같다.

```c title="src/backend/postmaster/bgworker.c — BackgroundWorkerMain()"
	MyBgworkerEntry = worker;
	MyBackendType = B_BG_WORKER;
	init_ps_display(worker->bgw_name);
	...
	/*
	 * Set up signal handlers.
	 */
	...
	pqsignal(SIGTERM, bgworker_die);
	/* SIGQUIT handler was already set up by InitPostmasterChild */
	pqsignal(SIGHUP, SIG_IGN);
	...
	/*
	 * If an exception is encountered, processing resumes here.
	 *
	 * We just need to clean up, report the error, and go away.
	 */
	if (sigsetjmp(local_sigjmp_buf, 1) != 0)
	{
		...
		/* Report the error to the parallel leader and the server log */
		EmitErrorReport();
		...
		/* and go away */
		proc_exit(1);
	}

	/* We can now handle ereport(ERROR) */
	PG_exception_stack = &local_sigjmp_buf;

	/*
	 * Create a per-backend PGPROC struct in shared memory.  We must do this
	 * before we can use LWLocks or access any shared memory.
	 */
	InitProcess();

	/*
	 * Early initialization.
	 */
	BaseInit();

	/*
	 * Look up the entry point function, loading its library if necessary.
	 */
	entrypt = LookupBackgroundWorkerFunction(worker->bgw_library_name,
											 worker->bgw_function_name);
	...
	/*
	 * Now invoke the user-defined worker code
	 */
	entrypt(worker->bgw_main_arg);

	/* ... and if it returns, we're done */
	proc_exit(0);
```

1. **종류와 이름.** `MyBackendType`이 `B_BG_WORKER`가 되고, `ps`에 보일 이름이 `bgw_name`으로 정해진다.
2. **시그널 처리기의 기본값.** `SIGTERM`에는 `bgworker_die`, `SIGHUP`은 무시. 이 기본값은 본문 함수가 바꿀 수 있고, 대개 바꾼다(6절).
3. **오류가 났을 때 돌아올 자리.** [§09](09-bgwriter.md)의 bgwriter와 같은 `sigsetjmp()`지만 하는 일이 다르다. bgwriter는 정리하고 루프로 돌아갔다. background worker는 오류를 로그에 남기고 **`proc_exit(1)`로 끝난다.** 본문 함수에서 `ERROR`가 나면 그 worker 프로세스는 거기서 끝이다.
4. **`InitProcess()`.** 공유 메모리의 `PGPROC` 배열에서 자리 하나를 받는다. 이때 `MyProcNumber`(그 자리의 번호)와 `MyLatch`(그 자리의 `procLatch`)가 정해진다([§05](05-latch.md)). 주석대로 이 뒤부터 LWLock을 잡을 수 있고, 다른 프로세스가 번호로 이 worker의 래치를 찾아 올릴 수 있다.
5. **본문 함수 찾아 부르기.** 3절의 `LookupBackgroundWorkerFunction()`으로 이름을 주소로 바꿔 부른다. 본문 함수가 `return`하면 `proc_exit(0)`이다.

마지막 줄의 exit code 0과 3번의 exit code 1은 postmaster에게 서로 다른 뜻이다. 7절에서 본다.

## 6 · Launcher의 본문과 "데이터베이스 없는 연결"

이제 launcher의 본문 함수가 시작하는 모습을 보자.

```c title="src/backend/replication/logical/launcher.c"
void
ApplyLauncherMain(Datum main_arg)
{
	...
	before_shmem_exit(logicalrep_launcher_onexit, (Datum) 0);

	Assert(LogicalRepCtx->launcher_pid == 0);
	LogicalRepCtx->launcher_pid = MyProcPid;

	/* Establish signal handlers. */
	pqsignal(SIGHUP, SignalHandlerForConfigReload);
	pqsignal(SIGTERM, die);
	BackgroundWorkerUnblockSignals();

	/*
	 * Establish connection to nailed catalogs (we only ever access
	 * pg_subscription).
	 */
	BackgroundWorkerInitializeConnection(NULL, NULL, 0);

	/* Enter main loop */
	for (;;)
	{
		...
		CHECK_FOR_INTERRUPTS();

		/* 할 일: 구독마다 worker가 떠 있는지 확인하고 없으면 띄운다 */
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
}
```

본문은 네 부분이다. 자기를 공유 메모리에 알리고(그리고 나갈 때 지우도록 예약하고), 시그널 처리기를 정하고, 연결한 다음, 주 루프를 돈다. 앞의 두 부분과 주 루프의 `CHECK_FOR_INTERRUPTS()`는 [§01](01-signals-and-exit.md)에서 이 코드로 보았고, 주 루프에서 `WaitLatch()`와 `ResetLatch()`를 쓰는 순서는 [§05](05-latch.md)에서 보았다.

!!! info "worker의 기본 `SIGTERM` 처리기를 바꾸는 이유"
    5절에서 `BackgroundWorkerMain()`은 `SIGTERM`의 기본 처리기로 `bgworker_die`를 걸어 두었다. 이 처리기는 표시만 하지 않고 **시그널 처리기 안에서 곧바로** `ereport(FATAL)`을 부른다. 프로세스가 무엇을 하던 중이든 그 자리에서 종료 절차가 시작된다는 뜻이다. 아무 공유 상태도 건드리지 않는 단순한 worker라면 괜찮지만, 락을 잡고 공유 메모리를 고치는 worker에게는 위험하다([§01](01-signals-and-exit.md)의 1.2절). 그래서 launcher처럼 공유 상태를 다루는 worker는 처리기를 `die`로 바꾸고, 안전한 지점에서 `CHECK_FOR_INTERRUPTS()`를 부른다.

    `BackgroundWorkerMain()`이 본문 함수를 부를 때 시그널은 **막혀(blocked) 있다.** 본문이 처리기를 원하는 대로 바꿀 시간을 주기 위해서다. 처리기를 정한 뒤 `BackgroundWorkerUnblockSignals()`를 불러야 비로소 시그널이 전달된다. 이 호출을 빠뜨리면 worker는 `SIGTERM`을 영영 받지 못한다.

여기서는 남은 한 부분, 연결을 본다.

```c title="src/include/postmaster/bgworker.h"
/*
 * Connect to the specified database, as the specified user.  Only a worker
 * that passed BGWORKER_BACKEND_DATABASE_CONNECTION during registration may
 * call this.
 *
 * If username is NULL, bootstrapping superuser is used.
 * If dbname is NULL, connection is made to no specific database;
 * only shared catalogs can be accessed.
 */
extern void BackgroundWorkerInitializeConnection(const char *dbname, const char *username, uint32 flags);
```

launcher는 데이터베이스 이름으로 `NULL`을 넘긴다. **어느 데이터베이스에도 접속하지 않는 연결**이다. 특정 데이터베이스의 테이블은 볼 수 없고, 모든 데이터베이스가 공유하는 카탈로그만 볼 수 있다.

데이터베이스에 접속하지도 않으면서 왜 "연결"을 할까? 이 함수가 부르는 `InitPostgres()`가 백엔드로서의 초기화를 마무리하기 때문이다. 그 가운데 하나가 **백엔드 상태 배열에 자기를 등록하는 것**이다(`pgstat_beinit()`, `pgstat_bestart_initial()`). `pg_stat_activity`는 이 배열을 읽어 보여 주는 뷰다. 따라서 이 호출을 거친 worker는 `pg_stat_activity`에 한 행으로 나타나고, 거치지 않은 worker는 나타나지 않는다. [§08](08-postgres-processes.md)의 출력에 launcher가 `wait_event`와 함께 보인 것은 이 호출 덕분이다.

```text
 등록할 때                                  본문에서
 ─────────                                  ────────
 bgw_flags에                                BackgroundWorkerInitializeConnection(NULL, NULL, 0)
 BGWORKER_BACKEND_DATABASE_CONNECTION  ──▶    (플래그가 없으면 여기서 FATAL)
                                              → InitPostgres()
                                                 → 백엔드 상태 배열에 등록 → pg_stat_activity에 보임
```

## 7 · ⭐️⭐️⭐️ 끝나고 다시 뜨기

[§01](01-signals-and-exit.md)의 5절에서 postmaster가 끝난 자식의 exit status를 보고 "깨끗하게 끝났는가"를 가르는 것을 보았다. 0이나 1이 아니면 crash이고, 서버 전체가 다시 시작된다. Background worker에게는 0과 1 사이에도 구별이 있다. 규칙은 `bgworker.h`의 첫 주석에 있다.

```c title="src/include/postmaster/bgworker.h"
 * ... A worker which exits with
 * a return code of 0 will never be restarted and will be removed from worker
 * list. A worker which exits with a return code of 1 will be restarted after
 * the configured restart interval (unless that interval is BGW_NEVER_RESTART).
```

그것을 실행하는 코드는 [§01](01-signals-and-exit.md)에서 본 `CleanupBackend()`의 뒷부분이다. crash가 아닌 경우에 여기로 온다.

```c title="src/backend/postmaster/postmaster.c — CleanupBackend()"
	if (bp_bkend_type == B_BG_WORKER)
	{
		if (!EXIT_STATUS_0(exitstatus))
		{
			/* Record timestamp, so we know when to restart the worker. */
			rw->rw_crashed_at = GetCurrentTimestamp();
		}
		else
		{
			/* Zero exit status means terminate */
			rw->rw_crashed_at = 0;
			rw->rw_terminate = true;
		}

		rw->rw_pid = 0;
		...
	}
```

| 끝나는 방식 | exit status | postmaster가 하는 일 |
|---|---|---|
| 본문 함수가 `return`, 또는 `proc_exit(0)` | 0 | 할 일을 마쳤다고 보고 **등록을 지운다.** 다시 띄우지 않는다 |
| `ERROR`, `FATAL`, `die`로 받은 `SIGTERM`, `proc_exit(1)` | 1 | 끝난 시각을 적어 두고, **`bgw_restart_time`초 뒤에 다시 띄운다** |
| `PANIC`, `Assert` 실패, `SIGSEGV`, `kill -9` 등 | 그 밖 | **crash.** 서버의 모든 프로세스를 끝내고 다시 시작한다 |

가운데 줄의 "다시 띄운다"는 4절에서 본 `maybe_start_bgworkers()`가 한다. 떠 있지 않은 worker를 훑다가, 끝난 지 `bgw_restart_time`초가 지났으면 띄운다.

```c title="src/backend/postmaster/postmaster.c — maybe_start_bgworkers()"
		if (rw->rw_crashed_at != 0)
		{
			if (rw->rw_worker.bgw_restart_time == BGW_NEVER_RESTART)
			{
				...
				ForgetBackgroundWorker(rw);
				continue;
			}
			...
			if (!TimestampDifferenceExceeds(rw->rw_crashed_at, now,
											rw->rw_worker.bgw_restart_time * 1000))
			{
				/* Set flag to remember that we have workers to start later */
				HaveCrashedWorker = true;
				continue;
			}
		}
```

5절의 `BackgroundWorkerMain()`과 맞추어 보면, background worker에게 `ERROR`는 결과적으로 `FATAL`과 같다. 둘 다 정리 절차([§01](01-signals-and-exit.md)의 6절)를 거쳐 exit code 1로 끝난다. 본문 함수가 자기만의 `sigsetjmp()`나 `PG_TRY()`를 두면 `ERROR`에서 살아남을 수도 있지만, launcher는 그렇게 하지 않는다. 죽고 다시 뜨는 것을 오류 복구 방법으로 삼는다.

### `SIGTERM`을 받으면

처리기를 `die`로 바꾼 worker가 `SIGTERM`을 받으면, 다음 `CHECK_FOR_INTERRUPTS()`에서 `FATAL`("terminating background worker ...")로 끝난다([§01](01-signals-and-exit.md)의 2절). exit code는 1이다. launcher만은 `ProcessInterrupts()`에 자기 가지가 따로 있어서, 메시지 없이 조용히 끝난다. 그 주석이 exit code 1을 고른 이유를 말해 준다.

```c title="src/backend/tcop/postgres.c — ProcessInterrupts()"
		else if (IsLogicalLauncher())
		{
			ereport(DEBUG1,
					(errmsg_internal("logical replication launcher shutting down")));

			/*
			 * The logical replication launcher can be stopped at any time.
			 * Use exit status 1 so the background worker is restarted.
			 */
			proc_exit(1);
		}
```

### 직접 보기

launcher(`bgw_restart_time = 5`)에 `SIGTERM`을 보내면 exit code 1로 끝나고 5초 뒤에 다른 pid로 다시 뜬다. 다른 프로세스는 영향을 받지 않는다.

```shell
kill -TERM 1294030
# ... 5초 뒤 ...
psql -Atc "SELECT pid FROM pg_stat_activity WHERE backend_type = 'logical replication launcher'"
# 1294867
```

```text title="서버 로그"
LOG:  background worker "logical replication launcher" (PID 1294030) exited with exit code 1
```

같은 프로세스를 `kill -9`로 죽이면 [§01](01-signals-and-exit.md)의 5절에서 본 crash가 된다. 서버의 모든 프로세스가 끝나고 다시 시작된다.

worker를 만드는 쪽에서 보면 기준은 분명하다. **서버가 켜져 있는 동안 계속 있어야 하는 worker는 exit code 1로만 끝나야 한다.** 0으로 끝나면 다시 뜨지 않고, 그 밖의 방식으로 죽으면 worker 하나의 문제가 서버 전체의 재시작이 된다.

### 재시작이라는 오류 복구

bgwriter와 background worker는 오류를 다루는 방식이 다르다. bgwriter는 `ERROR` 뒤에 필요한 것을 손으로 하나씩 풀고 루프로 돌아간다([§09](09-bgwriter.md)). background worker는 프로세스를 통째로 끝내고 새로 띄운다.

재시작은 가장 단순한 복구 방법이다. 프로세스가 가지고 있던 것(메모리, 락, 핀, 열어 둔 파일)이 프로세스와 함께 모두 사라지므로 무엇을 풀어야 하는지 일일이 따질 필요가 없다. 대신 조건이 하나 붙는다. **공유 메모리에 남는 상태만으로 새 프로세스가 일을 이어갈 수 있어야 한다.** 죽은 프로세스가 자기 지역 변수에만 기억하고 있던 것은 새 프로세스가 알 수 없다.

launcher는 이 조건을 만족한다. 루프를 돌 때마다 카탈로그에서 구독 목록을 읽고 공유 메모리에서 떠 있는 worker를 확인해, 없는 것을 띄운다. 이전 바퀴에서 무엇을 했는지는 기억할 필요가 없다. 새로 뜬 launcher가 같은 일을 처음부터 다시 해도 결과가 같다.

## 8 · 정리 — 서버 안에 정적 worker 하나를 넣으려면

launcher를 따라가며 본 것을 모으면, 서버 안에 정적 background worker를 하나 추가할 때 손댈 곳은 세 군데다.

| 무엇을 | 어디에 | launcher의 경우 |
|---|---|---|
| 등록 함수와 본문 함수 | 새 worker의 소스 파일 | `launcher.c`의 `ApplyLauncherRegister()`, `ApplyLauncherMain()` |
| 등록 함수 호출 | `PostmasterMain()`, 공유 메모리를 만들기 전 | `postmaster.c`의 한 줄 |
| 본문 함수의 이름과 주소 | `InternalBGWorkers[]` | `bgworker.c`의 표 한 칸 |

postmaster의 시작·종료·재시작 처리는 고칠 것이 없다. 등록된 worker는 모두 같은 코드가 관리한다.

## 9 · PA3 관점에서

PA3의 flush worker는 launcher와 같은 방식으로 등록되고, 끝나고, 다시 뜬다.

| 이 문서 | PA3에서 |
|---|---|
| 정적 worker를 넣는 세 군데 (8절) | flush worker도 서버가 스스로 등록하는 정적 worker로 만든다 |
| `pg_stat_activity`에 보이려면 (6절) | worker가 자고 있는지, 무엇을 기다리는지 관찰하려면 연결 절차를 거쳐야 한다 |
| exit code 1이면 재시작 (7절) | `kill -TERM`으로 worker를 죽이면 등록할 때 정한 시간 뒤에 새 pid로 뜬다. 서버는 그대로다 |
| `ERROR`는 worker를 끝낸다 (5, 7절) | worker가 일하던 중에 `ERROR`를 내도 서버는 살아 있다. 하던 일은 새로 뜬 worker가 이어받아야 한다 |
| 공유 상태만으로 이어가기 (7절) | 새로 뜬 worker는 이전 worker의 지역 변수를 모른다. 할 일은 공유 메모리만 보고 알아내야 한다 |

!!! question "생각해 볼 거리"
    * launcher의 본문 함수가 `return`으로 끝나면(exit code 0) postmaster는 그 worker를 다시 띄우지 않는다. 서버가 켜져 있는 동안 계속 있어야 하는 worker가 "할 일이 없어서" `return`하면 안 되는 이유다. 그런 worker는 할 일이 없을 때 무엇을 해야 할까?
    * [§01](01-signals-and-exit.md) 5절의 `kill -9` 실험에서 서버가 다시 올라온 뒤 launcher는 다시 떠 있었다. 누가, 어떤 정보를 가지고 다시 띄웠을까? (힌트: 3절의 `BackgroundWorkerList`는 어느 프로세스의 메모리에 있는가?)
    * `ApplyLauncherRegister()`의 호출을 `PostmasterMain()`이 아니라 공유 메모리의 어떤 구조체를 초기화하는 함수(`...ShmemInit()`) 안으로 옮기면 어떤 일이 생길까? 3절의 두 조건을 가지고 설명해 보자.
    * `bgw_name`과 `bgw_type`을 따로 두는 이유는 무엇일까? 같은 종류의 worker가 여러 개 뜨는 parallel worker의 경우를 생각해 보자.
    * `bgw_start_time`을 `BgWorkerStart_PostmasterStart`로 준 worker가 뜨자마자 데이터 페이지를 읽으면 어떤 문제가 생길 수 있을까?
