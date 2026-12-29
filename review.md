# 복습 큐

틀렸거나 부분 정답이었던 문제 카드만 모아 둔 목록입니다. 내용은 각 주차의 `problems.md`에 있고, 여기에는 **무엇을 언제 다시 풀지**만 둡니다.

## 규칙

- 틀린 카드는 **1주 → 2주 → 4주** 간격으로, 그 주의 **금요일**에 다시 풉니다.
- 답을 펼치기 전에 먼저 풀고, 결과를 카드의 `내 기록`에 한 줄 추가합니다.
- **두 번 연속 맞히면 졸업(✅)** 합니다. 졸업한 카드도 문제집에 남아 있어서, 단계 점검 때 다시 풀 수 있습니다.
- 다시 틀리면 연속 정답을 0으로 돌리고 1주 뒤부터 다시 시작합니다.

상태: 🔁 복습 중 (연속 정답 수/2) · ✅ 졸업

## 목록

| 카드 | 주제 | 기록 | 상태 | 다음 복습 |
| --- | --- | --- | --- | --- |
| [W01-P01](week-01-mvcc-isolation/problems.md#w01-p01) | 스냅샷 읽기와 현재 읽기 섞기 | ❌ → ⭕ → ⭕ | ✅ | |
| [W01-P02](week-01-mvcc-isolation/problems.md#w01-p02) | Read View 생성 시점 | ❌ → ⭕ → ⭕ | ✅ | |
| [W01-P03](week-01-mvcc-isolation/problems.md#w01-p03) | Read View로 보이는 버전 판단 | 🔺 → ⭕ | 🔁 1/2 | 1/2 |
| [W01-P04](week-01-mvcc-isolation/problems.md#w01-p04) | undo log와 긴 트랜잭션 | ❌ → 🔺 → ⭕ | 🔁 1/2 | 1/2 |
| [W01-P05](week-01-mvcc-isolation/problems.md#w01-p05) | 갱신 손실과 JPA 변경 감지 | 🔺 → ⭕ → ⭕ | ✅ | |
| [W01-P06](week-01-mvcc-isolation/problems.md#w01-p06) | 행 락은 언제 풀리나 | ❌ → ⭕ | 🔁 1/2 | 1/2 |
| [W01-P07](week-01-mvcc-isolation/problems.md#w01-p07) | `FOR UPDATE`끼리 부딪히면 | ❌ → ⭕ | 🔁 1/2 | 1/2 |
| [W01-P08](week-01-mvcc-isolation/problems.md#w01-p08) | MySQL RR의 팬텀 리드 | 🔺 → 🔺 → ⭕ → ⭕ | ✅ | |
| [W01-P09](week-01-mvcc-isolation/problems.md#w01-p09) | 갭 락이 막는 범위 | ❌ → ⭕ | 🔁 1/2 | 1/2 |
| [W01-P10](week-01-mvcc-isolation/problems.md#w01-p10) | RC에서의 잠금 읽기 | ❌ → ❌ | 🔁 0/2 | 12/30 |
| [W02-P01](week-02-innodb-lock/problems.md#w02-p01) | 데드락이 나면 무슨 일이 생기나 | ❌ → ⭕ | 🔁 1/2 | 12/30 |
| [W02-P02](week-02-innodb-lock/problems.md#w02-p02) | 데드락 에러와 락 대기 타임아웃의 차이 | 🔺 → ⭕ | 🔁 1/2 | 12/30 |
| [W02-P03](week-02-innodb-lock/problems.md#w02-p03) | "없으면 INSERT" 패턴의 데드락 | ❌ → 🔺 → ⭕ | 🔁 1/2 | 12/30 |
| [W02-P04](week-02-innodb-lock/problems.md#w02-p04) | 데드락 예방과 재시도 | 🔺 | 🔁 0/2 | 12/30 |
| [W02-P05](week-02-innodb-lock/problems.md#w02-p05) | SQL별로 걸리는 락 | ❌ | 🔁 0/2 | 12/30 |
| [W02-P06](week-02-innodb-lock/problems.md#w02-p06) | 공유 락으로 읽고 수정하면 | ⭕ → 🔺 | 🔁 0/2 | 12/30 |
| [W03-P02](week-03-index-execution-plan/problems.md#w03-p02) | 복합 인덱스는 어디까지 쓰나 | 🔺 → 🔺 | 🔁 0/2 | 1/2 |
| [W03-P04](week-03-index-execution-plan/problems.md#w03-p04) | EXPLAIN의 type과 Extra | ❌ → 🔺 → 🔺 → 🔺 → 🔺 | 🔁 0/2 | 1/2 |
| [W03-P05](week-03-index-execution-plan/problems.md#w03-p05) | 내림차순 정렬과 filesort | ❌ | 🔁 0/2 | 1/2 |
| [W03-P06](week-03-index-execution-plan/problems.md#w03-p06) | rows와 filtered로 보는 문제 | 🔺 → 🔺 | 🔁 0/2 | 1/2 |
| [W03-P03](week-03-index-execution-plan/problems.md#w03-p03) | 인덱스가 있는데도 못 쓰는 경우 | ⭕ → 🔺 → ⭕ | 🔁 1/2 | 1/2 |
| [W03-P07](week-03-index-execution-plan/problems.md#w03-p07) | OFFSET 페이징이 느린 이유 | ⭕ → 🔺 → 🔺 → 🔺 | 🔁 0/2 | 1/2 |
| [W03-P08](week-03-index-execution-plan/problems.md#w03-p08) | 첫 컬럼이 범위 조건일 때 | ❌ → 🔺 → ⭕ | 🔁 1/2 | 1/2 |
| [W03-P09](week-03-index-execution-plan/problems.md#w03-p09) | 범위가 넓어지면 인덱스 대신 풀스캔 | 🔺 | 🔁 0/2 | 1/2 |
| [W03-P10](week-03-index-execution-plan/problems.md#w03-p10) | IN 조건 뒤의 탐색과 정렬 | 🔺 | 🔁 0/2 | 1/2 |
| [W03-P11](week-03-index-execution-plan/problems.md#w03-p11) | ORDER BY + LIMIT 때문에 인덱스를 잘못 고를 때 | ❌ | 🔁 0/2 | 1/2 |
