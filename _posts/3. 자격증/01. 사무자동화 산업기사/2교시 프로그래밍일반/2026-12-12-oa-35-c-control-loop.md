---
title: "[사무자동화산업기사] 35. C언어 제어문과 반복문"
date: 2026-12-12 09:35:00 +0900
categories:
  - 3.자격증
  - 사무자동화산업기사
  - 프로그래밍일반
tags:
  - 사무자동화산업기사
  - 프로그래밍일반
  - C언어
math: false
mermaid: false
---

이 글에서는 프로그램의 실행 흐름을 바꾸는 **제어문**을 정리합니다. 조건에 따라 갈라지는 **조건문(if, switch)** 과 같은 일을 되풀이하는 **반복문(for, while, do-while)**, 그리고 반복을 빠져나가거나 건너뛰는 **break·continue**를 다룬 뒤, 시험에 나오는 형태의 코드를 한 줄씩 추적해 봅니다.

| 포인트 | 핵심 질문 |
|---|---|
| 1. if 문 | 조건에 따라 실행할 문장을 어떻게 고르는가 |
| 2. switch 문 | 값에 따라 여러 갈래로 나눌 때 break가 없으면 어떻게 되는가 |
| 3. for 문 | 초기식·조건식·증감식은 어떤 순서로 실행되는가 |
| 4. while 문과 do-while 문 | 조건을 먼저 검사하는 것과 나중에 검사하는 것은 무엇이 다른가 |
| 5. break와 continue | 반복을 끝내는 것과 이번 회차만 건너뛰는 것은 어떻게 다른가 |
| 6. 제어문 코드 추적 | 반복이 끝났을 때 변수 값은 얼마인가 |

> <b style="color:#e03131">붉은 글씨</b>는 2026년 필기 기출(1·2회 문제지), 이기적 CBT 기출 20회분, 2026년 1~3회 응시 후기에서 확인한 키워드입니다. 시험 직전에는 붉은 글씨부터 외웁니다.
{: .prompt-danger }


# 1. if 문

**if 문**은 조건식이 <b style="color:#e03131">참(0이 아닌 값)</b> 이면 정해진 문장을 실행하고, **거짓(0)** 이면 건너뜁니다.

| 형태 | 구조 | 동작 |
|---|---|---|
| 단순 if | `if (조건) 문장;` | 조건이 참일 때만 실행 |
| if-else | `if (조건) 문장1; else 문장2;` | 참이면 문장1, 거짓이면 문장2 |
| 다중 if | `if (조건1) 문장1; else if (조건2) 문장2; else 문장3;` | 위에서부터 검사하여 <b style="color:#e03131">처음으로 참인 곳 하나만</b> 실행. 모두 거짓이면 else 실행 |

![단순 if, if-else, 다중 if가 조건의 참과 거짓에 따라 어느 문장으로 가는지 비교한 순서도](/assets/img/posts/2026-12-12-oa-35-if-forms.svg){: width="690" height="360" }

```c
if (condition1)
    statement1;          /* condition1 is true */
else if (condition2)
    statement2;          /* condition1 false, condition2 true */
else
    statement3;          /* both false */
```

실행할 문장이 **두 개 이상**이면 반드시 중괄호 `{ }`로 묶어 블록으로 만듭니다. 중괄호가 없으면 **바로 다음 한 문장**만 if에 속합니다.

**예 — 점수로 학점 정하기**

```c
#include <stdio.h>

int main(void)
{
    int score = 85;
    char grade;

    if (score >= 90)
        grade = 'A';
    else if (score >= 80)
        grade = 'B';
    else if (score >= 70)
        grade = 'C';
    else
        grade = 'F';
    printf("%c\n", grade);
    return 0;
}
```

```text
B
```

| score | 검사 과정 | grade |
|---|---|---|
| 85 | `85 >= 90` 거짓 → `85 >= 80` **참** → 여기서 멈춤 | B |
| 90 | `90 >= 90` **참** → 바로 멈춤(경계값 포함) | A |
| 65 | 90, 80, 70 조건 모두 거짓 → else | F |

> 다중 if는 **처음 참이 된 곳 하나만** 실행하고 나머지는 검사하지 않습니다. 85점은 `score >= 70`도 참이지만, 이미 `score >= 80`에서 멈췄으므로 C가 되지 않습니다.
{: .prompt-tip }

![85점은 두 번째 조건에서 B, 90점은 첫 조건에서 A, 65점은 모든 조건이 거짓이라 else의 F에서 멈추는 경로](/assets/img/posts/2026-12-12-oa-35-score-path.svg){: width="680" height="300" }

> **[기출 보충]** else 없이 <b style="color:#e03131">독립된 if 문을 여러 개</b> 나열하면 다중 if와 달리 **각 if를 모두 따로 검사**하여 참인 것을 전부 실행합니다. 예를 들어 `a = 9, b = 4`에서 `<`·`<=`·`!=`·`==`·`>=`·`>` 여섯 개의 if를 차례로 두면 참인 `a != b`, `a >= b`, `a > b` 세 줄이 출력되고, `a == b`에 해당하는 줄은 출력될 수 없습니다.
{: .prompt-info }

## 1.1 if 문의 함정

| 함정 | 잘못된 코드 | 결과 |
|---|---|---|
| `==` 대신 `=` | `if (a = 5)` | a에 5를 **대입**하고, 그 값 5가 0이 아니므로 **항상 참** |
| 조건 뒤 세미콜론 | `if (x > 0); printf("plus");` | `;`가 빈 문장이 되어 if가 끝나고, printf는 **항상 실행** |
| 중괄호 누락 | `if (x > 0) a++; b++;` | `a++`만 if에 속하고 `b++`는 **항상 실행** |

![if (a = 5)는 항상 참, if 뒤 세미콜론은 빈 문장, 중괄호가 없으면 b++가 if 밖이 되는 세 가지 함정과 바른 형태](/assets/img/posts/2026-12-12-oa-35-if-traps.svg){: width="690" height="270" }

