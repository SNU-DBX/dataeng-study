# 07 · 교착

!!! abstract 목표
    락과 기다림을 섞어 쓸 때 생기는 교착(deadlock)을 이해한다. PostgreSQL이 탐지해 주는 교착과 탐지해 주지 않는 교착을 구별하고, 탐지되지 않는 쪽을 피하기 위해 코드가 지키는 규칙들을 본다. 마지막으로 Part I에서 다룬 장치들을 한 표로 정리한다.

## 1 · 교착이란

두 프로세스가 **서로가 쥔 것을 기다리면** 둘 다 영원히 진행하지 못한다.

```text
   프로세스 A                          프로세스 B
   ──────────                          ──────────
   락 X를 잡는다                        락 Y를 잡는다
   락 Y를 기다린다 ... (B가 쥐고 있다)   락 X를 기다린다 ... (A가 쥐고 있다)
```

"누가 누구를 기다리는가"를 화살표로 그리면 원이 생긴다. A → B → A. 이 그림을 **대기 그래프(wait-for graph)** 라 하고, 교착은 이 그래프에 생긴 순환(cycle)이다. 프로세스가 셋 이상이어도, 기다리는 대상이 락이 아니어도 마찬가지다. 순환이 있으면 그 안의 누구도 먼저 움직일 수 없다.

교착이 성립하려면 다음이 모두 참이어야 한다. 뒤집어 말하면 이 가운데 하나만 깨뜨려도 교착은 생기지 않는다.

| 조건 | 뜻 |
|---|---|
| 상호 배제 | 한 번에 하나만 쥘 수 있는 것이 있다 |
| 쥐고 기다림 | 무언가를 쥔 채로 다른 것을 기다린다 |
| 빼앗지 못함 | 쥔 쪽이 스스로 놓기 전에는 가져올 수 없다 |
| 순환 대기 | 기다림이 원을 이룬다 |

## 2 · PostgreSQL이 탐지해 주는 교착

두 세션에서 서로 반대 순서로 같은 두 행을 고치면 교착이 된다.

```sql
-- 세션 A                                    -- 세션 B
BEGIN;                                       BEGIN;
UPDATE acct SET v = v + 1 WHERE id = 1;      UPDATE acct SET v = v + 1 WHERE id = 2;
UPDATE acct SET v = v + 1 WHERE id = 2;      UPDATE acct SET v = v + 1 WHERE id = 1;
-- (B를 기다린다)                             -- (A를 기다린다)
```

1초쯤 뒤 한쪽이 오류로 끝난다.

```text
ERROR:  deadlock detected
DETAIL:  Process 1316611 waits for ShareLock on transaction 755; blocked by process 1316618.
Process 1316618 waits for ShareLock on transaction 754; blocked by process 1316611.
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,2) in relation "acct"
```

`DETAIL`의 두 줄이 대기 그래프의 순환 그대로다. 오류가 난 세션의 트랜잭션은 abort되어 쥐고 있던 락을 놓고, 다른 세션은 그 락을 얻어 계속 진행한다. PostgreSQL이 순환을 찾아 한쪽을 희생시켜 풀어 준 것이다("빼앗지 못함"을 깨뜨렸다).

이것이 가능한 것은 여기서 쓰인 락이 **일반 락(heavyweight lock)** 이기 때문이다. 테이블과 행, 트랜잭션에 거는 락으로, 사용자의 SQL이 직접 일으키는 락이다. 락 관리자가 누가 무엇을 쥐고 무엇을 기다리는지 모두 기록하고 있어서, 오래 기다리는 프로세스가 있으면(`deadlock_timeout`, 기본 1초) 그래프를 따라가 순환을 찾는다.

```text title="src/backend/storage/lmgr/README"
* Regular locks (a/k/a heavyweight locks).  The regular lock manager
supports a variety of lock modes with table-driven semantics, and it has
full deadlock detection and automatic release at transaction end.
Regular locks should be used for all user-driven lock requests.
```

## 3 · 탐지해 주지 않는 기다림

같은 문서가 스핀락과 LWLock에 대해서는 정반대로 말한다.

```text title="src/backend/storage/lmgr/README"
* Spinlocks.  ...  There is no provision for deadlock detection, automatic
release on error, or any other nicety.

* Lightweight locks (LWLocks).  ...  There is no provision for deadlock
detection, ...
```

Part I에서 다룬 장치들은 모두 탐지 대상이 아니다. 이들이 만드는 기다림은 다음과 같다.

