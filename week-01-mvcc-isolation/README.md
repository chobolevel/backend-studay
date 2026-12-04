# [TIL] MySQL InnoDB의 MVCC와 격리 수준: 스냅샷 읽기, 현재 읽기, 그리고 갱신 손실

## 들어가며

"REPEATABLE READ에서는 스냅샷을 읽는다", "FOR UPDATE는 최신 데이터를 읽는다". 용어는 알고 있었지만, 실제 시나리오를 받아 보니 결과를 맞히지 못했다. 원인은 **Read View가 언제 만들어지고 무엇을 기준으로 판단하는지**를 몰랐기 때문이었다. 이 글은 그 빈 부분을 채우기 위한 정리다. 기준은 MySQL 8.0 InnoDB다.

이 글에서 답하려는 질문은 다음과 같다.

1. 격리 수준별로 어떤 이상 현상이 생기는가?
2. MVCC는 어떤 구조로 "과거 버전"을 보여주는가?
3. READ COMMITTED와 REPEATABLE READ는 정확히 무엇이 다른가?
4. 스냅샷 읽기와 현재 읽기가 섞이면 무슨 일이 생기는가?
5. MySQL의 REPEATABLE READ에서는 팬텀 리드가 정말 생기지 않는가?
6. 트랜잭션을 오래 열어 두면 왜 문제가 되는가?
7. REPEATABLE READ면 동시에 재고를 차감해도 안전한가?

---

## 1. 격리 수준과 이상 현상

| 격리 수준 | Dirty Read | Non-repeatable Read | Phantom Read |
| --- | --- | --- | --- |
| READ UNCOMMITTED | 발생 | 발생 | 발생 |
| READ COMMITTED | 없음 | 발생 | 발생 |
| REPEATABLE READ | 없음 | 없음 | 표준상 발생 / InnoDB는 대부분 막음 |
| SERIALIZABLE | 없음 | 없음 | 없음 |

- **Dirty Read**: 다른 트랜잭션이 아직 커밋하지 않은 변경을 읽는다.
- **Non-repeatable Read**: 같은 행을 두 번 읽었는데 그 사이 다른 트랜잭션의 커밋 때문에 값이 달라진다.
- **Phantom Read**: 같은 조건으로 두 번 조회했는데 그 사이 다른 트랜잭션이 넣은 행 때문에 결과 행 수가 달라진다.

InnoDB에서 격리 수준별로 실제로 하는 일은 다음과 같다.

- **READ UNCOMMITTED**: Read View 없이 항상 최신 버전을 읽는다.
- **READ COMMITTED**: SELECT마다 Read View를 새로 만든다. 갭 락은 거의 쓰지 않는다.
- **REPEATABLE READ**(MySQL 기본값): 트랜잭션의 첫 SELECT 때 만든 Read View를 끝까지 쓴다. 잠금 읽기에는 넥스트 키 락을 쓴다.
- **SERIALIZABLE**: autocommit이 꺼져 있으면 일반 SELECT도 `SELECT ... FOR SHARE`로 바꿔 실행한다. 즉 읽기에도 락을 건다.

> **MySQL 기본값은 REPEATABLE READ, PostgreSQL·Oracle은 READ COMMITTED다.**
> MySQL이 REPEATABLE READ를 기본으로 둔 데에는 과거 statement 기반 binlog 복제의 일관성 문제가 컸다. binlog 형식이 ROW인 환경에서는 READ COMMITTED로도 안전하다. 그래서 갭 락으로 인한 락 경합과 데드락을 줄이려고 READ COMMITTED로 바꿔 운영하는 서비스도 많다.

이 표에 없는 이상 현상이 하나 더 있다. **갱신 손실(Lost Update)**이다. 실무에서 가장 자주 사고를 내는데, 7장에서 따로 다룬다.

---

## 2. MVCC의 구성 요소

MVCC(Multi-Version Concurrency Control)는 하나의 행에 여러 버전을 두고, 트랜잭션마다 **자기가 봐야 할 버전**을 골라 보여주는 방식이다. 덕분에 읽기가 쓰기를 기다리지 않고, 쓰기도 읽기를 기다리지 않는다. 구성 요소는 세 가지다.

