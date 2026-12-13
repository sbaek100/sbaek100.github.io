---
title: "[양자내성암호의 기초] 02. 양자컴퓨터는 무엇을 깨는가 — 쇼어·그로버 알고리즘과 HNDL 위협"
date: 2026-12-16 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - 양자컴퓨터
  - 쇼어 알고리즘
  - 그로버 알고리즘
  - CRQC
  - HNDL
  - 모스카 부등식
math: true
mermaid: false
---

> 01편에서 RSA와 디피-헬만은 양자컴퓨터에 의해 **붕괴**하고, AES와 SHA-256은 **약화**될 뿐이라고 정리하였다. 이 편에서는 그 차이가 어디에서 오는지를 쇼어 알고리즘과 그로버 알고리즘의 원리로 설명한다. 이어서 "양자컴퓨터가 아직 없는데 왜 지금 바꾸어야 하는가"라는 물음에 답하기 위해, 오늘 기록한 암호 통신이 나중에 해독되는 과정(HNDL)을 직접 재현하고 모스카 부등식으로 전환 시급성을 계산한다.
{: .prompt-info }

---

## 0. 실습 환경

| 장비 | 주소 | 이 편에서 하는 일 |
|---|---|---|
| Windows 호스트 | — | Python으로 쇼어 알고리즘의 고전 부분, 주기 찾기 측정, 그로버 탐색, 모스카 부등식 계산 |
| Kali Linux | `192.168.0.10` | TLS 통신을 캡처하고, 키 기록 파일로 사후 해독 |
| Ubuntu 24.04 LTS | `192.168.0.30` | 기존 방식(X25519) TLS 서버 |
| Ubuntu 26.04 LTS | `192.168.0.31` | 하이브리드 양자내성 방식(X25519MLKEM768) TLS 서버 |

Python 실습 파일은 `$HOME\pqc\02` 폴더에 저장하고, 00편에서 만든 가상환경으로 실행한다. 이 편의 Python 코드는 표준 라이브러리만 사용하므로 추가로 설치할 패키지는 없다.

```powershell
# === Windows PowerShell ===
$py = "$HOME\pqc-venv\Scripts\python.exe"
mkdir $HOME\pqc\02 -Force; cd $HOME\pqc\02
```

---

# 1. 양자컴퓨터는 무엇이 다른가

## 1.1 [이론] 비트와 큐비트

고전 컴퓨터의 **비트**(bit)는 어느 순간이든 0 또는 1 가운데 하나의 값을 가진다. 양자컴퓨터의 **큐비트**(qubit, 양자 비트)는 두 기저 상태 $\lvert 0\rangle$과 $\lvert 1\rangle$의 **중첩**(superposition) 상태에 있을 수 있다.

$$\lvert\psi\rangle = \alpha\lvert 0\rangle + \beta\lvert 1\rangle,\qquad \lvert\alpha\rvert^2 + \lvert\beta\rvert^2 = 1$$

여기서 $\alpha$와 $\beta$는 **확률 진폭**(probability amplitude)이라 부르는 복소수이다. 큐비트를 **측정**(measurement)하면 확률 $\lvert\alpha\rvert^2$로 0, 확률 $\lvert\beta\rvert^2$로 1이 나오고, 측정 직후 상태는 그 결과로 확정된다. 즉 측정 한 번으로 얻는 정보는 고전 비트와 마찬가지로 1비트이며, 진폭 자체는 읽어 낼 수 없다.

![비트와 큐비트: 고전 비트는 0 또는 1 중 하나이고, 큐비트는 진폭 α와 β를 가진 중첩 상태이며 측정하면 α의 크기의 제곱의 확률로 0, β의 크기의 제곱의 확률로 1이 된다](/assets/img/posts/2026-12-16-pqc-02-bit-vs-qubit.svg){: width="860" height="330" }

$n$개의 큐비트는 $2^n$개의 기저 상태 $\lvert 00\cdots 0\rangle, \ldots, \lvert 11\cdots 1\rangle$의 중첩을 이루므로 $2^n$개의 진폭으로 기술된다. 큐비트 300개만으로도 진폭의 개수($2^{300}\approx 10^{90}$)가 관측 가능한 우주의 원자 수(약 $10^{80}$)를 넘는다. 고전 컴퓨터로 양자컴퓨터를 흉내 내기 어려운 이유가 여기에 있다.

## 1.2 [이론] 흔한 오해와 간섭

양자컴퓨터에 대해 가장 흔한 설명은 "모든 경우를 동시에 계산하므로 빠르다"는 것이다. 이 설명은 절반만 맞다. $n$개의 큐비트를 균등 중첩으로 만든 뒤 함수를 계산하면 $2^n$개의 입력에 대한 결과가 하나의 상태 안에 함께 담기는 것은 사실이다. 그러나 이 상태를 그대로 측정하면 그중 **하나가 무작위로** 나올 뿐이므로, 고전 컴퓨터로 입력 하나를 무작위로 골라 계산한 것과 다르지 않다.

양자 알고리즘의 핵심은 **간섭**(interference)이다. 진폭은 음수나 복소수일 수 있으므로, 여러 계산 경로의 진폭을 더할 때 서로 **상쇄**하거나 **보강**할 수 있다. 양자 알고리즘은 오답에 해당하는 진폭은 상쇄되고 정답에 해당하는 진폭은 보강되도록 연산을 설계한 뒤 측정한다.

![흔한 오해와 실제 원리: 8개 후보를 동시에 계산해도 측정하면 무작위로 하나만 나온다. 실제 양자 알고리즘은 간섭으로 오답의 진폭을 상쇄하고 정답의 진폭을 보강한 뒤 측정한다](/assets/img/posts/2026-12-16-pqc-02-interference.svg){: width="860" height="340" }

이런 간섭을 설계할 수 있는 문제는 많지 않다. 암호학에서 중요한 것은 다음 두 가지이다.

- **주기 찾기**(period finding): 쇼어 알고리즘. 소인수분해와 이산로그를 **다항 시간**에 푼다. → 공개키 암호 붕괴
- **비구조적 탐색**(unstructured search): 그로버 알고리즘. $N$개 중 하나를 찾는 일을 $N$번이 아니라 약 $\sqrt N$번에 한다. → 대칭키 암호와 해시 함수의 약화

## 1.3 [이론] 오늘의 양자컴퓨터와 CRQC

현재의 양자컴퓨터는 큐비트의 상태가 잡음 때문에 쉽게 무너진다. 그래서 여러 개의 **물리 큐비트**(physical qubit)를 묶어 오류를 정정하면서 하나의 안정된 **논리 큐비트**(logical qubit)로 사용하며, 논리 큐비트 하나에 수백에서 수천 개의 물리 큐비트가 필요하다. 현재 쓰이는 공개키 암호를 실제로 깰 수 있는 규모의 양자컴퓨터를 **CRQC**(Cryptographically Relevant Quantum Computer, 암호 해독 가능한 양자컴퓨터)라 부른다.

| 항목 | 내용 |
|---|---|
| Google Willow (2024-12) | 물리 큐비트 105개. 오류 정정 부호의 거리를 3, 5, 7로 키울 때마다 논리 오류율이 약 절반으로 줄어드는 문턱값 이하 동작을 시연 |
| Gidney·Ekerå (2019) | RSA-2048 인수분해에 잡음 있는 물리 큐비트 약 2,000만 개, 약 8시간이 필요하다고 추정 |
| Gidney (2025-05) | 같은 문제에 물리 큐비트 100만 개 미만, 1주 미만이 필요하다고 추정 |

두 추정의 차이는 하드웨어 발전이 아니라 **알고리즘과 오류 정정 기법의 개선**에서 왔다. 실행 시간은 8시간에서 1주 가까이로 늘었지만, 필요한 큐비트 수는 6년 만에 약 20분의 1로 줄었다. 현재 장비와의 격차는 여전히 약 1만 배이지만, 그 격차는 하드웨어와 알고리즘 양쪽에서 동시에 줄어들고 있다.

![RSA-2048 해독에 필요한 물리 큐비트 추정치와 현재 수준을 로그 눈금으로 비교: Willow 105개, Gidney 2025 추정 100만 개 미만, Gidney·Ekerå 2019 추정 2,000만 개](/assets/img/posts/2026-12-16-pqc-02-qubit-scale.svg){: width="860" height="330" }

---

