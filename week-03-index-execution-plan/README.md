# [TIL] MySQL 인덱스와 실행 계획: 인덱스는 어떻게 생겼고, MySQL은 무엇을 보고 고르는가

## 들어가며

인덱스는 "조회를 빠르게 해 주는 것" 정도로만 알고 써 왔다. 진단 질문에서 커버링 인덱스나 함수 때문에 인덱스를 못 타는 경우는 알고 있었지만, 복합 인덱스가 **어디서 끊기는지**, `EXPLAIN` 결과를 **어떻게 읽는지**는 설명하지 못했다. 이 글은 InnoDB 인덱스의 구조에서 시작해, 인덱스를 쓸 수 있는 조건과 못 쓰는 조건, 실행 계획 읽는 법, 그리고 페이징 문제까지 정리한다. 기준은 MySQL 8.0 InnoDB다.

이 글에서 답하려는 질문은 다음과 같다.

1. InnoDB 인덱스는 어떻게 생겼고, 보조 인덱스로 찾으면 무슨 일이 생기는가?
2. 복합 인덱스는 어떤 조건까지 쓸 수 있고, 어디서 끊기는가?
3. 인덱스가 있는데도 못 쓰는 경우는 언제인가?
4. `EXPLAIN` 결과에서 무엇을 봐야 하는가?
5. 뒤쪽 페이지로 갈수록 왜 느려지고, 어떻게 고치는가?

예시는 모두 아래 테이블을 기준으로 한다.

```sql
CREATE TABLE orders (
  id         BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id    BIGINT NOT NULL,
  status     VARCHAR(20) NOT NULL,
  amount     INT NOT NULL,
  created_at DATETIME NOT NULL,
  INDEX idx_user_status_created (user_id, status, created_at)
);
```

---

## 1. InnoDB 인덱스의 구조

### 1-1. B+Tree

InnoDB 인덱스는 **B+Tree**다. 값이 정렬된 채로 트리에 들어 있고, 위쪽 노드는 길 안내만 하고 실제 데이터는 맨 아래 **리프 노드**에 있다. 리프 노드끼리는 옆으로 연결돼 있어서, 시작 지점만 찾으면 순서대로 쭉 읽을 수 있다.

- 동등 조건(`=`)은 트리를 위에서 아래로 한 번 내려가서 찾는다.
- 범위 조건(`>=`, `BETWEEN`)은 시작 지점까지 내려간 뒤 리프를 옆으로 따라가며 읽는다.
- 값이 정렬돼 있으니 `ORDER BY`도 인덱스 순서를 그대로 쓰면 따로 정렬할 필요가 없다.

### 1-2. 클러스터드 인덱스와 보조 인덱스

| | 클러스터드 인덱스 (PK) | 보조 인덱스 |
| --- | --- | --- |
| 정렬 기준 | PK | 인덱스 컬럼 |
| 리프에 든 것 | **행 전체** | **인덱스 컬럼 값 + PK** |
| 개수 | 테이블당 하나 | 여러 개 |

InnoDB에서는 **테이블 자체가 PK 순서로 정렬된 B+Tree**다. 보조 인덱스는 행의 위치(주소)가 아니라 **PK 값**을 들고 있다. 2주차 락 목록에서 `lock_data`가 `100, 2`처럼 (인덱스 값, PK) 두 개로 보였던 이유다.

### 1-3. 보조 인덱스로 찾으면: 두 번 찾는다

```sql
SELECT * FROM orders WHERE user_id = 1 AND status = 'PAID';                            -- ①
SELECT user_id, status, created_at FROM orders WHERE user_id = 1 AND status = 'PAID';  -- ②
```

- **①** 보조 인덱스에서 조건에 맞는 항목을 찾고, 거기 적힌 PK로 **클러스터드 인덱스를 다시 찾아가** 나머지 컬럼(amount 등)을 읽는다. 맞는 행이 1,000개면 이 재조회도 1,000번이다. 재조회는 흩어진 위치를 찾아가는 랜덤 I/O라 비싸다.
- **②** 필요한 컬럼이 전부 인덱스에 있다. 재조회 없이 인덱스만 읽고 끝난다. 이것이 **커버링 인덱스**이고, `EXPLAIN`의 `Extra`에 `Using index`로 보인다.