### 2-1. 행에 숨어 있는 컬럼

InnoDB의 모든 행에는 보이지 않는 컬럼이 있다.

- `DB_TRX_ID`: 이 행을 마지막으로 바꾼 트랜잭션 ID
- `DB_ROLL_PTR`: 이 행의 이전 버전이 담긴 undo 레코드를 가리키는 포인터

### 2-2. undo log

undo log는 **롤백한 기록이 아니라 변경 전 값**을 남긴다. 역할은 두 가지다.

1. **롤백**: 트랜잭션이 롤백되면 undo에 있는 이전 값으로 되돌린다.
2. **MVCC**: 다른 트랜잭션이 과거 버전을 봐야 할 때 undo에서 이전 버전을 꺼내 보여준다.

행이 여러 번 바뀌면 `DB_ROLL_PTR`을 따라 이전 버전이 사슬처럼 이어진다. 이것을 **버전 체인**이라고 부른다.

```
[현재 행] stock=4, trx_id=300
   └─ roll_ptr → [undo] stock=5, trx_id=200
                    └─ roll_ptr → [undo] stock=10, trx_id=100
```

### 2-3. Read View

Read View는 "지금 이 순간 어떤 트랜잭션의 변경까지 보여줄지"를 정한 기준표다. 다음 값을 담고 있다.

- 만들 당시 **아직 커밋되지 않은(활성) 트랜잭션 ID 목록**
- 그 목록에서 **가장 작은 ID**
- 다음에 할당될 **트랜잭션 ID**(이 값 이상은 Read View 이후에 시작한 트랜잭션)
- Read View를 만든 **자기 트랜잭션 ID**

### 2-4. 보이는지 판단하는 규칙

어떤 행 버전의 `DB_TRX_ID`를 Read View와 비교해 순서대로 판단한다.

1. **자기 트랜잭션 ID와 같다** → 보인다. 내가 바꾼 값은 커밋 전에도 나에게 보인다.
2. **가장 작은 활성 ID보다 작다** → 보인다. Read View를 만들기 전에 이미 커밋됐다.
3. **다음에 할당될 ID 이상이다** → 안 보인다. Read View를 만든 뒤에 시작한 트랜잭션이다.
4. 그 사이 값이면 **활성 목록에 있는지** 확인한다. 있으면 아직 커밋 전이었으니 안 보이고, 없으면 보인다.

안 보이는 버전이면 `DB_ROLL_PTR`을 따라 undo의 이전 버전으로 가서 같은 판단을 반복한다. **MVCC의 핵심은 이 규칙과 버전 체인 따라가기가 전부다.**

---

## 3. READ COMMITTED와 REPEATABLE READ의 진짜 차이: Read View를 만드는 시점

| 격리 수준 | Read View를 만드는 시점 | 결과 |
| --- | --- | --- |
| READ COMMITTED | **SELECT를 실행할 때마다** 새로 | 매번 그 시점에 커밋된 최신 값을 본다 |
| REPEATABLE READ | 트랜잭션의 **첫 SELECT 때 한 번** | 트랜잭션이 끝날 때까지 같은 스냅샷을 본다 |

자주 틀리는 부분이 있다. REPEATABLE READ의 스냅샷은 **`BEGIN` 시점이 아니라 첫 SELECT 시점**에 만들어진다. BEGIN 직후에 스냅샷을 만들고 싶다면 `START TRANSACTION WITH CONSISTENT SNAPSHOT`을 쓴다.

```
         트랜잭션 A                          트랜잭션 B
t1  BEGIN;
t2                                      BEGIN; UPDATE item SET stock=5 WHERE id=1; COMMIT;
t3  SELECT stock FROM item WHERE id=1;  -- 첫 SELECT. 여기서 Read View 생성 → 5
```

위 예시에서 A는 B보다 먼저 BEGIN했지만, 첫 SELECT가 B의 커밋 뒤라서 REPEATABLE READ에서도 5를 본다.

---

## 4. 스냅샷 읽기 vs 현재 읽기