# 2. 쇼어 알고리즘: 공개키 암호의 붕괴

## 2.1 [이론] 인수분해를 주기 찾기로 바꾸기

쇼어(Peter Shor)가 1994년에 발표한 알고리즘은 소인수분해를 **주기 찾기** 문제로 바꾼 뒤, 주기 찾기만 양자컴퓨터로 수행한다. 인수분해할 합성수 $N$과, $N$과 서로소인 정수 $a$에 대해 함수

$$f(x) = a^x \bmod N$$

을 생각한다. 이 함수는 주기적이다. $a^r\equiv 1\pmod N$을 만족하는 가장 작은 양의 정수 $r$을 $a$의 **위수**(order)라 하며, $f(x+r)=f(x)$이므로 $r$은 $f$의 주기이다. 예를 들어 $N=21$, $a=2$이면 $2^x \bmod 21$은 $1, 2, 4, 8, 16, 11$이 반복되므로 주기는 $r=6$이다.

![f(x) = 2^x mod 21의 값: 1, 2, 4, 8, 16, 11이 x = 0부터 6개씩 반복되며 주기 r = 6이다](/assets/img/posts/2026-12-16-pqc-02-period-plot.svg){: width="860" height="300" }

주기 $r$을 알면 다음 사실을 이용하여 $N$의 인수를 얻는다.

> **[참고] 증명 — 주기로부터 인수를 얻는 원리**
>
> **명제.** $N$이 합성수이고 $\gcd(a,N)=1$이며, $a$의 위수 $r$이 짝수이고 $a^{r/2}\not\equiv -1\pmod N$이라 하자. 그러면 $\gcd(a^{r/2}-1,\,N)$은 $N$의 자명하지 않은 약수(1도 $N$도 아닌 약수)이다.
>
> **증명.** $y=a^{r/2} \bmod N$이라 두자. $y^2 = a^r \equiv 1\pmod N$이므로
>
> $$N \mid y^2-1 = (y-1)(y+1)$$
>
> 이다. 이제 $N$이 두 인수 중 어느 쪽도 나누지 않음을 보인다.
>
> (1) $N\mid y-1$이라면 $a^{r/2}\equiv 1\pmod N$이 되는데, 이는 $r$이 $a^r\equiv 1$을 만족하는 가장 작은 양의 정수라는 정의에 모순이다. 따라서 $N\nmid y-1$이다.
>
> (2) $N\mid y+1$이라면 $a^{r/2}\equiv -1\pmod N$인데, 이는 가정에 어긋난다. 따라서 $N\nmid y+1$이다.
>
> 이제 $d=\gcd(y-1,N)$을 생각한다. $d$는 $1$이 아니다($d=1$이면 $N$과 $y-1$이 서로소가 되어 $N\mid y+1$이 되므로 모순). 또 $d\neq N$이다((1)에 의해). 그러므로 $d$는 $N$의 자명하지 않은 약수이다. $\blacksquare$
>
> 서로 다른 두 홀수 소수의 곱인 $N$에 대해, $a$를 무작위로 고르면 위 조건(짝수 $r$, $a^{r/2}\not\equiv -1$)을 만족할 확률이 $1/2$ 이상임이 알려져 있다. 따라서 몇 번만 다시 시도하면 인수를 얻는다. 단, $N$이 짝수이거나 소수의 거듭제곱($N=p^k$)인 경우는 이 방법이 통하지 않으므로, 쇼어 알고리즘은 먼저 이 두 경우를 고전적인 방법으로 걸러 낸다(둘 다 쉽게 판별하고 인수분해할 수 있다).
{: .prompt-info }

이 과정을 단계로 정리하면 다음과 같다. 양자컴퓨터가 하는 일은 ③ 주기 찾기 **하나뿐**이며, 나머지는 고전 컴퓨터가 수행하는 간단한 정수 연산이다.

![쇼어 알고리즘의 흐름: ① 정수 N, ② a 선택, ③ 주기 r 찾기(양자컴퓨터가 QFT로 수행), ④ r 검사, ⑤ gcd 계산, ⑥ 인수 p, q 획득. 실패하면 다른 a로 다시 시도한다](/assets/img/posts/2026-12-16-pqc-02-shor-flow.svg){: width="860" height="330" }

## 2.2 [체험] 쇼어 알고리즘의 고전 부분 (Windows)

양자컴퓨터가 없으므로 ③ 주기 찾기는 $a^x \bmod N$을 1이 나올 때까지 하나씩 곱해 보는 방법으로 대신한다. 이 부분만 빼면 나머지는 쇼어 알고리즘과 똑같다.

```python
# shor_classical.py : the classical part of Shor's algorithm
# The quantum computer's only job is to find the period r of a^x mod N.
# Here we find r by brute force (slow), then factor N exactly as Shor does.
import math, sys

def period(a, N):
    """smallest r > 0 with a^r = 1 (mod N)  <- quantum part in real Shor"""
    x, r = a % N, 1
    while x != 1:
        x, r = (x * a) % N, r + 1
    return r

N = int(sys.argv[1]) if len(sys.argv) > 1 else 15
for a in range(2, N):
    g = math.gcd(a, N)
    if g != 1:
        print(f"a={a}: gcd(a,N)={g} (lucky guess, skip)")
        continue
    r = period(a, N)
    if r % 2 == 1:
        print(f"a={a}: r={r} is odd -> try another a")
        continue
    y = pow(a, r // 2, N)
    if y == N - 1:
        print(f"a={a}: r={r}, a^(r/2) = -1 mod N -> try another a")
        continue
    p, q = math.gcd(y - 1, N), math.gcd(y + 1, N)
    print(f"a={a}: r={r}, a^(r/2) mod N = {y}")
    print(f"  gcd({y}-1, {N}) = {p},  gcd({y}+1, {N}) = {q}")
    print(f"  N = {p} x {q}")
    break
```

양자컴퓨터로 처음 인수분해가 시연된 수인 15와, 2.1절의 21, 그리고 01편의 작은 RSA에서 사용한 공개 모듈러스 3233을 차례로 인수분해한다.

```powershell
# === Windows PowerShell ===
& $py shor_classical.py 15
& $py shor_classical.py 21
& $py shor_classical.py 3233
```

```
a=2: r=4, a^(r/2) mod N = 4
  gcd(4-1, 15) = 3,  gcd(4+1, 15) = 5
  N = 3 x 5
a=2: r=6, a^(r/2) mod N = 8
  gcd(8-1, 21) = 7,  gcd(8+1, 21) = 3
  N = 7 x 3
a=2: r=780, a^(r/2) = -1 mod N -> try another a
a=3: r=260, a^(r/2) mod N = 794
  gcd(794-1, 3233) = 61,  gcd(794+1, 3233) = 53
  N = 61 x 53
```

$N=3233$에서는 $a=2$의 위수 780이 짝수이지만 $2^{390}\equiv -1\pmod{3233}$이어서 실패하고, $a=3$으로 다시 시도하여 $3233=61\times 53$을 얻는다. 01편의 RSA 개인키 $d=2753$은 바로 이 두 소수로부터 계산되었으므로, 공개키만으로 개인키를 복원할 수 있다.

이 프로그램에서 시간이 걸리는 부분은 `period()` 함수이다. 위수 $r$은 $N$과 비슷한 자릿수의 값이 될 수 있으므로, 2048비트 $N$에 대해 하나씩 곱해 보는 방법은 우주의 나이보다 오래 걸린다. 쇼어 알고리즘은 이 단계를 양자 푸리에 변환으로 대신하여 $\log N$의 다항식 시간에 끝낸다.

## 2.3 [이론] 양자 푸리에 변환이 주기를 찾는 원리

양자 부분은 두 개의 레지스터를 사용한다. 첫 번째 레지스터 $t$큐비트($Q=2^t$개의 값)는 $N^2\le Q<2N^2$이 되도록 크기를 정하는데, 이 조건이 있어야 뒤에서 설명할 연분수 전개로 주기를 정확히 복원할 수 있다. 이 레지스터를 균등 중첩으로 만들고, 두 번째 레지스터에 $f(x)=a^x \bmod N$을 계산해 넣는다.

$$\frac{1}{\sqrt Q}\sum_{x=0}^{Q-1}\lvert x\rangle\lvert a^x \bmod N\rangle$$

