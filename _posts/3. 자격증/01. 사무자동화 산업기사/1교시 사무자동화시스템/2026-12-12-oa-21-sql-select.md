---
title: "[사무자동화산업기사] 21. SQL 조회 실무"
date: 2026-12-12 09:21:00 +0900
categories:
  - 3.자격증
  - 사무자동화산업기사
  - 사무자동화시스템
tags:
  - 사무자동화산업기사
  - 사무자동화시스템
  - SQL
math: false
mermaid: false
---

이 글에서는 DML 가운데 가장 많이 쓰고 가장 많이 출제되는 **SELECT 문**을 다룹니다. 하나의 예제 데이터로 조건 검색, 정렬, 집계와 그룹, 하위 질의, 조인을 차례로 실행해 보면서 SQL 문과 실행 결과를 함께 읽는 연습을 합니다. INSERT·UPDATE·DELETE와 DDL·DCL은 20번에서 다룹니다.

| 포인트 | 핵심 질문 |
|---|---|
| 1. SELECT 문의 기본 구조 | SELECT 문은 어떤 절로 이루어지고, DISTINCT는 무엇을 하는가 |
| 2. 조건 검색 | WHERE 절에 비교·논리 연산자와 LIKE·BETWEEN·IN·IS NULL을 어떻게 쓰는가 |
| 3. 정렬 | ORDER BY로 오름차순·내림차순 정렬을 어떻게 하는가 |
| 4. 집계 함수와 그룹 | COUNT·SUM·AVG·MAX·MIN과 GROUP BY·HAVING은 어떻게 쓰는가 |
| 5. 하위 질의 | 질의 안에 질의를 넣으면 어떤 순서로 실행되는가 |
| 6. 조인 | 두 테이블을 공통 열로 어떻게 연결하는가 |

> <b style="color:#e03131">붉은 글씨</b>는 2026년 필기 기출(1·2회 문제지), 이기적 CBT 기출 20회분, 2026년 1~3회 응시 후기에서 확인한 키워드입니다. 시험 직전에는 붉은 글씨부터 외웁니다.
{: .prompt-danger }

**예제 데이터** — 이 글의 모든 예제는 다음 두 테이블을 씁니다. STUDENT는 학생(학번 sno, 이름 name, 학년 year, 학과 dept, 사는 곳 city), ENROLL은 수강 성적(학번 sno, 과목번호 cno, 과목이름 cname, 학점 grade, 점수 score)입니다. 106번 Han은 사는 곳이 비어 있고(NULL), 아무 과목도 듣지 않습니다.

STUDENT:

| sno | name | year | dept | city |
|---|---|---|---|---|
| 101 | Kim | 1 | CS | Seoul |
| 102 | Lee | 1 | EE | Incheon |
| 103 | Park | 2 | ME | Incheon |
| 104 | Choi | 2 | CS | Incheon |
| 105 | Jung | 3 | ME | Seoul |
| 106 | Han | 3 | EE | NULL |

ENROLL:

| sno | cno | cname | grade | score |
|---|---|---|---|---|
| 101 | C10 | Database | A | 92 |
| 102 | C20 | Network | A+ | 98 |
| 103 | C10 | Database | B+ | 88 |
| 103 | C20 | Network | B | 84 |
| 104 | C20 | Network | A | 94 |
| 104 | C30 | OS | B+ | 87 |
| 105 | C30 | OS | B | 81 |

![예제 데이터 STUDENT 6행과 ENROLL 7행을 학번 sno로 이은 모습: 103·104는 두 과목씩 듣고 106 Han은 수강 기록이 없으며 city가 NULL이다](/assets/img/posts/2026-12-12-oa-21-sample-data.svg){: width="700" height="350" }


# 1. SELECT 문의 기본 구조

**SELECT** 문은 테이블에서 **튜플(행)을 검색**하는 명령입니다. 기본 구조는 다음과 같으며, 대괄호 `[ ]` 안은 필요할 때만 씁니다.

```sql
SELECT [ALL | DISTINCT] column_list
FROM table_list
[WHERE condition]
[GROUP BY column_list]
[HAVING group_condition]
[ORDER BY column [ASC | DESC]];
```

| 절 | 하는 일 | 실제 처리 순서 |
|---|---|---|
| <b style="color:#e03131">FROM</b> | 검색할 테이블 지정 | 1 |
| <b style="color:#e03131">WHERE</b> | 행(튜플)에 대한 조건 — 조건에 맞는 행만 남김 | 2 |
| <b style="color:#e03131">GROUP BY</b> | 지정한 열의 값이 같은 행끼리 그룹으로 묶음 | 3 |
| **HAVING** | 그룹에 대한 조건 — 조건에 맞는 그룹만 남김 | 4 |
| <b style="color:#e03131">SELECT</b> | 출력할 열 지정 | 5 |
| **ORDER BY** | 결과를 정렬(**ASC** 오름차순, **DESC** 내림차순) | 6 |

![SELECT 문은 SELECT·FROM·WHERE·GROUP BY·HAVING·ORDER BY 순서로 쓰지만 실제로는 FROM→WHERE→GROUP BY→HAVING→SELECT→ORDER BY 순서로 처리된다](/assets/img/posts/2026-12-12-oa-21-clause-order.svg){: width="680" height="330" }

| 키워드 | 뜻 |
|---|---|
| **ALL** | 중복된 행도 모두 검색(생략하면 ALL) |
| **DISTINCT** | <b style="color:#e03131">중복된 행을 제거</b>하고 한 번씩만 검색 |
| **\*** | 모든 열 |
| **AS** | 결과 열에 별칭(새 이름)을 붙임 |

**예제 1 — 모든 열 검색.** `SELECT * FROM STUDENT;` 는 STUDENT 테이블 6행을 그대로 보여 줍니다(맨 위 예제 데이터와 같음).

**예제 2 — 일부 열만 검색.**

```sql
SELECT name, dept FROM STUDENT;
```

| name | dept |
|---|---|
| Kim | CS |
| Lee | EE |
| Park | ME |
| Choi | CS |
| Jung | ME |
| Han | EE |

**예제 3 — ALL과 DISTINCT 비교.**

```sql
SELECT dept FROM STUDENT;           -- same as SELECT ALL dept
SELECT DISTINCT dept FROM STUDENT;
```

| SELECT dept (6행) | SELECT DISTINCT dept (3행) |
|---|---|
| CS | CS |
| EE | EE |
| ME | ME |
| CS | |
| ME | |
| EE | |

DISTINCT는 중복을 지우므로 **서로 다른 값의 개수**만큼 행이 나옵니다. 예를 들어 동아리 테이블에 CS 학생 40명, EE 학생 25명, ME 학생 35명이 있다면 `SELECT dept FROM CLUB;` 은 **100행**, `SELECT DISTINCT dept FROM CLUB;` 은 **3행**입니다.

![SELECT dept는 6행을 모두 보여 주고, SELECT DISTINCT dept는 중복을 지워 CS·EE·ME 3행만 보여 준다](/assets/img/posts/2026-12-12-oa-21-distinct.svg){: width="620" height="290" }

**예제 4 — 계산식과 별칭.** C30 수강생의 점수와, 5점을 더한 점수를 bonus라는 이름으로 보여 줍니다.

```sql
SELECT sno, score, score + 5 AS bonus
FROM ENROLL
WHERE cno = 'C30';
```

| sno | score | bonus |
|---|---|---|
| 104 | 87 | 92 |
| 105 | 81 | 86 |

SELECT의 계산은 **결과에만** 반영되며 테이블의 실제 값은 바뀌지 않습니다. 실제 값을 바꾸려면 20번의 UPDATE를 씁니다.


# 2. 조건 검색

## 2.1 WHERE 절