**else의 짝(Dangling else)** — 중괄호 없이 if가 겹쳐 있으면 **else는 가장 가까운 if**와 짝을 이룹니다. 들여쓰기는 짝을 정하지 못합니다.

```c
#include <stdio.h>

int main(void)
{
    int a = 5, b = 10;

    if (a > 3)
        if (b < 5)
            printf("X\n");
        else
            printf("Y\n");
    printf("END\n");
    return 0;
}
```

```text
Y
END
```

| a, b | 바깥 if (`a > 3`) | 안쪽 if (`b < 5`) | 출력 |
|---|---|---|---|
| 5, 10 | 참 | 거짓 → 짝인 else 실행 | Y, END |
| 1, 10 | **거짓** → 안쪽 if와 else 모두 건너뜀 | — | END |

> 위 코드는 else가 바깥 if의 짝처럼 보이게 쓰여 있지만, 실제로는 **안쪽 if의 짝**입니다. 그래서 a가 1이면 아무것도 고르지 않고 END만 출력됩니다. gcc 같은 컴파일러도 이 코드에 "중괄호를 쓰라"는 경고를 냅니다. 실무에서는 이런 혼동을 막으려고 항상 중괄호를 씁니다.
{: .prompt-tip }

![else가 가장 가까운 안쪽 if와 짝이 되어 a = 5, b = 10이면 Y와 END, a = 1이면 END만 출력되는 구조](/assets/img/posts/2026-12-12-oa-35-dangling-else.svg){: width="680" height="300" }

## 1.2 조건 연산자로 쓴 조건문

간단한 if-else는 34번에서 배운 **삼항 조건 연산자**로 한 줄에 쓸 수 있습니다.

```c
condition ? statement_if_true : statement_if_false
```

| if-else 문 | 조건 연산자 |
|---|---|
| `if (a > b) big = a; else big = b;` | `big = a > b ? a : b;` |
| `if (i > j) k = i - j; else k = i + j;` | `k = (i > j) ? (i - j) : (i + j);` |

i = 7, j = 9이면 `i > j`가 거짓이므로 k = i + j = **16**입니다.

![if-else 문의 조건, 참일 때 값, 거짓일 때 값이 조건 연산자 한 줄의 같은 자리로 옮겨지는 모습](/assets/img/posts/2026-12-12-oa-35-ternary-map.svg){: width="680" height="220" }


# 2. switch 문

**switch 문**은 하나의 식의 **값**에 따라 여러 갈래 중 하나로 가는 다중 분기문입니다.

```c
switch (expression) {
case value1:
    statement1;      /* expression == value1 */
    break;
case value2:
    statement2;      /* expression == value2 */
    break;
default:
    statement3;      /* no case matched */
    break;
}
```

| 규칙 | 설명 |
|---|---|
| 식의 자료형 | **정수형**이나 **문자형**(`int`, `char` 등)만 됩니다. **실수(`float`, `double`)와 문자열은 안 됩니다** |
| case 값 | `1`, `'A'`처럼 **상수**여야 하며, 같은 값을 두 번 쓸 수 없습니다 |
| `break` | 실행 후 switch 문을 **빠져나갑니다** |
| `default` | 어떤 case에도 해당하지 않을 때 실행합니다. 생략할 수 있습니다 |
| <b style="color:#e03131">break가 없으면</b> | 일치한 case부터 **break를 만날 때까지(또는 끝까지) 아래 case들을 이어서 실행**합니다 |

break가 없어 아래로 계속 실행되는 것을 <b style="color:#e03131">폴스루(fall-through)</b> 라고 합니다. switch 코드 문제는 대부분 이것을 묻습니다.

![switch 식의 값과 같은 case의 문장을 실행하고 break로 switch 밖으로 나가며, break가 없으면 아래 문장으로 이어지는 순서도](/assets/img/posts/2026-12-12-oa-35-switch-flow.svg){: width="660" height="340" }

```c
#include <stdio.h>

int main(void)
{
    int n = 2, s = 0;

    switch (n) {
    case 1: s += 1;
    case 2: s += 2;
    case 3: s += 3;
        break;
    case 4: s += 4;
    default: s += 10;
    }
    printf("%d\n", s);
    return 0;
}
```

```text
5
```

| n | 들어가는 곳 | 실행되는 문장 | s |
|---|---|---|---|
| 1 | case 1 | +1, +2, +3, break | **6** |
| 2 | case 2 | +2, +3, break | **5** |
| 3 | case 3 | +3, break | **3** |
| 4 | case 4 | +4, 이어서 default의 +10 (break 없음) | **14** |
| 9 | default | +10 | **10** |

> switch 추적은 **"일치한 case에서 시작해 break까지 아래로 쭉"** 입니다. case 값과 상관없이 그 아래 문장은 모두 실행된다는 점, default도 위치가 아래에 있으면 함께 실행된다는 점에 주의합니다.
{: .prompt-tip }

![n이 1, 2, 3, 4, 9일 때 들어가는 case부터 break까지 실행되는 줄과 결과 s = 6, 5, 3, 14, 10](/assets/img/posts/2026-12-12-oa-35-fallthrough-n.svg){: width="680" height="362" }

폴스루를 일부러 이용하면 **여러 값에 같은 처리**를 할 수 있습니다. 다음은 점수를 10으로 나눈 **몫**으로 학점을 정하는 예입니다.

```c
#include <stdio.h>

int main(void)
{
    int score = 87;

    switch (score / 10) {
    case 10:
    case 9:
        printf("A\n");
        break;
    case 8:
        printf("B\n");
        break;
    case 7:
        printf("C\n");
        break;
    default:
        printf("F\n");
    }
    return 0;
}
```

```text
B
```

87 / 10은 정수 나눗셈이므로 **8**입니다. 100점이면 몫이 10이고, `case 10:`에 문장이 없으므로 아래 `case 9:`로 내려가 A가 출력됩니다.

