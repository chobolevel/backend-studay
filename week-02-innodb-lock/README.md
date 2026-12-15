# [TIL] InnoDB 락과 데드락: 어떤 락이 어디에 걸리고, 왜 엇갈리는가

## 들어가며

1주차에 MVCC와 격리 수준을 정리하면서 갭 락과 넥스트 키 락을 직접 확인했다. 그런데 진단 질문에서 다시 막혔다. "데드락도 결국 타임아웃으로 풀린다", "갭 락끼리도 서로 막는다"고 생각하고 있었는데, 둘 다 틀렸다. 이 글은 InnoDB가 거는 락의 종류와 호환 관계, 그리고 그 락들이 엇갈려 데드락이 생기는 과정과 대응 방법을 정리한다. 기준은 MySQL 8.0 InnoDB, REPEATABLE READ다.

이 글에서 답하려는 질문은 다음과 같다.

1. InnoDB에는 어떤 락이 있고, 어떤 락끼리 부딪히는가?
2. 같은 `FOR UPDATE`라도 조건에 따라 잠기는 범위가 어떻게 달라지는가?
3. 데드락이 생기면 InnoDB는 무엇을 하는가?
4. 데드락 에러와 락 대기 타임아웃은 무엇이 다른가?
5. 실무에서 자주 나는 데드락 패턴은 무엇인가?
6. 데드락을 어떻게 분석하고, 어떻게 줄이고, 났을 때 어떻게 대응하는가?

---

## 1. InnoDB 락의 종류: 두 가지 기준으로 나누기

락 이름이 많아서 헷갈리지만, 이 락들은 한 줄로 나열된 종류가 아니다. **서로 다른 두 기준의 조합**이다.

| 기준 | 묻는 것 | 종류 |
| --- | --- | --- |
| **모드** | 다른 트랜잭션과 같이 걸 수 있나? | 공유 락(S), 배타 락(X) |
| **범위** | 인덱스의 어디를 잠그나? | 레코드 락, 갭 락, 넥스트 키 락, 삽입 의도 락 |

실제 락은 두 기준을 합쳐서 부른다. 예를 들어 범위 조건의 `FOR UPDATE`가 거는 건 "배타 모드의 넥스트 키 락"이고, `performance_schema.data_locks`에는 `lock_mode = X`로 보인다.

이와 별개로 테이블 단위의 **의도 락(IS, IX)** 이 있다 (1-4).

### 1-1. 모드: 공유 락(S)과 배타 락(X)

| 락 | 거는 SQL | 의미 |
| --- | --- | --- |
| 공유 락 (S) | `SELECT ... FOR SHARE`, 외래 키 검사 | **여럿이 같이** 걸 수 있다. 걸려 있는 동안 누구도 수정할 수 없다 |
| 배타 락 (X) | `SELECT ... FOR UPDATE`, `UPDATE`, `DELETE`, `INSERT` | **한 트랜잭션만** 걸 수 있다. 다른 누구도 S든 X든 걸 수 없다 |

**둘 다 일반 `SELECT`는 막지 않는다.** 일반 SELECT는 락을 요청하지 않는 스냅샷 읽기이기 때문이다(1주차 참고). 차이는 "다른 트랜잭션의 어떤 락 요청과 부딪히느냐"에 있다.

| A가 잡은 락 → / B가 실행하면 ↓ | A가 S 락 | A가 X 락 |
| --- | --- | --- |
| 일반 `SELECT` | 바로 실행 | 바로 실행 |
| `SELECT ... FOR SHARE` | **바로 실행** (S끼리 호환) | 대기 |
| `SELECT ... FOR UPDATE` | 대기 | 대기 |
| `UPDATE` / `DELETE` | 대기 | 대기 |

- **S 락을 쓰는 곳**: "이 값을 근거로 작업하는 동안 바뀌거나 지워지면 안 되는" 경우. 대표적으로 자식 행을 INSERT할 때 InnoDB가 부모 행에 S 락을 거는 외래 키 검사가 있다. 같은 부모를 참조하는 INSERT들은 S끼리 호환이라 서로 막지 않는다.
- **주의**: 나중에 수정할 행을 S 락으로 읽으면 데드락이 난다. 두 트랜잭션이 S 락을 같이 얻은 뒤, 둘 다 X로 올리려는 순간 서로의 S에 막힌다. 수정할 행은 처음부터 `FOR UPDATE`로 잠근다.