**WHERE 절**은 검색할 행의 조건을 지정합니다. 조건에는 비교 연산자와 논리 연산자를 씁니다.

| 비교 연산자 | 뜻 | 논리 연산자 | 뜻 |
|---|---|---|---|
| `=` | 같다 | **NOT** | 조건의 반대 |
| `<>` | 같지 않다 | **AND** | 두 조건을 <b style="color:#e03131">모두</b> 만족 |
| `>`, `>=` | 크다, 크거나 같다 | **OR** | 두 조건 중 **하나라도** 만족 |
| `<`, `<=` | 작다, 작거나 같다 | | |

논리 연산자의 우선순위는 **NOT → AND → OR** 순서입니다. 문자 값은 작은따옴표로 감쌉니다(`'CS'`).

**예제 1 — 조건 하나.**

```sql
SELECT sno, name FROM STUDENT WHERE dept = 'CS';
```

| sno | name |
|---|---|
| 101 | Kim |
| 104 | Choi |

**예제 2 — AND(모두 만족).** 2학년 이상이면서 Incheon에 사는 학생입니다.

```sql
SELECT sno, name, year, city
FROM STUDENT
WHERE year >= 2 AND city = 'Incheon';
```

| sno | name | year | city |
|---|---|---|---|
| 103 | Park | 2 | Incheon |
| 104 | Choi | 2 | Incheon |

102 Lee는 Incheon에 살지만 1학년이라 빠지고, 105 Jung은 3학년이지만 Seoul에 살아 빠집니다.

**예제 3 — OR(하나라도 만족).** EE 학과이거나 3학년인 학생입니다.

```sql
SELECT sno, name, year, dept
FROM STUDENT
WHERE dept = 'EE' OR year = 3;
```

| sno | name | year | dept |
|---|---|---|---|
| 102 | Lee | 1 | EE |
| 105 | Jung | 3 | ME |
| 106 | Han | 3 | EE |

![AND는 두 조건의 교집합(103 Park, 104 Choi), OR는 두 조건의 합집합(102 Lee, 105 Jung, 106 Han)이다](/assets/img/posts/2026-12-12-oa-21-and-or-venn.svg){: width="700" height="300" }

**예제 4 — NOT과 `<>`.** `WHERE NOT dept = 'CS'` 와 `WHERE dept <> 'CS'` 는 같은 결과로, CS가 아닌 102 Lee, 103 Park, 105 Jung, 106 Han이 나옵니다.

**예제 5 — 우선순위와 괄호.** 괄호가 있으면 결과가 달라집니다.

| 조건 | 계산 순서 | 결과 |
|---|---|---|
| `dept = 'CS' OR dept = 'ME' AND year = 3` | AND 먼저: (ME이면서 3학년 = 105) OR (CS = 101, 104) | 101, 104, 105 |
| `(dept = 'CS' OR dept = 'ME') AND year = 3` | 괄호 먼저: (CS 또는 ME = 101, 103, 104, 105) 중 3학년 | 105 |

![괄호가 없으면 AND가 먼저 묶여 101·104·105가, 괄호가 있으면 OR가 먼저 묶여 105만 결과가 되는 두 조건식의 계산 트리](/assets/img/posts/2026-12-12-oa-21-precedence.svg){: width="700" height="290" }

## 2.2 LIKE·BETWEEN·IN·IS NULL

WHERE 절에서 자주 쓰는 특수 연산자 네 가지입니다.

| 연산자 | 뜻 | 예 |
|---|---|---|
| **LIKE** | 문자열 **패턴**과 일치 | `name LIKE 'K%'` |
| **BETWEEN a AND b** | **a 이상 b 이하**(양 끝 포함) | `score BETWEEN 85 AND 92` |
| **IN (값, ...)** | 목록의 값 중 **하나와 같음** | `dept IN ('CS', 'ME')` |
| **IS NULL / IS NOT NULL** | 값이 **NULL인지/아닌지** | `city IS NULL` |

**LIKE — 패턴 검색**

LIKE에서는 두 가지 **와일드카드(대표 문자)** 를 씁니다.

| 기호 | 뜻 |
|---|---|
| **%** | <b style="color:#e03131">0개 이상의 아무 문자</b>(길이 상관없음) |
| **_** | <b style="color:#e03131">정확히 1개의 아무 문자</b> |

| 패턴 | 뜻 | STUDENT에서 맞는 이름 |
|---|---|---|
| `'K%'` | K로 시작 | Kim |
| `'%n'` | n으로 끝남 | Han |
| `'%o%'` | o를 포함 | Choi |
| `'_a%'` | 두 번째 글자가 a | Park, Han |
| `'____'` | 정확히 4글자 | Park, Choi, Jung |

![다섯 가지 LIKE 패턴을 STUDENT의 여섯 이름에 맞춰 본 결과: 맞는 칸은 초록색, 패턴에 해당하는 글자는 붉은색](/assets/img/posts/2026-12-12-oa-21-like.svg){: width="700" height="330" }

**예제 1 — K로 시작하는 학생.**

```sql
SELECT * FROM STUDENT WHERE name LIKE 'K%';
```

| sno | name | year | dept | city |
|---|---|---|---|---|
| 101 | Kim | 1 | CS | Seoul |

**예제 2 — 두 번째 글자가 a인 학생.**

```sql
SELECT sno, name FROM STUDENT WHERE name LIKE '_a%';
```

| sno | name |
|---|---|
| 103 | Park |
| 106 | Han |

> 한글 이름도 같습니다. 성이 "홍"인 사람은 `LIKE '홍%'`, 이름이 정확히 세 글자이고 "홍"으로 시작하면 `LIKE '홍__'` 입니다. **%는 개수 무관, _는 한 글자**만 기억하면 됩니다.
{: .prompt-tip }

**BETWEEN — 범위 검색**

<code style="color:#e03131">BETWEEN a AND b</code> 는 <b style="color:#e03131">a 이상 b 이하</b>의 구간 조건입니다. `score BETWEEN 85 AND 92` 는 <code style="color:#e03131">score &gt;= 85 AND score &lt;= 92</code> 와 같습니다.

**예제 1 — 점수가 85점부터 92점까지인 수강 기록.**

```sql
SELECT sno, cno, score
FROM ENROLL
WHERE score BETWEEN 85 AND 92;
```

| sno | cno | score |
|---|---|---|
| 101 | C10 | 92 |
| 103 | C10 | 88 |
| 104 | C30 | 87 |

92는 끝값이지만 **포함**됩니다.

![ENROLL의 점수 일곱 개를 수직선에 놓으면 BETWEEN 85 AND 92 구간에 92·88·87 세 개가 들어가며 끝값 92도 포함된다](/assets/img/posts/2026-12-12-oa-21-between.svg){: width="680" height="240" }

**예제 2 — NOT BETWEEN.** `WHERE score NOT BETWEEN 85 AND 92` 는 85 미만이거나 92 초과인 행으로, (102, C20, 98), (103, C20, 84), (104, C20, 94), (105, C30, 81)의 4행이 나옵니다.

> BETWEEN 뒤에는 반드시 **AND**가 옵니다. `height BETWEEN 170 OR 180` 처럼 OR를 쓰면 **문법 오류**입니다. 여러 줄짜리 SQL에서 "오류가 있는 줄"을 고르는 문제에 자주 나옵니다.
{: .prompt-tip }

**IN — 목록 중 하나**

**예제 1 — CS 또는 ME 학과 학생.**

```sql
SELECT sno, name, dept
FROM STUDENT
WHERE dept IN ('CS', 'ME');
```

| sno | name | dept |
|---|---|---|
| 101 | Kim | CS |
| 103 | Park | ME |
| 104 | Choi | CS |
| 105 | Jung | ME |