| 구분 | 해당 SQL | 읽는 버전 | 락 |
| --- | --- | --- | --- |
| 스냅샷 읽기(Consistent Read) | 일반 `SELECT` | Read View 기준 버전 | 걸지 않음 |
| 현재 읽기(Locking Read) | `SELECT ... FOR UPDATE`, `SELECT ... FOR SHARE`, `UPDATE`, `DELETE` | **최신 커밋 버전** | 건다 |

중요한 점은 **UPDATE와 DELETE도 현재 읽기**라는 것이다. 격리 수준과 상관없이, 수정할 대상은 스냅샷이 아니라 최신 커밋 버전에서 찾는다.

### 둘이 섞이면 생기는 일

재고가 10인 상태에서, REPEATABLE READ로 다음을 실행한다.

```
         트랜잭션 A                                   트랜잭션 B
t1  BEGIN;
    SELECT stock FROM item WHERE id=1;   -- 10 (Read View 생성)
t2                                               BEGIN;
                                                 UPDATE item SET stock=5 WHERE id=1;
                                                 COMMIT;
t3  SELECT stock FROM item WHERE id=1;   -- ① ?
t4  UPDATE item SET stock = stock - 1 WHERE id=1;
t5  SELECT stock FROM item WHERE id=1;   -- ② ?
```

- **① = 10**: t1에서 만든 Read View를 그대로 쓴다. B의 커밋은 Read View 이후라서 보이지 않는다.
- **t4**: UPDATE는 현재 읽기다. 최신 커밋값 5를 읽고 4로 바꾼다. 행의 `DB_TRX_ID`는 A의 ID가 된다.
- **② = 4**: 판단 규칙 1번, "자기 트랜잭션이 바꾼 버전은 보인다"가 적용된다. 커밋 전이어도 A 자신에게는 보인다.

A 입장에서는 재고가 10이었는데 1을 뺐더니 4가 됐다. **같은 트랜잭션 안에서도 스냅샷 읽기와 현재 읽기는 서로 다른 세계를 본다.** 같은 시나리오를 READ COMMITTED로 돌리면 ①은 5, ②는 4다.

---

## 5. MySQL의 REPEATABLE READ에서는 팬텀 리드가 생기지 않을까?

**정답: 대부분 막지만, 완전히 막지는 못한다.** 경우를 나눠 보면 이렇다.

| 경우 | 팬텀 리드 | 이유 |
| --- | --- | --- |
| 일반 SELECT → 일반 SELECT | 없음 | 같은 Read View를 보므로 나중에 들어온 행이 안 보인다 |
| 잠금 읽기 → 잠금 읽기 | 없음 | 첫 잠금 읽기가 **넥스트 키 락**(레코드 락 + 그 앞 갭 락)을 걸어 범위 안 INSERT를 막는다 |
| **일반 SELECT → 잠금 읽기 / UPDATE** | **발생** | 앞은 스냅샷, 뒤는 최신 커밋 버전을 읽는다 |

`FOR UPDATE`가 최신 데이터를 읽는다는 것 자체가 팬텀의 원인은 아니다. `FOR UPDATE`끼리는 갭 락 덕분에 팬텀이 없다. 문제는 **두 방식을 섞을 때**다.

```
         트랜잭션 A                                         트랜잭션 B
t1  BEGIN;
    SELECT COUNT(*) FROM orders WHERE amount >= 100;   -- 3건 (스냅샷)
t2                                                     INSERT INTO orders(amount) VALUES (150);
                                                       COMMIT;
t3  SELECT COUNT(*) FROM orders WHERE amount >= 100;   -- 3건 (같은 스냅샷)
t4  SELECT * FROM orders WHERE amount >= 100 FOR UPDATE; -- 4건 (현재 읽기, 팬텀)
```

UPDATE로도 같은 일이 생긴다. t4에서 A가 `UPDATE orders SET status='X' WHERE amount >= 100`을 실행하면 B가 넣은 행까지 수정된다. 그 행의 `DB_TRX_ID`가 A의 ID가 되므로, 이후 A의 일반 SELECT에도 4건이 보인다.

참고로 READ COMMITTED에서는 갭 락을 거의 쓰지 않아서 잠금 읽기끼리도 팬텀이 생길 수 있다. 넥스트 키 락이 어떤 범위에 걸리는지는 인덱스에 따라 달라지는데, 이건 다음 글(InnoDB 락)에서 다룬다.

