# 02 · 임계 구역과 메모리 순서

!!! abstract 목표
    두 프로세스가 공유 메모리의 같은 값을 읽고 쓸 때 생기는 문제를 네 가지로 나누어 본다. 각 문제가 어떤 장치를 필요로 하는지 알면, 뒤의 문서들에서 다루는 스핀락, LWLock, 래치, condition variable이 각각 무엇을 위한 것인지가 분명해진다.

## 1 · PA2에는 왜 이런 문제가 없었나

PA2의 풀 제어 구조체(`BufferPoolControl`)는 공유 메모리에 있었지만, 그 값을 바꾸는 프로세스는 백엔드 하나였다. 활성 풀을 바꾸는 것도, 풀을 seal하는 것도, sealed 풀을 비우고 `READY`로 되돌리는 것도 모두 같은 프로세스가 순서대로 했다. 한 프로세스는 자기가 쓴 값을 자기가 쓴 순서대로 본다. 그래서 락이 필요 없었다.

PA3에서는 sealed 풀을 비우는 일을 다른 프로세스가 한다. 한 프로세스가 쓴 값을 **다른 프로세스가, 쓰는 도중에** 읽게 된다. [PA0 §18](../pa0/18-concurrency.md)에서 스레드를 가지고 본 문제들이 그대로 나타난다. 스레드가 아니라 프로세스지만, 공유 메모리에 있는 값에 대해서는 차이가 없다.

아래 네 가지는 서로 다른 문제이고, 해결하는 장치도 다르다.

## 2 · 문제 1 — 읽고, 고치고, 쓰는 사이에 끼어든다

가장 익숙한 문제다. PA0에서 본 `cnt++`이 그 예였다.

```text title="src/backend/storage/lmgr/README.barrier"
Even very simple write operations often require additional synchronization.
For example, it's not safe for multiple writers to simultaneously execute
this code (supposing x is a pointer into shared memory):

    x->foo++;

Although this may compile down to a single machine-language instruction,
the CPU will execute that instruction by reading the current value of foo,
adding one to it, and then storing the result back to the original address.
If two CPUs try to do this simultaneously, both may do their reads before
either one does their writes.  Such a case could be made safe by using an
atomic variable and an atomic add.  See port/atomics.h.
```

값 하나를 "읽고 → 고치고 → 쓰는" 동안 다른 프로세스가 같은 값을 고치면 한쪽의 갱신이 사라진다. 대상이 **값 하나**라면 해결책은 원자적 연산이다. PostgreSQL은 `pg_atomic_uint32`와 `pg_atomic_fetch_add_u32()`, `pg_atomic_compare_exchange_u32()` 같은 함수를 제공한다. PA2에서 풀의 `next_free_slot`을 `pg_atomic_fetch_add_u32()`로 올린 것, [PA2 §04](../pa2-study/04-buffer-state.md)에서 버퍼의 `state`를 CAS로 고친 것이 이 해결책이다.

## 3 · 문제 2 — 여러 값이 함께 바뀌어야 한다

원자적 연산은 값 하나를 지킨다. 그런데 공유 상태는 대개 **여러 값이 함께 어떤 약속을 지키고 있다.** 예를 들어 다음과 같은 약속을 생각해 보자.

> `count`는 `items[]`에 들어 있는 원소의 수다.

원소를 하나 넣으려면 `items[count]`에 쓰고 `count`를 올려야 한다. 두 번의 쓰기 사이에는 약속이 깨져 있는 순간이 있다. 그 순간에 다른 프로세스가 두 값을 읽으면 약속이 깨진 상태를 보게 된다. 각 값을 원자적으로 쓴다고 해도 달라지지 않는다. 문제는 값 하나가 아니라 **두 값의 관계**에 있기 때문이다.