보조 인덱스 리프에는 PK가 항상 들어 있으므로, `SELECT id, user_id ...`처럼 PK를 함께 조회해도 커버링이 유지된다.

---

## 2. 복합 인덱스를 쓸 수 있는 조건

`idx_user_status_created (user_id, status, created_at)`는 **user_id로 먼저 정렬하고, 같은 user_id 안에서 status로, 그 안에서 created_at으로** 정렬돼 있다. 전화번호부가 성으로 정렬되고, 같은 성 안에서 이름으로 정렬된 것과 같다.

### 2-1. 규칙: 왼쪽부터, 건너뛰거나 범위를 만나면 끊긴다

| 조건 | 인덱스를 어디까지 쓰나 | 이유 |
| --- | --- | --- |
| `user_id = 1 AND status = 'PAID' AND created_at >= ?` | **세 컬럼 모두** | 왼쪽부터 순서대로, 범위는 맨 끝 |
| `user_id = 1 AND created_at >= ?` | **user_id까지** | status를 건너뛰어서 created_at 탐색은 끊김 |
| `status = 'PAID'` | **못 씀** (탐색 기준으로는) | 첫 컬럼 user_id가 없음 |
| `user_id = 1 AND status IN ('PAID', 'CANCEL')` | **user_id, status 둘 다** | IN은 "같다" 조건을 여러 번 찾는 것처럼 동작 |
| `user_id > 1 AND status = 'PAID'` | **user_id까지** | 첫 컬럼이 범위라 그 뒤는 탐색에 못 씀 |

- 첫 컬럼이 없으면 전화번호부에서 이름만으로 찾는 것과 같다. 정렬이 성 기준이라 처음부터 끝까지 봐야 한다.
- 범위 조건 뒤의 컬럼은 정렬이 깨져 있어서 탐색 기준으로 쓰지 못한다. 그래서 **같다 조건 컬럼을 앞에, 범위 조건 컬럼을 뒤에** 두는 것이 기본이다.

### 2-2. 끊겨도 버려지지는 않는다: Index Condition Pushdown

`user_id = 1 AND created_at >= ?`에서 created_at은 탐색에 못 쓰지만, 인덱스에 들어 있긴 하다. MySQL은 user_id로 찾은 인덱스 항목을 **테이블에 가기 전에** created_at으로 먼저 걸러 낸다. 그래서 재조회 횟수가 줄어든다. 이것을 ICP라고 하고, `Extra`에 `Using index condition`으로 보인다.

### 2-3. 정렬도 인덱스로 해결된다

```sql
WHERE user_id = 1 AND status = 'PAID' ORDER BY created_at DESC
```

- user_id와 status가 같다 조건이라 값이 하나로 고정된다. 그 안에서는 이미 created_at 순서로 줄 서 있으니 **따로 정렬할 필요가 없다.**
- 내림차순이어도 괜찮다. MySQL은 인덱스를 **뒤에서부터 거꾸로** 읽을 수 있고, 이때 `Extra`에 `Backward index scan`이 보인다.
- 따로 정렬(`Using filesort`)이 필요한 건 **인덱스를 읽는 순서가 원하는 정렬 순서와 다를 때**다. 범위 조건이나 IN 뒤의 컬럼으로 정렬할 때(`user_id BETWEEN 1 AND 100 ORDER BY status`), 그리고 정렬 방향이 섞일 때가 대표적이다. 예를 들어 `ORDER BY status ASC, created_at DESC`는 인덱스를 앞으로 읽어도 뒤로 읽어도 그 순서가 안 나온다. MySQL 8.0부터는 인덱스를 만들 때 컬럼별로 `DESC`를 지정해서 해결할 수 있다.

### 2-4. 컬럼 순서 정하기