두 번째 레지스터를 측정하여 어떤 값 $f(x_0)$가 나오면, 첫 번째 레지스터에는 $f(x)=f(x_0)$인 $x$들, 즉 $x_0, x_0+r, x_0+2r, \ldots$만 남는다. 이 상태는 간격이 $r$인 "빗" 모양이다. 여기에 **양자 푸리에 변환**(Quantum Fourier Transform, QFT)을 적용하면 간섭이 일어나, 측정값 $k$가 $Q/r$의 배수 근처에만 나타난다.

> **[참고] 증명 — 주기 $r$이 $Q$의 약수일 때 QFT 측정값이 $Q/r$의 배수가 되는 이유**
>
> 계산을 단순하게 하기 위해 $r$이 $Q$의 약수라고 하고 $M=Q/r$이라 두자. 두 번째 레지스터를 측정한 뒤 첫 번째 레지스터의 상태는
>
> $$\frac{1}{\sqrt M}\sum_{j=0}^{M-1}\lvert x_0 + jr\rangle$$
>
> 이다. QFT는 $\lvert x\rangle \mapsto \frac{1}{\sqrt Q}\sum_{k=0}^{Q-1}\omega^{xk}\lvert k\rangle$ ($\omega=e^{2\pi i/Q}$)이므로, 측정값 $k$의 진폭은
>
> $$c_k = \frac{\omega^{x_0 k}}{\sqrt{MQ}}\sum_{j=0}^{M-1}\left(\omega^{rk}\right)^{j}$$
>
> 이다. 합은 공비가 $\omega^{rk}=e^{2\pi i k/M}$인 등비급수이다.
>
> (1) $k$가 $M$의 배수이면 공비가 1이므로 합은 $M$이고, $\lvert c_k\rvert^2 = \frac{M^2}{MQ} = \frac{M}{Q} = \frac{1}{r}$이다.
>
> (2) $k$가 $M$의 배수가 아니면 공비 $\rho\ne 1$이고 $\rho^M = e^{2\pi i k}=1$이므로, 합은 $\frac{1-\rho^M}{1-\rho}=0$이다.
>
> $M$의 배수인 $k$는 $0, M, 2M, \ldots, (r-1)M$의 $r$개이고 각각의 확률이 $1/r$이므로 확률의 합은 1이다. 즉 측정값은 반드시 $k = jQ/r$ ($j=0,1,\ldots,r-1$) 가운데 하나이며, $k/Q = j/r$이다. $\blacksquare$
>
> $r$이 $Q$의 약수가 아니면 (2)의 합이 정확히 0이 되지는 않지만, $k/Q$가 $j/r$에 가까운 $k$에 확률이 집중된다. 이때 $k/Q$의 **연분수 전개**(continued fraction expansion)로 분모가 $N$보다 작은 가장 가까운 분수 $j/r$을 찾는다. 연분수 전개는 실수를 정수 부분과 역수로 반복하여 나누는 방법으로, 주어진 수에 가장 가까운 "분모가 작은 분수"를 차례로 만들어 낸다. $Q\ge N^2$이면 $\lvert k/Q - j/r\rvert\le 1/(2Q)\le 1/(2N^2)$을 만족하는 $j/r$이 이 방법으로 반드시 찾아진다는 것이 정수론에서 알려져 있다.
{: .prompt-info }

## 2.4 [체험] 주기 찾기 측정 시뮬레이션 (Windows)

$N=21$, $a=2$, 첫 번째 레지스터 9큐비트($Q=512$)일 때 QFT 후 측정값의 확률을 직접 계산한다. $Q=512\ge 21^2=441$이므로 크기 조건을 만족한다. 주기 $r=6$은 512의 약수가 아니므로, 증명 뒤에 설명한 일반적인 경우에 해당한다.

```python
# period_qft.py : simulate the measurement of Shor's period-finding circuit
# first register: t qubits (Q = 2^t values), function f(x) = a^x mod N
import cmath, math
from fractions import Fraction

N, a, t = 21, 2, 9
Q = 2 ** t
f = [pow(a, x, N) for x in range(Q)]
r_true = f[1:].index(1) + 1
print(f"N={N}, a={a}, Q=2^{t}={Q}, true period r={r_true}")
print("f(x) for x=0..13:", f[:14])

# probability of measuring k in the first register (after QFT)
prob = []
for k in range(Q):
    total = 0.0
    for x0 in range(r_true):                     # each value of 2nd register
        s = sum(cmath.exp(2j * math.pi * k * x / Q) for x in range(x0, Q, r_true))
        total += abs(s) ** 2
    prob.append(total / Q ** 2)
print("sum of probabilities =", round(sum(prob), 6))

top = sorted(range(Q), key=lambda k: -prob[k])[:6]
print(" k   prob    k/Q       j=k*r/Q  -> continued fraction")
for k in sorted(top):
    fr = Fraction(k, Q).limit_denominator(N)
    print(f"{k:3d}  {prob[k]:.3f}  {k/Q:.4f}   {k*r_true/Q:5.2f}   -> {fr}  (denominator {fr.denominator})")
```

```powershell
# === Windows PowerShell ===
& $py period_qft.py
```

```
N=21, a=2, Q=2^9=512, true period r=6
f(x) for x=0..13: [1, 2, 4, 8, 16, 11, 1, 2, 4, 8, 16, 11, 1, 2]
sum of probabilities = 1.0
 k   prob    k/Q       j=k*r/Q  -> continued fraction
  0  0.167  0.0000    0.00   -> 0  (denominator 1)
 85  0.114  0.1660    1.00   -> 1/6  (denominator 6)
171  0.114  0.3340    2.00   -> 1/3  (denominator 3)
256  0.167  0.5000    3.00   -> 1/2  (denominator 2)
341  0.114  0.6660    4.00   -> 2/3  (denominator 3)
427  0.114  0.8340    5.00   -> 5/6  (denominator 6)
```

측정 확률이 높은 여섯 값은 정확히 $Q/r = 512/6 \approx 85.3$의 배수 근처이다. $k=0$과 $k=256$은 $Q/r$의 정확한 배수($0\times 85.3$, $3\times 85.3$)이므로 확률이 $1/6\approx 0.167$로 높고, 나머지는 정확한 배수가 아니어서 확률이 일부 주변 값으로 흩어진다.

![주기 찾기 회로의 측정 확률: 0부터 511까지의 측정값 중 0, 85, 171, 256, 341, 427 근처에만 확률이 몰려 있으며, 각각 k/Q가 0, 1/6, 1/3, 1/2, 2/3, 5/6에 가깝다](/assets/img/posts/2026-12-16-pqc-02-qft-peaks.svg){: width="860" height="330" }

측정값 $k=85$를 얻었다면, $85/512$를 연분수로 전개하여 주기를 복원한다.

$$\frac{85}{512} = \cfrac{1}{6+\cfrac{2}{85}} \approx \frac{1}{6}$$

분모 6이 곧 주기 $r$이다. 반면 $k=171$을 얻으면 $171/512\approx 1/3$이 되어 분모 3을 얻는다. 이는 $j/r = 2/6$이 약분되었기 때문이며, 3은 $r$의 약수일 뿐 $r$이 아니다. 이 경우 $2^3 \bmod 21 = 8\ne 1$로 검산이 실패하므로 측정을 다시 하고, 여러 번 얻은 분모의 최소공배수(예: $\operatorname{lcm}(3,2)=6$)로 $r$을 구한다. $k=0$은 정보가 없으므로 버린다. 결국 쇼어 알고리즘은 **확률적** 알고리즘이며, 몇 번의 반복으로 높은 확률로 주기를 찾는다.

## 2.5 [이론] 이산로그와 타원곡선도 같은 운명이다

쇼어는 같은 논문에서 **이산로그 문제**도 같은 방식으로 풀 수 있음을 보였다. 디피-헬만에서 공격자가 $A=g^a \bmod p$로부터 $a$를 찾는 문제는, 두 변수 함수 $f(x,y)=g^x A^{-y} \bmod p$의 주기를 찾는 문제로 바뀐다. 두 문제는 모두 **숨은 부분군 문제**(hidden subgroup problem)라는 같은 틀에 속하며, 군이 유한 가환군인 한 양자 푸리에 변환으로 효율적으로 풀린다. 타원곡선 위의 점들도 유한 가환군을 이루므로 ECDH와 ECDSA도 예외가 아니다. 타원곡선 암호를 깨는 데 필요한 양자 자원도 RSA-2048과 비슷한 규모로 추정되므로, 키가 짧다고 해서 더 오래 버티는 것은 아니다.

