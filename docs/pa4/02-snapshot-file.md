# 02 · 스냅샷 파일

!!! abstract "목표"
    스냅샷 파일의 형식을 알고, 어떤 XID가 스냅샷 시점에 종료되었는지를 판정하는 방법을 이해한다.

## 1 · export와 import

| | 수행하는 쪽 | 동작 |
|---|---|---|
| export | 세션 A: `SELECT pg_export_snapshot()` | 자신의 스냅샷을 파일로 기록하고, 그 파일의 이름(토큰)을 반환한다 |
| import | 세션 B: `SET TRANSACTION SNAPSHOT '토큰'` | 그 파일을 읽어 자신의 스냅샷으로 사용한다 |

PA4에서는 **DuckDB가 import하는 쪽**이며, SQL을 거치지 않고 파일을 직접 읽는다. 파일은 `$PGDATA/pg_snapshots/<토큰>`에 생성되고 **세션 A의 트랜잭션이 종료되면 삭제된다.** 그 이후에는 해당 시점의 이전 버전이 보존된다는 보장이 없기 때문이다.

## 2 · 파일 형식

```text title="세션 A가 export한 파일의 내용"
vxid:2/2
pid:871981
dbid:5
iso:2
ro:0
xmin:755
xmax:758
xcnt:1
xip:755
sof:0
sxcnt:0
rec:0
```

| 항목 | 뜻 |
|---|---|
| `vxid` … `ro`, `rec` | export한 세션의 정보. 판정에는 쓰이지 않는다 |
| `xmin`, `xmax` | [01장](01-versions-and-snapshots.md)의 두 경계 |
| `xcnt`, `xip` | 스냅샷 시점에 진행 중이던 트랜잭션의 수와 XID |
| `sof`, `sxcnt`, `sxp` | 진행 중이던 서브트랜잭션에 관한 항목. 아래 3절 |

항목의 순서는 고정되어 있다. 파일을 읽는 코드는 `snapmgr.c`의 `ImportSnapshot()`이다.

## 3 · 서브트랜잭션은 다루지 않는다

`SAVEPOINT` 안에서 데이터를 변경하면 그 부분은 별도의 XID를 할당받는다. 이것을 서브트랜잭션이라고 하며, `ROLLBACK TO`로 그 부분만 취소할 수 있게 하기 위한 것이다. 스냅샷 파일의 `sof`, `sxcnt`, `sxp` 항목이 진행 중인 서브트랜잭션을 나타낸다.

PA4는 서브트랜잭션을 다루지 않는다. 서브트랜잭션이 없으면 이 항목들은 언제나 `sof:0`, `sxcnt:0`이고 `sxp` 줄은 없다.

## 4 · 관련 코드

XID가 스냅샷 시점에 진행 중이었는지는 `snapmgr.c`의 `XidInMVCCSnapshot()`이 판정한다. 이 함수에서 `suboverflowed`, `subxip`, `takenDuringRecovery`가 나오는 부분은 서브트랜잭션과 standby에 관한 것이다.
