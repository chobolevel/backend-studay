# 3주차 문제집: 인덱스와 실행 계획

개념 정리는 [README.md](README.md)에 있습니다. 이 문서는 **다시 풀어 보기 위한 문제집**입니다.

## 사용법

1. 문제를 읽고 **답을 먼저 말하거나 적어 봅니다.**
2. `▶ 정답과 이유`를 펼쳐 확인합니다.
3. `▶ 내 기록`을 펼쳐 예전에 어떻게 틀렸는지 비교합니다.
4. 복습 결과는 `내 기록` 표에 한 줄 추가하고, [복습 큐](../review.md)의 상태를 갱신합니다.

결과 표시: ⭕ 맞음 · 🔺 부분 정답 · ❌ 틀림

실습은 100만 건짜리 `orders_big`(구조는 아래 기준 테이블과 같고 인덱스는 PK만 두고 시작)으로 했습니다. user_id 1만 명(한 사람당 약 100건), status 네 종류(각 약 25%), created_at 2025~2026년 2년에 고르게 분포.

## 기준 테이블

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

## 문제 목록

| 카드 | 주제 |
| --- | --- |
| [W03-P01](#w03-p01) | 보조 인덱스와 커버링 인덱스 |
| [W03-P02](#w03-p02) | 복합 인덱스는 어디까지 쓰나 |
| [W03-P03](#w03-p03) | 인덱스가 있는데도 못 쓰는 경우 |
| [W03-P04](#w03-p04) | EXPLAIN의 type과 Extra |
| [W03-P05](#w03-p05) | 내림차순 정렬과 filesort |
| [W03-P06](#w03-p06) | rows와 filtered로 보는 문제 |
| [W03-P07](#w03-p07) | OFFSET 페이징이 느린 이유 |
| [W03-P08](#w03-p08) | 첫 컬럼이 범위 조건일 때 |
| [W03-P09](#w03-p09) | 범위가 넓어지면 인덱스 대신 풀스캔 |
| [W03-P10](#w03-p10) | IN 조건 뒤의 탐색과 정렬 |
| [W03-P11](#w03-p11) | ORDER BY + LIMIT 때문에 인덱스를 잘못 고를 때 |

---

<a name="w03-p01"></a>
## W03-P01. 보조 인덱스와 커버링 인덱스

두 쿼리 모두 `idx_user_status_created`를 쓴다. 인덱스를 읽는 과정이 어떻게 다른가?

```sql
SELECT * FROM orders WHERE user_id = 1 AND status = 'PAID';                            -- ①
SELECT user_id, status, created_at FROM orders WHERE user_id = 1 AND status = 'PAID';  -- ②
```

<details><summary>▶ 정답과 이유</summary>

- 보조 인덱스 리프에는 **인덱스 컬럼 값 + PK**가 들어 있다. 행 전체는 PK 순서로 정렬된 클러스터드 인덱스에 있다.
- **①** 보조 인덱스에서 찾은 PK로 **클러스터드 인덱스를 다시 찾아가** 나머지 컬럼을 읽는다. 맞는 행 수만큼 재조회(랜덤 I/O)가 일어나 비싸다.
- **②** 필요한 컬럼이 모두 인덱스에 있어 재조회 없이 끝난다. **커버링 인덱스**이고, EXPLAIN의 Extra에 `Using index`가 보인다.
- 보조 인덱스에는 PK가 항상 들어 있으므로 `id`를 함께 조회해도 커버링이 유지된다.

**실습 확인 (12/29)**: `WHERE user_id BETWEEN 1 AND 100 AND status = 'PAID'`

| 조회 컬럼 | Extra | 인덱스에서 읽은 행 | 테이블 재조회 | 실제 시간 |
| --- | --- | --- | --- | --- |
| `*` | Using index condition | 약 9,947 | 2,563번 | 42.3ms |
| `id, user_id, status, created_at` | Using where; Using index | 9,947 | 0번 | 5.55ms |

- 인덱스에서 읽는 양은 같고 **테이블 재조회만** 사라진다. (첫 쿼리는 첫 행까지 31.2ms가 걸려 캐시 영향이 섞였을 수 있다.)
- ICP로 버린 행은 `EXPLAIN ANALYZE`의 rows에 **보이지 않는다.** 첫 쿼리의 rows는 2,563으로만 나온다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 진단 | 둘 다 같은 조건으로 인덱스를 타지만 ②는 인덱스에 있는 컬럼만 조회해 커버링 인덱스가 되어 비용이 적다. 인덱스가 PK를 가지고 있어 ①은 한 번 더 찾아가야 한다 | ⭕ |
| 12/22 | 떠올리기 | 클러스터드는 PK로 찾는 실제 값이 든 테이블, 보조 인덱스 리프에는 PK가 있어 클러스터드에서 다시 찾는다. 보조 인덱스 리프에 **인덱스 컬럼 값도** 함께 있다는 점은 빠뜨림 | ⭕ |
| 12/22 | 밤 정리 | 위쪽 노드는 길 안내, 값은 리프, 보조 인덱스 리프의 PK로 클러스터드를 다시 찾는다 ⭕. 같다 조건은 한 번 내려가고, 범위는 시작점에서 연결된 리프를 옆으로 읽는다 ⭕. 값이 **정렬돼** 있다는 점과 리프끼리 **옆으로 연결돼** 있다는 점은 처음에 빠뜨림 | ⭕ |
| 12/29 | 실습 | 인덱스에서 읽는 양은 같고 테이블 I/O만 다르다고 예측 ⭕. 재조회 횟수를 250번으로 계산(100명 × 25건 = 약 2,500번) | ⭕ |

</details>

---

<a name="w03-p02"></a>
## W03-P02. 복합 인덱스는 어디까지 쓰나

각 조건이 `idx_user_status_created (user_id, status, created_at)`를 어디까지 활용할 수 있나?

```sql
WHERE user_id = 1 AND created_at >= '2026-12-01'                -- ⓐ
WHERE status = 'PAID'                                           -- ⓑ
WHERE user_id = 1 AND status IN ('PAID', 'CANCEL')              -- ⓒ
WHERE user_id = 1 AND status = 'PAID' ORDER BY created_at DESC  -- ⓓ
```

<details><summary>▶ 정답과 이유</summary>

| 조건 | 활용 범위 | 이유 |
| --- | --- | --- |
| ⓐ | **user_id까지** 탐색에 사용 | status를 건너뛰어 created_at 탐색은 끊긴다. 다만 created_at은 ICP(`Using index condition`)로 테이블에 가기 전에 걸러진다 |
| ⓑ | **탐색에 못 씀** | 첫 컬럼 user_id가 없다 |
| ⓒ | **user_id, status 둘 다** | IN은 같다 조건을 여러 번 찾는 것처럼 동작한다 |
| ⓓ | **user_id, status로 찾고 정렬까지** 인덱스로 해결 | 두 컬럼이 고정되면 그 안은 created_at 순서. 내림차순은 거꾸로 읽어서(`Backward index scan`) 해결 |

**규칙**: 왼쪽부터 순서대로 쓰고, 중간 컬럼을 건너뛰거나 범위 조건을 만나면 그 뒤는 탐색에 못 쓴다. 그래서 같다 조건을 앞에, 범위 조건을 뒤에 둔다.

**더 알아두기**
- 인덱스를 잘 못 타는 건 `IN`이 아니라 `NOT IN`, `!=` 같은 **부정 조건**이다. 걸리는 행이 많아 옵티마이저가 전체 읽기를 고르는 경우가 많다.
- MySQL 8.0.13+에는 첫 컬럼이 빠져도 그 값의 종류가 적을 때 쓸 수 있는 Index Skip Scan이 있다. 이 테이블처럼 첫 컬럼(user_id) 값이 다양하면 효과가 없다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 진단 | ⓐ status를 건너뛰어 아예 못 씀 ❌, ⓑ 못 씀 ⭕, ⓒ IN은 인덱스를 안 탐 ❌, ⓓ 잘 탐 ⭕ | 🔺 |
| 12/22 | 떠올리기 | user_id·status 같다 + created_at 범위 → 세 컬럼 모두 ⭕, 첫 컬럼 없으면 탐색 불가 ⭕. user_id 범위 + status 같다 → "순서대로 다 썼으니 다 활용" ❌ ([W03-P08](#w03-p08)) | 🔺 |
| 12/22 | 밤 정리 | 순서대로 써야 하고, 중간을 건너뛰거나 범위를 만나면 뒤는 탐색에 못 씀. 같다 조건을 앞에, 범위를 뒤에, 카디널리티 높은 것을 앞에, 커버링 가능 여부도 확인 ⭕. 부정 조건을 "못 쓴다"고 함 (같은 날 설명 뒤라 복습 횟수에는 넣지 않음) | ⭕ |
| 12/31 | 면접 연습 | 처음엔 "카디널리티가 높은 컬럼을 맨 앞에"라고 답함. 구체적인 예를 받고 범위 조건을 맨 뒤로 옮김 ⭕. 두 순서가 인덱스를 어떻게 읽는지 비교는 빠짐 (복습 횟수에는 넣지 않음) | 🔺 |

**오개념**
- ⓐ: 건너뛰면 **아예 못 쓰는 게 아니라 거기서 끊긴다.** 앞쪽 user_id까지는 쓴다.
- ⓒ: IN과 부정 조건(NOT IN, !=)을 헷갈렸다. IN은 인덱스를 잘 쓴다.
- (12/31) 컬럼 순서는 카디널리티보다 **조건 종류가 먼저**다. 같다 조건을 앞에, 범위 조건을 뒤에 둔다. 앞의 컬럼이 모두 같다 조건이면 합쳐서 좁히므로, 카디널리티가 높은 날짜를 뒤로 보내도 손해가 없다.
- (12/31) **커버링과 범위·정렬은 별개**다. 커버링은 필요한 컬럼이 인덱스에 다 있느냐의 문제이고, 범위 조건 때문에 어려워지는 건 뒤 컬럼의 탐색과 정렬이다.

</details>

---

<a name="w03-p03"></a>
## W03-P03. 인덱스가 있는데도 못 쓰는 경우

`created_at`에 단독 인덱스가 있다. 아래 쿼리가 인덱스를 제대로 못 쓰는 이유와 고치는 방법은? 이 밖에 인덱스가 있는데도 못 쓰는 경우는?

```sql
SELECT * FROM orders WHERE DATE(created_at) = '2026-12-21';
```

<details><summary>▶ 정답과 이유</summary>

- 컬럼에 함수를 씌우면 인덱스에 정렬된 값과 그대로 비교할 수 없어 전체를 읽는다.
- 고치는 법: 컬럼은 그대로 두고 **상수 쪽을 범위로** 바꾼다.
  ```sql
  WHERE created_at >= '2026-12-21' AND created_at < '2026-12-22'
  ```

| 경우 | 예시 | 고치는 법 |
| --- | --- | --- |
| 컬럼에 계산 | `amount * 2 > 1000` | `amount > 500` |
| 자동 형변환 | 문자열 컬럼 `phone = 01012345678` | `phone = '01012345678'` |
| 앞에 %가 붙은 LIKE | `name LIKE '%철수'` | 앞부분 일치(`'김%'`)는 가능 |
| 복합 인덱스 첫 컬럼 누락 | `WHERE status = 'PAID'` | 쿼리 패턴에 맞는 인덱스 |

- 형변환은 방향이 중요하다. 문자열 컬럼을 숫자와 비교하면 **컬럼이** 변환돼 못 쓰고, 숫자 컬럼을 문자열과 비교하면 상수가 변환돼 쓴다.
- MySQL 8.0.13+에서는 함수 결과에 거는 함수 기반 인덱스도 가능하다.

**실습 확인 (12/28)**: `idx_created (created_at)` 추가 후

| 조건 | type | key_len | rows | filtered | Extra |
| --- | --- | --- | --- | --- | --- |
| `DATE(created_at) = '2026-06-01'` | ALL | – | 996,786 | 100 | Using where |
| `created_at >= '2026-06-01' AND created_at < '2026-06-02'` | range | 5 | 1,420 | 100 | Using index condition |

- 결과 행은 같은데 읽는 양이 **약 100만 대 1,420**이다.
- 함수를 씌운 조건은 옵티마이저가 걸러질 비율을 추정하지 못해 filtered를 100으로 둔다. 믿으면 안 되는 숫자다.

**헷갈리기 쉬운 것: ORDER BY와 GROUP BY**
- 둘 다 인덱스를 **못 쓰게 만드는 조건이 아니다.** 앞 컬럼이 같다 조건으로 고정되고 정렬·그룹 기준이 인덱스 순서와 맞으면, 인덱스를 읽는 순서 그대로 정렬·그룹핑이 끝난다.
- 순서가 안 맞으면 ORDER BY는 `Using filesort`, GROUP BY는 `Using temporary`로 따로 처리한다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 진단 | 조회절에서 함수를 쓰면 인덱스를 못 탄다. 컬럼을 훼손하지 않고 비교 조건 쪽을 맞춘다(문자 비교 등). 이후 형변환, 컬럼 계산도 못 쓴다고 정리 | ⭕ |
| 12/22 | 떠올리기 | 복합 인덱스 규칙(첫 컬럼 누락, 중간 범위)과 형변환은 떠올림. "ORDER BY를 쓰면 그 뒤로 인덱스를 못 쓴다", "GROUP BY를 쓰면 못 쓴다"고 답함 ❌. 함수·계산·앞 % LIKE는 힌트 후에야 연결 | 🔺 |
| 12/22 | 밤 정리 | 공통 원리 "인덱스에 저장된 값을 그대로 비교하지 않으면 못 쓴다"와 형변환·함수·계산·앞 % LIKE까지 정리 ⭕ (같은 날이라 복습 횟수에는 넣지 않음) | ⭕ |
| 12/28 | 실습 | `DATE(created_at) = ...`는 ALL·rows 약 100만·Using where, 범위로 바꾸면 range·rows 약 1,370·filtered 100 예측 ⭕ (실제 1,420). Extra에 ICP가 붙는 것만 예측 못 함 | ⭕ |

**보완**
- 고치는 법은 문자 비교가 아니라 **범위 조건**이 정석이다.

**보완 (12/22 밤)**
- 앞 % LIKE만 이유가 다르다. 값을 바꾸는 게 아니라 앞부분을 몰라서 정렬된 인덱스에서 **시작점을 못 찾는** 것이다.

**오개념 (12/22)**
- ORDER BY·GROUP BY가 있으면 인덱스를 못 쓰는 게 아니다. 인덱스 순서와 맞으면 정렬·그룹핑까지 인덱스로 해결되고, 안 맞을 때만 `Using filesort`(정렬) 또는 `Using temporary`(그룹핑)가 생긴다.

</details>

---

<a name="w03-p04"></a>
## W03-P04. EXPLAIN의 type과 Extra

1. `EXPLAIN` 결과에서 먼저 봐야 할 칸은?
2. `type`에 나올 수 있는 값을 좋은 순서대로 말하면?
3. `Extra`에서 좋은 신호와 나쁜 신호는?

<details><summary>▶ 정답과 이유</summary>

1. `key`(고른 인덱스), `key_len`(복합 인덱스 몇 컬럼까지), `type`(읽는 방식), `rows`(예상 행 수), `filtered`(남는 비율), `Extra`(추가 작업)

2. | type | 뜻 |
   | --- | --- |
   | `const` | PK·유니크로 한 행 |
   | `eq_ref` | 조인에서 PK·유니크로 한 행씩 |
   | `ref` | 일반 인덱스로 같다 조건 |
   | `range` | 인덱스 범위 읽기 (`>=`, `BETWEEN`, `IN`) |
   | `index` | 인덱스 전체 읽기 |
   | `ALL` | 테이블 전체 읽기 |

   `range`까지는 양호, `index`와 `ALL`은 의심한다. `index`는 이름과 달리 "인덱스를 처음부터 끝까지"다.

3. | 구분 | Extra | 뜻 |
   | --- | --- | --- |
   | 좋음 | `Using index` | 커버링 인덱스 |
   | 좋음 | `Using index condition` | ICP, 테이블 가기 전에 인덱스로 거름 |
   | 좋음 | `Backward index scan` | 거꾸로 읽어 내림차순 해결 |
   | 보통 | `Using where` | 읽은 뒤 다시 거름. rows가 크면 문제 |
   | 나쁨 | `Using filesort` | 인덱스로 정렬 못 해 따로 정렬 |
   | 나쁨 | `Using temporary` | 임시 테이블 생성 (GROUP BY, DISTINCT) |

- `EXPLAIN ANALYZE`(8.0.18+)는 쿼리를 실제로 실행해 예상 rows 옆에 실제 rows와 시간을 보여 준다. 둘이 크게 다르면 통계가 틀린 것이다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 진단 | 아는 내용이 거의 없음 | ❌ |
| 12/22 | 떠올리기 | type을 묻자 처음엔 Extra 값(filesort 등)을 답함. 설명 후 type 순서(const → eq_ref → ref → range → index → ALL)와 의심 기준은 정확. Extra 나쁜 신호(filesort, temporary) ⭕, 좋은 신호는 힌트 후 Using index("커버링 인덱스"로 답함)·Using index condition만, Backward index scan은 떠올리지 못함 | 🔺 |
| 12/22 | 밤 정리 | 볼 칸을 key, key_len, rows, filtered, Extra로 답하고 **type을 빠뜨림**. key_len은 "키의 바이트"까지만(몇 컬럼까지 썼는지 보는 칸), filtered는 "걸러질 비율"로 답함(남는 비율) | 🔺 |
| 12/28 | 실습 | 인덱스 없을 때 Extra에 Using where 누락. 인덱스 추가 후 Backward index scan 대신 Using index condition 예측. 남은 조건도 정렬도 없으면 Extra가 비는 것도 예측 못 함 | 🔺 |
| 12/29 | 실습 | 커버링의 `Using where`를 "탐색을 했다는 의미"로 기억함 ❌. 설명 후 "인덱스에서 읽은 뒤 다시 걸러 냈다"로 정리. key_len에 ORDER BY 컬럼까지 포함함 ❌ | 🔺 |

**오개념**
- type(읽는 방식)과 Extra(추가 작업)를 섞었다.
- "커버링 인덱스"는 개념 이름이고, Extra에는 `Using index`로 뜬다. `Using index condition`(ICP)과 이름이 비슷하니 구분한다: condition이 없으면 인덱스만 읽고 끝, 있으면 인덱스로 먼저 거른 뒤 테이블까지 간다.
- ICP(`Using index condition`)는 **탐색에 못 쓴 조건이 남아 있을 때** 붙는다. 같다 조건으로 다 찾았으면 붙지 않는다. (12/28) 범위 읽기에서는 남은 조건이 없어도 범위 조건을 한 번 더 확인하면서 붙기도 한다. (12/29)
- 탐색을 했는지는 Extra가 아니라 **type, key, key_len**으로 본다. `Using where`는 읽어 온 행을 MySQL 서버가 조건으로 확인했다는 표시다. (12/29)
- key_len은 **WHERE로 탐색에 쓴 컬럼**만 센다. ORDER BY에만 있는 컬럼은 들어가지 않는다. (12/29)
- 인덱스 없이 읽은 행을 WHERE로 하나씩 거르면 `Using where`가 붙는다. (12/28)
- 커버링 인덱스에서 범위 조건을 확인할 때는 ICP가 아니라 `Using where; Using index`로 나온다. 테이블에 안 가니 ICP를 쓸 이유가 없어서다. 나쁜 신호가 아니다. (12/28)
- 외우는 요령: type은 범위가 좁은 것부터 넓은 것 순서로 "한 행 → 같은 값 → 범위 → 인덱스 전체 → 테이블 전체".

</details>

---

<a name="w03-p05"></a>
## W03-P05. 내림차순 정렬과 filesort

`idx_user_status_created`는 오름차순 인덱스다. 아래 쿼리의 Extra에 `Using filesort`가 나올까?

```sql
SELECT * FROM orders
WHERE user_id = 1 AND status = 'PAID'
ORDER BY created_at DESC;
```

<details><summary>▶ 정답과 이유</summary>

- **나오지 않는다.** MySQL은 인덱스를 **뒤에서부터 거꾸로** 읽을 수 있어서, Extra에 `Backward index scan`이 보인다.
- user_id와 status가 같다 조건으로 고정되면 그 안은 이미 created_at 순서라 정렬이 공짜다.
- 방향이 반대인 것만으로는 filesort가 나지 않는다. **인덱스를 읽는 순서가 원하는 정렬 순서와 다를 때** 난다.

| filesort가 나는 경우 | 예 |
| --- | --- |
| 정렬 방향이 섞임 | `ORDER BY status ASC, created_at DESC` |
| 범위 조건 **뒤** 컬럼으로 정렬 | `user_id BETWEEN 1 AND 100 ORDER BY status` |
| IN으로 여러 값을 찾은 뒤 다음 컬럼으로 정렬 | `user_id IN (1,2,3) AND status = 'PAID' ORDER BY created_at` |

- 범위 컬럼 **자기 자신**으로 정렬하면 나지 않는다. 예: `user_id BETWEEN 1 AND 100 ORDER BY user_id`
- MySQL 8.0부터는 인덱스를 만들 때 컬럼별로 `DESC`를 지정해 섞인 방향도 인덱스로 해결할 수 있다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 개념 확인 | 인덱스가 내림차순이면 안 나오지만, 반대(오름차순)면 filesort가 나올 수 있다 | ❌ |

**오개념**
- 인덱스 방향이 정렬과 반대면 filesort가 난다고 생각했다. 거꾸로 읽으면 되므로 방향이 반대인 것만으로는 나지 않는다.
- (12/29) "range면 filesort가 당연히 붙는다"가 아니다. type이 아니라 **읽는 순서와 정렬 순서가 같은지**로 판단한다.

</details>

---

<a name="w03-p06"></a>
## W03-P06. rows와 filtered로 보는 문제

어떤 쿼리의 EXPLAIN에서 `type`은 `ref`이고 `key`도 잡혀 있다. 그런데 `rows`가 50만, `filtered`가 0.1%다. 무엇이 문제이고 어떻게 고치나?

<details><summary>▶ 정답과 이유</summary>

- 인덱스를 **타긴 탔지만 그 인덱스로는 덜 걸러진** 것이다. 50만 행을 찾아 테이블까지 가서 읽은 뒤 0.1%(500행)만 남기고 버린다.
- 원인은 남은 조건 컬럼이 인덱스에 없기 때문이다. 그 컬럼을 **복합 인덱스 뒤에 붙이면** 인덱스 단계에서 바로 500행으로 줄어든다.
- 교훈: `type`이 ref라고 안심하지 말고 **rows와 filtered를 같이 본다.**

**rows와 filtered를 정확히 읽는 법**
- **rows**: 인덱스 탐색에 쓴 조건을 모두 적용한 뒤 **읽을** 예상 행 수. 결과로 나올 행 수가 아니다. 인덱스가 없으면 테이블 전체.
- **filtered**: 그렇게 읽은 행에 나머지 조건을 적용했을 때 **남는** 비율(0~100 퍼센트). 탐색에서 다 걸렀으면 100. **LIMIT은 반영하지 않는다.**
- 결과 행 수 ≈ rows × filtered / 100.
- 둘 다 추정값이다. 통계가 없는 컬럼은 같다 조건 하나당 10%로 가정하고, 진짜 값은 `EXPLAIN ANALYZE`로 본다.

**실습 확인 (12/28)**: `WHERE user_id = 123 AND status = 'PAID' ORDER BY created_at DESC LIMIT 20`

| | type | key_len | rows | filtered | Extra |
| --- | --- | --- | --- | --- | --- |
| 인덱스 전 | ALL | – | 996,786 | 1 | Using where; Using filesort |
| `idx_user_status_created` 후 | ref | 90 | 28 | 100 | Backward index scan |

- 인덱스 전 filtered는 이론상 0.0025인데 1로 나왔다. 10% × 10% 기본 가정이다.
- 인덱스 후에는 두 조건 모두 탐색에 쓰여(key_len 90 = 8 + 82) `(123, PAID)` 덩어리 약 25개만 읽고, 남은 조건이 없어 filtered 100이다.
- filesort가 있으면 맞는 행을 다 찾아 정렬해야 해서 LIMIT이 있어도 다 읽는다. 인덱스 순서로 읽으면 LIMIT 개수만큼 읽고 멈춘다.

**더 알아두기: 카디널리티**
- 카디널리티는 컬럼 값의 **종류 수**다. 값이 다양할수록 높다(user_id), 몇 가지뿐이면 낮다(status).
- 카디널리티가 **낮을수록** 하나로 찾아도 많은 행이 나와 잘 안 걸러진다. 그래서 비슷한 조건이면 카디널리티 높은 컬럼을 앞에 두는 게 보통 유리하다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 개념 확인 | 처음엔 카디널리티 문제라고 답함(높고 낮음의 방향은 헷갈림). 설명 후 "인덱스로 찾은 뒤 인덱스에 없는 조건으로 읽고 많이 버리니, 그 조건을 인덱스에 넣는다"고 정리 | 🔺 |
| 12/28 | 실습 | 처음엔 rows를 결과로 나올 행 수(25)로, filtered를 버려지는 비율(0.9975)로 계산. 인덱스 추가 후에도 user_id만으로 탐색한다고 보고 rows 100, filtered 25로 예측(두 조건 모두 탐색되면 rows 약 25, filtered 100) | 🔺 |

**오개념**
- "인덱스를 잘 탔다"로 봤다. **타긴 했지만 덜 걸러진 것**이고, 판단은 filtered로 한다.
- 카디널리티가 낮을수록 잘 안 걸러진다.
- (12/28) rows는 결과 행 수가 아니라 **읽을** 행 수, filtered는 **남는** 비율이다. 탐색에서 다 걸렀으면 filtered는 100이다.

</details>

---

<a name="w03-p07"></a>
## W03-P07. OFFSET 페이징이 느린 이유

뒤쪽 페이지로 갈수록 느려진다. 왜 그렇고 어떻게 바꾸나?

```sql
SELECT * FROM orders ORDER BY id DESC LIMIT 100000, 20;
```

<details><summary>▶ 정답과 이유</summary>

- `LIMIT 100000, 20`은 **100,020개를 읽고 앞의 10만 개를 버린다.** 뒤로 갈수록 읽고 버리는 양이 늘어난다.
- **키셋(커서) 페이징**: 마지막으로 본 id를 받아 거기서부터 읽는다. 몇 페이지째든 속도가 같다.
  ```sql
  SELECT * FROM orders WHERE id < :lastId ORDER BY id DESC LIMIT 20;
  ```
  단점은 임의의 페이지로 건너뛸 수 없다는 것이다. 정렬 컬럼이 겹칠 수 있으면 `(created_at, id) < (?, ?)`처럼 PK를 섞는다.
- 페이지 번호가 꼭 필요하면 **지연 조인**: 커버링 서브쿼리로 PK만 건너뛴 뒤 마지막 20개만 조인해 재조회한다.

**실습 확인 (12/29)**: `ORDER BY created_at DESC, id DESC`에서 10만 번째 뒤 20개

| 방식 | 읽은 행 | 테이블 재조회 | 실제 시간 |
| --- | --- | --- | --- |
| OFFSET (옵티마이저 선택: 풀스캔 + 정렬) | 테이블 1,000,000 | 0번 | 458ms |
| OFFSET (idx_created 강제) | 인덱스 100,020 | 100,020번 | 194ms |
| 지연 조인 | 인덱스 100,020 | 20번 | 27.9ms |
| 커서 | 인덱스 20 | 20번 | 5.44ms (세 번째 실행, 첫 실행은 25.3ms) |

- 인덱스 강제와 지연 조인은 인덱스에서 읽은 양이 같다. 차이는 **재조회 10만 번과 20번**이다.
- 지연 조인도 10만 개를 읽고 버리는 건 그대로라 뒤로 갈수록 느려진다. 커서는 그 과정이 없다.
- `idx_created (created_at)`에는 PK가 들어 있어 `created_at DESC, id DESC`도 정렬 없이 거꾸로 읽어 해결된다.
- 커서 시간은 실행마다 차이가 컸고, 20행치고 큰 이유는 확인하지 못했다. ICP를 끄고도 읽은 행은 20이었다.

**커서 조건에 id가 필요한 이유**

```sql
WHERE created_at < :c OR (created_at = :c AND id < :i)
ORDER BY created_at DESC, id DESC LIMIT 20
```

- `created_at < :c`만 쓰면 앞 페이지 마지막 행과 **시간이 같은 행이 누락된다.** 정렬 기준에 유일한 값(PK)을 넣어 순서를 하나로 정한다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 진단 | 오프셋이 커질수록 앞의 것을 버리는 동작이 들어가 늦어진다. 대표적으로 커서 방식을 쓴다고 들음 | ⭕ |
| 12/22 | 떠올리기 | 커서(키셋) 페이징만 떠올림. 페이지 번호가 필요할 때의 지연 조인은 떠올리지 못함 | 🔺 |
| 12/22 | 밤 정리 | OFFSET이 느린 이유 ⭕, 해결책 두 개 모두 언급. 다만 "지연 로딩"이라고 부름, 커서 페이징을 같다 조건으로 설명, 커서의 단점을 "무한 스크롤을 못 한다"고 반대로 말함 | 🔺 |
| 12/29 | 실습 | OFFSET(인덱스 사용 시) 재조회 100,020번, 지연 조인 20번 ⭕. 커서도 인덱스에서 10만 개를 읽는다고 예측 ❌ (20개). `created_at < :c`만 쓸 때의 문제를 "범위 읽기가 되어서"라고 답함 ❌ (시간이 같은 행 누락). 설명 후 정확히 정리 | 🔺 |

**오개념 (12/22 밤)**
- 이름은 **지연 조인**이다. 지연 로딩은 JPA 용어라 면접에서 헷갈리면 안 된다.
- 커서 페이징은 `id < :lastId`라는 **범위 조건**이다. 시작점으로 내려가 옆으로 20개만 읽는다.
- 커서는 무한 스크롤·다음 버튼에 맞다. 못 하는 건 **임의 페이지로 바로 가기**다.
- 지연 조인은 서브쿼리에서 PK만(커버링) 읽어 건너뛰고, 고른 20개만 조인해 행 전체를 읽는다.

**오개념 (12/29)**
- 커서는 앞의 10만 개를 읽지 않는다. 마지막 위치로 바로 내려가 20개만 읽는다.

</details>

---

<a name="w03-p08"></a>
## W03-P08. 첫 컬럼이 범위 조건일 때

`idx_user_status_created (user_id, status, created_at)`가 있다. 아래 조건은 인덱스를 어디까지 탐색에 쓰나? 이유는?

```sql
WHERE user_id BETWEEN 1 AND 100 AND status = 'PAID'
```

<details><summary>▶ 정답과 이유</summary>

- **user_id까지만** 탐색에 쓴다.
- 인덱스는 user_id로 먼저 정렬되고, **같은 user_id 안에서만** status로 정렬돼 있다. user_id가 1~100처럼 여러 값에 걸치면, status는 user_id마다 따로 정렬된 조각들이라 전체로 보면 순서가 섞인다. 그래서 범위를 만난 user_id에서 탐색이 끊긴다.
- status는 버려지지 않는다. 인덱스에 들어 있으니 테이블에 가기 전에 걸러 내는 데 쓴다(ICP, `Using index condition`).
- **핵심**: 조건을 인덱스 순서대로 썼는지보다 **범위 조건이 어디서 나오는지**가 중요하다. 범위가 나온 컬럼 다음부터는 탐색에 못 쓴다.

| 조건 | 탐색에 쓰는 컬럼 |
| --- | --- |
| `user_id = 1 AND status = 'PAID' AND created_at >= ?` | 세 컬럼 모두 (범위가 맨 끝) |
| `user_id = 1 AND status > 'A' AND created_at = ?` | user_id, status까지 |
| `user_id BETWEEN 1 AND 100 AND status = 'PAID'` | user_id까지 |

**실습 확인 (12/28)**

| 조건 | type | key_len | rows | filtered | Extra |
| --- | --- | --- | --- | --- | --- |
| `user_id = 123 AND status = 'PAID'` | ref | 90 | 28 | 100 | (없음) |
| `user_id BETWEEN 1 AND 100 AND status = 'PAID'` | range | 90 | 19,486 | 10 | Using index condition |
| `user_id = 123 AND status = 'PAID' AND created_at >= '2026-01-01'` | range | 95 | 12 | 100 | Using index condition |

- 두 번째 쿼리는 key_len이 **90인데도** status로 좁히지 못했다. MySQL이 범위의 시작점과 끝점을 `(1, 'PAID')`, `(100, 'PAID')`로 잡아 key_len이 부풀어 보일 뿐, 그 사이에는 모든 status가 섞여 있다.
- 진짜 판단은 **rows와 filtered**로 한다. status까지 탐색했다면 rows가 약 2,500이어야 하는데 2만 가까이(이론상 1만, 추정 오차)이고 filtered가 100보다 작다. 뒤 컬럼은 탐색이 아니라 ICP로 **거르기만** 했다는 뜻이다.
- ICP는 테이블까지 가는 횟수를 줄여 줄 뿐, 인덱스를 읽는 양은 줄이지 않는다.

**실습 확인 (12/29)**: `WHERE user_id BETWEEN 1 AND 100 ORDER BY status`
- range, key_len 8, rows 19,770, filtered 100, `Using index condition; Using filesort`
- status 조건이 있던 위 쿼리(key_len 90)와 rows가 거의 같다. key_len 90이어도 읽는 범위는 user_id까지였다는 증거다.
- 정렬도 같은 이유로 깨진다. status는 user_id 값 하나 안에서만 정렬돼 있어 filesort가 붙는다.

**더 알아두기**
- 이런 쿼리가 자주 쓰인다면 같다 조건 컬럼을 앞에 둔 `(status, user_id)` 순서의 인덱스가 더 잘 맞는다. **같다 조건을 앞에, 범위 조건을 뒤에.**

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/22 | 떠올리기 | 인덱스 순서대로 조건을 다 썼으니 세 컬럼 모두 활용된다 | ❌ |
| 12/22 | 밤 정리 | "범위 안을 다 읽으면서 status를 하나씩 확인해야 하는데, status가 그 범위 전체로는 정렬돼 있지 않아 순차로 읽을 수밖에 없다"고 정리 (같은 날 설명 뒤) | ⭕ |
| 12/28 | 실습 | type range·rows 약 1만 ⭕. key_len을 2로(단위는 바이트, 8), filtered를 2500으로(퍼센트라 25), Extra를 Using where로(status가 인덱스에 있으니 ICP) 예측 | 🔺 |
| 12/29 | 실습 | `BETWEEN ... ORDER BY status`를 range, key_len 8, rows 약 1만, filtered 100, filesort로 예측. 이유도 "범위까지만 타고 뒤 컬럼은 활용이 어렵다"로 정확 | ⭕ |

**오개념**
- "순서대로 썼으면 다 쓴다"고 생각했다. **범위 조건 다음 컬럼부터는 탐색에 못 쓴다.**

</details>

---

<a name="w03-p09"></a>
## W03-P09. 범위가 넓어지면 인덱스 대신 풀스캔

`idx_created (created_at)`가 있다. 각 쿼리는 인덱스(range)를 쓸까, 풀스캔(ALL)을 할까? 마지막 쿼리는 왜 다를까?

```sql
SELECT * FROM orders_big WHERE created_at >= '2026-12-01';              -- ① 약 4%
SELECT * FROM orders_big WHERE created_at >= '2026-01-01';              -- ② 약 50%
SELECT * FROM orders_big WHERE created_at >= '2025-01-01';              -- ③ 거의 전체
SELECT id, created_at FROM orders_big WHERE created_at >= '2025-01-01'; -- ④ 거의 전체, 커버링
```

<details><summary>▶ 정답과 이유</summary>

| | type | key | rows | filtered | Extra |
| --- | --- | --- | --- | --- | --- |
| ① | range | idx_created | 85,690 | 100 | Using index condition |
| ② | ALL | – | 996,786 | 50 | Using where |
| ③ | ALL | – | 996,786 | 50 | Using where |
| ④ | range | idx_created | 498,393 | 100 | Using where; Using index |

- SELECT *를 인덱스로 찾으면 행마다 클러스터드를 **다시 찾아가야** 한다(랜덤 I/O). 풀스캔은 테이블을 **순서대로** 읽는다(순차 I/O). 읽을 비율이 커지면 풀스캔이 더 싸진다.
- 흔히 말하는 경계는 **20~25%**지만, 옵티마이저는 퍼센트가 아니라 **비용**으로 판단한다. 행 크기, 버퍼 풀, 통계 정확도에 따라 경계가 움직인다. 데이터가 쌓이면서 같은 쿼리의 계획이 바뀌는 이유다.
- **커버링이면 경계가 사라진다.** ④는 거의 전체를 읽어도 다시 찾아가는 비용이 없어 인덱스를 쓴다.

**결과에서 헷갈리는 것 두 가지**
- **②와 ③의 filtered가 둘 다 50**: InnoDB는 범위 행 수를 어림잡을 때 결과가 테이블의 절반을 넘으면 **절반으로 잘라서** 돌려준다. ④의 rows 498,393이 996,786의 정확히 절반인 게 그 흔적이다. ③은 실제로 100%에 가깝다.
- **④의 Using where**: 범위 조건을 MySQL 서버 쪽에서 한 번 더 확인했다는 표시다. 커버링이라 테이블에 안 가니 ICP를 쓸 이유가 없어서 Using index condition 대신 이렇게 나온다. filtered가 100이라 나쁜 신호가 아니다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/28 | 실습 | 20%가 넘으면 풀스캔이 싸다고 보고 ①만 인덱스, ②③은 풀스캔 예측 ⭕. 결과를 보고 ③의 filtered가 왜 50인지, ④에 왜 Using where가 붙는지는 설명하지 못함 | 🔺 |

</details>

---

<a name="w03-p10"></a>
## W03-P10. IN 조건 뒤의 탐색과 정렬

`idx_user_status_created (user_id, status, created_at)`가 있다. 두 쿼리의 type, key_len, rows, Extra는? (한 사람당 PAID 약 25건)

```sql
SELECT * FROM orders_big WHERE user_id IN (1, 2, 3) AND status = 'PAID';                      -- ①
SELECT * FROM orders_big WHERE user_id IN (1, 2, 3) AND status = 'PAID' ORDER BY created_at;  -- ②
```

<details><summary>▶ 정답과 이유</summary>

| | type | key_len | rows | filtered | Extra |
| --- | --- | --- | --- | --- | --- |
| ① | range | 90 | 76 | 100 | Using index condition |
| ② | range | 90 | 76 | 100 | Using index condition; Using filesort |

- **탐색은 된다.** IN은 값이 정해져 있어 `(1, PAID)`, `(2, PAID)`, `(3, PAID)` 덩어리를 각각 찾아간다. 그래서 rows가 25 × 3이다.
- **정렬은 안 된다.** 덩어리 안은 created_at 순서지만, 이어 붙이면 덩어리마다 날짜가 처음으로 돌아간다.
- 찾아갈 덩어리가 여러 개라 type은 ref가 아니라 **range**다. BETWEEN도 range지만 rows가 1만 9천대였다. **같은 range라도 rows로 구분한다.**

| 조건 | 뒤 컬럼으로 탐색 | 뒤 컬럼으로 정렬 |
| --- | --- | --- |
| `user_id = 1` | ⭕ | ⭕ |
| `user_id IN (1, 2, 3)` | ⭕ | ❌ |
| `user_id BETWEEN 1 AND 3` | ❌ (거르기만) | ❌ |

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/29 | 실습 | rows 75, filtered 100 ⭕. type을 ref로, ②의 key_len을 95로 예측했고 filesort를 빠뜨림 | 🔺 |

</details>

---

<a name="w03-p11"></a>
## W03-P11. ORDER BY + LIMIT 때문에 인덱스를 잘못 고를 때

인덱스가 `idx_created (created_at)`뿐이다. 조건에 맞는 행은 100만 건 중 28건이다. idx_created를 거꾸로 읽는 것과 풀스캔 후 정렬 중 어느 쪽이 빠를까?

```sql
SELECT * FROM orders_big
WHERE user_id = 123 AND status = 'PAID'
ORDER BY created_at DESC LIMIT 20;
```

<details><summary>▶ 정답과 이유</summary>

| 방식 | cost (추정) | 실제 읽은 행 | 실제 시간 |
| --- | --- | --- | --- |
| idx_created 거꾸로 (옵티마이저 선택) | 1,983 | 843,929 | 1,422ms |
| 풀스캔 + 정렬 | 100,504 | 1,000,000 | **246ms** |
| (참고) `idx_user_status_created` | 9.8 | 20 | 0.29ms |

- **풀스캔이 약 6배 빠르다.** idx_created에는 user_id와 status가 없어 한 행씩 클러스터드를 다시 찾아가 확인해야 한다. 20개를 채우려고 84만 번 재조회했다.
- 옵티마이저는 정렬을 피하고 20개만 찾으면 멈출 수 있다고 보고 idx_created를 골랐다. EXPLAIN에는 작은 rows에 filesort도 없어 좋아 보이기 쉽다.
- 인덱스가 유리한지는 **최종으로 남는 행이 아니라 그 인덱스로 읽고 재조회해야 하는 행** 기준이다.
- cost는 추정값이다. 실제로 빠른지는 `EXPLAIN ANALYZE`의 actual time과 rows로 본다.
- 해결은 조건 컬럼이 앞에 있는 인덱스다.

| 조건 컬럼이 | 인덱스에서 읽는 양 | 테이블에 가는 횟수 |
| --- | --- | --- |
| 인덱스 앞쪽에 있어 탐색에 쓰임 | 적음 | 적음 |
| 인덱스에 있지만 거르기만 함 (ICP) | 많음 | 적음 |
| 인덱스에 없음 | 많음 | 많음 |

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/29 | 실습 | 남는 행이 적으니 인덱스가 유리하고 풀스캔이 느릴 것으로 예측 ❌. 결과를 본 뒤 "조건으로 못 거르고 많은 행에 랜덤 I/O가 발생해서"라고 정확히 설명 | ❌ |

</details>
