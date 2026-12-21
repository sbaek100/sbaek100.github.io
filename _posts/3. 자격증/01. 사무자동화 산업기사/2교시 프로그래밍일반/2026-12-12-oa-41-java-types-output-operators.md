---
title: "[사무자동화산업기사] 41. Java 자료형·출력·연산자"
date: 2026-12-12 09:41:00 +0900
categories:
  - 3.자격증
  - 사무자동화산업기사
  - 프로그래밍일반
tags:
  - 사무자동화산업기사
  - 프로그래밍일반
  - Java
math: false
mermaid: false
---

이 글에서는 Java 프로그램을 읽고 실행 결과를 맞히는 데 필요한 기초 문법, 즉 기본 자료형과 변수 이름 규칙, 형 변환, 출력 메소드와 이스케이프 시퀀스, 연산자와 우선순위, 제어문과 배열을 정리합니다. 모든 예제는 실제로 실행해 확인한 결과를 함께 적었습니다. Java의 특징과 프로그램 구조는 40번, 클래스와 상속은 42번에서 다룹니다.

| 포인트 | 핵심 질문 |
|---|---|
| 1. 기본 자료형 | Java의 기본형 8가지는 무엇이고 각각 몇 바이트인가, 변수 이름은 어떻게 짓는가 |
| 2. 형 변환 | 자동 형 변환과 강제 형 변환은 언제 일어나고, 정수 나눗셈과 문자열 연결은 어떻게 계산되는가 |
| 3. 출력 | print·println·printf는 어떻게 다르고, %d·%o·%x 같은 변환 문자와 이스케이프 문자는 무엇인가 |
| 4. 연산자 | 증감·논리·비트·시프트·조건 연산자는 어떻게 계산되고, 우선순위는 어떻게 되는가 |
| 5. 제어문과 배열 | switch의 break 생략, 반복문, 배열의 기본값과 length는 어떻게 동작하는가 |
| 6. 코드 추적 | 변수 값의 변화를 표로 따라가며 실행 결과를 구하는 방법 |

> <b style="color:#e03131">붉은 글씨</b>는 2026년 필기 기출(1·2회 문제지), 이기적 CBT 기출 20회분, 2026년 1~3회 응시 후기에서 확인한 키워드입니다. 시험 직전에는 붉은 글씨부터 외웁니다.
{: .prompt-danger }


{% raw %}

# 1. 기본 자료형

## 1.1 기본형과 참조형

Java의 자료형은 크게 **기본형(Primitive Type)** 과 **참조형(Reference Type)** 으로 나뉩니다.

| 구분 | 변수에 저장되는 것 | 종류 |
|---|---|---|
| **기본형** | **값 자체** | 정수형(byte·short·int·long), 실수형(float·double), 문자형(char), **논리형(boolean)** — 8가지 |
| **참조형** | 객체가 있는 곳을 가리키는 **참조(주소)** | **배열형, 클래스형(String 포함), 인터페이스형** 등 |

> "기본형은 무엇인가"를 묻는 문제에서 **배열형·클래스형·인터페이스형**은 모두 참조형이므로 고르면 안 됩니다. 보기 중 **논리형(boolean)** 이나 정수형·실수형·문자형이 기본형입니다. `String`도 기본형이 아니라 **클래스(참조형)** 입니다.
{: .prompt-tip }

![기본형 변수에는 값이, 참조형 변수에는 객체를 가리키는 참조가 저장되는 모습](/assets/img/posts/2026-12-12-oa-41-primitive-reference.svg){: width="640" height="250" }

> **[기출 보충] 래퍼 클래스(Wrapper Class)** — <b style="color:#e03131">기본 자료형의 값을 객체(참조형)로 감싸 주는 클래스</b>를 <b style="color:#e03131">래퍼(wrapper) 클래스</b>라고 합니다. 컬렉션(ArrayList 등)처럼 객체만 담을 수 있는 곳에 int 같은 기본형 값을 넣거나, `Integer.parseInt("12")`처럼 문자열을 숫자로 바꾸는 메소드를 쓸 때 필요합니다. 기본형마다 하나씩 짝이 있으며, 이름은 **대문자로 시작**하고 <b style="color:#e03131">int → Integer, char → Character</b> 두 개만 이름이 달라집니다.
>
> - byte → Byte, short → Short, **int → Integer**, long → Long, float → Float, double → Double, **char → Character**, boolean → Boolean
> - 기본형을 래퍼 객체로 바꾸는 것을 **박싱(Boxing)**, 반대를 **언박싱(Unboxing)** 이라 하며, 대입할 때 자동으로 일어납니다(`Integer x = 5;`, `int y = x + 1;`).
>
> 시험에서는 함께 나오는 보기 `abstract`(추상 클래스·메소드), `super`(상위 클래스 참조), `final`(상수·상속 금지)과 구별합니다. 이 셋은 클래스 이름이 아니라 **예약어**입니다.
{: .prompt-info }

![int 5를 Integer 객체로 감싸는 박싱과 다시 꺼내는 언박싱, 그리고 기본형 8가지와 래퍼 클래스의 짝(int는 Integer, char는 Character만 이름이 다름)을 나타낸 그림](/assets/img/posts/2026-12-12-oa-41-x-wrapper-class.svg){: width="680" height="330" }

## 1.2 기본 자료형 8가지

| 분류 | 예약어 | 크기 | 값의 범위·비고 |
|---|---|---|---|
| 정수형 | **byte** | **1바이트** | -128 ~ +127 |
| 정수형 | **short** | **2바이트** | -32,768 ~ +32,767 |
| 정수형 | **int** | **4바이트** | -2,147,483,648 ~ +2,147,483,647 (약 ±21억). 정수의 **기본형** |
| 정수형 | **long** | **8바이트** | -9,223,372,036,854,775,808 ~ +9,223,372,036,854,775,807. 값 뒤에 `L`을 붙임(`10L`) |
| <b style="color:#e03131">실수형</b> | <b style="color:#e03131">float</b> | **4바이트** | 단정도 실수(유효 자리 약 7자리). 값 뒤에 `f`를 붙임(`3.14f`) |
| <b style="color:#e03131">실수형</b> | <b style="color:#e03131">double</b> | **8바이트** | 배정도 실수(유효 자리 약 15자리). 실수의 **기본형** |
| 문자형 | **char** | **2바이트** | **유니코드** <b style="color:#e03131">문자 1개</b>. 작은따옴표로 씀(`'A'`) |
| 논리형 | **boolean** | 정의하지 않음 | **true, false** 두 값만 가짐. 0·1로 대신 쓸 수 없음 |

> 크기는 "**1·2·4·8 / 4·8 / 2**"로 외웁니다. 정수형은 byte부터 두 배씩(1·2·4·8), 실수형은 float 4·double 8, **char는 C와 달리 2바이트**(유니코드)입니다. C의 char가 1바이트라서 Java의 char도 1바이트로 고르는 실수가 많습니다. 자료형 이름은 이 8개뿐이므로 `bit`, `integer`, `string`(소문자) 같은 보기는 Java의 기본 자료형이 아닙니다.
{: .prompt-tip }

![Java 기본 자료형 8가지의 크기를 1바이트 칸으로 나타낸 막대(byte 1, short 2, int 4, long 8, float 4, double 8, char 2, boolean은 정의 안 함)](/assets/img/posts/2026-12-12-oa-41-type-sizes.svg){: width="660" height="346" }

정수형에서 범위를 넘으면 값이 반대쪽 끝으로 **돌아갑니다(오버플로)**.

