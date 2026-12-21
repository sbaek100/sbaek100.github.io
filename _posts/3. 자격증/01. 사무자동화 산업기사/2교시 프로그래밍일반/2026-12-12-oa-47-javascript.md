---
title: "[사무자동화산업기사] 47. 자바스크립트(JavaScript)"
date: 2026-12-12 09:47:00 +0900
categories:
  - 3.자격증
  - 사무자동화산업기사
  - 프로그래밍일반
tags:
  - 사무자동화산업기사
  - 프로그래밍일반
  - JavaScript
math: false
mermaid: false
---

이 글에서는 웹 브라우저에서 실행되는 대표적인 클라이언트 측 스크립트 언어인 **자바스크립트(JavaScript)** 를 정리합니다. HTML 문서에 넣는 방법, 변수와 자료형, `==`와 `===`·`typeof` 같은 연산자, 제어문과 함수, 객체·배열 메서드, 그리고 DOM을 이용해 웹 페이지를 바꾸는 방법과 이벤트까지 다룹니다. 스크립트 언어 전반은 43번에서 다루었습니다.

| 포인트 | 핵심 질문 |
|---|---|
| 1. 자바스크립트의 개요와 특징 | 자바스크립트는 어떤 언어이고, 웹 페이지는 어떤 과정으로 화면에 나타나는가 |
| 2. HTML에 삽입하는 방법 | `<script>` 태그는 어디에 두고, 외부 .js 파일은 어떻게 연결하는가 |
| 3. 변수·자료형·연산자 | var·let·const, typeof의 결과, `==`와 `===`, 연산자 우선순위는 어떠한가 |
| 4. 제어문과 함수 | if·switch·while·for·do-while은 어떻게 다르고, 함수는 어떻게 만드는가 |
| 5. 객체와 배열 | instanceof·delete·in 같은 연산자와 push·pop·shift·slice·splice·sort는 무엇을 하는가 |
| 6. DOM·출력 메서드·이벤트 | DOM은 무엇이고, getElementById·innerHTML·console.log·document.write·alert은 어떻게 다른가 |

> <b style="color:#e03131">붉은 글씨</b>는 2026년 필기 기출(1·2회 문제지), 이기적 CBT 기출 20회분, 2026년 1~3회 응시 후기에서 확인한 키워드입니다. 시험 직전에는 붉은 글씨부터 외웁니다.
{: .prompt-danger }


# 1. 자바스크립트의 개요와 특징

## 1.1 자바스크립트의 개념

**자바스크립트(JavaScript)** 는 웹 브라우저에서 주로 쓰이는 **객체지향 스크립트 언어**입니다. HTML이 웹 페이지의 **뼈대(내용)**, CSS가 **겉모습(디자인)** 을 맡는다면, 자바스크립트는 **동작**을 맡습니다. 버튼을 누르거나 글자를 입력하는 등 웹 페이지에서 일어나는 **사용자 이벤트를 처리**할 수 있고, 브라우저가 제공하는 **내장 객체**(document, window 등)를 활용하면 다양한 형태의 웹 페이지를 만들 수 있습니다.

| 웹 기술 | 맡는 일 | 비유 |
|---|---|---|
| HTML | 문서의 구조와 내용 | 집의 골조 |
| CSS | 글꼴·색·배치 같은 모양 | 인테리어 |
| **JavaScript** | 클릭 처리, 내용 바꾸기 같은 동작 | 전기 배선과 스위치 |

![HTML은 구조와 내용, CSS는 글꼴·색·배치, JavaScript는 클릭 처리 같은 동작을 맡는 웹 페이지의 세 층](/assets/img/posts/2026-12-12-oa-47-web-layers.svg){: width="660" height="236" }

**[기출 보충] HTML 특수 문자와 HTML5 의미 요소** — 자바스크립트가 다루는 HTML 문서 쪽에서도 문제가 나옵니다. HTML은 공백을 여러 칸 써도 한 칸으로 줄여 보여 주고, `<`·`>`는 태그 기호로 쓰이므로 이런 글자는 **특수 문자(엔티티, `&이름;`)** 로 씁니다.

| 특수 문자 | 화면에 보이는 것 | 뜻 |
|---|---|---|
| <code style="color:#e03131">&amp;nbsp;</code> | (공백) | <b style="color:#e03131">줄바꿈 없는 공백</b>(Non-Breaking SPace). 여러 칸 띄우거나 줄이 바뀌어도 앞뒤를 붙여 둠 |
| `&lt;` / `&gt;` | `<` / `>` | 작다(less than) / 크다(greater than) |
| `&amp;` | `&` | 앰퍼샌드 |
| `&quot;` | `"` | 큰따옴표 |
| `&copy;` | `©` | 저작권 기호 |

HTML5는 `<div>`로만 나누던 화면 구역에 뜻이 드러나는 이름을 붙인 **의미(시맨틱) 요소**를 추가했습니다.

| 요소 | 나타내는 구역 |
|---|---|
| <code style="color:#e03131">&lt;header&gt;</code> | 페이지나 섹션의 <b style="color:#e03131">시작(머리) 부분</b>. 로고·제목·검색 |
| `<nav>` | 주요 메뉴(내비게이션 링크) 묶음 |
| `<section>` | 주제별로 묶은 구역. 보통 제목(h1~h6)을 포함 |
| `<article>` | 떼어 내도 뜻이 통하는 독립된 글(게시물·기사·댓글) |
| `<aside>` | 본문 옆의 보조 내용(광고·관련 링크) |
| `<figure>` | 그림·도표·코드 같은 독립 콘텐츠와 그 설명(`<figcaption>`) |
| `<footer>` | 페이지나 섹션의 끝 부분. 저작권·연락처 |

![HTML5 의미 요소 header, nav, section, article, figure, aside, footer가 웹 페이지의 어느 구역을 맡는지와 head는 화면에 보이는 머리글이 아니라는 설명](/assets/img/posts/2026-12-12-oa-47-x-html5-semantic.svg){: width="680" height="400" }

> **[기출 보충]** `<head>`는 HTML5 이전부터 있던 **문서 정보 영역**(title·meta·script 연결)으로 화면에 보이지 않습니다. 화면 맨 위의 머리글 구역은 <code style="color:#e03131">&lt;header&gt;</code>입니다. 보기에 head와 header가 함께 나오면 이름을 끝까지 확인합니다.
{: .prompt-info }

## 1.2 자바스크립트의 특징

| 특징 | 설명 |
|---|---|
| **인터프리터 언어** | 컴파일하지 않고 **사용자의 웹 브라우저가 직접 번역·실행** |
| **클라이언트 측 스크립트** | 서버가 아니라 사용자의 컴퓨터(브라우저)에서 실행 |
| **HTML 문서에 포함** | 소스 코드를 HTML 문서 안에 넣거나 외부 .js 파일로 연결 |
| **동적 타이핑** | 변수에 자료형을 지정하지 않고, 값에 따라 자동으로 자료형이 정해짐 |
| **객체 기반(프로토타입 기반)** | 원래 클래스 없이 객체를 만드는 방식. ES6(2015)부터 `class` 문법 추가 |
| **이벤트 처리** | 클릭·키 입력·페이지 로드 같은 이벤트에 반응하는 코드를 작성 |
| 표준 이름 | ECMAScript(ES). ES5(2009), ES6(2015)부터 `let`, `const`, 화살표 함수, class 등 추가 |

> 자바스크립트는 이름만 비슷할 뿐 **Java와는 다른 언어**입니다. Java는 컴파일 후 JVM에서 실행되는 정적 타이핑 언어이고, 자바스크립트는 브라우저에서 바로 실행되는 동적 타이핑 스크립트 언어입니다. 지금은 Node.js를 이용해 서버에서도 실행합니다.
{: .prompt-info }

