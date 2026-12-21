---
title: "[사무자동화산업기사] 39. 구조체와 구조체 포인터"
date: 2026-12-12 09:39:00 +0900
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

이 글에서는 서로 다른 자료형의 데이터를 하나로 묶는 **구조체(struct)** 를 선언하고 쓰는 방법, 구조체를 여러 개 모은 **구조체 배열**, 구조체를 가리키는 포인터와 **`->` 연산자**, 자료형에 새 이름을 붙이는 **typedef**, 그리고 메모리를 함께 쓰는 **공용체(union)** 를 정리합니다. 포인터의 기본은 37번, 배열과 포인터의 관계는 38번에서 다루었습니다. 그림은 **int 4바이트**로 보고 주소는 0x100처럼 짧게 가정합니다.

| 포인트 | 핵심 질문 |
|---|---|
| 1. 구조체의 선언과 사용 | 구조체는 왜 쓰고, 어떤 순서로 선언·사용하는가 |
| 2. 구조체 배열 | 학생 여러 명의 정보를 어떻게 한 번에 다루는가 |
| 3. 구조체 포인터와 -> 연산자 | `p->x`와 `(*p).x`는 왜 같은가 |
| 4. typedef와 공용체 | typedef는 무엇을 하고, 공용체는 구조체와 무엇이 다른가 |
| 5. 구조체 코드 추적 | 구조체가 섞인 프로그램의 실행 결과를 어떻게 맞히는가 |

> <b style="color:#e03131">붉은 글씨</b>는 2026년 필기 기출(1·2회 문제지), 이기적 CBT 기출 20회분, 2026년 1~3회 응시 후기에서 확인한 키워드입니다. 시험 직전에는 붉은 글씨부터 외웁니다.
{: .prompt-danger }

{% raw %}

# 1. 구조체의 선언과 사용

## 1.1 구조체란

**구조체(Structure)** 는 **서로 연관된 데이터들을 하나로 모아 놓은 사용자 정의 자료형**입니다. 학생 한 명의 이름(문자열)·국어 점수(정수)·평균(실수)처럼 **자료형이 서로 다른 값**들을 메모리에 차례로 배치하고, 하나의 이름으로 묶어 다룹니다. C에서는 예약어 <b style="color:#e03131">struct</b>로 선언합니다. 비슷한 보기로 나오는 `union`(멤버들이 메모리를 함께 씀), `enum`(이름 붙인 정수 상수), `class`(C++·Java의 클래스, 표준 C에는 없음)와 구별합니다.

C에서 프로그래머가 직접 만들어 쓰는 **사용자 정의 자료형**에는 배열, 구조체, 공용체가 있습니다.

| 자료형 | 묶는 데이터 | 요소(멤버)에 접근하는 방법 | 예 |
|---|---|---|---|
| **배열** | **같은** 자료형 여러 개 | 첨자 `a[2]` | 점수 30개 |
| **구조체** | **서로 다른** 자료형 여러 개 | 멤버 이름 `s.kor` | 학생 1명의 이름·점수 |
| **공용체** | 서로 다른 자료형이지만 **한 번에 하나만** 저장 | 멤버 이름 `u.i` | 4.2절 |

> 배열이 **같은 종류의 물건을 담는 계란판**이라면, 구조체는 칸마다 크기가 다른 **도시락 통**입니다. 밥 칸·국 칸·반찬 칸에 각각 다른 것을 담지만 하나의 도시락으로 들고 다닙니다.
{: .prompt-info }

구조체는 다음 **세 단계** 순서로 사용합니다.

| 순서 | 단계 | 예 |
|---|---|---|
| ① | **구조체 선언** — 어떤 멤버로 이루어진 형인지 정의(설계도) | `struct student { ... };` |
| ② | **구조체 변수 선언** — 그 형으로 실제 변수를 만듦 | `struct student s1;` |
| ③ | **구조체 멤버 참조** — `.` 연산자로 멤버를 읽고 씀 | `s1.kor = 90;` |

## 1.2 구조체 선언

구조체 선언은 **새로운 자료형의 설계도**를 만드는 것으로, 이 단계에서는 아직 메모리가 잡히지 않습니다. 여러 함수에서 함께 쓰도록 **보통 함수 바깥(main 위)** 에 선언합니다.

```c
struct student {        /* struct tag name */
    char name[10];      /* member 1 */
    int kor;            /* member 2 */
    int eng;            /* member 3 */
};                      /* semicolon is required */
```

| 부분 | 뜻 |
|---|---|
| `struct` | 구조체를 선언한다는 예약어 |
| `student` | 구조체 이름(태그). 자료형 이름은 `struct student` 전체 |
| `{ ... }` 안의 변수 | **멤버(Member)**. 서로 다른 자료형이어도 됨 |
| 끝의 `;` | 구조체 선언도 하나의 문장이므로 **세미콜론 필수** |

> 구조체 선언의 닫는 중괄호 뒤 **세미콜론을 빠뜨리는 실수**가 흔합니다. 함수 정의 `}` 뒤에는 세미콜론이 없지만, 구조체 선언 `};`에는 있어야 합니다.
{: .prompt-tip }