| 기다림 | 탐지 | 취소 (`Ctrl-C`, `SIGTERM`) | 순환이 생기면 |
|---|---|---|---|
| 일반 락 | 한다 | 된다 | 1초 뒤 한쪽이 `ERROR` |
| 스핀락 | 안 한다 | 안 된다 | 1~2분 뒤 `PANIC`, 서버 전체 재시작 ([§03](03-spinlock.md)) |
| LWLock | 안 한다 | **안 된다** ([§04](04-lwlock.md)) | 영원히 멈춘다 |
| condition variable | 안 한다 | 된다 ([§06](06-condition-variable.md)) | 취소할 때까지 멈춘다 |
| 래치 (`WaitLatch`) | 안 한다 | 된다 | 취소하거나 타임아웃될 때까지 멈춘다 |
| 핀이 빠지기를 기다림 | 안 한다 | 기다리는 방식에 따라 다르다 | 멈춘다 |

마지막 줄은 락이 아니지만 기다림이다. 어떤 프레임을 비우려면 그 프레임의 `refcount`가 0이어야 하고, 0이 아니면 핀을 쥔 프로세스가 놓을 때까지 기다려야 한다. 대기 그래프에서는 "핀을 쥔 프로세스를 기다린다"는 화살표가 된다.

탐지기가 보지 못하는 화살표가 하나라도 낀 순환은 아무도 풀어 주지 않는다. 그 가운데 LWLock을 기다리는 프로세스가 있으면 취소조차 되지 않는다. 남는 방법은 서버를 강제로 끄는 것뿐이다.

탐지해 주지 않는 데에는 이유가 있다. 이 장치들은 아주 자주, 아주 짧게 쓰인다. 잡고 풀 때마다 "누가 무엇을 쥐고 있는지"를 공유 메모리에 기록하면 그 비용이 락 자체보다 커진다. 그래서 PostgreSQL은 이 장치들에 대해서는 **교착이 생길 수 없도록 코드를 짠다.**

## 4 · 교착을 피하는 규칙

1절의 조건 가운데 하나를 깨뜨리는 방식으로 정리할 수 있다.

### 쥔 채로 기다리지 않는다

가장 단순하고 강한 규칙이다. 무언가를 쥔 채로는 아무것도 기다리지 않으면 순환이 생길 수 없다.

* 스핀락은 이 규칙이 절대적이다. 쥔 채 다른 락을 잡지 않고, 자지 않고, 함수도 부르지 않는다([§03](03-spinlock.md)).
* LWLock은 쥔 채 다른 LWLock을 잡는 것이 허용되지만, **얼마나 걸릴지 모르는 것**을 기다려서는 안 된다([§04](04-lwlock.md)).

버퍼 관리자가 이 규칙을 따르는 모습을 `InvalidateBuffer()`에서 볼 수 있다. 프레임을 테이블에서 지우려고 파티션 락을 EXCLUSIVE로 잡았는데, 그 프레임이 핀되어 있다.

```c title="src/backend/storage/buffer/bufmgr.c — InvalidateBuffer()"
retry:
	LWLockAcquire(oldPartitionLock, LW_EXCLUSIVE);

	/* Re-lock the buffer header */
	buf_state = LockBufHdr(buf);
	...
	/*
	 * We assume the reason for it to be pinned is that either we were
	 * asynchronously reading the page in before erroring out or someone else
	 * is flushing the page out.  Wait for the IO to finish.  (This could be
	 * an infinite loop if the refcount is messed up... it would be nice to
	 * time out after awhile, but there seems no way to be sure how many loops
	 * may be needed.  Note that if the other guy has pinned the buffer but
	 * not yet done StartBufferIO, WaitIO will fall through and we'll
	 * effectively be busy-looping here.)
	 */
	if (BUF_STATE_GET_REFCOUNT(buf_state) != 0)
	{
		UnlockBufHdr(buf, buf_state);
		LWLockRelease(oldPartitionLock);
		/* safety check: should definitely not be our *own* pin */
		if (GetPrivateRefCount(BufferDescriptorGetBuffer(buf)) > 0)
			elog(ERROR, "buffer is pinned in InvalidateBuffer");
		WaitIO(buf);
		goto retry;
	}
```

핀이 남아 있으면 **헤더 락과 파티션 락을 모두 풀고 나서** 기다린다(`WaitIO()`). 그리고 처음부터 다시 한다. 락을 쥔 채 핀이 빠지기를 기다렸다면, 핀을 쥔 프로세스가 같은 파티션 락을 필요로 하는 순간 교착이 된다.

### 순서를 정한다

둘 이상을 쥐어야 한다면 **모든 코드가 같은 순서로** 잡게 한다. 1절의 예에서 A와 B가 모두 X를 먼저, Y를 나중에 잡는다면 순환은 생기지 않는다. [§04](04-lwlock.md)의 "LWLock을 먼저, 스핀락을 그 안에서"가 이런 규칙이고, 위 코드의 "파티션 락 → 헤더 락"도 그렇다. 새 락을 더할 때는 기존 락들과의 순서를 정해 주석으로 남겨 둔다.