![87 / 10 = 8은 case 8로 가서 B, 100 / 10 = 10은 빈 case 10에서 case 9로 내려가 A가 되는 모습](/assets/img/posts/2026-12-12-oa-35-score-switch.svg){: width="660" height="272" }


# 3. for 문

**for 문**은 **반복 횟수가 정해져 있을 때** 주로 쓰는 반복문입니다.

```c
for (initialization; condition; increment) {
    statements;
}
```

| 부분 | 실행 시점 |
|---|---|
| ① 초기식 | 반복을 시작할 때 **딱 한 번** |
| ② 조건식 | 매 회차 시작 전. **참이면** 본문 실행, **거짓이면** for 문 종료 |
| ③ 본문 | 조건이 참일 때 실행 |
| ④ 증감식 | 본문을 한 번 실행할 때마다 |

실행 순서는 **① → ② → ③ → ④ → ② → ③ → ④ → … → ②(거짓) → 종료**입니다.

![for (i = 1; i <= 10; i = i + 2) 문의 ① 초기식, ② 조건식, ③ 본문, ④ 증감식 실행 순서](/assets/img/posts/2026-12-12-oa-35-for-flow.svg){: width="660" height="370" }

**예 1 —** <b style="color:#e03131">1부터 10까지 홀수의 합</b>

```c
#include <stdio.h>

int main(void)
{
    int i;
    int sum = 0;

    for (i = 1; i <= 10; i = i + 2)
        sum = sum + i;
    printf("%d\n", sum);
    return 0;
}
```

```text
25
```

| 회차 | i | 조건 `i <= 10` | sum = sum + i |
|---|---|---|---|
| 1 | 1 | 참 | 0 + 1 = 1 |
| 2 | 3 | 참 | 1 + 3 = 4 |
| 3 | 5 | 참 | 4 + 5 = 9 |
| 4 | 7 | 참 | 9 + 7 = 16 |
| 5 | 9 | 참 | 16 + 9 = 25 |
| — | 11 | **거짓** → 종료 | 25 |

| 줄 | 하는 일 |
|---|---|
| `int i;` | 반복에 쓸 정수형 변수 i 선언 |
| `int sum = 0;` | 합계를 저장할 변수 sum을 0으로 초기화 |
| `for (i = 1; i <= 10; i = i + 2)` | i를 1부터 시작해 2씩 늘리며(1, 3, 5, 7, 9) 10 이하인 동안 반복 |
| `sum = sum + i;` | sum에 현재 i를 누적 |
| `printf("%d\n", sum);` | 최종 합 25를 10진 정수로 출력 |

> 반복이 끝난 뒤 i는 9가 아니라 **11**입니다. 조건이 거짓이 되는 값까지 증가해야 반복이 끝나기 때문입니다. "반복 후 i의 값"을 묻는 문제에 주의합니다.
{: .prompt-tip }

![i가 1, 3, 5, 7, 9로 2씩 커지며 sum이 1, 4, 9, 16, 25가 되고 i = 11에서 조건이 거짓이 되어 멈추는 수직선](/assets/img/posts/2026-12-12-oa-35-for-ex1-line.svg){: width="680" height="230" }

**예 2 — 감소하는 for 문**

```c
#include <stdio.h>

int main(void)
{
    int i;

    for (i = 10; i > 0; i -= 3)
        printf("%d ", i);
    printf("\nafter: %d\n", i);
    return 0;
}
```

```text
10 7 4 1 
after: -2
```

i가 10, 7, 4, 1일 때 4번 출력하고, 1에서 3을 빼 **-2**가 되면 `i > 0`이 거짓이 되어 끝납니다.

![i가 10, 7, 4, 1로 3씩 줄어 출력되고 -2에서 i > 0이 거짓이 되어 멈추는 수직선](/assets/img/posts/2026-12-12-oa-35-for-ex2-line.svg){: width="680" height="210" }

**예 3 — 조건식으로 끝을 정하는 for 문** — 조건식에 반복 변수가 아닌 다른 변수를 써도 됩니다. 콤마 연산자(34번)로 초기식 두 개를 함께 씁니다.

```c
#include <stdio.h>

int main(void)
{
    int sum, i;

    for (sum = 0, i = 1; sum < 20; i++) {
        sum += i;
        printf("sum : %d, i : %d\n", sum, i);
    }
    return 0;
}
```

```text
sum : 1, i : 1
sum : 3, i : 2
sum : 6, i : 3
sum : 10, i : 4
sum : 15, i : 5
sum : 21, i : 6
```

sum이 21이 되어 `sum < 20`이 거짓이 되면 끝납니다. 이때 증감식이 한 번 더 실행되었으므로 반복 후 i는 7입니다.

![i = 1부터 6까지 더할 때 sum이 1, 3, 6, 10, 15, 21로 커지다 20을 넘는 순간 멈추는 막대그래프](/assets/img/posts/2026-12-12-oa-35-for-ex3-bars.svg){: width="660" height="316" }

## 3.1 중첩 for 문

for 문 안에 for 문이 있으면 <b style="color:#e03131">바깥 반복 1회마다 안쪽 반복이 처음부터 끝까지</b> 실행됩니다.

```c
#include <stdio.h>

int main(void)
{
    int i, j;

    for (i = 1; i <= 4; i++) {
        for (j = 1; j <= i; j++)
            printf("*");
        printf("\n");
    }
    return 0;
}
```

```text
*
**
***
****
```

| i | 안쪽 j의 범위 | 찍히는 `*` 수 |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 1 ~ 2 | 2 |
| 3 | 1 ~ 3 | 3 |
| 4 | 1 ~ 4 | 4 |

안쪽 `printf("*")`는 모두 1 + 2 + 3 + 4 = **10번** 실행됩니다. 안쪽 범위가 바깥과 상관없이 `j = 0; j < 4`처럼 고정이면 실행 횟수는 바깥 횟수 × 안쪽 횟수입니다.

