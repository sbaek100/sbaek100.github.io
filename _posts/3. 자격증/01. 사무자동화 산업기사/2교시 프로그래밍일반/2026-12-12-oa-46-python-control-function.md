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

> <b style="color:#e03131">붉은 글씨</b>는 2026년 필기 기출(1·2회 문제지), 이기적 CBT 기출 20회분, 2026년 1~3회 응시 후기에서 확인한 키워드입니다. 시험 직전에는 붉은 글씨부터 외웁니다.
{: .prompt-danger }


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
| `값1 if 조건 else 값2` | <b style="color:#e03131">조건 표현식</b>(삼항 연산자). 조건이 참이면 값1, 거짓이면 값2 |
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

기출은 조건 표현식을 for 문의 누적 대입 `total += v if v > 3 else -v`에 넣어 냅니다. `v if v > 3 else -v` 전체가 먼저 값 하나로 계산된 뒤 total에 더해집니다.

![x = [2, 5, 1, 6]을 돌며 3보다 크면 더하고 아니면 빼서 total이 -2, 3, 2, 8로 바뀌는 실행 추적 표](/assets/img/posts/2026-12-12-oa-46-x-cond-expr-trace.svg){: width="680" height="423" }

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

**range()** 는 정해진 범위의 정수를 차례로 만들어 줍니다. 슬라이싱과 마찬가지로 <b style="color:#e03131">끝 값은 포함하지 않습니다</b>.

| 형태 | 만드는 수 | 예 | 결과 |
|---|---|---|---|
| `range(끝)` | 0부터 끝 - 1까지 | `range(5)` | 0, 1, 2, 3, 4 |
| `range(시작, 끝)` | 시작부터 끝 - 1까지 | `range(2, 6)` | 2, 3, 4, 5 |
| <code style="color:#e03131">range(시작, 끝, 증감)</code> | <b style="color:#e03131">증감만큼 건너뛰며</b> | `range(1, 10, 3)` | 1, 4, 7 |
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
| <code style="color:#e03131">continue</code> | 이번 반복의 나머지를 건너뛰고 <b style="color:#e03131">다음 반복으로</b> |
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
| `return a, b` | <b style="color:#e03131">튜플</b> `(a, b)` — <b style="color:#e03131">여러 값을 한꺼번에</b> 돌려줄 수 있음 |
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
| <b style="color:#e03131">기본값 매개변수</b> | `def f(a, b=10):` | <b style="color:#e03131">인수를 생략하면 기본값</b> 사용 |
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

**[기출 보충] 예외 처리 — try · except · else · finally**

<b style="color:#e03131">예외 처리</b>는 실행 중 오류가 나도 프로그램이 멈추지 않게 하는 문법입니다. Java의 catch 자리에 Python은 <code style="color:#e03131">except</code>를 씁니다.

| 블록 | 실행되는 때 |
|---|---|
| `try:` | 예외가 생길 수 있는 코드를 먼저 실행. 예외가 난 줄의 **아래는 건너뜀** |
| `except 예외이름:` | try에서 **그 예외가 생겼을 때만** 실행 |
| `else:` | try에서 예외가 **생기지 않았을 때만** 실행(생략 가능) |
| <code style="color:#e03131">finally:</code> | 예외가 생기든 안 생기든 <b style="color:#e03131">항상 마지막에</b> 실행 |
| `raise 예외` | 예외를 직접 발생(Java의 throw) |

```python
def conv(s):
    try:
        n = int(s)
        r = n // 4
    except ValueError:
        r = -1
    finally:
        r += 10
    return r

print(conv('18'), conv('1a'))
```

```text
14 9
```

`conv('18')`은 예외 없이 r = 18 // 4 = 4가 되고 finally에서 10을 더해 14입니다. `conv('1a')`는 `int('1a')`에서 ValueError가 나므로 `r = n // 4`를 건너뛰고 except에서 r = -1, finally에서 10을 더해 9입니다.

![conv('18')은 try의 모든 줄과 finally를 실행해 14를, conv('1a')는 int에서 ValueError가 나 except와 finally를 실행해 9를 돌려주는 두 경우 비교](/assets/img/posts/2026-12-12-oa-46-x-try-except-finally.svg){: width="680" height="420" }

**[기출 보충] 모듈 불러오기 — import**

