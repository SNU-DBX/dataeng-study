---
icon: lucide/wrench
---

# PA4 Setup — 개발 환경 준비하기

PA4는 새 소스 트리를 받지 않는다. **Phase 1은 PA1의 소스 트리를, Phase 2는 PA3까지 고친 PostgreSQL 소스 트리를 이어서 고친다.**

---

## 1. 소스 받기

```bash
cd ~/2026-2-data-engineering && git pull
```

```
pa4/
├── duckdb-ext/      → ../pa1 을 가리키는 심볼릭 링크 (Phase 1. Phase 2의 Step 4-3에서도 한 곳을 고친다)
├── PostgreSQL/      → ../pa2/PostgreSQL 을 가리키는 심볼릭 링크 (Phase 2)
├── local-grader/    로컬 채점기 (4절)
└── NOTES.md         답을 적어 제출하는 양식
```

`git pull`을 하면 PA1 폴더에 PA4의 제공 코드가 들어온다.

| 파일 (`pa1/src/pgdirect/`) | 내용 |
|---|---|
| `pgheap_mvcc.c` (새 파일) | **Phase 1에서 구현하는 파일.** 구현할 곳이 `TODO`로 표시되어 있고, 함수별 명세가 주석에 있다 |
| `pgheap_mvcc.h`, `pgheap_mvcc_support.c` (새 파일) | 인터페이스와 제공 함수(스냅샷 파일의 한 줄 읽기, 해제, 페이지 락 등). 고치지 않는다 |
| `pg_ondisk_format.h` | 트랜잭션 ID, `t_infomask` 비트, 커밋 로그 파일의 배치가 추가되었다 |
| `pgheap_types.h` | `struct pgh_scan`에 `snap`, `xact`, `pagelock` 필드가 추가되었다 |
| `direct_bind.cpp`, `direct_reader.cpp` 등 | DuckDB 쪽. `pg_snapshot` 설정이 추가되었다. 고치지 않는다 |

PostgreSQL 소스 트리(`pa2/PostgreSQL/postgres-18`)에는 Phase 2에서 사용하는 새 파일 둘이 들어온다. PA2, PA3에서 고친 파일은 바뀌지 않는다.

| 파일 (`src/backend/storage/snudbx_buffer/`) | 내용 |
|---|---|
| `page_lock.c` (새 파일) | 페이지 락 함수. 고치지 않는다 |
| `seal_snapshot.c` (새 파일) | **Phase 2에서 구현하는 파일.** 스냅샷을 파일로 기록하는 함수가 제공되고, 구현할 곳이 `TODO`로 표시되어 있다 |