```java
public class Main {
    public static void main(String[] args) {
        byte b = 127;
        b++;
        System.out.println(b);
        int big = 2147483647;
        System.out.println(big + 1);
        long l = 2147483648L;
        float f = 3.14f;
        char c = 'A';
        boolean ok = true;
        System.out.println(l + " " + f + " " + c + " " + ok);
    }
}
```

```text
-128
-2147483648
2147483648 3.14 A true
```

| 코드 | 결과 | 이유 |
|---|---|---|
| byte 127에 1을 더함 | -128 | byte의 최댓값 127을 넘어 최솟값으로 돌아감 |
| int 최댓값 + 1 | -2147483648 | int 범위를 넘어 최솟값으로 돌아감 |
| `2147483648L` | 정상 저장 | int 범위를 넘는 정수는 `L`을 붙여 long으로 써야 함(`L`이 없으면 컴파일 오류) |
| `3.14f` | 정상 저장 | 실수 상수는 기본이 double이라 float에 넣으려면 `f`가 필요(`float f = 3.14;`는 컴파일 오류) |

![byte 값의 원에서 127 다음이 -128이 되는 오버플로와 0111 1111 + 1 = 1000 0000(-128)의 비트 변화](/assets/img/posts/2026-12-12-oa-41-byte-overflow.svg){: width="660" height="320" }

## 1.3 변수 선언과 이름 규칙

변수는 `자료형 이름 = 초깃값;` 모양으로 선언합니다. 변수 이름(식별자)은 다음 규칙을 지켜야 합니다.

| 규칙 | 내용 |
|---|---|
| 쓸 수 있는 문자 | 영문 대소문자(A~Z, a~z), 숫자(0~9), **밑줄(`_`)**, **달러 기호(`$`)** |
| 첫 글자 | 영문자나 `_`, `$`로 시작해야 함(**숫자로 시작할 수 없음**) |
| 대소문자 | **구별함**(`score`와 `Score`는 다른 변수) |
| 공백 | 포함할 수 없음 |
| 예약어 | `int`, `class`, `public`, `static`, `true`, `false`, `null` 등 **예약어는 쓸 수 없음** |

| 선언 | 가능 여부 | 이유 |
|---|---|---|
| `short abc;` | 가능 | 영문자로 시작 |
| `float _x;` | 가능 | 밑줄로 시작 가능 |
| `double A123;` | 가능 | 영문자로 시작하고 뒤에 숫자 |
| `long $sum;` | 가능 | `$`로 시작 가능 |
| `int false;` | **불가** | `false`는 예약어(논리 값) |
| `int 2nd;` | **불가** | 숫자로 시작 |
| `int my score;` | **불가** | 공백 포함 |
| `int class;` | **불가** | `class`는 예약어 |

**[참고] 상수(final)** — 값을 바꿀 수 없는 변수는 `final`을 붙여 선언합니다. 예: `final double PI = 3.14159;` 관례상 상수 이름은 모두 대문자로 씁니다. `final` 변수에 다시 값을 넣으면 컴파일 오류가 납니다.


# 2. 형 변환

**형 변환(Type Conversion, Casting)** 은 값의 자료형을 다른 자료형으로 바꾸는 것입니다.

## 2.1 자동 형 변환과 강제 형 변환

| 구분 | 자동(묵시적) 형 변환 | 강제(명시적) 형 변환 |
|---|---|---|
| 방향 | **작은 형 → 큰 형** | **큰 형 → 작은 형** |
| 방법 | 컴파일러가 알아서 바꿈 | `(자료형)값`처럼 **캐스트 연산자**를 직접 씀 |
| 손실 | 없음 | **소수점 이하가 잘리거나** 범위를 넘으면 값이 바뀔 수 있음 |
| 예 | `double d = 10;` → 10.0 | `int n = (int) 3.99;` → 3 |

자동 형 변환이 일어나는 방향은 다음과 같습니다.

![byte → short → int → long → float → double로 이어지는 자동 형 변환 방향과 char → int, 반대 방향의 강제 형 변환](/assets/img/posts/2026-12-12-oa-41-widening.svg){: width="680" height="262" }

서로 다른 형끼리 연산하면 **더 큰 형으로 맞춘 뒤** 계산합니다. 예를 들어 `int + double`은 double로, `char + int`는 int로 계산됩니다.

## 2.2 정수 나눗셈과 형 변환 예시

**정수끼리 나누면 몫도 정수**이고 소수점 이하는 버립니다. 실수 결과를 얻으려면 둘 중 하나를 실수로 만들어야 합니다.

```java
public class Main {
    public static void main(String[] args) {
        int a = 7, b = 2;
        System.out.println(a / b);
        System.out.println(a % b);
        System.out.println(a / 2.0);
        System.out.println((double) a / b);
        System.out.println((double) (a / b));
        System.out.println((int) 3.99);
        System.out.println((int) -3.99);
        char c = 'A';
        System.out.println(c + 1);
        System.out.println((char) (c + 1));
        System.out.println((byte) 130);
    }
}
```

```text
3
1
3.5
3.5
3.0
3
-3
66
B
-126
```

| 식 | 계산 과정 | 결과 |
|---|---|---|
| `a / b` | 7 ÷ 2, 정수끼리라 몫만 | **3** |
| `a % b` | 7을 2로 나눈 나머지 | 1 |
| `a / 2.0` | 2.0이 double이라 a도 7.0으로 바뀜 | 3.5 |
| `(double) a / b` | **캐스트가 먼저**: 7.0 / 2 → 7.0 / 2.0 | **3.5** |
| `(double) (a / b)` | **괄호가 먼저**: 7 / 2 = 3 → 3.0 | **3.0** |
| `(int) 3.99` | 소수점 이하를 **버림**(반올림 아님) | 3 |
| `(int) -3.99` | 0 쪽으로 버림 | -3 |
| `c + 1` | 'A'의 코드 65 + 1, char가 int로 바뀜 | 66 |
| `(char) (c + 1)` | 66을 문자로 | B |
| `(byte) 130` | byte 범위(127)를 넘어 130 - 256 | -126 |

![int 130의 32비트 중 아래 8비트 1000 0010만 byte에 남아 -126이 되는 과정](/assets/img/posts/2026-12-12-oa-41-byte-cast.svg){: width="660" height="236" }

> `(double) a / b`와 `(double) (a / b)`의 차이가 단골 문제입니다. 캐스트는 바로 뒤의 값 하나에만 붙으므로, 괄호로 나눗셈을 먼저 하면 **이미 정수 3이 된 뒤에** 실수로 바뀌어 3.0이 됩니다.
{: .prompt-tip }

![a = 7, b = 2일 때 (double) a / b는 7.0 / 2.0 = 3.5, (double) (a / b)는 3을 실수로 바꿔 3.0이 되는 계산 순서](/assets/img/posts/2026-12-12-oa-41-cast-order.svg){: width="680" height="266" }

## 2.3 문자열 연결