<code style="color:#e03131">import</code>는 다른 모듈이나 패키지에 있는 함수·변수를 <b style="color:#e03131">현재 프로그램으로 불러오는</b> 예약어입니다.

| 형태 | 뜻 | 사용 예 |
|---|---|---|
| `import math` | 모듈 전체를 불러옴 | `math.sqrt(16)`처럼 **모듈 이름을 붙여** 씀 |
| `from math import sqrt` | 모듈에서 **특정 이름만** 불러옴 | `sqrt(16)`처럼 바로 씀 |
| `import math as m` | 모듈에 **별칭**을 붙임 | `m.pi` |

```python
import math
from math import sqrt
print(math.pi > 3, sqrt(16))
```

```text
True 4.0
```

**[기출 보충] 데코레이터** — <b style="color:#e03131">데코레이터(Decorator)</b>는 함수 정의 바로 위에 `@이름`을 붙여, <b style="color:#e03131">원래 함수의 코드는 고치지 않고 기능을 덧붙이는(확장하는)</b> 문법입니다. 함수를 받아 새 함수를 돌려주는 함수로 만들며, 로그 남기기·실행 시간 재기·권한 검사처럼 여러 함수에 공통으로 넣을 기능에 씁니다.

```python
def deco(func):
    def wrapper():
        print("start")
        func()
        print("end")
    return wrapper

@deco
def hello():
    print("hello")

hello()
```

```text
start
hello
end
```

![@deco가 hello = deco(hello)로 바뀌어 hello() 호출이 wrapper()를 실행하고 start, hello, end가 차례로 출력되는 데코레이터 흐름](/assets/img/posts/2026-12-12-oa-46-x-decorator-flow.svg){: width="680" height="350" }

> **[기출 보충]** 모듈을 불러오는 말은 언어마다 다릅니다. Python은 <code style="color:#e03131">import</code>, C·C++는 `#include`(전처리 지시자), C#은 `using`, Java는 `import`(클래스가 속한 곳을 선언하는 말은 `package`)입니다. 예외 처리 예약어도 Python은 **try·except·finally·raise**, Java는 try·catch·finally·throw입니다.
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


# 5. 기출 유형 분석

기출 20회분(1,200문항) 가운데 이 강의 범위에서 **19문항**이 나왔습니다. 가장 많이 나온 것은 **for·if 누적 계산(5문항)** 과 **함수 호출 결과(5문항)** 입니다.

| 출제 주제 | 문항 수 | 주로 묻는 방식 | 핵심 포인트 |
|---|---|---|---|
| <b style="color:#e03131">for·if 누적 계산(조건 표현식·문자열 순회)</b> | 5 | 코드 | `total += v if 조건 else -v`는 **조건 표현식을 먼저 계산**한 뒤 더함 |
| <b style="color:#e03131">함수 호출 결과(기본값·다중 반환·동시 대입·리스트 전달·재귀)</b> | 5 | 코드 | 생략한 인수는 **기본값**, `return a, b`는 **튜플**, 리스트 인수는 **함수 안의 변경이 바깥에 반영** |
| <b style="color:#e03131">range(시작, 끝, 증감)</b> | 3 | 코드 | **끝 값은 포함하지 않음**, `range(2, 8, 2)`는 2, 4, 6 |
| while 반복(continue·누적곱) | 2 | 코드 | `while True`에서 continue 아래 문장은 **실행되지 않고 무한 반복** |
| if-else와 동시 대입 | 1 | 코드 | `a, b = b - a, a + b`는 **오른쪽을 먼저 모두 계산**한 뒤 대입 |
| 예외 처리 try-except-finally | 1 | 코드 | 예외가 없으면 except는 건너뛰고 **finally는 항상** 실행 |
| 데코레이터 | 1 | 정의 | 목적은 **함수 기능 확장**(@ 문법) |
| import | 1 | 정의 | 모듈을 불러오는 키워드는 **import**(include는 C) |

> **기출에서 자주 걸리는 함정**
> - range의 끝 값을 포함해서 세면 원소가 하나 더 생겨 오답 보기와 같아집니다. `range(3, 7)`은 **3, 4, 5, 6**입니다.
> - `while True:` 안에서 continue를 만나면 아래 문장으로 가지 않고 처음으로 돌아갑니다. continue 아래의 출력은 **한 번도 실행되지 않습니다**.
> - 동시 대입 `a, b = b, a + b`를 한 줄씩 나눠 계산하면 틀립니다. 오른쪽 값은 **바뀌기 전의 a, b**로 계산합니다.
> - 예외가 나지 않은 try 코드에서 except 블록까지 실행하면 틀립니다. except는 예외가 났을 때만, finally는 언제나 실행됩니다.
{: .prompt-warning }