```sql
[A] SELECT stock FROM item WHERE id = 1 FOR SHARE;    -- S
                    [B] SELECT stock FROM item WHERE id = 1 FOR SHARE;    -- S (호환이라 바로 됨)
[A] UPDATE item SET stock = 9 WHERE id = 1;           -- X 필요 → B의 S에 막혀 대기
                    [B] UPDATE item SET stock = 9 WHERE id = 1;           -- X 필요 → A의 S에 막힘 → 데드락
```

### 1-2. 범위: 레코드만, 간격만, 둘 다

InnoDB의 행 락은 행이 아니라 **인덱스 레코드**에 걸린다. 범위를 이해하려면 먼저 "간격"이 어떻게 정해지는지 알아야 한다.

**간격의 기준은 인덱스에 실제로 들어 있는 값이다.** 조건식이나 숫자 범위가 아니라, 인덱스에 정렬된 이웃한 두 값 사이가 하나의 간격이다. `orders.amount` 인덱스에 50, 100, 120, 200이 있으면 간격은 다섯 개다.

```
 (-∞, 50)   [50]   (50, 100)   [100]   (100, 120)   [120]   (120, 200)   [200]   (200, +∞)
   간격     레코드     간격      레코드      간격       레코드      간격       레코드    간격
```

- 간격은 **바로 뒤에 있는 레코드에 붙여서** 기록한다. 락 목록에 `lock_data`가 `100, 2`인 갭 락이 보이면 그건 (50, 100) 간격이다. 맨 끝 간격은 뒤에 레코드가 없어서 `supremum pseudo-record`라는 가상의 레코드에 붙는다.
- **어떤 인덱스로 찾았느냐에 따라 기준이 달라진다.** `idx_amount`로 찾으면 amount 값 기준, PK로 찾으면 id 값 기준으로 간격이 생긴다.
- **데이터가 바뀌면 간격도 바뀐다.** 60이 들어가면 (50, 100)이 (50, 60)과 (60, 100)으로 쪼개진다.

이 간격을 기준으로 범위가 네 가지로 나뉜다. 레코드 100에 걸렸다고 하면:

| 락 | 잠그는 것 | `lock_mode` 표시 | 100에 걸렸을 때의 범위 |
| --- | --- | --- | --- |
| 레코드 락 | **레코드만** | `X,REC_NOT_GAP` | 100 |
| 갭 락 | **앞 간격만** (레코드는 안 잠금) | `X,GAP` | (50, 100) |
| 넥스트 키 락 | **앞 간격 + 레코드** | `X` | (50, 100] |
| 삽입 의도 락 | INSERT가 "이 간격에 넣겠다"고 거는 특수한 갭 락 | `X,GAP,INSERT_INTENTION` | 넣으려는 값이 속한 간격 |

- **넥스트 키 락 = 갭 락 + 레코드 락**이다. 범위가 다른 게 아니라 레코드를 포함하느냐의 차이다.
- 이름 때문에 헷갈리기 쉬운데, 넥스트 키는 "다음 범위"라는 뜻이 아니다. 간격을 **그다음에 오는 키(바로 뒤 레코드)** 에 붙여 관리한다는 뜻이다. 갭 락도 넥스트 키 락도 모두 레코드의 **앞쪽** 간격이다.
- 넥스트 키 락이 REPEATABLE READ의 기본 단위다.
- 보조 인덱스로 찾은 행은 **PK 레코드에도 레코드 락**이 함께 걸린다.

**자동 증가 PK의 경우**
새 행은 항상 맨 끝에 들어가므로, INSERT를 막으려면 마지막 레코드 뒤의 supremum 간격이 잠겨야 한다. 범위 조건이 끝까지 열려 있으면(`id >= 100`) supremum까지 잠겨 새 행이 들어가지 못한다. 반대로 `id = 100`처럼 PK로 행 하나를 찾으면 같은 id가 또 들어올 수 없으니 레코드 락만 걸리고, 뒤에 새 행이 들어오는 것도 막지 않는다.

### 1-3. orders 테이블로 보는 SQL별 락