`+` 연산자는 양쪽 중 <b style="color:#e03131">하나라도 문자열(String)이면 문자열 연결</b>을 합니다. 연산은 **왼쪽부터** 차례로 하므로 문자열이 나오기 전까지는 숫자 덧셈입니다.

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(1 + 2 + "3");
        System.out.println("1" + 2 + 3);
        System.out.println("1" + (2 + 3));
        System.out.println('A' + 'B');
        System.out.println("" + 'A' + 'B');
        System.out.println(10 + 'A');
    }
}
```

```text
33
123
15
131
AB
75
```

| 식 | 계산 과정 | 결과 |
|---|---|---|
| `1 + 2 + "3"` | (1 + 2) = 3 → 3 + "3" = "33" | 33 |
| `"1" + 2 + 3` | "1" + 2 = "12" → "12" + 3 = "123" | 123 |
| `"1" + (2 + 3)` | 괄호 먼저 5 → "1" + 5 | 15 |
| `'A' + 'B'` | 문자끼리는 **정수 덧셈**: 65 + 66 | 131 |
| `"" + 'A' + 'B'` | 빈 문자열이 앞에 있어 연결 | AB |
| `10 + 'A'` | 10 + 65 | 75 |

![1 + 2 + "3", "1" + 2 + 3, "1" + (2 + 3), 'A' + 'B'가 왼쪽부터 계산되어 "33", "123", "15", 131이 되는 단계](/assets/img/posts/2026-12-12-oa-41-string-concat.svg){: width="680" height="316" }


# 3. 출력 — print·println·printf

## 3.1 출력 메소드 세 가지

| 메소드 | 하는 일 |
|---|---|
| **`System.out.print()`** | 괄호 안을 출력하고 **줄을 바꾸지 않음** |
| **`System.out.println()`** | 괄호 안을 출력하고 **줄을 바꿈**(괄호가 비어 있으면 빈 줄만 출력) |
| **`System.out.printf()`** | **변환 문자(서식 문자)** 를 써서 형식에 맞춰 출력. 줄을 바꾸려면 `%n`이나 `\n`을 씀 |

```java
public class Main {
    public static void main(String[] args) {
        System.out.print("A");
        System.out.print("B");
        System.out.println("C");
        System.out.println("D");
        System.out.println();
        System.out.println("E");
    }
}
```

```text
ABC
D

E
```

![print와 println 여섯 문장이 콘솔에 A B C, D, 빈 줄, E를 찍고 println이 줄을 바꾸는 자리](/assets/img/posts/2026-12-12-oa-41-print-println.svg){: width="660" height="290" }

> 출력 메소드는 **print, println, printf** 세 가지뿐입니다. `printing()`, `printline()`, `write()` 같은 이름이 보기에 나오면 Java의 출력 메소드가 아닙니다. 대소문자도 정확해야 하므로 `System.out.Println()`도 틀립니다.
{: .prompt-tip }

## 3.2 printf의 변환 문자

| 변환 문자 | 출력 형태 | 예(값 26, 3.14159) |
|---|---|---|
| **%d** | 10진 정수 | 26 |
| **%o** | **8진** 정수 | 32 |
| **%x** | **16진** 정수(소문자), `%X`는 대문자 | 1a |
| **%f** | 실수(기본 소수점 6자리) | 3.141590 |
| **%e** | 지수형 실수 | 3.141590e+00 |
| **%c** | 문자 1개 | J |
| **%s** | 문자열 | Java |
| %n | 줄 바꿈 | — |

폭과 정밀도는 `%` 뒤에 숫자로 지정합니다. `%5d`는 5칸에 오른쪽 정렬, `%-5d`는 왼쪽 정렬, `%05d`는 빈칸을 0으로 채우고, `%.2f`는 소수점 둘째 자리까지(셋째 자리에서 반올림) 출력합니다.

```java
public class Main {
    public static void main(String[] args) {
        int n = 26;
        double d = 3.14159;
        System.out.printf("%d %o %x %X%n", n, n, n, n);
        System.out.printf("[%5d][%-5d][%05d]%n", n, n, n);
        System.out.printf("%f %.2f %e%n", d, d, d);
        System.out.printf("[%8.3f]%n", d);
        System.out.printf("%c %s%n", 'J', "Java");
    }
}
```

```text
26 32 1a 1A
[   26][26   ][00026]
3.141590 3.14 3.141590e+00
[   3.142]
J Java
```

| 서식 | 계산 | 결과 |
|---|---|---|
| `%o` 26 | 26 = 3×8 + 2 → 8진수 32 | 32 |
| `%x` 26 | 26 = 1×16 + 10 → 16진수 1a(10 = a) | 1a |
| `%5d` | 두 자리 26 앞에 빈칸 3개 | ␣␣␣26 |
| `%8.3f` | 3.142(5글자)를 8칸에 오른쪽 정렬 | ␣␣␣3.142 |

표의 ␣는 빈칸 한 칸을 뜻합니다.

![26을 %d, %o, %x, %X로 출력한 26, 32, 1a, 1A와 %5d, %-5d, %05d, %8.3f가 칸을 채우는 모습](/assets/img/posts/2026-12-12-oa-41-printf-format.svg){: width="660" height="352" }

## 3.3 이스케이프 시퀀스

문자열 안에서 줄 바꿈이나 따옴표처럼 그대로 쓸 수 없는 문자는 **역슬래시(`\`)** 로 시작하는 **이스케이프 시퀀스(Escape Sequence)** 로 씁니다.

| 문자 | 이름 | 기능 |
|---|---|---|
| `\n` | new line | 커서를 **다음 줄 처음**으로 옮김(줄 바꿈) |
| `\r` | carriage return | 커서를 **현재 줄 처음**으로 옮김 |
| `\t` | tab | 커서를 일정 간격만큼 띄움(탭) |
| `\b` | backspace | 커서를 뒤로 한 칸 옮김 |
| `\f` | form feed | 한 페이지를 넘김 |
| `\'` | single quote | 작은따옴표 출력 |
| `\"` | double quote | 큰따옴표 출력 |
| `\\` | backslash | 역슬래시 출력 |

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Name\tScore");
        System.out.println("He said \"Hi\"");
        System.out.println("C:\\temp\\new");
        System.out.println("Line1\nLine2");
        System.out.println('\'' + "OK" + '\'');
    }
}
```

```text
Name	Score
He said "Hi"
C:\temp\new
Line1
Line2
'OK'
```

![문자열 안의 이스케이프 시퀀스가 화면에서 탭, 큰따옴표, 역슬래시 하나, 줄 바꿈으로 출력되는 모습](/assets/img/posts/2026-12-12-oa-41-escape.svg){: width="660" height="336" }

> `"C:\\temp\\new"`에서 `\\`는 역슬래시 하나로 출력되므로 `\n`(줄 바꿈)으로 해석되지 않습니다. 역슬래시를 두 번 쓰면 "글자 그대로의 역슬래시"라고 기억합니다.
{: .prompt-tip }


# 4. 연산자

## 4.1 연산자의 종류와 우선순위

위쪽일수록 우선순위가 높습니다. 같은 줄의 연산자는 우선순위가 같고, **결합 방향**에 따라 계산합니다. 대부분은 왼쪽에서 오른쪽(→)이지만, **단항·조건·대입 연산자는 오른쪽에서 왼쪽(←)** 으로 결합합니다.

| 순위 | 연산자 종류 | 연산자 | 결합 방향 |
|---|---|---|---|
| 1 (높음) | 단항 연산자 | `+` `-` `!` `~` `++` `--` `(자료형)` | ← |
| 2 | 산술 연산자(곱셈 계열) | `*` `/` `%` | → |
| 3 | 산술 연산자(덧셈 계열) | `+` `-` | → |
| 4 | 시프트 연산자 | `<<` `>>` `>>>` | → |
| 5 | 관계 연산자(크기 비교) | `<` `<=` `>` `>=` `instanceof` | → |
| 6 | 관계 연산자(같음 비교) | `==` `!=` | → |
| 7 | 비트 논리 연산자 | `&` → `^` → \| (이 순서로 높음) | → |
| 8 | 논리 연산자 | `&&` → \|\| (이 순서로 높음) | → |
| 9 | 조건 연산자 | `? :` | ← |
| 10 (낮음) | 대입 연산자 | `=` `+=` `-=` `*=` `/=` `%=` `<<=` `>>=` 등 | ← |

![단항부터 대입까지 Java 연산자 우선순위 10단계와 결합 방향(단항·조건·대입은 오른쪽에서 왼쪽)](/assets/img/posts/2026-12-12-oa-41-precedence.svg){: width="660" height="430" }

> 우선순위는 "**단·산·시·관·비·논·조·대**"(단항 → 산술 → 시프트 → 관계 → 비트 → 논리 → 조건 → 대입)로 외웁니다. 산술 안에서는 곱셈·나눗셈·나머지가 덧셈·뺄셈보다 먼저이고, 논리 안에서는 `&&`가 \|\|보다 먼저입니다.
{: .prompt-tip }

## 4.2 산술 연산자

| 연산자 | 뜻 | 예 | 결과 |
|---|---|---|---|
| `+` `-` `*` | 덧셈·뺄셈·곱셈 | `3 + 4 * 2` | 11 (곱셈 먼저) |
| `/` | 나눗셈(정수끼리는 **몫**) | `17 / 5` | 3 |
| `%` | 나머지 | `17 % 5` | 2 |

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(17 / 5 + " " + 17 % 5);
        System.out.println(-17 / 5 + " " + -17 % 5);
        System.out.println(17 % -5);
        System.out.println(17 / 5.0);
        System.out.println(3 + 4 * 2 > 10 && 5 % 2 == 1);
    }
}
```