이럴 때 필요한 것이 **임계 구역(critical section)** 이다. 약속이 잠시 깨지는 구간 전체를 한 번에 한 프로세스만 지나가게 한다. 쓰는 쪽은 그 구간 안에서 여러 값을 고치고, 읽는 쪽도 같은 구간 안에서 읽는다. 그러면 읽는 쪽은 "고치기 전"이나 "다 고친 뒤"만 본다.

PostgreSQL에서 임계 구역을 만드는 도구는 둘이다. 구간이 아주 짧으면 **스핀락**([§03](03-spinlock.md)), 그보다 길거나 읽는 쪽이 여럿이면 **LWLock**([§04](04-lwlock.md))이다.

!!! warning "읽는 쪽도 들어가야 한다"
    임계 구역은 쓰는 쪽만 지켜서는 소용이 없다. 쓰는 쪽이 락을 잡고 두 값을 고치는 동안, 락을 잡지 않고 읽는 프로세스는 여전히 중간 상태를 볼 수 있다. 락 없이 읽어도 되는 경우는 따로 이유가 있을 때뿐이다. 예를 들어 값 하나만 읽고, 그 값이 조금 낡았어도 문제가 없도록 뒤에서 다시 확인하는 경우다.

## 4 · ⭐️⭐️⭐️ 문제 3 — 쓴 순서대로 보이지 않는다

세 번째 문제는 직관에 가장 어긋난다. PostgreSQL 소스에 이것만 설명하는 문서가 있다.

```text title="src/backend/storage/lmgr/README.barrier"
Suppose x is a pointer to a structure stored in shared memory, and that the
entire structure has been initialized to zero bytes.  One backend executes
the following code fragment:

    x->foo = 1;
    x->bar = 1;

Meanwhile, at approximately the same time, another backend executes this
code fragment:

    bar = x->bar;
    foo = x->foo;

The second backend might end up with foo = 1 and bar = 1 (if it executes
both statements after the first backend), or with foo = 0 and bar = 0 (if
it executes both statements before the first backend), or with foo = 1 and
bar = 0 (if the first backend executes the first statement, the second
backend executes both statements, and then the first backend executes the
second statement).

Surprisingly, however, the second backend could also end up with foo = 0
and bar = 1.  The compiler might swap the order of the two stores performed
by the first backend, or the two loads performed by the second backend.
Even if it doesn't, on a machine with weak memory ordering (such as PowerPC
or ARM) the CPU might choose to execute either the loads or the stores
out of order.  This surprising result can lead to bugs.
```

첫 번째 백엔드는 `foo`를 먼저, `bar`를 나중에 썼다. 그런데 두 번째 백엔드가 "`bar`는 이미 1인데 `foo`는 아직 0"인 상태를 볼 수 있다. 코드에 적힌 순서가 다른 프로세스에게 보이는 순서를 보장하지 않는다는 뜻이다. 원인은 둘이다.

* **컴파일러.** 한 프로세스 안에서 결과가 같다면 컴파일러는 문장의 순서를 바꿀 수 있다. `foo`와 `bar`에 쓰는 순서는 그 프로세스 혼자서는 구별할 수 없으므로, 바꿔도 된다고 판단할 수 있다.
* **CPU.** 컴파일러가 순서를 지켜 주어도, CPU가 메모리 읽기와 쓰기를 실제로 수행하는 순서를 바꿀 수 있다.

문서는 이어서 실제로 버그가 되는 흔한 모양을 든다. 3절의 `count`와 `items[]`가 바로 이것이다.

```text title="src/backend/storage/lmgr/README.barrier"
A common pattern where this actually does result in a bug is when adding items
onto a queue.  The writer does this:

    q->items[q->num_items] = new_item;
    ++q->num_items;

The reader does this:

    num_items = q->num_items;
    for (i = 0; i < num_items; ++i)
        /* do something with q->items[i] */

This code turns out to be unsafe, because the writer might increment
q->num_items before it finishes storing the new item into the appropriate slot.
```

