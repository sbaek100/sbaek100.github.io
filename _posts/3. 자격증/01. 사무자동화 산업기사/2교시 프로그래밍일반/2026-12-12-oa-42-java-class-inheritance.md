---
title: "[사무자동화산업기사] 42. Java 클래스·생성자·상속과 코드 실행"
date: 2026-12-12 09:42:00 +0900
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

이 글에서는 40번에서 개념으로 배운 클래스·객체·상속·다형성을 Java 문법으로 직접 다룹니다. 클래스 선언과 객체 생성, 생성자와 this, 접근 제어자와 static, extends와 super, 오버라이딩과 오버로딩, 추상 클래스와 인터페이스를 정리하고, 생성자 호출 순서·정적 변수·동적 바인딩처럼 실행 결과를 묻는 코드를 단계별로 따라갑니다. 모든 예제는 실제로 실행해 확인한 결과입니다.

| 포인트 | 핵심 질문 |
|---|---|
| 1. 클래스와 객체 | 클래스는 무엇으로 이루어지고, new와 참조 변수는 어떻게 동작하는가 |
| 2. 생성자와 this | 생성자는 언제 호출되고, 기본 생성자·this·this()는 무엇인가 |
| 3. 접근 제어자와 static | public·protected·default·private의 범위는 어디까지이고, static 변수는 왜 공유되는가 |
| 4. 상속 | extends·super는 어떻게 쓰고, 생성자 호출 순서와 오버라이딩 결과는 어떻게 되는가 |
| 5. 추상 클래스와 인터페이스 | abstract와 interface는 어떻게 다른가 |
| 6. 코드 실행 추적 | 정적 변수·오버라이딩·참조 전달이 섞인 코드의 결과를 어떻게 구하는가 |

> <b style="color:#e03131">붉은 글씨</b>는 2026년 필기 기출(1·2회 문제지), 이기적 CBT 기출 20회분, 2026년 1~3회 응시 후기에서 확인한 키워드입니다. 시험 직전에는 붉은 글씨부터 외웁니다.
{: .prompt-danger }


# 1. 클래스와 객체

## 1.1 클래스 선언

**클래스(Class)** 는 객체지향 기법에서 비슷한 객체들을 묶어 <b style="color:#e03131">공통된 특성을 표현한 자료 추상화</b>의 단위이며, **객체를 만들기 위한 설계도(틀)** 입니다. Java의 클래스는 다음 세 가지로 구성됩니다.

| 구성 요소 | 다른 이름 | 하는 일 |
|---|---|---|
| **필드(Field)** | 멤버 변수 | 객체의 **상태 값**을 저장 |
| **메소드(Method)** | 멤버 함수 | 객체의 **행위**를 구현 |
| **생성자(Constructor)** | — | 객체를 만들 때 필드를 **초기화**. 모든 클래스에 반드시 하나 이상 있음(2절) |

클래스 선언의 모양은 다음과 같습니다.

```java
public class ClassName {    // access modifier: public or (none = default)
    int field;              // field (member variable)

    ClassName() { }         // constructor

    void method() { }       // method (member function)
}
```

클래스 앞에 붙는 접근 지정자는 **public**이거나 **아무것도 쓰지 않는 것(default)** 두 가지 중 하나만 쓸 수 있습니다.

![클래스 ClassName이 필드(상태 값), 생성자(초기화), 메소드(행위) 세 부분으로 이루어진 모습](/assets/img/posts/2026-12-12-oa-42-class-parts.svg){: width="640" height="290" }

## 1.2 객체 생성과 참조 변수

클래스를 선언했으면 **`new` 연산자**로 객체를 만들고, 그 객체를 가리키는 **참조 변수(레퍼런스 변수)** 를 선언해 사용합니다.

![Box b1 = new Box();에서 Box는 자료형(클래스 이름), b1은 참조 변수, new Box()는 힙에 객체를 만들고 생성자를 호출하는 부분임을 나타낸 그림](/assets/img/posts/2026-12-12-oa-42-new-anatomy.svg){: width="680" height="330" }

참조 변수에는 객체 자체가 아니라 **객체가 있는 곳(참조)** 이 들어 있습니다. 그래서 참조 변수를 다른 변수에 대입하면 객체가 복사되는 것이 아니라 **같은 객체를 함께 가리키게** 됩니다.

```java
class Box {
    int value;
}

public class Main {
    public static void main(String[] args) {
        Box a = new Box();
        Box b = a;
        Box c = new Box();
        a.value = 10;
        b.value = 20;
        c.value = 30;
        System.out.println(a.value + " " + b.value + " " + c.value);
        System.out.println((a == b) + " " + (a == c));
    }
}
```

```text
20 20 30
true false
```

| 문장 | 객체1 (a, b가 가리킴) | 객체2 (c가 가리킴) |
|---|---|---|
| `Box b = a;` | a와 b가 **같은 객체**를 가리킴 | — |
| `a.value = 10;` | 10 | 0 |
| `b.value = 20;` | **20** (같은 객체라 a.value도 20) | 0 |
| `c.value = 30;` | 20 | 30 |
| `a == b` / `a == c` | 같은 객체 → true | 다른 객체 → false |

> 참조 변수는 **객체를 가리키는 리모컨**입니다. `b = a`는 리모컨을 하나 더 만든 것이지 TV를 한 대 더 산 것이 아니므로, 어느 리모컨으로 채널을 바꾸든 같은 TV가 바뀝니다.
{: .prompt-info }

![a와 b가 같은 Box 객체를, c가 다른 객체를 가리켜 a == b는 true, a == c는 false인 모습](/assets/img/posts/2026-12-12-oa-42-reference-variables.svg){: width="600" height="270" }

## 1.3 main 메소드와 기본 예제

**main() 메소드**는 Java 프로그램을 실행할 때 **가장 먼저 실행**되는 메소드입니다. 안의 명령문을 순서대로 실행하며, main()이 끝나면 프로그램도 끝납니다. 즉 **실행의 시작점이자 종료점**입니다. 모양은 항상 다음과 같습니다.

```java
public static void main(String[] args) {
    // ...
}
```

main()을 포함하는 클래스는 접근 지정자를 **public**으로 하고, 그 **클래스 이름으로 파일을 저장**합니다(예: `Main` 클래스 → `Main.java`).

다음은 private 필드를 메소드로만 읽고 쓰는 기본 예제입니다.

```java
class Box {
    private int value;

    void setValue(int v) {
        value = v;
    }

    int getValue() {
        return value;
    }
}

public class Main {
    public static void main(String[] args) {
        Box b1 = new Box();
        Box b2 = new Box();
        b1.setValue(250);
        b2.setValue(b1.getValue() / 2);
        System.out.println(b1.getValue() + " " + b2.getValue());
    }
}
```

```text
250 125
```

| 단계 | 문장 | b1.value | b2.value |
|---|---|---|---|
| 1 | `new Box()` 두 번 | 0 | 0 |
| 2 | `b1.setValue(250)` | 250 | 0 |
| 3 | `b2.setValue(250 / 2)` | 250 | 125 |

main 메소드가 실행을 시작하면 `new`로 객체 두 개가 생성되고, 참조 변수 b1·b2로 `setValue()`·`getValue()`를 호출해 각 객체의 필드에 값을 넣고 꺼냅니다. 두 객체는 같은 클래스로 만들었어도 **필드를 따로** 가집니다.