## 1.3 구조체 변수 선언과 초기화

구조체 선언으로 만든 형을 써서 변수를 만듭니다. 형 이름은 `struct 구조체이름`입니다. 배열처럼 중괄호로 **멤버 순서대로** 초기화할 수 있습니다.

```c
struct student s1 = {"KIM", 90, 80};   /* name, kor, eng in order */
struct student s2;                     /* not initialized yet */
```

구조체 선언과 변수 선언을 한 번에 할 수도 있습니다.

```c
struct point {
    int x;
    int y;
} p1, p2;          /* declare type and two variables together */
```

## 1.4 멤버 참조 — . 연산자

구조체 변수의 멤버는 **멤버 참조 연산자(`.`, 점 연산자)** 로 `구조체변수명.멤버명` 형태로 읽고 씁니다.

```c
#include <stdio.h>
#include <string.h>

struct student {
    char name[10];
    int kor;
    int eng;
};

int main(void) {
    struct student s1 = {"KIM", 90, 80};
    struct student s2;

    strcpy(s2.name, "LEE");        /* s2.name = "LEE" is not allowed */
    s2.kor = 70;
    s2.eng = s1.eng + 5;
    printf("%s %d\n", s1.name, s1.kor + s1.eng);
    printf("%s %d\n", s2.name, s2.kor + s2.eng);
    return 0;
}
```

| 단계 | 실행한 문장 | s1 (name, kor, eng) | s2 (name, kor, eng) |
|---|---|---|---|
| 1 | 선언·초기화 | KIM, 90, 80 | ?, ?, ? |
| 2 | `strcpy(s2.name, "LEE");` | KIM, 90, 80 | **LEE**, ?, ? |
| 3 | `s2.kor = 70;` | KIM, 90, 80 | LEE, **70**, ? |
| 4 | `s2.eng = s1.eng + 5;` | KIM, 90, 80 | LEE, 70, **85** |

```text
KIM 170
LEE 155
```

> 멤버 name은 char 배열이므로 `s2.name = "LEE";`처럼 대입할 수 없고 `strcpy`로 복사해야 합니다(38번 1.2절, 배열 이름에는 대입 불가). 반면 **구조체 변수끼리는 통째로 대입**할 수 있어서 `s2 = s1;`이라고 쓰면 모든 멤버(배열 멤버 포함)가 한 번에 복사됩니다.
{: .prompt-tip }

**구조체의 메모리 배치** — 멤버는 **선언한 순서대로** 메모리에 이어서 놓입니다. `struct point { int x; int y; } pt = {3, 4};`가 0x100번지에 있다면 다음과 같습니다.

![struct point pt = {3, 4}가 0x100번지에 놓인 모습: 멤버 x(0x100, 값 3)와 y(0x104, 값 4)가 각각 4바이트씩 이어져 pt 전체가 8바이트](/assets/img/posts/2026-12-12-oa-39-struct-layout.svg){: width="640" height="330" }

**[참고] 구조체 크기와 패딩** — 구조체 크기는 보통 멤버 크기의 합이지만, CPU가 데이터를 빨리 읽도록 멤버 사이에 빈 바이트(**패딩**)가 들어갈 수 있습니다. 예를 들어 `struct { char c; int n; }`은 1 + 4 = 5바이트가 아니라 대부분의 환경에서 **8바이트**입니다(c 뒤에 3바이트 패딩). 그래서 구조체 크기는 반드시 `sizeof`로 구합니다.

![struct { char c; int n; }에서 c(1바이트) 뒤에 3바이트 패딩이 들어가 n이 0x104에서 시작하고 전체 크기가 8바이트가 되는 모습(주소는 예시)](/assets/img/posts/2026-12-12-oa-39-struct-padding.svg){: width="640" height="300" }


# 2. 구조체 배열

## 2.1 구조체 배열의 선언과 초기화

같은 구조체 변수를 여러 개 쓸 때는 **구조체 배열**을 만듭니다. 학생 30명이라면 `struct student cls[30];`처럼 선언하고, 각 요소는 `cls[i].kor`처럼 **첨자 → 점 → 멤버** 순서로 참조합니다.

```c
struct point {
    int x;
    int y;
};
struct point pts[3] = {{1, 2}, {3, 4}, {5, 6}};
```

![구조체 배열 pts[3]이 0x100부터 8바이트씩 이어진 모습: pts[0](1, 2), pts[1](3, 4), pts[2](5, 6)과 pts[0].x, pts[1].y, pts[2].x + pts[2].y 위치](/assets/img/posts/2026-12-12-oa-39-struct-array.svg){: width="680" height="320" }

| 식 | 값 |
|---|---|
| `pts[0].x` | 1 |
| `pts[1].y` | 4 |
| `pts[2].x + pts[2].y` | 5 + 6 = 11 |

## 2.2 구조체 배열 처리 예시

**예시 1. 합계와 최댓값** — 상품 3개의 금액 합계와 가장 비싼 상품을 찾습니다.