```text
3 2
-3 -2
2
3.4
true
```

| 식 | 계산 | 결과 |
|---|---|---|
| `-17 / 5` | -3.4에서 소수점 이하를 버림(0 쪽으로) | -3 |
| `-17 % 5` | 나머지의 부호는 **왼쪽 수(나뉘는 수)** 를 따름: -17 = 5×(-3) + (-2) | -2 |
| `17 % -5` | 17 = (-5)×(-3) + 2, 왼쪽이 양수라 양수 | 2 |
| `3 + 4 * 2 > 10 && 5 % 2 == 1` | 산술(11, 1) → 관계(11 > 10 → true, 1 == 1 → true) → 논리(true && true) | true |

![3 + 4 * 2 > 10 && 5 % 2 == 1이 곱셈 계열, 덧셈, 관계, 논리 순서로 계산되어 true가 되는 4단계](/assets/img/posts/2026-12-12-oa-41-eval-steps.svg){: width="680" height="280" }

## 4.3 증감 연산자

`++`는 1 증가, `--`는 1 감소입니다. 변수 **앞**에 붙으면(전위) <b style="color:#e03131">먼저 바꾼 뒤</b> 그 값을 쓰고, **뒤**에 붙으면(후위) <b style="color:#e03131">현재 값을 먼저 쓴 뒤</b> 바꿉니다.

| 형태 | 이름 | 동작 | x = 5일 때 `y = 형태;` |
|---|---|---|---|
| `++x` | 전위 증가 | 증가 → 사용 | y = 6, x = 6 |
| <code style="color:#e03131">x++</code> | 후위 증가 | 사용 → 증가 | y = 5, x = 6 |
| <code style="color:#e03131">--x</code> | 전위 감소 | 감소 → 사용 | y = 4, x = 4 |
| `x--` | 후위 감소 | 사용 → 감소 | y = 5, x = 4 |

```java
public class Main {
    public static void main(String[] args) {
        int x = 5;
        int y = x++;
        System.out.println(x + " " + y);
        int z = ++x;
        System.out.println(x + " " + z);
        int a = 5;
        int b = a++ + ++a;
        System.out.println(a + " " + b);
        int c = 10;
        int d = c-- - --c;
        System.out.println(c + " " + d);
    }
}
```

```text
6 5
7 7
7 12
8 2
```

`b = a++ + ++a;`를 한 단계씩 따라가면 다음과 같습니다(Java는 왼쪽 피연산자부터 차례로 계산합니다).

| 단계 | 하는 일 | 쓰인 값 | a |
|---|---|---|---|
| 시작 | — | — | 5 |
| 1 | `a++`: 현재 값 5를 쓰고 증가 | 5 | 6 |
| 2 | `++a`: 먼저 증가하고 그 값을 씀 | 7 | 7 |
| 3 | 5 + 7 | b = **12** | 7 |

`d = c-- - --c;`도 같은 방법으로 c-- 가 10을 쓰고 c = 9, --c 가 c = 8로 만든 뒤 8을 쓰므로 d = 10 - 8 = **2**, c = **8**입니다.

![b = a++ + ++a(a = 5)와 d = c-- - --c(c = 10)에서 단계마다 쓰인 값과 변수 값이 바뀌는 모습](/assets/img/posts/2026-12-12-oa-41-incdec-steps.svg){: width="680" height="380" }

## 4.4 관계·논리 연산자

관계 연산자(`<` `>` `<=` `>=` `==` `!=`)는 비교 결과를 **true 또는 false**로 돌려줍니다. 논리 연산자는 true·false를 조합합니다.

| 연산자 | 뜻 | 결과가 true인 경우 |
|---|---|---|
| `&&` | 논리곱(AND) | 양쪽 **모두** true |
| \|\| | 논리합(OR) | **하나라도** true |
| `!` | 논리 부정(NOT) | 피연산자가 false |

`&&`와 \|\|는 **단락 평가(Short-circuit Evaluation)** 를 합니다. 왼쪽만 보고 결과가 정해지면 **오른쪽은 아예 실행하지 않습니다.** 반면 `&`, \|를 논리 값에 쓰면 양쪽을 모두 실행합니다.

| 상황 | 오른쪽 실행 여부 |
|---|---|
| `false && ...` | 실행 안 함(어차피 false) |
| `true` \|\| `...` | 실행 안 함(어차피 true) |
| `false & ...` | 실행함 |

```java
public class Main {
    public static void main(String[] args) {
        int i = 0;
        boolean r1 = (i > 0) && (++i > 0);
        System.out.println(r1 + " " + i);
        boolean r2 = (i == 0) || (++i > 0);
        System.out.println(r2 + " " + i);
        boolean r3 = (i > 0) & (++i > 0);
        System.out.println(r3 + " " + i);
        System.out.println(!(3 > 2) + " " + (3 != 2));
    }
}
```

```text
false 0
true 0
false 1
false true
```

| 줄 | 왼쪽 결과 | 오른쪽 `++i` 실행? | 결과, i |
|---|---|---|---|
| r1 (`&&`) | 0 > 0 → false | 안 함 | false, i = 0 |
| r2 (\|\|) | 0 == 0 → true | 안 함 | true, i = 0 |
| r3 (`&`) | 0 > 0 → false | **함**(i = 1, 1 > 0은 true) | false & true = false, i = 1 |

![r1(&&)과 r2(OR 연산)는 왼쪽만으로 결과가 정해져 ++i를 실행하지 않고, r3(&)는 ++i까지 실행해 i가 1이 되는 비교](/assets/img/posts/2026-12-12-oa-41-short-circuit.svg){: width="680" height="290" }

## 4.5 비트·시프트 연산자

정수를 2진수로 바꾼 뒤 **비트 단위**로 계산합니다. 12 = `1100`, 10 = `1010`으로 예를 들어 봅니다.

