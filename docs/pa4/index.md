---
icon: lucide/eye
---

# PA4 — 두 엔진이 같은 시점을 보게 하기

PA1의 reader는 파일에 있는 모든 튜플을 반환했으므로, 변경이 일어나지 않는 테이블에서만 올바른 결과를 냈다. PA4에서는 PostgreSQL이 데이터를 계속 변경하는 동안에도 DuckDB가 **한 시점의 행만** 읽도록 만든다. 이 가이드는 그 구현에 필요한 배경만 다루며, 코드와 출력은 PostgreSQL 18.4 기준이다.

PA1 가이드의 [§05 라인 포인터](../pa1/05-line-pointers.md)와 [§07 힙 튜플 헤더](../pa1/07-tuple-header.md)를 읽었다고 가정한다. 5장과 6장은 PA2와 PA3를 마쳤다고 가정한다.

## 목차

**I · 파일만 읽고 행을 판정하기 (Phase 1)**

- [01 · 버전과 스냅샷](01-versions-and-snapshots.md)
- [02 · 스냅샷 파일](02-snapshot-file.md)
- [03 · 커밋 로그](03-commit-log.md)
- [04 · 튜플 하나의 가시성](04-tuple-visibility.md)

**II · 파일이 판정에 충분하게 만들기 (Phase 2)**

- [05 · 파일에는 언제 무엇이 있는가](05-what-is-on-disk.md)
- [06 · 이전 버전은 언제 제거되는가](06-keeping-old-versions.md)

## 과제의 step과의 대응

| PA4 step | 먼저 읽을 문서 |
|---|---|
| 4-1 스냅샷 | §01, §02 |
| 4-2 커밋 로그와 가시성 | §03, §04 |
| 4-3 seal 시점의 스냅샷 | §05 |
| 4-4 이전 버전의 보존 | §06 |