## 1.3 웹 페이지 로딩 과정

브라우저가 웹 페이지를 화면에 보여 주는 과정은 크게 **파싱**과 **렌더링** 두 단계입니다.

| 단계 | 하는 일 |
|---|---|
| **파싱(Parsing)** | 브라우저가 HTML과 CSS 코드를 분석하여 **DOM(Document Object Model) 트리**를 만듦 |
| **렌더링(Rendering)** | DOM 트리와 CSS 스타일 정보를 바탕으로 웹 페이지를 **화면에 그림** |

자바스크립트가 HTML 요소를 찾아 바꾸려면 그 요소가 **DOM 트리에 이미 만들어져 있어야** 합니다. 이 점이 2절의 `<script>` 위치, 6절의 getElementById 사용 시점과 연결됩니다.

![브라우저가 HTML·CSS를 파싱해 DOM 트리를 만들고 렌더링해 화면에 그리며, JavaScript는 DOM에 만들어진 요소만 바꿀 수 있음을 나타낸 그림](/assets/img/posts/2026-12-12-oa-47-load-process.svg){: width="680" height="236" }


# 2. HTML에 삽입하는 방법

자바스크립트 코드는 HTML 문서 안에서 <code style="color:#e03131">&lt;script&gt;</code> ~ <code style="color:#e03131">&lt;/script&gt;</code> <b style="color:#e03131">태그</b>로 감싸 작성합니다. 넣는 방법은 다음 세 가지입니다.

| 방법 | 형태 | 특징 |
|---|---|---|
| <b style="color:#e03131">내부(Internal) 방식</b> | `<head>` 또는 `<body>` 안에 `<script>코드</script>` | 그 문서에서만 사용. `<head>`에 넣거나 `<body>` 태그 **끝**에 넣음 |
| <b style="color:#e03131">외부(External) 방식</b> | 별도의 **.js 파일**을 만들고 <code style="color:#e03131">&lt;script src="파일.js"&gt;&lt;/script&gt;</code>로 연결 | **같은 코드를 여러 HTML 페이지에서 재사용** 가능. 유지보수가 쉬움 |
| <b style="color:#e03131">인라인 이벤트 속성</b> | `<button onclick="myFunction()">` | HTML 태그의 이벤트 속성에 짧은 코드나 함수 호출을 직접 씀 |

**예 1** — `<head>` 안에 함수를 정의하고, 버튼의 onclick 속성으로 호출하는 내부 방식입니다.

```html
<!DOCTYPE html>
<html>
<head>
<script>
function myFunction() {
  document.getElementById("exam").innerHTML = "After";
}
</script>
</head>
<body>
<h1>JavaScript Example</h1>
<p id="exam">Before</p>
<button type="button" onclick="myFunction()">Change</button>
</body>
</html>
```

처음에는 문단에 `Before`가 보이고, **Change 버튼을 누르면** onclick 이벤트로 myFunction()이 실행되어 id가 `exam`인 문단의 내용이 `After`로 바뀝니다.

![Change 버튼 클릭이 onclick 이벤트로 myFunction()을 실행해 getElementById("exam").innerHTML = "After"로 문단이 Before에서 After로 바뀌는 흐름](/assets/img/posts/2026-12-12-oa-47-onclick-flow.svg){: width="680" height="220" }

**예 2** — 같은 기능을 `<body>` 끝에 `<script>`를 두어 작성할 수도 있습니다.

```html
<!DOCTYPE html>
<html>
<body>
<h1>JavaScript Example</h1>
<p id="exam">Before</p>
<button type="button" onclick="myFunction()">Change</button>
<script>
function myFunction() {
  document.getElementById("exam").innerHTML = "After";
}
</script>
</body>
</html>
```

**예 3** — 외부 파일 방식입니다. `script.js` 파일에 함수를 저장해 두고 HTML에서는 `src` 속성으로 연결만 합니다.

```html
<!DOCTYPE html>
<html>
<body>
<script src="script.js"></script>
</body>
</html>
```

> `<script>`를 `<body>` **끝**에 두는 이유는 그 위의 HTML 요소들이 먼저 파싱되어 DOM에 만들어진 뒤에 스크립트가 실행되도록 하기 위해서입니다. `<head>`에서 요소를 바로 찾으면 아직 요소가 없어 null이 됩니다(예 1은 함수 **정의**만 head에 있고, 실행은 버튼을 누를 때라서 문제없음).
{: .prompt-info }

> 자바스크립트를 넣는 태그는 **`<script>`** 하나뿐입니다. `<java>`, `<javascript>`, `<scripting>`, `<htmlscript>` 같은 태그는 없습니다. 외부 파일은 `href`가 아니라 **`src`** 속성으로 연결합니다(`href`는 CSS의 `<link>` 태그에서 씀).
{: .prompt-tip }

![HTML 문서 안에서 내부 방식(head 안 또는 body 끝의 script), 인라인 이벤트 속성(onclick), 외부 방식(script src)의 위치](/assets/img/posts/2026-12-12-oa-47-script-placement.svg){: width="680" height="300" }


# 3. 변수·자료형·연산자

## 3.1 변수 선언

자바스크립트는 값을 보고 **자동으로 자료형을 판단**하므로 변수 선언이 다른 언어보다 간단합니다. 자료형을 쓰지 않고 키워드만 붙이며, 일반적인 경우에는 **선언 없이 바로 대입해도** 변수가 만들어집니다. 변수를 명시적으로 선언할 때는 `var`(전통 방식)를 쓰고, ES6부터는 `let`, `const`도 씁니다.

| 키워드 | 재대입 | 범위 | 특징 |
|---|---|---|---|
| (선언 없음) | 가능 | 전역 | `x = 7`처럼 바로 사용. strict 모드에서는 오류 |
| `var` | 가능 | 함수 단위 | 선언 전에 써도 오류 없이 `undefined`(호이스팅) |
| `let` | 가능 | 블록 `{ }` 단위 | 선언 전에 쓰면 ReferenceError |
| `const` | **불가**(상수) | 블록 단위 | 선언과 동시에 값을 넣어야 함. 재대입하면 TypeError |

![예시 함수 안에서 var a는 함수 전체에서 보이고 블록 안의 let b, const c는 블록 밖에서 ReferenceError가 나는 범위와 재대입 가능 여부](/assets/img/posts/2026-12-12-oa-47-var-let-const.svg){: width="660" height="270" }

```javascript
console.log(hv);
var hv = 3;
undeclared = 7;
console.log(undeclared);
const PI = 3.14;
try { PI = 3; } catch (e) { console.log(e.name); }
const ca = [1];
ca.push(2);
console.log(ca);
```

```text
undefined
7
TypeError
[ 1, 2 ]
```

> const는 **변수에 다른 값을 다시 대입하는 것**만 막습니다. const로 선언한 배열에 `push`로 원소를 추가하는 것은 가능합니다.
{: .prompt-info }

![const PI에 다시 대입하면 TypeError이지만 const ca = [1]에 push(2)로 원소를 추가하는 것은 되는 차이](/assets/img/posts/2026-12-12-oa-47-const-array.svg){: width="640" height="200" }

## 3.2 변수명 규칙

| 규칙 | 옳은 예 | 틀린 예 |
|---|---|---|
| **영문자나 `_`로 시작**(`$`도 가능), 숫자로 시작 불가 | `_count`, `total1`, `$el` | `1st` |
| 한글 이름은 쓰지 않음 | `score` | `점수` |
| **대소문자 구별** | `Name`과 `name`은 다른 변수 | — |
| **공백·쉼표·물음표(?)·따옴표(" ")** 사용 불가 | `my_name` | `my name`, `a,b`, `ok?` |
| **예약어** 사용 불가 | `className` | `var`, `if`, `function`, `return`, `typeof` |