| 연산자 | 뜻 | 계산 | 결과 |
|---|---|---|---|
| `&` | 비트 AND(둘 다 1이면 1) | 1100 & 1010 = 1000 | 8 |
| \| | 비트 OR(하나라도 1이면 1) | 1100 \| 1010 = 1110 | 14 |
| `^` | 비트 XOR(서로 다르면 1) | 1100 ^ 1010 = 0110 | 6 |
| `~` | 비트 NOT(모든 비트 반전) | ~12 = -(12 + 1) | -13 |
| `<<` | 왼쪽 시프트(n비트 이동 = **×2ⁿ**) | 12 << 2 = 12 × 4 | 48 |
| `>>` | 오른쪽 시프트(부호 유지, n비트 이동 = **÷2ⁿ**) | 12 >> 2 = 12 ÷ 4 | 3 |
| `>>>` | 부호 없는 오른쪽 시프트(빈자리를 0으로 채움) | -16 >>> 28 | 15 |

![12(1100)와 10(1010)의 비트 AND, OR, XOR 결과 8, 14, 6을 자리마다 계산한 그림](/assets/img/posts/2026-12-12-oa-41-bitwise.svg){: width="680" height="300" }

```java
public class Main {
    public static void main(String[] args) {
        int p = 12, q = 10;
        System.out.println(p & q);
        System.out.println(p | q);
        System.out.println(p ^ q);
        System.out.println(~p);
        System.out.println(p << 2);
        System.out.println(p >> 2);
        System.out.println(-16 >> 2);
        System.out.println(-16 >>> 28);
    }
}
```

```text
8
14
6
-13
48
3
-4
15
```

> `~x`는 **-(x + 1)** 로 바로 구합니다(~12 = -13, ~0 = -1). `<<` n은 2ⁿ을 곱하고 `>>` n은 2ⁿ으로 나눈 몫입니다. `-16 >> 2`는 부호를 유지해 -4가 되지만, `>>>`는 왼쪽 빈자리를 0으로 채워 양수가 됩니다.
{: .prompt-tip }

![12 << 2 = 48, 12 >> 2 = 3, -16 >> 2 = -4, -16 >>> 28 = 15에서 비트가 밀리고 빈자리가 채워지는 모습](/assets/img/posts/2026-12-12-oa-41-shift.svg){: width="680" height="372" }

## 4.6 대입·조건·instanceof 연산자

**복합 대입 연산자**는 `a op= b`가 `a = a op b`와 같습니다. <b style="color:#e03131">조건(삼항) 연산자</b> <code style="color:#e03131">조건 ? 값1 : 값2</code>는 조건이 참이면 값1, 거짓이면 값2가 됩니다. **instanceof**는 객체가 어떤 클래스의 인스턴스인지 검사해 true·false를 돌려줍니다.

```java
public class Main {
    public static void main(String[] args) {
        int s = 10;
        s += 5;
        s *= 2;
        s %= 7;
        int m = (s > 1) ? s * 10 : -1;
        System.out.println(s + " " + m);
        int a = 3, b = 8;
        int max = (a > b) ? a : b;
        String parity = (b % 2 == 0) ? "even" : "odd";
        System.out.println(max + " " + parity);
        byte bb = 10;
        bb += 5;
        System.out.println(bb);
        String str = "Java";
        System.out.println(str instanceof String);
    }
}
```

```text
2 20
8 even
15
true
```

| 문장 | s의 값 |
|---|---|
| `int s = 10;` | 10 |
| `s += 5;` (s = s + 5) | 15 |
| `s *= 2;` (s = s × 2) | 30 |
| `s %= 7;` (s = s % 7) | 2 (30 = 7×4 + 2) |
| `m = (s > 1) ? s * 10 : -1;` | 2 > 1이 참 → m = 20 |

![s가 10, 15, 30, 2로 바뀌는 복합 대입과 조건 연산자로 m = 20이 되는 과정](/assets/img/posts/2026-12-12-oa-41-compound-assign.svg){: width="680" height="270" }

**[참고] byte 연산과 복합 대입** — `byte`·`short`끼리 산술 연산을 하면 결과가 **int**가 됩니다. 그래서 `bb = bb + 5;`는 int를 byte에 넣는 셈이라 컴파일 오류가 나지만, `bb += 5;`는 복합 대입 연산자가 자동으로 형 변환해 주므로 정상 동작합니다.


# 5. 제어문과 배열

## 5.1 조건문 — if와 switch

`if`는 조건이 참일 때만 블록을 실행합니다. 조건 자리에는 반드시 **boolean 값**이 와야 하며, C처럼 `if (x)`에 정수를 넣으면 컴파일 오류입니다.

| 형태 | 뜻 |
|---|---|
| `if (조건) { A }` | 조건이 참이면 A |
| `if (조건) { A } else { B }` | 참이면 A, 거짓이면 B |
| `if (조건1) { A } else if (조건2) { B } else { C }` | 위에서부터 처음 참인 블록 하나만 실행 |

`switch`는 값에 맞는 `case`로 **들어가서** 실행합니다. **`break`를 만나기 전까지 아래 case도 계속 실행**하므로(fall-through) break가 없는 곳을 주의해야 합니다.

```java
public class Main {
    public static void main(String[] args) {
        int k = 2;
        switch (k) {
            case 1:
                System.out.print("one ");
            case 2:
                System.out.print("two ");
            case 3:
                System.out.print("three ");
                break;
            default:
                System.out.print("other ");
        }
        System.out.println();
    }
}
```

```text
two three 
```

k가 2이므로 `case 2`로 들어가 "two "를 출력하고, break가 없어 `case 3`의 "three "까지 출력한 뒤 break로 빠져나옵니다. 맞는 case가 없으면 `default`가 실행됩니다.

![k = 2일 때 case 2로 들어가 break가 없어 case 3까지 실행하고 break로 빠져나와 two three를 출력하는 흐름](/assets/img/posts/2026-12-12-oa-41-switch-fallthrough.svg){: width="640" height="384" }

## 5.2 반복문 — for, while, do-while

| 반복문 | 형태 | 특징 |
|---|---|---|
| **for** | `for (초기식; 조건식; 증감식) { ... }` | 반복 횟수가 정해져 있을 때 |
| **while** | `while (조건) { ... }` | 조건을 **먼저** 검사, 처음부터 거짓이면 한 번도 실행 안 함 |
| **do-while** | `do { ... } while (조건);` | 조건을 **나중에** 검사, **최소 한 번은 실행** |
| <b style="color:#e03131">향상된 for</b> | <code style="color:#e03131">for (int v : 배열) { ... }</code> | 배열의 원소를 처음부터 끝까지 하나씩 꺼냄 |

| 제어 | 동작 |
|---|---|
| **break** | 가장 가까운 반복문(또는 switch)을 **완전히 빠져나감** |
| **continue** | 이번 반복의 나머지를 건너뛰고 **다음 반복**으로 감 |

```java
public class Main {
    public static void main(String[] args) {
        int sum = 0;
        for (int i = 1; i <= 10; i++) {
            if (i % 2 == 1) continue;
            sum += i;
        }
        System.out.println(sum);

        int n = 0;
        while (true) {
            n++;
            if (n * n > 50) break;
        }
        System.out.println(n);

        int k = 10;
        do {
            System.out.println("do " + k);
            k++;
        } while (k < 5);
    }
}
```

```text
30
8
do 10
```