![안쪽 범위가 j <= i이면 별이 1 + 2 + 3 + 4 = 10번, j = 0 ~ 3으로 고정이면 4 × 4 = 16번 찍히는 격자](/assets/img/posts/2026-12-12-oa-35-nested-stars.svg){: width="660" height="270" }


# 4. while 문과 do-while 문

## 4.1 while 문

**while 문**은 조건식이 <b style="color:#e03131">참인 동안</b> 본문을 반복합니다. 본문을 실행하기 **전에** 조건을 검사하므로, 처음부터 조건이 거짓이면 본문은 **한 번도 실행되지 않습니다.**

```c
while (condition) {
    statements;
}
```

## 4.2 do-while 문

<b style="color:#e03131">do-while 문</b>은 본문을 **먼저 한 번 실행한 뒤** 조건을 검사합니다. 따라서 본문은 <b style="color:#e03131">최소 한 번은 반드시</b> 실행됩니다. `while (조건)` 뒤에 **세미콜론**이 붙는 점에 주의합니다.

```c
do {
    statements;
} while (condition);
```

![조건을 먼저 검사하는 while 문과 본문을 먼저 실행하는 do-while 문의 순서도 비교](/assets/img/posts/2026-12-12-oa-35-while-dowhile.svg){: width="620" height="320" }

> **[기출 보충]** do-while 문도 while 문처럼 조건이 <b style="color:#e03131">참인 동안</b> 반복하고 거짓이 되면 끝납니다. "조건이 **거짓인 동안** 반복한다"는 틀린 설명입니다. 또 `printf("%d", n++)`처럼 출력 인수에 후위 증가가 있으면 <b style="color:#e03131">증가 전 값이 출력</b>되므로, 마지막 줄에 찍히는 n은 반복이 끝난 뒤의 n보다 1 작습니다.
{: .prompt-info }

![n = 1, t = 0에서 do-while이 t에 1부터 5까지 더하며 1 1, 2 3, 3 6, 4 10, 5 15를 출력하고 n = 6에서 조건이 거짓이 되어 끝나는 추적 표](/assets/img/posts/2026-12-12-oa-35-x-dowhile-postinc-trace.svg){: width="680" height="400" }

## 4.3 세 반복문 비교

sum이 20 미만인 동안 1, 2, 3, …을 더하는 같은 일을 세 반복문으로 써 봅니다.

```c
#include <stdio.h>

int main(void)
{
    int sum = 0, i = 1;

    while (sum < 20) {
        sum = sum + i;
        i = i + 1;
    }
    printf("while: sum=%d i=%d\n", sum, i);

    sum = 0;
    i = 1;
    do {
        sum = sum + i;
        i = i + 1;
    } while (sum < 20);
    printf("do-while: sum=%d i=%d\n", sum, i);
    return 0;
}
```

```text
while: sum=21 i=7
do-while: sum=21 i=7
```

| 회차 | 조건 검사(while) | sum | i(본문 실행 후) |
|---|---|---|---|
| 1 | 0 < 20 참 | 1 | 2 |
| 2 | 1 < 20 참 | 3 | 3 |
| 3 | 3 < 20 참 | 6 | 4 |
| 4 | 6 < 20 참 | 10 | 5 |
| 5 | 10 < 20 참 | 15 | 6 |
| 6 | 15 < 20 참 | 21 | 7 |
| — | 21 < 20 **거짓** → 종료 | 21 | 7 |

본문은 **6번** 실행되고 sum은 **21**입니다. 이 예처럼 처음 조건이 참이면 while과 do-while의 결과는 같습니다. 차이는 **처음부터 조건이 거짓일 때** 드러납니다.

```c
#include <stdio.h>

int main(void)
{
    int i = 10;

    while (i < 5) {
        printf("while %d\n", i);
        i++;
    }
    do {
        printf("do %d\n", i);
        i++;
    } while (i < 5);
    return 0;
}
```

```text
do 10
```

| 구분 | for | while | do-while |
|---|---|---|---|
| 조건 검사 시점 | 본문 **전** | 본문 **전** | 본문 **후** |
| 최소 실행 횟수 | 0번 | 0번 | **1번** |
| 주로 쓰는 경우 | 반복 횟수가 정해짐 | 반복 횟수를 미리 모름 | 일단 한 번은 실행해야 함(메뉴 입력 등) |
| 문법상 주의 | `for (초기; 조건; 증감)` | `while (조건)` | `} while (조건);` 세미콜론 |

![i = 10에서 while은 조건부터 거짓이라 0번, do-while은 printf를 먼저 실행해 do 10을 1번 출력하는 비교](/assets/img/posts/2026-12-12-oa-35-min-exec.svg){: width="660" height="250" }

> <b style="color:#e03131">무한 반복</b>은 <code style="color:#e03131">while (1) { ... }</code>이나 `for (;;) { ... }`로 씁니다. 조건이 항상 참이므로 안에서 <code style="color:#e03131">break</code>(5절)로 빠져나와야 합니다.
{: .prompt-info }


# 5. break와 continue

| 문장 | 동작 | 비유 |
|---|---|---|
| <code style="color:#e03131">break</code> | 반복문(또는 switch)을 <b style="color:#e03131">즉시 빠져나감</b> | 달리기를 **그만두고** 경기장을 나감 |
| <code style="color:#e03131">continue</code> | 이번 회차의 남은 문장을 건너뛰고 <b style="color:#e03131">다음 회차로</b> 감 | 이번 바퀴만 **건너뛰고** 계속 달림 |

![continue는 남은 문장 B를 건너뛰고 다음 회차로, break는 문장 B를 건너뛰고 반복문 밖으로 가는 순서도](/assets/img/posts/2026-12-12-oa-35-break-continue.svg){: width="680" height="300" }

**continue 예 — 3의 배수를 빼고 더하기**

```c
#include <stdio.h>

int main(void)
{
    int i, sum = 0;

    for (i = 1; i <= 10; i++) {
        if (i % 3 == 0)
            continue;
        sum += i;
    }
    printf("%d\n", sum);
    return 0;
}
```