`orders`: amount 50, 100, 120, 200 (id 1~4), `idx_amount`는 유니크가 아닌 일반 인덱스, REPEATABLE READ. 모든 경우에 테이블 단위 `IX` 락이 함께 걸린다.

**① 레코드 락만**
```sql
SELECT * FROM orders WHERE id = 2 FOR UPDATE;
```
| index_name | lock_mode | lock_data |
| --- | --- | --- |
| PRIMARY | X,REC_NOT_GAP | 2 |

PK로 있는 행 하나를 찾았고, 같은 id가 또 들어올 수 없으니 그 행만 잠근다.

**② 갭 락만**
```sql
SELECT * FROM orders WHERE amount = 110 FOR UPDATE;   -- 110인 행은 없음
```
| index_name | lock_mode | lock_data |
| --- | --- | --- |
| idx_amount | X,GAP | 120, 3 |

110이 들어갈 자리인 (100, 120) 간격만 잠근다. 105나 115를 INSERT하면 막히지만, 100이나 120 행을 수정하는 건 막지 않는다.

**③ 넥스트 키 락**
```sql
SELECT * FROM orders WHERE amount = 100 FOR UPDATE;
```
| index_name | lock_mode | lock_data | 범위 |
| --- | --- | --- | --- |
| idx_amount | X | 100, 2 | (50, 100] |
| idx_amount | X,GAP | 120, 3 | (100, 120) |
| PRIMARY | X,REC_NOT_GAP | 2 | id 2 행 |

일반 인덱스라 100이 또 들어올 수 있어서 앞뒤 간격을 다 막는다. 1주차의 `amount >= 100`도 같은 원리로, 100·120·200에 넥스트 키 락과 supremum 락이 걸렸다.

**④ 삽입 의도 락**
③으로 잠근 상태에서 다른 트랜잭션이 실행하면:
```sql
INSERT INTO orders (amount) VALUES (60);
```
| index_name | lock_mode | lock_data | lock_status |
| --- | --- | --- | --- |
| idx_amount | X,GAP,INSERT_INTENTION | 100, 2 | **WAITING** |

60이 들어갈 (50, 100) 간격에 삽입 의도 락을 요청하다가, 100에 걸린 넥스트 키 락에 막혀 대기한다.

### 1-4. 의도 락 (IS, IX)

`FOR UPDATE`를 하면 락 목록에 `TABLE / IX`가 함께 보인다. **테이블 단위의 표시**로, "이 테이블 어딘가의 행에 X 락을 걸겠다"는 뜻이다(`FOR SHARE`면 IS).

- 행 락끼리의 충돌에는 관여하지 않는다. IX끼리도 서로 호환된다.
- `LOCK TABLES ... WRITE` 같은 **테이블 전체 락**을 걸려는 요청이, 행 하나하나를 뒤지지 않고도 "누가 이 테이블의 행을 잡고 있다"는 걸 바로 알게 해 주는 용도다.

### 1-5. 충돌 규칙은 두 개만 기억하면 된다

1. **같은 레코드에서는 S끼리만 같이 걸 수 있다.** X는 S와도 X와도 부딪힌다.
2. **간격에서는 갭 락끼리 부딪히지 않는다.** S 갭 락과 X 갭 락도 구분 없이 호환된다. 갭 락이 막는 건 오직 **INSERT의 삽입 의도 락**이고, 삽입 의도 락끼리는 서로 호환된다.

| 이미 걸린 락 → / 새 요청 ↓ | 갭 락 | 넥스트 키 락 | 삽입 의도 락 |
| --- | --- | --- | --- |
| 갭 락 | 호환 | 호환 (간격 부분) | 호환 |
| 삽입 의도 락 | **충돌** | **충돌** (간격이 겹치면) | 호환 |

갭 락은 "이 간격에 INSERT하지 마"라는 **금지 표시**라서 여러 트랜잭션이 같은 간격에 동시에 걸 수 있다. 이 성질 때문에 5-2의 "없으면 INSERT" 데드락이 생긴다.

---

## 2. 조건에 따라 잠기는 범위

같은 `FOR UPDATE`라도 **어떤 인덱스를 타는지**, **찾는 행이 있는지**에 따라 잠기는 범위가 크게 달라진다 (REPEATABLE READ 기준).

