---
title: "[사무자동화산업기사] 46. Python 제어문 · 함수와 코드 추적"
date: 2026-12-12 09:46:00 +0900
categories:
  - 3.자격증
  - 사무자동화산업기사
  - 프로그래밍일반
tags:
  - 사무자동화산업기사
  - 프로그래밍일반
  - Python
math: false
mermaid: false
---

이 글에서는 Python의 조건문(if)과 반복문(for·while), 그리고 함수(def·lambda)를 정리하고, 실행 결과를 맞히는 코드 추적을 연습합니다. 들여쓰기 규칙과 연산자는 43번, 문자열·리스트·딕셔너리는 44·45번에서 다루었습니다.

| 포인트 | 핵심 질문 |
|---|---|
| 1. if 문 | if·elif·else는 어떻게 쓰고, 무엇을 거짓으로 보는가 |
| 2. 반복문 | `range(시작, 끝, 증감)`은 어떤 수를 만들고, while·break·continue는 어떻게 동작하는가 |
| 3. 함수 | def·return, 기본값 매개변수, lambda, 전역 변수는 어떻게 쓰는가 |
| 4. 코드 추적 | 반복·재귀가 섞인 코드의 변수 값은 어떻게 변하는가 |


# 1. if 문

**if 문**은 조건에 따라 실행할 문장을 고릅니다. 조건 뒤에 **`:`** 를 붙이고, 실행할 문장은 **들여 씁니다**. C·Java의 `else if`를 Python에서는 **`elif`** 로 씁니다.

```python
score = 85
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"
print(grade)
```

```text
B
```

85는 첫 조건(90 이상)이 거짓이고 두 번째 조건(80 이상)이 참이므로 `B`가 되며, **참인 조건을 하나 만나면 나머지 elif·else는 검사하지 않습니다**.

![score = 85가 score >= 90에서 거짓, score >= 80에서 참이 되어 grade = "B"를 실행하고 나머지 조건은 검사하지 않는 흐름](/assets/img/posts/2026-12-12-oa-46-if-elif-flow.svg){: width="680" height="250" }

| 형태 | 뜻 |
|---|---|
| `if 조건:` | 조건이 참이면 실행 |
| `elif 조건:` | 앞의 조건이 모두 거짓이고 이 조건이 참이면 실행(여러 개 가능) |
| `else:` | 앞의 조건이 모두 거짓이면 실행 |
| `값1 if 조건 else 값2` | **조건 표현식**(삼항 연산자). 조건이 참이면 값1, 거짓이면 값2 |
| `pass` | 아무것도 하지 않음. 문법상 블록이 필요하지만 할 일이 없을 때 자리 채우기 |

```python
n = 7
print("odd" if n % 2 else "even")
```

```text
odd
```

`n % 2`가 1(참)이므로 `"odd"`입니다. C·Java의 `조건 ? 값1 : 값2`와 순서가 다르다는 점에 주의합니다.

!["odd" if n % 2 else "even"에서 참일 때 값, 조건, 거짓일 때 값의 자리와 C·Java의 조건 ? 값1 : 값2 순서 비교](/assets/img/posts/2026-12-12-oa-46-ternary.svg){: width="640" height="200" }

**참과 거짓의 판단** — 조건 자리에는 True/False뿐 아니라 어떤 값이든 올 수 있습니다. 다음 값들만 **거짓**으로 보고, 나머지는 모두 참입니다.

| 거짓으로 보는 값 | 참으로 보는 값(예) |
|---|---|
| `False`, `None` | `True` |
| 숫자 `0`, `0.0` | `-1`, `0.5` 등 0이 아닌 수 |
| 빈 문자열 `""` | `"0"`, `" "`(글자가 있는 문자열) |
| 빈 컬렉션 `[]`, `()`, `{}`, `set()` | 원소가 있는 컬렉션 |

> Python은 C처럼 `if (a > b) { ... }`로 쓰지 않습니다. 괄호는 없어도 되고, **`:` 와 들여쓰기**가 꼭 필요합니다. 또 Python에는 **switch 문이 없습니다**(여러 갈래는 elif로 처리).
{: .prompt-tip }