```c
#include <stdio.h>

struct item {
    char name[10];
    int price;
    int qty;
};

int main(void) {
    struct item list[3] = {
        {"PEN", 500, 4}, {"NOTE", 1200, 2}, {"BAG", 9000, 1}
    };
    int i, total = 0, max = 0;

    for (i = 0; i < 3; i++) {
        total += list[i].price * list[i].qty;
        if (list[i].price > list[max].price)
            max = i;
    }
    printf("%d\n", total);
    printf("%s\n", list[max].name);
    return 0;
}
```

| i | `price * qty` | total | max(가장 비싼 상품의 첨자) |
|---|---|---|---|
| 0 | 500 × 4 = 2000 | 2000 | 0 (PEN) |
| 1 | 1200 × 2 = 2400 | 4400 | 1 (NOTE, 1200 > 500) |
| 2 | 9000 × 1 = 9000 | 13400 | 2 (BAG, 9000 > 1200) |

```text
13400
BAG
```

**예시 2. 학생별 총점** — 구조체 안에 점수 배열을 두고 학생별 총점을 구합니다.

```c
#include <stdio.h>

struct student {
    int no;
    int score[3];
};

int main(void) {
    struct student s[3] = {
        {1, {10, 20, 30}}, {2, {30, 40, 0}}, {3, {50, 60, 0}}
    };
    int i, j, sub_total;

    for (i = 0; i < 3; i++) {
        sub_total = 0;
        for (j = 0; j < 3; j++)
            sub_total += s[i].score[j];
        printf("%d: %d\n", s[i].no, sub_total);
    }
    return 0;
}
```

```text
1: 60
2: 70
3: 110
```

`s[i].score[j]`는 "i번 학생 구조체 → score 멤버 → j번 점수" 순서로 읽습니다.


# 3. 구조체 포인터와 -> 연산자

## 3.1 구조체 포인터와 -> 연산자

구조체 변수의 주소를 저장하는 포인터를 **구조체 포인터**라고 합니다. 구조체 포인터로 멤버에 접근할 때는 **간접 멤버 참조 연산자 `->`(화살표 연산자)** 를 씁니다.

```c
#include <stdio.h>

struct point {
    int x;
    int y;
};

int main(void) {
    struct point pt = {3, 4};
    struct point *p = &pt;      /* p holds the address of pt */

    p->x = 10;                  /* pt.x = 10 */
    (*p).y += 5;                /* pt.y = 4 + 5 */
    printf("%d %d\n", pt.x, p->y);
    return 0;
}
```

![구조체 포인터 p(0x200, 값 0x100)가 pt(0x100)를 가리키고, p->x = 10과 (*p).y += 5로 pt의 x가 3에서 10, y가 4에서 9로 바뀌는 단계](/assets/img/posts/2026-12-12-oa-39-arrow-operator.svg){: width="660" height="646" }

```text
10 9
```

| 표현 | 뜻 | 쓰는 상황 |
|---|---|---|
| `pt.x` | 구조체 **변수**의 멤버 | 변수 이름으로 접근 |
| `(*p).x` | p가 가리키는 구조체의 멤버 | 포인터로 접근(괄호 필수) |
| `p->x` | `(*p).x`를 줄여 쓴 것 | 포인터로 접근(보통 이렇게 씀) |

> `.`은 `*`보다 우선순위가 높습니다. 그래서 `*p.x`라고 쓰면 `*(p.x)`로 해석되어 오류가 납니다. 반드시 `(*p).x`로 괄호를 치거나 `p->x`를 씁니다. **변수에는 점(`.`), 포인터에는 화살표(`->`)** 로 외웁니다.
{: .prompt-tip }

**예시.** 기출에서는 `->`와 복합 대입 연산자(`+=`, `*=`)를 섞어 멤버 값을 차례로 바꾼 뒤 결과를 묻습니다. 앞 줄에서 바뀐 값이 다음 줄에 그대로 쓰인다는 점만 놓치지 않으면 됩니다.

```c
#include <stdio.h>

struct T { int m; int n; };

int main(void) {
    struct T t = {5, 2};
    struct T *p = &t;

    p->m += p->n;              /* m = 5 + 2 */
    p->n *= 3;                 /* n = 2 * 3 */
    printf("%d\n", p->m + p->n);
    return 0;
}
```

| 단계 | 실행한 문장 | t.m | t.n |
|---|---|---|---|
| 1 | 선언 | 5 | 2 |
| 2 | `p->m += p->n;` | **7** | 2 |
| 3 | `p->n *= 3;` | 7 | **6** |

![구조체 포인터 p가 t를 가리키고 p->m += p->n으로 m이 5에서 7, p->n *= 3으로 n이 2에서 6이 되어 p->m + p->n = 13을 출력하는 세 단계 그림](/assets/img/posts/2026-12-12-oa-39-x-arrow-compound.svg){: width="680" height="300" }

```text
13
```

## 3.2 구조체 배열과 포인터

구조체 포인터에 정수를 더하면 **구조체 하나의 크기만큼** 이동합니다(37번 3.1절). 2.1절의 `pts` 배열(요소 하나 8바이트)에 포인터를 쓰면 다음과 같습니다.