> 실제 최신 브라우저는 유니코드 문자를 변수명으로 허용해 한글 변수도 실행되지만, 변수명 규칙 문제에서는 "**영문자·`_`로 시작, 한글·공백·특수 문자·예약어 불가, 대소문자 구별**"을 기준으로 판단합니다.
{: .prompt-tip }

## 3.3 자료형과 typeof

**typeof** 연산자는 값의 자료형을 **문자열로** 돌려줍니다.

| 자료형 | 예 | `typeof` 결과 |
|---|---|---|
| 숫자(number) — 정수와 실수 구분 없음 | `10`, `3.14`, `NaN` | `"number"` |
| 문자열(string) | `"hi"`, `'hi'` | `"string"` |
| 논리(boolean) | `true`, `false`(소문자) | `"boolean"` |
| undefined — 값을 넣지 않은 변수 | `let u;` | `"undefined"` |
| null — "비어 있음"을 일부러 넣은 값 | `null` | **`"object"`** |
| 객체(object) | `{a: 1}` | `"object"` |
| 배열 | `[1, 2]` | **`"object"`** |
| 함수 | `function () {}` | `"function"` |

```javascript
console.log(typeof 10, typeof 3.14, typeof "hi", typeof true, typeof undefined, typeof null);
console.log(typeof [1, 2], typeof {a: 1}, typeof function () {}, typeof NaN);
```

```text
number number string boolean undefined object
object object function number
```

> 자주 나오는 함정 세 가지입니다. ① **`typeof null`은 `"object"`**(초기 구현의 버그가 그대로 남은 것), ② **배열도 `"object"`**(배열인지는 `Array.isArray()`나 `instanceof Array`로 확인), ③ **NaN(Not a Number)도 `"number"`** 입니다.
{: .prompt-tip }

![10, 3.14, "hi", true, undefined, 함수, null, [1, 2], NaN의 typeof 결과와 함정인 null·배열("object"), NaN("number")](/assets/img/posts/2026-12-12-oa-47-typeof-traps.svg){: width="680" height="262" }

## 3.4 연산자와 우선순위

자바스크립트의 연산자는 C·Java와 거의 같습니다(`++`, `--`, `%`, `&&`, `||`, 복합 대입 등). 다른 점은 `/`가 **실수 나눗셈**(`7 / 2` = 3.5), 거듭제곱 `**`, 일치 연산자 `===`가 있다는 것입니다.

**연산자 우선순위**(위가 먼저)는 다음과 같습니다.

| 순위 | 연산자 | 종류 |
|---|---|---|
| 1 | `( )`, `[ ]`, `.` | 최우선(괄호, 배열·속성 접근) |
| 2 | `++`, `--`, `!`, `typeof`, 단항 `-` | 증감·단항 연산자 |
| 3 | `**` | 거듭제곱 |
| 4 | `*`, `/`, `%` | 산술(곱셈 계열) |
| 5 | `+`, `-` | 산술(덧셈 계열) |
| 6 | `<<`, `>>`, `>>>` | 시프트 |
| 7 | `<`, `>`, `<=`, `>=`, `instanceof`, `in` | 비교(대소) |
| 8 | `==`, `!=`, `===`, `!==` | 비교(같음) |
| 9 | `&` → `^` → <code>&#124;</code> | 비트 |
| 10 | `&&` → <code>&#124;&#124;</code> | 논리 |
| 11 | `? :` | 조건(삼항) |
| 12 | `=`, `+=`, `-=`, `*=` 등 | 대입 |

> 큰 순서만 외우면 됩니다. **괄호 → 증감(단항) → 산술 → 시프트 → 비교 → 비트 → 논리 → 대입**입니다. 산술 안에서는 `*`, `/`, `%`가 `+`, `-`보다 먼저입니다.
{: .prompt-tip }

증감 연산자는 **앞에 붙으면 먼저 증가**, **뒤에 붙으면 값을 쓴 뒤 증가**합니다.

```javascript
let x = 5;
let y = x++;
console.log(x, y);
let z = ++x;
console.log(x, z);
```

```text
6 5
7 7
```

| 줄 | 동작 | x | 결과 |
|---|---|---|---|
| `y = x++` | y에 5를 넣은 **뒤** x 증가 | 6 | y = 5 |
| `z = ++x` | x를 **먼저** 7로 증가한 뒤 z에 넣음 | 7 | z = 7 |

![y = x++는 y에 5를 넣은 뒤 x를 6으로, z = ++x는 x를 7로 올린 뒤 z에 넣는 순서](/assets/img/posts/2026-12-12-oa-47-incdec.svg){: width="640" height="210" }

## 3.5 `==`와 `===`, 문자열과 `+`

| 연산자 | 이름 | 비교 방법 |
|---|---|---|
| `==` / `!=` | 동등 연산자 | 자료형이 다르면 **자동으로 형 변환한 뒤** 값 비교 |
| `===` / `!==` | **일치(엄격 비교)** 연산자 | **값과 자료형이 모두** 같아야 true |

![5 == "5"는 "5"를 숫자로 바꿔 true, 5 === "5"는 number와 string이 달라 false가 되는 비교](/assets/img/posts/2026-12-12-oa-47-eq-strict.svg){: width="660" height="250" }

```javascript
console.log(5 == "5", 5 === "5", 0 == false, 0 === false, null == undefined, null === undefined, NaN == NaN);
console.log("5" + 3, "5" - 3, "5" * "2", 5 + 3 + "1", "1" + 5 + 3, "a" * 2);
```

```text
true false true false true false false
53 2 10 81 153 NaN
```

| 식 | 결과 | 이유 |
|---|---|---|
| `5 == "5"` | true | "5"를 숫자 5로 바꿔 비교 |
| `5 === "5"` | false | number와 string, 자료형이 다름 |
| `NaN == NaN` | false | NaN은 자기 자신과도 같지 않음 |
| `"5" + 3` | `"53"` | `+`는 한쪽이 문자열이면 **문자열 연결** |
| `"5" - 3` | `2` | `-`, `*`, `/`는 문자열을 **숫자로 바꿔** 계산 |
| `5 + 3 + "1"` | `"81"` | 왼쪽부터: 5 + 3 = 8(숫자), 8 + "1" = "81" |
| `"1" + 5 + 3` | `"153"` | "1" + 5 = "15"(문자열), "15" + 3 = "153" |
| `"a" * 2` | NaN | 숫자로 바꿀 수 없음 |

> `+`는 **왼쪽부터 차례로** 계산하므로, 문자열이 처음 나타나는 순간부터 뒤는 모두 문자열 연결이 됩니다. `1 + 2 + "3"`은 `"33"`, `"1" + 2 + 3`은 `"123"`입니다.
{: .prompt-tip }

![5 + 3 + "1"은 8 + "1"로 "81", "1" + 5 + 3은 "15" + 3으로 "153"이 되는 왼쪽부터의 계산](/assets/img/posts/2026-12-12-oa-47-plus-order.svg){: width="660" height="200" }

**자료형 변환 함수**

| 함수 | 하는 일 | 예 |
|---|---|---|
| `Number()` | 문자열 등을 **숫자로** | `Number("42")` → 42, `Number("4a")` → NaN, `Number("")` → 0 |
| `String()` | 값을 **문자열로** | `String(123)` → "123" |
| `Boolean()` | 값을 **논리값으로** | `Boolean(0)`, `Boolean("")` → false, `Boolean("0")`, `Boolean([])` → true |
| `parseInt()` / `parseFloat()` | 앞에서부터 읽을 수 있는 데까지 숫자로 | `parseInt("42px")` → 42, `parseFloat("3.5kg")` → 3.5 |


