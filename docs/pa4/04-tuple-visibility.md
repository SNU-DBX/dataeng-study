# 04 · 튜플 하나의 가시성

!!! abstract "목표"
    한 버전이 스냅샷에 보이는지를 판정하는 PostgreSQL 함수 `HeapTupleSatisfiesMVCC()`(`heapam_visibility.c`)를 읽을 수 있게 한다.

## 1 · 판정 순서

[01장](01-versions-and-snapshots.md)의 두 질문을 `t_xmin`과 `t_xmax`에 차례로 적용한다.

| 순서 | 대상 | 질문 | 답이 "아니오"이면 |
|---|---|---|---|
| 1 | `t_xmin` | 스냅샷 시점에 종료되었는가? | 보이지 않는다 |
| 2 | `t_xmin` | 커밋되었는가? | 보이지 않는다 |
| 3 | `t_xmax` | 스냅샷 시점에 종료되었는가? | 보인다 |
| 4 | `t_xmax` | 커밋되었는가? | 보인다 |

네 질문에 모두 "예"이면, 삽입과 삭제가 모두 스냅샷에 반영된 것이므로 보이지 않는다. `t_xmax`가 없거나 행 잠금이면 3, 4번은 묻지 않고 보인다고 판정한다.

실제 코드에서는 hint bit를 먼저 확인하므로 순서가 달라 보인다. hint bit로 2번이나 4번의 답을 미리 알 수 있기 때문이다.

## 2 · 함수에 등장하는 이름

| 이름 | 뜻 |
|---|---|
| `TransactionIdIsCurrentTransactionId()` | XID가 **판정을 수행하는 backend 자신**의 트랜잭션인지 확인한다 |
| `HeapTupleHeaderGetCmin()`, `GetCmax()`, `curcid` | 같은 트랜잭션 안에서 **몇 번째 명령**이 삽입하거나 삭제했는지를 나타낸다. 자신의 트랜잭션이 만든 변경을 판정할 때 쓰인다 |
| `HEAP_XMIN_COMMITTED` 등 (hint bit) | 커밋 로그를 조회한 결과를 튜플 헤더에 기록해 둔 플래그([PA3 가이드 §11](../pa3-study/11-two-facts-for-copy-on-seal.md)). 정의는 `htup_details.h`. 과제 코드에서는 `pg_ondisk_format.h`의 `PGO_HEAP_*` |
| `SetHintBits()` | hint bit를 기록하고 페이지를 dirty로 표시한다 |
| `HEAP_MOVED_OFF`, `HEAP_MOVED_IN` | PostgreSQL 9.0 이전의 `VACUUM FULL`이 남긴 플래그 |
| `HEAP_XMAX_IS_LOCKED_ONLY()` | `t_xmax`가 삭제가 아니라 행 잠금을 나타내는지 확인한다 |
| `HEAP_XMAX_IS_MULTI` | `t_xmax`가 XID가 아니라 MultiXact ID임을 나타낸다 |

## 3 · 행 잠금과 MultiXact

**행 잠금**은 `SELECT ... FOR UPDATE` 등으로 트랜잭션이 끝날 때까지 다른 트랜잭션이 그 행을 갱신하거나 삭제하지 못하게 하는 것이다. 데이터는 변경되지 않으며, 잠금을 건 트랜잭션의 XID가 `t_xmax`에 기록된다.

여러 트랜잭션이 같은 행에 잠금을 걸면 XID 하나로는 표현할 수 없다. 이때 PostgreSQL은 그 트랜잭션들의 집합에 **MultiXact ID**를 부여해 `t_xmax`에 기록한다. MultiXact ID는 XID와 별개의 번호 체계이며, 구성원 목록은 `$PGDATA/pg_multixact/`에 저장된다.

## 4 · 페이지에서 튜플 보기

`pageinspect` 확장으로 페이지에 있는 튜플의 `t_xmin`, `t_xmax`, hint bit를 볼 수 있다.

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;

SELECT lp, t_xmin, t_xmax, raw_flags
FROM heap_page_items(get_raw_page('t', 0)),          -- 테이블 t의 0번 블록
     LATERAL heap_tuple_infomask_flags(t_infomask, t_infomask2)
ORDER BY lp;
```

- `raw_flags`에는 `t_infomask`에 켜져 있는 비트의 이름이 나온다. `HEAP_XMIN_COMMITTED`와 `HEAP_XMIN_INVALID`가 함께 있으면 frozen이다.
- `get_raw_page()`는 버퍼 풀의 페이지를 보여 준다. 파일의 내용은 `CHECKPOINT`를 한 뒤에야 이것과 같아진다.
- hint bit는 그 튜플을 읽은 트랜잭션이 기록한다. 따라서 `SELECT`를 한 번 실행하기 전과 후에 출력이 다를 수 있다.

[Phase 1 명세의 Step 4-2](../pa4-spec/phase1.md#practice)는 이 출력으로 튜플의 가시성을 판정하는 연습에서 시작한다.