```c
#include <stdio.h>

struct point {
    int x;
    int y;
};

int main(void) {
    struct point pts[3] = {{1, 2}, {3, 4}, {5, 6}};
    struct point *p = pts;      /* p -> pts[0] */

    printf("%d\n", p->x);           /* pts[0].x */
    printf("%d\n", (p + 1)->y);     /* pts[1].y */
    p++;                            /* p -> pts[1], address + 8 */
    printf("%d\n", p->x + p->y);    /* 3 + 4 */
    printf("%d\n", p[1].x);         /* pts[2].x */
    return 0;
}
```

| 단계 | p가 가리키는 요소(주소) | 식 | 값 |
|---|---|---|---|
| 1 | pts[0] (0x100) | `p->x` | 1 |
| 2 | pts[0] (0x100) | `(p + 1)->y` = pts[1].y | 4 |
| 3 | `p++` → pts[1] (**0x108**) | `p->x + p->y` | 3 + 4 = 7 |
| 4 | pts[1] (0x108) | `p[1].x` = pts[2].x | 5 |

```text
1
4
7
5
```

![구조체 배열 pts에서 p, p + 1, p[1]이 가리키는 요소와 p++가 8바이트 이동하는 모습](/assets/img/posts/2026-12-12-oa-39-struct-array-pointer.svg){: width="640" height="300" }

**[참고] `->`와 증감 연산자** — `->`는 `++`보다 우선순위가 높습니다. 그래서 `++p->x`는 `++(p->x)`로 **멤버 값**을 1 늘리고 p는 그대로입니다. 포인터를 옮기려면 `p++`나 `(++p)->x`처럼 따로 쓰거나 괄호로 묶습니다.

## 3.3 구조체를 함수에 넘기기

구조체 변수를 그대로 넘기면 **멤버 전체가 복사**되어 함수 안에서 바꿔도 원래 변수는 그대로입니다(값에 의한 전달). 원래 구조체를 바꾸려면 **주소를 넘기고** 함수에서 `->`로 접근합니다(37번 4.2절). 구조체가 클 때는 복사 비용을 줄이려고 바꿀 필요가 없어도 포인터로 넘기기도 합니다.

```c
#include <stdio.h>

struct acc {
    int id;
    int bal;
};

void dep_v(struct acc a, int m) {     /* copy of the struct */
    a.bal += m;
}

void dep_p(struct acc *a, int m) {    /* address of the struct */
    a->bal += m;
}

int main(void) {
    struct acc x = {1, 100};

    dep_v(x, 50);
    printf("%d\n", x.bal);
    dep_p(&x, 50);
    printf("%d\n", x.bal);
    return 0;
}
```

```text
100
150
```

| 호출 | 넘긴 것 | 함수 안 접근 | x.bal |
|---|---|---|---|
| `dep_v(x, 50)` | 구조체 복사본 | `a.bal` | 100(그대로) |
| `dep_p(&x, 50)` | x의 주소 | `a->bal` | **150** |

![dep_v(x, 50)은 복사본 a의 bal만 150으로 바꾸고 x.bal은 100 그대로, dep_p(&x, 50)은 포인터 a가 x를 가리켜 x.bal을 150으로 바꾸는 비교(주소는 예시)](/assets/img/posts/2026-12-12-oa-39-pass-struct.svg){: width="680" height="560" }

## 3.4 자기 참조 구조체

멤버 중에 **자기와 같은 구조체를 가리키는 포인터**가 있는 구조체를 **자기 참조 구조체**라고 합니다. 데이터를 화살표로 줄줄이 이어 붙이는 **연결 리스트(Linked List)** 를 만들 때 씁니다.

```c
#include <stdio.h>

struct node {
    int data;
    struct node *next;     /* points to the next node */
};

int main(void) {
    struct node n3 = {30, NULL};
    struct node n2 = {20, &n3};
    struct node n1 = {10, &n2};
    struct node *p;
    int sum = 0;

    for (p = &n1; p != NULL; p = p->next)
        sum += p->data;
    printf("%d\n", sum);
    printf("%d\n", n1.next->next->data);
    return 0;
}
```

![자기 참조 구조체 n1(10) → n2(20) → n3(30)이 next 칸의 주소로 이어지고 n3의 next는 NULL인 연결 리스트, n1.next->next->data = 30(주소는 예시)](/assets/img/posts/2026-12-12-oa-39-linked-list.svg){: width="680" height="316" }

```text
60
30
```

p는 n1 → n2 → n3로 옮겨 가며 10 + 20 + 30 = 60을 더하고, n3의 next가 NULL이면 끝납니다. `n1.next->next->data`는 n1에서 화살표를 두 번 따라간 n3의 data 30입니다.

![for 문에서 p가 n1 → n2 → n3로 옮겨 가며 sum이 10, 30, 60이 되고 p가 NULL이 되면 반복이 끝나는 4단계(주소는 예시)](/assets/img/posts/2026-12-12-oa-39-list-traverse.svg){: width="700" height="812" }