# 2. 반복문

## 2.1 for와 range

Python의 **for 문**은 **리스트·문자열·range 같은 묶음에서 값을 하나씩 꺼내** 반복합니다.

```python
for ch in "abc":
    print(ch.upper(), end="")
print()
for i, v in enumerate(["x", "y"]):
    print(i, v)
```

```text
ABC
0 x
1 y
```

| 반복 대상 | 변수에 들어가는 것 |
|---|---|
| 문자열 | 글자 하나씩 |
| 리스트·튜플 | 원소 하나씩 |
| 딕셔너리 | **키** 하나씩(45번) |
| `range()` | 정수 하나씩 |
| `enumerate(리스트)` | (인덱스, 원소) 쌍 |

![for ch in "abc"에서 ch가 'a', 'b', 'c'로 바뀌고, enumerate가 (0, 'x'), (1, 'y') 쌍을 i, v에 나눠 넣는 모습](/assets/img/posts/2026-12-12-oa-46-for-iter.svg){: width="640" height="220" }

**range()** 는 정해진 범위의 정수를 차례로 만들어 줍니다. 슬라이싱과 마찬가지로 **끝 값은 포함하지 않습니다**.

| 형태 | 만드는 수 | 예 | 결과 |
|---|---|---|---|
| `range(끝)` | 0부터 끝 - 1까지 | `range(5)` | 0, 1, 2, 3, 4 |
| `range(시작, 끝)` | 시작부터 끝 - 1까지 | `range(2, 6)` | 2, 3, 4, 5 |
| `range(시작, 끝, 증감)` | 증감만큼 건너뛰며 | `range(1, 10, 3)` | 1, 4, 7 |
| 증감이 음수 | 거꾸로 | `range(10, 0, -3)` | 10, 7, 4, 1 |
| 시작 ≥ 끝(증감 양수) | 없음 | `range(5, 1)` | (빈 범위) |

![range(5), range(2, 6), range(1, 10, 3), range(10, 0, -3)이 만드는 수를 수직선에 표시하고 끝 값은 제외됨을 보여 주는 그림](/assets/img/posts/2026-12-12-oa-46-range.svg){: width="620" height="300" }

```python
print(list(range(5)), list(range(2, 6)), list(range(1, 10, 3)), list(range(10, 0, -3)), list(range(5, 1)))
```

```text
[0, 1, 2, 3, 4] [2, 3, 4, 5] [1, 4, 7] [10, 7, 4, 1] []
```

> `range(1, 10)`은 1부터 **9**까지입니다. 1부터 10까지 더하려면 **`range(1, 11)`** 로 써야 합니다. 반복 횟수는 `range(시작, 끝)`이면 **끝 - 시작**번입니다.
{: .prompt-tip }

**합계 예 1** — 1부터 10까지의 합

```python
total = 0
for i in range(1, 11):
    total += i
print(total)
```

```text
55
```

**합계 예 2** — 2부터 10까지 짝수의 합

```python
total = 0
for i in range(2, 11, 2):
    total += i
print(total)
```

```text
30
```

i는 2, 4, 6, 8, 10으로 바뀌고, total은 2 → 6 → 12 → 20 → **30**이 됩니다.

![range(2, 11, 2)의 i = 2, 4, 6, 8, 10을 더해 total이 2, 6, 12, 20, 30으로 바뀌는 과정](/assets/img/posts/2026-12-12-oa-46-sum-even-trace.svg){: width="640" height="200" }

**중첩 for 문** — 바깥 반복이 한 번 돌 때마다 안쪽 반복이 처음부터 끝까지 돕니다.

```python
for i in range(1, 4):
    for j in range(1, i + 1):
        print("*", end="")
    print()
```

```text
*
**
***
```

| i | 안쪽 range | 출력 |
|---|---|---|
| 1 | `range(1, 2)` → j = 1 | `*` |
| 2 | `range(1, 3)` → j = 1, 2 | `**` |
| 3 | `range(1, 4)` → j = 1, 2, 3 | `***` |