| 조건 | 예시 | 걸리는 락 |
| --- | --- | --- |
| 유니크 인덱스, 동등 조건, 행 있음 | `WHERE id = 2` | **레코드 락만** |
| 유니크 인덱스, 동등 조건, 행 없음 | `WHERE id = 10` | 그 값이 들어갈 자리의 **갭 락** |
| 비유니크 인덱스, 동등 조건 | `WHERE amount = 100` | 넥스트 키 락 + **다음 간격의 갭 락** |
| 범위 조건 | `WHERE amount >= 100` | 스캔한 레코드마다 넥스트 키 락 + 끝 간격 |
| 인덱스 없는 컬럼 | `WHERE status = 'NEW'` | 전체 스캔 → 사실상 **모든 행과 간격** |

- 유니크 인덱스 동등 조건은 같은 값이 새로 들어올 수 없으니 행 하나만 잠그면 된다.
- 비유니크 인덱스는 같은 값이 또 들어올 수 있어서(팬텀 방지) 앞뒤 간격까지 잠근다.
- **인덱스 없는 컬럼으로 `UPDATE`나 `FOR UPDATE`를 하면 테이블 전체를 잠그는 것과 같다.** "UPDATE 하나 했는데 서비스가 멈췄다"는 장애의 흔한 원인이다.
- READ COMMITTED에서는 위 경우 모두 갭 락 없이 레코드 락만 건다(외래 키·중복 키 검사 제외).

---

## 3. 데드락: InnoDB는 무엇을 하는가

### 3-1. 데드락이 생기는 순간

```sql
[A] BEGIN;
[A] UPDATE item SET stock = stock - 1 WHERE id = 1;    -- A: id 1 잠금

                    [B] BEGIN;
                    [B] UPDATE item SET stock = stock - 1 WHERE id = 2;   -- B: id 2 잠금

[A] UPDATE item SET stock = stock - 1 WHERE id = 2;    -- ① A가 B를 기다림

                    [B] UPDATE item SET stock = stock - 1 WHERE id = 1;   -- ② B가 A를 기다림 → 순환
```

① 시점에는 A가 기다릴 뿐이다. ② 시점에 B가 A를 기다리게 되면서 **A → B → A** 순환이 생긴다. 어느 쪽도 상대가 커밋하기 전에는 진행할 수 없다.

### 3-2. 즉시 감지하고, 한쪽을 통째로 롤백한다

데드락은 **타임아웃을 기다려서 풀리는 게 아니다.**

1. 락을 기다려야 하는 요청이 생길 때마다 InnoDB는 "누가 누구를 기다리는지" 그래프(**wait-for graph**)를 확인해 순환을 찾는다.
2. 순환이 있으면 둘 중 하나를 **희생자(victim)** 로 고른다. 보통 INSERT·UPDATE·DELETE한 행이 적은, **되돌리기 싼 트랜잭션**이 골라진다.
3. 희생자의 **트랜잭션 전체를 롤백**한다. 희생자가 앞서 실행한 변경도 모두 취소되고, 잡고 있던 락도 전부 풀린다.
4. 희생자는 다음 에러를 받는다.
   ```
   ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
   ```
5. 남은 트랜잭션은 대기가 풀려 그대로 진행된다.

위 예시에서 B가 희생자라면 B의 id 2 차감까지 취소되고, A의 ①이 이어서 실행된다.

**관련 설정**
- `innodb_deadlock_detect` (기본 ON): 끄면 즉시 감지하지 않고 `innodb_lock_wait_timeout`이 지나야 풀린다. 동시 요청이 아주 많아 감지 비용이 부담될 때 끄는 경우가 있다.
- `innodb_print_all_deadlocks` (기본 OFF): 켜면 모든 데드락을 에러 로그에 남긴다. 운영에서는 켜 두는 편이 분석에 유리하다.

---

## 4. 데드락 에러 vs 락 대기 타임아웃

둘 다 "락 때문에 실패했다"는 점은 같지만, **에러가 난 뒤 트랜잭션에 남는 것**이 완전히 다르다.