---

## 6. 긴 트랜잭션이 위험한 이유: undo와 purge

undo 레코드는 커밋한다고 바로 지워지지 않는다. **아직 열려 있는 Read View 중 그 버전을 필요로 하는 게 있을 수 있기 때문**이다. 백그라운드의 purge 스레드는 가장 오래된 Read View조차 필요로 하지 않는 undo만 정리한다.

그래서 트랜잭션 하나를 오래 열어 두면 이런 문제가 생긴다.

- 그 이후에 생긴 undo를 정리하지 못해 **undo가 계속 쌓인다**(`SHOW ENGINE INNODB STATUS`의 `History list length`가 증가).
- 다른 트랜잭션이 과거 버전을 찾을 때 **긴 버전 체인을 따라가야 해서** 읽기가 느려진다.
- undo 테이블스페이스가 커진다.
- 그 트랜잭션이 락까지 잡고 있다면 다른 트랜잭션이 **락 대기와 타임아웃**에 걸린다. 데드락은 서로가 상대의 락을 기다리는 순환이 있어야 생기니 구분해서 기억하자.

REPEATABLE READ는 Read View를 트랜잭션 내내 유지하므로 이 영향이 크다. READ COMMITTED는 문장이 끝나면 Read View를 닫으므로 상대적으로 작다.

**실무에서 흔한 원인**
- `@Transactional` 메서드 안에서 외부 API를 호출한다. 응답을 기다리는 동안 트랜잭션과 DB 커넥션을 함께 붙잡는다.
- 대량 데이터를 하나의 트랜잭션으로 처리하는 배치
- 커넥션 누수로 열린 채 방치된 트랜잭션

**오래 열린 트랜잭션 찾기**

```sql
SELECT trx_id, trx_started, trx_mysql_thread_id, trx_query
FROM information_schema.innodb_trx
ORDER BY trx_started;
```

---

## 7. 갱신 손실(Lost Update): REPEATABLE READ도 막아주지 못한다

재고가 10이고, 두 요청이 동시에 1개씩 차감한다.

```
         트랜잭션 A                               트랜잭션 B
t1  SELECT stock ... → 10
t2                                           SELECT stock ... → 10
t3  (앱에서 10-1=9 계산)
    UPDATE item SET stock=9 WHERE id=1;      -- 행 락 획득
t4                                           (앱에서 10-1=9 계산)
                                             UPDATE item SET stock=9 WHERE id=1;  -- A의 락 대기
t5  COMMIT;
t6                                           -- 락 획득 후 stock=9로 덮어씀
                                             COMMIT;
```

최종 재고는 기대값 8이 아니라 **9**다. 한 건의 차감이 사라졌다.

- REPEATABLE READ는 "내가 읽은 값이 바뀌지 않게 보여주는 것"이지, **"내가 읽은 뒤 다른 트랜잭션이 바꾸지 못하게 막는 것"이 아니다.**
- MySQL은 이 상황을 감지하지 않는다. PostgreSQL의 REPEATABLE READ는 같은 상황에서 `could not serialize access due to concurrent update` 에러를 낸다.

### JPA 변경 감지가 정확히 이 패턴이다

```java
@Transactional
public void decrease(Long itemId) {
    Item item = itemRepository.findById(itemId).orElseThrow(); // 스냅샷 읽기: 10
    item.decrease(1);                                         // 메모리에서 9로 변경
}   // flush 시점: UPDATE item SET ..., stock = 9 WHERE id = ?  (절대값으로 덮어씀)
```

코드에 버그가 없어 보여도, 동시 요청이 들어오면 위 타임라인과 똑같이 갱신 손실이 난다.

### 대응 방법

| 방법 | 구현 | 장점 | 주의점 |
| --- | --- | --- | --- |
| 원자적 UPDATE | `UPDATE item SET stock = stock - 1 WHERE id = ? AND stock >= 1` | 가장 단순하다. 현재 읽기라 안전하다 | 영향받은 행이 0이면 재고 부족으로 처리. 복잡한 검증 로직은 넣기 어렵다 |
| 비관적 락 | `SELECT ... FOR UPDATE` / `@Lock(PESSIMISTIC_WRITE)` | 읽는 순간부터 다른 트랜잭션의 수정을 막는다 | 경합이 많으면 대기가 길어진다. 락 순서가 엇갈리면 데드락 |
| 낙관적 락 | `@Version` → `UPDATE ... WHERE id = ? AND version = ?` | 락 없이 충돌을 감지한다 | 충돌하면 예외(`OptimisticLockException`)가 나므로 재시도가 필요. 경합이 많으면 재시도가 폭증 |