![i = 1, 2, 3마다 안쪽 j가 1번, 2번, 3번 돌아 *, **, ***가 출력되는 중첩 반복](/assets/img/posts/2026-12-12-oa-46-nested-star.svg){: width="600" height="220" }

## 2.2 while

**while 문**은 **조건이 참인 동안** 반복합니다. 반복 횟수가 정해져 있지 않을 때 씁니다. 조건이 처음부터 거짓이면 한 번도 실행하지 않습니다.

```python
n, cnt = 10, 0
while n > 1:
    n //= 2
    cnt += 1
print(n, cnt)
```

```text
1 3
```

| 반복 | 조건 `n > 1` | n | cnt |
|---|---|---|---|
| 시작 | — | 10 | 0 |
| 1회 | 10 > 1 참 | 5 | 1 |
| 2회 | 5 > 1 참 | 2 | 2 |
| 3회 | 2 > 1 참 | 1 | 3 |
| 끝 | 1 > 1 거짓 → 종료 | 1 | 3 |

![n이 10 → 5 → 2 → 1로 줄고 cnt가 3이 된 뒤 1 > 1이 거짓이 되어 끝나는 while 반복](/assets/img/posts/2026-12-12-oa-46-while-halve.svg){: width="660" height="200" }

두 번째 예로 1, 3, 9, 27, 81처럼 3배씩 커지는 수를 100 이하까지 더해 봅니다.

```python
s = 0; x = 1
while x <= 100:
    s += x
    x *= 3
print(s, x)
```

```text
121 243
```

s = 1 + 3 + 9 + 27 + 81 = **121**이고, x가 243이 되었을 때 조건 `243 <= 100`이 거짓이라 끝납니다.

![x가 1, 3, 9, 27, 81일 때 s에 더해 121이 되고 x = 243에서 조건이 거짓이라 끝나는 과정](/assets/img/posts/2026-12-12-oa-46-while-triple.svg){: width="660" height="200" }

> Python에는 **do-while 문이 없습니다**. "최소 한 번 실행"이 필요하면 `while True:`로 무한 반복을 만들고 안에서 조건을 검사해 `break`로 빠져나옵니다. do-while은 47번 자바스크립트에 있습니다.
{: .prompt-tip }

## 2.3 break · continue · else

| 문장 | 하는 일 |
|---|---|
| `break` | 반복문을 **즉시 빠져나감** |
| `continue` | 이번 반복의 나머지를 건너뛰고 **다음 반복으로** |
| `for ... else` / `while ... else` | 반복이 **break 없이** 끝났을 때만 else 블록 실행 |

```python
for i in range(10):
    if i % 3 == 0:
        continue
    if i > 7:
        break
    print(i, end=" ")
```

```text
1 2 4 5 7 
```

i가 0, 3, 6일 때는 continue로 출력을 건너뛰고, i가 8일 때 break로 반복이 끝납니다(9는 보지도 않음).

![i = 0~9 가운데 0, 3, 6은 continue로 건너뛰고 1, 2, 4, 5, 7을 출력하며 8에서 break로 끝나 9는 보지 않는 모습](/assets/img/posts/2026-12-12-oa-46-break-continue.svg){: width="660" height="210" }

```python
k = 0
while True:
    k += 1
    if k * k > 20:
        break
print(k)
```

```text
5
```

k를 1씩 늘리다가 k × k가 처음으로 20을 넘는 5(25 > 20)에서 멈춥니다.


# 3. 함수

## 3.1 def와 return

**함수**는 `def 함수이름(매개변수):`로 정의하고, 결과는 **return**으로 돌려줍니다.

```python
def add(a, b):
    return a + b
print(add(2, 3), add("a", "b"))
```

```text
5 ab
```

동적 타이핑이므로 같은 함수에 숫자를 넣으면 덧셈, 문자열을 넣으면 이어 붙이기가 됩니다.

| 경우 | 반환값 |
|---|---|
| `return 값` | 그 값 |
| `return a, b` | **튜플** `(a, b)` — 여러 값을 한꺼번에 돌려줄 수 있음 |
| `return`만 쓰거나 return이 없음 | **None** |

