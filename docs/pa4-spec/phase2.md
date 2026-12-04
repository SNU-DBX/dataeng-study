---
icon: lucide/clipboard-list
---

# PA4 Phase 2 — seal 시점의 스냅샷 공개와 보호

**선행 문서**: [PA4 Setup](setup.md), [PA4 Phase 1](phase1.md), [PA3](../pa3-spec/steps.md) (seal과 flush worker의 설계)

**배경 자료**: [PA4 Study](../pa4/index.md) 05~06장

**제출물**: `pgheap_mvcc.c` + `pgheap_reader.c` + `pa4.patch` + `NOTES.md`

---

## 전체 그림

Phase 1에서는 사람이 스냅샷을 export하고, `CHECKPOINT`를 하고, DuckDB가 읽는 동안 데이터 변경을 멈추었다. Phase 2에서는 이 세 가지를 PostgreSQL이 스스로 하게 만든다.

PA3에서 데이터 풀은 가득 차면 seal되고, flush worker가 그 풀을 디스크에 기록한다. **seal은 한 시점을 정한다.** 그 시점까지의 변경은 모두 sealed 풀이나 디스크에 있고, flush가 끝나면 모두 디스크에 있다. 이 시점의 스냅샷을 DuckDB에 공개하면, DuckDB는 파일만 읽고도 그 시점의 데이터베이스를 볼 수 있다.

```text
 backend:  ... INSERT ... → seal ───────────────→ 다음 풀에서 계속 ...
                             │ 스냅샷을 찍는다 (4-3)
                             │ 이때부터 이전 버전을 보존한다 (4-4)
 worker:                     └→ sealed 풀을 디스크에 기록한다 → 스냅샷을 공개한다 (4-3)

 DuckDB:   SET pg_snapshot = 'seal';
           SELECT ...   → 가장 최근에 공개된 스냅샷으로 읽는다
```

| | Phase 1 | Phase 2 |
|---|---|---|
| 서버 | default 빌드 | snudbx 빌드 (PA3) |
| 스냅샷을 만드는 쪽 | 사람 (`pg_export_snapshot()`) | seal하는 backend |
| 파일에 기록되었음을 보장하는 것 | 사람 (`CHECKPOINT`) | flush worker가 공개 전에 기록한다 |
| 이전 버전을 보존하는 것 | export한 트랜잭션 | PostgreSQL (4-4) |
| 읽는 동안의 데이터 변경 | 없다고 가정 | 계속된다. 페이지 락으로 맞춘다 |

| Step | 내용 |
|---|---|
| 4-3 | seal 시점의 스냅샷을 찍고, sealed 풀과 커밋 로그가 디스크에 기록된 뒤 공개한다. 기록 중인 페이지를 reader(DuckDB가 사용하는 PA1의 `pgheap_reader.c`)가 읽지 않게 한다 |
| 4-4 | 스냅샷이 필요로 하는 이전 버전을 보존한다 |
| 4-5 | 분석 (코드 작성 없음, `NOTES.md`) |

---

## 가정 { #assumptions }

