---
icon: lucide/clipboard-list
---

# PA4 Phase 1 — 스냅샷으로 힙 파일 읽기

**선행 문서**: [PA4 Setup](setup.md) (개발 환경 준비)

**배경 자료**: [PA4 Study](../pa4/index.md) 01~04장

**제출물**: `pgheap_mvcc.c` + `pgheap_reader.c`

---

## 전체 그림

PA1의 reader는 테이블 파일에 있는 모든 튜플을 반환한다. 그런데 파일에는 커밋되지 않은 튜플, 삭제된 튜플, 어보트된 트랜잭션의 튜플이 함께 들어 있다. 그래서 PA1은 데이터를 적재하고 `CHECKPOINT`한 뒤 더는 바꾸지 않는 테이블만 다루었고, DuckDB는 `LOCK TABLE ... IN SHARE MODE`로 데이터 변경을 막고 읽었다.

PA4의 목표는 **PostgreSQL이 데이터를 계속 변경하는 동안에도 DuckDB가 한 시점의 행만 읽게 하는 것**이다. 그 시점은 PostgreSQL의 스냅샷으로 정한다.

```text
 PA1
   DuckDB:  LOCK TABLE (SHARE) → 파일의 모든 튜플을 반환

 PA4 Phase 1
   psql:    BEGIN; SELECT pg_export_snapshot();  → 토큰      (트랜잭션을 열어 둔다)
   DuckDB:  SET pg_snapshot = '토큰';
            LOCK TABLE (ACCESS SHARE) → 그 스냅샷에 보이는 튜플만 반환
                 ├─ pg_snapshots/<토큰>        스냅샷     (Step 4-1)
                 ├─ pg_xact/                  커밋 로그   (Step 4-2)
                 └─ base/<db>/<relfilenode>   테이블     (PA1)
```

| | PA1 | PA4 Phase 1 |
|---|---|---|
| 반환하는 튜플 | 파일의 모든 튜플 | 스냅샷에 보이는 튜플 |
| 읽는 파일 | 테이블 파일 | 테이블 파일, 스냅샷 파일, 커밋 로그 |
| 테이블 락 | `SHARE` (데이터 변경을 막는다) | `ACCESS SHARE` (데이터 변경을 막지 않는다) |
| 구현하는 곳 | `pgheap_reader.c`의 함수 일곱 개 | `pgheap_mvcc.c`, `pgh_scan_next()` |

PA4는 두 phase로 진행한다. Phase 1은 이 문서의 두 step이고, DuckDB 확장만 고친다.

| Phase | Step | 내용 |
|---|---|---|
| 1 | 4-1 | 스냅샷 파일을 읽고, 트랜잭션이 스냅샷 시점에 종료되었는지 판정한다 |
| 1 | 4-2 | 커밋 로그를 읽고, 튜플이 스냅샷에 보이는지 판정한다 |
| 2 | 4-3 ~ 4-5 | PostgreSQL이 seal 시점의 스냅샷을 공개하고 보호한다 ([Phase 2](phase2.md)) |

---

## 가정 { #assumptions }