```python
def calc(a, b):
    return a + b, a - b
r = calc(7, 3)
print(r, type(r))
p, m = calc(7, 3)
print(p, m)
def noret():
    x = 1
print(noret())
```

```text
(10, 4) <class 'tuple'>
10 4
None
```

![calc(7, 3)이 튜플 (10, 4)를 돌려주어 r에 통째로 받거나 p, m으로 나눠 받고, return이 없는 noret()은 None을 돌려주는 그림](/assets/img/posts/2026-12-12-oa-46-return-tuple.svg){: width="660" height="236" }

## 3.2 매개변수

**매개변수(Parameter)** 는 함수 정의의 괄호 안 변수이고, **인수(Argument)** 는 호출할 때 넘기는 실제 값입니다.

| 종류 | 형태 | 뜻 |
|---|---|---|
| 위치 인수 | `f(1, 2)` | 순서대로 매개변수에 들어감 |
| 키워드 인수 | `f(b=2, a=1)` | 이름을 지정해 넘김. 순서 상관없음 |
| 기본값 매개변수 | `def f(a, b=10):` | 인수를 생략하면 기본값 사용 |
| 가변 인수 | `def f(*args):` | 인수 여러 개를 **튜플**로 받음 |
| 키워드 가변 인수 | `def f(**kw):` | `이름=값` 인수들을 **딕셔너리**로 받음 |

```python
def power(base, exp=2):
    return base ** exp
print(power(3), power(3, 3), power(exp=3, base=2))
def info(name, age=20, city="Seoul"):
    return f"{name}/{age}/{city}"
print(info("Kim"), info("Lee", 30), info("Park", city="Busan"))
def total_all(*args):
    return sum(args)
print(total_all(1, 2, 3), total_all())
def show(**kw):
    return kw
print(show(a=1, b=2))
```

```text
9 27 8
Kim/20/Seoul Lee/30/Seoul Park/20/Busan
6 0
{'a': 1, 'b': 2}
```

| 호출 | 매개변수 값 | 결과 |
|---|---|---|
| `power(3)` | base=3, exp=2(기본값) | 9 |
| `power(3, 3)` | base=3, exp=3 | 27 |
| `power(exp=3, base=2)` | 키워드로 지정 | 8 |
| `info("Lee", 30)` | name="Lee", age=30, city 기본값 | `Lee/30/Seoul` |
| `info("Park", city="Busan")` | age는 기본값 20 | `Park/20/Busan` |

![info("Lee", 30)과 info("Park", city="Busan")에서 각 매개변수가 위치 인수·키워드 인수·기본값 중 무엇으로 채워지는지 나타낸 그림](/assets/img/posts/2026-12-12-oa-46-params-binding.svg){: width="660" height="250" }

> **기본값이 있는 매개변수는 기본값이 없는 매개변수보다 뒤에** 와야 합니다. `def f(a=1, b):`는 `SyntaxError`입니다. `def f(a, b=1):`로 써야 합니다.
{: .prompt-tip }

**[참고] 기본값으로 리스트를 쓰면 생기는 일** — 기본값은 함수를 **정의할 때 한 번만** 만들어지므로, 기본값으로 준 리스트는 호출할 때마다 **같은 리스트**가 재사용됩니다.

```python
def f(x, L=[]):
    L.append(x)
    return L
print(f(1))
print(f(2))
```

```text
[1]
[1, 2]
```

두 번째 호출에서 `[2]`가 아니라 `[1, 2]`가 나옵니다. 매번 새 리스트를 쓰려면 기본값을 `None`으로 두고 함수 안에서 `if L is None: L = []`로 만듭니다.

![기본값 리스트 L=[]가 정의할 때 하나만 만들어져 f(1)과 f(2)가 같은 리스트에 append하므로 두 번째 출력이 [1, 2]가 되는 모습](/assets/img/posts/2026-12-12-oa-46-mutable-default.svg){: width="640" height="232" }

## 3.3 lambda