# 4. 제어문과 함수

## 4.1 제어문

| 제어문 | 동작 |
|---|---|
| `if ~ else` | 조건에 따라 분기 |
| `switch ~ case` | 입력된 값에 따라 해당 case로 분기 |
| `while` | 조건이 참인 동안 반복(처음부터 거짓이면 한 번도 실행 안 함) |
| <code style="color:#e03131">for</code> | <b style="color:#e03131">초기값부터 조건이 맞는 동안 증감하며 반복</b> |
| `do ~ while` | 실행문을 **먼저 한 번 실행한 다음** 조건을 검사하고, 조건이 참이면 계속 반복 |

```javascript
let i = 10;
do { i++; } while (i < 5);
console.log(i);
let j = 10;
while (j < 5) { j++; }
console.log(j);
```

```text
11
10
```

조건 `< 5`는 처음부터 거짓이지만, do-while은 본문을 **최소 한 번** 실행해 i가 11이 되고, while은 한 번도 실행하지 않아 j는 10 그대로입니다.

> **while은 "검사 후 실행"(0번 이상), do-while은 "실행 후 검사"(최소 1번)** 입니다. do-while 끝의 `while (조건);`에는 세미콜론이 붙습니다.
{: .prompt-tip }

![while(j < 5)는 조건부터 검사해 본문을 0번 실행하고 j = 10, do-while은 본문을 먼저 실행해 i = 11이 되는 순서도 비교](/assets/img/posts/2026-12-12-oa-47-do-while.svg){: width="660" height="260" }

기출은 for 안에 `if (i % 2 == 0)`이나 `if (i % 7 == 0)` 같은 나머지 조건을 넣고 변수 값을 누적해 결과를 묻습니다. 반복마다 **i, 조건의 참·거짓, 바뀐 변수**를 한 줄씩 표로 적으면 틀리지 않습니다. 곱셈으로 누적하는 변수는 1에서 시작한다는 점도 확인합니다.

![var a = 2, let b = 1에서 i = 1~4 동안 홀수 i는 a에 더하고 짝수 i는 b에 곱해 a = 6, b = 8, a + b = 14가 되는 실행 추적 표](/assets/img/posts/2026-12-12-oa-47-x-js-loop-trace.svg){: width="680" height="461" }

**switch와 break** — case에 `break`가 없으면 그 아래 case들도 **이어서 실행**됩니다(fall-through).

```javascript
function grade(n) {
  let r = "";
  switch (n) {
    case 1: r += "A";
    case 2: r += "B"; break;
    case 3: r += "C";
    default: r += "D";
  }
  return r;
}
console.log(grade(1), grade(2), grade(3), grade(9));
```

```text
AB B CD D
```

| 호출 | 실행되는 case | 결과 |
|---|---|---|
| `grade(1)` | case 1(break 없음) → case 2 → break | `AB` |
| `grade(3)` | case 3(break 없음) → default | `CD` |
| `grade(9)` | 맞는 case 없음 → default | `D` |

![grade(1)은 case 1부터 break까지 AB, grade(3)은 case 3과 default로 CD, grade(9)는 default만 실행해 D가 되는 경로](/assets/img/posts/2026-12-12-oa-47-switch-js.svg){: width="660" height="236" }

**for 문과 break·continue**

```javascript
let sum = 0;
for (let k = 1; k <= 10; k++) {
  if (k % 2 === 0) continue;
  sum += k;
}
console.log(sum);
```

```text
25
```

짝수는 continue로 건너뛰므로 1 + 3 + 5 + 7 + 9 = **25**입니다.

**for...in과 for...of** — 배열·객체를 도는 두 가지 for 문은 꺼내는 것이 다릅니다.

| 형태 | 꺼내는 것 | `["x", "y", "z"]`에 쓰면 |
|---|---|---|
| `for (const i in 배열)` | **인덱스(키)**, 문자열 | "0", "1", "2" |
| `for (const v of 배열)` | **값** | "x", "y", "z" |
| `for (const k in 객체)` | 객체의 속성 이름(키) | — |

![배열 ["x", "y", "z"]에서 for...in은 인덱스 "0", "1", "2"를, for...of는 값 "x", "y", "z"를 꺼내는 비교](/assets/img/posts/2026-12-12-oa-47-for-in-of.svg){: width="600" height="196" }

## 4.2 함수

| 방법 | 형태 |
|---|---|
| 함수 선언 | `function add(a, b) { return a + b; }` |
| 함수 표현식 | `const mul = function (a, b) { return a * b; };` |
| 화살표 함수(ES6) | `const sq = x => x * x;` / `const sum = (a, b) => { return a + b; };` |
| 기본값 매개변수 | `function add(a, b = 10) { return a + b; }` |

```javascript
function add(a, b = 10) { return a + b; }
console.log(add(1), add(1, 2));
const sq = x => x * x;
console.log(sq(5));
function noRet() {}
console.log(noRet());
function f(a, b) { return a + b; }
console.log(f(1), f(1, 2, 3));
```

```text
11 3
25
undefined
NaN 3
```

| 결과 | 이유 |
|---|---|
| `add(1)` → 11 | b를 생략해 기본값 10 사용 |
| `noRet()` → undefined | return이 없는 함수는 **undefined**를 돌려줌(Python은 None) |
| `f(1)` → NaN | 넘기지 않은 b는 undefined, 1 + undefined = NaN |
| `f(1, 2, 3)` → 3 | 남는 인수(3)는 무시됨 |

![add(1)은 b가 기본값 10이라 11, f(1)은 b가 undefined라 NaN, f(1, 2, 3)은 남는 3을 무시해 3이 되는 인수 대응](/assets/img/posts/2026-12-12-oa-47-js-args.svg){: width="660" height="236" }


# 5. 객체와 배열

## 5.1 객체 관련 연산자와 자료형 변환

**객체(Object)** 는 `{이름: 값}` 쌍을 모은 자료형입니다(Python의 딕셔너리와 비슷). 속성은 `객체.이름` 또는 `객체["이름"]`으로 꺼냅니다.

| 구분 | 연산자·함수 | 하는 일 |
|---|---|---|
| 자료형 확인 | `typeof` | 값의 **자료형을 문자열로** 반환(3.3절) |
| 인스턴스 확인 | `instanceof` | 객체가 **특정 생성자(클래스)로 만들어진 인스턴스인지** 확인 |
| 삭제 | `delete` | 객체의 **속성을 삭제** |
| 전개 | `...` | 배열이나 객체의 원소(나머지 요소)를 **펼쳐 나열** |
| 객체 | `.` | 속성 접근(`obj.name`) |
| 객체 | `[ ]` | 속성 접근 — 배열 표기법(`obj["age"]`) |
| 객체 | `{ }` | **객체 리터럴**(객체를 바로 만듦) |
| 객체 | `in` | 객체에 그 **속성이 있는지** 확인 |
| 객체 | `Object.assign()` | 객체 **병합 및 복사** |
| 객체 | `Object.keys()` / `Object.values()` / `Object.entries()` | 키 배열 / 값 배열 / [키, 값] 쌍 배열 반환 |
| 객체 | `new` | 생성자로 **새 객체 생성** |
| 자료형 변환 | `Number()`, `String()`, `Boolean()` | 숫자 / 문자열 / 논리값으로 변환(3.5절) |