| | 데드락 (1213) | 락 대기 타임아웃 (1205) |
| --- | --- | --- |
| 원인 | 서로가 서로를 기다리는 순환 | 한쪽이 락을 오래 쥐고 있어 대기 시간 초과 |
| 언제 나나 | 순환이 생기는 **즉시** | `innodb_lock_wait_timeout`(기본 50초) 후 |
| 롤백 범위 | **트랜잭션 전체** 자동 롤백 | 기본값에서는 **실패한 그 문장만** 롤백 |
| 에러 후 상태 | 트랜잭션이 이미 끝남. 락도 다 풀림 | **트랜잭션이 열린 채 남음.** 앞서 잡은 락도 그대로 |
| 앱이 할 일 | 트랜잭션을 **처음부터** 재시도 | 직접 ROLLBACK 하거나, 문장을 다시 시도할지 결정 |

- 타임아웃 쪽이 오히려 더 위험할 수 있다. 앱이 에러를 잡고 ROLLBACK하지 않으면, 트랜잭션이 앞서 잡은 락을 쥔 채로 커넥션이 남아 다른 요청까지 막는다.
- `innodb_rollback_on_timeout`(기본 OFF)을 켜면 타임아웃에서도 트랜잭션 전체를 롤백한다.

---

## 5. 실무에서 자주 나는 데드락 패턴

### 5-1. 잠그는 순서가 엇갈린다

3장의 예시가 이것이다. 여러 상품을 한 주문에서 차감할 때 주문마다 상품 순서가 다르면(A는 1 → 2, B는 2 → 1) 언제든 엇갈린다.

**해결**: 항상 같은 기준(예: id 오름차순)으로 정렬해서 잠근다.

```sql
SELECT id, stock FROM item WHERE id IN (2, 1) ORDER BY id FOR UPDATE;
```

### 5-2. "없으면 INSERT" (갭 락 + 삽입 의도 락)

중복 발급을 막으려고 먼저 조회하고 없으면 넣는 패턴이다. `coupon_issue`에 `(user_id, coupon_id)` 유니크 인덱스가 있고 아직 행이 없다.

```sql
[A] BEGIN;
[A] SELECT * FROM coupon_issue WHERE user_id = 1 AND coupon_id = 10 FOR UPDATE;   -- 없음 → 갭 락

                    [B] BEGIN;
                    [B] SELECT * FROM coupon_issue WHERE user_id = 1 AND coupon_id = 10 FOR UPDATE;   -- 없음 → 갭 락 (바로 실행!)

[A] INSERT INTO coupon_issue (user_id, coupon_id) VALUES (1, 10);   -- 삽입 의도 락 → B의 갭 락에 막힘

                    [B] INSERT INTO coupon_issue (user_id, coupon_id) VALUES (1, 10);   -- A의 갭 락에 막힘 → 데드락
```

- 행이 없으니 A와 B 모두 갭 락을 건다. **갭 락끼리는 호환**되므로 B의 `FOR UPDATE`는 기다리지 않는다.
- 둘 다 INSERT하는 순간 삽입 의도 락이 상대의 갭 락에 막혀 순환이 생긴다.
- 중복을 막으려던 코드가 **데드락을 만든다.** 동시 요청이 몰리는 쿠폰·회원가입·좋아요 같은 기능에서 실제로 자주 나는 장애다.

**해결**
- **유니크 제약에 맡긴다**: 조회 없이 바로 INSERT하고, 중복 키 에러(1062)를 "이미 발급됨"으로 처리한다. 가장 단순하고 확실하다.
- `INSERT ... ON DUPLICATE KEY UPDATE`나 `INSERT IGNORE`로 한 문장에 처리한다.
- 이미 존재하는 부모 행(예: 쿠폰 행)을 `FOR UPDATE`로 잠가 요청을 줄 세운다. 대신 처리량이 줄어든다.

### 5-3. 같은 유니크 키에 동시 INSERT

중복 키 INSERT가 실패할 때 InnoDB는 그 레코드에 **공유 락(S)** 을 건다. MySQL 공식 문서의 예시는 이렇다.

1. A가 키 1을 INSERT한다 (아직 커밋 전). A는 그 레코드에 X 락을 가진다.
2. B와 C도 키 1을 INSERT한다. 중복이라 둘 다 그 레코드에 **S 락을 요청하며 대기**한다.
3. A가 롤백한다. B와 C가 **둘 다 S 락을 얻는다** (S끼리는 호환).
4. 이제 B와 C가 각자 INSERT를 하려고 X 락을 요청한다. 서로의 S 락에 막혀 **데드락**.