```text
37
```

1~10의 합 55에서 3, 6, 9를 뺀 1 + 2 + 4 + 5 + 7 + 8 + 10 = **37**입니다. `for` 문에서 continue를 만나면 증감식 `i++`로 가서 반복이 계속됩니다.

![1부터 10 중 3, 6, 9에서 continue가 실행되어 나머지 수의 합이 37이 되는 모습](/assets/img/posts/2026-12-12-oa-35-continue-ex.svg){: width="640" height="200" }

**break 예 — 제곱이 50을 넘는 첫 수 찾기**

```c
#include <stdio.h>

int main(void)
{
    int n = 1;

    while (1) {
        if (n * n > 50)
            break;
        n++;
    }
    printf("%d\n", n);
    return 0;
}
```

```text
8
```

7 × 7 = 49는 50을 넘지 않고, 8 × 8 = 64에서 처음으로 넘으므로 break가 실행되어 n = **8**에서 끝납니다.

![n * n이 1, 4, 9, …, 49로 50 이하이다가 n = 8에서 64가 되어 break가 실행되는 막대그래프](/assets/img/posts/2026-12-12-oa-35-break-ex.svg){: width="640" height="290" }

> break는 **자기를 둘러싼 가장 안쪽** 반복문(또는 switch) 하나만 빠져나갑니다. 중첩 반복문의 안쪽에서 break하면 바깥 반복은 계속됩니다. switch 안의 break는 switch만 빠져나가고, switch를 감싼 반복문은 계속됩니다.
{: .prompt-tip }

기출에서는 한 반복문 안에 continue와 break를 함께 넣고 합계를 묻습니다. 회차마다 **더함·건너뜀·끝냄** 중 무엇인지 표시하며 따라갑니다.

![i = 1부터 9까지 반복하며 3과 6은 continue로 건너뛰고 8에서 break로 끝나 sum이 1, 3, 7, 12, 19가 되는 추적](/assets/img/posts/2026-12-12-oa-35-x-continue-break-trace.svg){: width="680" height="330" }

**[참고] goto 문** — `goto 레이블;`은 같은 함수 안의 레이블 위치로 무조건 이동합니다. 흐름을 알아보기 어렵게 만들어 구조적 프로그래밍(32번)에서는 쓰지 않도록 권장합니다.


# 6. 제어문 코드 추적

코드 추적 문제는 **변수 표를 만들고 한 회차씩 값을 적는 것**이 가장 확실합니다.

## 6.1 if-else와 16진수 출력

```c
#include <stdio.h>

int main(void)
{
    int a = 3, b = 10;

    if (b > 5)
        printf("%x\n", a + b);
    else
        printf("%x\n", b - a);
    return 0;
}
```

```text
d
```

`b > 5`가 참이므로 a + b = 13을 출력합니다. 서식이 `%x`(16진수)이므로 13은 **d**로 나옵니다(33번). 같은 코드에서 b가 4라면 `b > 5`가 거짓이므로 b - a = 1이 출력됩니다.

![a = 3, b = 10에서 b > 5가 참이라 a + b = 13을 고르고 %x 서식으로 d가 출력되는 흐름](/assets/img/posts/2026-12-12-oa-35-hex-branch.svg){: width="640" height="200" }

## 6.2 각 자리 숫자의 합

`%`로 일의 자리를 꺼내고 `/`로 일의 자리를 떼어 내는 반복입니다.

```c
#include <stdio.h>

int main(void)
{
    int n = 1234, sum = 0;

    while (n > 0) {
        sum += n % 10;
        n /= 10;
    }
    printf("%d\n", sum);
    return 0;
}
```

```text
10
```

| 회차 | n % 10 | sum | n /= 10 |
|---|---|---|---|
| 1 | 4 | 4 | 123 |
| 2 | 3 | 7 | 12 |
| 3 | 2 | 9 | 1 |
| 4 | 1 | 10 | 0 → 종료 |

![1234에서 % 10으로 4, 3, 2, 1을 꺼내 sum이 4, 7, 9, 10이 되고 / 10으로 n이 123, 12, 1, 0이 되는 과정](/assets/img/posts/2026-12-12-oa-35-digit-sum.svg){: width="680" height="230" }

n이 9075라면 5 + 7 + 0 + 9 = **21**이 됩니다.

## 6.3 최대공약수(유클리드 호제법)

```c
#include <stdio.h>

int main(void)
{
    int a = 48, b = 18, r;

    while (b != 0) {
        r = a % b;
        a = b;
        b = r;
    }
    printf("%d\n", a);
    return 0;
}
```

```text
6
```

| 회차 | a | b | r = a % b | 다음 a, b |
|---|---|---|---|---|
| 1 | 48 | 18 | 12 | 18, 12 |
| 2 | 18 | 12 | 6 | 12, 6 |
| 3 | 12 | 6 | 0 | 6, 0 → 종료 |

![(48, 18)이 (18, 12), (12, 6), (6, 0)으로 바뀌어 b가 0일 때의 a = 6이 최대공약수가 되는 과정](/assets/img/posts/2026-12-12-oa-35-gcd.svg){: width="660" height="240" }

## 6.4 조건식 안의 후위 증가

```c
#include <stdio.h>

int main(void)
{
    int i = 0, cnt = 0;

    while (i++ < 5)
        cnt++;
    printf("cnt=%d i=%d\n", cnt, i);
    return 0;
}
```

```text
cnt=5 i=6
```

`i++ < 5`는 **증가하기 전의 i**로 비교한 뒤 i를 1 늘립니다. 0, 1, 2, 3, 4일 때 참이라 cnt는 5가 되고, 5일 때 비교가 거짓이 되지만 **그 비교에서도 i는 증가**하므로 반복이 끝난 뒤 i는 **6**입니다.