```javascript
class Car { constructor(n) { this.name = n; } }
const c = new Car("k5");
console.log(c instanceof Car, [] instanceof Array, "s" instanceof String);
const obj = {name: "Kim", age: 20};
console.log(obj.name, obj["age"], "name" in obj, "phone" in obj);
delete obj.age;
console.log(obj, "age" in obj);
console.log(Object.keys({a: 1, b: 2}), Object.values({a: 1, b: 2}), Object.entries({a: 1, b: 2}));
console.log(Object.assign({}, {a: 1}, {b: 2, a: 3}));
const arr2 = [...[1, 2], 3];
console.log(arr2, Math.max(...[4, 9, 2]));
```

```text
true true false
Kim 20 true false
{ name: 'Kim' } false
[ 'a', 'b' ] [ 1, 2 ] [ [ 'a', 1 ], [ 'b', 2 ] ]
{ a: 3, b: 2 }
[ 1, 2, 3 ] 9
```

| 구분 | typeof | instanceof |
|---|---|---|
| 형태 | `typeof 값` | `객체 instanceof 생성자` |
| 결과 | 자료형 이름 **문자열**(`"number"` 등) | **true / false** |
| 용도 | 원시값의 자료형 확인 | 어떤 **생성자의 인스턴스**인지 확인 |
| 한계 | 배열·null도 `"object"` | 원시값(`"s"`)에는 false |

`Object.assign()`은 뒤의 객체 속성이 앞을 덮어쓰므로 `a`는 3이 됩니다. `...`(전개 연산자)는 배열 `[1, 2]`를 1, 2로 펼쳐서 새 배열에 넣거나 함수의 인수로 넘깁니다.

![obj에서 delete obj.age로 age가 사라져 "age" in obj가 false가 되고, Object.assign이 {a: 1}과 {b: 2, a: 3}을 합쳐 {a: 3, b: 2}를 만드는 모습](/assets/img/posts/2026-12-12-oa-47-object-ops.svg){: width="660" height="250" }

## 5.2 배열의 속성

```javascript
const numbers = [1, 2, 3, 4, 5];
console.log(numbers.length);
console.log(numbers.constructor === Array, String(numbers.constructor));
for (const number of numbers) console.log(number);
console.log(numbers.toString());
console.log([1234567, 0.5].toLocaleString("en-US"));
```

```text
5
true function Array() { [native code] }
1
2
3
4
5
1,2,3,4,5
1,234,567,0.5
```

| 속성·메서드 | 설명 |
|---|---|
| <code style="color:#e03131">length</code> | 배열에 저장된 <b style="color:#e03131">원소의 개수</b>. `numbers.length` → 5 |
| `prototype` | 모든 배열이 함께 쓰는 **기본 메서드(push, pop 등)를 정의해 둔 곳**. `Array.prototype`으로 접근하며, 각 배열은 여기 정의된 메서드를 물려받아 씀 |
| `constructor` | 그 배열을 만든 **생성자 함수(Array)** 를 참조 |
| `Symbol.iterator` | 배열을 **반복 가능한(iterable) 객체**로 만드는 메서드. 덕분에 `for...of`로 원소를 하나씩 꺼낼 수 있음 |
| `toString()` | 배열을 **쉼표로 이은 문자열**로 반환 → `"1,2,3,4,5"` |
| `toLocaleString()` | 각 원소를 **지역(로케일) 형식**에 맞춘 문자열로 바꿔 쉼표로 이음(예: 큰 수에 천 단위 쉼표) |

> `prototype`은 개별 배열이 아니라 생성자 **Array**에 붙어 있는 속성입니다. `numbers.prototype`은 undefined이고, `Array.prototype`이 맞는 표기입니다.
{: .prompt-info }

## 5.3 배열의 메서드

| 메서드 | 하는 일 | 반환값 | 원본 변경 |
|---|---|---|---|
| `push(x)` | 배열 **맨 끝에** 원소 추가 | 새 길이 | O |
| <code style="color:#e03131">pop()</code> | <b style="color:#e03131">맨 끝</b> 원소를 삭제하고 반환. 길이 1 감소 | 삭제한 원소 | O |
| `shift()` | **맨 앞** 원소를 삭제하고 반환. 길이 1 감소 | 삭제한 원소 | O |
| `unshift(x)` | 배열 **맨 앞에** 원소 추가 | 새 길이 | O |
| <code style="color:#e03131">slice(시작, 끝)</code> | 지정 범위(끝 - 1까지)를 <b style="color:#e03131">새 배열로</b> 반환 | 새 배열 | **X**(원본 그대로) |
| <code style="color:#e03131">splice(시작, 개수, 넣을값…)</code> | 지정 범위를 <b style="color:#e03131">삭제하고</b> 새 데이터를 <b style="color:#e03131">삽입</b> | 삭제된 원소 배열 | O |
| `concat(배열…)` | 여러 배열을 이어 **새 배열**로 반환 | 새 배열 | X |
| <code style="color:#e03131">join(구분자)</code> | 원소들을 구분자로 이어 <b style="color:#e03131">하나의 문자열</b>로 | 문자열 | X |
| `sort(비교함수)` | 원소들을 정렬(**정렬 기준을 직접 지정** 가능) | 정렬된 원본 | O |
| `reverse()` | 원소 순서를 **거꾸로** | 뒤집힌 원본 | O |
| `indexOf(x)` / `includes(x)` | x의 위치(없으면 -1) / 포함 여부 | 숫자 / 논리값 | X |

```javascript
let A = [1, 2, 3];
console.log(A.push(4, 5), A);
console.log(A.pop(), A);
console.log(A.shift(), A);
console.log(A.unshift(0), A);
```

```text
5 [ 1, 2, 3, 4, 5 ]
5 [ 1, 2, 3, 4 ]
1 [ 2, 3, 4 ]
4 [ 0, 2, 3, 4 ]
```

> **push/pop은 뒤쪽, shift/unshift는 앞쪽**입니다. 넣는 것은 push·unshift(새 길이 반환), 빼는 것은 pop·shift(뺀 원소 반환)입니다. "un"이 붙은 unshift가 앞에 **넣는** 쪽입니다.
{: .prompt-tip }

![A = [1, 2, 3]에 push(4, 5), pop(), shift(), unshift(0)을 차례로 적용할 때 배열과 반환값의 변화](/assets/img/posts/2026-12-12-oa-47-push-pop-shift.svg){: width="660" height="284" }

**slice와 splice** — 이름이 비슷하지만 원본을 바꾸는지가 다릅니다.

```javascript
let B = [10, 20, 30, 40, 50];
console.log(B.slice(1, 3), B.slice(-2), B);
let C = [10, 20, 30, 40, 50];
console.log(C.splice(1, 2), C);
let D = [10, 20, 30];
console.log(D.splice(1, 0, 15, 17), D);
let E = [10, 20, 30];
console.log(E.splice(1, 1, 99), E);
```

```text
[ 20, 30 ] [ 40, 50 ] [ 10, 20, 30, 40, 50 ]
[ 20, 30 ] [ 10, 40, 50 ]
[] [ 10, 15, 17, 20, 30 ]
[ 20 ] [ 10, 99, 30 ]
```

| 호출 | 의미 | 반환 | 배열 |
|---|---|---|---|
| `B.slice(1, 3)` | 1~2번을 복사 | `[20, 30]` | B는 **그대로** |
| `C.splice(1, 2)` | 1번부터 **2개 삭제** | `[20, 30]` | `[10, 40, 50]` |
| `D.splice(1, 0, 15, 17)` | 1번 자리에 0개 삭제하고 15, 17 **삽입** | `[]` | `[10, 15, 17, 20, 30]`(길이 증가) |
| `E.splice(1, 1, 99)` | 1번 1개를 99로 **교체** | `[20]` | `[10, 99, 30]` |