쓰는 쪽은 "원소를 먼저 넣고, 그 다음에 개수를 올렸다"고 생각하지만, 읽는 쪽은 올라간 개수를 먼저 보고 아직 쓰이지 않은 자리를 읽을 수 있다. 그리고 이어지는 문장이 이 문제의 성격을 요약한다.

```text title="src/backend/storage/lmgr/README.barrier"
Note that these types of highly counterintuitive bugs can *only* occur when
multiple processes are interacting with the same memory segment.  A given
process always perceives its *own* writes to memory in program order.
```

한 프로세스는 자기가 쓴 것을 항상 쓴 순서대로 본다. PA2에서 아무 문제가 없었던 이유이고, PA3에서 같은 코드가 위험해지는 이유다.

### 해결: 락, 또는 메모리 배리어

같은 문서가 권하는 첫 번째 해결책은 단순하다.

```text title="src/backend/storage/lmgr/README.barrier"
The simplest (and often best) way to avoid memory ordering bugs is to
protect the data structures involved with an lwlock.
```

**락으로 임계 구역을 만들면 순서 문제도 함께 풀린다.** 락의 획득과 해제가 순서를 강제하는 지점이기 때문이다. 스핀락의 구현이 지켜야 하는 조건이 이렇게 적혀 있다.

```c title="src/include/storage/s_lock.h"
/*
 * ...
 *	On platforms with weak memory ordering, the TAS(), TAS_SPIN(), and
 *	S_UNLOCK() macros must further include hardware-level memory fence
 *	instructions to prevent similar re-ordering at the hardware level.
 *	TAS() and TAS_SPIN() must guarantee that loads and stores issued after
 *	the macro are not executed until the lock has been obtained.  Conversely,
 *	S_UNLOCK() must guarantee that loads and stores issued before the macro
 *	have been executed before the lock is released.
 * ...
 */
```

락을 잡은 뒤에 적힌 읽기와 쓰기는 락을 얻기 전에 실행되지 않고, 락을 풀기 전에 적힌 읽기와 쓰기는 락이 풀리기 전에 모두 실행된다. 따라서 쓰는 쪽이 락 안에서 값 세 개를 쓰고 풀었다면, 그 뒤에 **같은 락을 잡은** 프로세스는 세 값이 모두 쓰인 상태를 본다. 락 안에서 어떤 순서로 썼는지는 상관없다. 밖에서는 "한꺼번에 바뀐 것"으로 보인다.

락을 쓰지 않고 순서만 강제하는 방법도 있다. **메모리 배리어**(`pg_memory_barrier()`, `pg_read_barrier()`, `pg_write_barrier()`)다. 배리어 앞에 적힌 메모리 접근이 배리어 뒤에 적힌 것보다 먼저 실행되도록 컴파일러와 CPU 양쪽에 강제한다. 위의 큐 예제는 쓰는 쪽이 두 쓰기 사이에, 읽는 쪽이 두 읽기 사이에 배리어를 넣으면 안전해진다. 다만 같은 문서가 배리어의 한계도 길게 적어 두었다. 쓰는 프로세스가 둘 이상이면 소용없고, 필요한 배리어가 한두 개를 넘으면 차라리 락을 쓰라는 것이다. 이 가이드와 PA3에서는 배리어를 직접 쓰지 않고, 락이 배리어 노릇을 한다는 사실만 이용한다.

!!! note "원자적 변수의 읽기와 쓰기에는 배리어가 없다"
    `pg_atomic_uint32`를 쓴다고 순서 문제가 사라지지는 않는다. `port/atomics.h`는 함수마다 배리어 여부를 적어 두는데, `pg_atomic_fetch_add_u32()`나 `pg_atomic_compare_exchange_u32()`는 "Full barrier semantics"이지만 단순한 `pg_atomic_read_u32()`와 `pg_atomic_write_u32()`는 "No barrier semantics"다. 원자적 변수 둘에 차례로 `write`한 것을 다른 프로세스가 그 순서로 본다는 보장은 없다.