![i++ < 5에서 0부터 4까지는 참이라 cnt가 5가 되고, 5 < 5가 거짓인 마지막 비교에서도 i가 6이 되는 모습](/assets/img/posts/2026-12-12-oa-35-postinc-cond.svg){: width="680" height="250" }

## 6.5 반복문 안의 switch

```c
#include <stdio.h>

int main(void)
{
    int i, sum = 0;

    for (i = 1; i <= 3; i++) {
        switch (i) {
        case 1: sum += 1;
        case 2: sum += 10;
            break;
        default: sum += 100;
        }
    }
    printf("%d\n", sum);
    return 0;
}
```

```text
121
```

| i | 실행되는 case | 더하는 값 | sum |
|---|---|---|---|
| 1 | case 1 → break 없어 case 2까지 | 1 + 10 | 11 |
| 2 | case 2 → break | 10 | 21 |
| 3 | default | 100 | 121 |

switch 안의 break는 switch만 빠져나오므로 for 반복은 i = 3까지 계속됩니다.

![i = 1은 case 1부터 break까지, i = 2는 case 2만, i = 3은 default를 실행해 sum이 11, 21, 121이 되는 모습](/assets/img/posts/2026-12-12-oa-35-switch-in-loop.svg){: width="660" height="270" }


# 7. 기출 유형 분석

기출 20회분(1,200문항) 가운데 이 강의 범위에서 **20문항**이 나왔습니다. 거의 모두 코드를 따라가 출력값을 고르는 문제이며, 가장 많이 나온 것은 **for 문 누적 합(5문항)** 입니다.

| 출제 주제 | 문항 수 | 주로 묻는 방식 | 핵심 포인트 |
|---|---|---|---|
| <b style="color:#e03131">for 문 누적(홀수·짝수 합, 중첩 for)</b> | 5 | 코드 | `i += 2`면 1, 3, 5 …만 더함(1~10 홀수 합 **25**), 중첩은 바깥 1회마다 안쪽 **전체 반복** |
| <b style="color:#e03131">while 문과 나머지 조건</b> | 4 | 코드 | `k % 4 == 0`처럼 **조건이 참인 회차만** 출력, 1~10 합은 **55** |
| <b style="color:#e03131">if 문(관계·나머지·홀짝·중첩)</b> | 4 | 코드 | 독립된 if는 **모두 검사**, `x % 2 == 1`이면 **홀수** |
| <b style="color:#e03131">switch 문(다중 분기·fall-through)</b> | 3 | 코드·정의 | 값에 따라 갈래를 나누는 **다중 분기**, **break가 없으면** 아래 case까지 실행 |
| do-while 문 | 2 | 구분·코드 | **최소 1번** 실행, 조건이 **참인 동안** 반복, 끝에 세미콜론 |
| continue·break | 2 | 코드 | continue는 **다음 회차로**, break는 **반복 종료** |

> **기출에서 자주 걸리는 함정**
> - do-while 문은 "조건이 거짓인 동안 반복"하지 않습니다. 참인 동안 반복하고, 다만 첫 회는 조건 없이 실행합니다.
> - switch에서 break가 없는 case 다음 줄은 case 값과 상관없이 실행됩니다. `case 2: r *= 3;` 뒤에 break가 없으면 `case 3`의 문장도 실행됩니다.
> - `for (i = 1; i <= 10; i += 2)`는 1, 3, 5, 7, 9만 더해 25입니다. 10은 더하지 않습니다.
> - "출력될 수 있는 값"을 묻는 while 문제는 출력식(`k - 2`, `i + 3` 등)까지 적용한 값을 골라야 합니다.
{: .prompt-warning }

# 8. 확인 문제

> **1.** 다음 C 프로그램의 실행 결과는? (단답형)  
>    `int i, sum = 0;`  
>    `for (i = 2; i <= 10; i = i + 2) sum = sum + i;`  
>    `printf("%d", sum);`
{: .prompt-tip }

**정답과 해설:** **30** i가 2, 4, 6, 8, 10일 때 더하므로 sum = 2 + 4 + 6 + 8 + 10 = 30이다. i가 12가 되면 조건이 거짓이 되어 끝난다(3절).

> **2.** 다음 if-else 문을 삼항 조건 연산자로 바르게 바꾼 것은?  
>    `int i = 5, j = 8, k;`  
>    `if (i < j) k = j - i; else k = i + j;`  
>    ① k = (i < j) ? (i + j) : (j - i);  
>    ② k = (i > j) ? (j - i) : (i + j);  
>    ③ k = (i < j) ? (j - i) : (i + j);  
>    ④ k = (i < j) : (j - i) ? (i + j);
{: .prompt-tip }

**정답과 해설:** **③** "조건 ? 참일 때 : 거짓일 때" 순서이다. ①은 참·거짓 값이 바뀌었고, ②는 조건을 뒤집었는데 값은 그대로 두었으며, ④는 문법이 틀렸다(1.2절).

> **3.** 다음 프로그램의 출력 결과는?  
>    `int a = 6, b = 9;`  
>    `if (a > 5) printf("%x", a + b);`  
>    `else printf("%x", b - a);`  
>    ① 15  
>    ② f  
>    ③ 3  
>    ④ 17
{: .prompt-tip }

**정답과 해설:** **②** a > 5가 참이므로 a + b = 15를 출력한다. %x는 16진수 서식이므로 15는 f이다. 17은 8진수(%o)로 출력했을 때의 값이다(6.1절).

> **4.** 다음 while 문이 끝날 때까지 반복 본문이 실행되는 횟수는?  
>    `int sum = 0, i = 1;`  
>    `while (sum < 30) { sum = sum + i; i = i + 1; }`  
>    ① 6번  
>    ② 7번  
>    ③ 8번  
>    ④ 9번
{: .prompt-tip }

**정답과 해설:** **③** sum은 1, 3, 6, 10, 15, 21, 28, 36으로 변한다. 28일 때까지는 30 미만이라 계속 돌고, 8번째에 36이 되어 끝나므로 8번 실행된다(4.3절).