이 조건은 `dept = 'CS' OR dept = 'ME'` 와 같습니다.

**예제 2 — NOT IN.** `WHERE dept NOT IN ('CS', 'ME')` 는 102 Lee와 106 Han(둘 다 EE)을 돌려줍니다.

**IS NULL — 값이 없는 행**

NULL은 "값이 없음(모름)"이므로 `=` 로 비교할 수 없습니다. 반드시 **IS NULL / IS NOT NULL** 을 씁니다.

```sql
SELECT sno, name FROM STUDENT WHERE city IS NULL;
```

| sno | name |
|---|---|
| 106 | Han |

| 조건 | 결과 |
|---|---|
| `city IS NULL` | 106 Han (1행) |
| `city IS NOT NULL` | 101~105 (5행) |
| `city = NULL` | **0행** — NULL과의 비교는 참이 되지 않음 |

![city IS NULL은 106 Han 1행, IS NOT NULL은 5행, city = NULL은 참이 되는 행이 없어 0행이다](/assets/img/posts/2026-12-12-oa-21-is-null.svg){: width="660" height="260" }

> **[기출 보충] COALESCE — NULL을 다른 값으로 바꾸어 보여 주기** — <code style="color:#e03131">COALESCE(값1, 값2, ...)</code> 는 인수를 왼쪽부터 차례로 보고 <b style="color:#e03131">NULL이 아닌 첫 번째 값</b>을 돌려주는 표준 SQL 함수입니다. 그래서 `COALESCE(열, 대체값)` 처럼 쓰면 <b style="color:#e03131">NULL을 원하는 값으로 대체</b>하여 보여 줄 수 있습니다. 같은 일을 하는 DBMS 전용 함수로 Oracle의 **NVL**, SQL Server의 **ISNULL**이 있지만, "표준 함수", "NULL이 아닌 첫 번째 값"이라는 표현이 나오면 답은 **COALESCE**입니다. 이름이 비슷한 **NULLIF(a, b)** 는 반대로 a와 b가 같으면 NULL을 돌려줍니다.
{: .prompt-info }

```sql
SELECT name, COALESCE(city, 'unknown') AS city FROM STUDENT WHERE year = 3;
```

| name | city |
|---|---|
| Jung | Seoul |
| Han | unknown |

Han의 city는 NULL이므로 두 번째 인수 'unknown'이 대신 나옵니다. `COALESCE(NULL, NULL, 'A', 'B')` 의 결과는 NULL이 아닌 첫 값인 'A'입니다.


# 3. 정렬 — ORDER BY

**ORDER BY** 절은 검색 결과를 특정 열을 기준으로 정렬합니다.

| 키워드 | 뜻 |
|---|---|
| <b style="color:#e03131">ASC</b>(Ascending) | <b style="color:#e03131">오름차순</b>(작은 값 → 큰 값, A → Z). **생략하면 ASC** |
| <b style="color:#e03131">DESC</b>(Descending) | <b style="color:#e03131">내림차순</b>(큰 값 → 작은 값, Z → A) |

**예제 1 — 점수 내림차순.**

```sql
SELECT sno, cno, score
FROM ENROLL
ORDER BY score DESC;
```

| sno | cno | score |
|---|---|---|
| 102 | C20 | 98 |
| 104 | C20 | 94 |
| 101 | C10 | 92 |
| 103 | C10 | 88 |
| 104 | C30 | 87 |
| 103 | C20 | 84 |
| 105 | C30 | 81 |

**예제 2 — 정렬 기준 두 개.** 학년은 내림차순으로 정렬하고, 학년이 같으면 이름을 오름차순으로 정렬합니다. 두 번째 기준은 **첫 번째 기준 값이 같을 때만** 쓰입니다.

```sql
SELECT name, year
FROM STUDENT
ORDER BY year DESC, name ASC;
```

| name | year |
|---|---|
| Han | 3 |
| Jung | 3 |
| Choi | 2 |
| Park | 2 |
| Kim | 1 |
| Lee | 1 |

![ORDER BY year DESC, name ASC: 학년을 3→2→1로 먼저 정렬하고, 같은 학년 안에서만 이름을 알파벳순으로 정렬한다](/assets/img/posts/2026-12-12-oa-21-order-by-two.svg){: width="620" height="260" }

시험에서는 정렬된 결과 화면을 보여 주고 "이 결과를 만든 SQL 문"을 고르게 합니다. 결과의 **첫 번째 기준 열이 어느 방향으로 늘어서는지** 먼저 보고, 그 값이 같은 행끼리 **두 번째 열의 순서**를 확인합니다.

![도서정보 6행을 ORDER BY 출간연도 ASC, 저자 ASC로 정렬하면 2023 → 2024 → 2025 순으로 늘어서고, 같은 2024년 세 권은 저자 김도윤 → 박서연 → 이하준 순이 된다](/assets/img/posts/2026-12-12-oa-21-x-order-two-keys.svg){: width="700" height="330" }

> ORDER BY는 **항상 SELECT 문의 맨 마지막**에 씁니다. "오름차순 정렬 시 생략 가능한 키워드"를 물으면 **ASC**입니다.
{: .prompt-tip }

**기출 유형 연습 — 조건과 정렬을 함께 쓰는 질의.** 테이블 하나를 주고 BETWEEN·AND 조건으로 고른 뒤 정렬하거나 개수를 세는 문제가 자주 나옵니다. WHERE로 행을 먼저 고르고, 남은 행을 ORDER BY로 늘어세운다는 처리 순서(1절)를 그대로 따라가면 됩니다.

![MEMBER 6행에 BETWEEN 400 AND 900과 ORDER BY POINT DESC를 적용하면 하은·지호·예린·민준 순, POINT >= 700의 COUNT(*)는 3, POINT >= 500 AND ID > 3은 2행이다](/assets/img/posts/2026-12-12-oa-21-x-where-between-order.svg){: width="700" height="280" }


# 4. 집계 함수와 그룹

## 4.1 집계 함수

**집계 함수(그룹 함수, Aggregate Function)** 는 여러 행의 값을 모아 **하나의 값**으로 계산합니다.

| 함수 | 하는 일 | 표현 |
|---|---|---|
| <b style="color:#e03131">COUNT</b> | 행의 **개수** | `COUNT(*)`, `COUNT(열)` |
| <b style="color:#e03131">SUM</b> | 열 값의 **합계** | `SUM(열)` |
| <b style="color:#e03131">AVG</b> | 열 값의 **평균** | `AVG(열)` |
| <b style="color:#e03131">MAX</b> | 열 값의 **최댓값** | `MAX(열)` |
| <b style="color:#e03131">MIN</b> | 열 값의 **최솟값** | `MIN(열)` |

**예제 1 — ENROLL 전체 점수의 집계.**

```sql
SELECT COUNT(*) AS cnt, SUM(score) AS total, AVG(score) AS average,
       MAX(score) AS best, MIN(score) AS worst
FROM ENROLL;
```

| cnt | total | average | best | worst |
|---|---|---|---|---|
| 7 | 624 | 89.14 | 98 | 81 |

계산 과정: 합계 = 92 + 98 + 88 + 84 + 94 + 87 + 81 = **624**, 평균 = 624 ÷ 7 ≈ **89.14** 입니다.

![ENROLL의 점수 7개에 COUNT·SUM·AVG·MAX·MIN을 적용하면 7, 624, 89.14, 98, 81 한 값씩 나온다](/assets/img/posts/2026-12-12-oa-21-aggregate.svg){: width="680" height="310" }

**예제 2 — 조건을 붙인 집계.** C20 과목만의 평균입니다.

```sql
SELECT AVG(score) FROM ENROLL WHERE cno = 'C20';
```