**lambda(람다)** 는 이름 없이 한 줄로 만드는 작은 함수입니다. `lambda 매개변수: 식` 형태이며, 식의 값이 자동으로 반환됩니다(return을 쓰지 않음).

```python
sq = lambda x: x * x
print(sq(4), (lambda a, b: a * b)(3, 5))
print(list(map(lambda x: x * 2, [1, 2, 3])))
print(list(filter(lambda x: x % 2 == 0, range(1, 7))))
print(sorted([("kim", 90), ("lee", 70)], key=lambda t: t[1]))
```

```text
16 15
[2, 4, 6]
[2, 4, 6]
[('lee', 70), ('kim', 90)]
```

| 함수 | 하는 일 | 예 |
|---|---|---|
| `map(함수, 리스트)` | 모든 원소에 함수를 **적용** | 각 원소 × 2 → `[2, 4, 6]` |
| `filter(함수, 리스트)` | 함수 결과가 참인 원소만 **골라냄** | 1~6 중 짝수 → `[2, 4, 6]` |
| `sorted(리스트, key=함수)` | 함수 결과를 기준으로 정렬 | 점수(t[1]) 기준 오름차순 |

map과 filter의 결과는 바로 리스트가 아니므로 `list()`로 감싸서 출력합니다.

![map(lambda x: x * 2, [1, 2, 3])은 모든 원소를 바꿔 [2, 4, 6], filter(lambda x: x % 2 == 0, range(1, 7))는 짝수만 골라 [2, 4, 6]이 되는 비교](/assets/img/posts/2026-12-12-oa-46-map-filter.svg){: width="660" height="220" }

## 3.4 지역 변수와 전역 변수

함수 **안에서** 대입한 변수는 **지역 변수**로, 함수가 끝나면 사라지고 바깥의 같은 이름 변수에 영향을 주지 않습니다. 함수 안에서 바깥(전역) 변수의 값을 바꾸려면 **`global`** 로 선언해야 합니다.

```python
y = 10
def h():
    y = 5
    return y
print(h(), y)
cnt = 0
def inc():
    global cnt
    cnt += 1
inc(); inc()
print(cnt)
```

```text
5 10
2
```

h() 안의 y = 5는 지역 변수라서 바깥 y는 10 그대로입니다. inc()는 global로 전역 cnt를 바꾸므로 두 번 호출하면 2입니다.

![전역 y = 10과 h() 안의 지역 y = 5는 서로 다른 변수이고, inc()의 global cnt는 전역 cnt를 바꿔 2가 되는 그림](/assets/img/posts/2026-12-12-oa-46-scope-global.svg){: width="660" height="260" }

> 함수에 **리스트**를 넘기고 함수 안에서 `append`로 고치면 바깥 리스트도 바뀝니다(같은 리스트를 가리킴, 45번 6절). 반면 **숫자**를 넘겨 함수 안에서 `num += 1`을 해도 바깥 변수는 그대로입니다.
{: .prompt-info }


# 4. 코드 추적

**예 1** — break와 continue 비교

```python
r = 0
for i in range(5):
    if i == 3:
        break
    r += i
print(r)
r = 0
for i in range(5):
    if i == 3:
        continue
    r += i
print(r)
```

```text
3
7
```

break 쪽은 i = 0, 1, 2만 더하고(0 + 1 + 2 = **3**) 끝나고, continue 쪽은 3만 빼고 0 + 1 + 2 + 4 = **7**입니다.

**예 2** — 재귀 함수(팩토리얼)

**재귀 함수**는 자기 자신을 다시 호출하는 함수입니다. 반드시 **멈추는 조건**이 있어야 합니다.

```python
def fact(n):
    if n <= 1:
        return 1
    return n * fact(n - 1)
print(fact(5))
```

```text
120
```

| 호출 | 계산 |
|---|---|
| `fact(5)` | 5 × fact(4) |
| `fact(4)` | 4 × fact(3) |
| `fact(3)` | 3 × fact(2) |
| `fact(2)` | 2 × fact(1) |
| `fact(1)` | 1 (멈춤) |
| 되돌아오며 | 2 → 6 → 24 → **120** |