## 5 · 문제 4 — 확인한 뒤 쓰기까지의 사이

네 번째는 값을 읽는 순간이 아니라 **읽은 것을 가지고 행동하기까지의 사이**에 생기는 문제다. 확인할 때는 참이었던 것이 행동할 때는 거짓이 되어 있다.

버퍼 관리자에 좋은 예가 있다. 백엔드가 버퍼 테이블에서 페이지를 찾아 핀하는 과정이다([PA2 §08](../pa2-study/08-buffer-alloc.md)).

```c title="src/backend/storage/buffer/bufmgr.c — BufferAlloc()"
	/* see if the block is in the buffer pool already */
	LWLockAcquire(newPartitionLock, LW_SHARED);
	existing_buf_id = BufTableLookup(&newTag, newHash);
	if (existing_buf_id >= 0)
	{
		...
		/*
		 * Found it.  Now, pin the buffer so no one can steal it from the
		 * buffer pool, and check to see if the correct data has been loaded
		 * into the buffer.
		 */
		buf = GetBufferDescriptor(existing_buf_id);

		valid = PinBuffer(buf, strategy);

		/* Can release the mapping lock as soon as we've pinned it */
		LWLockRelease(newPartitionLock);
```

"테이블에서 프레임 번호를 찾는다"와 "그 프레임을 핀한다"는 별개의 동작이다. 그 사이에 다른 프로세스가 그 프레임을 희생양으로 골라 다른 페이지로 바꿔 버리면, 백엔드는 엉뚱한 페이지를 핀하게 된다. 그래서 **찾는 것부터 핀하는 것까지를 파티션 락 안에서** 한다. 프레임을 다른 페이지로 바꾸려면 테이블에서 항목을 지워야 하고, 그러려면 같은 락을 EXCLUSIVE로 잡아야 하므로, SHARED로 잡고 있는 동안에는 그 일이 일어날 수 없다. 핀하고 나면 핀이 프레임을 지켜 주므로 락을 풀어도 된다. 주석의 마지막 줄이 그 뜻이다.

이 문제의 해결책은 "확인과 행동을 하나의 임계 구역에 넣는다"이다. 넣을 수 없다면 **락을 잡은 뒤에 다시 확인**한다. 락 없이 본 값은 힌트일 뿐이고, 락 안에서 다시 본 값만 믿을 수 있다.

## 6 · PostgreSQL의 "critical section"은 다른 뜻이다

PostgreSQL 소스에서 `critical section`이라는 말을 만나면 주의해야 한다. 대개 위에서 말한 임계 구역이 아니라 다음 매크로를 가리킨다.

```c title="src/include/miscadmin.h"
#define START_CRIT_SECTION()  (CritSectionCount++)

#define END_CRIT_SECTION() \
do { \
	Assert(CritSectionCount > 0); \
	CritSectionCount--; \
} while(0)
```

락을 잡지 않는다. 카운터 하나를 올릴 뿐이다. 그 효과는 오류 처리에 나타난다.

```c title="src/backend/utils/error/elog.c — errstart()"
		/*
		 * If we are inside a critical section, all errors become PANIC
		 * errors.  See miscadmin.h.
		 */
		if (CritSectionCount > 0)
			elevel = PANIC;
```

`START_CRIT_SECTION()`과 `END_CRIT_SECTION()` 사이에서 난 `ERROR`는 `PANIC`이 된다. "이 구간은 중간에 그만둘 수 없다. 그만두게 된다면 공유 상태를 믿을 수 없으니 서버를 다시 시작해야 한다"는 표시다. 페이지를 고치는 것과 그 변경을 로그에 남기는 것을 묶을 때 쓴다.