1. **같다 조건으로 자주 쓰는 컬럼을 앞에, 범위 조건 컬럼을 뒤에.**
2. 비슷하다면 **카디널리티(값의 종류 수)가 높은 컬럼을 앞에.** user_id처럼 값이 다양하면 하나로 찾아도 몇 행만 나오고, status처럼 서너 가지뿐이면 하나로 찾아도 행이 많이 나온다.
3. 정렬(`ORDER BY`)까지 인덱스로 끝낼 수 있는지, 커버링이 되는지도 같이 본다.
4. 단, 인덱스는 INSERT·UPDATE마다 함께 고쳐야 해서 **많을수록 쓰기가 느려진다.** 쿼리 패턴에 맞는 것만 둔다.

---

## 3. 인덱스가 있는데도 못 쓰는 경우

| 경우 | 예시 | 고치는 법 |
| --- | --- | --- |
| **컬럼에 함수** | `WHERE DATE(created_at) = '2026-12-21'` | `created_at >= '2026-12-21' AND created_at < '2026-12-22'` |
| **컬럼에 계산** | `WHERE amount * 2 > 1000` | `WHERE amount > 500` |
| **자동 형변환** | 문자열 컬럼 `phone = 01012345678` (숫자와 비교) | `phone = '01012345678'` |
| **앞에 %가 붙은 LIKE** | `WHERE name LIKE '%철수'` | 앞부분 일치 `LIKE '김%'`는 가능. 전문 검색이 필요하면 별도 인덱스 |
| **복합 인덱스의 첫 컬럼 누락** | `WHERE status = 'PAID'` | 쿼리 패턴에 맞는 인덱스를 따로 둔다 |
| **너무 많이 걸리는 조건** | `WHERE status != 'DONE'`, 값의 대부분이 해당되는 조건 | 옵티마이저가 인덱스 대신 전체 읽기를 고르는 게 오히려 빠를 수 있다 |

- 공통 원리는 **인덱스에 저장된 값을 그대로 비교할 수 있어야 한다**는 것이다. 컬럼을 가공하면 정렬된 값과 비교할 수 없게 되어 전체를 읽어야 한다. 그래서 가공은 컬럼이 아니라 **비교하는 상수 쪽**에서 한다.
- 형변환은 방향이 중요하다. 문자열 컬럼을 숫자와 비교하면 컬럼 쪽이 변환돼서 인덱스를 못 쓴다. 반대로 숫자 컬럼을 문자열과 비교하면 상수 쪽이 변환돼서 인덱스를 쓴다.
- `IN`은 인덱스를 잘 쓴다. 인덱스를 잘 못 타는 건 `NOT IN`이나 `!=` 같은 **부정 조건**이다. 걸리는 행이 너무 많아서 옵티마이저가 전체 읽기를 고르는 경우가 많다.
- MySQL 8.0.13부터는 함수 결과에 인덱스를 거는 **함수 기반 인덱스**도 만들 수 있다.

---

## 4. EXPLAIN 읽기

쿼리 앞에 `EXPLAIN`을 붙이면 MySQL이 **어떻게 실행할 계획인지**를 보여 준다. 쿼리를 실제로 실행하지는 않는다. 처음엔 다섯 칸만 보면 된다.

| 칸 | 뜻 |
| --- | --- |
| `key` | 실제로 고른 인덱스. 비어 있으면 인덱스를 안 씀 |
| `key_len` | 인덱스를 몇 바이트까지 썼는지. **복합 인덱스의 몇 번째 컬럼까지 썼는지** 알 수 있다 |
| `type` | 어떤 방식으로 읽는지. **가장 중요** |
| `rows` | 읽을 것으로 예상하는 행 수 (통계 기반 어림값) |
| `filtered` | 읽은 행 중 조건을 통과해 남을 것으로 보는 비율(%) |
| `Extra` | 추가로 하는 작업. 좋은 신호와 나쁜 신호가 여기서 갈린다 |

### 4-1. type: 위에서 아래로 갈수록 나빠진다