| 부분 | 추적 | 결과 |
|---|---|---|
| for | 홀수는 continue로 건너뛰고 짝수 2+4+6+8+10만 더함 | 30 |
| while | n = 7이면 49 ≤ 50이라 계속, n = 8이면 64 > 50이라 break | 8 |
| do-while | k = 10은 처음부터 `k < 5`가 거짓이지만 **한 번은 실행** | do 10 |

> Java의 `while`, `for`, `do-while` 조건식에도 반드시 **boolean**이 와야 합니다. C에서는 `while (y--)`가 y가 0이 될 때까지 도는 코드이지만, Java에서는 `y--`가 int이므로 **컴파일 오류**입니다. 같은 뜻으로 쓰려면 `while (y-- > 0)`처럼 비교식으로 고칩니다.
{: .prompt-tip }

![for 문에서 continue가 나머지 문장을 건너뛰고 i++로, while 문에서 break가 반복문 밖으로 나가는 흐름](/assets/img/posts/2026-12-12-oa-41-break-continue.svg){: width="680" height="300" }

## 5.3 배열

**배열**은 같은 자료형의 값을 여러 개 묶어 **번호(인덱스, 0부터 시작)** 로 다루는 참조형입니다.

| 문법 | 뜻 |
|---|---|
| `int[] arr = new int[5];` | 정수 5개짜리 배열 생성(`int arr[]`로 써도 같음). 인덱스는 0~4 |
| `int[] score = {90, 75, 60};` | 선언과 동시에 초기화 |
| `arr.length` | 배열의 길이(원소 개수). 메소드가 아니므로 괄호 없음 |
| 기본값 | `new`로 만들면 int는 **0**, double은 0.0, boolean은 false, 참조형은 null로 채워짐 |
| `int[][] m = new int[2][3];` | 2행 3열의 2차원 배열. <code style="color:#e03131">m.length</code><b style="color:#e03131">는 행 수</b>, `m[0].length`는 열 수 |

![참조 변수 arr가 힙의 int 5칸을 가리키고, 기본값 0에서 arr[1] = 7, arr[3] = 14로 바뀌는 3단계](/assets/img/posts/2026-12-12-oa-41-array-1d.svg){: width="660" height="360" }

```java
public class Main {
    public static void main(String[] args) {
        int[] arr = new int[5];
        arr[1] = 7;
        arr[3] = arr[1] * 2;
        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
        System.out.println();

        int[] score = {90, 75, 60};
        int total = 0;
        for (int v : score) {
            total += v;
        }
        System.out.println(score.length + " " + total + " " + total / score.length);

        int[][] m = {{1, 2, 3}, {4, 5, 6}};
        System.out.println(m.length + " " + m[0].length + " " + m[1][2]);
    }
}
```

```text
0 7 0 14 0 
3 225 75
2 3 6
```

| 줄 | 설명 |
|---|---|
| 첫째 줄 | 값을 넣지 않은 arr[0]·arr[2]·arr[4]는 기본값 0, arr[3] = 7 × 2 = 14 |
| 둘째 줄 | 길이 3, 합 225, 평균 225 / 3 = 75(정수 나눗셈) |
| 셋째 줄 | 2행, 3열, m[1][2]는 둘째 행의 셋째 값 6 |

![Java 2차원 배열 m이 두 행 배열을 가리키는 구조와 m.length, m[0].length, m[1][2]](/assets/img/posts/2026-12-12-oa-41-java-2d-array.svg){: width="620" height="270" }

> 길이 5인 배열의 마지막 인덱스는 **4**입니다. `arr[5]`에 접근하면 실행 중 `ArrayIndexOutOfBoundsException` 예외가 납니다. 반복문 조건을 `i <= arr.length`로 쓰는 실수를 조심합니다.
{: .prompt-tip }


# 6. 코드 추적

실행 결과를 묻는 문제는 **변수 표를 만들어 한 줄씩 값을 적어 가며** 푸는 것이 가장 확실합니다.

**예시 1 — 최댓값·합계·평균**

```java
public class Main {
    public static void main(String[] args) {
        int[] a = {3, 8, 1, 9, 4};
        int max = a[0], sum = 0;
        for (int i = 0; i < a.length; i++) {
            if (a[i] > max) max = a[i];
            sum += a[i];
        }
        System.out.println(max + " " + sum + " " + sum / a.length);
    }
}
```

| i | a[i] | a[i] > max? | max | sum |
|---|---|---|---|---|
| 시작 | — | — | 3 | 0 |
| 0 | 3 | 3 > 3 거짓 | 3 | 3 |
| 1 | 8 | 참 | 8 | 11 |
| 2 | 1 | 거짓 | 8 | 12 |
| 3 | 9 | 참 | 9 | 21 |
| 4 | 4 | 거짓 | 9 | 25 |

평균은 25 / 5 = 5(정수 나눗셈)입니다.

```text
9 25 5
```

![배열 {3, 8, 1, 9, 4}를 돌며 i마다 max가 3, 8, 8, 9, 9로, sum이 3, 11, 12, 21, 25로 바뀌는 추적](/assets/img/posts/2026-12-12-oa-41-max-sum-trace.svg){: width="660" height="300" }

**예시 2 — 10진수를 2진수 문자열로**

```java
public class Main {
    public static void main(String[] args) {
        int n = 13;
        String bin = "";
        while (n > 0) {
            bin = (n % 2) + bin;
            n /= 2;
        }
        System.out.println(bin);
    }
}
```

| 반복 | n % 2 | bin (앞에 붙임) | n /= 2 후 n |
|---|---|---|---|
| 1 | 13 % 2 = 1 | "1" | 6 |
| 2 | 6 % 2 = 0 | "01" | 3 |
| 3 | 3 % 2 = 1 | "101" | 1 |
| 4 | 1 % 2 = 1 | "1101" | 0 → 반복 끝 |

```text
1101
```

![13을 2로 나눈 나머지 1, 0, 1, 1을 bin 앞에 차례로 붙여 "1101"을 만드는 과정](/assets/img/posts/2026-12-12-oa-41-to-binary.svg){: width="640" height="280" }

**예시 3 — 이중 반복문**

```java
public class Main {
    public static void main(String[] args) {
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= i; j++) {
                System.out.print(i * j + " ");
            }
            System.out.println();
        }
    }
}
```

| i | j가 도는 값 | 출력(i × j) |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 1, 2 | 2 4 |
| 3 | 1, 2, 3 | 3 6 9 |

```text
1 
2 4 
3 6 9 
```

안쪽 반복 횟수가 바깥 변수 i에 따라 늘어나므로 계단 모양이 됩니다. `print(i * j + " ")`에서는 곱셈이 먼저라 숫자 계산 뒤에 공백이 연결됩니다.

![i = 1, 2, 3마다 j가 1부터 i까지만 돌아 1 / 2 4 / 3 6 9의 계단 모양 출력이 되는 이중 반복](/assets/img/posts/2026-12-12-oa-41-nested-loop.svg){: width="600" height="280" }


# 7. 기출 유형 분석

기출 20회분(1,200문항) 가운데 이 강의 범위에서 **7문항**이 나왔습니다. 가장 많이 나온 것은 **래퍼 클래스(3문항)** 이며, 앞 판 강의에 없던 내용이라 1.1절에 보충했습니다.

| 출제 주제 | 문항 수 | 주로 묻는 방식 | 핵심 포인트 |
|---|---|---|---|
| <b style="color:#e03131">래퍼 클래스</b> | 3 | 정의 | 기본 자료형을 **객체 자료형으로 바꿔 주는 클래스**=**wrapper**, int → **Integer**, char → **Character** |
| 문자열과 + 연결 | 2 | 코드 | 문자열이 나온 뒤의 +는 **연결**("5 + 2 = " + 3 + 4는 **34**), 괄호가 있으면 괄호 먼저(**7**) |
| 기본 자료형 | 1 | 구분 | 기본형 8가지에 **bit는 없음** |
| while 조건식은 boolean | 1 | 코드 | `while (y--)`는 Java에서 **컴파일 오류** |