> **5.** 반복할 문장을 먼저 실행한 뒤 조건을 검사하여, 조건과 관계없이 최소 한 번은 반드시 실행되는 반복문은?  
>    ① for 문  
>    ② while 문  
>    ③ do-while 문  
>    ④ switch 문
{: .prompt-tip }

**정답과 해설:** **③** do-while 문은 본문을 실행한 뒤 조건을 검사한다. for·while은 조건을 먼저 검사하므로 0번 실행될 수 있고, switch는 반복문이 아니다(4절).

> **6.** 다음 프로그램의 실행 결과는?  
>    `int n = 3, r = 0;`  
>    `switch (n) {`  
>    `case 1: r += 5;`  
>    `case 3: r += 3;`  
>    `case 5: r += 1; break;`  
>    `default: r += 10;`  
>    `}`  
>    `printf("%d", r);`  
>    ① 3  
>    ② 4  
>    ③ 9  
>    ④ 14
{: .prompt-tip }

**정답과 해설:** **②** n이 3이므로 case 3에서 시작한다. break가 없어 case 5까지 이어서 실행하므로 r = 3 + 1 = 4이고, break에서 빠져나와 default는 실행되지 않는다(2절).

> **7.** 다음 프로그램의 실행 결과는?  
>    `int i, sum = 0;`  
>    `for (i = 1; i <= 10; i++) { if (i % 4 == 0) continue; sum += i; }`  
>    `printf("%d", sum);`  
>    ① 12  
>    ② 43  
>    ③ 45  
>    ④ 55
{: .prompt-tip }

**정답과 해설:** **②** 4의 배수(4, 8)일 때는 continue로 더하기를 건너뛴다. 1~10의 합 55에서 4 + 8 = 12를 빼면 43이다(5절).

> **8.** 다음 프로그램을 실행한 뒤 출력되는 i와 s의 값은?  
>    `int i, s = 0;`  
>    `for (i = 1; ; i++) { s += i; if (s >= 15) break; }`  
>    `printf("%d %d", i, s);`  
>    ① 5 15  
>    ② 6 15  
>    ③ 5 10  
>    ④ 6 21
{: .prompt-tip }

**정답과 해설:** **①** s는 1, 3, 6, 10, 15로 늘어난다. i가 5일 때 s가 15가 되어 break로 빠져나오므로 증감식은 더 실행되지 않고 i는 5이다(5절).

> **9.** C언어의 switch 문에서 조건식의 결과로 사용할 수 **없는** 자료형은?  
>    ① int  
>    ② char  
>    ③ double  
>    ④ short
{: .prompt-tip }

**정답과 해설:** **③** switch의 식은 정수형이나 문자형만 쓸 수 있다. double·float 같은 실수형과 문자열은 쓸 수 없다(2절).

> **10.** 다음 중첩 반복문이 끝났을 때 cnt의 값은?  
>    `int i, j, cnt = 0;`  
>    `for (i = 0; i < 3; i++)`  
>    `for (j = i; j < 3; j++)`  
>    `cnt++;`  
>    ① 3  
>    ② 6  
>    ③ 9  
>    ④ 12
{: .prompt-tip }

**정답과 해설:** **②** 안쪽 j는 i부터 2까지 돈다. i = 0일 때 3번, i = 1일 때 2번, i = 2일 때 1번이므로 cnt = 3 + 2 + 1 = 6이다(3.1절).

> **11.** 다음 프로그램의 실행 결과는?  
>    `int a = 0;`  
>    `if (a = 5) printf("T"); else printf("F");`  
>    `printf("%d", a);`  
>    ① F0  
>    ② F5  
>    ③ T0  
>    ④ T5
{: .prompt-tip }

**정답과 해설:** **④** `a = 5`는 비교가 아니라 대입이다. a에 5가 저장되고 식의 값 5가 0이 아니므로 참이 되어 T를 출력하고, 이어서 a의 값 5를 출력한다(1.1절).

> **12.** 다음 프로그램의 실행 결과는?  
>    `int i = 0, c = 0;`  
>    `while (i++ < 3) c += i;`  
>    `printf("%d %d", c, i);`  
>    ① 3 3  
>    ② 6 3  
>    ③ 6 4  
>    ④ 3 4
{: .prompt-tip }

**정답과 해설:** **③** 비교는 증가 전의 i로 하고, 본문에서는 증가한 i를 더한다. i가 0, 1, 2일 때 참이 되어 c = 1 + 2 + 3 = 6이다. i가 3일 때 비교가 거짓이 되지만 그때도 i가 증가하여 4가 된다(6.4절).

**▶ 2026년 1·2회 기출 변형 문제**

> **13.** (2026-1회 기출 변형) 다음 프로그램의 실행 결과는?
>
> ```c
> int n = 10, go = 1;
> do {
>     n += 3;
>     if (n > 15)
>         go = 0;
> } while (go);
> printf("%d", n);
> ```
>
>    ① 13  
>    ② 16  
>    ③ 19  
>    ④ 15
{: .prompt-tip }

**정답과 해설:** **②** do-while은 본문을 먼저 실행한 뒤 조건을 검사한다. 1회차 n = 13(go = 1이라 계속), 2회차 n = 16이 되어 16 > 15이므로 go = 0, 조건이 거짓이 되어 끝난다(4.2절).

> **14.** (2026-1회 기출 변형) 다음 프로그램의 실행 결과는?
>
> ```c
> int i;
> for (i = 1; ; i += 3) {
>     if (i > 10)
>         break;
> }
> printf("%d", i);
> ```
>
>    ① 10  
>    ② 12  
>    ③ 13  
>    ④ 무한 반복되어 출력이 없다
{: .prompt-tip }

**정답과 해설:** **③** 조건식을 비운 for 문은 무한 반복이지만, 안의 break로 빠져나온다. i는 1, 4, 7, 10, 13으로 늘고, 13 > 10이 처음 참이 될 때 break하므로 13이 출력된다(3절, 5절).