# 4. typedef와 공용체

## 4.1 typedef — 자료형에 새 이름 붙이기

**typedef**는 이미 있는 자료형에 **새로운 이름(별명)** 을 붙입니다. 새 자료형을 만드는 것이 아니라 이름만 하나 더 생깁니다. 구조체에 쓰면 매번 `struct`를 붙이지 않아도 되어 편리합니다.

```c
#include <stdio.h>

typedef int INT32;            /* INT32 means int */

typedef struct point {
    int x;
    int y;
} Point;                      /* Point means struct point */

typedef struct {              /* tag name can be omitted */
    char name[10];
    int score;
} Student;

int main(void) {
    INT32 n = 5;
    Point a = {1, 2};         /* same as: struct point a = {1, 2}; */
    Student s = {"PARK", 88};
    Point *pp = &a;

    pp->y = n * 2;
    printf("%d %d %s %d\n", a.x, a.y, s.name, s.score);
    return 0;
}
```

```text
1 10 PARK 88
```

| 선언 | 뒤에 쓰는 방법 |
|---|---|
| `struct point { ... };` | `struct point a;` (struct 필요) |
| `typedef struct point { ... } Point;` | `Point a;` 또는 `struct point a;` |
| `typedef int INT32;` | `INT32 n;` (`int n;`과 같음) |

> typedef 문장은 **맨 끝 이름이 새 이름**입니다. `typedef int INT32;`에서 새로 생긴 이름은 INT32이고, int는 원래 있던 자료형입니다. `#define`처럼 단순히 글자를 바꾸는 전처리기 명령이 아니라 컴파일러가 처리하는 선언입니다.
{: .prompt-tip }

## 4.2 공용체(union)

**공용체(Union)** 는 선언 모양이 구조체와 같지만 **모든 멤버가 같은 메모리 공간을 함께 씁니다.** 그래서 멤버가 여러 개여도 **한 번에 하나의 값만** 저장할 수 있고, 크기는 **가장 큰 멤버의 크기**가 됩니다. 예약어 **union**으로 선언합니다.

```c
#include <stdio.h>

union data {
    int i;
    char c;
    double d;
};

int main(void) {
    union data u;

    printf("%d\n", (int)sizeof(union data));
    u.i = 65;
    printf("%d\n", u.i);
    u.d = 2.5;                  /* overwrites the same memory */
    printf("%.1f\n", u.d);
    return 0;
}
```

```text
8
65
2.5
```

같은 멤버를 구조체와 공용체로 선언했을 때 메모리 배치는 다음과 같습니다(0x100번지 기준).

![int i, char c, double d를 구조체로 선언하면 패딩 포함 16바이트(0x100~0x110)에 따로 놓이고, 공용체로 선언하면 모두 0x100에서 시작하는 8바이트를 함께 쓰는 비교](/assets/img/posts/2026-12-12-oa-39-struct-vs-union.svg){: width="680" height="500" }

`u.d = 2.5;`를 하면 같은 칸에 있던 `u.i`의 65가 덮어써지므로, 그 뒤 `u.i`를 읽으면 의미 없는 값이 나옵니다. 공용체는 **마지막에 저장한 멤버만** 의미가 있습니다.

![공용체 u에 u.i = 65를 저장한 뒤 u.d = 2.5를 저장하면 같은 8바이트가 덮어써져 65가 사라지는 2단계](/assets/img/posts/2026-12-12-oa-39-union-overwrite.svg){: width="640" height="424" }

## 4.3 구조체와 공용체 비교

| 구분 | 구조체(struct) | 공용체(union) |
|---|---|---|
| 메모리 | 멤버마다 **따로** 공간 | 모든 멤버가 **같은** 공간 공유 |
| 크기 | 멤버 크기의 합 이상(패딩 포함) | **가장 큰 멤버**의 크기 이상 |
| 동시에 저장 | 모든 멤버 값을 동시에 | **하나의 멤버 값만** |
| 멤버 참조 | `.`, `->` | `.`, `->` (구조체와 같음) |
| 쓰임 | 학생·상품처럼 여러 속성을 함께 저장 | 같은 공간을 여러 형으로 번갈아 쓸 때(메모리 절약) |

> 크기 문제가 나오면 구조체는 **더하고**, 공용체는 **가장 큰 것 하나**를 고릅니다. `union { char c; int i; double d; }`의 크기는 1 + 4 + 8 = 13이 아니라 8입니다.
{: .prompt-tip }

**[참고] 열거형(enum)** — 서로 관련된 정수 상수에 이름을 붙이는 사용자 정의 자료형입니다. 값을 지정하지 않으면 **0부터 1씩 증가**하고, 중간에 값을 지정하면 그다음부터 그 값에서 1씩 증가합니다.

```c
enum color { RED, GREEN, BLUE };          /* 0, 1, 2 */
enum level { LOW = 1, MID, HIGH = 10, MAX };   /* 1, 2, 10, 11 */
```


# 5. 구조체 코드 추적

**예제 1.** 구조체 멤버 안의 배열을 채우고 일부만 더하는 문제입니다.

