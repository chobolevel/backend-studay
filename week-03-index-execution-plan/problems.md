# 3주차 문제집: 인덱스와 실행 계획

개념 정리는 [README.md](README.md)에 있습니다. 이 문서는 **다시 풀어 보기 위한 문제집**입니다.

## 사용법

1. 문제를 읽고 **답을 먼저 말하거나 적어 봅니다.**
2. `▶ 정답과 이유`를 펼쳐 확인합니다.
3. `▶ 내 기록`을 펼쳐 예전에 어떻게 틀렸는지 비교합니다.
4. 복습 결과는 `내 기록` 표에 한 줄 추가하고, [복습 큐](../review.md)의 상태를 갱신합니다.

결과 표시: ⭕ 맞음 · 🔺 부분 정답 · ❌ 틀림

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

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 진단 | 둘 다 같은 조건으로 인덱스를 타지만 ②는 인덱스에 있는 컬럼만 조회해 커버링 인덱스가 되어 비용이 적다. 인덱스가 PK를 가지고 있어 ①은 한 번 더 찾아가야 한다 | ⭕ |
| 12/22 | 떠올리기 | 클러스터드는 PK로 찾는 실제 값이 든 테이블, 보조 인덱스 리프에는 PK가 있어 클러스터드에서 다시 찾는다. 보조 인덱스 리프에 **인덱스 컬럼 값도** 함께 있다는 점은 빠뜨림 | ⭕ |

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

**오개념**
- ⓐ: 건너뛰면 **아예 못 쓰는 게 아니라 거기서 끊긴다.** 앞쪽 user_id까지는 쓴다.
- ⓒ: IN과 부정 조건(NOT IN, !=)을 헷갈렸다. IN은 인덱스를 잘 쓴다.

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

**헷갈리기 쉬운 것: ORDER BY와 GROUP BY**
- 둘 다 인덱스를 **못 쓰게 만드는 조건이 아니다.** 앞 컬럼이 같다 조건으로 고정되고 정렬·그룹 기준이 인덱스 순서와 맞으면, 인덱스를 읽는 순서 그대로 정렬·그룹핑이 끝난다.
- 순서가 안 맞으면 ORDER BY는 `Using filesort`, GROUP BY는 `Using temporary`로 따로 처리한다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 진단 | 조회절에서 함수를 쓰면 인덱스를 못 탄다. 컬럼을 훼손하지 않고 비교 조건 쪽을 맞춘다(문자 비교 등). 이후 형변환, 컬럼 계산도 못 쓴다고 정리 | ⭕ |
| 12/22 | 떠올리기 | 복합 인덱스 규칙(첫 컬럼 누락, 중간 범위)과 형변환은 떠올림. "ORDER BY를 쓰면 그 뒤로 인덱스를 못 쓴다", "GROUP BY를 쓰면 못 쓴다"고 답함 ❌. 함수·계산·앞 % LIKE는 힌트 후에야 연결 | 🔺 |

**보완**
- 고치는 법은 문자 비교가 아니라 **범위 조건**이 정석이다.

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

**오개념**
- type(읽는 방식)과 Extra(추가 작업)를 섞었다.
- "커버링 인덱스"는 개념 이름이고, Extra에는 `Using index`로 뜬다. `Using index condition`(ICP)과 이름이 비슷하니 구분한다: condition이 없으면 인덱스만 읽고 끝, 있으면 인덱스로 먼저 거른 뒤 테이블까지 간다.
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
- `Using filesort`가 나오는 건 **정렬 방향이 섞일 때**다. 예: `ORDER BY status ASC, created_at DESC`. 앞으로 읽든 뒤로 읽든 그 순서가 안 나온다.
- MySQL 8.0부터는 인덱스를 만들 때 컬럼별로 `DESC`를 지정해 섞인 방향도 인덱스로 해결할 수 있다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 개념 확인 | 인덱스가 내림차순이면 안 나오지만, 반대(오름차순)면 filesort가 나올 수 있다 | ❌ |

**오개념**
- 인덱스 방향이 정렬과 반대면 filesort가 난다고 생각했다. 거꾸로 읽으면 되므로 **방향이 섞일 때만** filesort가 난다.

</details>

---

<a name="w03-p06"></a>
## W03-P06. rows와 filtered로 보는 문제

어떤 쿼리의 EXPLAIN에서 `type`은 `ref`이고 `key`도 잡혀 있다. 그런데 `rows`가 50만, `filtered`가 0.1%다. 무엇이 문제이고 어떻게 고치나?

<details><summary>▶ 정답과 이유</summary>

- 인덱스를 **타긴 탔지만 그 인덱스로는 덜 걸러진** 것이다. 50만 행을 찾아 테이블까지 가서 읽은 뒤 0.1%(500행)만 남기고 버린다.
- 원인은 남은 조건 컬럼이 인덱스에 없기 때문이다. 그 컬럼을 **복합 인덱스 뒤에 붙이면** 인덱스 단계에서 바로 500행으로 줄어든다.
- 교훈: `type`이 ref라고 안심하지 말고 **rows와 filtered를 같이 본다.**

**더 알아두기: 카디널리티**
- 카디널리티는 컬럼 값의 **종류 수**다. 값이 다양할수록 높다(user_id), 몇 가지뿐이면 낮다(status).
- 카디널리티가 **낮을수록** 하나로 찾아도 많은 행이 나와 잘 안 걸러진다. 그래서 비슷한 조건이면 카디널리티 높은 컬럼을 앞에 두는 게 보통 유리하다.

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 개념 확인 | 처음엔 카디널리티 문제라고 답함(높고 낮음의 방향은 헷갈림). 설명 후 "인덱스로 찾은 뒤 인덱스에 없는 조건으로 읽고 많이 버리니, 그 조건을 인덱스에 넣는다"고 정리 | 🔺 |

**오개념**
- "인덱스를 잘 탔다"로 봤다. **타긴 했지만 덜 걸러진 것**이고, 판단은 filtered로 한다.
- 카디널리티가 낮을수록 잘 안 걸러진다.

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

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/21 | 진단 | 오프셋이 커질수록 앞의 것을 버리는 동작이 들어가 늦어진다. 대표적으로 커서 방식을 쓴다고 들음 | ⭕ |
| 12/22 | 떠올리기 | 커서(키셋) 페이징만 떠올림. 페이지 번호가 필요할 때의 지연 조인은 떠올리지 못함 | 🔺 |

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

**더 알아두기**
- 이런 쿼리가 자주 쓰인다면 같다 조건 컬럼을 앞에 둔 `(status, user_id)` 순서의 인덱스가 더 잘 맞는다. **같다 조건을 앞에, 범위 조건을 뒤에.**

</details>

<details><summary>▶ 내 기록</summary>

| 날짜 | 구분 | 내 답 | 결과 |
| --- | --- | --- | --- |
| 12/22 | 떠올리기 | 인덱스 순서대로 조건을 다 썼으니 세 컬럼 모두 활용된다 | ❌ |

**오개념**
- "순서대로 썼으면 다 쓴다"고 생각했다. **범위 조건 다음 컬럼부터는 탐색에 못 쓴다.**

</details>