> splice의 두 번째 값은 끝 인덱스가 아니라 **삭제할 개수**입니다. slice의 두 번째 값은 끝 인덱스(포함 안 함)입니다.
{: .prompt-tip }

![B.slice(1, 3)은 복사만 하고, C.splice(1, 2)는 2개 삭제, D.splice(1, 0, 15, 17)은 삽입, E.splice(1, 1, 99)는 교체하는 비교](/assets/img/posts/2026-12-12-oa-47-slice-splice.svg){: width="680" height="290" }

**sort와 reverse**

```javascript
let F = [10, 9, 1, 25, 100];
console.log(F.sort());
console.log([10, 9, 1, 25, 100].sort((p, q) => p - q));
console.log([10, 9, 1, 25, 100].sort((p, q) => q - p));
console.log([1, 2, 3].reverse(), ["b", "c", "a"].sort().reverse());
console.log([1, 2].concat([3], 4), [1, 2, 3].join("-"), [1, 2, 3].join());
```

```text
[ 1, 10, 100, 25, 9 ]
[ 1, 9, 10, 25, 100 ]
[ 100, 25, 10, 9, 1 ]
[ 3, 2, 1 ] [ 'c', 'b', 'a' ]
[ 1, 2, 3, 4 ] 1-2-3 1,2,3
```

| 구분 | `sort()` | `reverse()` |
|---|---|---|
| 동작 | 기준에 따라 **정렬** | 현재 순서를 단순히 **뒤집음** |
| 기준 지정 | 비교 함수로 **직접 지정** 가능 | 없음 |
| 기본 동작 | 원소를 **문자열로 바꿔 사전 순** 정렬 | — |
| 원본 | 변경 | 변경 |

> 비교 함수 없이 `sort()`를 쓰면 숫자도 문자열로 비교해서 `[10, 9, 1, 25, 100]`이 `[1, 10, 100, 25, 9]`가 됩니다. 숫자 오름차순은 `sort((a, b) => a - b)`, 내림차순은 `sort((a, b) => b - a)`입니다. reverse()는 정렬이 아니라 **순서 뒤집기**라서, 내림차순 정렬을 하려면 `sort()` 뒤에 `reverse()`를 붙입니다.
{: .prompt-tip }

![[10, 9, 1, 25, 100].sort()는 문자열 사전 순으로 [1, 10, 100, 25, 9]가 되고 sort((a, b) => a - b)는 숫자 순 [1, 9, 10, 25, 100]이 되는 비교](/assets/img/posts/2026-12-12-oa-47-sort-string.svg){: width="660" height="236" }

**[참고] 자주 쓰는 문자열 속성·메서드** — `s = "Hello World"`일 때 `s.length` → 11, `s.charAt(1)`·`s[1]` → "e", `s.indexOf("o")` → 4, `s.toUpperCase()` → "HELLO WORLD", `s.substring(0, 5)` → "Hello", `s.slice(-5)` → "World", `s.split(" ")` → ["Hello", "World"], `s.replace("World", "JS")` → "Hello JS", `"  hi  ".trim()` → "hi"입니다.


# 6. DOM·출력 메서드·이벤트

## 6.1 DOM과 자바스크립트의 관계

**문서 객체 모델(DOM, Document Object Model)** 은 HTML이나 XML 문서에 접근하기 위한 **인터페이스**입니다. 문서 안의 모든 요소(태그)를 **객체로 정의**하고, 각 요소에 접근하는 방법을 제공합니다. 브라우저는 파싱 단계(1.3절)에서 HTML을 다음과 같은 **트리 구조**로 만듭니다.

```text
document
 └─ html
     ├─ head
     │   └─ title
     └─ body
         ├─ h1
         ├─ p (id="exam")
         └─ button
```

자바스크립트는 이 트리에서 요소를 찾아 **내용·스타일·속성을 바꾸고, 요소를 추가·삭제**합니다. 이렇게 DOM을 이용해 웹 페이지의 요소를 제어하고 다양한 **인터랙티브(대화형) 기능**을 구현하는 언어가 자바스크립트입니다.

![HTML 문서의 DOM 트리와 getElementById("exam").innerHTML로 p 요소의 내용을 바꾸는 모습](/assets/img/posts/2026-12-12-oa-47-dom-tree.svg){: width="660" height="330" }

| 요소 찾기 | 결과 |
|---|---|
| `document.getElementById("id")` | id가 일치하는 요소 **하나** |
| `document.getElementsByClassName("cls")` | class가 일치하는 요소 **여러 개** |
| `document.getElementsByTagName("p")` | 태그 이름이 일치하는 요소 여러 개 |
| `document.querySelector("#id")` / `querySelectorAll(".cls")` | CSS 선택자로 찾은 첫 요소 / 모든 요소 |

| 내용 바꾸기 | 차이 |
|---|---|
| `요소.innerHTML = "..."` | 요소 안의 **HTML**을 바꿈(태그도 해석됨) |
| `요소.innerText` / `요소.textContent` | 요소 안의 **글자**만 바꿈(태그를 해석하지 않음) |
| `입력요소.value` | `<input>` 같은 입력 칸의 **값** |

> 요소의 내용을 바꾸는 바른 문장은 **`document.getElementById("exam").innerHTML = "After";`** 입니다. `getElementById`는 철자·대소문자(`Id`의 I는 대문자, d는 소문자)까지 정확해야 하며, 앞에 반드시 `document.`이 붙습니다. `getId()`, `getElementBy()`, `.HTML` 같은 표기는 없습니다.
{: .prompt-tip }

## 6.2 출력 메서드의 작동 방식

| 메서드 | 작동 방식 |
|---|---|
| `console.log()` | 브라우저 **개발자 도구의 콘솔**에 메시지를 출력. 웹 페이지 로딩 과정에 영향을 주지 않음. **디버깅·로그 확인**용 |
| `document.write()` | 웹 페이지의 **현재 위치에 HTML 코드를 직접 삽입**. 가장 빠르게 데이터를 출력하지만, **페이지 로딩 초기 단계에서만** 써야 함. 로딩이 끝난 뒤 호출하면 **기존 HTML을 모두 덮어써** 주의해야 함 |
| `window.alert()` | 사용자에게 **알림 창**을 띄움. 로딩 과정에 영향을 주지 않음. 사용자 상호 작용이 필요할 때 사용(`window.`은 생략 가능) |
| `document.getElementById()` | **ID 속성**에 해당하는 요소를 선택. 로딩 과정에 영향을 주지 않으며, **DOM 트리가 완전히 구축된 후에** 사용해야 함. 요소를 선택하고 조작하는 데 씀 |

> 네 가지를 **어디에 나타나는가**로 구별하면 쉽습니다. console.log는 **개발자 콘솔**, document.write는 **문서 본문**, alert는 **팝업 창**, getElementById는 출력이 아니라 **요소 선택**(innerHTML과 함께 써서 특정 요소의 내용을 바꿈)입니다.
{: .prompt-tip }

![document.write()는 문서 본문, getElementById()는 요소 선택, alert()는 알림 창, console.log()는 개발자 도구 콘솔에 나타나는 위치](/assets/img/posts/2026-12-12-oa-47-output-methods.svg){: width="680" height="270" }

## 6.3 이벤트

**이벤트(Event)** 는 클릭, 키 입력, 페이지 로드처럼 웹 페이지에서 일어나는 일입니다. 이벤트가 일어났을 때 실행할 함수를 **이벤트 핸들러**라고 합니다.