| 암호 기술 | 기반 문제 | 쇼어 알고리즘 적용 | 결과 |
|---|---|---|---|
| RSA 암호화·서명 | 소인수분해 | 위수(주기) 찾기 | 붕괴 |
| 디피-헬만, DSA | 유한체 이산로그 | 2차원 주기 찾기 | 붕괴 |
| ECDH(X25519), ECDSA, EdDSA | 타원곡선 이산로그 | 2차원 주기 찾기 | 붕괴 |
| ML-KEM, ML-DSA | 격자 문제(05편) | 다항 시간 양자 알고리즘 없음(제한적 가속만 알려짐) | 안전하다고 평가 |

마지막 행의 격자 문제에는 쇼어 알고리즘이 이용하는 주기 구조가 없으며, 수십 년의 연구에도 다항 시간 양자 알고리즘이 발견되지 않았다. 양자내성암호가 이런 문제들 위에 세워지는 이유이다.

---

# 3. 그로버 알고리즘: 대칭키 암호의 약화

## 3.1 [이론] 비구조적 탐색과 제곱근 가속

$N$개의 후보 중 조건을 만족하는 하나(예: 평문-암호문 쌍에 맞는 AES 키)를 찾는 문제를 생각한다. 후보 사이에 아무 구조가 없으면 고전 컴퓨터는 평균 $N/2$번 확인해야 한다. 그로버(Lov Grover)가 1996년에 발표한 알고리즘은 이를 약 $\frac{\pi}{4}\sqrt N$번의 반복으로 해결한다.

그로버 알고리즘의 한 번 반복은 두 단계로 이루어진다.

1. **오라클**(oracle): 정답 상태 $\lvert w\rangle$의 진폭 부호를 뒤집는다.
2. **확산**(diffusion): 모든 진폭을 평균에 대해 뒤집는다. 진폭 $x$는 $2\bar x - x$로 바뀐다($\bar x$는 진폭의 평균).

부호가 뒤집힌 정답의 진폭은 평균보다 훨씬 작으므로, 평균에 대해 뒤집으면 크게 늘어난다. 이 과정을 기하학적으로 보면 상태 벡터가 한 번에 일정한 각도씩 정답 쪽으로 회전하는 것과 같다.

![그로버 탐색의 기하학적 해석: 상태는 오답들의 균등 중첩 s′과 정답 w가 이루는 평면에 있으며, 한 번 반복할 때마다 2θ씩 회전하여 정답 쪽으로 다가간다. sin θ = 1/√N이고, k회 후 성공 확률은 sin²((2k+1)θ)이다](/assets/img/posts/2026-12-16-pqc-02-grover-rotation.svg){: width="860" height="340" }

> **[참고] 증명 — 그로버 반복이 $2\theta$ 회전이며 최적 반복 횟수가 약 $\frac{\pi}{4}\sqrt N$인 이유**
>
> **(1) 2차원 평면으로 축소.** 정답을 $\lvert w\rangle$, 오답 $N-1$개의 균등 중첩을 $\lvert s'\rangle$이라 하면 둘은 직교한다. 초기 상태인 균등 중첩 $\lvert s\rangle$은
>
> $$\lvert s\rangle = \frac{1}{\sqrt N}\lvert w\rangle + \sqrt{\frac{N-1}{N}}\,\lvert s'\rangle = \sin\theta\,\lvert w\rangle + \cos\theta\,\lvert s'\rangle,\qquad \sin\theta = \frac{1}{\sqrt N}$$
>
> 로 쓸 수 있다. 이후의 연산은 모두 이 평면 안에서 일어난다.
>
> **(2) 두 번의 반사.** 오라클 $O$는 $\lvert w\rangle$ 성분의 부호만 바꾸므로, 평면 안에서 $\lvert s'\rangle$ 축에 대한 **반사**이다. 확산 연산 $D = 2\lvert s\rangle\langle s\rvert - I$는 $\lvert s\rangle$ 축에 대한 반사이다. (진폭 벡터 $v$에 대해 $\langle s\vert v\rangle\lvert s\rangle$의 각 성분은 $\bar v$이므로, $Dv$의 각 성분은 $2\bar v - v_i$가 되어 "평균에 대한 뒤집기"와 일치한다.)
>
> **(3) 반사 두 번은 회전.** 평면에서 사이각이 $\theta$인 두 직선에 대해 차례로 반사하면, 두 직선 사이각의 두 배인 $2\theta$만큼 회전한다. 따라서 $G=DO$는 $2\theta$ 회전이고, $k$회 반복 후의 상태는
>
> $$G^k\lvert s\rangle = \sin\big((2k+1)\theta\big)\lvert w\rangle + \cos\big((2k+1)\theta\big)\lvert s'\rangle$$
>
> 이다. 측정하여 정답을 얻을 확률은 $\sin^2\big((2k+1)\theta\big)$이다.
>
> **(4) 최적 반복 횟수.** 확률이 1에 가장 가까우려면 $(2k+1)\theta\approx\pi/2$, 즉 $k\approx\frac{\pi}{4\theta}-\frac12$이다. $N$이 크면 $\theta\approx\sin\theta = 1/\sqrt N$이므로 $k\approx\frac{\pi}{4}\sqrt N$이다. $\blacksquare$
>
> 비구조적 탐색에서는 어떤 양자 알고리즘도 $\Omega(\sqrt N)$번보다 적은 오라클 호출로 풀 수 없다는 하한이 증명되어 있다(Bennett·Bernstein·Brassard·Vazirani, 1997). 즉 그로버 알고리즘은 최적이며, 범용 전수조사에 대한 양자 가속은 제곱근을 넘을 수 없다. (특정 구조를 가진 암호에는 그 구조를 이용하는 별도의 양자 공격이 연구되어 있으나, AES에 대해서는 전수조사보다 나은 양자 공격이 알려져 있지 않다.)
{: .prompt-info }

## 3.2 [체험] 그로버 탐색 시뮬레이션 (Windows)

10큐비트($N=1{,}024$)의 진폭 벡터를 직접 만들고 오라클과 확산을 반복하여, 정답의 확률이 위 증명의 공식대로 변하는지 확인한다.

```python
# grover_sim.py : state-vector simulation of Grover search (n qubits)
import math, random, sys

n = int(sys.argv[1]) if len(sys.argv) > 1 else 10
N = 2 ** n
target = random.randrange(N)
amp = [1 / math.sqrt(N)] * N                     # uniform superposition
theta = math.asin(1 / math.sqrt(N))
best = math.floor(math.pi / 4 * math.sqrt(N))
print(f"N = 2^{n} = {N}, target = {target}, optimal iterations = {best}")
print(" iter  P(target)  formula sin^2((2k+1)theta)")
for k in range(0, 2 * best + 2):
    if k % 5 == 0 or k == best:
        print(f"{k:5d}  {amp[target]**2:9.4f}  {math.sin((2*k+1)*theta)**2:9.4f}")
    amp[target] = -amp[target]                   # oracle: flip the sign
    mean = sum(amp) / N
    amp = [2 * mean - x for x in amp]            # diffusion: invert about mean
print(f"classical: about N/2 = {N//2} guesses on average")
```

```powershell
# === Windows PowerShell ===
& $py grover_sim.py 10
```

```
N = 2^10 = 1024, target = 40, optimal iterations = 25
 iter  P(target)  formula sin^2((2k+1)theta)
    0     0.0010     0.0010
    5     0.1136     0.1136
   10     0.3724     0.3724
   15     0.6794     0.6794
   20     0.9186     0.9186
   25     0.9995     0.9995
   30     0.8914     0.8914
   35     0.6354     0.6354
   40     0.3281     0.3281
   45     0.0859     0.0859
   50     0.0002     0.0002
classical: about N/2 = 512 guesses on average
```

정답(`target`)은 실행할 때마다 무작위로 바뀌지만 확률 값은 같다. 코드는 최적 반복 횟수를 $\lfloor\frac{\pi}{4}\sqrt N\rfloor$로 계산하였는데, 증명의 정확한 값 $\frac{\pi}{4\theta}-\frac12\approx 24.6$에 가장 가까운 정수도 25로 같다. 시뮬레이션 값과 공식 값이 소수 넷째 자리까지 일치하며, 25회 반복에서 성공 확률이 99.95%에 이른다. 고전적인 평균 512번에 비해 약 20분의 1이다. 반복을 더 하면 상태가 정답을 지나쳐 회전하므로 확률이 다시 떨어지고, 50회에서는 거의 0이 된다.

