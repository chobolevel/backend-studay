# 1주차 문제집: MVCC와 격리 수준

개념 정리는 [README.md](README.md)에 있습니다. 이 문서는 **다시 풀어 보기 위한 문제집**입니다.

## 사용법

1. 문제를 읽고 **답을 먼저 말하거나 적어 봅니다.** 실습 문제는 실제로 터미널 두 개로 실행해 봐도 좋습니다.
2. `▶ 정답과 이유`를 펼쳐 확인합니다.
3. `▶ 내 기록`을 펼쳐 예전에 어떻게 틀렸는지 비교합니다.
4. 복습 결과는 `내 기록` 표에 한 줄 추가하고, [복습 큐](../review.md)의 상태를 갱신합니다.

결과 표시: ⭕ 맞음 · 🔺 부분 정답 · ❌ 틀림

## 실습 환경

MySQL 8.0 (docker compose), 터미널 A·B 두 개. 왼쪽 `[A]`는 터미널 A, 들여쓴 `[B]`는 터미널 B에서 위에서 아래로 실행합니다.

```sql
CREATE TABLE item (id BIGINT PRIMARY KEY, stock INT NOT NULL);
INSERT INTO item VALUES (1, 10);

CREATE TABLE orders (
  id     BIGINT AUTO_INCREMENT PRIMARY KEY,
  amount INT NOT NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'NEW',
  INDEX idx_amount (amount)
);
INSERT INTO orders (amount) VALUES (50), (100), (120), (200);   -- id 1~4

-- 문제마다 초기화 (A에서)
UPDATE item SET stock = 10 WHERE id = 1;
DELETE FROM orders WHERE amount NOT IN (50, 100, 120, 200);

-- 격리 수준 (A, B 모두)
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;   -- 또는 READ COMMITTED
SET SESSION innodb_lock_wait_timeout = 5;                  -- B에서, 락 대기를 짧게
```

## 문제 목록

