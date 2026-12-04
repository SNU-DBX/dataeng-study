# 05 · 파일에는 언제 무엇이 있는가

!!! abstract "목표"
    DuckDB는 디스크의 파일만 읽는다. 이 장에서는 Step 4-3에 필요한 세 가지를 알아본다.

    - 커밋된 내용은 언제 파일에 기록되는가
    - 스냅샷에는 무엇이 들어가고 무엇이 빠지는가
    - 기록 중인 페이지를 다른 프로세스가 읽으면 무엇을 보게 되는가

## 1 · 커밋과 파일

| 대상 | 커밋 직후의 위치 | 파일에 기록되는 시점 |
|---|---|---|
| 행 | 버퍼 풀 | 페이지가 flush될 때 |
| 커밋 상태 | CLOG의 공유 메모리 버퍼 | 체크포인트 등 이후의 시점 |

커밋은 WAL이 디스크에 기록되는 시점에 확정된다. 실제로 확인하면 다음과 같다.

```text
XID 828의 커밋 직후, pg_xact 파일에 기록된 상태    in progress
CHECKPOINT 실행 후                               committed
```

CLOG의 dirty 페이지를 디스크에 기록하는 함수는 `CheckPointCLOG()`(`clog.c`)다.

## 2 · 스냅샷의 생성

`GetSnapshotData()`(`procarray.c`)는 모든 backend를 순회하며 진행 중인 XID를 수집한다. 이때 **자신의 XID는 목록에 포함하지 않는다.** 자신의 트랜잭션이 만든 변경은 자신에게 보여야 하기 때문이다.

`ExportSnapshot()`(`snapmgr.c`)은 이 스냅샷을 파일로 기록한다. 함수의 주석에서 다음 내용을 확인할 수 있다.

- 자신의 XID를 별도로 추가하는 이유
- 파일이 삭제되는 시점 (`AtEOXact_Snapshot()`)

각 backend가 다른 backend에 공개하는 자신의 상태(XID, `xmin`)는 `PGPROC` 구조체에 있다(`src/include/storage/proc.h`).

## 3 · 기록 중인 페이지의 읽기

PostgreSQL은 8KB 페이지를 한 번의 `write`로 기록하지만, 다른 프로세스의 `read`는 그 중간 상태를 읽을 수 있다. 즉 앞부분은 이전 내용이고 뒷부분은 새 내용인 페이지(torn page)를 읽을 수 있다. PostgreSQL 내부에서는 버퍼의 content lock([PA2 가이드 §05](../pa2-study/05-pin-lock-lwlock.md))이 이를 막는다.

여러 프로세스가 파일의 일부 구간에 대한 접근 순서를 맞추는 방법으로 **파일 락**이 있다.

```c
struct flock fl = { .l_type = F_RDLCK,      /* 읽기 락. 쓰기 락은 F_WRLCK, 해제는 F_UNLCK */
                    .l_whence = SEEK_SET, .l_start = 위치, .l_len = 길이 };
fcntl(fd, F_OFD_SETLKW, &fl);               /* 락을 얻을 때까지 대기한다 */
```

| 성질 | 내용 |
|---|---|
| 범위 | 파일의 일부 바이트 구간에만 걸 수 있다. 그 구간이 실제로 존재하지 않아도 된다 |
| 종류 | 읽기 락은 여러 쪽이 동시에 가질 수 있고, 쓰기 락은 한 쪽만 가질 수 있다 |
| 권고적 성격 | 락을 요청하지 않는 프로세스의 접근은 막지 못한다(advisory lock) |
| 소유 단위 | `F_OFD_*` 락은 **열린 파일 기술(open file description)** 이 소유하며, 파일을 닫거나 프로세스가 종료되면 해제된다. 기존의 `F_SETLKW` 락은 프로세스가 소유한다 |

자세한 내용은 `fcntl`의 설명서(터미널에서 `man 2 fcntl`)의 "Open file description locks" 절에 있다.

PostgreSQL의 LWLock은 `ERROR`가 나면 자동으로 해제되지만 파일 락은 그렇지 않다. `ERROR`가 날 수 있는 구간에서 반드시 실행되어야 하는 정리 코드는 `PG_TRY()` / `PG_FINALLY()` / `PG_END_TRY()`로 감싼다(`src/include/utils/elog.h`의 주석).