WHERE로 98, 84, 94 세 행만 남긴 뒤 평균을 내므로 (98 + 84 + 94) ÷ 3 = 276 ÷ 3 = **92** 입니다.

**예제 3 — COUNT(\*)와 COUNT(열)의 차이.** 집계 함수는 **NULL을 빼고** 계산합니다. 단 <b style="color:#e03131">COUNT(\*)는 행 자체를 세므로 NULL이 있어도 셉니다</b>.

```sql
SELECT COUNT(*), COUNT(city), COUNT(DISTINCT dept) FROM STUDENT;
```

| COUNT(*) | COUNT(city) | COUNT(DISTINCT dept) |
|---|---|---|
| 6 | 5 | 3 |

Han의 city가 NULL이어서 COUNT(city)는 5입니다. COUNT(DISTINCT dept)는 서로 다른 학과 CS·EE·ME의 개수입니다.

![COUNT(*)는 6, NULL을 뺀 COUNT(city)는 5, COUNT(DISTINCT dept)는 3](/assets/img/posts/2026-12-12-oa-21-count-null.svg){: width="680" height="270" }

> 집계 함수는 **WHERE 절에 쓸 수 없습니다.** `WHERE AVG(score) >= 90` 은 오류이고, 그룹의 조건은 4.2절의 **HAVING**에 씁니다. 또 "집계 함수가 아닌 것"을 고르는 문제에서 CREATE·ALTER·DROP 같은 명령어는 집계 함수가 아닙니다.
{: .prompt-tip }

## 4.2 GROUP BY와 HAVING

**GROUP BY** 는 지정한 열의 값이 **같은 행끼리 그룹**으로 묶고, 그룹마다 집계 함수를 계산합니다. **HAVING** 은 GROUP BY로 만든 <b style="color:#e03131">그룹에 대한 조건</b>을 지정하며, SUM·AVG·COUNT·MAX·MIN 같은 집계 함수와 함께 씁니다.

| 구분 | WHERE | HAVING |
|---|---|---|
| 조건 대상 | **행(튜플)** | **그룹** |
| 적용 시점 | 그룹을 묶기 **전** | 그룹을 묶은 **후** |
| 집계 함수 사용 | 불가 | **가능** |
| GROUP BY 필요 | 아니요 | 보통 GROUP BY와 함께 씀 |

**예제 1 — 과목별 수강생 수와 평균.**

```sql
SELECT cno, COUNT(*) AS cnt, AVG(score) AS avg_score
FROM ENROLL
GROUP BY cno;
```

먼저 cno 값이 같은 행끼리 묶습니다.

| 그룹 | 그룹에 속한 점수 | COUNT | AVG |
|---|---|---|---|
| C10 | 92, 88 | 2 | (92 + 88) ÷ 2 = 90 |
| C20 | 98, 84, 94 | 3 | (98 + 84 + 94) ÷ 3 = 92 |
| C30 | 87, 81 | 2 | (87 + 81) ÷ 2 = 84 |

실행 결과:

| cno | cnt | avg_score |
|---|---|---|
| C10 | 2 | 90 |
| C20 | 3 | 92 |
| C30 | 2 | 84 |

![GROUP BY cno가 ENROLL 7행을 C10·C20·C30 세 그룹으로 묶고 그룹마다 COUNT와 AVG를 계산한 결과](/assets/img/posts/2026-12-12-oa-21-group-by.svg){: width="700" height="320" }

**예제 2 — WHERE와 HAVING을 함께.** 점수가 90점 이상인 학생이 1명 이상인 과목의 과목이름별 학생 수를 구합니다.

```sql
SELECT cname, COUNT(*) AS students
FROM ENROLL
WHERE score >= 90
GROUP BY cname
HAVING COUNT(*) >= 1;
```

| 단계 | 처리 | 남는 것 |
|---|---|---|
| 1. FROM | ENROLL 7행 | 7행 |
| 2. WHERE score >= 90 | 90점 미만 행 제거 | (101, Database, 92), (102, Network, 98), (104, Network, 94) |
| 3. GROUP BY cname | 과목이름별로 묶음 | Database 그룹 1행, Network 그룹 2행 (OS는 남은 행이 없어 그룹이 없음) |
| 4. HAVING COUNT(*) >= 1 | 1명 이상인 그룹만 | Database, Network |
| 5. SELECT | 출력 | 아래 표 |

| cname | students |
|---|---|
| Database | 1 |
| Network | 2 |

![4.2절 예제 2의 처리 순서: FROM으로 7행을 읽고 WHERE로 3행을 남긴 뒤 cname별로 묶고 HAVING을 거쳐 SELECT로 출력한다](/assets/img/posts/2026-12-12-oa-21-query-order.svg){: width="700" height="300" }

**예제 3 — 평균이 90 이상인 과목.**

```sql
SELECT cno, AVG(score) AS avg_score
FROM ENROLL
GROUP BY cno
HAVING AVG(score) >= 90;
```

예제 1의 그룹 평균(C10 = 90, C20 = 92, C30 = 84) 중 90 이상만 남습니다.

| cno | avg_score |
|---|---|
| C10 | 90 |
| C20 | 92 |

![HAVING AVG(score) >= 90이 그룹 평균 90·92·84 가운데 C10·C20 그룹만 남기는 모습](/assets/img/posts/2026-12-12-oa-21-having.svg){: width="660" height="220" }

> GROUP BY를 쓰면 SELECT 절에는 **GROUP BY에 쓴 열**과 **집계 함수**만 올 수 있습니다. 예제 1에서 `SELECT cno, sno, COUNT(*)` 처럼 sno를 넣으면, 한 그룹 안에 sno가 여러 개라 무엇을 보여 줄지 정할 수 없어 오류가 납니다.
{: .prompt-tip }

**기출 유형 연습 — 결과 레코드 수 세기.** "결과 레코드가 3개인 질의는?"처럼 물으면, GROUP BY 열의 **서로 다른 값의 개수**가 곧 결과 행 수입니다. 여기에 WHERE가 있으면 먼저 행을 지운 뒤 묶고, HAVING이 있으면 묶은 뒤 그룹을 지웁니다.

![판매현황 8행에 대해 GROUP BY 부서는 3행, GROUP BY 성별은 2행, HAVING COUNT(*) >= 3은 영업부 1행, WHERE 판매액 >= 1000000 뒤 GROUP BY 부서는 2행이 된다](/assets/img/posts/2026-12-12-oa-21-x-groupby-rowcount.svg){: width="720" height="366" }

부서별 합계에 조건을 거는 문제도 같은 방법으로 풉니다. 그룹마다 합계를 먼저 계산해 적어 두고, HAVING 조건과 비교합니다.

![SALES 7행을 DEPT별로 묶으면 A 330, B 340, C 170이고, HAVING SUM(AMOUNT) >= 300을 통과하는 A와 B만 결과에 남는다](/assets/img/posts/2026-12-12-oa-21-x-having-sum.svg){: width="700" height="370" }


# 5. 하위 질의

**하위 질의(Sub Query)** 는 SELECT 문 안에 들어 있는 또 하나의 SELECT 문입니다. <b style="color:#e03131">안쪽 질의를 먼저 수행</b>하고, 그 결과값을 바깥 질의의 WHERE 절 조건에 넣어 사용합니다.

| 하위 질의의 결과 | 바깥에서 쓰는 연산자 |
|---|---|
| 값이 **여러 개**(여러 행) | `IN`, `NOT IN` |
| 값이 **하나**(1행 1열) | `=`, `>`, `<` 등 비교 연산자 |
| 결과가 **있는지 없는지** | `EXISTS`, `NOT EXISTS` |

**예제 1 — IN.** C20 과목을 수강한 학생의 이름을 구합니다.