![그로버 탐색의 성공 확률 곡선: 반복 횟수 0에서 0.1%로 시작하여 25회에서 99.95%로 최대가 되고, 50회에서 다시 0에 가까워진다. 점은 grover_sim.py의 실측값이다](/assets/img/posts/2026-12-16-pqc-02-grover-curve.svg){: width="860" height="330" }

## 3.3 [이론] 대칭키 암호와 해시 함수에 미치는 영향

$k$비트 키의 전수조사는 $N=2^k$개 후보의 탐색이므로, 그로버 알고리즘으로 약 $2^{k/2}$번에 끝난다. 이론상으로는 AES-128의 강도가 64비트 수준으로 떨어지는 셈이다. 그러나 실제 위협은 이 숫자보다 훨씬 작다.

- **반복이 직렬이다.** 한 번의 그로버 탐색 안에서 $2^{64}$번의 반복은 앞 단계의 결과가 다음 단계의 입력이 되므로 나누어 동시에 실행할 수 없다. 한 번의 반복에도 AES 회로 전체를 양자 회로로 실행해야 하므로, 오류 정정이 붙은 양자컴퓨터로 $2^{64}$번을 연속 실행하는 일은 현실적인 시간 안에 끝나지 않는다.
- **병렬화 효율이 나쁘다.** 기계를 여러 대 써서 시간을 줄이려 하면 이득이 크게 줄어든다(아래 참고 상자).

![기계 P대로 나누어 탐색할 때: 고전 전수조사는 기계당 N/P로 P배 빨라지고 총 작업량은 N으로 변하지 않는다. 그로버 탐색은 기계당 √(N/P)로 √P배만 빨라지고 총 작업량은 √(NP)로 늘어난다](/assets/img/posts/2026-12-16-pqc-02-grover-parallel.svg){: width="860" height="320" }

> **[참고] 증명 — 그로버 탐색을 병렬화할 때의 비용**
>
> 탐색 공간 $N$을 $P$대의 양자컴퓨터에 $N/P$개씩 나누어 맡긴다고 하자. 정답은 그중 한 구간에만 있으므로, 각 기계는 자기 구간에서 그로버 탐색을 독립적으로 수행한다. 3.1절의 결과에 의해 각 기계에 필요한 반복 횟수는
>
> $$T_P \approx \frac{\pi}{4}\sqrt{\frac{N}{P}} = \frac{1}{\sqrt P}\cdot\frac{\pi}{4}\sqrt N$$
>
> 이다. 따라서 걸리는 시간은 기계 1대일 때의 $1/\sqrt P$배로 줄 뿐이다(고전 전수조사는 $1/P$배). 모든 기계의 반복 횟수를 합한 총 작업량은
>
> $$P\cdot T_P \approx \frac{\pi}{4}\sqrt{NP}$$
>
> 로, 기계 1대일 때의 $\sqrt P$배로 늘어난다. 예를 들어 탐색 시간을 100분의 1로 줄이려면 고전 공격자는 기계 100대가 필요하지만, 그로버 공격자는 $100^2 = 10{,}000$대가 필요하다. $\blacksquare$
{: .prompt-info }

이 때문에 각국의 판단도 갈린다. 한국 국가정보원의 암호 안전성 기준 초안과 유럽연합은 AES-128을 양자 시대에도 계속 허용하는 반면, 미국 국가안보국(NSA)의 CNSA 2.0은 국가 안보 시스템에 AES-256을 요구한다. 이는 위협 평가의 차이라기보다 **안전 여유를 얼마나 둘 것인가**에 대한 관점의 차이이다. 어느 쪽이든 대칭키 암호는 키 길이를 유지하거나 늘리는 것으로 대응할 수 있으며, 알고리즘을 교체할 필요는 없다.

해시 함수의 경우, 역상 공격은 그로버 알고리즘으로 $2^{n}$에서 $2^{n/2}$로 줄어든다. 충돌 공격에는 이론상 $2^{n/3}$의 양자 알고리즘(BHT 알고리즘)이 있으나, 거대한 양자 메모리가 필요하여 실제 비용은 고전 생일 공격($2^{n/2}$)보다 나아지지 않는다는 분석이 일반적이다. SHA-256과 SHA-384는 계속 사용할 수 있다.

| 기술 | 고전 공격 비용 | 양자 공격 | 양자 공격 비용(이론) | 대응 |
|---|---|---|---|---|
| RSA-2048, ECC-256 | 준지수·지수 시간 | 쇼어 | 다항 시간 | **교체**(ML-KEM, ML-DSA 등) |
| AES-128 | $2^{128}$ | 그로버 | $2^{64}$ (직렬, 병렬화 비효율) | 유지 또는 AES-256 |
| AES-256 | $2^{256}$ | 그로버 | $2^{128}$ | 유지 |
| SHA-256 역상 | $2^{256}$ | 그로버 | $2^{128}$ | 유지 |
| SHA-256 충돌 | $2^{128}$ | BHT | $2^{85}$ (메모리 비현실적) | 유지 |

---

# 4. 지금 수집하고 나중에 해독한다 (HNDL)

## 4.1 [이론] 위협은 오늘 시작된다

CRQC는 아직 존재하지 않는다. 그런데도 전환을 서둘러야 하는 이유는 **HNDL**(Harvest Now, Decrypt Later, 지금 수집하고 나중에 해독) 공격 때문이다. 공격자는 오늘 인터넷에서 오가는 암호 통신을 그대로 저장해 둔다. 지금은 해독할 수 없지만, CRQC가 등장하면 저장해 둔 핸드셰이크의 키 설정을 쇼어 알고리즘으로 풀어 세션 키를 얻고, 과거의 통신 내용을 해독한다.

![HNDL 타임라인: 2026년에 통신을 수집하고, 공격자는 암호문을 저장해 둔 채 기다린다. CRQC가 등장하면 해독한다. 데이터의 보호 필요기간이 CRQC 등장 시점을 넘으면 그 데이터는 오늘 이미 위험하다](/assets/img/posts/2026-12-16-pqc-02-hndl-timeline.svg){: width="860" height="290" }

HNDL은 **기밀성**, 즉 키 설정과 암호화에 대한 위협이다. 전자서명은 사정이 다르다. 서명 위조는 서명을 검증하는 그 시점에 이루어져야 의미가 있으므로, 오늘 만든 서명을 저장해 두었다가 나중에 위조해도 대부분 소용이 없다. 따라서 일반적으로는 **키 설정을 먼저**, 서명은 CRQC 등장 전까지 전환하면 된다. 다만 루트 인증서나 펌웨어 서명처럼 한 번 배포되면 수십 년 동안 검증에 쓰이는 서명은, 그 사용 기간 안에 CRQC가 등장하면 위조가 가능해지므로 키 설정과 마찬가지로 일찍 준비해야 한다. 「민간 양자내성암호 전환 가이드(초안)」도 키 설정·암호화에는 HNDL을, 서명·인증에는 미래 위조를 위협으로 구분하고, 루트 CA·펌웨어 서명 같은 장기 신뢰 기반은 위험도를 높게 평가하도록 한다.

![사용 목적별 위협 시점: 키 설정(기밀성)은 오늘 수집된 통신이 나중에 해독되므로 지금부터 위험하고, 전자서명(인증·무결성)은 CRQC 등장 전까지는 위조할 수 없다가 그 순간부터 위조 가능해진다](/assets/img/posts/2026-12-16-pqc-02-threat-timing.svg){: width="860" height="290" }

## 4.2 [체험] HNDL 재현: 통신 기록과 사후 해독 (Kali·Ubuntu)

이 실습에서는 Kali가 두 서버에 카드 번호가 담긴 HTTP 요청을 TLS로 보내고, 그 통신을 캡처한다. 그런 다음 캡처 파일만으로는 아무것도 볼 수 없지만, **세션 비밀**이 담긴 키 기록 파일이 있으면 과거의 통신이 그대로 풀린다는 것을 확인한다.