- **(Phase 1의 임시 가정) 기본 PostgreSQL 서버를 사용한다.** PA2의 default 빌드이고, 여러 세션이 동시에 데이터를 변경해도 된다([Setup 2절](setup.md#phase1)).
- **(Phase 1의 임시 가정) DuckDB가 읽는 동안 PostgreSQL은 그 테이블의 페이지를 디스크에 기록하지 않는다.** 읽기 전에 `CHECKPOINT`를 하고, 읽는 동안에는 그 테이블을 변경하지 않는다.
- **(Phase 1의 임시 가정) 스냅샷을 export한 트랜잭션은 DuckDB가 읽는 동안 열려 있다.**
- **같은 데이터베이스에서 만든 스냅샷만 사용한다.** standby에서 만든 스냅샷은 다루지 않는다.
- **reader는 PostgreSQL의 파일을 고치지 않는다.** hint bit도 기록하지 않는다.
- **PostgreSQL 9.0 이전의 `VACUUM FULL`이 남긴 튜플(`HEAP_MOVED_OFF`, `HEAP_MOVED_IN`)은 없다.**
- **서브트랜잭션은 없다.** `SAVEPOINT`와 PL/pgSQL의 `EXCEPTION` 블록을 사용하지 않는다. 스냅샷 파일이나 커밋 로그에서 서브트랜잭션을 만나면 오류로 처리한다.
- **MultiXact는 행 잠금만 다룬다.** `t_xmax`가 MultiXact ID이고 그 안에 행을 삭제하거나 갱신한 트랜잭션이 있으면 오류로 처리한다.

---

## 구현 규칙 { #rules }

PA1과 같이 **함수별 명세는 소스의 주석에 있다.** `pa1/src/pgdirect/pgheap_mvcc.c`의 각 함수 위에 인자, 해야 할 일, 오류, 반환값, 대응하는 PostgreSQL 코드가 적혀 있다.

- **구현할 곳은 소스에 `TODO`로 표시되어 있다.** 표시는 다음과 같고, 두 줄 사이에 코드를 작성한다.

    ```c
        /* --- TODO (4-X x) -------------------------------------------
         * 채울 내용의 설명
         */

        /* ------------------------------------- end of TODO (4-X x) --- */
    ```

- PostgreSQL의 헤더는 사용할 수 없다. 필요한 디스크 형식(튜플 헤더의 비트, 예약된 XID, 커밋 로그 파일의 배치)은 PA1과 같이 `pg_ondisk_format.h`에 상수로 제공된다.
- 필요한 보조 함수는 `pgheap_mvcc.c` 안에 추가한다.
- `pgheap_mvcc.c`와 `pgheap_reader.c` 외의 파일은 고치지 않는다.
- 채점은 함수별로 하며 부분 점수가 있다. 오류는 -1을 반환하는지만 보고, 메시지의 문구는 채점하지 않는다.

---

## Step 4-1. 스냅샷

**배경 자료**: [Study 01](../pa4/01-versions-and-snapshots.md), [02](../pa4/02-snapshot-file.md)

### 목표

`pg_export_snapshot()`이 만든 파일을 읽고, 어떤 XID가 스냅샷 시점에 진행 중이었는지 판정한다.

### 구현

`pgheap_mvcc.c`에서 다음을 구현한다.

| TODO | 위치 | 구현할 것 |
|---|---|---|
| `(4-1 a)` | `pgh_snapshot_import()` | 스냅샷 파일을 읽어 `pgh_snapshot`을 채운다 |
| `(4-1 b)` | `pgh_xid_in_snapshot()` | XID가 스냅샷 시점에 진행 중이었는지 판정한다 |

### 테스트

4-1까지만 구현한 상태에서는 아직 튜플을 거르지 않는다. 대신 **DuckDB의 오류 메시지가 바뀐다.** [Step 4-2의 테스트](#test)와 같은 순서로 토큰을 설정하고 `SELECT`하면, DuckDB는 스냅샷 파일을 읽은 다음 커밋 로그 핸들을 연다. `pgh_snapshot_import()`가 성공하면 그다음 단계에서 멈춘다.

| 상태 | 오류 메시지 |
|---|---|
| 아무것도 구현하지 않음 | `... pgh_snapshot_import: not implemented` |
| `pgh_snapshot_import()`를 구현함 | `... pgh_xact_open: not implemented` |
| 존재하지 않는 토큰 | `pgh_snapshot_import()`가 남긴 메시지 |

`(4-1 b)`의 결과는 Step 4-2를 마친 뒤 DuckDB의 결과로 확인한다.

---

## Step 4-2. 커밋 로그와 가시성

**배경 자료**: [Study 03](../pa4/03-commit-log.md), [04](../pa4/04-tuple-visibility.md)

### 목표

`pg_xact`를 읽어 종료된 트랜잭션이 커밋되었는지 판정하고, 튜플 하나가 스냅샷에 보이는지 판정한다. 그 판정을 PA1의 스캔에 넣는다.

### 가시성 판정 연습 { #practice }

**구현을 시작하기 전에** 실제 페이지에 있는 튜플의 가시성을 직접 판정하고, 그 결과를 `NOTES.md`의 1번에 작성한다. 여기서 만든 테이블과 판정 결과는 아래 [테스트](#test)에서 구현을 확인하는 데 그대로 사용한다.

세션 셋을 사용한다. 세션 W는 문장마다 커밋하고, 세션 O는 트랜잭션을 열어 두며, 세션 A가 스냅샷을 만든다. 세션 A의 트랜잭션은 테스트가 끝날 때까지 열어 둔다.

```sql
-- 세션 W
CREATE EXTENSION IF NOT EXISTS pageinspect;
CREATE TABLE v(id int, val int);
INSERT INTO v VALUES (0, 0);   VACUUM FREEZE v;
INSERT INTO v VALUES (1, 10);
BEGIN; INSERT INTO v VALUES (2, 20); ROLLBACK;
INSERT INTO v VALUES (3, 30);  DELETE FROM v WHERE id = 3;
INSERT INTO v VALUES (4, 40);  BEGIN; SELECT * FROM v WHERE id = 4 FOR UPDATE; COMMIT;
INSERT INTO v VALUES (5, 50);

-- 세션 O: 커밋하지 않고 둔다
BEGIN;
DELETE FROM v WHERE id = 5;
INSERT INTO v VALUES (6, 60);

-- 세션 A: 스냅샷을 만든다
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT pg_export_snapshot();

-- 세션 O
COMMIT;

-- 세션 W: 스냅샷 뒤의 변경
INSERT INTO v VALUES (7, 70);
UPDATE v SET val = 11 WHERE id = 1;
CHECKPOINT;
```

페이지의 튜플은 다음 질의로 본다([Study 04의 4절](../pa4/04-tuple-visibility.md)).

```sql
SELECT lp, t_xmin, t_xmax, get_byte(t_data, 0) AS id, get_byte(t_data, 4) AS val,
       array_to_string(ARRAY(SELECT replace(f, 'HEAP_', '') FROM unnest(raw_flags) f
                             WHERE f LIKE 'HEAP_XM%'), ' ') AS flags
FROM heap_page_items(get_raw_page('v', 0)),
     LATERAL heap_tuple_infomask_flags(t_infomask, t_infomask2)
ORDER BY lp;
```

`NOTES.md`의 1번에 다음을 작성한다.

1. 스냅샷 파일(`$PGDATA/pg_snapshots/<토큰>`)의 `xmin`, `xmax`, `xcnt`, `xip` 줄
2. 위 질의의 출력
3. 튜플 9개 각각에 대한 판정. 튜플마다 다음을 적는다.
    - `t_xmin`의 트랜잭션은 스냅샷 시점에 종료되어 있었는가, 종료되었다면 커밋되었는가. 그렇게 판단한 근거(스냅샷의 어느 값, 어느 hint bit)
    - `t_xmax`에 대해서도 같은 것. `t_xmax`를 볼 필요가 없는 튜플이면 그 이유
    - 결과: 보인다 / 보이지 않는다
4. hint bit만으로 판정하면 결과가 달라지는 튜플은 어느 것이며, 왜 달라지는가

판정한 결과는 세션 A에서 `SELECT * FROM v`를 실행한 결과와 같아야 한다.

### 구현

`pgheap_mvcc.c`에서 다음을 구현한다.

| TODO | 위치 | 구현할 것 |
|---|---|---|
| `(4-2 a)` | `struct pgh_xact` | 커밋 로그 핸들이 가지고 있어야 할 것 |
| `(4-2 b)`, `(4-2 c)` | `pgh_xact_open()`, `pgh_xact_close()` | 핸들을 열고 닫는다 |
| `(4-2 d)` | `pgh_xact_status()` | `pg_xact`에서 XID의 상태를 읽는다 |
| `(4-2 e)` | `pgh_xid_did_commit()` | 종료된 트랜잭션이 커밋되었는지 판정한다 |
| `(4-2 f)` | `pgh_tuple_visible()` | 튜플이 스냅샷에 보이는지 판정한다 |

`pgh_xact_status()`는 튜플마다 불리므로 아래의 [성능](#performance) 요구는 여기서 결정된다.

#### `pgheap_reader.c` — `pgh_scan_next()`

PA1에서 작성한 `pgh_scan_next()`에 가시성 판정을 넣는다.

`struct pgh_scan`(`pgheap_types.h`)에 필드 셋이 추가되었다. Phase 1에서는 앞의 둘을 사용한다.

| 필드 | 내용 | 사용하는 곳 |
|---|---|---|
| `s->snap` | 이 스캔이 사용할 스냅샷. NULL이면 스냅샷 없이 읽는다 | Phase 1 |
| `s->xact` | 커밋 로그 핸들. `s->snap`이 NULL이 아니면 함께 설정되어 있다 | Phase 1 |
| `s->pagelock` | 페이지 락 | Phase 2 (Step 4-3) |

- `s->snap`이 NULL이 아니면 스냅샷에 보이지 않는 튜플은 반환하지 않고 다음 튜플로 넘어간다.
- `s->snap`이 NULL이면 **PA1과 똑같이** 동작한다.
- `pgh_tuple_visible()`이 -1을 반환하면 스캔도 -1로 끝난다.

### 성능 { #performance }

스냅샷을 사용한 스캔이 PA1의 스캔보다 지나치게 느려지면 안 된다. hint bit가 아직 기록되지 않은 큰 테이블에서는 모든 튜플에 대해 커밋 로그를 조회하게 되며, 채점에서는 이런 테이블로 확인한다. 로컬 채점기에도 이 항목이 들어 있다.

### 테스트 { #test }

[가시성 판정 연습](#practice)에서 만든 테이블 `v`를 그대로 사용한다. 세션 A가 받은 토큰을 DuckDB에 준다.

```sql
LOAD 'build/release/extension/postgres_scanner/postgres_scanner.duckdb_extension';
ATTACH 'host=localhost port=5433 dbname=postgres' AS pg (TYPE postgres, READ_ONLY);
SET pg_direct_read = true;
USE pg.public;

SET pg_snapshot = '00000002-00000002-1';      -- 세션 A가 받은 토큰
SELECT id, val FROM v ORDER BY id;            -- 연습에서 판정한 결과, 세션 A의 결과와 같다

SET pg_snapshot = '';
SELECT id, val FROM v ORDER BY id;            -- PA1과 같다: 파일의 튜플 9개 전부
```

- 세션 A는 export한 뒤에 **데이터를 변경하지 않아야** 한다. 세션 A가 변경한 행은 세션 A 자신에게만 보이므로 DuckDB의 결과와 달라진다.
- 세션 A의 트랜잭션을 끝내면 스냅샷 파일이 삭제되어 DuckDB는 오류를 낸다.
- 이 테이블에서 종료된 트랜잭션에는 모두 hint bit가 있어서 커밋 로그를 읽지 않아도 답이 나온다. 커밋 로그를 읽는 경로는 hint bit가 없는 테이블로 확인해야 한다. 테이블을 만든 뒤 PostgreSQL에서 한 번도 읽지 않고 `CHECKPOINT`만 하면 hint bit가 없다.

---

## 제출 { #submit }

Phase 1만 따로 제출하지 않는다. PA4는 Phase 1과 Phase 2를 **한 번에** 제출하고([Phase 2의 제출](phase2.md#submit)), Step 4-1과 4-2도 그 제출에서 채점된다.

Phase 1에서 제출하는 파일은 둘이다.

| 파일 | 내용 |
|---|---|
| `pgheap_mvcc.c` | 이 문서에서 구현한 파일. 이름은 반드시 `pgheap_mvcc.c` |
| `pgheap_reader.c` | PA1의 함수 일곱 개에 Step 4-2의 변경을 넣은 것. 이름은 반드시 `pgheap_reader.c` |

두 파일은 `~/2026-2-data-engineering/pa1/src/pgdirect/`에 있다. 패치로 만들지 않고 파일 그대로 올린다.

- 채점은 제공 코드에 **이 두 파일만** 넣어서 한다. 다른 파일을 고쳤다면 그 변경은 반영되지 않는다.
- `pgheap_reader.c`가 빠지면 PA1의 스캔부터 동작하지 않으므로 대부분의 항목이 실패한다.
- **Step 4-1과 4-2의 점수는 Phase 2와 관계없이 나온다.** `pa4.patch`가 없거나 반려되어도, PA3를 끝내지 못했어도 이 두 파일만으로 채점된다.