> **기출에서 자주 걸리는 함정**
> - 래퍼 클래스를 묻는 문제의 오답 보기는 `abstract`, `super`, `final` 같은 **예약어**입니다. "감싼다(wrap)"는 뜻을 떠올리면 바로 고를 수 있습니다.
> - `"10" + 5`를 15로 계산하지 않습니다. 한쪽이 문자열이면 숫자도 문자열이 되어 **105**입니다.
> - C 문법에 익숙하면 `while (y--)`를 정상 실행으로 보고 반복 결과를 계산하기 쉽습니다. Java는 정수를 조건으로 쓸 수 없어 실행 결과 대신 **컴파일 오류**가 답입니다.
{: .prompt-warning }


# 8. 확인 문제

> **1.** Java에서 문자형 자료형 char의 크기는 몇 바이트인가? (단답형)
{: .prompt-tip }

**정답과 해설:** **2바이트** Java의 char는 유니코드 문자 1개를 저장하므로 2바이트이다. C의 char(1바이트)와 다르다(1.2절).

> **2.** 다음 중 Java의 기본형(Primitive Type)에 해당하는 것은?  
>    ① 클래스형  
>    ② 인터페이스형  
>    ③ 논리형  
>    ④ 배열형
{: .prompt-tip }

**정답과 해설:** **③** 논리형(boolean)은 기본형 8가지 중 하나이다. 클래스형·인터페이스형·배열형은 참조형이다(1.1절).

> **3.** Java의 기본 자료형과 크기를 잘못 짝지은 것은?  
>    ① byte — 1바이트  
>    ② short — 2바이트  
>    ③ long — 4바이트  
>    ④ double — 8바이트
{: .prompt-tip }

**정답과 해설:** **③** long은 8바이트이다. 4바이트인 정수형은 int이다(1.2절).

> **4.** Java에서 화면 출력에 사용하는 메소드가 **아닌** 것은?  
>    ① System.out.println()  
>    ② System.out.printing()  
>    ③ System.out.printf()  
>    ④ System.out.print()
{: .prompt-tip }

**정답과 해설:** **②** 출력 메소드는 print·println·printf 세 가지이다. printing()이라는 메소드는 없다(3.1절).

> **5.** Java의 변수 선언문으로 옳지 **않은** 것은?  
>    ① long _total;  
>    ② double $rate;  
>    ③ int class;  
>    ④ char A1;
{: .prompt-tip }

**정답과 해설:** **③** class는 예약어라 변수 이름으로 쓸 수 없다. 밑줄·달러 기호로 시작하거나 영문자 뒤에 숫자가 오는 이름은 허용된다(1.3절).

> **6.** 다음 문장의 실행 결과는?
>
> ```java
> System.out.printf("%o|%x|%c%n", 20, 31, 'B');
> ```
>
>    ① 20\|31\|B  
>    ② 24\|1f\|B  
>    ③ 24\|1F\|66  
>    ④ 14\|1f\|B
{: .prompt-tip }

**정답과 해설:** **②** `%o`는 8진수: 20 = 2×8 + 4 → 24. `%x`는 16진수 소문자: 31 = 1×16 + 15 → 1f. `%c`는 문자 그대로 B이다(3.2절).

> **7.** 다음 프로그램의 실행 결과는?
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         int a = 9, b = 4;
>         double c = a / b;
>         double d = (double) a / b;
>         System.out.println(c + " " + d + " " + a % b);
>     }
> }
> ```
>
>    ① 2.25 2.25 1  
>    ② 2 2.25 1  
>    ③ 2.0 2.25 1  
>    ④ 2.0 2.0 2
{: .prompt-tip }

**정답과 해설:** **③** `a / b`는 정수끼리라 몫 2가 먼저 계산된 뒤 double에 들어가 2.0이 된다. `(double) a / b`는 9.0 / 4 = 2.25이고, 9 % 4 = 1이다(2.2절).

> **8.** 다음 문장의 실행 결과는?
>
> ```java
> System.out.println(2 + 3 + "5" + 2 + 3);
> ```
>
>    ① 15  
>    ② 23523  
>    ③ 5523  
>    ④ 555
{: .prompt-tip }

**정답과 해설:** **③** 왼쪽부터 계산한다. 2 + 3 = 5(숫자 덧셈) → 5 + "5" = "55"(문자열) → "55" + 2 = "552" → "552" + 3 = "5523"이다(2.3절).

> **9.** 다음 프로그램의 실행 결과는?
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         int x = 3;
>         int y = ++x * 2 + x--;
>         System.out.println(x + " " + y);
>     }
> }
> ```
>
>    ① 3 12  
>    ② 4 12  
>    ③ 3 11  
>    ④ 4 10
{: .prompt-tip }

**정답과 해설:** **①** `++x`로 x = 4가 되고 4 × 2 = 8이다. 이어서 `x--`는 현재 값 4를 쓴 뒤 x를 3으로 줄인다. y = 8 + 4 = 12, x = 3이다(4.3절).

> **10.** 다음 프로그램의 실행 결과는?
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         int a = 5, b = 0;
>         if (a < 3 && ++b > 0) a++;
>         if (a > 3 || ++b > 0) a += 10;
>         System.out.println(a + " " + b);
>     }
> }
> ```
>
>    ① 5 1  
>    ② 15 2  
>    ③ 16 1  
>    ④ 15 0
{: .prompt-tip }

**정답과 해설:** **④** 첫 if는 `a < 3`이 거짓이라 `&&` 오른쪽 `++b`를 실행하지 않는다(a = 5, b = 0). 둘째 if는 `a > 3`이 참이라 \|\| 오른쪽 `++b`를 실행하지 않고 a += 10 → 15. b는 한 번도 증가하지 않아 0이다(4.4절).

> **11.** 다음 문장의 실행 결과는?
>
> ```java
> int x = 6, y = 3;
> System.out.println((x & y) + " " + (x | y) + " " + (x ^ y) + " " + (x << 1));
> ```
>
>    ① 2 7 5 12  
>    ② 2 7 5 3  
>    ③ 3 6 5 12  
>    ④ 2 5 7 12
{: .prompt-tip }

**정답과 해설:** **①** 6 = 110, 3 = 011. AND = 010(2), OR = 111(7), XOR = 101(5), 6 << 1 = 6 × 2 = 12이다(4.5절).

> **12.** 다음 프로그램의 실행 결과는?
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         int score = 85;
>         int cnt = 0;
>         switch (score / 10) {
>             case 10:
>             case 9:
>                 cnt += 3;
>             case 8:
>                 cnt += 2;
>             case 7:
>                 cnt += 1;
>                 break;
>             default:
>                 cnt = -1;
>         }
>         System.out.println(cnt);
>     }
> }
> ```
>
>    ① 2  
>    ② 3  
>    ③ 6  
>    ④ -1
{: .prompt-tip }

**정답과 해설:** **②** 85 / 10 = 8(정수 나눗셈)이라 `case 8`로 들어가 cnt = 2가 되고, break가 없어 `case 7`까지 실행해 cnt = 3이 된 뒤 break로 빠져나온다(5.1절).

**▶ 2026년 1·2회 기출 변형 문제**