| 이벤트 속성 | 발생 시점 |
|---|---|
| `onclick` / `ondblclick` | 요소를 클릭 / 더블클릭할 때 |
| `onmouseover` / `onmouseout` | 마우스가 요소 위로 올라갈 때 / 벗어날 때 |
| `onkeydown` / `onkeyup` | 키를 누를 때 / 뗄 때 |
| `onchange` | 입력 칸·선택 상자의 값이 바뀌었을 때 |
| `onfocus` / `onblur` | 입력 칸에 커서가 들어올 때 / 나갈 때 |
| `onsubmit` | 폼을 제출할 때 |
| `onload` | 페이지(또는 이미지)가 다 읽혔을 때 |

이벤트 핸들러는 두 가지 방법으로 연결합니다.

```html
<button id="btn" onclick="alert('Hi')">Click</button>
<script>
document.getElementById("btn").addEventListener("click", function () {
  console.log("clicked");
});
</script>
```

첫째 줄은 HTML 태그의 **이벤트 속성**에 직접 쓰는 방법이고, `<script>` 안은 **addEventListener**로 연결하는 방법입니다. 버튼을 누르면 알림 창이 뜨고 콘솔에 `clicked`가 출력됩니다. addEventListener에는 이벤트 이름을 `on` 없이(`"click"`) 씁니다.

![버튼 클릭 이벤트를 onclick 속성으로 연결하는 방법과 addEventListener("click", 함수)로 연결하는 방법](/assets/img/posts/2026-12-12-oa-47-event-handler.svg){: width="660" height="236" }


# 7. 기출 유형 분석

기출 20회분(1,200문항) 가운데 이 강의 범위에서 **6문항**이 나왔습니다. 가장 많이 나온 것은 **for 문 안의 if 누적 계산(2문항)** 입니다.

| 출제 주제 | 문항 수 | 주로 묻는 방식 | 핵심 포인트 |
|---|---|---|---|
| for 문 안의 if 누적 계산 | 2 | 코드 | 1~19 중 7의 배수 합은 **7 + 14 = 21**, 반복마다 i와 변수 값을 표로 추적 |
| 배열 push() | 1 | 명령어 | 배열 **맨 끝에 추가**는 push(), 맨 끝 삭제는 pop() |
| 화살표 함수 | 1 | 코드 | `(x, y) => { return x + y; }`는 일반 함수와 같이 **return 값**을 돌려줌 |
| HTML 특수 문자 | 1 | 정의 | 줄바꿈 없는 공백은 **&amp;nbsp;**, `&lt;`·`&gt;`는 부등호, `&copy;`는 © |
| HTML5 의미 요소 | 1 | 구분 | 페이지·섹션의 시작 부분은 **header 요소**(문서 정보용 head와 구별) |

> **기출에서 자주 걸리는 함정**
> - `i < 20`은 20을 포함하지 않습니다. 끝 조건이 `<`인지 `<=`인지 먼저 봅니다.
> - push·pop·shift·unshift를 섞어 냅니다. **push/pop은 맨 끝**, **unshift/shift는 맨 앞**입니다.
> - 기출 보기에 "head 요소"가 머리글 구역의 답처럼 나온 적이 있지만, HTML5 의미 요소의 정확한 이름은 **header**입니다. head는 화면에 보이지 않는 문서 정보 영역입니다.
{: .prompt-warning }

# 8. 확인 문제

> **1.** 문서 객체 모델(DOM)을 이용하여 웹 페이지 안의 요소를 제어하고, 다양한 대화형(인터랙티브) 기능을 구현하는 클라이언트 측 스크립트 언어는? (단답형)
{: .prompt-tip }

**정답과 해설:** **자바스크립트(JavaScript)** 브라우저가 만든 DOM 트리에서 요소를 찾아 내용·스타일을 바꾸고 이벤트를 처리한다(6.1절).

> **2.** HTML 문서에서 외부 자바스크립트 파일 `app.js`를 연결하는 올바른 방법은?  
>    ① `<javascript src="app.js"></javascript>`  
>    ② `<script src="app.js"></script>`  
>    ③ `<script href="app.js"></script>`  
>    ④ `<scripting file="app.js"></scripting>`
{: .prompt-tip }

**정답과 해설:** **②** 자바스크립트는 `<script>` 태그로 넣고, 외부 파일은 `src` 속성으로 연결한다. `<javascript>`, `<scripting>` 태그는 없고, `href`는 CSS 연결에 쓰는 속성이다(2절).

> **3.** id가 `demo`인 HTML 요소의 내용을 "Hi"로 바꾸는 자바스크립트 문장으로 옳은 것은?  
>    ① `getId("demo").innerText = "Hi";`  
>    ② `document.getElementBy("demo").value = "Hi";`  
>    ③ `document.getElementById("demo").innerHTML = "Hi";`  
>    ④ `getElementId("demo").HTML = "Hi";`
{: .prompt-tip }

**정답과 해설:** **③** `document.getElementById()`로 요소를 찾고 `innerHTML`에 대입한다. 나머지는 존재하지 않는 메서드나 속성이다(6.1절).

> **4.** 자바스크립트 변수의 특징으로 가장 옳은 것은?  
>    ① 모든 변수는 반드시 자료형을 지정하여 선언해야 한다.  
>    ② 변수를 선언할 때 자료형을 지정하지 않아도 된다.  
>    ③ 변수는 사용하기 전에 반드시 초기화해야 한다.  
>    ④ 변수 선언에는 let만 사용할 수 있다.
{: .prompt-tip }

**정답과 해설:** **②** 자바스크립트는 값을 보고 자료형을 자동으로 판단하므로 자료형을 쓰지 않는다. 초기화하지 않은 변수는 undefined가 되고, var·let·const 모두 쓸 수 있으며 선언 없이 대입해도 된다(3.1절).

> **5.** while 문과 do~while 문의 차이로 옳은 것은?  
>    ① while 문은 본문을 먼저 실행한 뒤 조건을 검사한다.  
>    ② do~while 문은 조건이 처음부터 거짓이어도 본문을 최소 한 번 실행한다.  
>    ③ do~while 문은 조건이 참일 때만 본문을 실행하므로 한 번도 실행되지 않을 수 있다.  
>    ④ while 문은 반복 횟수를 미리 지정해야만 실행된다.
{: .prompt-tip }

**정답과 해설:** **②** do~while은 실행 후 검사이므로 최소 한 번 실행되고, while은 검사 후 실행이므로 조건이 처음부터 거짓이면 한 번도 실행되지 않는다(4.1절).

> **6.** typeof와 instanceof에 대한 설명으로 옳은 것은?  
>    ① typeof는 생성자 일치 여부를 true/false로 돌려준다.  
>    ② typeof는 값의 자료형을 문자열로 돌려주고, instanceof는 객체가 특정 생성자의 인스턴스인지 검사한다.  
>    ③ 두 연산자는 같은 기능을 한다.  
>    ④ instanceof는 원시값만, typeof는 객체만 판별할 수 있다.
{: .prompt-tip }

**정답과 해설:** **②** typeof는 `"number"`, `"string"` 같은 자료형 이름 문자열을, instanceof는 true/false를 돌려준다(5.1절).

> **7.** 다음 자바스크립트 코드의 실행 결과는?
>
>    ```javascript
>    console.log(typeof null, typeof [], typeof undefined);
>    ```
>
>    ① `null array undefined`  
>    ② `object object undefined`  
>    ③ `null object undefined`  
>    ④ `object array object`
{: .prompt-tip }

**정답과 해설:** **②** typeof null은 역사적 이유로 `"object"`, 배열도 객체라서 `"object"`, 값이 없는 undefined는 `"undefined"`이다(3.3절).

> **8.** 다음 자바스크립트 코드의 실행 결과는?
>
>    ```javascript
>    console.log(5 == "5", 5 === "5", "5" + 3, "5" - 3);
>    ```
>
>    ① `true true 8 2`  
>    ② `true false 53 2`  
>    ③ `false false 53 53`  
>    ④ `true false 8 2`
{: .prompt-tip }