```c
#include <stdio.h>

struct st {
    int a;
    int c[10];
};

int main(void) {
    int i;
    struct st ob1;

    ob1.a = 0;
    for (i = 0; i < 10; i++)
        ob1.c[i] = i * 2;             /* 0, 2, 4, ..., 18 */
    for (i = 1; i < 10; i = i + 2)
        ob1.a = ob1.a + ob1.c[i];     /* c[1] + c[3] + ... + c[9] */
    printf("%d\n", ob1.a);
    return 0;
}
```

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| ob1.c[i] | 0 | **2** | 4 | **6** | 8 | **10** | 12 | **14** | 16 | **18** |

두 번째 반복문은 i = 1, 3, 5, 7, 9에서 실행되므로 ob1.a = 2 + 6 + 10 + 14 + 18 = **50**입니다.

```text
50
```

> 이런 문제는 먼저 배열 값을 표로 다 적고, 두 번째 반복문의 **i가 어떤 값들을 지나는지**(시작값, 조건, 증가량)를 따로 적은 뒤 해당 칸만 더하면 실수가 없습니다.
{: .prompt-tip }

**예제 2.** 구조체 배열을 포인터로 훑고, 포인터 위치를 바꿔 가며 멤버를 읽는 문제입니다.

```c
#include <stdio.h>

struct emp {
    char name[8];
    int age;
    int pay;
};

int main(void) {
    struct emp e[3] = {{"AN", 25, 200}, {"BAEK", 31, 300}, {"CHOI", 28, 250}};
    struct emp *p = e;
    int i, total = 0;

    for (i = 0; i < 3; i++, p++)
        if (p->age >= 28)
            total += p->pay;
    printf("%d\n", total);

    p = e + 1;
    printf("%s %d\n", p->name, (p + 1)->age - p->age);
    printf("%c\n", (p - 1)->name[1]);
    return 0;
}
```

| i | p가 가리키는 요소 | `p->age >= 28` | total |
|---|---|---|---|
| 0 | e[0] AN, 25 | 거짓 | 0 |
| 1 | e[1] BAEK, 31 | 참 | 300 |
| 2 | e[2] CHOI, 28 | 참(28 이상) | 550 |

`p = e + 1` 뒤에는 p가 e[1]을 가리키므로 `p->name`은 BAEK, `(p + 1)->age - p->age`는 28 - 31 = -3, `(p - 1)->name[1]`은 e[0]의 이름 "AN"의 1번 글자 N입니다.

![예제 2의 구조체 배열 e(요소 하나 16바이트)를 p로 훑어 total = 550을 구하고, p = e + 1 뒤 p->name, (p + 1)->age - p->age, (p - 1)->name[1]이 가리키는 칸(주소는 예시)](/assets/img/posts/2026-12-12-oa-39-trace-emp.svg){: width="700" height="716" }

```text
550
BAEK -3
N
```

**예제 3.** 구조체 포인터를 받는 함수로 배열의 값을 바꾸는 문제입니다.

```c
#include <stdio.h>

typedef struct {
    int x;
    int y;
} Pos;

void move(Pos *p, int dx, int dy) {
    p->x += dx;
    p->y += dy;
}

int main(void) {
    Pos pos[2] = {{0, 0}, {5, 5}};
    int i;

    for (i = 0; i < 3; i++)
        move(&pos[i % 2], i, 1);       /* pos[0], pos[1], pos[0] */
    printf("%d %d %d %d\n", pos[0].x, pos[0].y, pos[1].x, pos[1].y);
    return 0;
}
```

| i | 넘긴 주소 `&pos[i % 2]` | dx, dy | 결과 |
|---|---|---|---|
| 0 | &pos[0] | 0, 1 | pos[0] = (0, 1) |
| 1 | &pos[1] | 1, 1 | pos[1] = (6, 6) |
| 2 | &pos[0] | 2, 1 | pos[0] = (2, 2) |

![예제 3에서 move의 매개변수 p가 pos[0], pos[1], pos[0]을 차례로 가리키며 값을 (0, 1), (6, 6), (2, 2)로 바꾸는 3단계(주소는 예시)](/assets/img/posts/2026-12-12-oa-39-trace-move.svg){: width="660" height="712" }

```text
2 2 6 6
```


# 6. 기출 유형 분석

기출 20회분(1,200문항) 가운데 이 강의 범위에서 **3문항**이 나왔습니다. 가장 많이 나온 것은 **구조체 선언 키워드 struct(2문항)** 입니다. 구조체 배열, typedef, 공용체는 20회분에서 직접 나오지 않았습니다.

| 출제 주제 | 문항 수 | 주로 묻는 방식 | 핵심 포인트 |
|---|---|---|---|
| 구조체 선언 키워드 struct | 2 | 정의 | 서로 다른 자료형을 묶는 사용자 정의 자료형은 **struct**, 메모리 공유는 union, 정수 상수 집합은 enum |
| 구조체 포인터와 -> 연산자 | 1 | 코드 | **p->a는 (\*p).a**, 복합 대입은 앞 줄에서 바뀐 값으로 계산 |

