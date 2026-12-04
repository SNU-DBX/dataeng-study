# 03 · 커밋 로그

!!! abstract "목표"
    종료된 트랜잭션의 커밋 여부가 어디에 어떤 형식으로 기록되는지 알고, 관련 PostgreSQL 코드를 읽을 수 있게 한다.

## 1 · `pg_xact`

`$PGDATA/pg_xact/`에는 XID마다 2비트의 상태가 기록된다. 흔히 커밋 로그(CLOG)라고 부른다.

| 상태 (`clog.h`) | 뜻 |
|---|---|
| in progress | 아직 기록되지 않았다 |
| committed | 커밋되었다 |
| aborted | 어보트되었다 |
| sub-committed | 서브트랜잭션의 상태. PA4에서는 다루지 않는다 |

8KB 페이지가 연속된 파일들로 이루어지며, 페이지에는 헤더가 없다.

## 2 · SLRU

PostgreSQL은 이 페이지들을 공유 메모리의 버퍼에 일부만 올려 두고 사용한다. 이 캐시를 SLRU(simple LRU)라고 하며, 파일 하나에 들어가는 페이지 수와 파일 이름의 형식도 SLRU가 정한다(`slru.c`). XID로부터 페이지와 바이트 위치를 계산하는 매크로는 `clog.c`의 앞부분에 정의되어 있다. 과제 코드에는 여기에 쓰이는 상수가 `pg_ondisk_format.h`의 "commit log" 절에 옮겨져 있다.

## 3 · 관련 코드

| 함수 | 파일 | 동작 |
|---|---|---|
| `TransactionIdDidCommit()` | `transam.c` | 트랜잭션이 커밋되었는지 판정한다 |
| `TransactionIdGetStatus()` | `clog.c` | `pg_xact`에서 상태를 읽는다 |

`transam.c`에 있는 `TransactionIdDidAbort()`의 주석도 참고한다. 서버가 비정상 종료되었을 때 진행 중이던 트랜잭션이 커밋 로그에 어떤 상태로 남는지 설명되어 있다.