```sql
SELECT name FROM STUDENT
WHERE sno IN (SELECT sno FROM ENROLL WHERE cno = 'C20');
```

| 단계 | 실행되는 질의 | 결과 |
|---|---|---|
| 1. 안쪽 질의 | `SELECT sno FROM ENROLL WHERE cno = 'C20'` | 102, 103, 104 |
| 2. 바깥 질의로 대치 | `SELECT name FROM STUDENT WHERE sno IN (102, 103, 104)` | 아래 표 |

| name |
|---|
| Lee |
| Park |
| Choi |

![안쪽 질의가 먼저 102·103·104를 돌려주고, 바깥 질의가 그 값을 IN 목록으로 받아 Lee·Park·Choi를 찾는다](/assets/img/posts/2026-12-12-oa-21-subquery-in.svg){: width="700" height="240" }

**예제 2 — NOT IN.** 아무 과목도 수강하지 않은 학생을 구합니다.

```sql
SELECT sno, name FROM STUDENT
WHERE sno NOT IN (SELECT sno FROM ENROLL);
```

안쪽 질의는 ENROLL의 학번 101, 102, 103, 104, 105를 돌려주고, STUDENT에서 이 목록에 없는 학생만 남습니다.

| sno | name |
|---|---|
| 106 | Han |

**예제 3 — 비교 연산자.** 전체 평균보다 점수가 높은 수강 기록을 구합니다.

```sql
SELECT sno, cno, score FROM ENROLL
WHERE score > (SELECT AVG(score) FROM ENROLL);
```

안쪽 질의의 결과는 **89.14** 하나이므로 `>` 로 비교할 수 있습니다. 바깥 질의는 `WHERE score > 89.14` 가 됩니다.

| sno | cno | score |
|---|---|---|
| 101 | C10 | 92 |
| 102 | C20 | 98 |
| 104 | C20 | 94 |

**예제 4 — 하위 질의를 두 번 겹치기.** 최고 점수를 받은 학생의 이름을 구합니다.

```sql
SELECT name FROM STUDENT
WHERE sno = (SELECT sno FROM ENROLL
             WHERE score = (SELECT MAX(score) FROM ENROLL));
```

| 단계 | 결과 |
|---|---|
| 1. 가장 안쪽: `SELECT MAX(score) FROM ENROLL` | 98 |
| 2. 가운데: `SELECT sno FROM ENROLL WHERE score = 98` | 102 |
| 3. 바깥: `SELECT name FROM STUDENT WHERE sno = 102` | **Lee** |

![세 겹의 질의를 안쪽부터 풀면 MAX가 98, 98점의 학번이 102, 102번의 이름이 Lee가 된다](/assets/img/posts/2026-12-12-oa-21-subquery-nested.svg){: width="700" height="270" }

> 하위 질의는 **안쪽부터** 풀고, 그 결과를 괄호 자리에 **값으로 바꿔 넣어** 읽으면 됩니다. 결과가 여러 개인데 `=` 를 쓰면 오류이므로, 여러 값일 때는 **IN**을 씁니다.
{: .prompt-tip }

**기출 유형 연습 — 두 테이블과 하위 질의.** 시험에서는 테이블 두 개와 하위 질의를 주고 최종 값을 묻습니다. 안쪽 질의의 결과를 먼저 찾아 괄호 자리에 적어 넣으면 바깥 질의는 단순한 WHERE 검색이 됩니다.

![도서 테이블에서 책명이 자료구조인 책번호 2102를 안쪽 질의로 먼저 찾고, 바깥 질의가 도서가격 테이블에서 책번호 2102의 가격 21000을 돌려준다](/assets/img/posts/2026-12-12-oa-21-x-subquery-steps.svg){: width="700" height="330" }


# 6. 조인(JOIN)

**조인(JOIN)** 은 두 개 이상의 테이블을 **공통 열**로 연결하여 하나의 결과로 검색하는 것입니다. 이름은 STUDENT에, 점수는 ENROLL에 있으므로 "학생 이름과 점수"를 함께 보려면 두 테이블을 학번(sno)으로 연결해야 합니다.

| 조인 종류 | 뜻 |
|---|---|
| **동등 조인(Equi Join)** | 공통 열의 값이 <b style="color:#e03131">같은 행끼리</b> 연결(`=` 조건). 가장 흔한 조인 |
| **자연 조인(Natural Join)** | 동등 조인에서 **중복되는 공통 열을 하나만** 남긴 것 |
| **외부 조인(Outer Join)** | 짝이 없는 행도 버리지 않고 <b style="color:#e03131">NULL로 채워</b> 함께 보여 줌(LEFT·RIGHT·FULL) |
| **교차 조인(Cross Join)** | 조인 조건 없이 <b style="color:#e03131">모든 행을 모든 행과</b> 짝지음(카티션 곱) |
| **셀프 조인(Self Join)** | 한 테이블을 자기 자신과 조인 |

![INNER·LEFT OUTER·RIGHT OUTER·FULL OUTER 조인이 두 테이블에서 남기는 부분을 원으로 비교한 그림](/assets/img/posts/2026-12-12-oa-21-join-venn.svg){: width="700" height="270" }

조인 조건을 쓰는 방법은 두 가지가 있고 결과는 같습니다.

```sql
-- 1) WHERE clause
SELECT S.name, E.cname, E.score
FROM STUDENT S, ENROLL E
WHERE S.sno = E.sno;

-- 2) JOIN ... ON
SELECT S.name, E.cname, E.score
FROM STUDENT S INNER JOIN ENROLL E ON S.sno = E.sno;
```

`STUDENT S` 의 S는 테이블 **별칭**입니다. sno는 두 테이블에 모두 있으므로 `S.sno`, `E.sno` 처럼 **어느 테이블의 열인지 밝혀야** 합니다.

STUDENT와 ENROLL을 학번으로 동등 조인한 중간 결과는 다음과 같습니다. ENROLL에 없는 106 Han은 짝이 없어 빠집니다.

| S.sno | name | dept | cno | cname | score |
|---|---|---|---|---|---|
| 101 | Kim | CS | C10 | Database | 92 |
| 102 | Lee | EE | C20 | Network | 98 |
| 103 | Park | ME | C10 | Database | 88 |
| 103 | Park | ME | C20 | Network | 84 |
| 104 | Choi | CS | C20 | Network | 94 |
| 104 | Choi | CS | C30 | OS | 87 |
| 105 | Jung | ME | C30 | OS | 81 |

**예제 1 — 조인 조건 + 검색 조건.** CS 학과이면서 이름이 Choi인 학생이 수강한 과목번호와 과목이름을 구합니다.

```sql
SELECT E.cno, E.cname
FROM STUDENT S, ENROLL E
WHERE S.sno = E.sno AND S.dept = 'CS' AND S.name = 'Choi';
```

위 중간 결과에서 dept가 CS이고 name이 Choi인 행만 남깁니다.

| cno | cname |
|---|---|
| C20 | Network |
| C30 | OS |

> 조건이 **모두** 맞아야 하면 AND, **하나만** 맞아도 되면 OR입니다. 조인 문제에서는 `S.sno = E.sno`(조인 조건)와 검색 조건을 **AND**로 잇습니다.
{: .prompt-tip }

같은 이름의 학생이 두 명 있을 때 학과 조건을 빼면 엉뚱한 과목까지 결과에 섞입니다. 기출에서는 결과 표를 보여 주고 이를 만드는 WHERE 절을 고르게 합니다.

![R1의 학번 11 서지우(정보통신)와 R2를 학번으로 이으면 K10 자료구조, K30 네트워크 두 행이 결과가 되고, 학과가 경영인 13번 서지우는 빠진다](/assets/img/posts/2026-12-12-oa-21-x-join-where-result.svg){: width="700" height="380" }