| type | 뜻 | 예 |
| --- | --- | --- |
| `const` | PK나 유니크로 **딱 한 행** | `WHERE id = 1` |
| `eq_ref` | 조인에서 PK·유니크로 한 행씩 붙임 | `JOIN users u ON u.id = o.user_id` |
| `ref` | 일반 인덱스로 같다 조건 | `WHERE user_id = 1` |
| `range` | 인덱스로 범위 읽기 | `>=`, `BETWEEN`, `IN` |
| `index` | 인덱스를 **처음부터 끝까지** 다 읽음 | 커버링이지만 조건으로 못 거를 때 |
| `ALL` | 테이블을 **처음부터 끝까지** 다 읽음 | 인덱스를 못 쓸 때 |

보통 `range`까지는 괜찮고, `index`와 `ALL`이 보이면 의심한다. `index`는 이름 때문에 좋아 보이지만 "인덱스 전체 읽기"라 데이터가 많으면 느리다.

### 4-2. Extra: 좋은 신호와 나쁜 신호

| 구분 | Extra | 뜻 |
| --- | --- | --- |
| 좋음 | `Using index` | 커버링 인덱스. 테이블 재조회 없음 |
| 좋음 | `Using index condition` | ICP. 테이블에 가기 전에 인덱스로 먼저 거름 |
| 좋음 | `Backward index scan` | 인덱스를 거꾸로 읽어 내림차순 정렬을 해결 |
| 보통 | `Using where` | 읽은 다음에 한 번 더 거름. `rows`가 크면 많이 읽고 많이 버린다는 뜻 |
| 나쁨 | `Using filesort` | 인덱스 순서로 정렬을 못 해서 따로 정렬함 |
| 나쁨 | `Using temporary` | 임시 테이블을 만듦. `GROUP BY`, `DISTINCT`에서 자주 나옴 |

### 4-3. rows와 filtered는 같이 본다

`type`이 `ref`이고 `key`도 잡혀 있는데, `rows`가 50만이고 `filtered`가 0.1%라면?

- 인덱스를 **타긴 탔지만, 그 인덱스로는 덜 걸러진** 것이다. 50만 행을 찾아서 테이블까지 가서 읽은 뒤 500행만 남기고 버린다.
- 남은 조건이 인덱스에 없어서 생기는 일이다. 그 조건 컬럼을 복합 인덱스 뒤에 붙이면 인덱스 단계에서 바로 500행으로 줄어든다.
- 교훈: **`type`이 괜찮다고 안심하지 말고, `rows`와 `filtered`를 같이 본다.**

조인이면 줄이 여러 개 나온다. 대략 위 줄이 먼저 읽히고, 각 줄의 `rows`를 곱한 만큼 일한다고 보면 된다. 앞 테이블에서 1,000행이 나오면 뒤 테이블은 1,000번 찾아가므로, **뒤 테이블의 조인 컬럼에는 인덱스가 있어야 한다.**

### 4-4. EXPLAIN ANALYZE: 예상이 아니라 실제

`EXPLAIN ANALYZE`(MySQL 8.0.18+)는 쿼리를 **실제로 실행**하고, 단계마다 예상 행 수 옆에 **실제 행 수와 걸린 시간**을 보여 준다.

```
-> Index lookup on orders using idx_user_status_created (user_id=1, status='PAID')
   (cost=105 rows=1000) (actual time=0.05..2.31 rows=987 loops=1)
```

- `rows=1000`은 예상, `actual ... rows=987`은 실제다.
- 예상과 실제가 크게 다르면 **통계가 틀린 것**이고, 옵티마이저가 잘못된 인덱스를 고를 수 있다. `ANALYZE TABLE`로 통계를 다시 모을 수 있다.
- 실제로 실행되므로 운영 DB에서 무거운 쿼리나 UPDATE에 함부로 쓰지 않는다.

---

## 5. 페이징: 뒤로 갈수록 느려지는 이유

```sql
SELECT * FROM orders ORDER BY id DESC LIMIT 100000, 20;
```

`LIMIT 100000, 20`은 "10만 개를 건너뛰고 20개"가 아니라 **"100,020개를 읽고 앞의 10만 개를 버린다"** 는 뜻이다. 페이지가 뒤로 갈수록 읽고 버리는 양이 늘어난다. `SELECT *`라면 버릴 행까지 재조회를 하니 더 비싸다.

### 5-1. 키셋(커서) 페이징