### 나 자신을 기다리게 된다면 오류를 낸다

위 코드의 가운데 두 줄이 이 규칙이다.

```c
		/* safety check: should definitely not be our *own* pin */
		if (GetPrivateRefCount(BufferDescriptorGetBuffer(buf)) > 0)
			elog(ERROR, "buffer is pinned in InvalidateBuffer");
```

핀이 빠지기를 기다리려는데 **그 핀이 내 것이라면**, 기다려도 풀리지 않는다. 내가 기다리는 동안에는 내가 핀을 놓을 수 없기 때문이다. 순환의 길이가 1인 교착이다. 이때는 기다리지 않고 `ERROR`를 낸다. `ERROR`는 하던 일을 중단시키고, 그 과정에서 쥐고 있던 핀과 락이 풀린다. 탐지기가 없는 곳에서 "한쪽을 희생시켜 푸는" 일을 코드가 직접 하는 셈이다.

이것이 가능한 것은 프로세스가 **자기가 쥔 것은 스스로 알고 있기** 때문이다. `GetPrivateRefCount()`는 공유 메모리의 `refcount`(모두의 핀을 합한 수)가 아니라 이 프로세스가 가진 핀의 수를 돌려준다([PA2 §05](../pa2-study/05-pin-lock-lwlock.md)). 남이 무엇을 쥐고 있는지는 알기 어려워도, 내가 쥔 것 때문에 내가 막힐 것인지는 싸게 확인할 수 있다.

### 기다림을 취소할 수 있게 한다

교착을 막는 규칙은 아니지만 피해를 줄인다. 얼마나 걸릴지 모르는 기다림은 LWLock이 아니라 래치나 condition variable로 한다. 그러면 기다리는 루프 안에서 `CHECK_FOR_INTERRUPTS()`가 불리므로, 문제가 생겨도 쿼리 취소나 종료 요청으로 빠져나올 수 있다.

## 5 · ⭐️⭐️⭐️ 사례 — 락을 쥔 채 핀을 기다리면

4절의 `InvalidateBuffer()` 주석에는 솔직한 고백이 들어 있다. 핀이 남아 있는 이유가 "누군가 그 페이지를 디스크에 쓰는 중"이라고 **가정**하고 `WaitIO()`로 기다리는데, 만약 그 가정이 틀려서 누군가 I/O 없이 핀만 쥐고 있다면 `WaitIO()`는 곧바로 돌아오고, 이 루프는 **락을 잡았다 풀기를 반복하며 계속 돈다**("we'll effectively be busy-looping here").

보통의 PostgreSQL에서는 문제가 되지 않는다. `InvalidateBuffer()`를 부르는 쪽이, 그 프레임을 오래 핀하고 있는 프로세스가 없다는 것을 다른 방법으로 보장하기 때문이다. 그런데 그 보장이 없는 곳에서, 그것도 **다른 락을 쥔 채로** 이 함수를 부르면 어떻게 될까.

프로세스 A가 어떤 LWLock L을 EXCLUSIVE로 쥔 채 프레임 F를 `InvalidateBuffer()`하려 한다. 프로세스 B는 F를 핀하고 있고(예를 들어 커서를 열어 둔 채다), L을 SHARED로 잡으려 한다.

```text
                       L (EXCLUSIVE)을 쥐고 있다
              ┌────────────────────────────────────────┐
              ▼                                        │
          ┌────────┐   F의 핀이 빠지기를 기다린다         ┌────────┐
          │   A    │ ─────────────────────────────────▶│   B    │
          └────────┘   (InvalidateBuffer의 재시도 루프)  └────────┘
              ▲                                        │
              └────────────────────────────────────────┘
                       L (SHARED)을 기다린다
                          F의 핀을 쥐고 있다
```

A는 L을 쥔 채 핀을 기다리고, B는 핀을 쥔 채 L을 기다린다. 순환이다. 그리고 4절의 규칙이 하나도 지켜지지 않는다.

* **쥔 채로 기다린다.** A는 `InvalidateBuffer()` 안에서 파티션 락은 풀지만, 그 바깥에서 잡은 L은 쥔 채다.
* **탐지되지 않는다.** LWLock 대기와 핀 대기는 탐지기가 보지 않는다.
* **취소되지 않는다.** B는 LWLock을 기다리고 있으므로 `Ctrl-C`가 듣지 않는다. A는 재시도 루프를 돌며 CPU를 쓸 뿐 `CHECK_FOR_INTERRUPTS()`에 도달하지 않는다.
* **자기 핀이 아니다.** A의 `GetPrivateRefCount()`는 0이므로 `InvalidateBuffer()`의 안전장치도 걸리지 않는다.