두 파일은 [Step 4-3](phase2.md#step-4-3)에서 `Makefile`에 등록하기 전에는 컴파일되지 않으므로, `git pull`만 한 상태의 빌드는 PA3와 같다.

!!! warning "PA1의 `pgheap_reader.c`를 먼저 보관한다"
    `pgheap_reader.c`는 PA1의 제출물이고 PA4에서 다시 고친다. `git pull` 전에 소스 트리 밖에 복사해 둔다. 이 파일은 레포에서 바뀌지 않으므로 `git pull`이 덮어쓰지는 않는다.

    ```bash
    cp ~/2026-2-data-engineering/pa1/src/pgdirect/pgheap_reader.c ~/pgheap_reader.pa1.c
    ```

### `git pull`이 실패하면

PA1에서 제공 파일(`pgheap_reader.c` 외의 파일)을 고쳤다면, 그 파일이 이번에 바뀌는 파일과 겹쳐 다음 오류가 난다.

```text
error: Your local changes to the following files would be overwritten by merge:
        pa1/src/pgdirect/direct_reader.cpp
Please commit your changes or stash them before you merge.
```

목록에 나온 파일은 모두 제공 파일이고, 채점에는 제공된 원본이 사용된다. 고친 내용이 필요하면 다른 곳에 복사해 두고, 그 파일만 원래대로 되돌린 뒤 다시 받는다.

```bash
cd ~/2026-2-data-engineering
git checkout -- pa1/src/pgdirect/direct_reader.cpp      # 목록에 나온 파일마다
git pull
```

`pgheap_reader.c`와 `pgreader_setting.sql`은 이번에 바뀌지 않으므로 목록에 나오지 않고, 고친 내용도 그대로 남는다. `git stash`나 `git checkout -- .`처럼 **모든 변경을 한꺼번에 되돌리는 명령은 사용하지 않는다.** PA1의 `pgheap_reader.c`까지 되돌아간다.

---

## 2. Phase 1의 환경 { #phase1 }

Phase 1은 **기본 PostgreSQL 서버**로 한다. PA2에서 만든 default 빌드(`$PGBASE/pgsql-default`)를 사용한다.

PA2와 PA3의 데이터 디렉터리(`$PGBASE/pgdata`)에는 snudbx 빌드의 설정(`buffer_pools`)이 들어 있어서 default 빌드로는 서버가 뜨지 않는다. Phase 1용 데이터 디렉터리를 따로 만들고 포트를 다르게 둔다. snudbx 서버와 동시에 띄워도 된다.

```bash
$PGBASE/pgsql-default/bin/initdb -D $PGBASE/pgdata-pa4 --auth-local=trust
mkdir -p $PGBASE/pgdata-pa4/log
cat >> $PGBASE/pgdata-pa4/postgresql.conf <<'EOF'
port = 5433
autovacuum = off
checkpoint_timeout = 1h
EOF
$PGBASE/pgsql-default/bin/pg_ctl -D $PGBASE/pgdata-pa4 -l $PGBASE/pgdata-pa4/log/postgresql.log start
psql -p 5433 -d postgres
```

`autovacuum`을 끄고 `checkpoint_timeout`을 늘리는 것은, 시험하는 도중에 서버가 스스로 페이지를 고치거나 디스크에 기록해서 결과가 실행할 때마다 달라지는 것을 막기 위해서다. 채점 서버도 같은 설정이다.

배경 자료와 테스트에서 `pageinspect` 확장을 사용한다. default 빌드에 설치되어 있지 않다면 설치한다.

```bash
make -C $PGBASE/build-default/contrib/pageinspect install
```

DuckDB 확장의 빌드는 PA1과 같다.

```bash
cd ~/2026-2-data-engineering/pa4/duckdb-ext
make release
```

DuckDB에서는 다음과 같이 접속한다. `pg_snapshot`이 PA4에서 추가된 설정이다.

```sql
LOAD 'build/release/extension/postgres_scanner/postgres_scanner.duckdb_extension';
ATTACH 'host=localhost port=5433 dbname=postgres' AS pg (TYPE postgres, READ_ONLY);
SET pg_direct_read = true;
USE pg.public;
SET pg_snapshot = '<토큰>';      -- 빈 문자열이면 PA1과 같이 동작한다
```

---

## 3. Phase 2의 환경

Phase 2는 PA3와 같은 소스 트리, 같은 두 빌드, 같은 데이터 디렉터리(`$PGBASE/pgdata`, 포트 5432)를 사용한다. 빌드와 재시작 방법은 [PA3 Setup](../pa3-spec/setup.md)과 같고, `#ifdef SNUDBX` 규칙도 그대로다.

- **PA3의 Step 3-4까지가 제대로 동작해야 한다.** Phase 2는 seal과 flush worker 위에 쌓는다.
- 실험과 채점은 PA3와 같이 `shared_buffers = 16MB`, `buffer_pools = 3`에서 한다.
- DuckDB는 `port=5432`로 접속하고 `SET pg_snapshot = 'seal';`을 사용한다([Phase 2](phase2.md)).

---

## 4. 채점기 직접 돌리기

로컬 채점기는 `pa4/local-grader/`에 있다. 각 step의 **가장 기초적인 항목 몇 개만** 들어 있고, 실제 채점은 Gradescope에서 훨씬 많은 항목으로 한다.

```bash
pip3 install --user gradescope-utils     # 처음 한 번 (PA2, PA3에서 했다면 생략)
cd ~/2026-2-data-engineering/pa4/local-grader
./run_local.sh              # Phase 1 (Step 4-1, 4-2)
./run_local.sh phase2       # Phase 2 (Step 4-3, 4-4)
```

- Phase 1의 항목은 DuckDB 확장을 다시 빌드하지 않고 C 파일만 컴파일해 확인하므로 금방 끝난다.
- Phase 2의 항목은 PA3 로컬 채점기처럼 PostgreSQL 소스 트리를 두 구성으로 빌드한다. 처음 한 번은 몇 분이 걸린다. 파일은 DuckDB가 아니라 자신의 Phase 1 코드로 읽으므로, Phase 1이 먼저 동작해야 한다.
- 들어 있는 항목은 `pa4/local-grader/README.md`에 있다.

---

## 5. 자주 하는 실수의 유형들

- **Phase 1을 snudbx 서버에서 시험한다.** snudbx 서버는 backend가 하나라는 가정으로 만들었다. 여러 세션이 동시에 데이터를 변경하는 Phase 1의 시험은 default 서버(포트 5433)에서 한다.
- **`CHECKPOINT` 없이 DuckDB로 읽는다.** Phase 1에서 DuckDB는 파일에 기록된 것만 본다.
- **스냅샷을 export한 세션을 닫는다.** 트랜잭션이 끝나면 스냅샷 파일이 삭제된다.
- **`pgheap_mvcc.h`나 DuckDB 쪽 파일을 고친다.** 채점은 제공된 파일에 제출한 파일만 넣어서 한다.
