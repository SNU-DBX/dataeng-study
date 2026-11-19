---
icon: lucide/wrench
---

# PA3 Setup — 개발 환경 준비하기

이 문서는 PA3를 위한 환경 세팅을 다룬다. PA3는 **PA2에서 쓰던 소스 트리와 빌드를 그대로 이어서 쓴다.** [PA2 Setup](../pa2-spec/setup.md)과 달라진 것은 `#ifdef SNUDBX` 규칙이 적용되는 파일이 둘 늘어난 것뿐이다. 

---

## 1. 소스 받기

PA3의 채점기, 워크로드, `NOTES.md` 양식은 코스 레포(`2026-2-data-engineering`)의 `pa3/` 폴더에 있다. 최신 내용을 받는다.

```bash
cd ~/2026-2-data-engineering && git pull
```

`pa3/` 폴더는 다음과 같이 구성되어 있다.

```
pa3/
├── local-grader/        로컬 채점기 (7절)
├── workloads/           Step 3-5의 워크로드 실행 파일 둘
├── NOTES.md             답을 적어 제출하는 양식
└── PostgreSQL/          → ../pa2/PostgreSQL 을 가리키는 심볼릭 링크
    ├── postgres-18/     PostgreSQL 소스 트리 (여기를 고친다)
    ├── build-default/   default 빌드 폴더              ┐
    ├── build-snudbx/    snudbx 빌드 폴더               │ PA2에서 만든 것
    ├── pgsql-default/   default 빌드 설치본             │ 그대로
    ├── pgsql/           snudbx 빌드 설치본              │
    └── pgdata/          데이터 (로그는 pgdata/log/)    ┘
```

### `pa3/PostgreSQL`은 PA2의 `PostgreSQL`이다

`pa3/PostgreSQL`은 별도의 복사본이 아니라 `pa2/PostgreSQL`을 가리키는 **심볼릭 링크**다. 그래서

- **`PGBASE`는 바꾸지 않는다.** PA2에서 `.bashrc`에 넣은 `PGBASE`(`.../pa2/PostgreSQL`)와 `PATH`, `LD_LIBRARY_PATH`를 그대로 쓴다.
- `pa3/PostgreSQL/postgres-18`에 들어가서 고치든 `$PGBASE/postgres-18`에서 고치든 **같은 파일**이 바뀐다. 빌드, 설치본, 데이터 디렉터리, 서버도 PA2와 같은 것이다.
- 이 문서와 Step 문서의 명령은 PA2처럼 모두 `$PGBASE`를 기준으로 적는다.

```bash
echo $PGBASE                                     # .../2026-2-data-engineering/pa2/PostgreSQL
ls -l ~/2026-2-data-engineering/pa3/PostgreSQL   # PostgreSQL -> ../pa2/PostgreSQL
which pg_ctl                                     # $PGBASE/pgsql/bin/pg_ctl
```

### PA3는 기존 PA2 코드 위에서 진행한다

PA3는 기존에 PA2에서 완성한 버퍼 관리자(풀 여러 개, 라우팅, 교체 없는 할당, seal과 flush & reset)를 고쳐 나가는 과제다. PA2 명세의 이름과 시그니처(`BufferPoolControl`의 `active_pool`, `sealed_pool`, `generation`, `pools[]`; `POOL_SEAL_THRESHOLD`; `SealBufferPool()`, `FlushAndResetBufferPool()`; `contrib/snudbx`의 함수 넷 등)는 PA3에서도 그대로 쓰인다.

- **PA2의 Step 2-3까지가 제대로 동작해야 한다.** PA3는 그 위에 쌓으므로, PA2 Step 2-3의 시나리오가 PA3에서도 그대로 성립해야 한다(Step 3-2의 테스트). PA2 채점에서 깎인 부분이 있다면 PA3를 시작하기 전에 고쳐 둔다.