![fact(5)가 fact(4), fact(3), fact(2), fact(1)을 차례로 호출하고 1, 2, 6, 24, 120을 돌려주며 올라오는 재귀](/assets/img/posts/2026-12-12-oa-46-fact-recursion.svg){: width="660" height="270" }

**예 3** — 재귀로 각 자리 숫자의 합

```python
def h(n):
    if n == 0:
        return 0
    return n % 10 + h(n // 10)
print(h(1234))
```

```text
10
```

h(1234) = 4 + h(123) = 4 + 3 + h(12) = 4 + 3 + 2 + h(1) = 4 + 3 + 2 + 1 + h(0) = **10**입니다. `% 10`은 일의 자리, `// 10`은 일의 자리를 떼어 낸 나머지 수입니다.

![h(1234) → h(123) → h(12) → h(1) → h(0)으로 넘어가며 일의 자리 4, 3, 2, 1을 더해 10이 되는 재귀](/assets/img/posts/2026-12-12-oa-46-digit-sum.svg){: width="660" height="196" }

**예 4** — 중첩 반복으로 문자열 만들기

```python
res = ""
for i in range(1, 4):
    for j in range(i):
        res += str(i)
print(res)
```

```text
122333
```

i = 1일 때 안쪽은 1번, i = 2일 때 2번, i = 3일 때 3번 돌므로 "1" + "22" + "333"입니다.

**예 5** — 문자열을 돌며 숫자만 더하기

```python
t = 0
for c in "a1b2c3":
    if c.isdigit():
        t += int(c)
print(t)
```

```text
6
```

c가 "1", "2", "3"일 때만 int로 바꿔 더하므로 1 + 2 + 3 = **6**입니다.


# 5. 확인 문제

> **1.** 다음 Python 코드의 실행 결과는?
>
>    ```python
>    s = 0
>    for i in range(1, 10, 2):
>        s += i
>    print(s)
>    ```
>
>    ① 20  
>    ② 25  
>    ③ 45  
>    ④ 16
{: .prompt-tip }

**정답과 해설:** **②** i는 1, 3, 5, 7, 9(10은 포함하지 않음)이므로 s = 1 + 3 + 5 + 7 + 9 = 25이다(2.1절).

> **2.** `list(range(10, 0, -3))`의 결과는?  
>    ① `[10, 7, 4, 1]`  
>    ② `[10, 7, 4, 1, -2]`  
>    ③ `[10, 7, 4]`  
>    ④ `[]`
{: .prompt-tip }

**정답과 해설:** **①** 10에서 3씩 줄이며 0에 닿기 전까지 만든다. 10, 7, 4, 1 다음 -2는 끝 값 0을 지나므로 포함하지 않는다(2.1절).

> **3.** 다음 Python 코드의 실행 결과는?
>
>    ```python
>    r = 0
>    for i in range(6):
>        if i == 4:
>            continue
>        if i == 5:
>            break
>        r += i
>    print(r)
>    ```
>
>    ① 6  
>    ② 10  
>    ③ 11  
>    ④ 15
{: .prompt-tip }

**정답과 해설:** **①** i = 0, 1, 2, 3은 더하고(합 6), i = 4는 continue로 건너뛰며, i = 5에서 break로 끝난다. r = 6이다(2.3절).

> **4.** 다음 Python 코드의 실행 결과는?
>
>    ```python
>    i, n = 1, 0
>    while i < 20:
>        i *= 3
>        n += 1
>    print(i, n)
>    ```
>
>    ① `9 2`  
>    ② `27 3`  
>    ③ `27 2`  
>    ④ `81 4`
{: .prompt-tip }

**정답과 해설:** **②** i는 1 → 3(n=1) → 9(n=2) → 27(n=3)이 되고, 27 < 20이 거짓이라 반복이 끝난다(2.2절).