> **15.** (2026-2회 기출 변형) 다음 프로그램의 실행 결과는?
>
> ```c
> int cnt = 0;
> for (int i = 1; i <= 30; i++) {
>     if (i % 4 == 0)
>         continue;
>     if (i == 22)
>         break;
>     cnt++;
> }
> printf("%d", cnt);
> ```
>
>    ① 16  
>    ② 17  
>    ③ 21  
>    ④ 22
{: .prompt-tip }

**정답과 해설:** **①** i가 22가 되면 break로 끝나므로 1~21만 센다. 그중 4의 배수 4, 8, 12, 16, 20의 5개는 continue로 건너뛰므로 21 - 5 = 16이다(5절).

> **16.** (2026-2회 기출 변형) 다음 프로그램의 실행 결과는?
>
> ```c
> int cnt = 0, lim = 40;
> while (1) {
>     lim /= 3;
>     cnt++;
>     if (cnt > lim)
>         break;
> }
> printf("%d, %d", cnt, lim);
> ```
>
>    ① 0, 40  
>    ② 2, 4  
>    ③ 1, 3  
>    ④ 3, 1
{: .prompt-tip }

**정답과 해설:** **④** `while (1)`은 무한 반복이므로 break로만 끝난다. lim은 정수 나눗셈으로 13 → 4 → 1이 되고, cnt는 1 → 2 → 3이 된다. 3 > 1이 처음 참이 될 때 빠져나오므로 "3, 1"이다(4.3절, 5절).

> **17.** (2026-2회 기출 변형) 다음 프로그램을 실행했을 때 출력될 수 있는 값은?
>
> ```c
> int k = 1;
> while (k < 40) {
>     if (k % 6 == 0)
>         printf("%d\n", k + 1);
>     k++;
> }
> ```
>
>    ① 12  
>    ② 24  
>    ③ 25  
>    ④ 36
{: .prompt-tip }

**정답과 해설:** **③** k가 6의 배수(6, 12, 18, 24, 30, 36)일 때만 k + 1을 출력하므로 7, 13, 19, 25, 31, 37이 출력된다. 보기 중에서는 25뿐이다(4.1절).

**▶ 기출 20회분 유형 변형 문제**

> **18.** 다음 C 코드에서 **마지막으로** 출력되는 줄은?  
>    `int n = 1, t = 0;`  
>    <code>do { t += n; printf("%d %d\n", n++, t); } while (n &lt; 6);</code>  
>    ① 5 15  
>    ② 6 15  
>    ③ 6 21  
>    ④ 5 10
{: .prompt-tip }

**정답과 해설:** **①** t는 1, 3, 6, 10, 15로 늘어난다. 마지막 회차에서 `n++`는 증가 전 값 5를 넘기므로 "5 15"가 출력되고, 그 뒤 n이 6이 되어 `6 < 6`이 거짓이라 끝난다(4.2절).

> **19.** 다음 C 코드의 실행 결과는?  
>    `int i, sum = 0;`  
>    `for (i = 1; i <= 9; i++) { if (i % 3 == 0) continue; if (i > 7) break; sum += i; }`  
>    `printf("%d", sum);`  
>    ① 12  
>    ② 19  
>    ③ 27  
>    ④ 28
{: .prompt-tip }

**정답과 해설:** **②** 3과 6은 continue로 건너뛰고, 8에서 `8 > 7`이 참이라 break로 끝난다. sum = 1 + 2 + 4 + 5 + 7 = 19이다. break가 없었다면 27이다(5절).

> **20.** 다음 C 코드의 실행 결과는?  
>    `int n = 3, r = 3;`  
>    `switch (n) { case 2: r += 5; break; case 3: r *= 4; case 4: r -= 1; break; default: r = 0; }`  
>    `printf("%d", r);`  
>    ① 7  
>    ② 11  
>    ③ 12  
>    ④ 0
{: .prompt-tip }

**정답과 해설:** **②** case 3에서 r = 3 × 4 = 12가 되고, break가 없으므로 case 4의 `r -= 1`까지 실행되어 11이 된 뒤 break로 빠져나온다(2절).

> **21.** 다음 C 코드의 실행 결과는?  
>    `int i, j, count = 0;`  
>    `for (i = 1; i <= 4; i++) for (j = 1; j <= i; j++) count += j;`  
>    `printf("%d", count);`  
>    ① 10  
>    ② 16  
>    ③ 20  
>    ④ 30
{: .prompt-tip }

**정답과 해설:** **③** i = 1, 2, 3, 4일 때 안쪽 반복은 각각 1, 1 + 2, 1 + 2 + 3, 1 + 2 + 3 + 4를 더한다. count = 1 + 3 + 6 + 10 = 20이다(3.1절).

> **22.** 다음 C 코드를 실행했을 때 출력될 수 있는 값은?  
>    `int i = 0;`  
>    `while (i < 25) { if (i % 7 == 3) printf("%d ", i * 2); i++; }`  
>    ① 10  
>    ② 20  
>    ③ 24  
>    ④ 30
{: .prompt-tip }

**정답과 해설:** **②** 7로 나눈 나머지가 3인 i는 3, 10, 17, 24이고 출력은 그 두 배인 6, 20, 34, 48이다. 보기 중에서는 20뿐이다(4.1절).

> **23.** C언어의 do-while 문에 대한 설명으로 옳지 **않은** 것은?  
>    ① 조건이 처음부터 거짓이어도 본문을 한 번은 실행한다.  
>    ② 조건식이 거짓인 동안 본문을 반복한다.  
>    ③ `while (조건)` 뒤에 세미콜론을 붙인다.  
>    ④ 메뉴 입력처럼 일단 한 번은 실행해야 하는 처리에 알맞다.
{: .prompt-tip }

**정답과 해설:** **②** do-while 문도 조건식이 참인 동안 반복하고, 거짓이 되면 끝난다. 다른 점은 조건을 본문 뒤에서 검사하여 최소 한 번은 실행된다는 것이다(4.2절).