**예제 2 — INNER JOIN ... ON.** ME 학과 학생의 이름·과목이름·점수를 구합니다.

```sql
SELECT S.name, E.cname, E.score
FROM STUDENT S INNER JOIN ENROLL E ON S.sno = E.sno
WHERE S.dept = 'ME';
```

| name | cname | score |
|---|---|---|
| Park | Database | 88 |
| Park | Network | 84 |
| Jung | OS | 81 |

**예제 3 — 조인 + 그룹.** 학과별 평균 점수를 구합니다.

```sql
SELECT S.dept, AVG(E.score) AS avg_score
FROM STUDENT S, ENROLL E
WHERE S.sno = E.sno
GROUP BY S.dept;
```

| dept | 그룹에 속한 점수 | avg_score |
|---|---|---|
| CS | 92, 94, 87 | 273 ÷ 3 = 91 |
| EE | 98 | 98 |
| ME | 88, 84, 81 | 253 ÷ 3 ≈ 84.33 |

EE의 Han은 수강 기록이 없어 조인에서 빠졌으므로 EE 평균은 Lee의 98 하나로 계산됩니다.

**예제 4 — 왼쪽 외부 조인.** 수강 기록이 없는 학생까지 모두 보여 줍니다.

```sql
SELECT S.name, E.cno
FROM STUDENT S LEFT OUTER JOIN ENROLL E ON S.sno = E.sno;
```

| name | cno |
|---|---|
| Kim | C10 |
| Lee | C20 |
| Park | C10 |
| Park | C20 |
| Choi | C20 |
| Choi | C30 |
| Jung | C30 |
| Han | **NULL** |

동등 조인(7행)과 달리, 왼쪽 테이블(STUDENT)의 Han이 **NULL과 짝지어** 남아 8행이 됩니다.

![STUDENT와 ENROLL을 sno로 연결하면 INNER JOIN은 짝이 없는 Han이 빠져 7행, LEFT OUTER JOIN은 Han이 NULL과 짝지어 남아 8행이 된다](/assets/img/posts/2026-12-12-oa-21-join-compare.svg){: width="700" height="300" }

**기출 유형 연습 — INNER JOIN 결과 행 수.** 왼쪽 테이블의 행마다 오른쪽에서 짝이 몇 개인지 세어 더합니다. 짝이 없는 행은 양쪽 모두 결과에서 빠지고, 한 행에 짝이 둘이면 두 행이 나옵니다.

![EMP 5행과 DEPT 3행을 DID로 INNER JOIN하면 DID 10 두 명과 DID 20 두 명이 짝지어 4행이 되고, 짝이 없는 DID 30과 DID 40은 빠진다](/assets/img/posts/2026-12-12-oa-21-x-inner-join-count.svg){: width="700" height="330" }

**[참고] 조인 조건을 빠뜨리면** — `SELECT * FROM STUDENT, ENROLL;` 처럼 조인 조건 없이 두 테이블을 나열하면 **교차 조인(카티션 곱)** 이 되어 STUDENT 6행 × ENROLL 7행 = **42행**이 나옵니다. Kim이 남의 성적과도 모두 짝지어지므로 의미 없는 결과입니다.

![STUDENT 6행과 ENROLL 7행의 모든 짝 42칸 가운데 S.sno = E.sno를 만족하는 7칸만 동등 조인 결과가 된다](/assets/img/posts/2026-12-12-oa-21-cross-join.svg){: width="700" height="330" }

**[참고] SQL 집합 연산자** — 조인이 테이블을 **옆으로** 붙인다면, 집합 연산자는 두 SELECT 문의 결과를 **위아래로** 합치거나 비교합니다. 두 SELECT 문의 열 개수와 자료형이 같아야 합니다(19번의 합병 가능 조건).

| 연산자 | 결과 | 관계 대수(19번) |
|---|---|---|
| <b style="color:#e03131">UNION</b> | 두 결과를 합치고 <b style="color:#e03131">중복 행은 한 번만</b> 출력 | 합집합 ∪ |
| <b style="color:#e03131">UNION ALL</b> | 두 결과를 <b style="color:#e03131">중복 행까지 모두</b> 출력 | — |
| <b style="color:#e03131">INTERSECT</b> | 두 결과에 <b style="color:#e03131">공통으로 있는 행만</b> 출력 | 교집합 ∩ |
| <b style="color:#e03131">EXCEPT</b>(Oracle은 MINUS) | 첫 번째 결과에서 두 번째 결과에 있는 행을 뺀 <b style="color:#e03131">차집합</b>. 첫 번째 결과의 행 수보다 많아질 수 없음 | 차집합 − |

UNION은 **교차곱(카티션 곱)이 아닙니다.** 공통 행이 많을수록 UNION의 결과 행 수는 줄어듭니다.

- 예: CS 학과 학번 {101, 104}와 C20 과목 수강 학번 {102, 103, 104}를 각각 SELECT하여 연산하면 다음과 같습니다.

```sql
SELECT sno FROM STUDENT WHERE dept = 'CS'
UNION
SELECT sno FROM ENROLL WHERE cno = 'C20';
```

| 연산 | 결과 학번 | 행 수 |
|---|---|---|
| UNION | 101, 102, 103, 104 | 4 |
| UNION ALL | 101, 104, 102, 103, 104 | 5 |
| INTERSECT | 104 | 1 |
| EXCEPT | 101 | 1 |

![CS 학과 학번 {101, 104}와 C20 수강 학번 {102, 103, 104}에 UNION·UNION ALL·INTERSECT·EXCEPT를 적용한 결과](/assets/img/posts/2026-12-12-oa-21-set-ops.svg){: width="700" height="290" }


# 7. 기출 유형 분석

기출 20회분(1,200문항) 가운데 이 강의 범위에서 **41문항**이 나왔습니다. 가장 많이 나온 것은 **집계 함수·COUNT(\*)와 GROUP BY·HAVING(각 6문항)** 입니다. 41문항 가운데 12문항이 테이블 그림을 주고 실행 결과를 묻는 문제였습니다.

| 출제 주제 | 문항 수 | 주로 묻는 방식 | 핵심 포인트 |
|---|---|---|---|
| <b style="color:#e03131">집계 함수·COUNT(\*)</b> | 6 | 구분·명령어·그림 | 집계 함수는 **COUNT·SUM·AVG·MAX·MIN**(TOT·CREATE는 아님), COUNT(\*)는 **행 수 하나**를 돌려줌 |
| <b style="color:#e03131">GROUP BY·HAVING</b> | 6 | 그림·명령어·비교 | 그룹 조건은 **HAVING**, WHERE는 **그룹화 전** 행 조건, 결과 행 수 = **남은 그룹 수** |
| <b style="color:#e03131">조인(내부·외부·교차)</b> | 5 | 정의·그림 | INNER JOIN은 **짝이 맞는 행만**, LEFT OUTER는 **왼쪽 전부**(없으면 NULL), 교차 조인은 **카티션 곱** |
| <b style="color:#e03131">WHERE 조건(AND·BETWEEN)과 결과</b> | 5 | 그림·명령어·구분 | BETWEEN a AND b는 **양 끝 포함**, AND는 **두 조건 모두** 만족 |
| <b style="color:#e03131">ORDER BY(ASC·DESC·다중 정렬)</b> | 4 | 명령어·그림 | 내림차순 **DESC**, 생략하면 ASC, 두 번째 기준은 **첫 기준 값이 같을 때만** 적용 |
| <b style="color:#e03131">집합 연산(UNION·UNION ALL·INTERSECT)</b> | 4 | 정의 | UNION은 **중복 제거**, UNION ALL은 **중복 포함**, INTERSECT는 **공통 행만** |
| <b style="color:#e03131">DISTINCT·SELECT 절 예약어</b> | 4 | 구분·정의 | DISTINCT는 **SELECT 바로 뒤**에 써서 중복 행 제거(WHERE에 쓰지 않음), ORDER BY는 HAVING 없이도 사용 |
| <b style="color:#e03131">LIKE 와일드카드(_·%)</b> | 3 | 명령어·그림 | `_` = **정확히 한 글자**, `%` = **0개 이상**. '김'으로 시작하는 3글자는 `'김__'`, 두 번째 글자가 A는 `'_A%'` |
| COALESCE | 2 | 정의 | 인수 중 **NULL이 아닌 첫 번째 값** 반환, NULL을 **대체값**으로 바꿀 때 사용 |
| 하위 질의(서브쿼리) | 2 | 그림·정의 | **안쪽 질의부터** 풀어 값으로 바꿔 넣음 |

