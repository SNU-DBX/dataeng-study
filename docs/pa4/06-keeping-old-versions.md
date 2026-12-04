# 06 · 이전 버전은 언제 제거되는가

!!! abstract "목표"
    PostgreSQL은 필요 없어진 이전 버전을 제거한다. 이 장에서는 Step 4-4에 필요한 세 가지를 알아본다.

    - 이전 버전은 언제 제거되는가
    - 제거해도 되는지는 무엇을 기준으로 판단하는가
    - 대응하는 프로세스가 없는 대상은 어떻게 보호되는가

## 1 · `SELECT`에 의한 제거

이전 버전을 제거하는 것은 `VACUUM`만이 아니다. 페이지를 읽을 때 여유 공간이 부족하면 그 자리에서 정리하는데, 이를 page pruning이라고 한다. 다음은 한 페이지에 들어 있는 40행을 모두 `UPDATE`한 뒤의 결과이며, `VACUUM`은 실행하지 않았다.

```text
UPDATE 직후                     버전 80개
SELECT count(*) 1회 실행 후      버전 40개
```

정리에는 페이지의 배타 락이 필요한데, `SELECT`는 이 락을 바로 얻을 수 있을 때만 정리하고 그렇지 않으면 건너뛴다. 정리 과정에서 남은 행들이 페이지의 한쪽으로 모이므로 행의 위치도 바뀐다. 관련 코드는 `pruneheap.c`의 `heap_page_prune_opt()`다.

## 2 · 기준선 (horizon)

어떤 트랜잭션이 삭제한 버전은, 그 트랜잭션을 진행 중으로 보는 스냅샷이 더 이상 없을 때 제거할 수 있다. 각 backend는 자신이 가진 가장 오래된 스냅샷의 `xmin`을 `PGPROC.xmin`에 공개하며, PostgreSQL은 이 값들 중 가장 오래된 것을 제거의 기준선으로 사용한다.

기준선은 `procarray.c`의 `ComputeXidHorizons()`가 계산하며, page pruning과 `VACUUM` 모두 이 결과를 사용한다. 결과 구조체 `ComputeXidHorizonsResult`의 각 필드가 무엇의 기준선인지는 주석에 설명되어 있다.

## 3 · 프로세스가 없는 대상의 보호

`SET TRANSACTION SNAPSHOT`으로 스냅샷을 import한 backend는 `ProcArrayInstallImportedXmin()`을 통해 그 스냅샷의 `xmin`을 자신의 `PGPROC.xmin`에 기록한다(`snapmgr.c`, `procarray.c`).

replication slot은 다른 서버가 읽어 갈 이전 버전을 보존하는데, slot에는 대응하는 backend가 없을 수 있다. `ComputeXidHorizons()`가 slot의 `xmin`을 어디서 어떻게 반영하는지 확인해 보자.