실제 공격자에게는 키 기록 파일이 없다. 그러나 X25519로 키를 설정한 통신이라면, CRQC를 가진 공격자는 캡처 파일 안의 `key_share` 값에서 쇼어 알고리즘으로 공유 비밀을 계산하고, 01편 8절에서 본 키 유도 과정을 따라 키 기록 파일과 똑같은 세션 비밀을 만들 수 있다. 이 실습에서 키 기록 파일은 **CRQC가 미래에 계산해 낼 값의 대역**이다.

![HNDL 재현 실습 구성: Kali가 openssl s_client로 Ubuntu 24.04(X25519)와 26.04(X25519MLKEM768)에 GET /?card=… 요청을 보내고 tcpdump로 캡처한다. 오늘은 캡처 파일만으로 card= 검색 결과가 0건이고, 미래에 키 설정을 깨면 keys.log와 함께 요청이 복원된다](/assets/img/posts/2026-12-16-pqc-02-hndl-lab.svg){: width="860" height="400" }

**① 두 서버 실행.** 두 서버를 구분하기 쉽도록 24.04는 4433번, 26.04는 4434번 포트를 사용한다. 각 서버에서 자체 서명 인증서를 만들고 `s_server`를 기본 설정으로 실행한다. `-www` 옵션은 받은 HTTP 요청에 상태 페이지로 응답하게 한다.

```bash
# === Ubuntu 24.04 ===
mkdir -p ~/pqc02 && cd ~/pqc02
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc \
  -keyout key.pem -out cert.pem -days 7 -subj "/CN=legacy-server" 2>/dev/null
openssl s_server -accept 4433 -key key.pem -cert cert.pem -www
```

```bash
# === Ubuntu 26.04 ===
mkdir -p ~/pqc02 && cd ~/pqc02
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc \
  -keyout key.pem -out cert.pem -days 7 -subj "/CN=pqc-server" 2>/dev/null
openssl s_server -accept 4434 -key key.pem -cert cert.pem -www
```

두 터미널은 실습이 끝날 때까지 그대로 둔다.

**② 캡처 시작.** Kali에서 터미널을 하나 열어 캡처를 시작한다. `-Z $USER`는 캡처 파일을 일반 사용자 권한으로 만들게 하여, 이후 `sudo` 없이 파일을 분석할 수 있게 한다.

```bash
# === Kali ===
mkdir -p ~/pqc02 && cd ~/pqc02
sudo tcpdump -i eth0 -Z $USER -w hndl.pcap 'tcp port 4433 or tcp port 4434'
```

**③ 비밀 요청 전송.** Kali에서 터미널을 하나 더 열어, 두 서버에 같은 요청을 보낸다. `-keylogfile` 옵션은 핸드셰이크에서 유도된 세션 비밀을 `keys.log`에 기록한다. 이 파일은 브라우저의 `SSLKEYLOGFILE` 환경 변수가 만드는 것과 같은 형식으로, 원래는 개발자가 자기 통신을 디버깅할 때 쓴다.

```bash
# === Kali ===
cd ~/pqc02
rm -f keys.log
printf 'GET /?card=1234-5678-9012-3456 HTTP/1.0\r\n\r\n' \
  | openssl s_client -connect 192.168.0.30:4433 -quiet -keylogfile keys.log > /dev/null 2>&1
printf 'GET /?card=1234-5678-9012-3456 HTTP/1.0\r\n\r\n' \
  | openssl s_client -connect 192.168.0.31:4434 -quiet -keylogfile keys.log > /dev/null 2>&1
cut -c1-60 keys.log
```

```
# SSL/TLS secrets log file, generated by OpenSSL
SERVER_HANDSHAKE_TRAFFIC_SECRET 36787951fd43e7e61af1ef2a645c
EXPORTER_SECRET 36787951fd43e7e61af1ef2a645ce84aa4e5de30df1c
SERVER_TRAFFIC_SECRET_0 36787951fd43e7e61af1ef2a645ce84aa4e5
CLIENT_HANDSHAKE_TRAFFIC_SECRET 36787951fd43e7e61af1ef2a645c
CLIENT_TRAFFIC_SECRET_0 36787951fd43e7e61af1ef2a645ce84aa4e5
SERVER_HANDSHAKE_TRAFFIC_SECRET 2c807afbb4273b3e5e074d2e97ed
EXPORTER_SECRET 2c807afbb4273b3e5e074d2e97ed17166420a9730787
SERVER_TRAFFIC_SECRET_0 2c807afbb4273b3e5e074d2e97ed17166420
CLIENT_HANDSHAKE_TRAFFIC_SECRET 2c807afbb4273b3e5e074d2e97ed
CLIENT_TRAFFIC_SECRET_0 2c807afbb4273b3e5e074d2e97ed17166420
```

`-keylogfile`은 기존 파일 뒤에 이어 쓰므로, 실습을 반복할 때를 대비해 먼저 `rm -f`로 지웠다. 연결 하나마다 다섯 줄이 기록된다. 각 줄은 비밀의 종류, 그 연결의 ClientHello 난수(같은 연결이면 같은 값), 그리고 비밀 값으로 이루어진다. 위에서는 60자에서 잘랐으므로 보이는 16진수는 ClientHello 난수의 앞부분이며, 실제 비밀 값은 그 뒤에 이어진다. 이 값들은 실행할 때마다 달라진다. TLS 1.3은 핸드셰이크 메시지와 애플리케이션 데이터를 서로 다른 비밀(`*_HANDSHAKE_TRAFFIC_SECRET`, `*_TRAFFIC_SECRET_0`)로 암호화한다.

요청을 보낸 뒤 **캡처 터미널에서 `Ctrl+C`를 눌러 캡처를 끝낸다.** 다음 단계는 캡처가 끝난 파일을 분석한다.

**④ 오늘: 공격자가 가진 것.** 공격자가 가진 것은 캡처 파일뿐이다. 파일 안에서 카드 번호 문자열을 찾고, Wireshark의 명령행 도구인 `tshark`로 HTTP 요청을 찾아본다.

```bash
# === Kali ===
grep -c "card=" hndl.pcap
tshark -r hndl.pcap -Y http.request | wc -l
```

```
0
0
```

두 방법 모두 결과가 0건이다. 요청은 TLS로 암호화되어 있어 평문이 어디에도 없다. 그러나 키 설정에 쓰인 그룹과 공개 값은 핸드셰이크에서 **평문으로** 전송되므로 볼 수 있다. 서버가 보낸 ServerHello(핸드셰이크 유형 2)에서 선택된 그룹을 확인한다.

```bash
# === Kali ===
tshark -r hndl.pcap -Y "tls.handshake.type==2" -T fields \
  -e tcp.srcport -e tls.handshake.extensions_key_share_group
tshark -r hndl.pcap -Y "tls.handshake.type==2" -V | grep -o "Key Share Entry.*"
```

```
4433	29
4434	4588
Key Share Entry: Group: x25519, Key Exchange length: 32
Key Share Entry: Group: X25519MLKEM768, Key Exchange length: 1120
```

그룹 번호 29(`0x001D`)는 X25519, 4588(`0x11EC`)은 X25519MLKEM768이다. Kali의 클라이언트(OpenSSL 3.6)는 기본 설정에 따라 두 연결 모두에서 두 그룹의 `key_share`를 함께 제안하며(ClientHello를 `-V`로 출력하면 확인할 수 있다), 24.04 서버는 X25519(32바이트)를, 26.04 서버는 하이브리드 방식(1,120바이트 = ML-KEM-768 암호문 1,088 + X25519 32)을 골랐다. 공격자는 이 값을 보고 어느 통신이 미래에 해독 가능한지를 오늘 이미 가려낼 수 있다.

**⑤ 미래: 키 설정을 깬 뒤.** 이제 CRQC가 등장하여 공격자가 세션 비밀을 얻었다고 가정하고, 키 기록 파일을 함께 넣어 같은 캡처 파일을 다시 분석한다.

```bash
# === Kali ===
tshark -r hndl.pcap -o tls.keylog_file:keys.log -Y http.request \
  -T fields -e tcp.dstport -e http.request.uri
```

```
4433	/?card=1234-5678-9012-3456
4434	/?card=1234-5678-9012-3456
```