> **기출에서 자주 걸리는 함정**
> - `WHERE SUM(판매액) >= 200` 처럼 집계 함수를 WHERE에 쓴 보기는 오류입니다. 집계 조건은 GROUP BY 뒤의 HAVING에 씁니다.
> - "중복을 없애려면 WHERE 절에 DISTINCT"는 틀린 문장입니다. DISTINCT의 자리는 SELECT 바로 뒤입니다.
> - BETWEEN 결과 문제는 경계값(500, 999 등)을 가진 행이 일부러 들어 있습니다. 양 끝을 포함해서 셉니다.
> - INNER JOIN 행 수 문제에서 한쪽에 같은 키가 두 번 나오면 결과도 두 행입니다. 짝 없는 행은 빼고 셉니다.
{: .prompt-warning }


# 8. 확인 문제

> **1.** CLUB 테이블에 CS 학과 학생 30명, EE 학과 학생 20명, ME 학과 학생 30명의 정보가 있다(dept 열은 학과명). 다음 두 SQL 문의 실행 결과 행 수는? (단답형)
>
>    ⓐ `SELECT dept FROM CLUB;`  
>    ⓑ `SELECT DISTINCT dept FROM CLUB;`
{: .prompt-tip }

**정답과 해설:** **ⓐ 80, ⓑ 3** ⓐ는 중복을 포함해 모든 행(30 + 20 + 30)을 보여 주고, ⓑ는 중복을 제거해 서로 다른 학과 3개만 보여 준다(1절).

> **2.** player 테이블에 name, team_id, height 열이 있다. 다음 SQL 문에서 문법 오류가 있는 줄은?
>
>    (1) `SELECT name, height`  
>    (2) `FROM player`  
>    (3) `WHERE team_id = 'Korea'`  
>    (4) `AND height BETWEEN 175 OR 185;`
>
>    ① (1)  
>    ② (2)  
>    ③ (3)  
>    ④ (4)
{: .prompt-tip }

**정답과 해설:** **④** BETWEEN은 `BETWEEN 175 AND 185` 처럼 반드시 AND와 함께 쓴다(2.2절).

> **3.** 이름(name)의 **두 번째 글자가 o**인 행을 찾는 조건으로 옳은 것은?  
>    ① `name LIKE 'o%'`  
>    ② `name LIKE '%o'`  
>    ③ `name LIKE '_o%'`  
>    ④ `name LIKE '%o%'`
{: .prompt-tip }

**정답과 해설:** **③** `_` 는 정확히 한 글자, `%` 는 0개 이상의 글자이다. ①은 o로 시작, ②는 o로 끝남, ④는 o를 포함하는 조건이다(2.2절).

> **4.** `score BETWEEN 70 AND 80` 과 같은 조건은?  
>    ① `score > 70 AND score < 80`  
>    ② `score >= 70 AND score <= 80`  
>    ③ `score >= 70 OR score <= 80`  
>    ④ `score > 70 OR score < 80`
{: .prompt-tip }

**정답과 해설:** **②** BETWEEN은 양 끝값을 포함하는 "이상·이하" 조건이며 AND로 연결된다(2.2절).

> **5.** 전화번호(phone)가 입력되지 않은 회원을 찾는 WHERE 절로 옳은 것은?  
>    ① `WHERE phone = NULL`  
>    ② `WHERE phone IS NULL`  
>    ③ `WHERE phone = ''`  
>    ④ `WHERE phone LIKE NULL`
{: .prompt-tip }

**정답과 해설:** **②** NULL은 `=` 로 비교할 수 없고 IS NULL로 검사한다. ①은 어떤 행도 돌려주지 않는다(2.2절).

> **6.** ORDER BY 절에서 정렬 방식을 생략했을 때 적용되는 정렬은?  
>    ① 내림차순(DESC)  
>    ② 오름차순(ASC)  
>    ③ 입력 순서  
>    ④ 무작위
{: .prompt-tip }

**정답과 해설:** **②** 정렬 방식을 생략하면 기본값인 ASC(오름차순)로 정렬된다(3절).

> **7.** 다음 중 SQL의 집계 함수가 **아닌** 것은?  
>    ① SUM  
>    ② MAX  
>    ③ DROP  
>    ④ COUNT
{: .prompt-tip }

**정답과 해설:** **③** DROP은 구조를 삭제하는 DDL 명령이다. 집계 함수는 COUNT·SUM·AVG·MAX·MIN이다(4.1절).

> **8.** GROUP BY 절로 묶은 **그룹에 대한 조건**을 지정하며 집계 함수와 함께 쓰는 절은?  
>    ① WHERE  
>    ② HAVING  
>    ③ ORDER BY  
>    ④ DISTINCT
{: .prompt-tip }

**정답과 해설:** **②** WHERE는 행에 대한 조건이고 집계 함수를 쓸 수 없다. 그룹의 조건은 HAVING에 쓴다(4.2절).

> **9.** 테이블 EMP(dept, score)에 다음 7개 행이 있다. `SELECT dept, AVG(score) FROM EMP GROUP BY dept HAVING AVG(score) >= 80;` 의 결과로 나오는 dept는?
>
>    (Sales, 70), (Sales, 90), (HR, 60), (HR, 80), (IT, 85), (IT, 95), (IT, 75)
>
>    ① Sales, IT  
>    ② IT  
>    ③ HR  
>    ④ Sales, HR, IT
{: .prompt-tip }

**정답과 해설:** **①** 그룹별 평균은 Sales (70 + 90) ÷ 2 = 80, HR (60 + 80) ÷ 2 = 70, IT (85 + 95 + 75) ÷ 3 = 85이다. 80 이상(80 포함)은 Sales와 IT이다(4.2절).

> **10.** 이 글의 예제 데이터에서 다음 SQL 문의 실행 결과는?
>
>    `SELECT name FROM STUDENT WHERE sno IN (SELECT sno FROM ENROLL WHERE cno = 'C30');`
>
>    ① Kim, Park  
>    ② Choi, Jung  
>    ③ Lee, Park, Choi  
>    ④ Han
{: .prompt-tip }

**정답과 해설:** **②** 안쪽 질의가 C30 수강생의 학번 104, 105를 돌려주고, 바깥 질의가 그 학번의 이름 Choi, Jung을 검색한다(5절).

> **11.** 4행인 테이블 A와 5행인 테이블 B에 대해 조인 조건 없이 `SELECT * FROM A, B;` 를 실행하면 결과는 몇 행인가?  
>    ① 4  
>    ② 5  
>    ③ 9  
>    ④ 20
{: .prompt-tip }

**정답과 해설:** **④** 조인 조건이 없으면 모든 행끼리 짝짓는 카티션 곱이 되어 4 × 5 = 20행이다(6절 참고).