> **기출에서 자주 걸리는 함정**
> - 보기에 `class`가 나오면 오답입니다. class는 C++·Java의 예약어이고 표준 C에는 없습니다.
> - `union`도 서로 다른 자료형의 멤버를 가질 수 있지만 **같은 메모리를 공유**합니다. "각 멤버가 따로 메모리를 차지하며 묶는다"는 설명은 struct입니다.
> - `p->a += p->b; p->b *= p->a;`처럼 이어진 문장은 두 번째 줄에서 **이미 바뀐 a**를 씁니다. 선언할 때의 처음 값으로 계산하면 틀립니다.
{: .prompt-warning }


# 7. 확인 문제

> **1.** C언어에서 프로그래머가 직접 정의해서 쓰는 사용자 정의 자료형이 **아닌** 것은?  
>    ① 배열  
>    ② 구조체  
>    ③ 공용체  
>    ④ float
{: .prompt-tip }

**정답과 해설:** **④** float는 C가 기본으로 제공하는 실수형 자료형이다. 사용자 정의 자료형은 배열·구조체·공용체이다(1.1절).

> **2.** 자료형이 서로 다른 여러 데이터를 하나로 묶어 새로운 자료형을 만들 때 사용하는 C언어 예약어는?  
>    ① enum  
>    ② static  
>    ③ struct  
>    ④ break
{: .prompt-tip }

**정답과 해설:** **③** 구조체는 예약어 struct로 선언한다. enum은 이름 붙인 정수 상수(열거형), static은 기억 클래스, break는 반복·switch 탈출에 쓴다(1.1절, 4.3절 참고).

> **3.** 구조체를 사용하는 순서로 옳은 것은?  
>    ① 구조체 멤버 참조 → 구조체 선언 → 구조체 변수 선언  
>    ② 구조체 변수 선언 → 구조체 선언 → 구조체 멤버 참조  
>    ③ 구조체 선언 → 구조체 변수 선언 → 구조체 멤버 참조  
>    ④ 구조체 선언 → 구조체 멤버 참조 → 구조체 변수 선언
{: .prompt-tip }

**정답과 해설:** **③** 먼저 멤버 구성을 정한 구조체(설계도)를 선언하고, 그 형으로 변수를 만든 뒤, `.` 연산자로 멤버를 참조한다(1.1절).

> **4.** 다음 C 프로그램의 실행 결과는?
>    ```c
>    struct rec {
>        int sum;
>        int v[10];
>    };
>    int main(void) {
>        int i;
>        struct rec r;
>        r.sum = 0;
>        for (i = 0; i < 10; i++)
>            r.v[i] = i + 1;
>        for (i = 0; i < 10; i = i + 3)
>            r.sum = r.sum + r.v[i];
>        printf("%d", r.sum);
>        return 0;
>    }
>    ```
>    ① 18  
>    ② 22  
>    ③ 26  
>    ④ 55
{: .prompt-tip }

**정답과 해설:** **②** v는 1, 2, ..., 10이 된다. 두 번째 반복문은 i = 0, 3, 6, 9에서 실행되므로 v[0] + v[3] + v[6] + v[9] = 1 + 4 + 7 + 10 = 22이다(5절 예제 1).

> **5.** `struct point pt; struct point *p = &pt;`일 때 `p->x`와 같은 표현은?  
>    ① `*p.x`  
>    ② `(*p).x`  
>    ③ `p.x`  
>    ④ `&p.x`
{: .prompt-tip }

**정답과 해설:** **②** `p->x`는 `(*p).x`를 줄인 표현이다. `.`이 `*`보다 우선순위가 높아 ①은 `*(p.x)`로 해석되어 오류이고, ③ p는 포인터이므로 `.`을 바로 쓸 수 없다(3.1절).

> **6.** 다음 프로그램의 실행 결과는?
>    ```c
>    struct pt { int x; int y; };
>    struct pt a[3] = {{2, 3}, {4, 5}, {6, 7}};
>    struct pt *p = a;
>    p++;
>    printf("%d %d", p->y, (p + 1)->x - p[-1].x);
>    ```
>    ① 3 4  
>    ② 5 4  
>    ③ 5 2  
>    ④ 7 4
{: .prompt-tip }

**정답과 해설:** **②** `p++`로 p는 a[1]을 가리킨다. `p->y`는 a[1].y = 5, `(p + 1)->x`는 a[2].x = 6, `p[-1].x`는 a[0].x = 2이므로 6 - 2 = 4이다(3.2절).

> **7.** 다음 공용체의 크기는? (char 1바이트, int 4바이트, double 8바이트)  
>    `union u { char c; int i; double d; };`  
>    ① 1바이트  
>    ② 8바이트  
>    ③ 13바이트  
>    ④ 16바이트
{: .prompt-tip }

**정답과 해설:** **②** 공용체는 모든 멤버가 같은 공간을 공유하므로 크기는 가장 큰 멤버인 double의 8바이트이다. 멤버 크기를 더한 13은 구조체의 경우(실제로는 패딩 때문에 16)이다(4.2절, 4.3절).