유니크 키에 동시 INSERT가 몰리는 곳에서는 이런 데드락이 날 수 있다는 것만 기억해 두면, 로그를 볼 때 원인을 빨리 찾을 수 있다.

---

## 6. 데드락 분석하기

### 6-1. `SHOW ENGINE INNODB STATUS`

```sql
SHOW ENGINE INNODB STATUS\G
```

출력 중 `LATEST DETECTED DEADLOCK` 부분에 **마지막 데드락 하나**가 남는다. 볼 곳은 네 군데다.

| 항목 | 의미 |
| --- | --- |
| `*** (1) TRANSACTION:` / `*** (2) TRANSACTION:` | 데드락에 얽힌 두 트랜잭션과 실행 중이던 SQL |
| `HOLDS THE LOCK(S):` | 그 트랜잭션이 **이미 쥐고 있던** 락 (인덱스 이름, `lock_mode`) |
| `WAITING FOR THIS LOCK TO BE GRANTED:` | 그 트랜잭션이 **기다리던** 락 |
| `*** WE ROLL BACK TRANSACTION (n)` | 희생자로 고른 쪽 |

읽는 순서: (1)이 쥔 것과 (2)가 기다린 것이 같은지, 반대도 같은지 확인하면 순환이 보인다. 그다음 `lock_mode`(`X`, `X,GAP`, `INSERT_INTENTION` 등)를 보고 2장의 표와 맞춰 보면 어떤 패턴인지 알 수 있다.

### 6-2. 지금 기다리는 락 보기

데드락이 아니라 "지금 누가 누구를 막고 있나"를 볼 때는 이렇게 한다.

```sql
-- 걸려 있는 모든 락
SELECT engine_transaction_id, index_name, lock_type, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks;

-- 누가 누구를 기다리는지 한눈에 (MySQL 8.0 sys 스키마)
SELECT * FROM sys.innodb_lock_waits\G
```

---

## 7. 데드락 줄이기와 대응하기

### 7-1. 줄이기

- **잠그는 순서 통일**: 여러 행을 잠글 때 항상 같은 기준으로 정렬한다 (5-1).
- **트랜잭션을 짧게**: 락을 쥐는 시간이 짧을수록 엇갈릴 확률이 줄어든다. 트랜잭션 안에서 외부 API를 부르지 않는다.
- **적절한 인덱스**: 조건 컬럼에 인덱스를 둬서 잠기는 범위를 줄인다 (2장).
- **갭 락 줄이기**: "없으면 INSERT"는 유니크 제약으로 바꾸고(5-2), 팬텀을 감수할 수 있으면 READ COMMITTED를 검토한다.

데드락은 동시성이 있는 시스템에서 **완전히 없앨 수는 없다.** 그래서 줄이는 것과 함께, 났을 때의 대응이 반드시 필요하다.

### 7-2. 대응하기: 트랜잭션 바깥에서 전체를 재시도

데드락이 나면 트랜잭션은 **이미 통째로 롤백된 상태**다. 실패한 문장만 다시 실행하는 건 의미가 없고, **트랜잭션 전체를 처음부터** 다시 실행해야 한다.

그래서 재시도는 **`@Transactional` 경계 바깥**에 둔다. 재시도하는 쪽이 트랜잭션을 감싸야 시도할 때마다 새 트랜잭션이 열린다.

```java
@Service
@RequiredArgsConstructor
public class OrderFacade {

    private final OrderService orderService;   // 안쪽: @Transactional

    // 바깥: 재시도만 담당 (트랜잭션 없음)
    @Retryable(
        retryFor = PessimisticLockingFailureException.class,
        maxAttempts = 3,
        backoff = @Backoff(delay = 50, maxDelay = 200, random = true)
    )
    public void placeOrder(OrderCommand command) {
        orderService.placeOrder(command);       // 매 시도마다 새 트랜잭션
    }
}
```

- Spring은 MySQL의 데드락·락 대기 에러를 `PessimisticLockingFailureException` 계열(`CannotAcquireLockException` 등)로 바꿔서 던진다. 이 예외만 골라 재시도한다.
- 같은 메서드에 `@Retryable`과 `@Transactional`을 함께 붙이면, 프록시 순서에 따라 재시도가 트랜잭션 **안쪽**에서 돌 수 있다. 위처럼 클래스를 나누는 게 안전하다.
- **횟수 제한과 랜덤 지연(jitter)**: 같은 타이밍에 다시 부딪히는 걸 피하려고 지연을 조금씩 다르게 준다.
- **부수 효과의 멱등성**: 트랜잭션 안에서 외부 API 호출이나 메시지 발행을 했다면, 재시도 때 중복으로 나가지 않는지 확인한다.