`pg_stat_activity`로 보면 B는 `LWLock`을 기다리고 있고, A는 아무것도 기다리지 않는 것처럼 보이면서 CPU를 100% 쓴다. 서버를 강제 종료하는 것 말고는 빠져나올 방법이 없다.

이 교착을 푸는 방법은 순환의 화살표 가운데 하나를 없애는 것이다. A 쪽 화살표, 즉 "L을 쥔 채 핀을 기다린다"를 없애려면 A가 무효화하려는 프레임에 **남의 핀이 없다는 것이 보장**되어야 한다. B 쪽 화살표를 없애려면 핀을 쥔 채로는 L을 기다리지 않아야 한다.

PA3에서 이 그림을 실제로 만난다. Step 3-3까지 구현한 서버에서 커서를 쓰면 flush worker가 A, 백엔드가 B가 된다. spec의 [Step 3-4 앞 커서 실험](../pa3-spec/steps.md#cursor-experiment)에서 직접 만들어 보고, Step 3-4가 어느 화살표를 어떻게 없애는지 확인한다.

## 6 · Part I 정리 — 장치 고르기

| | 원자적 연산 | 스핀락 | LWLock | 래치 | Condition variable |
|---|---|---|---|---|---|
| 무엇을 위한 것 | 값 하나의 갱신 | 값 몇 개를 한 번에 | 자료구조의 읽기/쓰기 구간 | 정해진 프로세스 깨우기 | 조건을 기다리는 프로세스들 깨우기 |
| 문서 | [§02](02-critical-section.md) | [§03](03-spinlock.md) | [§04](04-lwlock.md) | [§05](05-latch.md) | [§06](06-condition-variable.md) |
| 쥐는/기다리는 시간 | 없음 | 명령어 몇 개 | 짧은 작업 | 얼마든지 | 얼마든지 |
| 기다리는 방식 | 기다리지 않음 | CPU를 쓰며 돈다 | 잠든다 | 잠든다 | 잠든다 |
| 여럿이 동시에 | 가능 | 불가 | SHARED는 가능 | 해당 없음 | 해당 없음 |
| 쥔 채/기다리는 중 `ERROR` | 해당 없음 | **금지** | 가능. 자동으로 풀린다 | 가능 | 가능. `CancelSleep` 필요 |
| 기다림을 취소 | 해당 없음 | 불가 | **불가** | 가능 | 가능 |
| 교착 탐지 | 해당 없음 | 없음 | 없음 | 없음 | 없음 |
| `pg_stat_activity` | 보이지 않음 | 보이지 않음(오래 돌면 `SpinDelay`) | `LWLock` \| 락 이름 | 넘긴 `wait_event_info` | 넘긴 `wait_event_info` |

고르는 순서는 대체로 이렇다.

1. 값 하나면 원자적 연산.
2. 값 몇 개를 함께, 명령어 몇 개 안에 끝나면 스핀락.
3. 구간이 그보다 길거나, 읽는 쪽 여럿이 함께 들어가야 하면 LWLock. 단 그 안에서 오래 걸리는 일을 하거나 무언가를 기다리지 않는다.
4. 상대가 무언가를 해 주기를 기다려야 하면 락이 아니라 래치(상대가 정해져 있을 때)나 condition variable(누가 기다리는지 모를 때).
5. 마지막으로 대기 그래프를 그려 본다. 내가 무엇을 쥔 채 무엇을 기다리는지, 그 상대는 무엇을 쥔 채 무엇을 기다릴 수 있는지. 순환이 가능하면 4절의 규칙 가운데 하나로 끊는다.

!!! question "생각해 볼 거리"
    * 5절의 그림에서 A가 L을 잡지 않고 무효화하도록 바꾸면 교착은 사라진다. 그런데 L이 "B가 프레임을 찾아서 핀할 때까지 그 프레임이 무효화되지 않는다"를 지키는 락이었다면, 대신 무엇이 깨질까? [§02](02-critical-section.md)의 "확인한 뒤 행동하기까지의 사이"를 떠올려 보자.
    * 5절의 교착을 A 쪽에서 풀 수도 있을까? 예를 들어 A가 핀된 프레임을 만나면 L을 풀고 기다렸다가 다시 잡는다고 하자. 이 방법이 올바르려면 L을 다시 잡은 뒤 무엇을 더 확인해야 할까?
    * 2절의 두 세션 예에서 PostgreSQL은 교착을 1초 뒤에야 탐지한다. 기다리기 시작하자마자 검사하지 않는 이유는 무엇일까?