| 카드 | 주제 |
| --- | --- |
| [W01-P01](#w01-p01) | 스냅샷 읽기와 현재 읽기를 섞으면? |
| [W01-P02](#w01-p02) | Read View는 언제 만들어지나 |
| [W01-P03](#w01-p03) | Read View로 보이는 버전 판단하기 |
| [W01-P04](#w01-p04) | undo log의 역할과 긴 트랜잭션 |
| [W01-P05](#w01-p05) | 갱신 손실과 JPA 변경 감지 |
| [W01-P06](#w01-p06) | 행 락은 언제 풀리나 |
| [W01-P07](#w01-p07) | `FOR UPDATE`끼리 부딪히면? |
| [W01-P08](#w01-p08) | MySQL RR에서는 팬텀이 안 생길까 |
| [W01-P09](#w01-p09) | 갭 락은 어디까지 막나 |
| [W01-P10](#w01-p10) | RC에서 잠금 읽기를 하면? |

---

<a name="w01-p01"></a>
## W01-P01. 스냅샷 읽기와 현재 읽기를 섞으면?

재고는 10입니다. **REPEATABLE READ와 READ COMMITTED에서 각각** (a)~(d)의 값은?

```sql
[A] BEGIN;
[A] SELECT stock FROM item WHERE id = 1;              -- (a)

                    [B] BEGIN;
                    [B] UPDATE item SET stock = 5 WHERE id = 1;
                    [B] COMMIT;

[A] SELECT stock FROM item WHERE id = 1;              -- (b)
[A] UPDATE item SET stock = stock - 1 WHERE id = 1;
[A] SELECT stock FROM item WHERE id = 1;              -- (c)
[A] COMMIT;

                    [B] SELECT stock FROM item WHERE id = 1;   -- (d)
```

<details><summary>▶ 정답과 이유</summary>

| | (a) | (b) | (c) | (d) |
| --- | --- | --- | --- | --- |
| REPEATABLE READ | 10 | **10** | 4 | 4 |
| READ COMMITTED | 10 | **5** | 4 | 4 |

- (b) RR은 (a)의 첫 SELECT에서 만든 Read View를 트랜잭션 끝까지 쓴다. B의 커밋은 Read View 이후라 안 보인다. RC는 SELECT마다 Read View를 새로 만들어서 5가 보인다.
- (c) UPDATE는 격리 수준과 상관없이 **현재 읽기**다. 최신 커밋값 5에서 1을 빼 4가 된다. **자기 트랜잭션이 바꾼 값은 커밋 전에도 자기에게 보인다.**
- RR에서 A는 같은 트랜잭션 안에서 10을 보고 1을 뺐는데 4가 됐다. 스냅샷 읽기와 현재 읽기는 서로 다른 버전을 본다.

**더 알아두기**
- UPDATE·DELETE·`FOR UPDATE`·`FOR SHARE`는 모두 현재 읽기다.
- "읽고 → 앱에서 계산 → 쓰기" 코드가 위험한 이유가 여기서 나온다 ([W01-P05](#w01-p05)).

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/2 | 진단 | (b) 5, (c) 5. "커밋 이후 조회라 5, UPDATE는 커밋 전이라 반영 안 됨" | ❌ |
| 12/4 | 실습 | RR 10·10·4·4, RC 10·5·4·4 | ⭕ |
| 12/18 | 복습 | RR 10·10·4·4, RC 10·5·4·4. Read View 생성 시점 차이, UPDATE는 현재값을 쓰고 그 뒤 행의 TRX_ID가 자기 것이 되어 보인다고 설명 | ⭕ |

**오개념**
- RR을 RC처럼 생각했다 (커밋되면 바로 보인다고 생각).
- 자기 트랜잭션의 변경은 커밋 전에도 자기에게 보인다는 걸 몰랐다.

</details>

---

<a name="w01-p02"></a>
## W01-P02. Read View는 언제 만들어지나

1. READ COMMITTED와 REPEATABLE READ는 Read View를 각각 언제 만드나?
2. REPEATABLE READ에서 (a)와 (b)의 값은? (재고 10에서 시작)

```sql
[A] BEGIN;

                    [B] UPDATE item SET stock = 7 WHERE id = 1;     -- 즉시 커밋

[A] SELECT stock FROM item WHERE id = 1;                           -- (a)
[A] COMMIT;

[A] START TRANSACTION WITH CONSISTENT SNAPSHOT;

                    [B] UPDATE item SET stock = 3 WHERE id = 1;     -- 즉시 커밋

[A] SELECT stock FROM item WHERE id = 1;                           -- (b)
[A] COMMIT;
```

<details><summary>▶ 정답과 이유</summary>

1. RC는 **SELECT를 실행할 때마다** 새로 만든다. RR은 **트랜잭션의 첫 SELECT 때 한 번** 만든다. BEGIN 시점이 아니다.
2. (a) **7**, (b) **7**
   - (a) BEGIN 뒤에 B가 커밋했지만, Read View는 첫 SELECT에서 만들어지므로 7이 보인다.
   - (b) `START TRANSACTION WITH CONSISTENT SNAPSHOT`은 시작하는 순간 Read View를 만든다. 이후 B가 커밋한 3은 안 보인다.

**더 알아두기**
- `mysqldump --single-transaction`이 내부에서 이 구문을 써서, 락 없이 덤프 시작 시점의 일관된 데이터를 뜬다. RR에서만 의미가 있다.
- RC는 문장이 끝나면 Read View를 닫으므로, 긴 트랜잭션이 undo 정리에 주는 영향이 RR보다 작다 ([W01-P04](#w01-p04)).

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/2 | 진단 | 설명 못 함. "스냅샷을 활용한다"는 것만 기억 | ❌ |
| 12/11 | 실습 | (a) 7, (b) 7 | ⭕ |
| 12/18 | 복습 | (a) 7, (b) 7. 스냅샷을 수정 전에 만들어서 이전 값이 보인다고 설명 ((a)는 첫 SELECT 시점 생성이라는 이유 생략) | ⭕ |

</details>

---

<a name="w01-p03"></a>
## W01-P03. Read View로 보이는 버전 판단하기

트랜잭션 A(ID 250)가 Read View를 만들었다. 그 시점의 활성 트랜잭션 목록은 [200, 300]이고, 다음에 할당될 ID는 400이다.
행 버전의 `DB_TRX_ID`가 **150 / 200 / 250 / 270 / 300 / 450**일 때, A에게 보이는 것은?

<details><summary>▶ 정답과 이유</summary>

**보이는 것: 150, 250, 270** / 안 보이는 것: 200, 300, 450

판단 규칙 (위에서부터):
1. **자기 자신이면 보인다** → 250
2. **다음 할당 ID(400) 이상이면 안 보인다** → 450 (Read View 이후에 시작)
3. 그보다 작으면 **활성 목록에 있을 때만 안 보인다** → 200, 300은 안 보이고 150, 270은 보인다

- 270은 A보다 늦게 시작했지만 Read View를 만들기 전에 커밋했다. Read View는 BEGIN이 아니라 첫 SELECT 때 만들어지므로 이런 경우가 생긴다.
- 안 보이는 버전이면 `DB_ROLL_PTR`을 따라 undo의 이전 버전으로 가서 같은 판단을 반복한다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/3 | 확인 문제 | 150, 250. "A보다 ID가 크면 Read View 이후라 안 보인다" | 🔺 |
| 12/18 | 복습 | 150, 250, 270. 다음 할당 ID보다 작은 것 중 활성 목록(200, 300)을 뺀다고 설명 | ⭕ |

**오개념**
- 자기 ID(250)를 기준으로 판단했다. 기준은 **다음 할당 ID와 활성 목록**이다.

</details>

---

<a name="w01-p04"></a>
## W01-P04. undo log의 역할과 긴 트랜잭션

1. undo log가 하는 역할 두 가지는?
2. 트랜잭션 하나를 오래 열어 두면 DB에 어떤 문제가 생기나?

<details><summary>▶ 정답과 이유</summary>

1. undo log는 롤백한 기록이 아니라 **변경 전 값**을 남긴다.
   - **롤백**: 트랜잭션을 되돌릴 때 이전 값으로 복구
   - **MVCC**: 다른 트랜잭션에게 Read View에 맞는 이전 버전을 제공
2. purge 스레드는 **가장 오래된 Read View조차 필요로 하지 않는 undo만** 정리한다. 트랜잭션 하나가 오래 열려 있으면:
   - 그 이후에 생긴 undo를 **DB 전체에서** 정리하지 못한다. 그 트랜잭션이 건드리지 않은 테이블의 undo까지 쌓인다.
   - `History list length`가 늘고 undo 공간이 커진다.
   - 자주 바뀌는 행은 버전 체인이 길어져, 과거 버전을 찾는 읽기가 느려진다.
   - 락까지 잡고 있다면 다른 트랜잭션의 **락 대기와 타임아웃**이 생긴다. 데드락은 서로의 락을 기다리는 순환이 있어야 생긴다.

**더 알아두기**
- 실무에서 흔한 원인: `@Transactional` 안에서 외부 API 호출, 대량 배치를 한 트랜잭션으로 처리, 커넥션 누수
- 오래 열린 트랜잭션 찾기:
  ```sql
  SELECT trx_id, trx_started, trx_mysql_thread_id, trx_query
  FROM information_schema.innodb_trx ORDER BY trx_started;
  ```

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/2 | 진단 | "롤백한 내용을 로깅하는 것 같다", "락을 잡고 있으면 교착 상태" | ❌ |
| 12/3 | 떠올리기 | "그 트랜잭션이 참조하는 레코드의 undo가 유지되고 체인이 길어진다" | 🔺 |
| 12/18 | 복습 | 조회용(MVCC)·수정용(롤백) 두 역할, 커넥션 점유·undo 유지·버전 체인 증가·undo 공간 증가. 다른 테이블의 undo도 정리 못 한다(그 테이블을 읽을 수도 있으니까)고 답함. "버전 체인"을 "그래프"로 부름 | ⭕ |

**오개념**
- undo는 "롤백 기록"이 아니라 "변경 전 값"이다.
- purge는 레코드 단위가 아니라 **전체 단위**로 막힌다.
- 긴 트랜잭션 + 락 = 데드락이 아니라 주로 락 대기다.

</details>

---

<a name="w01-p05"></a>
## W01-P05. 갱신 손실과 JPA 변경 감지

REPEATABLE READ, 재고 10. 두 요청이 동시에 1개씩 차감한다.

```sql
[A] BEGIN;
[A] SELECT stock FROM item WHERE id = 1;              -- 앱이 10을 읽음

                    [B] BEGIN;
                    [B] SELECT stock FROM item WHERE id = 1;   -- 앱이 10을 읽음

[A] UPDATE item SET stock = 9 WHERE id = 1;           -- 앱에서 10-1 계산
                    [B] UPDATE item SET stock = 9 WHERE id = 1;
[A] COMMIT;
                    [B] COMMIT;
```

1. 최종 재고는? REPEATABLE READ가 이 상황을 막아 주나?
2. 아래 코드에 동시 요청이 오면 어떻게 되나? 막는 방법 세 가지와 각각의 주의점은?

```java
@Transactional
public void decrease(Long itemId) {
    Item item = itemRepository.findById(itemId).orElseThrow();
    item.decrease(1);
}
```

<details><summary>▶ 정답과 이유</summary>

1. **9** (기대값 8). REPEATABLE READ는 막지 못한다.
   - 둘 다 10을 읽고 앱에서 9를 계산해 **절대값으로 덮어쓴다.** B는 A의 락을 기다리지만, 대기가 끝나도 이미 계산된 9를 쓰므로 손실은 그대로다.
   - RR이 보장하는 건 "내가 읽은 값이 다시 읽어도 같게 보이는 것"이지 "남이 못 바꾸게 막는 것"이 아니다. MySQL은 이 충돌을 감지하지도 않는다.
2. JPA 변경 감지가 **정확히 이 패턴**이다. 엔티티를 스냅샷으로 읽고, flush 때 `UPDATE ... SET stock = 9`처럼 절대값을 보낸다.

| 방법 | 구현 | 주의점 |
| --- | --- | --- |
| 원자적 UPDATE | `SET stock = stock - 1 WHERE id = ? AND stock >= 1` | 단순 차감의 첫 선택지. 영향받은 행이 0이면 재고 부족 처리. 복잡한 검증 로직은 넣기 어려움 |
| 비관적 락 | `FOR UPDATE` / `@Lock(PESSIMISTIC_WRITE)` | 대기 중 커넥션을 붙잡아 풀 고갈 위험. 락 순서가 엇갈리면 데드락 |
| 낙관적 락 | `@Version` → `WHERE version = ?` | 충돌 시 예외 → 재시도 필요. 경합이 많으면 재시도 폭증 |

**더 알아두기**
- PostgreSQL의 REPEATABLE READ는 같은 상황에서 `could not serialize access due to concurrent update` 에러를 낸다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/2 | 진단 | "락이 없어 보장 안 됨", 변경 감지는 모름 | 🔺 |
| 12/3 | 떠올리기 | 타임라인으로 9가 되는 과정 설명, JPA도 같은 흐름, 대응 세 가지와 트레이드오프 | ⭕ |
| 12/4 | 실습 | 최종 9 | ⭕ |

</details>

---

<a name="w01-p06"></a>
## W01-P06. 행 락은 언제 풀리나

REPEATABLE READ, 재고 10. (a)에서 B는 어떻게 되고, 최종 재고 (b)는?

```sql
[A] BEGIN;
[A] UPDATE item SET stock = stock - 1 WHERE id = 1 AND stock >= 1;

                    [B] BEGIN;
                    [B] UPDATE item SET stock = stock - 1 WHERE id = 1 AND stock >= 1;   -- (a)

[A] COMMIT;
                    [B] COMMIT;

[A] SELECT stock FROM item WHERE id = 1;              -- (b)
```

<details><summary>▶ 정답과 이유</summary>

- (a) **A가 COMMIT할 때까지 대기**한다.
- (b) **8**

- UPDATE·DELETE·`FOR UPDATE`가 거는 행 락은 문장이 끝나도 풀리지 않고 **COMMIT이나 ROLLBACK 때 풀린다.** 실행하는 동안만 잡는 "순간 락"은 없다.
- B의 UPDATE는 현재 읽기라, A가 커밋한 9에서 1을 빼 8이 된다. 앱에서 계산하지 않으므로 갱신 손실이 없다.

**더 알아두기**
- 값이 실제로 바뀌지 않아도(`Changed: 0`) 조건에 맞아 읽은 행에는 락이 걸린다.
- 트랜잭션이 길수록 다른 요청의 대기도 길어진다.
- 실습에서 B가 기다리지 않는다면 A가 트랜잭션 밖(autocommit)일 가능성이 크다. B에서 확인:
  ```sql
  SELECT trx_id, trx_state, trx_rows_locked FROM information_schema.innodb_trx;
  ```

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/4 | 실습 | 최종 8은 맞힘. B는 바로 실행될 것 | ❌ |
| 12/18 | 복습 | (a) A 커밋까지 대기, (b) 8 | ⭕ |

**오개념**
- UPDATE의 락은 문장 실행 동안만 잡는 "순간 락"이라고 생각했다.
- 처음 실습에서 B가 대기하지 않았는데, A가 트랜잭션 밖에서 UPDATE를 실행했기 때문이었다.

</details>

---

<a name="w01-p07"></a>
## W01-P07. `FOR UPDATE`끼리 부딪히면?

REPEATABLE READ, 재고 10. (a)에서 B는 어떻게 되고, (b) B가 받는 값과 (c) 최종 재고는?

```sql
[A] BEGIN;
[A] SELECT stock FROM item WHERE id = 1 FOR UPDATE;   -- 10

                    [B] BEGIN;
                    [B] SELECT stock FROM item WHERE id = 1 FOR UPDATE;   -- (a)

[A] UPDATE item SET stock = 9 WHERE id = 1;
[A] COMMIT;                                           -- (b) B가 받는 값

                    [B] UPDATE item SET stock = 8 WHERE id = 1;   -- 받은 값 - 1
                    [B] COMMIT;

[A] SELECT stock FROM item WHERE id = 1;              -- (c)
```

<details><summary>▶ 정답과 이유</summary>

- (a) **대기**. B의 `FOR UPDATE`도 같은 행에 배타 락을 요청하는 잠금 읽기라 A의 락과 충돌한다.
- (b) **9**. `FOR UPDATE`는 RR이어도 스냅샷이 아니라 최신 커밋 버전을 읽는 현재 읽기다.
- (c) **8**. B가 최신값 9를 기준으로 계산했으므로 갱신 손실이 없다. 이게 비관적 락이 문제를 푸는 방식이다.

| A가 `FOR UPDATE`로 락을 잡았을 때 B가 실행하면 | 결과 |
| --- | --- |
| 일반 `SELECT` | 바로 실행 (락을 요청하지 않는 스냅샷 읽기) |
| `SELECT ... FOR UPDATE` / `FOR SHARE` | 대기 |
| 같은 행 `UPDATE` / `DELETE` | 대기 |
| 다른 행 수정 | 바로 실행 |

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/4 | 실습 | (a) 바로 10이 조회될 것 → 실제 대기. 이후 (b) 9, (c) 8은 맞힘 | ❌ |
| 12/18 | 복습 | (a) X 락이라 A 커밋까지 대기, (b) 9, (c) 8 (현재 읽기라 9를 받는다는 이유는 생략) | ⭕ |

**오개념**
- `FOR UPDATE`는 수정만 막고 조회는 된다고 생각했다. 막히지 않는 건 락을 요청하지 않는 **일반 SELECT뿐**이다.

</details>

---

<a name="w01-p08"></a>
## W01-P08. MySQL RR에서는 팬텀이 안 생길까

1. "MySQL의 REPEATABLE READ에서는 팬텀 리드가 생기지 않는다"는 말은 맞나?
2. REPEATABLE READ에서 (a)~(c)의 결과는? (`orders.amount`: 50, 100, 120, 200)

```sql
[A] BEGIN;
[A] SELECT COUNT(*) FROM orders WHERE amount >= 100;               -- (a)

                    [B] INSERT INTO orders (amount) VALUES (150);   -- 즉시 커밋

[A] SELECT COUNT(*) FROM orders WHERE amount >= 100;               -- (b)
[A] SELECT id, amount FROM orders WHERE amount >= 100 FOR UPDATE;  -- (c)
[A] COMMIT;
```

<details><summary>▶ 정답과 이유</summary>

1. **대부분 막지만 완전히는 아니다.**

| 경우 | 팬텀 | 이유 |
| --- | --- | --- |
| 일반 SELECT → 일반 SELECT | 없음 | 같은 Read View를 본다 |
| 잠금 읽기 → 잠금 읽기 | 없음 | 넥스트 키 락이 범위 INSERT를 막는다 ([W01-P09](#w01-p09)) |
| **일반 SELECT → 잠금 읽기 / UPDATE** | **생김** | 스냅샷과 최신 커밋 버전을 각각 읽는다 |

2. (a) **3**, (b) **3**, (c) **4건** (100, 120, 150, 200)
   - (b)는 같은 스냅샷이라 B가 넣은 행이 안 보이고, (c)는 현재 읽기라 보인다.

**더 알아두기**
- (c)의 결과는 id 순이 아니라 **amount 순**으로 나온다. `idx_amount` 인덱스를 따라 읽었기 때문이다. ORDER BY가 없으면 순서는 보장되지 않는다.
- (c) 대신 `UPDATE orders SET status = 'X' WHERE amount >= 100`을 해도 B의 행까지 수정되고, 이후 A의 일반 SELECT에도 4건이 보인다 (자기 트랜잭션이 바꾼 행이 되므로).

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/2 | 진단 | "방지된다. SELECT는 스냅샷, FOR UPDATE는 실제 데이터" | 🔺 |
| 12/2 | 해설 후 정리 | "FOR UPDATE는 실제 데이터를 읽어서 팬텀이 생긴다" | 🔺 |
| 12/10 | 실습 | (a) 3, (b) 3, (c) 4건 | ⭕ |
| 12/19 | 복습 | 같은 방식끼리는 막히고 섞으면 생긴다. (a) 3, (b) 3, (c) 4건. Read View와 현재 읽기로 설명 | ⭕ |

**오개념**
- 팬텀의 원인은 `FOR UPDATE` 자체가 아니라 **두 읽기 방식을 섞는 것**이다. `FOR UPDATE`끼리는 팬텀이 막힌다.

</details>

---

<a name="w01-p09"></a>
## W01-P09. 갭 락은 어디까지 막나

REPEATABLE READ. `orders.amount`는 50, 100, 120, 200 (id 1~4)이고 `idx_amount` 인덱스가 있다.
(a)~(c)에서 B는 어떻게 되고, (d)는 몇 건인가? 그리고 (e)에서 A가 건 락을 해석하면?

```sql
[A] BEGIN;
[A] SELECT id, amount FROM orders WHERE amount >= 100 FOR UPDATE;  -- 3건

                    [B] INSERT INTO orders (amount) VALUES (150);   -- (a)
                    [B] INSERT INTO orders (amount) VALUES (60);    -- (b)
                    [B] INSERT INTO orders (amount) VALUES (30);    -- (c)
                    [B] SELECT index_name, lock_type, lock_mode, lock_data
                        FROM performance_schema.data_locks;          -- (e)

[A] SELECT id, amount FROM orders WHERE amount >= 100 FOR UPDATE;  -- (d)
[A] COMMIT;
```

<details><summary>▶ 정답과 이유</summary>

- (a) **대기** → 타임아웃
- (b) **대기** → 타임아웃 (조건 밖인데도 막힌다)
- (c) **바로 INSERT**
- (d) **3건**. 30은 들어갔지만 조건 밖이다. RR에서 잠금 읽기끼리는 팬텀이 막힌다.

핵심: **갭 락은 WHERE 조건이 아니라 인덱스 레코드 사이의 간격 단위로 걸린다.**

(e) 락 목록:

| index_name | lock_mode | lock_data | 의미 | 막는 범위 |
| --- | --- | --- | --- | --- |
| (TABLE) | IX | | 테이블 의도 락 | 행 INSERT는 막지 않음 |
| idx_amount | X | 100, 2 | 넥스트 키 락 (레코드 + 앞 간격) | (50, 100] → **60이 여기서 막힘** |
| idx_amount | X | 120, 3 | 넥스트 키 락 | (100, 120] |
| idx_amount | X | 200, 4 | 넥스트 키 락 | (120, 200] → 150이 여기서 막힘 |
| idx_amount | X | supremum | 마지막 값 뒤 간격 | (200, ∞) |
| PRIMARY | X,REC_NOT_GAP | 2, 3, 4 | 레코드만 잠금 | 행 자체 |

- 30은 (-∞, 50) 간격인데 50에는 락이 없어서 통과한다.
- `lock_mode`가 `X`면 넥스트 키 락, `X,REC_NOT_GAP`이면 레코드 락만, `X,GAP`이면 간격만 잠근 것이다.

**더 알아두기: 조건 종류별로 걸리는 락 (RR)**

| 조건 | 예시 | 걸리는 락 |
| --- | --- | --- |
| 유니크 인덱스, 동등 조건, 행 있음 | `WHERE id = 2` | 레코드 락만 |
| 유니크 인덱스, 동등 조건, 행 없음 | `WHERE id = 10` | 그 값이 들어갈 자리의 갭 락 |
| 비유니크 인덱스, 동등 조건 | `WHERE amount = 100` | 넥스트 키 락 + 다음 간격의 갭 락 (같은 값이 또 들어올 수 있어서) |
| 인덱스 없는 컬럼 | `WHERE status = 'NEW'` | 전체 스캔 → 사실상 모든 행과 간격 |

- 인덱스 없는 컬럼으로 `FOR UPDATE`나 UPDATE를 하면 테이블 전체를 잠그는 것과 같아진다. "UPDATE 하나로 서비스가 멈췄다"는 장애의 흔한 원인이다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/10 | 실습 | (a) 대기 ⭕, (b) 조건 밖이라 바로 INSERT ❌, (c) 바로 INSERT ⭕, (d) 3건 ⭕ | ❌ |
| 12/19 | 복습 | (a) 대기, (b) 대기, (c) 성공, (d) 3건. 60이 100의 넥스트 키 락 (50, 100]에 막힌다고 설명. 다만 잠기는 범위를 동등 조건(앞 넥스트 키 + 뒤 갭 하나)처럼 설명해 150이 막히는 (120, 200]이 빠짐 | ⭕ |

**오개념**
- 락이 WHERE 조건의 범위에만 걸린다고 생각했다. InnoDB는 조건을 정확히 계산하지 않고 **스캔한 인덱스 레코드와 그 앞 간격을 통째로** 잠근다.

</details>

---

<a name="w01-p10"></a>
## W01-P10. RC에서 잠금 읽기를 하면?

**READ COMMITTED**. `orders.amount`는 50, 100, 120, 200이다. (a)에서 B는 어떻게 되고, (b)는 몇 건인가?

```sql
[A] BEGIN;
[A] SELECT id, amount FROM orders WHERE amount >= 100 FOR UPDATE;  -- 3건

                    [B] INSERT INTO orders (amount) VALUES (150);   -- (a)

[A] SELECT id, amount FROM orders WHERE amount >= 100 FOR UPDATE;  -- (b)
[A] COMMIT;
```

<details><summary>▶ 정답과 이유</summary>

- (a) **바로 INSERT**
- (b) **4건**

- **RC는 검색할 때 갭 락을 쓰지 않고 레코드 락만 건다.** 100, 120, 200 행 자체만 잠기고, 150이 들어갈 간격은 비어 있다.
- 그래서 **RC에서는 잠금 읽기끼리도 팬텀이 생긴다.**

| | RR | RC |
| --- | --- | --- |
| 거는 락 | 레코드 락 + 갭 락 (넥스트 키 락) | 레코드 락만 |
| 팬텀 | 잠금 읽기끼리는 막힘 | 생김 |
| 락 경합·데드락 | 범위가 넓어 늘 수 있음 | 줄어듦 |

**더 알아두기**
- RC도 외래 키 검사와 중복 키 검사에서는 예외적으로 갭 락을 쓴다.
- 다른 DB에는 갭 락이 없다. PostgreSQL은 `FOR UPDATE`가 이미 있는 행만 잠그고, 충돌은 스냅샷과 에러(SERIALIZABLE은 SSI)로 처리한다. Oracle도 갭 락이 없고, SQL Server는 SERIALIZABLE에서만 비슷한 key-range 락을 쓴다.
- 그래서 MySQL에서 "`FOR UPDATE`로 범위를 잠가 중복 INSERT를 막는" 코드는 PostgreSQL에서는 동작하지 않는다. 유니크 제약이 더 확실한 방법이다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/10 | 실습 | (a) 범위가 잠겨 대기, (b) 3건 | ❌ |
| 12/19 | 복습 | (a) X 락이 점유돼 대기 후 타임아웃, (b) 3건 | ❌ |
| 12/30 | 복습 | (a) X 락을 선점해 대기, (b) 3건. 설명 후 "RC는 갭 락 없이 행 락만 쓰니 150은 들어가고 4건"으로 정리 | ❌ |

**오개념**
- RC에서도 범위가 잠긴다고 생각했다. 간격까지 잠그는 건 RR의 넥스트 키 락이다.
- (12/19) 같은 오해를 반복했다. RC에서도 **행(레코드)은 X 락으로 잠기지만 간격은 비어 있다.** 150은 기존 행이 아니라 간격에 들어가는 새 행이라 막히지 않는다.
- (12/30) 세 번째 반복. **RC의 `FOR UPDATE`는 있는 행만 잠근다. 없는 자리는 못 막는다.**

</details>
