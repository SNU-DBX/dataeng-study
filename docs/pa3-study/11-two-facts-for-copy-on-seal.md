# 11 · Copy-on-Seal에 필요한 두 가지 사실

!!! abstract 목표
    PA3의 Step 3-4(Copy-on-Seal)에는 규칙이 둘 있다. "읽기도 복사한다"와 "원본이 dirty면 먼저 디스크에 쓰고 복사한다"다. 두 규칙의 이유는 PostgreSQL의 동작 두 가지에 있다. 읽기가 페이지를 dirty로 만들 수 있다는 것과, 체크포인트가 모든 풀의 dirty 페이지를 쓴다는 것이다. 이 문서는 그 두 동작을 과제에 필요한 만큼만 다룬다. 규칙 자체는 spec의 Step 3-4에서 다룬다.

## 1 · 사실 1 — 읽기도 페이지를 dirty로 만든다

`SELECT`는 데이터를 바꾸지 않는다. 그런데 **페이지는 바꿀 수 있다.** 직접 확인해 보자. 기본 PostgreSQL 서버에서 10만 행(1429 페이지)을 넣고, `CHECKPOINT`로 dirty 페이지를 모두 디스크에 쓴 다음, 테이블을 읽기만 하고 다시 `CHECKPOINT`한다. checkpointer가 쓴 페이지 수는 `pg_stat_io`에서 볼 수 있다.

```sql
CREATE TABLE h (id int, pad text);
INSERT INTO h SELECT g, repeat('x', 80) FROM generate_series(1, 100000) g;

CHECKPOINT;
SELECT sum(writes) FROM pg_stat_io WHERE backend_type = 'checkpointer' AND object = 'relation';
--  1459          ← 테이블 1429 페이지와 카탈로그 몇 페이지

CHECKPOINT;       -- 그 사이에 아무것도 하지 않았다
--  1459          ← 변화 없음. 쓸 것이 없었다

SELECT count(*) FROM h;      -- 읽기만 한다
CHECKPOINT;
--  2888          ← 1429 페이지를 다시 썼다

SELECT count(*) FROM h;      -- 한 번 더 읽는다
CHECKPOINT;
--  2888          ← 이번에는 변화 없음
```

`SELECT count(*)` 한 번이 테이블의 **모든 페이지를 dirty로** 만들었다. 두 번째 `SELECT`는 그러지 않았다.

원인은 **hint bit**다. PostgreSQL은 행을 읽을 때마다 "이 행을 넣은 트랜잭션이 커밋되었는가"를 확인해야 한다. 이 확인은 싸지 않아서, 한 번 확인한 결과를 그 행의 헤더에 비트로 적어 둔다. 다음에 읽는 쪽은 그 비트만 보면 된다. 방금 넣은 행에는 이 비트가 아직 없으므로 **처음 읽는 쪽이 적는다.** 그 순간 페이지의 내용이 바뀌고, 페이지는 dirty가 된다.

```c title="src/backend/access/heap/heapam_visibility.c"
static inline void
SetHintBits(HeapTupleHeader tuple, Buffer buffer,
			uint16 infomask, TransactionId xid)
{
	...
	tuple->t_infomask |= infomask;
	MarkBufferDirtyHint(buffer, true);
}
```

```c title="src/backend/storage/buffer/bufmgr.c"
/*
 * MarkBufferDirtyHint
 *
 *	Mark a buffer dirty for non-critical changes.
 *
 * This is essentially the same as MarkBufferDirty, except:
 * ...
 * 2. The caller might have only share-lock instead of exclusive-lock on the
 *	  buffer's content lock.
 * ...
 */
```

읽는 쪽은 내용 락을 SHARED로만 쥐고 있는데도 페이지를 고치고 dirty로 표시한다. hint bit가 무엇이고 왜 이렇게 해도 안전한지는 뒤의 과제에서 다룬다. 여기서 필요한 것은 결론 하나다.

> **방금 쓰인 페이지를 처음 읽으면, 그 읽기가 페이지를 dirty로 만든다.**

### sealed 풀에서는

sealed 풀에 들어 있는 것은 대개 방금 `INSERT`된 페이지들이다. hint bit가 아직 적히지 않은, 위 실험의 첫 번째 `SELECT` 직전과 같은 상태다. 그래서 **sealed 풀의 페이지는 읽기만 해도 dirty가 된다.** flush worker가 이미 디스크에 쓰고 지나간 프레임이라면, worker가 모르는 사이에 다시 dirty가 된 것이다.