![참조 변수 b1, b2가 각자의 Box 객체를 가리키고 value가 0에서 250, 125로 따로 바뀌는 모습](/assets/img/posts/2026-12-12-oa-42-two-boxes.svg){: width="640" height="250" }

## 1.4 String 클래스의 주요 메소드

Java의 문자열은 기본형이 아니라 **String 클래스의 객체**입니다. 따라서 문자열을 다룰 때는 `참조변수.메소드()` 형태로 String 클래스가 제공하는 메소드를 호출합니다. 위치(인덱스)는 **0부터** 셉니다.

| 메소드 | 하는 일 | 예(s = "Java Office") | 결과 |
|---|---|---|---|
| <code style="color:#e03131">length()</code> | 문자열의 <b style="color:#e03131">길이(글자 수)</b>를 반환 | `s.length()` | 11 |
| <code style="color:#e03131">charAt(i)</code> | <b style="color:#e03131">i번 위치의 문자 하나</b>를 반환 | `s.charAt(2)` | `'v'` |
| <code style="color:#e03131">substring(a, b)</code> | a번부터 b-1번까지 <b style="color:#e03131">일부를 잘라 낸</b> 문자열을 반환(b를 생략하면 끝까지) | `s.substring(0, 4)` | `"Java"` |
| <code style="color:#e03131">split(구분자)</code> | <b style="color:#e03131">구분자로 나누어</b> 문자열 **배열**로 반환 | `s.split(" ")` | `"Java"`, `"Office"` 두 칸짜리 배열 |
| <code style="color:#e03131">equals(t)</code> | <b style="color:#e03131">대소문자를 구분</b>하여 내용이 같으면 true | `s.equals("java office")` | false |
| <code style="color:#e03131">equalsIgnoreCase(t)</code> | <b style="color:#e03131">대소문자를 구분하지 않고</b> 비교 | `s.equalsIgnoreCase("java office")` | true |
| <code style="color:#e03131">compareTo(t)</code> | 사전 순으로 비교하여 <b style="color:#e03131">같으면 0</b>, 앞 문자열이 크면 **양수**, 작으면 **음수** | `"B".compareTo("A")` | 1 |

```java
public class Main {
    public static void main(String[] args) {
        String s = "Java Office";
        System.out.println(s.length() + " " + s.charAt(2));
        System.out.println(s.substring(5) + " " + s.substring(0, 4));
        String[] parts = s.split(" ");
        System.out.println(parts.length + " " + parts[1]);
        System.out.println(s.equals("java office") + " " + s.equalsIgnoreCase("java office"));
        System.out.println("B".compareTo("A") + " " + "A".compareTo("A") + " " + "A".compareTo("C"));
    }
}
```

```text
11 v
Office Java
2 Office
false true
1 0 -2
```

!["Java Office"의 인덱스 0~10과 charAt(2), substring(0, 4), substring(5), split(" ")이 꺼내는 부분](/assets/img/posts/2026-12-12-oa-42-string-methods.svg){: width="680" height="330" }

> **substring은 위치로 잘라 내기, split은 구분자로 나누기**입니다. 시험에서는 두 설명을 바꿔 써 놓고 틀린 것을 고르게 합니다. compareTo는 같으면 **0**이고, 다르면 1이 아니라 처음 다른 문자의 **코드값 차이**를 돌려줍니다("A"와 "C"는 65 - 67 = -2, 한쪽이 다른 쪽의 앞부분이면 길이의 차이). 또 문자열의 내용이 같은지는 `==`가 아니라 equals로 비교합니다.
{: .prompt-tip }


# 2. 생성자와 this

## 2.1 생성자

<b style="color:#e03131">생성자(Constructor)</b> 는 `new`로 객체를 만들 때 <b style="color:#e03131">자동으로 한 번 호출</b>되어 <b style="color:#e03131">필드를 초기화</b>하는 특별한 메소드입니다.

| 규칙 | 내용 |
|---|---|
| 이름 | **클래스 이름과 같아야** 함 |
| 반환형 | **없음**(`void`도 쓰지 않음) |
| 호출 시점 | `new`로 객체를 만들 때 자동 호출. 직접 부를 수 없음 |
| 개수 | 매개 변수를 달리해 **여러 개** 만들 수 있음(생성자 오버로딩) |
| **기본 생성자** | 생성자를 **하나도 쓰지 않으면** 컴파일러가 매개 변수 없는 기본 생성자 `클래스명() { }`를 바이트코드 파일에 **자동으로 추가** |
| 주의 | 매개 변수가 있는 생성자를 하나라도 만들면 기본 생성자는 **자동으로 추가되지 않음** → `new 클래스명()`은 컴파일 오류 |
| 상속 | 생성자는 **상속되지 않음**(4.1절) |

![생성자가 없는 class A에는 컴파일러가 A()를 추가해 new A()가 되지만, B(int x)만 있는 class B는 new B()가 컴파일 오류인 비교](/assets/img/posts/2026-12-12-oa-42-default-constructor.svg){: width="680" height="270" }

## 2.2 this와 this()

| 표현 | 뜻 | 쓰는 곳 |
|---|---|---|
| <code style="color:#e03131">this</code> | <b style="color:#e03131">객체 자기 자신</b>을 가리키는 참조 | 필드와 매개 변수의 이름이 같을 때 `this.x = x;`처럼 필드를 구별 |
| **this()** | **같은 클래스의 다른 생성자**를 호출 | 생성자 안에서 **첫 줄**에만 쓸 수 있음 |

```java
class Point {
    int x, y;

    Point() {
        this(1, 1);
        System.out.println("Point()");
    }

    Point(int x, int y) {
        this.x = x;
        this.y = y;
        System.out.println("Point(int,int)");
    }
}

public class Main {
    public static void main(String[] args) {
        Point p1 = new Point();
        Point p2 = new Point(3, 4);
        System.out.println((p1.x + p1.y) + " " + (p2.x + p2.y));
    }
}
```

```text
Point(int,int)
Point()
Point(int,int)
2 7
```

| 단계 | 일어나는 일 | 출력 |
|---|---|---|
| 1 | `new Point()` → `Point()` 생성자 진입, 첫 줄 `this(1, 1)`로 `Point(int,int)` 호출 | — |
| 2 | `Point(int,int)`가 x = 1, y = 1을 넣고 출력 | Point(int,int) |
| 3 | `Point()`로 돌아와 나머지 실행 | Point() |
| 4 | `new Point(3, 4)` → `Point(int,int)` 직접 호출 | Point(int,int) |
| 5 | p1: 1 + 1 = 2, p2: 3 + 4 = 7 | 2 7 |

> `this(1, 1)`이 먼저 실행되므로 **"Point(int,int)"가 "Point()"보다 먼저** 출력됩니다. 호출받은 생성자가 끝나야 호출한 생성자의 나머지가 실행되기 때문입니다.
{: .prompt-tip }

![new Point()에서 Point()의 첫 줄 this(1, 1)이 Point(int, int)를 먼저 실행하고 돌아와 나머지를 실행하는 순서](/assets/img/posts/2026-12-12-oa-42-this-call.svg){: width="680" height="330" }


# 3. 접근 제어자와 static

## 3.1 접근 제어자

**접근 제어자(접근 지정자)** 는 클래스·필드·메소드를 **어디서 사용할 수 있는지** 정합니다. 40번의 **정보 은닉**을 실현하는 도구입니다.

