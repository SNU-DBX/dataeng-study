---
icon: lucide/workflow
---

# PA3 — 백그라운드 프로세스와 동시성 제어

PA2의 버퍼 관리자에서는 백엔드 하나가 모든 일을 했다. 페이지를 올리는 것도, 풀을 seal하는 것도, sealed 풀을 디스크에 쓰고 비우는 것도 그 백엔드였다. PA3에서는 마지막 일을 **별도의 프로세스**(flush worker)에게 넘긴다. 그러면 같은 버퍼 풀을 두 프로세스가 동시에 건드리게 되고, PA2에서는 필요 없던 질문들이 생긴다. 이 가이드는 그 질문들에 PostgreSQL이 이미 가지고 있는 답을 원본 코드에서 찾아 읽는다. 모든 코드 발췌는 PostgreSQL 18.4 원본에서 가져왔다.

## 이 가이드에서 다루는 것

1. **두 프로세스가 같은 공유 상태를 안전하게 쓰려면 무엇이 필요한가?** 프로세스가 바깥에서 온 요청(시그널)과 오류를 다루는 방법에서 시작해, 여러 값을 한꺼번에 바꾸는 방법, 상대가 일을 마칠 때까지 기다리는 방법과 상대를 깨우는 방법, 그리고 서로를 영원히 기다리지 않게 하는 방법을 본다.
   ([§01](01-signals-and-exit.md)–[§07](07-deadlock.md))
2. **새 프로세스는 어떻게 만들어지고 관리되는가?** 서버를 이루는 프로세스에는 어떤 종류가 있고, 누가 띄우며, 죽으면 어떻게 되는가? 우리가 만들 프로세스와 가장 닮은 두 프로세스(background writer, logical replication launcher)는 어떻게 생겼는가?
   ([§08](08-postgres-processes.md)–[§10](10-registering-a-worker.md))
3. **다른 프로세스가 치우고 있는 페이지를 읽거나 고쳐야 한다면?** PA3는 그 페이지의 복사본을 만들어 쓴다(Copy-on-Seal). 그 방법은 spec에서 다루고, 여기서는 그 규칙의 이유가 되는 PostgreSQL의 동작 두 가지를 본다.
   ([§11](11-two-facts-for-copy-on-seal.md))

PA2 가이드의 [§02 공유 메모리](../pa2-study/02-shared-memory.md), [§04 버퍼 상태 및 스핀락](../pa2-study/04-buffer-state.md), [§05 버퍼 핀과 내용 락](../pa2-study/05-pin-lock-lwlock.md), [§08 버퍼 프레임 할당](../pa2-study/08-buffer-alloc.md)을 읽었다고 가정한다.

---

## 목차

**I · 인터럽트와 동시성 제어**

- [01 · 시그널, 오류, 종료](01-signals-and-exit.md)
- [02 · 임계 구역과 메모리 순서](02-critical-section.md)
- [03 · 스핀락](03-spinlock.md)
- [04 · LWLock](04-lwlock.md)
- [05 · 래치](05-latch.md)
- [06 · Condition variable](06-condition-variable.md)
- [07 · 교착](07-deadlock.md)

**II · 백그라운드 프로세스**

- [08 · PostgreSQL의 프로세스들](08-postgres-processes.md)
- [09 · Background writer](09-bgwriter.md)
- [10 · Background worker 등록하기](10-registering-a-worker.md)

**III · Copy-on-Seal을 위한 배경**

- [11 · Copy-on-Seal에 필요한 두 가지 사실](11-two-facts-for-copy-on-seal.md)

Part I의 예에는 Part II에서 다룰 프로세스들(checkpointer, background writer, logical replication launcher)이 먼저 나온다. Part I을 읽는 동안에는 "서버 뒤에서 도는 프로세스"라는 것만 알면 충분하다. 그 프로세스들이 어떻게 만들어지고 관리되는지는 Part II에서 본다.

---

## 과제의 step과의 대응

| PA3 step | 먼저 읽을 문서 |
|---|---|
| 3-1 Background worker의 뼈대 | §01, §08, §10 |
| 3-2 공유 상태 | §01의 6절, §03의 2절, §04의 5절, §05의 2절과 4절 |
| 3-3 비동기 flush | §02–§07, §09 |
| 3-4 Copy-on-Seal | §07의 5절, §11 |