> **5.** 다음 Python 코드의 실행 결과는?
>
>    ```python
>    def calc(a, b=3, c=5):
>        return a * b + c
>    print(calc(2), calc(2, 4), calc(2, c=1))
>    ```
>
>    ① `11 13 7`  
>    ② `11 13 9`  
>    ③ `16 18 7`  
>    ④ `11 8 7`
{: .prompt-tip }

**정답과 해설:** **①** calc(2)는 2 × 3 + 5 = 11, calc(2, 4)는 b = 4라서 2 × 4 + 5 = 13, calc(2, c=1)은 b가 기본값 3이라 2 × 3 + 1 = 7이다(3.2절).

> **6.** 함수 정의로 **문법 오류가 발생하는** 것은?  
>    ① `def f(a, b=1):`  
>    ② `def f(a=1, b):`  
>    ③ `def f(*args):`  
>    ④ `def f(a, b=1, c=2):`
{: .prompt-tip }

**정답과 해설:** **②** 기본값이 있는 매개변수 뒤에 기본값이 없는 매개변수를 둘 수 없다(3.2절).

> **7.** 다음 Python 코드의 실행 결과는?
>
>    ```python
>    def f(x, L=[]):
>        L.append(x)
>        return L
>    f(1)
>    print(f(2))
>    ```
>
>    ① `[2]`  
>    ② `[1, 2]`  
>    ③ `[1]`  
>    ④ `None`
{: .prompt-tip }

**정답과 해설:** **②** 기본값 리스트는 정의할 때 한 번만 만들어져 호출마다 같은 리스트가 쓰인다. 첫 호출에서 1, 두 번째 호출에서 2가 같은 리스트에 추가되어 `[1, 2]`이다(3.2절 참고).

> **8.** 다음 Python 코드의 실행 결과는?
>
>    ```python
>    x = 5
>    def g():
>        global x
>        x = x * 2
>    g()
>    g()
>    print(x)
>    ```
>
>    ① 5  
>    ② 10  
>    ③ 20  
>    ④ 오류가 발생한다.
{: .prompt-tip }

**정답과 해설:** **③** global로 전역 x를 바꾸므로 5 → 10 → 20이다. global이 없었다면 함수 안의 x는 지역 변수가 되어 오류가 났을 것이다(3.4절).

> **9.** 다음 Python 코드의 실행 결과는?
>
>    ```python
>    fn = lambda a, b=2: a ** b
>    print(fn(3), fn(2, 3))
>    ```
>
>    ① `9 8`  
>    ② `6 6`  
>    ③ `9 9`  
>    ④ `8 9`
{: .prompt-tip }

**정답과 해설:** **①** fn(3)은 b가 기본값 2이므로 3 ** 2 = 9, fn(2, 3)은 2 ** 3 = 8이다. lambda도 기본값 매개변수를 쓸 수 있다(3.3절).

> **10.** 다음 Python 코드의 실행 결과는?
>
>     ```python
>     def fact(n):
>         if n <= 1:
>             return 1
>         return n * fact(n - 1)
>     print(fact(4))
>     ```
>
>     ① 10  
>     ② 12  
>     ③ 24  
>     ④ 120
{: .prompt-tip }

**정답과 해설:** **③** fact(4) = 4 × 3 × 2 × fact(1) = 4 × 3 × 2 × 1 = 24이다(4절 예 2).

> **11.** 다음 Python 코드의 실행 결과는?
>
>     ```python
>     def noret(a):
>         a = a + 1
>     print(noret(3))
>     ```
>
>     ① 3  
>     ② 4  
>     ③ None  
>     ④ 오류가 발생한다.
{: .prompt-tip }

**정답과 해설:** **③** return이 없는 함수는 None을 돌려준다. 함수 안에서 a를 4로 바꾸었지만 돌려주지 않았으므로 출력은 None이다(3.1절).

> **12.** 다음 Python 코드의 실행 결과는? (단답형)
>
>     ```python
>     k = 10
>     while k > 0:
>         k -= 3
>     print(k)
>     ```
{: .prompt-tip }

**정답과 해설:** **-2** k는 10 → 7 → 4 → 1 → -2로 줄고, -2 > 0이 거짓이 되어 반복이 끝난다(2.2절).