```sql
-- 첫 페이지
SELECT * FROM orders ORDER BY id DESC LIMIT 20;

-- 다음 페이지: 마지막으로 본 id를 넘겨 받아 거기서부터
SELECT * FROM orders WHERE id < :lastId ORDER BY id DESC LIMIT 20;
```

- 인덱스로 `lastId` 위치까지 바로 내려가서 20개만 읽는다. **몇 페이지째든 속도가 같다.**
- 단점: "37페이지로 바로 가기"처럼 임의의 페이지로 건너뛸 수 없다. 무한 스크롤이나 "다음" 버튼 방식에 맞다.
- 정렬 기준이 겹칠 수 있는 컬럼(예: created_at)이면 PK를 섞어 `WHERE (created_at, id) < (:lastCreatedAt, :lastId)`처럼 순서를 유일하게 만든다.

### 5-2. 페이지 번호가 꼭 필요하면: 지연 조인

```sql
SELECT o.*
FROM orders o
JOIN (SELECT id FROM orders ORDER BY id DESC LIMIT 100000, 20) t ON o.id = t.id;
```

안쪽 서브쿼리는 PK만 읽는 커버링이라 가볍게 10만 개를 건너뛰고, 실제 행 재조회는 마지막 20개만 한다. 건너뛰는 비용 자체는 남지만 훨씬 줄어든다.

---

## 6. 면접 대비 한 줄 정리

**Q. 클러스터드 인덱스와 보조 인덱스의 차이는?**
InnoDB는 테이블 자체가 PK 순서의 B+Tree(클러스터드 인덱스)이고 리프에 행 전체가 있다. 보조 인덱스 리프에는 인덱스 컬럼과 PK가 있어서, 보조 인덱스로 찾으면 PK로 클러스터드 인덱스를 한 번 더 찾아간다.

**Q. 커버링 인덱스란?**
조회에 필요한 컬럼이 전부 인덱스에 있어서 테이블 재조회 없이 인덱스만으로 끝나는 경우다. EXPLAIN의 Extra에 Using index로 보인다.

**Q. 복합 인덱스는 어떤 조건까지 쓰나?**
왼쪽 컬럼부터 순서대로 쓰고, 중간 컬럼을 건너뛰거나 범위 조건을 만나면 그 뒤는 탐색에 못 쓴다. 그래서 같다 조건 컬럼을 앞에, 범위 조건 컬럼을 뒤에 둔다. IN은 같다 조건처럼 동작한다.

**Q. 인덱스가 있는데 못 쓰는 경우는?**
컬럼에 함수나 계산을 적용할 때, 문자열 컬럼을 숫자와 비교해 형변환이 일어날 때, 앞에 %가 붙은 LIKE, 복합 인덱스의 첫 컬럼이 없을 때다. 가공은 컬럼이 아니라 상수 쪽에서 한다.

**Q. EXPLAIN에서 무엇을 보나?**
type(const, ref, range는 양호, index와 ALL은 의심), key와 key_len(어떤 인덱스를 몇 컬럼까지 썼나), rows와 filtered(얼마나 읽고 얼마나 버리나), Extra(Using filesort, Using temporary는 나쁜 신호)다.

**Q. OFFSET 페이징은 왜 느리고 어떻게 고치나?**
OFFSET만큼 읽고 버리기 때문에 뒤로 갈수록 느려진다. 마지막으로 본 키부터 읽는 키셋(커서) 페이징으로 바꾸거나, 페이지 번호가 필요하면 커버링 서브쿼리로 PK만 건너뛴 뒤 조인한다.

---

## 7. 직접 확인해 보기

수요일 실습에서 100만 건짜리 테이블을 만들고, 느린 쿼리의 `EXPLAIN`과 `EXPLAIN ANALYZE`를 튜닝 전후로 비교한다. 결과는 문제집([problems.md](problems.md))에 정리한다.

## 참고

- MySQL 8.0 Reference Manual: InnoDB Clustered and Secondary Indexes, Multiple-Column Indexes, EXPLAIN Output Format, Index Condition Pushdown Optimization, LIMIT Query Optimization
- 『Real MySQL 8.0』 1권: 인덱스, 2권: 실행 계획