[PA3의 가정](../pa3-spec/steps.md#assumptions)은 그대로 유지된다. 거기에 다음을 더한다.

- **테이블의 행을 읽거나 변경하는 backend는 여전히 한 번에 하나다.** 다만 다른 세션이 함께 연결되어 있을 수 있다(DuckDB의 연결 등). 이런 세션은 행을 건드리지 않지만 **XID를 받고 커밋할 수는 있다.**
- **서버를 재시작하면 공개된 스냅샷은 사라진다.** 재시작 뒤 첫 seal이 공개될 때까지는 공개된 스냅샷이 없다. 재시작 전에 얻은 토큰은 사용하지 않는다.
- **동시에 보유되는 서로 다른 스냅샷은 4개 이하다.**
- **크래시 복구 중에 일어나는 seal은 다루지 않는다.** 서버는 정상 종료한 뒤에 다시 띄운다.
- [Phase 1의 가정](phase1.md#assumptions)도 유지된다. 다만 다음 세 가지는 Phase 1과 다르다.
    - 서버는 기본 PostgreSQL이 아니라 snudbx 서버다.
    - DuckDB가 읽는 동안에도 PostgreSQL은 테이블의 페이지를 디스크에 기록한다 (4-3).
    - 스냅샷을 찍은 트랜잭션은 DuckDB가 읽기 전에 끝날 수 있다 (4-4).

---

## Step 4-3. seal 시점의 스냅샷 { #step-4-3 }

**배경 자료**: [Study 05](../pa4/05-what-is-on-disk.md)

### 목표

DuckDB가 `SET pg_snapshot = 'seal'`로 읽은 결과가 **seal 시점의 데이터베이스와 같아야 한다.** DuckDB는 디스크의 파일만 읽으며, DuckDB가 읽는 동안에도 backend와 flush worker는 멈추지 않는다.

### 요구 사항

1. **스냅샷은 seal 시점의 것이다.** seal 전에 커밋된 변경은 모두 보이고, seal 시점에 진행 중이던 트랜잭션의 변경과 seal 뒤의 변경은 보이지 않아야 한다. seal은 어느 문장의 실행 도중에도 일어나므로, **seal하는 backend 자신의 트랜잭션**도 그 시점에 진행 중이다.
2. **공개는 파일이 준비된 뒤에 한다.** 스냅샷이 공개된 시점에는, 그 스냅샷에 보여야 하는 모든 튜플과 그 판정에 필요한 커밋 로그가 디스크의 파일에 있어야 한다.
3. **공개 전에는 보이지 않는다.** 서버를 띄운 뒤 첫 공개 전에는 `snudbx_snapshot_acquire()`가 NULL을 반환한다. 새 스냅샷이 공개되기 전까지는 이전 스냅샷이 공개된 상태로 남는다. 서버가 시작된 뒤에는 **이전 실행에서 만든 스냅샷 파일이 `pg_snapshots`에 남아 있지 않아야 한다.** 정상 종료한 뒤의 재시작도 포함한다.
4. **backend를 멈추지 않는다.** PA3에서 얻은 것을 잃지 않아야 한다. seal하는 backend가 flush를 기다리게 만들지 않는다. seal할 때 backend가 스냅샷 파일 하나를 기록하는 것은 괜찮다.
5. **reader는 기록 중인 페이지를 읽지 않는다.** PostgreSQL이 테이블(main fork)의 블록을 디스크에 기록하는 동안 그 블록의 쓰기 락을 보유한다. reader는 블록을 읽는 동안 읽기 락을 보유한다.
6. default 빌드의 동작은 바뀌지 않는다.

### 구현

판단이 필요 없는 부분은 코드를 제공한다. 새 파일 둘(`page_lock.c`, `seal_snapshot.c`)은 코스 레포를 `git pull`하면 소스 트리에 들어온다. PA2, PA3에서 이미 고친 파일에 넣을 코드는 아래에 있는 것을 그대로 넣는다.

구현은 다음 순서로 한다. 2와 3은 서로 독립이다.

| | 내용 | 파일 |
|---|---|---|
| 1. 준비 | 제공 코드를 넣고 빌드한다 | `buf_internals.h`, `Makefile`, `contrib/snudbx/` |
| 2. 스냅샷 | 스냅샷을 찍고, 공개하고, 내어 준다 (요구 사항 1, 2, 3, 4) | `buf_internals.h`, `buf_init.c`, `seal_snapshot.c`, `bufmgr.c` |
| 3. 페이지 락 | 기록 중인 블록을 reader가 읽지 않게 한다 (요구 사항 5) | `page_lock.c`(제공), `bufmgr.c`, `pgheap_reader.c` |

### 구현 1. 준비

새 파일 둘은 `Makefile`에 등록하기 전에는 컴파일되지 않는다. 아래의 제공 코드를 모두 넣으면 TODO를 채우지 않은 상태로도 두 빌드가 컴파일된다(`SealSnapshotWriteFile()`을 아직 부르지 않는다는 경고가 하나 나온다).

#### (제공) `src/include/storage/buf_internals.h` — 선언과 매크로

`FlushWorkerRegister()`의 선언 근처, `#ifdef SNUDBX` 안에 넣는다.

```c
/* Snapshots of sealed pools (seal_snapshot.c). */
#define SEAL_SNAPSHOT_TOKEN		"seal-%llu"	/* generation */

extern uint64 SealSnapshotAcquire(void);
extern void SealSnapshotRelease(uint64 generation);
extern uint64 SealSnapshotPublishedGeneration(void);

/* Page locks (page_lock.c): the byte that stands for a block. */
#define PAGE_LOCK_FILE			"snudbx_page_lock"
#define PAGE_LOCK_OFFSET(rel, blk) \
	((off_t) (((uint64) ((rel) & 0x7FFFFFFF) << 32) | (blk)))

extern void SealPageLockAcquire(RelFileNumber rel, BlockNumber blk);
extern void SealPageLockRelease(RelFileNumber rel, BlockNumber blk);
```

스냅샷의 토큰은 `SEAL_SNAPSHOT_TOKEN`에 그 스냅샷의 generation을 넣어 만든다. 파일 이름도 이 토큰이다(`pg_snapshots/seal-1`). 스냅샷의 generation은 **그 seal 직전의 `snudbx_generation()` 값**이다. 서버를 띄운 뒤 첫 seal의 스냅샷은 generation 1이다. 파일의 형식은 `pg_export_snapshot()`이 만드는 것과 같아야 한다([Study 02](../pa4/02-snapshot-file.md)). 위 세 `SealSnapshot...` 함수는 제공되는 `contrib/snudbx`가 부르므로 **이름과 시그니처를 바꾸지 않는다.** `seal_snapshot.c`에 추가하는 다른 함수의 선언도 여기에 둔다.

#### (제공) `src/backend/storage/snudbx_buffer/Makefile`

`OBJS`에 두 줄을 더한다.

```make
	page_lock.o \
	seal_snapshot.o
```

#### (제공) `contrib/snudbx/` — 함수 둘

DuckDB와 채점기는 이 두 함수로 스냅샷을 얻는다. DuckDB는 `SET pg_snapshot = 'seal'`일 때 자신의 트랜잭션에서 `SELECT public.snudbx_snapshot_acquire()`를 호출한다(제공 코드, `direct_bind.cpp`).

| 함수 | 반환 | 동작 |
|---|---|---|
| `snudbx_snapshot_acquire()` | `text` | 가장 최근에 공개된 스냅샷의 토큰을 반환하고, **호출한 트랜잭션이 끝날 때까지 그 스냅샷을 보유한다.** 공개된 스냅샷이 없으면 NULL. 한 트랜잭션 안에서 다시 호출하면 같은 토큰을 반환한다. `BEGIN` 없이 호출하면 그 문장이 하나의 트랜잭션이므로, 문장이 끝날 때 보유도 끝난다 |
| `snudbx_published_generation()` | `bigint` | 가장 최근에 공개된 스냅샷의 generation. 공개된 스냅샷이 없으면 NULL |

**`snudbx--1.0.sql`**: 파일 끝에 추가한다.

```sql
CREATE FUNCTION snudbx_snapshot_acquire()
RETURNS text
AS 'MODULE_PATHNAME', 'snudbx_snapshot_acquire'
LANGUAGE C STRICT VOLATILE;

CREATE FUNCTION snudbx_published_generation()
RETURNS bigint
AS 'MODULE_PATHNAME', 'snudbx_published_generation'
LANGUAGE C STRICT;
```

**`snudbx.c`**: `#include`들 사이에 `#include "access/xact.h"`를 넣고, 파일 끝에 다음을 추가한다. `snudbx_snapshot_acquire()`는 트랜잭션 안에서 처음 불릴 때 `SealSnapshotAcquire()`로 스냅샷을 보유하고, 트랜잭션이 커밋되거나 어보트될 때 `SealSnapshotRelease()`로 놓는다.

```c
PG_FUNCTION_INFO_V1(snudbx_snapshot_acquire);
PG_FUNCTION_INFO_V1(snudbx_published_generation);

static uint64 held_generation = 0;	/* by the current transaction */

static void
release_at_xact_end(XactEvent event, void *arg)
{
	if (held_generation != 0 &&
		(event == XACT_EVENT_COMMIT || event == XACT_EVENT_ABORT ||
		 event == XACT_EVENT_PREPARE))
	{
		SealSnapshotRelease(held_generation);
		held_generation = 0;
	}
}

/*
 * Token of the published snapshot, held until the transaction ends.  Within
 * one transaction it is always the same one.  NULL if nothing is published.
 */
Datum
snudbx_snapshot_acquire(PG_FUNCTION_ARGS)
{
	static bool registered = false;

	if (!registered)
	{
		RegisterXactCallback(release_at_xact_end, NULL);
		registered = true;
	}
	if (held_generation == 0)
		held_generation = SealSnapshotAcquire();
	if (held_generation == 0)
		PG_RETURN_NULL();
	PG_RETURN_TEXT_P(cstring_to_text(psprintf(SEAL_SNAPSHOT_TOKEN,
											  (unsigned long long) held_generation)));
}

/*
 * Generation of the published snapshot, or NULL.
 */
Datum
snudbx_published_generation(PG_FUNCTION_ARGS)
{
	int64		g = (int64) SealSnapshotPublishedGeneration();

	if (g == 0)
		PG_RETURN_NULL();
	PG_RETURN_INT64(g);
}
```

확장 모듈을 다시 빌드한 뒤에는 `DROP EXTENSION snudbx; CREATE EXTENSION snudbx;`로 새 함수를 등록한다.

### 구현 2. 스냅샷

#### (TODO) `src/include/storage/buf_internals.h`, `buf_init.c` — 공유 상태

스냅샷을 찍는 것은 backend이고 공개하는 것은 flush worker다. 둘이 주고받을 상태와, "지금 공개된 스냅샷이 무엇인가"를 `BufferPoolControl`에 둔다. 필드의 구성은 자유이며, **PA3까지의 필드 뒤, `pools[]` 앞에** 추가한다. 초기화는 PA3와 같은 자리(`BufferPoolCtl`을 처음 만들 때)에서 한다. 이 필드들은 PA3의 `pool_lock`으로 보호한다.

#### (TODO) `src/backend/storage/snudbx_buffer/seal_snapshot.c` — 스냅샷

| TODO | 위치 | 구현할 것 |
|---|---|---|
| `(4-3 a)` | 새 함수 | 스냅샷을 찍는 함수와 공개하는 함수. 이름과 인자는 자유다 |
| `(4-3 b)` | `SealSnapshotPublishedGeneration()` | 가장 최근에 공개된 스냅샷의 generation. 없으면 0 |
| `(4-3 c)` | `SealSnapshotAcquire()` | 가장 최근에 공개된 스냅샷의 generation을 반환한다. 공개된 것이 없으면 0. Step 4-4에서는 여기서 보유를 시작한다 |
| `(4-3 d)` | `SealSnapshotWriteFile()`의 일부 | 스냅샷 파일에 이 backend 자신의 XID를 진행 중으로 기록해야 하는 경우 |

`SealSnapshotRelease()`는 Step 4-4에서 구현한다(`TODO (4-4)`). Step 4-3에서는 비워 둔다.

`SealSnapshotAcquire()`, `SealSnapshotRelease()`, `SealSnapshotPublishedGeneration()`은 제공되는 `contrib/snudbx`가 부른다.

`SealSnapshotWriteFile(path)`는 지금 시점의 스냅샷을 `path`에 기록하고 그 스냅샷의 `xmin`을 반환한다. 파일의 형식은 `ExportSnapshot()`이 만드는 것과 같다. `TODO (4-3 d)`를 채우지 않아도 파일은 만들어지지만, 요구 사항 1을 만족하지 못한다.

다음을 정해 구현한다.

- 공개하기 전에 무엇이 디스크에 기록되어 있어야 하는가 (요구 사항 2)
- 두 함수를 `bufmgr.c`의 어디에서 부를 것인가 (요구 사항 1, 2, 4)
- 이전 실행의 스냅샷 파일을 어디에서 지울 것인가 (요구 사항 3). 서버가 시작될 때 한 번만 실행되는 자리여야 한다. flush worker는 `ERROR`로 끝나면 다시 시작된다는 점에 유의한다
- `TODO (4-3 d)`: seal하는 backend 자신의 트랜잭션 (요구 사항 1)

관련된 PostgreSQL 함수와 자료구조는 다음과 같다. 무엇을 하는지는 Study 05와 소스의 주석에 있다.

| 이름 | 위치 |
|---|---|
| `GetSnapshotData()` | `storage/ipc/procarray.c` |
| `ExportSnapshot()` | `utils/time/snapmgr.c`. `TODO (4-3 d)`에 해당하는 부분을 이 함수가 어떻게 하는지, 그대로 사용할 수 없는 이유가 무엇인지 본다 |
| `DeleteAllExportedSnapshotFiles()` | `utils/time/snapmgr.c`. PostgreSQL이 남은 스냅샷 파일을 지우는 방법이다. 언제 불리는지 확인한다(`xlog.c`). 디렉터리 이름 `pg_snapshots`는 `snapmgr.c` 밖에서 매크로로 쓸 수 없으므로 문자열로 적는다. 이 두 파일은 읽기만 한다(고칠 수 있는 파일은 [제출](#submit)의 목록에 있다) |
| `AllocateFile()`, `FreeFile()` | `storage/file/fd.c` |

#### (TODO) `src/backend/storage/snudbx_buffer/bufmgr.c` — 부를 자리

PA3에서 고친 `SealBufferPool()`, `FlushAndResetBufferPool()`, `FlushBufferPool()`이 seal과 flush의 순서를 정한다. 스냅샷을 찍는 함수와 공개하는 함수를 이 흐름의 알맞은 자리에서 부른다. 스핀락을 보유한 채로는 부르지 않는다.

### 구현 3. 페이지 락

#### (제공) `src/backend/storage/snudbx_buffer/page_lock.c`

| 함수 | 동작 |
|---|---|
| `SealPageLockAcquire(rel, blk)` | 블록의 쓰기 락을 얻을 때까지 기다린다 |
| `SealPageLockRelease(rel, blk)` | 락을 놓는다 |

한 프로세스는 한 번에 블록 하나의 락만 보유한다.

락은 `$PGDATA/snudbx_page_lock` 파일에 건다. 블록 하나가 이 파일의 1바이트에 대응하고(`PAGE_LOCK_OFFSET`), 파일에 내용은 기록하지 않는다. 락의 종류는 open file description 락(`F_OFD_SETLKW`)이다. reader 쪽 제공 코드도 같은 파일과 같은 오프셋을 사용한다.

#### (TODO) `src/backend/storage/snudbx_buffer/bufmgr.c` — 페이지 락

버퍼를 디스크에 기록하는 `FlushBuffer()`에서, **테이블의 블록을 `smgrwrite()`로 기록하는 동안** 그 블록의 락을 보유한다. reader가 파일에서 읽는 것은 일반 테이블의 블록뿐이다. 그 밖의 블록(인덱스, 카탈로그 등)에는 락을 걸지 않아도 되고, 걸어도 된다. `smgrwrite()`가 `ERROR`를 내도 락이 남지 않아야 한다.

#### (TODO) `pa1/src/pgdirect/pgheap_reader.c` — `pgh_scan_next()`

블록을 읽는 동안 읽기 락을 보유한다. 락 함수는 제공된다(`pgheap_mvcc.h`).

| 함수 | 동작 |
|---|---|
| `pgh_pagelock_acquire(s->pagelock, blk, e)` | 블록의 읽기 락을 얻는다. 0 또는 -1 |
| `pgh_pagelock_release(s->pagelock, blk)` | 락을 놓는다 |

`s->pagelock`이 NULL이면(락 파일이 없는 서버) 두 함수는 아무것도 하지 않는다. 락은 블록을 읽는 동안에만, 한 번에 하나만 보유한다. PostgreSQL이 이 락을 기다리기 때문이다.

### 테스트

기본 동작은 다음과 같이 확인할 수 있다. snudbx 서버를 `shared_buffers = 16MB`, `buffer_pools = 3`으로 띄운다.

```sql
-- psql (세션 W)
CREATE EXTENSION IF NOT EXISTS snudbx;
CREATE TABLE small(id int, v int);
INSERT INTO small SELECT g, 1 FROM generate_series(1, 1000) g;
CREATE TABLE fill(id int, pad text);
SELECT snudbx_generation(), snudbx_published_generation();
--  1 | (null)                                  ← 아직 seal이 없었다

-- 풀 하나를 채워 seal을 일으킨다
INSERT INTO fill SELECT g, repeat('x', 400) FROM generate_series(1, 40000) g;
SELECT snudbx_generation(), snudbx_published_generation();
--  2 | 1                                       ← flush가 끝나면 generation 1의 스냅샷이 공개된다
```

```sql
-- duckdb (ATTACH는 Setup 2절과 같고, port=5432)
SET pg_snapshot = 'seal';
SELECT count(*), sum(v) FROM small;             -- 1000, 1000   (CHECKPOINT 없이 읽힌다)
```

행을 바꾸어도 새 seal이 공개되기 전에는 DuckDB의 결과가 그대로이고, seal을 한 번 더 일으키면 바뀐다.

```sql
-- 세션 W
UPDATE small SET v = 2;
-- duckdb
SELECT count(*), sum(v) FROM small;             -- 1000, 1000   (PostgreSQL에서는 1000, 2000)
-- 세션 W
INSERT INTO fill SELECT g, repeat('x', 400) FROM generate_series(1, 40000) g;
-- duckdb
SELECT count(*), sum(v) FROM small;             -- 1000, 2000
```

공개는 flush가 끝난 뒤에 일어나므로 seal 직후에는 `snudbx_published_generation()`이 아직 이전 값일 수 있다.

이 예는 요구 사항의 일부만 확인한다. 나머지 요구 사항을 확인하는 경우는 스스로 만든다. flush worker는 `kill -STOP`으로 멈추고 `kill -CONT`로 다시 움직이게 할 수 있다. worker가 멈춘 동안 seal이 두 번째로 일어나면 backend는 worker를 기다리며 멈춘다(PA3의 동작). 위의 4만 행 `INSERT`는 한 번에 seal을 두 번 일으킬 수 있으므로, worker를 멈추고 시험할 때는 더 작은 `INSERT`를 사용한다.

---

## Step 4-4. 이전 버전의 보존

**배경 자료**: [Study 06](../pa4/06-keeping-old-versions.md)

### 목표

4-3의 스냅샷은 그 시점의 이전 버전이 파일에 남아 있을 때만 쓸모가 있다. PostgreSQL은 DuckDB가 읽고 있다는 것을 모르므로, 필요한 버전을 `VACUUM`이나 page pruning으로 제거할 수 있다. 이 step에서는 **스냅샷이 필요로 하는 버전을 PostgreSQL이 제거하지 않게 한다.**

### 요구 사항

1. 다음 스냅샷이 필요로 하는 이전 버전은 제거되지 않는다.
    - 찍었지만 아직 공개되지 않은 스냅샷
    - 가장 최근에 공개된 스냅샷
    - 어떤 트랜잭션이 `snudbx_snapshot_acquire()`로 보유하고 있는 스냅샷
2. 위 어디에도 해당하지 않게 된 스냅샷은 더 이상 보호하지 않고, 그 파일을 삭제한다. 보유한 트랜잭션이 커밋되거나 어보트되면 보유가 끝난다.
3. 보호는 필요한 만큼만 한다. 어떤 스냅샷도 필요로 하지 않는 버전은 기본 PostgreSQL과 같이 제거될 수 있어야 한다.
4. `snudbx_buffer/`와 `contrib/snudbx/` 밖의 변경은 `#ifdef SNUDBX` 안에 둔다. default 빌드의 동작은 바뀌지 않는다.

### 구현

이 step에서는 자료구조와 함수의 구성을 정해 주지 않는다. 요구 사항을 만족하면 어떤 구성이든 된다.

#### (TODO) `seal_snapshot.c`, `buf_internals.h` — 보호할 스냅샷

4-3에서 만든 두 함수의 동작을 다음과 같이 완성한다. 두 함수는 제공되는 `contrib/snudbx`가 짝지어 부른다.

| 함수 | 4-4에서 더할 것 |
|---|---|
| `SealSnapshotAcquire()` | 반환하는 스냅샷의 보유를 시작한다. 여러 트랜잭션이 같은 스냅샷을 보유할 수 있다 |
| `SealSnapshotRelease()` (`TODO (4-4)`) | 그 스냅샷의 보유를 하나 끝낸다 |

#### (TODO) `src/backend/storage/ipc/procarray.c` — 기준선

PostgreSQL이 "제거해도 되는가"를 판단하는 기준선은 `ComputeXidHorizons()`가 계산한다(Study 06). 보호할 스냅샷들이 이 계산에 반영되게 한다.

`procarray.c`는 `snudbx_buffer/` 밖의 파일이므로 추가하는 줄은 모두 `#ifdef SNUDBX` 안에 둔다. 헤더는 다음과 같이 넣는다.

```c
#ifdef SNUDBX
#include "storage/buf_internals.h"
#endif
```

- 기준선들 사이에는 지켜야 하는 순서가 있고, 그 함수의 `Assert`가 이를 확인한다(`--enable-cassert` 빌드에서만 걸린다). 하나만 늦추면 순서가 깨질 수 있다.
- `ComputeXidHorizons()`는 매우 자주 불린다. 여기서 부르는 함수는 짧아야 하고, 다른 락을 기다리면 안 된다(스핀락은 된다).
- 이 함수는 공유 메모리가 준비되기 전에도 불릴 수 있다.

### 테스트

4-3의 예에서 이어서 한다. 다른 세션 H가 스냅샷을 보유한다.

```sql
-- psql (세션 H)
BEGIN;
SELECT snudbx_snapshot_acquire();               -- seal-2
```

세션 W가 행을 바꾸고, seal을 일으키고, `VACUUM`한다.

```sql
-- 세션 W
UPDATE small SET v = 3;
INSERT INTO fill SELECT g, repeat('x', 400) FROM generate_series(1, 40000) g;
VACUUM small;
CHECKPOINT;
```

DuckDB에서 세션 H가 보유한 토큰으로 읽으면 보유한 시점의 결과가 나와야 한다.

```sql
-- duckdb
SET pg_snapshot = 'seal-2';
SELECT count(*), sum(v) FROM small;             -- 1000, 2000
SET pg_snapshot = 'seal';
SELECT count(*), sum(v) FROM small;             -- 1000, 3000
```

4-4가 없으면 첫 질의에서 행이 사라지거나 오류가 난다.

!!! info "`VACUUM`이 파일을 줄이는 경우"
    `VACUUM`은 테이블 끝의 빈 페이지를 잘라 파일을 줄이기도 한다. DuckDB는 읽는 동안 테이블에 `ACCESS SHARE` 락을 보유하고, `VACUUM`은 `ACCESS EXCLUSIVE` 락을 얻지 못하면 줄이기를 포기하므로, DuckDB가 읽는 도중에는 파일이 줄어들지 않는다. 직접 만든 프로그램으로 파일을 읽어 시험할 때는 이 보호가 없다.

!!! warning "스냅샷을 오래 보유하면"
    보유한 동안에는 이전 버전이 제거되지 않으므로 `UPDATE`를 반복하면 테이블이 계속 커진다. 테이블이 풀 하나보다 커지면 PA3의 `all data buffer pools are in use` 오류가 날 수 있다. 4-4가 동작한 결과이고 구현의 오류가 아니다. 시험할 때는 보유한 세션을 오래 열어 두지 않는다. 세션 H가 트랜잭션을 끝내면 그 스냅샷 파일은 삭제된다.

```sql
-- 세션 H
COMMIT;
```

```bash
ls $PGBASE/pgdata/pg_snapshots        # 가장 최근에 공개된 것 하나만 남는다
```

---

## Step 4-5. 분석 { #step-4-5 }

코드는 작성하지 않는다. 답은 코스 레포 `pa4/NOTES.md` 양식에 작성한다. 문제는 넷이고, 문제의 전문과 답의 분량은 양식에 있다.

| | 문제 | 관련 step |
|---|---|---|
| 1 | 가시성 판정 연습. [Phase 1의 Step 4-2](phase1.md#practice)에서 **구현 전에** 작성한 것이다 | 4-2 |
| 2 | 자신의 구현에서 고른 것: `struct pgh_xact`의 구성, 보호 중인 스냅샷의 목록 | 4-2, 4-4 |
| 3 | 스냅샷을 찍는 자리와 공개하는 자리. 각각을 앞이나 뒤로 옮기면 어느 요구 사항이 깨지는가 | 4-3 |
| 4 | PA4가 정한 설계 하나를 골라 다른 방법과 비교한다 | 4-3, 4-4 |

---

## 제출 { #submit }

PA4는 Phase 1과 Phase 2를 함께 제출한다. 다음을 Gradescope에 한 번에 올린다. 마감 전에는 여러 번 제출할 수 있고, 마지막 제출이 채점된다. Phase 2를 끝내지 못했다면 `pa4.patch` 없이 제출해도 Step 4-1과 4-2는 채점된다.

| 파일 | 내용 |
|---|---|
| `pgheap_mvcc.c` | Phase 1 |
| `pgheap_reader.c` | PA1의 reader에 Step 4-2와 4-3의 변경을 넣은 것 |
| `pa4.patch` | PostgreSQL 소스 트리의 모든 변경. 이름은 반드시 `pa4.patch` |
| `NOTES.md` | 코스 레포 `pa4/NOTES.md` 양식 |

### 패치 만들기

PA2, PA3와 같은 명령이고 기준도 같은 `pa2-base`다. 패치에는 PA2, PA3, PA4의 변경이 모두 들어간다.

```bash
cd $PGBASE/postgres-18
git add -A .
git diff --relative pa2-base > $PGBASE/pa4.patch
```

패치가 건드릴 수 있는 경로는 PA3의 여덟에 `procarray.c`를 더한 다음 아홉이다. 그 밖의 파일이 포함되면 Phase 2는 채점 없이 반려된다.

```
src/include/**
src/backend/utils/init/globals.c
src/backend/utils/misc/guc_tables.c
src/backend/storage/lmgr/lwlock.c
src/backend/storage/snudbx_buffer/**
src/backend/storage/ipc/procarray.c
src/backend/postmaster/postmaster.c
src/backend/postmaster/bgworker.c
contrib/snudbx/**
```

### Gradescope에서 보이는 것

- 점수는 step별로(Step 4-1 … Step 4-4) 보인다. step마다 로컬 채점기와 같은 기초 항목은 결과와 실패 이유가 보이고, 그 밖의 항목은 합친 점수만 보인다. **이 점수가 자동 채점의 최종 점수다.** 마지막 제출의 점수를 사용한다.
- 패치가 반려되었거나(허용 경로 밖, 적용 실패) 빌드가 실패하면 그 이유가 보인다.
- **Phase 1과 Phase 2는 따로 채점한다.** 패치가 반려되거나 빌드가 실패해도 Step 4-1, 4-2의 점수는 나온다.
- `NOTES.md`는 자동 채점하지 않고 따로 채점한다.