# 6. 확인 문제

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

**▶ 기출 20회분 변형 문제**

> **13.** 다음 Python 코드의 실행 결과는?
>
> ```python
> try:
>     n = int('7')
>     r = n % 4
> except ValueError:
>     r = 10
> finally:
>     r *= 2
> print(r)
> ```
>
>    ① 3  
>    ② 6  
>    ③ 20  
>    ④ 26
{: .prompt-tip }

**정답과 해설:** **②** `int('7')`은 정상적으로 7이 되므로 except는 실행되지 않고 r = 7 % 4 = 3이다. finally는 항상 실행되어 r = 3 × 2 = 6이다. 문자열이 `'7a'`였다면 except에서 r = 10, finally에서 20이 된다(3절 기출 보충).

> **14.** Python에서 함수 정의 바로 위에 `@이름`을 붙여, 원래 함수의 코드는 고치지 않고 앞뒤에 기능을 덧붙일 때 쓰는 문법은?  
>    ① 제너레이터  
>    ② 데코레이터  
>    ③ 람다 함수  
>    ④ 이터레이터
{: .prompt-tip }

**정답과 해설:** **②** 데코레이터는 함수를 받아 기능을 덧붙인 새 함수를 돌려주어 함수의 기능을 확장한다. 람다는 이름 없는 한 줄 함수, 제너레이터는 yield로 값을 하나씩 만드는 함수이다(3절 기출 보충).

> **15.** 다음 Python 코드의 실행 결과는?
>
> ```python
> total = 0
> for v in [3, 8, 2, 6]:
>     total += v if v % 2 == 0 else -v
> print(total)
> ```
>
>    ① 13  
>    ② 19  
>    ③ 7  
>    ④ -13
{: .prompt-tip }

**정답과 해설:** **①** 짝수는 더하고 홀수는 빼므로 -3 + 8 + 2 + 6 = 13이다. 모두 더하면 오답 ②의 19가 된다(1절).

> **16.** 다음 Python 코드의 실행 결과는?
>
> ```python
> def g(a):
>     a.append(a[0] * 2)
>     a[-1] += 1
>     return len(a)
> x = [3, 5]
> n = g(x)
> print(n, x)
> ```
>
>    ① `2 [3, 5]`  
>    ② `3 [3, 5, 6]`  
>    ③ `3 [3, 5, 7]`  
>    ④ `3 [4, 5, 6]`
{: .prompt-tip }

**정답과 해설:** **③** 함수에 넘긴 리스트는 바깥의 x와 같은 리스트이다. append로 6이 붙고 마지막 원소에 1을 더해 x는 `[3, 5, 7]`이 되며, 반환값은 길이 3이다(3.4절).

> **17.** 다음 반복문의 출력이 `5 9 13 17`이 되도록 ㄱ, ㄴ에 들어갈 값은?
>
> ```python
> for i in range(ㄱ, 20, ㄴ):
>     print(i, end=" ")
> ```
>
>    ① 5, 4  
>    ② 4, 5  
>    ③ 5, 3  
>    ④ 1, 4
{: .prompt-tip }

**정답과 해설:** **①** 5에서 시작해 4씩 늘리면 5, 9, 13, 17이고 다음 값 21은 끝 값 20 이상이라 멈춘다(2.1절).

> **18.** `from random import randint` 문장에 대한 설명으로 옳은 것은?  
>    ① random 모듈 전체를 불러와 `random.randint()`로만 쓸 수 있다.  
>    ② random 모듈에서 randint만 불러와 `randint()`로 바로 쓸 수 있다.  
>    ③ C의 `#include`처럼 컴파일 전에 소스 코드를 복사해 넣는다.  
>    ④ randint라는 이름의 새 모듈을 만든다.
{: .prompt-tip }

**정답과 해설:** **②** `from 모듈 import 이름`은 그 이름만 불러와 모듈 이름 없이 쓰게 한다. ①은 `import random`의 설명이고, Python은 컴파일 전 복사가 아니라 실행 중에 모듈을 불러온다(3절 기출 보충).