| | 임계 구역 (이 가이드의 용어) | `START_CRIT_SECTION()` |
|---|---|---|
| 목적 | 한 번에 한 프로세스만 들어가게 한다 | 구간 안에서 오류로 빠져나가지 못하게 한다 |
| 수단 | 스핀락, LWLock | 카운터. 락이 아니다 |
| 어기면 | 다른 프로세스가 중간 상태를 본다 | `ERROR`가 `PANIC`이 되어 서버가 재시작된다 |

이 가이드에서 "임계 구역"은 항상 왼쪽 뜻이다.

## 7 · 문제와 장치

네 가지 문제와 그것을 푸는 장치를 한자리에 모으면 다음과 같다.

| 문제 | 장치 |
|---|---|
| 값 하나를 읽고 고쳐 쓰는 사이에 끼어든다 | 원자적 연산 (`pg_atomic_*`) |
| 여러 값이 함께 바뀌어야 한다 | 임계 구역: 스핀락([§03](03-spinlock.md)) 또는 LWLock([§04](04-lwlock.md)) |
| 쓴 순서대로 보이지 않는다 | 락(배리어를 포함한다), 또는 메모리 배리어 |
| 확인한 뒤 행동하기까지의 사이 | 확인과 행동을 같은 락 안에서. 또는 락을 잡고 다시 확인 |

여기에 없는 것이 하나 있다. 지금까지는 모두 "동시에 건드려도 깨지지 않게 하는" 장치였다. 두 프로세스가 일을 나누려면 반대 방향의 장치도 필요하다. **상대가 무언가를 해 줄 때까지 기다리는 것**과 **상대를 깨우는 것**이다. 래치([§05](05-latch.md))와 condition variable([§06](06-condition-variable.md))이 그것이다. 그리고 락과 기다림을 섞어 쓰다 보면 서로를 영원히 기다리는 상황이 생길 수 있다([§07](07-deadlock.md)).

## 8 · PA3 관점에서

PA3에서 백엔드와 flush worker가 풀 제어 구조체를 함께 보게 되면, 네 문제가 모두 나타난다.

| 문제 | PA3에서 |
|---|---|
| 값 하나의 갱신 | PA2에서 풀의 빈 자리를 원자적 연산으로 받은 것이 이 경우였다 |
| 여러 값이 함께 | 풀을 seal할 때와, 비운 풀을 다시 쓸 수 있게 되돌릴 때 값 여러 개가 함께 바뀐다 |
| 순서 | worker가 풀을 비운 뒤 쓰는 값들이 다른 프로세스에게 쓴 순서와 다르게 보이면, 아직 차 있는 풀을 빈 풀로 알고 쓰게 될 수 있다 |
| 확인과 행동 사이 | 백엔드가 sealed 풀에서 페이지를 찾아 쓰는 동안, worker가 그 풀을 비울 수 있다 |

첫 줄을 빼면 PostgreSQL이 대신 해 주는 것이 없다. PA2에서 새로 만든 공유 상태이므로, 지키는 장치도 새로 두어야 한다.

!!! question "생각해 볼 거리"
    * 4절의 `foo`·`bar` 예에서, 두 번째 백엔드가 `foo = 0, bar = 1`을 보는 일을 막으려면 **누가** 락을 잡아야 할까? 쓰는 쪽만 잡으면 충분할까?
    * 어떤 값을 한 프로세스만 쓰고 다른 프로세스들은 읽기만 한다. 값은 `int` 하나다. 이 값을 읽는 쪽이 락 없이 읽어도 되려면 어떤 조건이 필요할까? (힌트: 읽은 값이 조금 낡았을 때 무슨 일이 생기는가? `README.barrier`의 "Eight-byte loads and stores aren't necessarily atomic" 항목도 읽어 보자.)
    * 5절의 코드에서 `LWLockRelease(newPartitionLock)`를 `PinBuffer()` 앞으로 옮기면 어떤 일이 생길 수 있을까? 구체적인 순서를 하나 만들어 보자.