```java
// 원자적 UPDATE
@Modifying(clearAutomatically = true)
@Query("update Item i set i.stock = i.stock - :qty where i.id = :id and i.stock >= :qty")
int decreaseStock(@Param("id") Long id, @Param("qty") int qty); // 0이면 재고 부족
```

어떤 방식이 언제 유리한지는 경합 정도에 따라 달라진다. 경합률별 처리량 비교는 이후 실습 글에서 다룬다.

---

## 8. 면접 대비 한 줄 정리

**Q. MVCC란?**
행마다 여러 버전을 undo log로 유지하고, 트랜잭션마다 Read View를 기준으로 볼 버전을 골라 보여주는 방식이다. 읽기와 쓰기가 서로를 막지 않는다.

**Q. READ COMMITTED와 REPEATABLE READ의 차이는?**
Read View를 만드는 시점이 다르다. READ COMMITTED는 SELECT마다, REPEATABLE READ는 트랜잭션의 첫 SELECT 때 한 번 만든다. 추가로 InnoDB의 REPEATABLE READ는 잠금 읽기에 넥스트 키 락을 쓴다.

**Q. MySQL의 REPEATABLE READ에서 팬텀 리드가 생기나?**
스냅샷 읽기끼리는 같은 Read View로, 잠금 읽기끼리는 넥스트 키 락으로 막는다. 하지만 일반 SELECT 뒤에 잠금 읽기나 UPDATE를 섞으면 새로 커밋된 행이 보여 팬텀이 생긴다.

**Q. undo log의 역할은?**
변경 전 값을 보관해서 롤백에 쓰고, 다른 트랜잭션에게 MVCC용 이전 버전을 제공한다.

**Q. 긴 트랜잭션은 왜 문제인가?**
가장 오래된 Read View가 필요로 할 수 있는 undo를 purge하지 못해 undo가 쌓이고, 버전 체인이 길어져 읽기가 느려진다. 락을 잡고 있으면 다른 트랜잭션의 락 대기도 늘어난다.

**Q. REPEATABLE READ면 동시 재고 차감이 안전한가?**
아니다. 읽은 값을 바탕으로 절대값을 쓰면 갱신 손실이 난다. JPA 변경 감지도 이 패턴이다. 원자적 UPDATE, 비관적 락, 낙관적 락 중 하나로 막아야 한다.

**Q. 왜 MySQL 기본값은 REPEATABLE READ인데 READ COMMITTED로 바꿔 쓰기도 하나?**
REPEATABLE READ 기본값은 statement 기반 복제의 일관성 문제에서 비롯됐다. ROW 기반 binlog에서는 READ COMMITTED도 안전하고, 갭 락이 줄어 락 경합과 데드락이 감소한다. 대신 Non-repeatable Read를 감수해야 한다.

---

## 9. 직접 확인해 보기

```sql
-- 현재 격리 수준 확인
SELECT @@transaction_isolation;

-- 세션 격리 수준 변경
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- 실습용 테이블
CREATE TABLE item (
  id    BIGINT PRIMARY KEY,
  stock INT NOT NULL
);
INSERT INTO item VALUES (1, 10);
```

MySQL 클라이언트 두 개를 띄워 4장, 5장, 7장의 타임라인을 순서대로 실행하고, 격리 수준을 바꿔 가며 결과를 비교해 보자. 재현 결과는 다음 실습 글에 정리한다.

## 참고

- MySQL 8.0 Reference Manual: InnoDB Multi-Versioning, Consistent Nonlocking Reads, Locking Reads, Transaction Isolation Levels, Phantom Rows
- 『Real MySQL 8.0』 1권: InnoDB 스토리지 엔진(MVCC), 트랜잭션과 잠금