> **13.** (2026-2회 기출 변형) Java의 변수와 자료형에 대한 설명으로 틀린 것은?  
>    ① boolean형은 true와 false 두 값만 가진다.  
>    ② char형은 문자 1개를 저장하며 크기는 2바이트이다.  
>    ③ 실수형 자료형에는 byte, short, float가 있다.  
>    ④ 변수는 값을 주기억장치에 저장해 두기 위한 공간이다.
{: .prompt-tip }

**정답과 해설:** **③** Java의 실수형은 float와 double이다. byte와 short는 정수형이다(1.2절).

> **14.** (2026-2회 기출 변형) 다음 프로그램의 실행 결과는?
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         int x = 8, y = 0, z = 0;
>         y = ++x;
>         z = x--;
>         System.out.print(x + ", " + y + ", " + z);
>     }
> }
> ```
>
>    ① 9, 9, 8  
>    ② 8, 9, 9  
>    ③ 8, 8, 9  
>    ④ 9, 9, 9
{: .prompt-tip }

**정답과 해설:** **②** `y = ++x`는 x를 먼저 9로 올린 뒤 대입하므로 y = 9이다. `z = x--`는 현재 값 9를 먼저 대입한 뒤 x를 8로 줄이므로 z = 9, x = 8이다(4.3절).

> **15.** (2026-1회 기출 변형) 다음 프로그램의 실행 결과는?
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         int[][] t = new int[4][2];
>         System.out.println(t.length);
>     }
> }
> ```
>
>    ① 8  
>    ② 2  
>    ③ 6  
>    ④ 4
{: .prompt-tip }

**정답과 해설:** **④** 2차원 배열에서 `배열명.length`는 **행의 수**이므로 4이다. 열의 수는 `t[0].length`로 구하며 2이고, 전체 원소 수 8은 length로 바로 나오지 않는다(5.3절).

> **16.** (2026-2회 기출 변형) 다음 프로그램의 실행 결과는?
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         int m[][] = {
>             {3, 6, 9},
>             {12, 15, 18} };
>         int sum = 0;
>         for (int[] r : m) {
>             for (int v : r) {
>                 sum += v / 3;
>             }
>         }
>         System.out.println(sum);
>     }
> }
> ```
>
>    ① 63  
>    ② 18  
>    ③ 21  
>    ④ 6
{: .prompt-tip }

**정답과 해설:** **③** 바깥 향상된 for는 행(1차원 배열)을 하나씩, 안쪽 향상된 for는 그 행의 원소를 하나씩 꺼낸다. 원소를 3으로 나눈 몫 1, 2, 3, 4, 5, 6을 모두 더하면 21이다(5.2절, 5.3절).

> **17.** (2026-2회 기출 변형) 다음 if-else 문과 같은 동작을 하도록 조건(삼항) 연산자로 바르게 바꾼 것은?
>
> ```java
> int a = 4, b = 11, m;
> if (a < b)
>     m = b - a;
> else
>     m = a + b;
> ```
>
>    ① `m = (a < b) ? (b - a) : (a + b);`  
>    ② `m = (a > b) ? (b - a) : (a + b);`  
>    ③ `m = (a < b) ? (a + b) : (b - a);`  
>    ④ `m = (a < b) : (b - a) ? (a + b);`
{: .prompt-tip }

**정답과 해설:** **①** `조건 ? 값1 : 값2`는 조건이 참이면 값1, 거짓이면 값2이다. if의 조건 a < b를 그대로 쓰고, 참일 때의 b - a를 `?` 뒤에, 거짓일 때의 a + b를 `:` 뒤에 쓴다. a = 4, b = 11이면 m = 7이다(4.6절).

> **18.** (2026-2회 기출 변형) 다음 프로그램의 실행 결과는?
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         int base = 72, bonus = 15;
>         boolean late = true;
>         int total = (base + bonus) > 100 ? 100 : (base + bonus);
>         if ((total >= 85 && !late) || (base >= 70)) {
>             System.out.println(total + bonus);
>         } else {
>             System.out.println(total - bonus);
>         }
>     }
> }
> ```
>
>    ① 87  
>    ② 102  
>    ③ 100  
>    ④ 72
{: .prompt-tip }

**정답과 해설:** **②** 72 + 15 = 87은 100보다 크지 않으므로 total = 87이다. `total >= 85 && !late`는 late가 true라 거짓이지만, 논리합의 오른쪽 `base >= 70`이 참이므로 전체가 참이 되어 87 + 15 = 102를 출력한다(4.6절, 4.4절).

> **19.** (2026-1회 기출 변형) 다음 프로그램의 실행 결과는?
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         for (int i = 1, s = 0; i <= 12; i++) {
>             if (i % 2 == 0) {
>                 s += i;
>             }
>             if (i == 12) {
>                 System.out.println(s);
>             }
>         }
>     }
> }
> ```
>
>    ① 30  
>    ② 36  
>    ③ 78  
>    ④ 42
{: .prompt-tip }

**정답과 해설:** **④** i가 짝수일 때만 더하므로 s = 2 + 4 + 6 + 8 + 10 + 12 = 42이고, i가 12일 때 그 값을 한 번 출력한다(5.2절, 4.2절).

> **20.** Java에서 int, double 같은 기본 자료형의 값을 객체로 다룰 수 있도록 감싸 주는 클래스를 무엇이라 하는가?  
>    ① final 클래스  
>    ② wrapper 클래스  
>    ③ abstract 클래스  
>    ④ super 클래스
{: .prompt-tip }

**정답과 해설:** **②** 기본형을 객체 자료형으로 바꿔 주는 클래스는 래퍼(wrapper) 클래스이다. final은 상수·상속 금지, abstract는 추상 클래스·메소드, super는 상위 클래스 참조에 쓰는 예약어이다(1.1절).

> **21.** Java의 기본 자료형과 래퍼 클래스를 잘못 짝지은 것은?  
>    ① int - Integer  
>    ② char - Char  
>    ③ double - Double  
>    ④ boolean - Boolean
{: .prompt-tip }

**정답과 해설:** **②** char의 래퍼 클래스는 Character이다. int(Integer)와 char(Character)만 이름이 달라지고 나머지는 첫 글자만 대문자로 바꾼다(1.1절).

> **22.** 다음 Java 문장의 실행 결과를 순서대로 나열한 것은?  
>    `System.out.println("합계 = " + 4 + 6);`  
>    `System.out.println("합계 = " + (4 + 6));`  
>    ① 합계 = 10, 합계 = 10  
>    ② 합계 = 46, 합계 = 46  
>    ③ 합계 = 46, 합계 = 10  
>    ④ 합계 = 10, 합계 = 46
{: .prompt-tip }

**정답과 해설:** **③** 첫 줄은 문자열 뒤에 4, 6이 차례로 연결되어 "합계 = 46"이다. 둘째 줄은 괄호 안 4 + 6 = 10을 먼저 계산한 뒤 연결하므로 "합계 = 10"이다(2.3절).

> **23.** 다음 Java 코드의 실행 결과는?
>    ```java
>    String a = "7";
>    int b = 3;
>    System.out.print(a + b);
>    ```
>    ① 10  
>    ② 73  
>    ③ 7 3  
>    ④ 컴파일 오류
{: .prompt-tip }

**정답과 해설:** **②** a가 문자열이므로 `+`는 문자열 연결을 하고, b의 3이 "3"으로 바뀌어 "73"이 출력된다. 문자열과 정수의 +는 오류가 아니다(2.3절).

{% endraw %}