> **12.** MEMBER 테이블에 5개 행이 있고, 그중 2개 행의 phone 값이 NULL이다. `SELECT COUNT(*), COUNT(phone) FROM MEMBER;` 의 결과는?  
>    ① 5, 5  
>    ② 5, 3  
>    ③ 3, 3  
>    ④ 3, 5
{: .prompt-tip }

**정답과 해설:** **②** COUNT(\*)는 NULL과 상관없이 행 수 5를 세고, COUNT(phone)는 NULL을 빼고 3을 센다(4.1절).

**▶ 2026년 1·2회 기출 변형 문제**

> **13.** (2026-1회 기출 변형) WHERE 절의 `price BETWEEN 100 AND 200` 과 같은 의미의 조건은?  
>    ① `price > 100 AND price < 200`  
>    ② `price >= 100 OR price <= 200`  
>    ③ `price >= 100 AND price <= 200`  
>    ④ `price > 100 AND price <= 200`
{: .prompt-tip }

**정답과 해설:** **③** BETWEEN은 양 끝값을 포함하는 이상·이하 조건을 AND로 묶은 것이다(2.2절).

> **14.** (2026-1회 기출 변형) SQL의 집계 함수가 **아닌** 것은?  
>    ① ALTER  
>    ② MIN  
>    ③ MAX  
>    ④ SUM
{: .prompt-tip }

**정답과 해설:** **①** ALTER는 테이블 구조를 바꾸는 DDL 명령이다. 집계 함수는 COUNT·SUM·AVG·MAX·MIN이다(4.1절).

> **15.** (2026-2회 기출 변형) 다음 SELECT 문의 빈칸 ㉠~㉣에 들어갈 내용으로 옳게 짝지은 것은?
>
>    `SELECT (㉠) FROM (㉡) WHERE (㉢) GROUP BY (㉣);`
>
>    ① ㉠ 테이블, ㉡ 열 이름, ㉢ 조건, ㉣ 그룹 기준 열  
>    ② ㉠ 열 이름, ㉡ 조건, ㉢ 테이블, ㉣ 정렬 기준 열  
>    ③ ㉠ 조건, ㉡ 테이블, ㉢ 열 이름, ㉣ 그룹 기준 열  
>    ④ ㉠ 열 이름, ㉡ 테이블, ㉢ 조건, ㉣ 그룹 기준 열
{: .prompt-tip }

**정답과 해설:** **④** SELECT 뒤에는 출력할 열, FROM 뒤에는 테이블, WHERE 뒤에는 조건, GROUP BY 뒤에는 그룹으로 묶을 열이 온다(1절).

> **16.** (2026-2회 기출 변형) EMP 테이블에서 부서(dept)가 'Sales'인 사원만 골라 이름(name)과 급여(salary)를 급여가 **높은 순**으로 출력하는 SQL 문으로 옳은 것은?  
>    ① `SELECT name, salary FROM EMP WHERE dept = 'Sales' ORDER BY salary ASC;`  
>    ② `SELECT name, salary FROM EMP WHERE dept = 'Sales' ORDER BY salary DESC;`  
>    ③ `SELECT name, salary FROM EMP ORDER BY salary DESC;`  
>    ④ `SELECT * FROM EMP WHERE dept = 'Sales' ORDER BY salary DESC;`
{: .prompt-tip }

**정답과 해설:** **②** 높은 순은 DESC(내림차순)이다. ①은 오름차순, ③은 부서 조건이 없고, ④는 모든 열을 출력한다(3절).

> **17.** (2026-2회 기출 변형) SQL 집합 연산자에 대한 설명으로 옳지 **않은** 것은?  
>    ① UNION ALL은 두 SELECT 결과를 중복 행까지 모두 출력한다.  
>    ② INTERSECT는 두 SELECT 결과에 공통으로 있는 행만 출력한다.  
>    ③ EXCEPT는 첫 번째 결과에서 두 번째 결과에 있는 행을 빼므로 첫 번째 결과보다 행이 많아질 수 없다.  
>    ④ UNION은 두 결과의 모든 행을 서로 짝지은 교차곱을 만들므로 공통 행 수와 관계없다.
{: .prompt-tip }

**정답과 해설:** **④** UNION은 합집합이며 중복 행을 한 번만 출력한다. 교차곱은 카티션 곱(교차 조인)이다(6절 [참고]).

**▶ 기출 20회분 변형 문제**

> **18.** `COALESCE(NULL, NULL, '서울', '부산')` 의 결과는?  
>    ① NULL  
>    ② '서울'  
>    ③ '부산'  
>    ④ '서울부산'
{: .prompt-tip }

**정답과 해설:** **②** COALESCE는 인수를 왼쪽부터 보고 NULL이 아닌 첫 번째 값을 돌려준다. 그래서 열 값이 NULL일 때 대체값을 보여 주는 데 쓴다(2.2절 [기출 보충]).

> **19.** EMP 테이블의 DID 값이 10, 10, 20, 30, 30, 40인 6개 행이 있고, DEPT 테이블의 DID 값은 10, 30, 50의 3개이다. `SELECT * FROM EMP E INNER JOIN DEPT D ON E.DID = D.DID;` 의 결과 행 수는?  
>    ① 2  
>    ② 3  
>    ③ 4  
>    ④ 6
{: .prompt-tip }

**정답과 해설:** **③** DID 10인 사원 2명과 DID 30인 사원 2명이 각각 짝을 찾아 4행이다. DID 20·40인 사원과 DID 50인 부서는 짝이 없어 빠진다(6절).

> **20.** ORDERS(CUST, AMT) 테이블에 (K1, 100), (K2, 250), (K1, 180), (K3, 90), (K2, 40), (K3, 200), (K1, 30)의 7개 행이 있다. `SELECT CUST FROM ORDERS GROUP BY CUST HAVING SUM(AMT) > 290;` 의 결과는?  
>    ① K1  
>    ② K1, K2  
>    ③ K2, K3  
>    ④ K1, K2, K3
{: .prompt-tip }

**정답과 해설:** **①** 합계는 K1 = 100 + 180 + 30 = 310, K2 = 250 + 40 = 290, K3 = 90 + 200 = 290이다. `>` 는 290을 포함하지 않으므로 K1만 남는다(4.2절).

> **21.** 상품(name, price) 테이블에 (볼펜, 1500), (공책, 2000), (가위, 1500), (풀, 800)이 있다. `SELECT name FROM 상품 ORDER BY price DESC, name ASC;` 의 결과 순서는?  
>    ① 공책, 볼펜, 가위, 풀  
>    ② 공책, 가위, 볼펜, 풀  
>    ③ 풀, 가위, 볼펜, 공책  
>    ④ 가위, 공책, 볼펜, 풀
{: .prompt-tip }

**정답과 해설:** **②** 가격 내림차순으로 2000(공책) → 1500 → 800(풀)이고, 가격이 같은 볼펜과 가위는 이름 오름차순으로 가위가 먼저 온다(3절).

> **22.** MEMBER(NAME, POINT) 테이블에 (가온, 300), (나래, 700), (다솜, 500), (라온, 1000), (마루, 699)가 있다. `SELECT NAME FROM MEMBER WHERE POINT BETWEEN 500 AND 700 ORDER BY POINT DESC;` 의 결과 순서는?  
>    ① 다솜, 마루, 나래  
>    ② 나래, 마루, 다솜  
>    ③ 나래, 다솜  
>    ④ 라온, 나래, 마루, 다솜
{: .prompt-tip }

**정답과 해설:** **②** BETWEEN은 양 끝을 포함하므로 700, 699, 500인 나래·마루·다솜이 남고, POINT 내림차순으로 나래(700) → 마루(699) → 다솜(500)이 된다(2.2절, 3절).