| 접근 제어자 | 허용 범위 |
|---|---|
| **public** | **모든 접근**을 허용 |
| **protected** | **같은 패키지**의 클래스와, 다른 패키지라도 **상속받은 하위 클래스**에서 접근 가능 |
| **default**(아무것도 안 씀) | **같은 패키지**에 있는 클래스만 허용 |
| **private** | **현재 클래스 내부**에서만 허용 |

| 접근 제어자 | 같은 클래스 | 같은 패키지 | 다른 패키지의 하위 클래스 | 다른 패키지의 일반 클래스 |
|---|---|---|---|---|
| public | O | O | O | O |
| protected | O | O | O | X |
| default | O | O | X | X |
| private | O | X | X | X |

![private(같은 클래스) ⊂ default(같은 패키지) ⊂ protected(+다른 패키지 하위 클래스) ⊂ public(모든 곳)의 범위](/assets/img/posts/2026-12-12-oa-42-access-scope.svg){: width="680" height="330" }

> 넓은 순서로 "**public > protected > default > private**"입니다. <b style="color:#e03131">Java의 접근 제어자는 이 네 가지뿐</b>이므로 `internal`, `friend`, `global` 같은 단어가 보기에 나오면 Java의 접근 제어자가 아닙니다(`internal`은 C#에서 씁니다).
{: .prompt-tip }

## 3.2 static — 클래스 변수와 클래스 메소드

필드나 메소드 앞에 **`static`** 을 붙이면 객체마다 따로 생기지 않고 **클래스에 하나만** 생깁니다.

| 구분 | 인스턴스 변수(static 없음) | 정적 변수·클래스 변수(static) |
|---|---|---|
| 생기는 때 | `new`로 객체를 만들 때마다 | 클래스가 처음 메모리에 올라올 때 **한 번** |
| 개수 | 객체마다 **따로** | 클래스에 **하나**, 모든 객체가 **공유** |
| 사용 | `참조변수.필드` | **`클래스명.필드`** (참조 변수로도 접근은 가능) |
| 예 | 회원마다 다른 번호 | 전체 회원 수 |

```java
class Member {
    static int count = 0;
    int id;

    Member() {
        count++;
        id = count;
    }
}

public class Main {
    public static void main(String[] args) {
        Member a = new Member();
        Member b = new Member();
        Member c = new Member();
        System.out.println(a.id + " " + b.id + " " + c.id);
        System.out.println(Member.count + " " + a.count);
    }
}
```

```text
1 2 3
3 3
```

| 생성 | count (공유) | 새 객체의 id |
|---|---|---|
| `new Member()` → a | 1 | 1 |
| `new Member()` → b | 2 | 2 |
| `new Member()` → c | 3 | 3 |

`count`는 세 객체가 **하나를 공유**하므로 마지막 값 3이 `Member.count`로 읽어도, `a.count`로 읽어도 같습니다. 반면 `id`는 객체마다 따로 있어 1, 2, 3으로 다릅니다.

![static 변수 count는 클래스에 하나만 있어 세 객체가 공유하고, id는 객체마다 따로 있는 모습](/assets/img/posts/2026-12-12-oa-42-static-shared.svg){: width="600" height="290" }

두 번째 예로, static 변수와 인스턴스 변수를 생성자에서 똑같이 1씩 늘려 보면 차이가 분명해집니다.

```java
class Cnt {
    static int s = 0;
    int n = 0;

    Cnt() {
        s++;
        n++;
    }
}

public class Main {
    public static void main(String[] args) {
        Cnt x = new Cnt();
        Cnt y = new Cnt();
        Cnt z = new Cnt();
        System.out.println(z.s + " " + z.n);
    }
}
```

```text
3 1
```

`s`는 객체 3개가 공유하며 세 번 증가해 3이고, `n`은 객체마다 새로 0에서 시작해 한 번씩만 증가하므로 z.n은 1입니다.

**static 메소드(클래스 메소드)** 는 객체 없이 `클래스명.메소드()`로 부릅니다. main()이 static인 이유도 객체를 만들기 전에 JVM이 호출해야 하기 때문입니다. static 메소드 안에서는 **인스턴스 변수나 `this`를 쓸 수 없습니다**(어느 객체의 것인지 정해지지 않았기 때문). 예를 들어 main() 안에서 static이 아닌 필드를 바로 쓰면 컴파일 오류가 납니다.

**[참고] final** — `final` 변수는 값을 바꿀 수 없는 **상수**, `final` 메소드는 **오버라이딩할 수 없는** 메소드, `final` 클래스는 **상속할 수 없는** 클래스입니다(예: `String`은 final 클래스).


# 4. 상속

## 4.1 extends와 super

**상속(Inheritance)** 은 부모 클래스의 속성(필드)과 메소드를 자식 클래스가 물려받는 것입니다. 부모 클래스는 **상위·슈퍼·기반(Base)** 클래스, 자식 클래스는 **하위·서브·파생(Derived)** 클래스라고도 부릅니다. Java에서는 예약어 <code style="color:#e03131">extends</code> 로 <b style="color:#e03131">상속</b>합니다.

```java
class Parent {
    // fields
    // methods
}
class Child extends Parent {
    // inherits fields and methods of Parent
}
```

| 규칙 | 내용 |
|---|---|
| 물려받는 것 | 부모의 필드와 메소드. 자식 클래스 안에서 **따로 선언하지 않고** 바로 사용 가능 |
| 물려받지 못하는 것 | 부모의 **생성자**와 **private 멤버** |
| **단일 상속** | Java의 클래스는 **부모를 하나만** 가질 수 있음(`extends A, B`는 컴파일 오류) |
| 최상위 클래스 | 모든 클래스는 `extends`를 쓰지 않아도 **`java.lang.Object`** 클래스를 자동으로 상속받음 |

![Object ← Parent ← Child 상속 관계와 물려받는 것(필드·메소드), 못 물려받는 것(생성자·private), 단일 상속 규칙](/assets/img/posts/2026-12-12-oa-42-extends.svg){: width="660" height="360" }

<b style="color:#e03131">super</b>는 <b style="color:#e03131">부모를 가리키는 말</b>입니다.

| 표현 | 뜻 |
|---|---|
| **super.필드**, **super.메소드()** | 자식에서 가려진 **부모의 필드·메소드**를 사용 |
| **super()** | <b style="color:#e03131">부모의 생성자</b>를 호출. 자식 생성자의 **첫 줄**에만 쓸 수 있음 |

**생성자 호출 순서** — 자식 객체를 만들면 **부모 생성자가 먼저** 실행되고 자식 생성자가 나중에 실행됩니다. 자식 생성자에 `super(...)`를 쓰지 않으면 컴파일러가 첫 줄에 **`super()`(부모의 기본 생성자 호출)를 자동으로** 넣습니다.

```java
class A {
    A() { System.out.println("A"); }
}
class B extends A {
    B() { System.out.println("B"); }
}
class C extends B {
    C() {
        super();
        System.out.println("C");
    }
}

public class Main {
    public static void main(String[] args) {
        new C();
    }
}
```

```text
A
B
C
```

| 단계 | 일어나는 일 |
|---|---|
| 1 | `new C()` → C() 첫 줄 `super()`로 B() 호출 |
| 2 | B() 첫 줄에 자동으로 들어간 `super()`로 A() 호출 |
| 3 | A() 첫 줄의 자동 `super()`로 Object() 호출 후, A() 본문 실행 → "A" |
| 4 | B()로 돌아와 본문 실행 → "B" |
| 5 | C()로 돌아와 본문 실행 → "C" |

![new C()에서 super()를 따라 A()까지 올라간 뒤 A, B, C 순서로 본문이 실행되는 생성자 호출 순서](/assets/img/posts/2026-12-12-oa-42-constructor-order.svg){: width="600" height="310" }

두 번째 예는 `super(n)`으로 **매개 변수가 있는 부모 생성자**를 고르는 경우입니다.

```java
class Parent {
    Parent() { System.out.println("P()"); }
    Parent(int n) { System.out.println("P(" + n + ")"); }
}
class Child extends Parent {
    Child() { System.out.println("C()"); }
    Child(int n) {
        super(n);
        System.out.println("C(" + n + ")");
    }
}

public class Main {
    public static void main(String[] args) {
        new Child();
        new Child(5);
    }
}
```

```text
P()
C()
P(5)
C(5)
```

`new Child()`는 super()가 자동으로 들어가 **P()** 가, `new Child(5)`는 `super(n)`이 있어 **P(5)** 가 먼저 실행됩니다.

![new Child()는 자동 super()로 Parent()를, new Child(5)는 super(n)으로 Parent(int n)을 먼저 실행해 P() C() P(5) C(5)가 출력되는 흐름](/assets/img/posts/2026-12-12-oa-42-super-n.svg){: width="680" height="270" }

> 생성자 호출은 **자식부터 시작**하지만 **출력은 부모부터** 나옵니다. 건물을 지을 때 위층(자식)을 주문해도 1층(부모)부터 올라가는 것과 같습니다.
{: .prompt-info }

## 4.2 오버라이딩과 오버로딩

**메소드 오버라이딩(Overriding, 재정의)** 은 부모 클래스에서 상속받은 메소드를 자식 클래스에서 **같은 모양으로 다시 정의**하여 자식 객체에 적용하는 것입니다. 오버라이딩해도 **부모 클래스의 정의는 바뀌지 않습니다.** 부모로부터 물려받은 메소드를 재정의해 같은 메시지에 다르게 반응하게 하는 것이 40번의 **다형성**입니다.

```java
class Car {
    String name = "Car";

    void run() {
        System.out.println("Drive");
    }
}
class Truck extends Car {
    void run() {
        System.out.println("Carry");
    }
}

public class Main {
    public static void main(String[] args) {
        Truck t = new Truck();
        System.out.print(t.name + ",");
        t.run();
    }
}
```

```text
Car,Carry
```

`Truck`은 `name` 필드를 선언하지 않았지만 부모 `Car`에서 물려받아 "Car"를 출력합니다. `run()`은 자식이 재정의했으므로 참조 변수 t가 가리키는 Truck 객체의 `run()`이 실행되어 "Carry"가 출력됩니다.

![Truck 객체 안에 Car에서 물려받은 name = "Car"와 재정의한 run()이 있어 t.run()이 Carry를 출력하는 모습](/assets/img/posts/2026-12-12-oa-42-override-truck.svg){: width="640" height="260" }

재정의한 메소드 안에서 부모의 원래 메소드도 쓰고 싶으면 **`super.메소드()`** 로 부릅니다.

```java
class Phone {
    String info() {
        return "Phone";
    }
}
class SmartPhone extends Phone {
    String info() {
        return super.info() + "+App";
    }
}

public class Main {
    public static void main(String[] args) {
        Phone p = new Phone();
        Phone s = new SmartPhone();
        System.out.println(p.info());
        System.out.println(s.info());
    }
}
```

```text
Phone
Phone+App
```

![SmartPhone의 info()가 super.info()로 Phone의 "Phone"을 받아 "+App"을 붙여 "Phone+App"을 만드는 과정](/assets/img/posts/2026-12-12-oa-42-super-method.svg){: width="640" height="240" }

**동적 바인딩** — 부모형 참조 변수에 자식 객체를 넣을 수 있습니다(`Parent p = new Child();`). 이때 <b style="color:#e03131">메소드는 실제 객체(자식)의 것</b>이 실행되지만, **필드와 static 메소드는 참조 변수의 형(부모)** 을 따릅니다.

```java
class P {
    int v = 1;
    void show() { System.out.println("P.show " + v); }
    static void st() { System.out.println("P.st"); }
}
class C extends P {
    int v = 2;
    void show() { System.out.println("C.show " + v); }
    static void st() { System.out.println("C.st"); }
}

public class Main {
    public static void main(String[] args) {
        P obj = new C();
        obj.show();
        System.out.println(obj.v);
        obj.st();
    }
}
```

```text
C.show 2
1
P.st
```

| 호출 | 결정 기준 | 결과 |
|---|---|---|
| `obj.show()` | 인스턴스 메소드 → **실제 객체(C)** | C.show 2 (C 안에서 v는 C의 v = 2) |
| `obj.v` | 필드 → **참조 변수의 형(P)** | 1 |
| `obj.st()` | static 메소드는 오버라이딩되지 않음 → **참조 변수의 형(P)** | P.st |

![P형 변수 obj가 C 객체를 가리킬 때 obj.show()는 C의 메소드, obj.v는 P의 필드, obj.st()는 P의 static 메소드가 쓰이는 모습](/assets/img/posts/2026-12-12-oa-42-dynamic-binding.svg){: width="680" height="360" }

> "**메소드는 객체를 따라가고, 필드와 static은 변수의 형을 따라간다**"로 외웁니다. Java에서 static 메소드는 오버라이딩을 허용하지 않으므로 자식에 같은 이름의 static 메소드가 있어도 부모형 변수로 부르면 부모 것이 실행됩니다.
{: .prompt-tip }

오버라이딩의 규칙은 다음과 같습니다.

| 규칙 | 내용 |
|---|---|
| 모양 | 메소드 **이름·매개 변수 개수·타입**이 부모와 **같아야** 함(반환형도 같게) |
| 접근 범위 | 부모보다 **같거나 넓어야** 함(부모가 public인데 자식이 default면 컴파일 오류) |
| 불가 | **static** 메소드, **final** 메소드, **private** 메소드(상속이 안 되므로)는 오버라이딩 불가 |
| 표시 | 메소드 위에 `@Override`를 붙이면 컴파일러가 올바르게 재정의했는지 검사해 줌 |

**메소드 오버로딩(Overloading)** 은 한 클래스 안에 이름은 같고 **매개 변수의 개수나 타입이 다른** 메소드를 여러 개 두는 것입니다(비교표는 40번 2.5절). 호출할 때 넘긴 인수에 가장 잘 맞는 메소드가 선택됩니다.

```java
class Calc {
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
    String add(String a, String b) { return a + b; }
}

public class Main {
    public static void main(String[] args) {
        Calc c = new Calc();
        System.out.println(c.add(2, 3));
        System.out.println(c.add(2.0, 3));
        System.out.println(c.add("2", "3"));
        System.out.println(c.add('A', 1));
    }
}
```

```text
5
5.0
23
66
```

| 호출 | 선택된 메소드 | 결과 |
|---|---|---|
| `add(2, 3)` | int, int | 5 |
| `add(2.0, 3)` | double, double (3이 3.0으로 변환) | 5.0 |
| `add("2", "3")` | String, String → 문자열 연결 | 23 |
| `add('A', 1)` | char 'A'가 int 65로 변환되어 int, int | 66 |


# 5. 추상 클래스와 인터페이스

**추상 메소드**는 몸체(`{ }`) 없이 **선언만 있는** 메소드이고, 추상 메소드를 하나라도 가진 클래스는 **추상 클래스**(`abstract class`)여야 합니다. 추상 클래스는 **객체를 직접 만들 수 없고(`new` 불가)**, 상속받은 자식 클래스가 추상 메소드를 **반드시 오버라이딩**해야 객체를 만들 수 있습니다. 40번의 **추상화**를 문법으로 표현한 것입니다.

```java
abstract class Shape {
    abstract int area();

    void print() {
        System.out.println("area=" + area());
    }
}
class Rect extends Shape {
    int w, h;
    Rect(int w, int h) { this.w = w; this.h = h; }
    int area() { return w * h; }
}
class Tri extends Shape {
    int b, h;
    Tri(int b, int h) { this.b = b; this.h = h; }
    int area() { return b * h / 2; }
}

public class Main {
    public static void main(String[] args) {
        Shape[] list = { new Rect(3, 4), new Tri(5, 3) };
        for (Shape s : list) {
            s.print();
        }
    }
}
```

```text
area=12
area=7
```

`print()`는 부모 `Shape`에 있지만, 그 안에서 부르는 `area()`는 실제 객체의 것이 실행됩니다. Rect는 3 × 4 = 12, Tri는 5 × 3 / 2 = 15 / 2 = **7**(정수 나눗셈)입니다.

![추상 클래스 Shape의 추상 메소드 area()를 Rect와 Tri가 구현해 print()가 area=12, area=7을 출력하는 구조](/assets/img/posts/2026-12-12-oa-42-abstract-shape.svg){: width="660" height="350" }

**인터페이스(Interface)** 는 구현할 메소드의 **목록(약속)** 만 정해 둔 것입니다. 클래스는 <code style="color:#e03131">implements</code> 로 <b style="color:#e03131">인터페이스를 구현</b>하며, **여러 인터페이스를 동시에** 구현할 수 있어 Java의 단일 상속 제약을 보완합니다.

```java
interface Flyable {
    void fly();
}
interface Swimmable {
    void swim();
}
class Duck implements Flyable, Swimmable {
    public void fly() { System.out.println("Duck flies"); }
    public void swim() { System.out.println("Duck swims"); }
}

public class Main {
    public static void main(String[] args) {
        Duck d = new Duck();
        Flyable f = d;
        f.fly();
        d.swim();
    }
}
```

```text
Duck flies
Duck swims
```

![Duck이 Flyable과 Swimmable 두 인터페이스를 implements하고 Flyable f = d로 f.fly()를 부르는 구조](/assets/img/posts/2026-12-12-oa-42-interface-duck.svg){: width="660" height="320" }

| 구분 | 추상 클래스 | 인터페이스 |
|---|---|---|
| 선언 | `abstract class` | `interface` |
| 물려받는 예약어 | **extends** | **implements** |
| 다중 상속 | 불가(하나만 extends) | **여러 개 implements 가능** |
| 내용 | 일반 필드·일반 메소드·추상 메소드를 모두 가질 수 있음 | 추상 메소드 중심(필드는 자동으로 `public static final` 상수) |
| 객체 생성 | 불가 | 불가 |
| 공통점 | 둘 다 **부모형 참조 변수**로 써서 다형성을 구현 | |

> 인터페이스의 메소드는 자동으로 `public`이므로, 구현하는 클래스에서도 반드시 **public**을 붙여야 합니다(접근 범위를 좁힐 수 없다는 오버라이딩 규칙). 위 예에서 `public void fly()`의 public을 빼면 컴파일 오류입니다.
{: .prompt-tip }


**[기출 보충] 예외 처리 — try · catch · finally · throw · throws**

**예외(Exception)** 는 0으로 나누기, 배열 범위 초과처럼 프로그램이 실행되는 도중에 생기는 오류입니다. 예외를 처리하지 않으면 프로그램이 그 자리에서 멈추므로, Java는 다음 다섯 예약어로 예외를 발생시키고 받아 처리합니다.

| 예약어 | 하는 일 | 쓰는 자리 |
|---|---|---|
| <code style="color:#e03131">try</code> | <b style="color:#e03131">예외가 생길 수 있는 코드</b>를 감쌈 | 블록 |
| <code style="color:#e03131">catch</code> | try에서 생긴 <b style="color:#e03131">예외를 받아 처리</b> | try 바로 뒤 블록(여러 개 가능) |
| <code style="color:#e03131">finally</code> | 예외가 생기든 안 생기든 <b style="color:#e03131">항상 마지막에 실행</b>(파일 닫기 같은 정리 작업) | catch 뒤 블록(생략 가능) |
| <code style="color:#e03131">throw</code> | 예외 객체를 <b style="color:#e03131">직접 발생시킴</b> | 메소드 본문 안의 실행문 |
| <code style="color:#e03131">throws</code> | 그 메소드에서 처리하지 않고 <b style="color:#e03131">호출한 쪽에 넘긴다고 선언</b> | 메소드 선언부 끝 |

```java
public class Main {
    static int div(int a, int b) throws ArithmeticException {
        if (b == 0) throw new ArithmeticException("zero");
        return a / b;
    }

    public static void main(String[] args) {
        int[] bs = {4, 0};
        for (int b : bs) {
            try {
                System.out.println("try " + div(12, b));
            } catch (ArithmeticException e) {
                System.out.println("catch " + e.getMessage());
            } finally {
                System.out.println("finally");
            }
        }
    }
}
```

```text
try 3
finally
catch zero
finally
```

b = 4일 때는 예외가 없어 catch를 건너뛰고 finally로 갑니다. b = 0일 때는 div 안의 `throw`가 예외를 던지므로 `"try " + …` 출력은 실행되지 않고 catch가 예외를 받으며, 이어서 finally가 실행됩니다.

![div(12, b)를 try로 감싸 b = 4이면 try에서 finally로, b = 0이면 throw로 던진 예외를 catch가 받은 뒤 finally로 가는 흐름과 throw·throws의 위치](/assets/img/posts/2026-12-12-oa-42-x-java-exception.svg){: width="680" height="470" }

**[기출 보충] 람다식** — <b style="color:#e03131">람다식(Lambda Expression)</b>은 추상 메소드가 하나뿐인 인터페이스(함수형 인터페이스)를 `(매개변수) -> 식` 모양으로 짧게 구현하는 문법입니다(Java 8부터). 이름 없는 메소드를 값처럼 변수에 담거나 다른 메소드에 넘길 수 있습니다.

```java
interface Calc {
    int apply(int x);
}

public class Main {
    public static void main(String[] args) {
        Calc f = x -> x * 3;
        Calc g = (x) -> { int y = x + 2; return y * y; };
        System.out.println(f.apply(5) + " " + g.apply(1));
    }
}
```

```text
15 9
```

![Calc f = x -> x * 3에서 x는 매개변수, ->는 화살표, x * 3은 반환할 식이며 f.apply(5)가 15, 여러 줄 본문 g.apply(1)이 9가 되는 람다식 구조](/assets/img/posts/2026-12-12-oa-42-x-java-lambda.svg){: width="680" height="300" }

> **[기출 보충]** <code style="color:#e03131">throw</code>(s 없음)는 **지금 예외를 발생시키는 실행문**이고, <code style="color:#e03131">throws</code>는 **메소드 선언부에 붙여 처리 책임을 호출자에게 넘기는 선언**입니다. `final`(상수·상속 금지)은 예외 처리와 관계없는 예약어이고, `except`는 Python의 예외 처리 예약어(46번)입니다. 람다 본문에서 던진 예외도 그 람다를 호출한 쪽의 try·catch가 받습니다.
{: .prompt-info }


# 6. 코드 실행 추적

**예시 1 — static 변수와 생성자**

```java
class Item {
    static int total = 0;
    int price;

    Item(int price) {
        this.price = price;
        total += price;
    }
}

public class Main {
    public static void main(String[] args) {
        new Item(100);
        new Item(250);
        Item c = new Item(50);
        System.out.println(c.price + " " + Item.total);
    }
}
```

| 생성 | this.price | total (공유) |
|---|---|---|
| `new Item(100)` | 100 | 100 |
| `new Item(250)` | 250 | 350 |
| `new Item(50)` → c | 50 | 400 |

```text
50 400
```

생성자의 `this.price = price;`에서 왼쪽 `this.price`는 필드, 오른쪽 `price`는 매개 변수입니다. `total`은 static이라 세 객체의 가격이 누적됩니다.

![new Item(100), new Item(250), new Item(50)마다 static total이 0, 100, 350, 400으로 누적되고 c가 세 번째 객체를 가리키는 모습](/assets/img/posts/2026-12-12-oa-42-item-total.svg){: width="660" height="290" }

**예시 2 — 오버라이딩과 오버로딩이 섞인 경우**

```java
class A {
    int calc(int x) { return x * 2; }
}
class B extends A {
    int calc(int x) { return x * 3; }
    int calc(int x, int y) { return x + y; }
}

public class Main {
    public static void main(String[] args) {
        A a = new B();
        B b = new B();
        System.out.println(a.calc(4) + " " + b.calc(4, 5) + " " + new A().calc(4));
    }
}
```

| 호출 | 판단 | 값 |
|---|---|---|
| `a.calc(4)` | 변수는 A형이지만 실제 객체가 B → B가 **오버라이딩**한 calc(int) | 4 × 3 = 12 |
| `b.calc(4, 5)` | B에 **오버로딩**된 calc(int, int) | 4 + 5 = 9 |
| `new A().calc(4)` | 실제 객체가 A → A의 calc(int) | 4 × 2 = 8 |

```text
12 9 8
```

![a.calc(4)는 B가 재정의한 calc(int)로 12, b.calc(4, 5)는 오버로딩된 calc(int, int)로 9, new A().calc(4)는 A의 calc(int)로 8이 되는 선택](/assets/img/posts/2026-12-12-oa-42-calc-binding.svg){: width="680" height="344" }

**예시 3 — 값 전달과 참조 전달**

```java
public class Main {
    static void change(int n, int[] arr) {
        n = 100;
        arr[0] = 100;
    }

    public static void main(String[] args) {
        int n = 1;
        int[] arr = {1, 2};
        change(n, arr);
        System.out.println(n + " " + arr[0]);
    }
}
```

```text
1 100
```

| 인수 | 전달되는 것 | 메소드 안의 변경이 main에 반영? |
|---|---|---|
| `n` (기본형 int) | **값의 복사본** | 반영 안 됨 → main의 n은 1 그대로 |
| `arr` (배열, 참조형) | **같은 배열을 가리키는 참조**의 복사본 | 같은 배열을 고쳤으므로 반영됨 → arr[0] = 100 |

![change(n, arr) 호출 때 n은 값이, arr은 같은 배열을 가리키는 참조가 복사되어 n = 100은 main에 반영되지 않고 arr[0] = 100은 반영되는 2단계](/assets/img/posts/2026-12-12-oa-42-pass-value-ref.svg){: width="680" height="452" }

**예시 4 — 지역 변수·this·super의 같은 이름**

```java
class P {
    int x = 10;
}
class C extends P {
    int x = 20;

    void show() {
        int x = 30;
        System.out.println(x + " " + this.x + " " + super.x);
    }
}

public class Main {
    public static void main(String[] args) {
        new C().show();
    }
}
```

```text
30 20 10
```

`x`는 가장 가까운 **지역 변수**(30), `this.x`는 **자기 클래스의 필드**(20), `super.x`는 **부모 클래스의 필드**(10)입니다.

![C 객체 안의 부모 필드 x = 10(super.x), 자기 필드 x = 20(this.x), show()의 지역 변수 x = 30(x)](/assets/img/posts/2026-12-12-oa-42-name-scopes.svg){: width="640" height="306" }

**예시 5 — 배열을 돌려주는 static 메소드**

```java
public class Main {
    static int[] make() {
        int[] t = new int[5];
        for (int i = 0; i < t.length; i++) {
            t[i] = i * 2;
        }
        return t;
    }

    public static void main(String[] args) {
        int[] r = make();
        for (int i = 1; i < r.length; i += 2) {
            System.out.print(r[i] + " ");
        }
    }
}
```

| 단계 | 내용 |
|---|---|
| `make()` | t = {0, 2, 4, 6, 8}을 만들어 참조를 돌려줌 |
| 출력 반복 | i = 1, 3만 돌고(i += 2), i = 5에서 5 < 5가 거짓이라 끝 |
| 출력 | r[1] = 2, r[3] = 6 |

```text
2 6 
```

main()이 static이므로, 객체를 만들지 않고 바로 부르려면 `make()`도 **static**이어야 합니다.

![make()가 돌려준 배열 {0, 2, 4, 6, 8}에서 i = 1, 3일 때 r[1] = 2, r[3] = 6을 출력하고 i = 5에서 끝나는 모습](/assets/img/posts/2026-12-12-oa-42-make-array.svg){: width="640" height="266" }


# 7. 기출 유형 분석

기출 20회분(1,200문항) 가운데 이 강의 범위에서 **24문항**이 나왔습니다. 가장 많이 나온 것은 **super 키워드(7문항)** 이고, 그다음이 **예외 처리 예약어(6문항)** 입니다.

| 출제 주제 | 문항 수 | 주로 묻는 방식 | 핵심 포인트 |
|---|---|---|---|
| <b style="color:#e03131">super 키워드</b> | 7 | 정의 | 하위 클래스에서 **상위 클래스의 멤버·생성자를 참조**하는 키워드는 **super** |
| <b style="color:#e03131">예외 처리 예약어(try·catch·finally·throw·throws)</b> | 6 | 정의 | 예외가 생길 코드는 **try**, 처리는 **catch**, 항상 실행은 **finally**, 발생은 **throw**, 호출자에게 넘김은 **throws** |
| <b style="color:#e03131">오버라이딩과 업캐스팅 실행 결과</b> | 4 | 코드·정의 | `Parent p = new Child()`에서 메소드는 **실제 객체(자식)의 것**이 실행됨, 재정의는 **오버라이딩** |
| <b style="color:#e03131">extends·implements·this 키워드</b> | 3 | 정의 | 상속은 **extends**, 인터페이스 구현은 **implements**, 자기 자신 참조는 **this** |
| 접근 제어자 종류 | 2 | 구분 | public·protected·default·private 네 가지뿐, **internal은 C#** |
| 람다식과 try-catch | 1 | 코드 | 람다 본문에서 던진 예외를 호출한 메소드의 **catch가 받아** 그 값을 반환 |
| static 메소드 호출 계산 | 1 | 코드 | static 메소드는 객체 없이 **클래스이름.메소드()** 로 호출 |

> **기출에서 자주 걸리는 함정**
> - super와 this가 같은 보기에 나옵니다. **부모 쪽은 super, 자기 자신은 this**이고, Python의 self나 current는 Java 예약어가 아닙니다.
> - throw와 throws를 바꿔 냅니다. 실행문으로 **던지는 것은 throw**, 선언부에서 **넘긴다고 알리는 것은 throws**입니다.
> - "반드시 실행되는 블록"에 final을 섞어 냅니다. 답은 **finally**이고 final은 상수·상속 금지 예약어입니다.
> - 업캐스팅 코드에서 변수의 형(부모)을 보고 부모 메소드를 고르면 틀립니다. 오버라이딩된 메소드는 **동적 바인딩으로 자식 것**이 실행됩니다.
{: .prompt-warning }

# 8. 확인 문제

> **1.** Java에서 클래스를 상속할 때 사용하는 예약어는? (단답형)
{: .prompt-tip }

**정답과 해설:** **extends** `class 자식 extends 부모`처럼 쓴다. 인터페이스를 구현할 때는 implements를 쓴다(4.1절, 5절).

> **2.** Java에서 클래스를 선언한 뒤 객체를 생성할 때 사용하는 연산자는? (단답형)
{: .prompt-tip }

**정답과 해설:** **new** `Box b = new Box();`처럼 new 연산자로 객체를 만들고 생성자를 호출한 뒤, 참조 변수로 그 객체를 사용한다(1.2절).

> **3.** Java의 접근 제어자에 해당하지 **않는** 것은?  
>    ① protected  
>    ② public  
>    ③ internal  
>    ④ private
{: .prompt-tip }

**정답과 해설:** **③** Java의 접근 제어자는 public·protected·default·private 네 가지이다. internal은 Java의 접근 제어자가 아니다(3.1절).

> **4.** Java의 접근 제어자에 대한 설명으로 옳지 **않은** 것은?  
>    ① public은 모든 접근을 허용한다.  
>    ② private은 현재 클래스 내부에서만 접근을 허용한다.  
>    ③ 아무것도 쓰지 않은 default는 같은 패키지에 있는 클래스만 접근을 허용한다.  
>    ④ protected는 다른 패키지의 모든 클래스에서 자유롭게 접근할 수 있다.
{: .prompt-tip }

**정답과 해설:** **④** protected는 같은 패키지의 클래스와, 다른 패키지라면 **상속받은 하위 클래스**에서만 접근할 수 있다(3.1절).

> **5.** Java의 생성자에 대한 설명으로 옳지 **않은** 것은?  
>    ① 생성자의 이름은 클래스 이름과 같아야 한다.  
>    ② 생성자는 값을 돌려주지 않으므로 반환형 자리에 void를 써야 한다.  
>    ③ 생성자를 하나도 작성하지 않으면 컴파일러가 기본 생성자를 자동으로 추가한다.  
>    ④ 매개 변수를 달리하여 생성자를 여러 개 정의할 수 있다.
{: .prompt-tip }

**정답과 해설:** **②** 생성자에는 반환형을 아예 쓰지 않는다. void를 붙이면 생성자가 아니라 이름이 같은 일반 메소드가 되어 버린다(2.1절).

> **6.** Java의 상속에 대한 설명으로 옳지 **않은** 것은?  
>    ① 모든 클래스는 java.lang.Object 클래스를 암묵적으로 상속받는다.  
>    ② 자식 클래스는 부모 클래스의 생성자와 private 멤버를 제외한 멤버를 물려받는다.  
>    ③ extends 뒤에 부모 클래스를 쉼표로 여러 개 나열하여 다중 상속할 수 있다.  
>    ④ 자식 생성자에서 super()를 쓰지 않으면 부모의 기본 생성자가 자동으로 먼저 호출된다.
{: .prompt-tip }

**정답과 해설:** **③** Java의 클래스는 단일 상속만 가능하다. 여러 부모의 기능이 필요하면 인터페이스를 여러 개 implements한다(4.1절, 5절).

> **7.** 다음 프로그램의 실행 결과는?
>
> ```java
> class Base {
>     static int cnt = 0;
>     Base() { cnt++; }
> }
> class Sub extends Base {
>     Sub() { cnt += 10; }
> }
>
> public class Main {
>     public static void main(String[] args) {
>         new Base();
>         new Sub();
>         new Sub();
>         System.out.println(Base.cnt);
>     }
> }
> ```
>
>    ① 21  
>    ② 3  
>    ③ 23  
>    ④ 20
{: .prompt-tip }

**정답과 해설:** **③** cnt는 static이라 하나를 공유한다. `new Base()` → 1. `new Sub()`는 부모 생성자 Base()가 먼저 실행되어 2, 이어서 Sub()에서 +10 → 12. 다시 `new Sub()` → 13 → 23이다(3.2절, 4.1절).

> **8.** 다음 프로그램의 실행 결과는?
>
> ```java
> class X {
>     X() { System.out.print("x"); }
>     X(int n) { System.out.print("X" + n); }
> }
> class Y extends X {
>     Y() { System.out.print("y"); }
>     Y(int n) {
>         super(n * 2);
>         System.out.print("Y" + n);
>     }
> }
>
> public class Main {
>     public static void main(String[] args) {
>         new Y();
>         System.out.print(" ");
>         new Y(3);
>     }
> }
> ```
>
>    ① y Y3  
>    ② xy X6Y3  
>    ③ yx Y3X6  
>    ④ xy xY3
{: .prompt-tip }

**정답과 해설:** **②** `new Y()`는 자동 super()로 X()가 먼저 실행되어 "x", 다음 "y". `new Y(3)`은 `super(3 * 2)`로 X(int)가 먼저 실행되어 "X6", 다음 "Y3"이다(4.1절).

> **9.** 다음 프로그램의 실행 결과는?
>
> ```java
> class Animal {
>     String name() { return "animal"; }
>     void speak() { System.out.println(name() + " sound"); }
> }
> class Dog extends Animal {
>     String name() { return "dog"; }
> }
>
> public class Main {
>     public static void main(String[] args) {
>         Animal a = new Dog();
>         a.speak();
>     }
> }
> ```
>
>    ① animal sound  
>    ② dog sound  
>    ③ sound  
>    ④ 컴파일 오류
{: .prompt-tip }

**정답과 해설:** **②** speak()는 Animal에 있지만, 그 안에서 부르는 name()은 실제 객체(Dog)가 오버라이딩한 메소드가 실행되어 "dog"를 돌려준다(4.2절).

> **10.** 다음 프로그램의 실행 결과는?
>
> ```java
> class A {
>     int calc(int x) { return x * 2; }
> }
> class B extends A {
>     int calc(int x) { return x * 3; }
>     int calc(int x, int y) { return x + y; }
> }
>
> public class Main {
>     public static void main(String[] args) {
>         A a = new B();
>         System.out.println(a.calc(5) + new B().calc(1, 2));
>     }
> }
> ```
>
>    ① 13  
>    ② 153  
>    ③ 18  
>    ④ 10 3
{: .prompt-tip }

**정답과 해설:** **③** `a.calc(5)`는 실제 객체 B가 오버라이딩한 calc(int)로 5 × 3 = 15, `new B().calc(1, 2)`는 오버로딩된 calc(int, int)로 1 + 2 = 3이다. 둘 다 int이므로 문자열 연결이 아니라 덧셈이 되어 18을 출력한다(4.2절, 6절 예시 2).

> **11.** 다음 프로그램의 실행 결과는?
>
> ```java
> public class Main {
>     static int[] build() {
>         int[] t = new int[4];
>         for (int i = 0; i < t.length; i++) {
>             t[i] = i + 1;
>         }
>         return t;
>     }
>
>     public static void main(String[] args) {
>         int[] r = build();
>         int s = 0;
>         for (int i = 0; i < r.length; i++) {
>             s += r[i] * i;
>         }
>         System.out.println(s);
>     }
> }
> ```
>
>    ① 10  
>    ② 20  
>    ③ 30  
>    ④ 24
{: .prompt-tip }

**정답과 해설:** **②** r = {1, 2, 3, 4}이다. s = 1×0 + 2×1 + 3×2 + 4×3 = 0 + 2 + 6 + 12 = 20이다(6절 예시 5).

> **12.** 추상 클래스와 인터페이스에 대한 설명으로 옳지 **않은** 것은?  
>    ① 추상 메소드를 하나라도 가진 클래스는 abstract로 선언해야 한다.  
>    ② 추상 클래스는 new 연산자로 객체를 직접 생성할 수 있다.  
>    ③ 한 클래스가 여러 인터페이스를 동시에 implements할 수 있다.  
>    ④ 추상 클래스를 상속받은 일반 클래스는 추상 메소드를 모두 오버라이딩해야 한다.
{: .prompt-tip }

**정답과 해설:** **②** 추상 클래스와 인터페이스는 객체를 직접 만들 수 없다. 자식 클래스가 추상 메소드를 구현한 뒤 그 자식으로 객체를 만든다(5절).

**▶ 2026년 1·2회 기출 변형 문제**

> **13.** (2026-1회 기출 변형) Java의 생성자(Constructor)에 대한 설명으로 옳은 것은?  
>    ① `new`로 객체를 만들 때 자동으로 호출되어 필드 등을 초기화한다.  
>    ② 반환값이 없으므로 반환형 자리에 반드시 void를 쓴다.  
>    ③ 이름은 클래스 이름과 관계없이 자유롭게 지을 수 있다.  
>    ④ 자식 클래스는 부모 클래스의 생성자를 그대로 물려받는다.
{: .prompt-tip }

**정답과 해설:** **①** 생성자는 객체가 생성될 때 초기화를 맡는다. 반환형을 아예 쓰지 않으며(void를 쓰면 일반 메소드가 됨), 이름은 클래스 이름과 같아야 하고, 상속되지 않는다(2.1절).

> **14.** (2026-2회 기출 변형) Java String 클래스의 메소드에 대한 설명으로 옳지 **않은** 것은?  
>    ① `charAt(i)`: i번 위치에 있는 문자 하나를 반환한다.  
>    ② `length()`: 문자열의 글자 수를 반환한다.  
>    ③ `split(구분자)`: 시작 위치와 끝 위치를 지정해 문자열의 일부를 잘라 낸다.  
>    ④ `equals(t)`: 대소문자를 구분하여 두 문자열의 내용이 같으면 true를 반환한다.
{: .prompt-tip }

**정답과 해설:** **③** 위치를 지정해 일부를 잘라 내는 것은 substring()이다. split()은 구분자를 기준으로 문자열을 나누어 배열로 돌려준다(1.4절).

> **15.** (2026-2회 기출 변형) 다음 문장의 실행 결과는?
>
> ```java
> String a = "Data", b = "data";
> System.out.println(a.equals(b) + " " + a.equalsIgnoreCase(b) + " " + a.compareTo("Data"));
> ```
>
>    ① true true 0  
>    ② false true 0  
>    ③ false true 1  
>    ④ false false 0
{: .prompt-tip }

**정답과 해설:** **②** equals는 대소문자를 구분하므로 "Data"와 "data"는 false, equalsIgnoreCase는 대소문자를 무시하므로 true이다. compareTo는 두 문자열이 같으면 0을 반환한다(1.4절).

**▶ 기출 20회분 변형 문제**

> **16.** Java에서 try 블록의 예외 발생 여부와 상관없이 맨 마지막에 실행되어, 파일 닫기 같은 정리 작업을 맡기기에 알맞은 블록은?  
>    ① catch  
>    ② throw  
>    ③ finally  
>    ④ throws
{: .prompt-tip }

**정답과 해설:** **③** finally 블록은 예외가 나든 안 나든 마지막에 실행된다. catch는 예외가 났을 때만 실행되고, throw는 예외를 발생시키는 실행문, throws는 예외를 넘긴다는 선언이다(5절 기출 보충).

> **17.** Java 메소드 선언부의 매개변수 목록 뒤에 붙여, 그 메소드 안에서 생길 수 있는 예외를 직접 처리하지 않고 호출한 쪽으로 넘긴다는 뜻을 나타내는 예약어는?  
>    ① throw  
>    ② throws  
>    ③ try  
>    ④ final
{: .prompt-tip }

**정답과 해설:** **②** `int read() throws IOException`처럼 선언부에 쓰는 것은 throws이다. throw는 메소드 본문 안에서 예외 객체를 실제로 던지는 실행문이다(5절 기출 보충).

> **18.** 다음 Java 프로그램의 실행 결과는?
>
> ```java
> interface G { int get(int x) throws Exception; }
> public class Main {
>     static int call(G g, int v) {
>         try { return g.get(v) * 2; }
>         catch (Exception e) { return -1; }
>         finally { System.out.print("F"); }
>     }
>     public static void main(String[] args) {
>         G g = x -> { if (x > 5) throw new Exception(); return x + 1; };
>         System.out.print(call(g, 3));
>         System.out.print(call(g, 9));
>     }
> }
> ```
>
>    ① 8-1  
>    ② 8F-1F  
>    ③ F8F-1  
>    ④ F8-1
{: .prompt-tip }

**정답과 해설:** **③** call(g, 3)은 예외 없이 (3 + 1) × 2 = 8을 반환하려 하지만 반환 직전에 finally가 F를 먼저 출력하고, main이 8을 출력한다. call(g, 9)는 람다가 예외를 던져 catch가 -1을 반환하고, 역시 finally의 F가 먼저 찍힌 뒤 -1이 출력된다. 그래서 F8F-1이다(5절 기출 보충).

> **19.** 다음 Java 프로그램의 실행 결과는?
>
> ```java
> class A {
>     int f() { return 2; }
>     int g() { return f() + 1; }
> }
> class B extends A {
>     int f() { return 5; }
>     int g() { return super.g() * 2; }
> }
> public class Main {
>     public static void main(String[] args) {
>         A a = new B();
>         System.out.print(a.g());
>     }
> }
> ```
>
>    ① 4  
>    ② 6  
>    ③ 10  
>    ④ 12
{: .prompt-tip }

**정답과 해설:** **④** a는 B 객체이므로 B의 g()가 실행되고, super.g()로 A의 g()를 부른다. A의 g() 안의 f()는 동적 바인딩으로 B가 재정의한 f()가 실행되어 5 + 1 = 6이고, B의 g()가 6 × 2 = 12를 반환한다(4.1절, 4.2절).