---

## 8. 면접 대비 한 줄 정리

**Q. InnoDB의 행 락은 무엇에 걸리나?**
행이 아니라 인덱스 레코드에 걸린다. 레코드 락, 갭 락, 넥스트 키 락(레코드 + 앞 간격), 삽입 의도 락이 있고, REPEATABLE READ의 기본 단위는 넥스트 키 락이다.

**Q. 레코드 락, 갭 락, 넥스트 키 락의 차이는?**
잠그는 범위가 다르다. 레코드 락은 인덱스 레코드만, 갭 락은 그 레코드 앞의 간격만, 넥스트 키 락은 앞 간격과 레코드를 함께 잠근다. 간격은 인덱스에 실제로 있는 값들 사이로 정해진다.

**Q. 공유 락과 배타 락의 차이는?**
둘 다 일반 SELECT는 막지 않는다. 공유 락은 다른 공유 락과 같이 걸 수 있고 수정만 막는다. 배타 락은 다른 어떤 락과도 같이 걸 수 없다.

**Q. 갭 락끼리는 충돌하나?**
충돌하지 않는다. 갭 락은 INSERT를 막는 금지 표시라서 여러 트랜잭션이 같은 간격에 동시에 걸 수 있다. 갭 락과 충돌하는 건 INSERT의 삽입 의도 락이다.

**Q. 데드락이 나면 InnoDB는 어떻게 하나?**
락을 기다릴 때마다 wait-for graph로 순환을 찾아 즉시 감지하고, 되돌리기 싼 쪽을 희생자로 골라 트랜잭션 전체를 롤백한다. 희생자는 1213 에러를 받는다.

**Q. 데드락 에러와 락 대기 타임아웃의 차이는?**
데드락은 즉시 감지되고 트랜잭션 전체가 롤백된다. 타임아웃은 대기 시간이 지나야 나고, 기본값에서는 실패한 문장만 롤백되어 트랜잭션과 앞서 잡은 락이 남는다.

**Q. "조회해서 없으면 INSERT"는 왜 위험한가?**
행이 없을 때 `FOR UPDATE`는 갭 락을 거는데 갭 락끼리는 호환되어 둘 다 통과한다. 이후 둘의 INSERT가 서로의 갭 락에 막혀 데드락이 난다. 유니크 제약에 맡기고 중복 키 에러를 처리하는 게 낫다.

**Q. 데드락을 어떻게 줄이고 대응하나?**
잠그는 순서 통일, 짧은 트랜잭션, 적절한 인덱스, 갭 락 줄이기로 줄인다. 완전히 없앨 수는 없으니, 트랜잭션 바깥에서 전체를 재시도하되 횟수 제한, 랜덤 지연, 부수 효과의 멱등성을 챙긴다.

---

## 9. 직접 확인해 보기

1주차와 같은 docker compose 환경에서 터미널 두 개로 재현한다.

```sql
-- 재고 데드락용: 상품 두 개
INSERT INTO item VALUES (2, 10);

-- "없으면 INSERT" 데드락용
CREATE TABLE coupon_issue (
  id        BIGINT AUTO_INCREMENT PRIMARY KEY,
  user_id   BIGINT NOT NULL,
  coupon_id BIGINT NOT NULL,
  UNIQUE KEY uk_user_coupon (user_id, coupon_id)
);
```

3장과 5-2의 타임라인을 실행한 뒤, `SHOW ENGINE INNODB STATUS`의 `LATEST DETECTED DEADLOCK`을 읽어 6장의 네 항목을 찾아보자. 재현 결과는 문제집([problems.md](problems.md))에 정리한다.

## 참고

- MySQL 8.0 Reference Manual: InnoDB Locking, Deadlocks in InnoDB, Locks Set by Different SQL Statements in InnoDB, How to Minimize and Handle Deadlocks
- 『Real MySQL 8.0』 1권: 트랜잭션과 잠금