!!! warning "PA2의 코드가 그 자리에서 바뀐다"
    PA3는 PA2를 끝낸 소스 트리를 그대로 이어서 고친다. 따로 복사본을 만들거나 커밋하지 않는다. 그래서 PA3의 제출 패치는 PA2와 같은 기준(`pa2-base`)에 대한 diff이고, PA2에서 한 변경과 PA3에서 한 변경(새로 만든 `flush_worker.c` 포함)이 모두 들어간다([제출](steps.md#submit)).

---

## 2. 빌드 { #builds }

PA2에서 만든 두 빌드(`build-default` → `pgsql-default`, `build-snudbx` → `pgsql`)를 그대로 쓴다. 새로 `configure`할 필요는 없다. 코드를 고친 뒤 다시 빌드하는 방법은 [5절](#rebuild)에 있다.

| 설치본 | 무엇 | 쓰는 곳 |
|---|---|---|
| `pgsql-default` | 기본 PostgreSQL | `initdb`, `#ifdef SNUDBX` 확인 |
| `pgsql` | PA3 코드 | 평소 작업과 테스트 |

두 빌드 폴더가 없다면(예: 다른 컴퓨터에서 새로 시작) [PA2 Setup 2절](../pa2-spec/setup.md)대로 다시 만든다. `--enable-depend`와 `--enable-cassert`가 필요한 이유도 거기에 있다. PA3도 헤더(`buf_internals.h`)를 고치고, 채점 서버는 두 옵션으로 빌드한다.

---

## 3. 가장 중요한 규칙: `#ifdef SNUDBX`

규칙은 [PA2 Setup](../pa2-spec/setup.md) 3절과 같다. `src/backend/storage/snudbx_buffer/`와 `contrib/snudbx/` 안은 자유롭게 고치고, 그 밖의 파일에 넣는 줄은 모두 `#ifdef SNUDBX` 안에 둔다.

PA3에서는 공용 파일이 둘 늘어난다. background worker를 등록하기 위해 `src/backend/postmaster/postmaster.c`와 `src/backend/postmaster/bgworker.c`에 몇 줄을 넣는데(Step 3-1), 이 두 파일은 default 빌드에도 컴파일된다. `#ifdef SNUDBX`를 빠뜨리면 default 빌드가 깨지거나, default 서버에 worker가 떠 버린다. 로컬 채점기의 첫 항목(0.1)이 바로 이것을 본다.

---

## 4. DB 만들기와 서버 띄우기 { #db-and-server }

PA2에서 만든 데이터 디렉터리(`$PGBASE/pgdata`)를 그대로 쓴다. 아래는 [PA2 Setup 4절](../pa2-spec/setup.md#db-and-server)과 같은 내용으로, 데이터 디렉터리를 새로 만들어야 할 때만 따라 한다. `initdb`는 default 빌드로, 평소 서버는 snudbx 빌드로 띄운다. `postgresql.conf`에 덧붙이는 네 줄도 같고, 채점 서버도 같은 설정으로 띄운다.

| 설정 | 의미 |
|---|---|
| `io_method = sync` | 디스크 I/O를 동기적으로 한다 |
| `max_parallel_workers = 0` | 쿼리 하나를 여러 프로세스가 나눠 실행하지 않는다 |
| `max_parallel_maintenance_workers = 0` | 인덱스 생성 등도 여러 프로세스로 나누지 않는다 |
| `autovacuum = off` | 테이블을 정리하는 백그라운드 프로세스를 띄우지 않는다 |

```bash
# 데이터 디렉터리 생성 — default 빌드로
$PGBASE/pgsql-default/bin/initdb -D $PGBASE/pgdata --auth-local=trust
mkdir -p $PGBASE/pgdata/log
cat >> $PGBASE/pgdata/postgresql.conf <<'EOF2'
io_method = sync
max_parallel_workers = 0
max_parallel_maintenance_workers = 0
autovacuum = off
EOF2

# 서버 기동과 접속 — snudbx 빌드로
pg_ctl -D $PGBASE/pgdata -l $PGBASE/pgdata/log/postgresql.log start
psql -d postgres -c "CREATE EXTENSION snudbx"
psql -d postgres

# 종료
pg_ctl -D $PGBASE/pgdata stop
```

PA3의 테스트는 모두 `shared_buffers = 16MB`(풀마다 2048 프레임, 임계치 1844)에서 한다. PA2의 Step 2-3에서 이미 바꿔 두었다면 그대로 두고, 아니라면 `ALTER SYSTEM`으로 바꾸고 서버를 다시 켠다. PA3에서는 이 값을 끝까지 그대로 둔다.

```bash
psql -d postgres -c "ALTER SYSTEM SET shared_buffers = '16MB'"
pg_ctl -D $PGBASE/pgdata -l $PGBASE/pgdata/log/postgresql.log restart
psql -d postgres -c "SHOW shared_buffers"       # 16MB
```

PA3에서는 backend 말고도 **flush worker**라는 프로세스가 버퍼 풀을 건드린다. 서버가 떠 있을 때 `ps`로 보면 PA2에 없던 프로세스가 하나 보이게 된다(Step 3-1부터).

```bash
ps -o pid,args -C postgres | grep -v "^ *PID"
```

---

## 5. 고친 뒤 다시 빌드하기 { #rebuild }

소스만 고쳤다면 `make`와 `make install`만 다시 하면 된다.

```bash
make -C $PGBASE/build-snudbx -j$(nproc) install
make -C $PGBASE/build-default -j$(nproc) install
```

서버가 떠 있었다면 `pg_ctl restart`로 다시 띄워야 새 바이너리가 실행된다. worker도 서버와 함께 다시 뜬다.

---

## 6. 확장 모듈(`contrib/snudbx`) 빌드하기 { #extension }

PA2와 같다. Step 3-2에서 함수를 추가하면 `.sql` 파일이 바뀌므로, 서버를 다시 설치한 뒤 확장을 다시 빌드하고 데이터베이스에서 `DROP EXTENSION snudbx; CREATE EXTENSION snudbx;`로 다시 등록한다.

```bash
make -C $PGBASE/build-snudbx -j$(nproc) install
make -C $PGBASE/postgres-18/contrib/snudbx USE_PGXS=1 PG_CONFIG=$PGBASE/pgsql/bin/pg_config install
pg_ctl -D $PGBASE/pgdata -l $PGBASE/pgdata/log/postgresql.log restart
psql -d postgres -c "DROP EXTENSION IF EXISTS snudbx" -c "CREATE EXTENSION snudbx"
```

`contrib/snudbx`는 **설치된** 서버의 헤더로 컴파일된다. 헤더(`buf_internals.h`)를 고쳤다면 `make install`을 먼저 한다. 그렇지 않으면 구조체 배치가 다른 확장이 서버에 붙어 엉뚱한 값을 돌려준다.

---

## 7. 채점기 직접 돌리기 { #local-grader }

로컬 채점기는 `pa3/local-grader/`에 있다. 각 step의 **가장 기초적인 항목 몇 개만** 들어 있고, 실제 채점은 Gradescope에서 훨씬 많은 항목으로 한다.

```bash
pip3 install --user gradescope-utils     # 처음 한 번 (PA2에서 했다면 생략)
cd ~/2026-2-data-engineering/pa3/local-grader
./run_local.sh $PGBASE/postgres-18
```

- 두 빌드를 `/tmp/pa3-work` 아래에 새로 만들고(`$PGBASE`의 빌드·설치본과는 별개), DB를 만들고, 테스트를 실행한다. 작업 경로는 `PA3_WORK`로 바꿀 수 있다.
- 처음 실행은 빌드 때문에 몇 분 걸린다. 다음부터는 바뀐 파일만 다시 컴파일한다.
- 아직 구현하지 않은 step의 항목은 실패로 표시된다. 지금 작업 중인 step까지만 통과하면 정상이다.
- 채점기는 worker에 `SIGTERM`을 보내 재시작을 확인하고(1.2), 테스트마다 서버를 새로 띄운다. 작업 중인 서버에는 영향이 없다.
- 소스 트리를 다른 것으로 통째로 바꿨다면(예: 다른 복사본으로 교체) `/tmp/pa3-work`를 지우고 다시 돌린다. 채점기는 소스 경로가 바뀐 build 폴더는 알아서 버리지만, 같은 경로에 더 오래된 파일이 들어온 경우까지는 알지 못한다.

---

## 8. 자주 하는 실수의 유형들

PA2의 목록([PA2 Setup](../pa2-spec/setup.md) 8절)에 다음이 더해진다.

- **`postmaster.c`, `bgworker.c`의 추가 줄에 `#ifdef SNUDBX`를 빠뜨린다.** default 빌드에 worker가 생기거나 빌드가 깨진다. default 빌드를 꼭 해 본다.
- **worker를 `kill -STOP`으로 멈춰 두고 잊는다.** Step 3-3·3-4의 실험에서 worker를 멈출 때는 `kill -CONT`로 꼭 되살린 뒤 서버를 종료한다. 멈춘 채 `pg_ctl stop`을 하면 종료가 끝나지 않는다.
- **헤더를 고친 뒤 확장을 먼저 빌드한다.** 서버 `make install` → 확장 빌드 → 재시작 → `DROP/CREATE EXTENSION` 순서다.