**정답과 해설:** **②** `==`는 형 변환 후 비교라 true, `===`는 자료형까지 비교라 false이다. `+`는 문자열이 있으면 연결("53"), `-`는 숫자로 바꿔 계산(2)한다(3.5절).

> **9.** 다음 자바스크립트 코드의 실행 결과는?
>
>    ```javascript
>    const a = [3, 6, 9, 12];
>    a.push(15);
>    a.pop();
>    a.push(18, 21);
>    console.log(a.length);
>    ```
>
>    ① 4  
>    ② 5  
>    ③ 6  
>    ④ 7
{: .prompt-tip }

**정답과 해설:** **③** 길이는 4 → push(15)로 5 → pop()으로 4 → push(18, 21)로 6이 된다. const 배열도 원소 추가·삭제는 가능하다(5.3절, 3.1절).

> **10.** 배열의 **맨 앞** 원소를 제거하고 그 값을 반환하는 메서드는?  
>     ① `pop()`  
>     ② `unshift()`  
>     ③ `shift()`  
>     ④ `slice()`
{: .prompt-tip }

**정답과 해설:** **③** shift()는 맨 앞 원소를 꺼내 반환한다. pop()은 맨 끝 원소를 꺼내고, unshift()는 맨 앞에 원소를 추가하며, slice()는 범위를 복사한 새 배열을 돌려줄 뿐 원본을 바꾸지 않는다(5.3절).

> **11.** 배열 메서드 sort()와 reverse()의 차이로 옳은 것은?  
>     ① sort()는 항상 내림차순, reverse()는 항상 오름차순으로 정렬한다.  
>     ② sort()는 원본을 바꾸지 않고, reverse()는 원본을 바꾼다.  
>     ③ sort()는 정렬 기준을 비교 함수로 지정할 수 있고, reverse()는 순서를 단순히 뒤집는다.  
>     ④ 두 메서드 모두 원본은 그대로 두고 새 배열을 반환한다.
{: .prompt-tip }

**정답과 해설:** **③** sort()는 비교 함수로 기준을 정할 수 있고(없으면 문자열 사전 순), reverse()는 정렬 없이 현재 순서만 뒤집는다. 둘 다 원본 배열을 바꾼다(5.3절).

> **12.** 다음 자바스크립트 코드의 실행 결과는?
>
>     ```javascript
>     let p = [1, 2, 3, 4, 5];
>     let b = p.slice(1, 3);
>     let c = p.splice(1, 2);
>     console.log(b, c, p);
>     ```
>
>     ① `[2, 3] [2, 3] [1, 4, 5]`  
>     ② `[2, 3] [2, 3] [1, 2, 3, 4, 5]`  
>     ③ `[2, 3, 4] [2, 3] [1, 4, 5]`  
>     ④ `[2, 3] [2, 3, 4] [1, 5]`
{: .prompt-tip }

**정답과 해설:** **①** slice(1, 3)은 1~2번을 복사해 `[2, 3]`을 만들고 원본은 그대로 둔다. splice(1, 2)는 1번부터 **2개**를 잘라 내 `[2, 3]`을 반환하고, 원본 p는 `[1, 4, 5]`가 된다(5.3절).

**▶ 2026년 1·2회 기출 변형 문제**

> **13.** (2026-1회 기출 변형) HTML 문서에 자바스크립트를 넣는 방법으로 옳지 **않은** 것은?  
>    ① `<script src="app.js"></script>`처럼 외부 .js 파일을 연결한다.  
>    ② `<js>alert(1)</js>`처럼 js 태그 안에 코드를 쓴다.  
>    ③ `<body>` 끝에 `<script>`와 `</script>`로 감싼 코드를 쓴다.  
>    ④ `<button onclick="show()">`처럼 태그의 이벤트 속성에 쓴다.
{: .prompt-tip }

**정답과 해설:** **②** 자바스크립트를 넣는 태그는 `<script>` 하나뿐이다. 외부 파일 연결(src 속성), 문서 안 직접 작성, 이벤트 속성 작성은 모두 올바른 방법이다(2절).

> **14.** (2026-2회 기출 변형) 다음 코드를 실행한 뒤의 설명으로 옳지 **않은** 것은?
>
> ```javascript
> let arr = [5, 10, 15, 20, 25];
> let x = arr.pop();
> let y = arr.splice(1, 2);
> console.log(x, y, arr.join("-"), arr.length);
> ```
>
>    ① x는 맨 끝에서 삭제된 25이다.  
>    ② y는 1번부터 2개를 잘라 낸 `[10, 15]`이다.  
>    ③ `arr.join("-")`의 결과는 문자열 `"5-20"`이다.  
>    ④ `arr.length`는 4이다.
{: .prompt-tip }

**정답과 해설:** **④** pop()으로 25가 빠져 `[5, 10, 15, 20]`이 되고, splice(1, 2)가 10과 15를 삭제하므로 arr는 `[5, 20]`이다. 따라서 length는 2이다. 실행 결과는 `25 [ 10, 15 ] 5-20 2`이다(5.2절, 5.3절).

**▶ 기출 20회분 변형 문제**

> **15.** 다음 자바스크립트 코드의 실행 결과는?
>
> ```javascript
> var a = 1;
> let b = 2;
> for (let i = 1; i < 6; i++) {
>     if (i % 2 == 0) { a += i; }
>     else { b *= i; }
> }
> console.log(a + b);
> ```
>
>    ① 21  
>    ② 31  
>    ③ 37  
>    ④ 45
{: .prompt-tip }

**정답과 해설:** **③** i = 1, 3, 5(홀수)일 때 b는 2 → 2 → 6 → 30, i = 2, 4(짝수)일 때 a는 1 → 3 → 7이 된다. a + b = 7 + 30 = 37이다(4.1절).

> **16.** 다음 자바스크립트 코드의 실행 결과는?
>
> ```javascript
> let s = 0;
> for (let i = 3; i <= 20; i++) {
>     if (i % 6 == 0) s += i;
> }
> console.log(s);
> ```
>
>    ① 18  
>    ② 30  
>    ③ 36  
>    ④ 54
{: .prompt-tip }

**정답과 해설:** **③** 3부터 20까지 6의 배수는 6, 12, 18이고 합은 36이다. 24는 20을 넘으므로 들어가지 않는다(4.1절).

> **17.** HTML 문서에서 공백을 여러 칸 그대로 보이게 하거나, 줄이 바뀌어도 앞뒤 단어가 떨어지지 않게 할 때 쓰는 특수 문자는?  
>    ① `&lt;`  
>    ② `&amp;`  
>    ③ `&nbsp;`  
>    ④ `&quot;`
{: .prompt-tip }

**정답과 해설:** **③** `&nbsp;`는 줄바꿈 없는 공백(Non-Breaking SPace)이다. `&lt;`는 `<`, `&amp;`는 `&`, `&quot;`는 큰따옴표를 나타낸다(1.1절 기출 보충).

> **18.** HTML5 의미 요소 중 페이지나 섹션의 머리 부분(로고·제목·검색창)을 나타내는 것은?  
>    ① `<head>`  
>    ② `<header>`  
>    ③ `<nav>`  
>    ④ `<aside>`
{: .prompt-tip }

**정답과 해설:** **②** 화면 맨 위의 머리글 구역은 header 요소이다. head는 title·meta를 담는 문서 정보 영역으로 화면에 보이지 않고, nav는 메뉴 링크 묶음, aside는 본문 옆 보조 내용이다(1.1절 기출 보충).