몇 분 전에는 0건이던 요청이 카드 번호까지 그대로 복원된다. 캡처 파일은 한 바이트도 바뀌지 않았고, 달라진 것은 공격자가 **세션 비밀**을 갖게 되었다는 사실 하나뿐이다. Wireshark 화면에서 확인하려면 `Edit → Preferences → Protocols → TLS`의 `(Pre)-Master-Secret log filename`에 `keys.log`를 지정한 뒤 `hndl.pcap`을 연다.

두 연결이 모두 풀린 것은 이 실습이 키 기록 파일을 **직접** 주었기 때문이다. 실제 HNDL 공격자가 세션 비밀을 얻으려면 키 설정을 깨야 하며, 그 결과는 두 서버에서 다르다.

| 서버 | 키 설정 | CRQC를 가진 미래 공격자 |
|---|---|---|
| Ubuntu 24.04 (4433) | X25519 | 쇼어 알고리즘으로 공유 비밀 계산 → 세션 비밀 유도 → **해독** |
| Ubuntu 26.04 (4434) | X25519MLKEM768 | X25519 부분은 깨지만 ML-KEM-768 부분을 풀 수 없음 → 세션 비밀 유도 불가 → **안전**(ML-KEM-768이 안전한 한) |

00편에서는 같은 서버라도 클라이언트에 따라, 이 실습에서는 같은 클라이언트라도 서버에 따라 결과가 달라졌다. 하이브리드 방식은 양쪽이 모두 지원해야 선택된다. **오늘 기록되는 통신의 안전성은 오늘의 키 설정 방식이 결정한다.** 이것이 CRQC가 등장하기 전에 키 설정부터 전환해야 하는 이유이다.

실습이 끝나면 두 Ubuntu 터미널에서 `Ctrl+C`를 눌러 서버를 종료한다. 키 기록 파일은 세션 비밀 그 자체이므로 실습 밖에서는 만들지 않으며, 실습 후에는 지운다.

```bash
# === Kali ===
rm ~/pqc02/keys.log
```

---

# 5. 언제 위협이 현실이 되는가

## 5.1 [이론] 전문가 전망과 각국의 일정

CRQC가 언제 등장할지는 누구도 정확히 알 수 없다. 글로벌 리스크 연구소(Global Risk Institute, GRI)는 매년 양자 컴퓨팅 전문가들을 조사하여 그 확률을 추정한다. 2026년 3월에 발간된 2025년 보고서에 따르면, CRQC가 10년 안에 등장할 확률은 28~49%, 15년 안에 등장할 확률은 51~70%로 추정되었다.

![전문가 조사(GRI 2025)에 따른 CRQC 등장 확률: 10년 이내 28~49%, 15년 이내 51~70%. 15년 이내 확률의 하한이 이미 50%를 넘는다](/assets/img/posts/2026-12-16-pqc-02-gri.svg){: width="860" height="260" }

이 정도의 확률은 보안 의사결정에서 무시할 수 없는 수준이다. 각국 정부도 이를 근거로 전환 시한을 정하였다.

- **미국 NIST IR 8547**(2026-10 최종): 양자 컴퓨팅에 취약한 공개키 알고리즘을 2030년 이후 사용 권장 중단(deprecated), 2035년 이후 사용 금지(disallowed)
- **한국 국가정보원 초안**(2026-11): 중요 시스템 2031년, 전체 시스템 2035년 전환. 2036년 1월부터 기존 공개키 알고리즘의 단독 사용 금지
- **한국 민간 가이드 초안**(2026-12, 과기정통부·KISA): 민간의 중요 시스템도 2031년까지 선제 전환 필요

NIST IR 8547은 과거의 경험에 비추어 알고리즘의 표준화부터 시스템 전반의 적용까지 10~20년이 걸릴 수 있다고 지적한다. CRQC가 15년 뒤에 등장하더라도 전환에 그만큼 걸린다면, 지금 시작해야 겨우 맞출 수 있다.

## 5.2 [이론] 모스카 부등식