## 2 · 사실 2 — 체크포인트는 모든 풀의 dirty 페이지를 쓴다

[PA2 Phase 2](../pa2-spec/phase2.md)에서 체크포인트를 만났다. PostgreSQL은 페이지를 고칠 때마다 디스크에 쓰지 않고 dirty인 채로 버퍼에 둔다. 그리고 주기적으로(기본 5분), 서버를 끌 때, 또는 `CHECKPOINT` 명령을 받았을 때 버퍼의 dirty 페이지를 모두 디스크에 쓴다. 그 일을 하는 함수가 `BufferSync()`였고, PA2에서 이것을 풀마다 차례로 돌도록 고쳤다.

```c title="PA2에서 고친 BufferSync()"
void
BufferSync(int flags)
{
	for (int pool_id = 0; pool_id < NBufferPools; pool_id++)
		BufferSyncPool(pool_id, flags);
}
```

PA3와 관련해 알아야 할 것은 셋이다.

**체크포인트는 다른 프로세스가 한다.** [§08](08-postgres-processes.md)에서 본 보조 프로세스 checkpointer다. 백엔드가 하나뿐이라는 가정이 있어도 checkpointer는 떠 있고, 백엔드나 flush worker가 무엇을 하고 있든 **아무 때나** 시작할 수 있다.

**sealed 풀도 쓴다.** `BufferSync()`는 풀의 상태를 보지 않는다. `ACTIVE`든 `SEALED`든 dirty 프레임이 있으면 쓴다. 쓰는 방법은 다른 곳과 같다. 프레임을 잠깐 핀하고, 내용 락을 SHARED로 잡고, 디스크에 쓰고, dirty 표시를 내린다. 프레임의 내용은 바꾸지 않는다.

**풀을 번호 순서대로 돈다.** 0번(메타데이터), 1번, 2번의 순서다. 한 풀 안에서는 쓸 프레임을 테이블과 페이지 번호 순으로 정렬해서 쓰지만, 풀과 풀 사이에는 항상 번호가 작은 풀이 먼저다.

### 같은 페이지가 두 풀에 있다면

원래의 PostgreSQL에서는 한 페이지가 버퍼 풀의 많아야 한 프레임에 있다. 그래서 체크포인트가 프레임을 어떤 순서로 쓰든 결과가 같다. 풀이 여럿이고 같은 페이지의 dirty 프레임이 두 풀에 있다면 이야기가 달라진다. 둘 다 디스크의 같은 자리에 쓰이고, **번호가 큰 풀의 것이 나중에 쓰여 디스크에 남는다.** 그것이 옛 내용이라면 새 내용이 덮어쓰인다.

## 3 · PA3 관점에서

| 이 문서 | PA3에서 |
|---|---|
| 읽기가 dirty를 만든다 (1절) | Step 3-3의 한계가 여기서 나온다. seal한 뒤 `SELECT`만 해도 worker가 비우는 중인 풀의 페이지가 다시 dirty가 될 수 있다 |
| 읽기가 dirty를 만든다 (1절) | Step 3-4에서 읽기도 복사하는 이유다 |
| 체크포인트는 아무 때나, 모든 풀을 쓴다 (2절) | sealed 풀의 프레임을 디스크에 쓰는 프로세스는 worker만이 아니다 |
| 번호가 큰 풀의 것이 디스크에 남는다 (2절) | Step 3-4의 "먼저 쓰고, 복사한다"가 이 경우를 막는다([spec의 Step 3-4](../pa3-spec/steps.md#rule-a)) |

!!! question "생각해 볼 거리"
    * 1절의 실험에서 첫 번째 `CHECKPOINT`와 `SELECT` 사이에 서버를 재시작해도 결과는 같을까? hint bit는 어디에 저장되는가?
    * 같은 페이지의 dirty 프레임이 1번 풀(옛 내용)과 2번 풀(새 내용)에 있다면, 체크포인트는 옛 내용을 먼저, 새 내용을 나중에 쓴다. 그렇다면 이 배치는 안전할까? 체크포인트 말고 1번 풀의 프레임을 디스크에 쓰는 프로세스가 또 있는지 생각해 보자.