> **8.** 구조체와 공용체에 대한 설명으로 옳지 **않은** 것은?  
>    ① 구조체의 멤버는 각각 별도의 메모리 공간을 가진다.  
>    ② 공용체의 멤버는 같은 메모리 공간을 공유한다.  
>    ③ 공용체는 모든 멤버의 값을 동시에 저장할 수 있다.  
>    ④ 구조체와 공용체 모두 `.` 연산자로 멤버를 참조한다.
{: .prompt-tip }

**정답과 해설:** **③** 공용체는 공간을 공유하므로 한 번에 하나의 멤버 값만 저장할 수 있고, 다른 멤버에 쓰면 이전 값이 덮어써진다(4.3절).

> **9.** typedef에 대한 설명으로 옳은 것은?  
>    ① 새로운 기본 자료형을 만든다.  
>    ② 이미 있는 자료형에 새로운 이름을 붙인다.  
>    ③ 구조체 멤버를 참조하는 연산자이다.  
>    ④ 구조체 변수끼리 비교하는 함수이다.
{: .prompt-tip }

**정답과 해설:** **②** typedef는 기존 자료형에 별명을 붙인다. `typedef struct { ... } Student;`처럼 쓰면 `struct` 없이 `Student s;`로 변수를 선언할 수 있다(4.1절).

> **10.** 다음 프로그램의 실행 결과는?
>    ```c
>    struct box { int w; };
>    void f1(struct box b) { b.w = b.w * 2; }
>    void f2(struct box *b) { b->w = b->w + 3; }
>    int main(void) {
>        struct box k = {5};
>        f1(k);
>        f2(&k);
>        f1(k);
>        printf("%d", k.w);
>        return 0;
>    }
>    ```
>    ① 5  
>    ② 8  
>    ③ 13  
>    ④ 16
{: .prompt-tip }

**정답과 해설:** **②** f1은 구조체 복사본을 받으므로 k에 영향이 없다. f2만 주소를 받아 k.w = 5 + 3 = 8로 바꾼다. 마지막 f1도 복사본만 바꾸므로 k.w는 8이다(3.3절).

> **11.** 구조체 변수 s의 멤버 score를 참조할 때 사용하는 연산자는? (단답형)  
>    `s ____ score = 95;`
{: .prompt-tip }

**정답과 해설:** **.(점, 멤버 참조 연산자)** 구조체 변수는 `s.score`처럼 `.`으로 멤버를 참조한다. 구조체 포인터라면 `->`를 쓴다(1.4절, 3.1절).

> **12.** 다음 프로그램의 실행 결과는?
>    ```c
>    struct node { int data; struct node *next; };
>    struct node c = {3, NULL};
>    struct node b = {2, &c};
>    struct node a = {1, &b};
>    struct node *p = &a;
>    int r = 0;
>    while (p != NULL) {
>        r = r * 10 + p->data;
>        p = p->next;
>    }
>    printf("%d", r);
>    ```
>    ① 6  
>    ② 123  
>    ③ 321  
>    ④ 3
{: .prompt-tip }

**정답과 해설:** **②** p는 a → b → c 순서로 이동한다. r은 0 × 10 + 1 = 1, 1 × 10 + 2 = 12, 12 × 10 + 3 = 123이 되고, c의 next가 NULL이라 끝난다(3.4절).

> **13.** C언어에서 서로 다른 자료형의 멤버를 하나로 묶어 사용자 정의 자료형을 선언할 때 쓰는 키워드는?  
>    ① class  
>    ② union  
>    ③ struct  
>    ④ enum
{: .prompt-tip }

**정답과 해설:** **③** 구조체는 struct로 선언하며 각 멤버가 자기 메모리를 따로 차지한다. union은 멤버들이 같은 메모리를 공유하고, enum은 정수 상수 집합이며, class는 표준 C에 없는 C++·Java의 키워드이다(1.1절).

> **14.** 다음 프로그램의 실행 결과는?
>    ```c
>    struct S { int a; int b; };
>    struct S x = {6, 3};
>    struct S *q = &x;
>    q->a -= q->b;
>    q->b *= q->a;
>    printf("%d", q->a * 10 + q->b);
>    ```
>    ① 39  
>    ② 63  
>    ③ 36  
>    ④ 69
{: .prompt-tip }

**정답과 해설:** **①** `q->a -= q->b`로 a = 6 - 3 = 3, `q->b *= q->a`로 b = 3 × 3 = 9가 된다. 3 × 10 + 9 = 39이다(3.1절 예시).

> **15.** 여러 멤버가 하나의 메모리 공간을 함께 사용하도록 선언할 때 쓰는 C언어 키워드는?  
>    ① struct  
>    ② union  
>    ③ typedef  
>    ④ enum
{: .prompt-tip }

**정답과 해설:** **②** 공용체(union)는 가장 큰 멤버 크기만큼의 공간을 모든 멤버가 함께 쓴다. struct는 멤버마다 따로 공간을 잡고, typedef는 자료형에 새 이름을 붙인다(4.2절).

{% endraw %}