이 판단을 간단한 식으로 나타낸 것이 캐나다의 암호학자 모스카(Michele Mosca)가 제안한 **모스카 부등식**(Mosca's inequality)이다. 세 기간을 다음과 같이 정의한다.

- $X$: 데이터의 **보호 필요기간** (데이터가 비밀로 남아야 하는 기간)
- $Y$: **전환 소요기간** (시스템을 양자내성암호로 바꾸는 데 걸리는 기간)
- $Z$: **CRQC 등장까지 남은 기간**

$$X + Y > Z \quad\Longrightarrow\quad \text{이미 늦었다}$$

![모스카 부등식: 오늘부터 전환 기간 Y = 5년, 그 뒤 보호 필요기간 X = 10년이 이어지고, CRQC까지 Z = 12년이라고 가정하면 X + Y = 15 > 12이므로 CRQC 등장 후 3년(X + Y − Z) 동안 아직 비밀이어야 할 데이터가 해독될 수 있다](/assets/img/posts/2026-12-16-pqc-02-mosca.svg){: width="860" height="320" }

> **[참고] 증명 — 모스카 부등식의 유도와 노출 기간**
>
> 오늘을 시각 0이라 하자. 전환이 끝나는 시각 $Y$ 이전에는 기존 공개키 암호로 키를 설정하므로, 시각 $t\in[0,Y]$에 전송된 데이터는 HNDL로 수집될 수 있다. 이 데이터는 시각 $t+X$까지 비밀이어야 한다. CRQC는 시각 $Z$에 등장하며, 그 이후에는 수집된 통신을 해독할 수 있다.
>
> 시각 $t$에 전송된 데이터가 노출되는 조건은 해독 가능 시점이 보호 기간 안에 들어오는 것, 즉
>
> $$Z < t + X$$
>
> 이다. 이 조건을 만족하는 $t\in[0,Y]$가 하나라도 있으면 노출되는 데이터가 생긴다. $t+X$는 $t$에 대해 증가하므로 가장 늦은 $t=Y$에서 최대가 되고, 따라서 노출되는 데이터가 존재할 필요충분조건은
>
> $$Z < Y + X$$
>
> 이다. 이것이 모스카 부등식이다. 이때 노출되는 데이터는 $t > Z - X$인 시각에 전송된 것, 즉 전환 기간 중 마지막 $\min\big(X+Y-Z,\ Y\big)$년 동안의 데이터이다. $\blacksquare$
>
> 예: $X=10$, $Y=5$, $Z=12$이면 $X+Y-Z=3$이므로 전환 기간 5년 중 마지막 3년(시각 2~5) 동안 전송된 데이터가 노출된다. 위 그림의 위험 구간 3년(CRQC 등장 후 보호가 깨지는 기간 $X+Y-Z$)도 같은 값이다.
{: .prompt-info }

모스카 부등식은 정확한 계산식이라기보다 **시급성을 판단하는 개념**이다. $Z$는 추정치일 뿐이고, $Y$에는 인벤토리 작성, 예산 확보, 장비 교체까지 포함되어 생각보다 길어지기 쉽다. 「민간 양자내성암호 전환 가이드(초안)」도 같은 개념식 "(전환 소요 기간 + 보호 필요 기간) > CRQC까지 남은 기간"을 제시하면서 이것이 공식이 아니라 개념이라는 점을 밝히고 있다. 보호 필요기간을 정하는 방법은 15편에서 다룬다.

## 5.3 [체험] 모스카 부등식 계산 (Windows)

데이터의 종류별로 $X$와 $Y$를 정하고, CRQC 등장 시점 $Z$를 10년과 15년으로 가정하여 판정한다. 아래의 $X$, $Y$ 값은 설명을 위한 예시이다.

```python
# mosca.py : Mosca's inequality  X + Y > Z  means "already too late"
# X: years the data must stay secret, Y: years to migrate, Z: years until CRQC
cases = [
    ("web session cookie",      0,  5),
    ("online shopping order",   3,  5),
    ("customer financial data", 10, 5),
    ("medical records",         30, 7),
    ("national secrets",        50, 10),
]
for Z in (10, 15):
    print(f"--- assume CRQC in Z = {Z} years ---")
    for name, X, Y in cases:
        verdict = "AT RISK" if X + Y > Z else "ok"
        print(f"{name:25s} X={X:2d}  Y={Y:2d}  X+Y={X+Y:2d}  -> {verdict}")
```

```powershell
# === Windows PowerShell ===
& $py mosca.py
```

```
--- assume CRQC in Z = 10 years ---
web session cookie        X= 0  Y= 5  X+Y= 5  -> ok
online shopping order     X= 3  Y= 5  X+Y= 8  -> ok
customer financial data   X=10  Y= 5  X+Y=15  -> AT RISK
medical records           X=30  Y= 7  X+Y=37  -> AT RISK
national secrets          X=50  Y=10  X+Y=60  -> AT RISK
--- assume CRQC in Z = 15 years ---
web session cookie        X= 0  Y= 5  X+Y= 5  -> ok
online shopping order     X= 3  Y= 5  X+Y= 8  -> ok
customer financial data   X=10  Y= 5  X+Y=15  -> ok
medical records           X=30  Y= 7  X+Y=37  -> AT RISK
national secrets          X=50  Y=10  X+Y=60  -> AT RISK
```

의료 기록과 국가 기밀처럼 보호 필요기간이 긴 데이터는 CRQC가 15년 뒤에 등장한다고 가정해도 이미 위험하다. 고객 금융 정보는 $Z$를 10년으로 보느냐 15년으로 보느냐에 따라 판정이 바뀐다. 이처럼 $Z$의 불확실성이 크기 때문에, 실무에서는 비관적인 $Z$를 기준으로 삼거나 보호 필요기간이 긴 데이터부터 우선 전환한다. 전환 우선순위를 정하는 구체적인 방법은 15편에서 다룬다.

---

# 6. 이 편의 정리

| 구분 | 쇼어 알고리즘 | 그로버 알고리즘 |
|---|---|---|
| 푸는 문제 | 주기 찾기(소인수분해, 이산로그) | 비구조적 탐색 |
| 가속 | 준지수·지수 시간 → 다항 시간 | $N$ → $\sqrt N$ (제곱근, 최적) |
| 영향을 받는 기술 | RSA, 디피-헬만, ECDH, ECDSA, EdDSA | AES, SHA-2, SHA-3 |
| 결과 | **붕괴** → 양자내성암호로 교체 | **약화** → 키·출력 길이 유지 또는 확대 |
| 이 편의 실습 | `shor_classical.py`, `period_qft.py` | `grover_sim.py` |

- 큐비트는 중첩 상태에 있을 수 있지만 측정하면 한 값만 얻는다. 양자 알고리즘의 힘은 동시 계산이 아니라 **간섭**에서 나온다.
- 쇼어 알고리즘은 인수분해를 주기 찾기로 바꾸고, 주기 찾기만 양자 푸리에 변환으로 수행한다. 나머지는 고전 계산이다.
- 그로버 알고리즘은 대칭키 강도를 이론상 절반으로 낮추지만, 직렬 실행과 나쁜 병렬화 효율 때문에 실제 위협은 그보다 작다.
- HNDL 공격 때문에 키 설정의 위협은 **오늘** 시작된다. 실습에서 캡처 파일은 그대로였고, 세션 비밀만 있으면 과거 통신이 풀렸다.
- 모스카 부등식 $X+Y>Z$는 보호 필요기간이 긴 데이터일수록 전환이 시급함을 보여 준다.
- 다음 03편에서는 양자 기술을 이용한 또 다른 대응책인 양자키분배(QKD)와 양자난수발생기(QRNG)를 양자내성암호와 비교한다.

---

# 확인 문제

> 1. 큐비트에 대한 설명으로 **옳은** 것은?
>    ① 큐비트 $n$개를 측정하면 $2^n$개의 값을 한 번에 읽을 수 있다
>    ② 큐비트를 측정하면 중첩 상태가 그대로 유지된다
>    ③ 상태 $\alpha\lvert 0\rangle+\beta\lvert 1\rangle$을 측정하면 확률 $\lvert\alpha\rvert^2$로 0을 얻는다
>    ④ 양자컴퓨터는 모든 문제를 고전 컴퓨터보다 지수적으로 빠르게 푼다
{: .prompt-tip }

**정답:** **③** 측정 결과의 확률은 진폭의 절댓값의 제곱이다. 측정하면 상태는 결과값 하나로 확정되므로 $n$큐비트에서 얻는 정보는 $n$비트이며, 빨라지는 것은 간섭을 설계할 수 있는 일부 문제뿐이다(1.1절, 1.2절).

> 2. $N=15$, $a=7$일 때 $7^x \bmod 15$의 주기 $r$과, 이로부터 얻는 $N$의 인수로 옳은 것은?
>    ① $r=2$, $15=3\times 5$
>    ② $r=4$, $15=3\times 5$
>    ③ $r=4$, 인수를 얻지 못한다
>    ④ $r=6$, $15=3\times 5$
{: .prompt-tip }

**정답:** **②** $7^1=7$, $7^2=49\equiv 4$, $7^3\equiv 28\equiv 13$, $7^4\equiv 91\equiv 1 \pmod{15}$이므로 $r=4$이다. $y=7^2 \bmod 15=4\ne 14$이므로 $\gcd(3,15)=3$, $\gcd(5,15)=5$를 얻는다(2.1절 참고 상자).

> 3. 쇼어 알고리즘에서 양자컴퓨터가 수행하는 단계는?
>    ① 무작위 정수 $a$의 선택
>    ② $a^x \bmod N$의 주기 찾기
>    ③ $\gcd(a^{r/2}\pm 1, N)$ 계산
>    ④ 연분수 전개
{: .prompt-tip }

**정답:** **②** 양자컴퓨터는 양자 푸리에 변환으로 주기를 찾는 일만 하고, $a$의 선택, 연분수 전개, 최대공약수 계산은 고전 컴퓨터가 수행한다(2.1절, 2.3절).

> 4. 주기 찾기 회로에서 $Q=512$일 때 측정값 $k=171$을 얻었다. 연분수 전개로 얻은 분수가 $1/3$이었다면, 올바른 판단은?
>    ① 주기는 반드시 3이다
>    ② 주기는 3의 배수일 수 있으므로 검산하고, 필요하면 다시 측정한다
>    ③ 측정이 잘못되었으므로 $N$을 바꾼다
>    ④ 주기는 171이다
{: .prompt-tip }

**정답:** **②** $k/Q\approx j/r$에서 $j$와 $r$이 공약수를 가지면 약분된 분모만 얻는다. $N=21$, $a=2$에서는 $j/r=2/6=1/3$이었으며, $2^3 \bmod 21 = 8\ne 1$이므로 다시 측정하여 얻은 분모들의 최소공배수로 $r=6$을 구한다(2.4절).

> 5. $N=2^{20}$개 중 하나를 찾는 그로버 탐색의 최적 반복 횟수에 가장 가까운 것은?
>    ① 약 20회
>    ② 약 804회
>    ③ 약 1,024회
>    ④ 약 524,288회
{: .prompt-tip }

**정답:** **②** $\frac{\pi}{4}\sqrt N = \frac{\pi}{4}\times 2^{10} = 0.785\times 1{,}024\approx 804$회이다. ④는 고전 탐색의 평균 횟수 $N/2$이다(3.1절 참고 상자).

> 6. 그로버 탐색 시간을 기계 1대일 때의 10분의 1로 줄이려면 필요한 양자컴퓨터의 대수는? (탐색 공간을 균등하게 나누어 맡긴다고 가정한다)
>    ① 10대
>    ② 20대
>    ③ 100대
>    ④ 1,000대
{: .prompt-tip }

**정답:** **③** $P$대로 나누면 시간이 $1/\sqrt P$배가 되므로 $1/\sqrt P = 1/10$에서 $P=100$이다. 고전 전수조사라면 10대로 충분하다(3.3절 참고 상자).

> 7. 데이터의 보호 필요기간이 8년, 전환 소요기간이 6년이고 CRQC가 12년 뒤에 등장한다고 가정한다. 옳은 설명은?
>    ① $X+Y=14 > 12$이므로 전환 기간 중 마지막 2년 동안 전송된 데이터가 노출된다
>    ② $X+Y=14 > 12$이므로 전환 기간 6년 동안의 데이터가 모두 노출된다
>    ③ $X=8<12$이므로 위험하지 않다
>    ④ $Y=6<12$이므로 위험하지 않다
{: .prompt-tip }

**정답:** **①** 노출되는 데이터는 $t>Z-X=4$인 시각, 즉 전환 기간 $[0,6]$ 중 마지막 $X+Y-Z=2$년 동안 전송된 것이다. 보호 필요기간이나 전환 기간 하나만 보아서는 판단할 수 없다(5.2절 참고 상자).
