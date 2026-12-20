---
title: "[양자내성암호의 기초] 05. 격자와 LWE — 작은 오차가 만드는 어려운 문제"
date: 2026-12-19 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - 격자
  - LWE
  - Module-LWE
  - SVP
  - CVP
  - ML-KEM
math: true
mermaid: false
---

> 표준 양자내성암호 ML-KEM과 ML-DSA는 모두 **격자**(lattice)라는 수학 구조 위에 서 있다. 이 편에서는 격자가 무엇인지 2차원 그림으로 이해하고, '좋은 기저'와 '나쁜 기저'의 차이가 왜 암호의 열쇠가 되는지 실습으로 확인한다. 이어서 작은 오차를 섞은 연립방정식인 **LWE 문제**를 직접 만들어 보고, 그것으로 비트 하나를 암호화한 뒤 오차를 키우면 복호화가 어디서부터 실패하는지 측정한다. 마지막으로 다항식을 써서 키를 줄이는 Ring-LWE와 Module-LWE를 살펴보고 ML-KEM의 파라미터 이름을 해석한다.
{: .prompt-info }

## 학습 목표

이 편을 마치면 다음을 할 수 있다.

1. 격자, 기저, 기본 영역을 정의하고, 두 기저가 같은 격자를 생성할 조건을 단모듈러 행렬로 설명할 수 있다.
2. 최단 벡터 문제와 최근접 벡터 문제를 정의하고, 바바이 반올림의 정확도가 기저의 모양에 따라 달라지는 이유를 설명할 수 있다.
3. LWE 문제를 정의하고, 작은 오차가 가우스 소거법을 무력화하는 이유를 설명할 수 있다.
4. LWE로 비트 하나를 암호화·복호화하고, 오차의 합으로 복호가 올바를 조건과 실패 확률을 계산할 수 있다.
5. 다항식 환 $R_q$에서 곱셈을 계산하고, Module-LWE가 공개키를 줄이는 원리와 ML-KEM 파라미터 이름의 뜻을 설명할 수 있다.
6. 격자 문제가 양자컴퓨터에도 어렵다고 여겨지는 근거와 그 한계를 설명할 수 있다.

---

## 0. 실습 환경

**표 05-1.** 실습 환경

| 장비 | 주소 | 이 편에서 하는 일 |
|---|---|---|
| Windows 호스트 | — | 격자의 최근접점 찾기, 2차원 기저 축소, LWE 연립방정식, LWE 비트 암호화, 다항식 환 곱셈 |

이 편의 실습은 모두 Windows의 Python으로 진행하며 추가 패키지는 필요 없다. Python 실습 파일은 메모장 등으로 만들어 코드를 붙여 넣은 뒤 `$HOME\pqc\05` 폴더에 저장한다. 새 PowerShell 창을 열었다면 `$py`를 다시 지정한다.

```powershell
# === Windows PowerShell ===
$py = "$HOME\pqc-venv\Scripts\python.exe"
mkdir $HOME\pqc\05 -Force; cd $HOME\pqc\05
```

---

# 1. 격자란 무엇인가

## 1.1 [이론] 기저 벡터의 정수 결합

평면 위에 두 **벡터**(vector) $\mathbf{b}_1 = (5, 1)$과 $\mathbf{b}_2 = (-2, 6)$이 있다고 하자. 벡터는 '방향과 길이를 가진 화살표'이며, 좌표로는 (가로 이동, 세로 이동)으로 쓴다. 이 두 벡터를 **정수** 배 하여 더한 점을 모두 모은 집합

$$L = \lbrace\, k_1\mathbf{b}_1 + k_2\mathbf{b}_2 \;:\; k_1, k_2 \in \mathbb{Z} \,\rbrace$$

을 생각하자. 기호 ':'는 '~인 것들의 모임'으로 읽고, $\mathbb{Z}$는 정수 전체의 집합이다. 실수 배를 허용하면 평면 전체를 빈틈없이 채우지만, 정수 배만 허용하므로 점들이 일정한 간격으로 띄엄띄엄 놓인다. 바둑판을 비스듬히 기울이고 늘인 '점 무늬'를 떠올리면 된다(그림 05-1). 이를 일반적인 차원에서 정의하면 다음과 같다.

> **정의 05.1 (격자와 기저)** $n$차원 공간의 **일차독립**(linearly independent)인 벡터 $\mathbf{b}_1, \dots, \mathbf{b}_n$에 대하여, 집합 $L = \lbrace k_1\mathbf{b}_1 + \cdots + k_n\mathbf{b}_n : k_1, \dots, k_n \in \mathbb{Z} \rbrace$을 이 벡터들이 생성하는 **격자**(lattice)라 하고, $(\mathbf{b}_1, \dots, \mathbf{b}_n)$을 $L$의 **기저**(basis), $n$을 격자의 **차원**(dimension)이라 한다.

일차독립이란 어느 벡터도 나머지 벡터들의 실수 배의 합으로 나타낼 수 없다는 뜻이며, 2차원에서는 두 벡터가 한 직선 위에 있지 않다는 뜻이다.

![격자의 정의를 나타낸 그림. 기저 벡터 b1=(5,1)과 b2=(-2,6)의 정수 배를 더한 점들이 비스듬한 점 무늬를 이룬다. 예로 2b1+1b2=(8,8)이 표시되어 있다.](/assets/img/posts/2026-12-19-pqc-05-lattice.svg){: width="860" height="400" }
_그림 05-1. 2차원 격자와 기저 벡터_

예를 들어 $2\mathbf{b}_1 + 1\mathbf{b}_2 = (10, 2) + (-2, 6) = (8, 8)$은 격자점이지만, $(8.5, 8)$은 격자점이 아니다. ML-KEM은 이런 점 무늬를 2차원이 아니라 **수백 차원**에서 사용한다. 차원이 768이라는 것은 좌표가 768개인 점들을 다룬다는 뜻이다.

## 1.2 [이론] 같은 격자, 다른 기저

같은 격자를 만드는 기저는 하나가 아니다. 위의 기저에서 $\mathbf{b}_1' = 2\mathbf{b}_1 + 3\mathbf{b}_2 = (4, 20)$, $\mathbf{b}_2' = 3\mathbf{b}_1 + 5\mathbf{b}_2 = (5, 33)$을 새로 만들면, 이 두 벡터도 **정확히 같은 격자**를 만든다. 두 기저를 비교하면 차이가 뚜렷하다.

- **좋은 기저**(good basis): $(5, 1), (-2, 6)$. 벡터가 짧고 서로 거의 수직이다.
- **나쁜 기저**(bad basis): $(4, 20), (5, 33)$. 벡터가 길고 서로 거의 평행하다.

![같은 격자의 좋은 기저와 나쁜 기저. 왼쪽은 짧고 거의 수직인 기저 (5,1), (-2,6)과 작은 평행사변형, 오른쪽은 길고 거의 평행한 기저 (4,20), (5,33)과 길쭉한 평행사변형이다. 두 기저가 만드는 점의 집합은 같고, 평행사변형(기본 영역)의 넓이도 32로 같다.](/assets/img/posts/2026-12-19-pqc-05-two-bases.svg){: width="860" height="380" }
_그림 05-2. 같은 격자의 좋은 기저와 나쁜 기저_

> **정의 05.2 (기본 영역과 격자의 행렬식)** 기저 $\mathbf{b}_1, \mathbf{b}_2$의 **기본 영역**(fundamental domain)은 집합 $\lbrace x_1\mathbf{b}_1 + x_2\mathbf{b}_2 : 0 \le x_1 < 1,\ 0 \le x_2 < 1 \rbrace$, 즉 두 기저 벡터가 이루는 평행사변형이다. 기본 영역의 넓이를 격자 $L$의 **행렬식**(determinant)이라 하고 $\det L$로 쓴다. $n$차원 격자에서는 기저 벡터를 열로 하는 행렬 $B$에 대해 $\det L = \lvert\det B\rvert$이며, 이는 $n$차원 평행체의 부피이다.

기본 영역을 격자점마다 하나씩 옮겨 놓으면 평면이 겹침 없이 채워지므로, 기본 영역의 넓이는 격자점 하나가 차지하는 넓이, 곧 '점이 얼마나 촘촘한가'를 나타낸다. 이 값이 기저의 선택과 무관하다는 것, 즉 같은 격자라면 좋은 기저와 나쁜 기저의 기본 영역 넓이가 같다는 것(그림 05-2)은 정리 05.1에서 증명한다. 정의 05.2의 $\det L$이 기저와 상관없이 하나로 정해지는 것도 이 정리 덕분이다.

> **[참고] 정리 05.1 (기저 변환과 기본 영역의 넓이)** 기저 벡터를 행으로 쌓은 $2\times 2$ 행렬 $B$, $B^{\prime}$이 같은 격자를 생성할 필요충분조건은 $B^{\prime} = UB$이고 $\det U = \pm 1$인 정수 행렬 $U$가 존재하는 것이다. 이때 $\lvert \det B^{\prime} \rvert = \lvert \det B \rvert$이다.
>
> 성분이 정수이고 행렬식이 $\pm 1$인 행렬을 **단모듈러 행렬**(unimodular matrix)이라 한다.
>
> **기호 읽기.** **행렬**(matrix)은 수를 직사각형으로 늘어놓은 표이다. 기저 벡터를 행으로 쌓은 $2\times 2$ 행렬을 $$B = \begin{pmatrix} \mathbf{b}_1 \\ \mathbf{b}_2 \end{pmatrix}$$로 쓴다. **행렬식**(determinant) $$\det\begin{pmatrix} a & b \\ c & d \end{pmatrix} = ad - bc$$의 절댓값은 두 행 벡터가 이루는 평행사변형의 넓이이다. 행렬식은 곱에 대해 $\det(UB) = \det U \cdot \det B$를 만족한다.
>
> $UB$의 각 행은 $U$의 해당 행의 수만큼 $\mathbf{b}_1, \mathbf{b}_2$를 더한 것이다. 예를 들어 $U$의 첫 행이 $(2, 3)$이면 $UB$의 첫 행은 $2\mathbf{b}_1+3\mathbf{b}_2$이다.
>
> **증명.** (1) $B^{\prime} = UB$이고 $U$의 성분이 정수이므로, $B^{\prime}$의 각 행은 $\mathbf{b}_1, \mathbf{b}_2$의 정수 결합이다. 따라서 $B^{\prime}$이 만드는 점은 모두 $B$의 격자에 속한다.
>
> (2) $$U = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$$의 역행렬은 $$U^{-1} = \frac{1}{\det U}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$$이다. $\det U = \pm 1$이면 $U^{-1}$의 성분도 모두 정수이다. $B = U^{-1}B^{\prime}$이므로 (1)과 같은 이유로 $B$가 만드는 점은 모두 $B^{\prime}$의 격자에 속한다.
>
> (1)과 (2)에서 두 격자는 서로를 포함하므로 같다(충분조건). 또 $\lvert \det B^{\prime} \rvert = \lvert \det U \rvert \cdot \lvert \det B \rvert = \lvert \det B \rvert$이다.
>
> (3) 거꾸로 $B$와 $B^{\prime}$이 같은 격자를 만들면, 각자의 행이 서로의 정수 결합이므로 정수 행렬 $U, V$가 있어 $B^{\prime} = UB$, $B = VB^{\prime}$이다. 그러면 $B = VUB$이다. $B$의 행은 일차독립이므로 $B$는 역행렬을 가지며, 따라서 $VU = I$(단위 행렬)이다. $\det V\cdot\det U = \det I = 1$이고 두 값이 모두 정수이므로 $\det U = \pm 1$이다(필요조건). $\blacksquare$
>
> **예.** 위의 예에서 $$U = \begin{pmatrix} 2 & 3 \\ 3 & 5 \end{pmatrix}$$이고 $\det U = 10 - 9 = 1$이다. 좋은 기저의 행렬식은 $5\cdot 6 - 1\cdot(-2) = 32$, 나쁜 기저의 행렬식은 $4\cdot 33 - 20\cdot 5 = 32$로 같다.
{: .prompt-info }

---

# 2. 격자 위의 어려운 문제

## 2.1 [이론] 최단 벡터 문제와 최근접 벡터 문제

격자 암호의 안전성은 다음 두 문제가 고차원에서 어렵다는 가정에 기댄다. 벡터 $\mathbf{v} = (v_1, \dots, v_n)$의 길이는 **유클리드 노름**(Euclidean norm) $\lVert \mathbf{v} \rVert = \sqrt{v_1^2 + \cdots + v_n^2}$으로 잰다.

> **정의 05.3 (최단 벡터 문제와 최근접 벡터 문제)** 격자 $L$의 기저가 주어졌을 때, $L$에 속하는 영벡터가 아닌 벡터 가운데 길이가 가장 작은 것을 찾는 문제를 **최단 벡터 문제**(Shortest Vector Problem, SVP)라 한다. 기저와 함께 임의의 목표점 $\mathbf{t}$가 주어졌을 때 $\lVert \mathbf{t} - \mathbf{v} \rVert$를 최소로 하는 격자점 $\mathbf{v} \in L$을 찾는 문제를 **최근접 벡터 문제**(Closest Vector Problem, CVP)라 한다. 최단 길이의 $\gamma$배($\gamma \ge 1$) 이하인 영이 아닌 격자 벡터를 찾으면 되는 완화된 문제를 **근사 SVP**(approximate SVP)라 한다.

즉 SVP는 원점에 가장 가까운 격자점을, CVP는 임의의 점에 가장 가까운 격자점을 찾는 문제이다(그림 05-3).

![격자의 두 가지 어려운 문제. 왼쪽 최단 벡터 문제는 원점에서 가장 가까운 격자점을 찾는 것이고, 오른쪽 최근접 벡터 문제는 임의의 목표점 t에 가장 가까운 격자점을 찾는 것이다.](/assets/img/posts/2026-12-19-pqc-05-svp-cvp.svg){: width="860" height="360" }
_그림 05-3. 최단 벡터 문제와 최근접 벡터 문제_

2차원에서는 그림을 보면 바로 답이 보인다. 그러나 차원이 수백이 되면, 주변에 후보가 될 격자점의 수가 차원에 대해 지수적으로 늘어난다. 지금까지 알려진 가장 좋은 알고리즘도 정확한 답을 얻는 데 차원에 대해 지수적인 시간이 걸리며, 양자 알고리즘도 지수를 조금 줄이는 정도의 개선만 알려져 있다(4.5절).

## 2.2 [체험] 좋은 기저와 나쁜 기저로 최근접점 찾기 (Windows)

최근접 벡터 문제를 근사적으로 푸는 가장 간단한 방법은 **바바이의 반올림 방법**(Babai's rounding, 1986)이다. 목표점 $\mathbf{t}$를 기저로 표현하여 $\mathbf{t} = c_1\mathbf{b}_1 + c_2\mathbf{b}_2$ ($c_1, c_2$는 실수)를 구한 뒤, $c_1, c_2$를 가장 가까운 정수로 반올림한다. 같은 격자에서 좋은 기저와 나쁜 기저로 각각 이 방법을 써 보고, 2차원이라서 가능한 전수 탐색으로 구한 정답과 비교한다.

```python
# babai.py : closest vector problem with a good basis and a bad basis
# Both bases generate exactly the same 2D lattice.
import random

GOOD = [(5, 1), (-2, 6)]            # short, nearly perpendicular
U = [(2, 3), (3, 5)]                # integer matrix with det = 1
BAD = [(U[0][0]*GOOD[0][0] + U[0][1]*GOOD[1][0], U[0][0]*GOOD[0][1] + U[0][1]*GOOD[1][1]),
       (U[1][0]*GOOD[0][0] + U[1][1]*GOOD[1][0], U[1][0]*GOOD[0][1] + U[1][1]*GOOD[1][1])]

def det(B): return B[0][0]*B[1][1] - B[0][1]*B[1][0]

def babai(B, t):
    # write target t = c1*b1 + c2*b2 with real c1, c2, then round them
    d = det(B)
    c1 = (t[0]*B[1][1] - t[1]*B[1][0]) / d
    c2 = (B[0][0]*t[1] - B[0][1]*t[0]) / d
    k1, k2 = round(c1), round(c2)
    return (k1*B[0][0] + k2*B[1][0], k1*B[0][1] + k2*B[1][1])

def closest(t):
    # brute force over a big window (only possible in 2D)
    best = None
    for k1 in range(-60, 61):
        for k2 in range(-60, 61):
            v = (k1*GOOD[0][0] + k2*GOOD[1][0], k1*GOOD[0][1] + k2*GOOD[1][1])
            dd = (v[0]-t[0])**2 + (v[1]-t[1])**2
            if best is None or dd < best[0]: best = (dd, v)
    return best[1]

print(f"good basis: {GOOD}  det = {det(GOOD)}")
print(f"bad  basis: {BAD}  det = {det(BAD)}")

random.seed(5)
ok_g = ok_b = 0
N = 1000
for i in range(N):
    lp = (random.randint(-20, 20), random.randint(-20, 20))
    lp = (lp[0]*GOOD[0][0] + lp[1]*GOOD[1][0], lp[0]*GOOD[0][1] + lp[1]*GOOD[1][1])
    t = (lp[0] + random.uniform(-2.5, 2.5), lp[1] + random.uniform(-2.5, 2.5))
    c = closest(t)
    g, b = babai(GOOD, t), babai(BAD, t)
    ok_g += (g == c); ok_b += (b == c)
    if i < 3:
        print(f"target ({t[0]:7.2f},{t[1]:7.2f}) closest {c}  good-basis {g}  bad-basis {b}")
print(f"found the closest point: good basis {ok_g}/{N}, bad basis {ok_b}/{N}")
```

```powershell
# === Windows PowerShell ===
& $py babai.py
```

```text
good basis: [(5, 1), (-2, 6)]  det = 32
bad  basis: [(4, 20), (5, 33)]  det = 32
target ( 104.21,  -3.52) closest (103, -5)  good-basis (103, -5)  bad-basis (102, -18)
target ( 104.70, -99.62) closest (103, -101)  good-basis (103, -101)  bad-basis (106, -94)
target (  11.00,-108.93) closest (9, -107)  good-basis (9, -107)  bad-basis (12, -100)
found the closest point: good basis 983/1000, bad basis 219/1000
```

난수 시드를 고정했으므로 결과는 누가 실행해도 같다. 목표점은 격자점 근처에 작은 흔들림을 더해 만들었다. 좋은 기저로 반올림하면 1,000번 중 983번 정답을 찾았지만, 나쁜 기저로는 219번에 그쳤다(그림 05-4). 첫 번째 예에서 정답은 $(103, -5)$인데 나쁜 기저는 세로로 13이나 떨어진 $(102, -18)$을 내놓았다.

![기저로 좌표를 반올림하여 가까운 점을 찾는 바바이 방법. 좋은 기저에서는 목표점을 둘러싼 기본 영역이 정사각형에 가까워 반올림한 점이 목표 바로 옆에 있다(1000번 중 983번 정답). 나쁜 기저에서는 기본 영역이 길쭉하여 반올림한 점이 목표에서 멀리 떨어진다(1000번 중 219번 정답).](/assets/img/posts/2026-12-19-pqc-05-babai.svg){: width="860" height="400" }
_그림 05-4. 좋은 기저와 나쁜 기저로 한 바바이 반올림(실측)_

반올림으로 얻는 점은 목표점 근처의 격자점이며, 그 오차는 기저 벡터의 길이로 제한된다. 두 기본 영역의 넓이는 32로 같지만 모양이 다르므로, 길쭉한 기본 영역에서는 반올림한 점이 목표에서 멀어질 수 있다. 이를 정리하면 다음과 같다.

> **[참고] 정리 05.2 (바바이 반올림의 오차 한계)** 기저 $\mathbf{b}_1, \mathbf{b}_2$로 목표점 $\mathbf{t}$에 바바이의 반올림 방법을 적용하여 격자점 $\mathbf{v}$를 얻으면 $\lVert \mathbf{t} - \mathbf{v} \rVert \le \tfrac{1}{2}\left(\lVert \mathbf{b}_1 \rVert + \lVert \mathbf{b}_2 \rVert\right)$이다.
>
> **증명.** $\mathbf{t} = c_1\mathbf{b}_1 + c_2\mathbf{b}_2$로 쓰고 $k_i$를 $c_i$에 가장 가까운 정수라 하면 $\lvert c_i - k_i \rvert \le \tfrac12$이다. $\mathbf{v} = k_1\mathbf{b}_1 + k_2\mathbf{b}_2$이므로 $\mathbf{t} - \mathbf{v} = (c_1 - k_1)\mathbf{b}_1 + (c_2 - k_2)\mathbf{b}_2$이고, **삼각부등식**(triangle inequality) $\lVert \mathbf{x} + \mathbf{y} \rVert \le \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$에 의해
>
> $$\lVert \mathbf{t} - \mathbf{v} \rVert \le \lvert c_1 - k_1 \rvert\,\lVert \mathbf{b}_1 \rVert + \lvert c_2 - k_2 \rvert\,\lVert \mathbf{b}_2 \rVert \le \tfrac12\left(\lVert \mathbf{b}_1 \rVert + \lVert \mathbf{b}_2 \rVert\right)$$
>
> 이다. $\blacksquare$
>
> 좋은 기저에서는 이 한계가 $\tfrac12(\sqrt{26} + \sqrt{40}) \approx 5.7$이지만, 나쁜 기저에서는 $\tfrac12(\sqrt{416} + \sqrt{1114}) \approx 26.9$이다. 실제로 첫 번째 예에서 나쁜 기저가 내놓은 $(102, -18)$은 목표점에서 약 15 떨어져 있다. 이 정리는 상한만 주므로, 좋은 기저라도 언제나 최근접점을 찾는 것은 아니다(1,000번 중 983번).
{: .prompt-info }

여기에서 격자 암호의 기본 아이디어가 나온다. **좋은 기저는 비밀키로 숨기고, 나쁜 기저(또는 그와 같은 정보)만 공개키로 공개한다.** 좋은 기저를 가진 사람만 목표점 근처의 격자점을 효율적으로 찾을 수 있다. 이 발상은 초기 격자 암호인 GGH 암호(Goldreich·Goldwasser·Halevi, 1997)의 것이며, 3절의 LWE 기반 ML-KEM에서는 비밀 벡터 $\mathbf{s}$가 이 '비밀 정보'의 역할을 한다.

## 2.3 [체험] 2차원에서는 기저를 고칠 수 있다 (Windows)

공격자가 나쁜 기저를 좋은 기저로 바꿀 수 있다면 이 아이디어는 무너진다. 2차원에서는 실제로 쉽다. **라그랑주-가우스 축소**(Lagrange-Gauss reduction)는 긴 벡터에서 짧은 벡터의 정수 배를 빼는 일을 더 이상 줄어들지 않을 때까지 반복한다. 정수 배를 빼는 것은 행렬식이 1인 변환이고, 두 벡터의 순서를 바꾸는 것은 행렬식이 $-1$인 변환이므로 정리 05.1에 의해 격자는 그대로 유지된다.

```python
# reduce2d.py : in 2D, a bad basis can be turned back into a good one (Lagrange-Gauss)
def dot(u, v): return u[0]*v[0] + u[1]*v[1]

def reduce(b1, b2):
    step = 0
    while True:
        if dot(b1, b1) > dot(b2, b2):
            b1, b2 = b2, b1
        mu = round(dot(b1, b2) / dot(b1, b1))       # how many b1's fit into b2
        if mu == 0:
            return b1, b2
        b2 = (b2[0] - mu*b1[0], b2[1] - mu*b1[1])
        step += 1
        print(f"step {step}: subtract {mu} x {b1} -> new vector {b2}")

b1, b2 = reduce((4, 20), (5, 33))
print(f"reduced basis: {b1}, {b2}  lengths^2 = {dot(b1, b1)}, {dot(b2, b2)}")
```

```powershell
# === Windows PowerShell ===
& $py reduce2d.py
```

```text
step 1: subtract 2 x (4, 20) -> new vector (-3, -7)
step 2: subtract -3 x (-3, -7) -> new vector (-5, -1)
step 3: subtract 1 x (-5, -1) -> new vector (2, -6)
reduced basis: (-5, -1), (2, -6)  lengths^2 = 26, 40
```

3단계 만에 나쁜 기저 $(4, 20), (5, 33)$이 $(-5, -1), (2, -6)$으로 바뀌었다(그림 05-5). 이것은 원래의 좋은 기저 $(5, 1), (-2, 6)$에 $-1$을 곱한 것과 같다. 2차원에서는 라그랑주-가우스 축소가 끝났을 때의 짧은 쪽 벡터가 그 격자의 최단 벡터임이 알려져 있다.

![2차원에서는 기저를 쉽게 고칠 수 있지만 고차원에서는 그렇지 않다. 나쁜 기저 (4,20), (5,33)이 세 단계 만에 좋은 기저 (-5,-1), (2,-6)으로 바뀐다. 2차원에서는 몇 단계로 최단 벡터를 찾지만, 768차원에서는 LLL 같은 알려진 알고리즘이 근사해만 주며 정확한 답에 드는 시간은 차원에 대해 지수적이다.](/assets/img/posts/2026-12-19-pqc-05-reduce-dim.svg){: width="860" height="330" }
_그림 05-5. 2차원 기저 축소와 고차원의 어려움_

고차원에서도 이 아이디어를 일반화한 **LLL 알고리즘**(Lenstra-Lenstra-Lovász, 1982)과 그 개량판이 있다. LLL 알고리즘은 다항 시간에 동작하지만, 최단 벡터 길이의 최대 $2^{(n-1)/2}$배($n$은 차원)까지인 벡터, 즉 근사 SVP의 해만 보장한다(정의 05.3). 수백 차원에서 암호를 깨는 데 필요한 만큼 짧은 벡터를 찾으려면, 알려진 알고리즘으로는 지수적인 시간이 든다. 격자 암호는 바로 이 간극에 기대며, 차원을 키울수록 공격 비용이 빠르게 커진다.

---

# 3. 오류 있는 학습(LWE) 문제

## 3.1 [이론] 작은 오차가 섞인 연립방정식

격자 문제를 암호로 쓰기 좋게 바꾼 것이 2005년 레게브(Oded Regev)가 제안한 **오류 있는 학습**(Learning With Errors, LWE) 문제이다. 먼저 **모듈러 연산**(modular arithmetic)을 떠올리자. $a \bmod q$는 $a$를 $q$로 나눈 나머지이며, 12시가 곧 0시이듯 값이 $0$부터 $q-1$ 사이에서 돈다(01편).

비밀 벡터 $\mathbf{s} = (s_1, s_2)$를 정하고 다음과 같은 연립방정식을 생각하자.

$$3s_1 + 5s_2 \equiv 4 \pmod{17}, \qquad 7s_1 + 2s_2 \equiv 9 \pmod{17}$$

미지수가 2개이고 식이 2개이므로, 중학교의 가감법을 체계화한 **가우스 소거법**(Gaussian elimination)으로 바로 풀린다. 이제 각 식에 $-1, 0, 1$ 중 하나인 작은 **오차**(error) $e_1, e_2$를 몰래 더해 보자.

$$3s_1 + 5s_2 + e_1 \equiv 4 \pmod{17}, \qquad 7s_1 + 2s_2 + e_2 \equiv 9 \pmod{17}$$

오른쪽 값 4와 9는 그대로 두었다. 즉 공개되는 값에는 알려지지 않은 오차가 섞여 있다.

오차가 무엇인지 모르면 이 연립방정식은 어려워진다. 다만 이 작은 예에는 다른 결함이 있다. 식과 미지수의 수가 같으므로 오차 조합 9가지마다 해가 하나씩 나오고, 그중 어느 것이 진짜 비밀인지 정할 수 없다. 실제 LWE는 식의 수 $m$을 미지수의 수 $n$보다 많이 두어 비밀이 (높은 확률로) 하나로 정해지게 하고, 미지수를 수백 개로 늘려 오차 조합을 모두 시도하는 방법을 불가능하게 만든다. 일반적으로 공개 행렬 $A$, 비밀 벡터 $\mathbf{s}$, 작은 오차 벡터 $\mathbf{e}$에 대해

$$\mathbf{b} = A\mathbf{s} + \mathbf{e} \pmod{q}$$

를 계산하고(여기서 $A\mathbf{s}$는 위의 $3s_1+5s_2$처럼 $A$의 각 행과 $\mathbf{s}$를 곱해 더한 값을 세로로 모은 벡터이다) $(A, \mathbf{b})$만 공개했을 때, 여기서 $\mathbf{s}$를 찾는 문제가 LWE이다. 비유하면 '조금씩 틀린 답이 섞인 시험지 여러 장'을 보고 정답지를 복원하는 문제이다(그림 05-6). 정확한 정의는 다음과 같다.

> **정의 05.4 (LWE 문제)** 정수 $n, m, q$와, 절댓값이 작은 정수를 주로 내는 **오차 분포**(error distribution) $\chi$가 주어졌다고 하자. 비밀 벡터 $\mathbf{s} \in \mathbb{Z}_q^n$에 대해, 성분을 $\mathbb{Z}_q = \lbrace 0, 1, \dots, q-1 \rbrace$에서 균등하게(모든 값을 같은 확률로) 뽑은 $m\times n$ 행렬 $A$와 성분을 $\chi$에서 뽑은 오차 벡터 $\mathbf{e}$로 $\mathbf{b} = A\mathbf{s} + \mathbf{e} \bmod q$를 만든다. $(A, \mathbf{b})$에서 $\mathbf{s}$를 찾는 문제를 **탐색 LWE**(search LWE) 문제, $(A, \mathbf{b})$를 균등한 무작위 쌍과 구별하는 문제를 **결정 LWE**(decision LWE) 문제라 한다. 표준적인 정의에서 $\mathbf{s}$는 $\mathbb{Z}_q^n$에서 균등하게 뽑는다. ML-KEM처럼 $\mathbf{s}$도 $\chi$에서 뽑아 계수가 작은 경우(작은 비밀 LWE, 정규형 LWE)도 표준 LWE와 같은 정도로 어렵다는 것이 알려져 있다(Applebaum 외, 2009).

두 형태는 적절한 조건(예: $q$가 차원에 대해 다항 크기인 소수)에서 서로 환원됨이 알려져 있으며(Regev, 2005), 암호의 안전성 논증에는 주로 결정 LWE가 쓰인다.

![오류 있는 학습(LWE) 문제. 오차가 없으면 3s1+5s2≡4, 7s1+2s2≡9 (mod 17) 같은 연립방정식은 가우스 소거법으로 바로 풀린다. 작은 오차 e를 더하면 어려운 문제가 된다. 행렬로 쓰면 b=A·s+e (mod q)이고, A와 b는 공개, s와 e는 비공개이다.](/assets/img/posts/2026-12-19-pqc-05-lwe-idea.svg){: width="860" height="360" }
_그림 05-6. 오류 있는 학습(LWE) 문제_

LWE는 다음과 같이 격자와 연결된다. $A\mathbf{s}$ 꼴의 벡터에 $q$의 정수 배를 더한 점들, 즉 $\lbrace A\mathbf{s} + q\mathbf{z} : \mathbf{s} \in \mathbb{Z}^n,\ \mathbf{z} \in \mathbb{Z}^m \rbrace$은 하나의 격자를 이룬다. $\mathbf{b}$는 그 격자점 $A\mathbf{s}$에 작은 오차 $\mathbf{e}$만큼 떨어진 점이므로, $\mathbf{b}$에서 $\mathbf{s}$를 찾는 일은 **$\mathbf{b}$에 가장 가까운 격자점을 찾는 최근접 벡터 문제**, 그중에서도 목표점이 격자에 아주 가깝다는 조건이 붙은 특수한 경우로 볼 수 있다. 레게브는 LWE를 효율적으로 풀 수 있다면 최악의 경우의 근사 격자 문제(근사 SVP 등)도 양자 알고리즘으로 효율적으로 풀 수 있음을 증명하였다. 즉 무작위로 만든 LWE 문제의 어려움이 가장 어려운 격자 문제의 어려움으로 뒷받침된다. 다만 이 환원은 오차 분포와 $q$에 조건을 두므로, ML-KEM 같은 실제 파라미터의 안전성은 이 환원보다는 알려진 최선의 공격에 드는 비용을 추정하여 정한다.

## 3.2 [체험] 작은 오차가 소거법을 무너뜨린다 (Windows)

미지수 4개, 식 4개, $q = 97$인 연립방정식을 만들어, 오차 없이 풀 때와 오차 $\pm 1$을 넣고 풀 때를 비교한다.

```python
# lwe_solve.py : linear equations mod q are easy -- until we add small errors
import random
q, n = 97, 4
random.seed(3)
s = [random.randrange(q) for _ in range(n)]           # the secret

def solve_mod(A, b):
    # Gaussian elimination mod a prime q
    M = [row[:] + [bi] for row, bi in zip(A, b)]
    for col in range(n):
        piv = next(r for r in range(col, n) if M[r][col] % q)
        M[col], M[piv] = M[piv], M[col]
        inv = pow(M[col][col], -1, q)
        M[col] = [x * inv % q for x in M[col]]
        for r in range(n):
            if r != col and M[r][col]:
                f = M[r][col]
                M[r] = [(x - f * y) % q for x, y in zip(M[r], M[col])]
    return [M[r][n] for r in range(n)]

A = [[random.randrange(q) for _ in range(n)] for _ in range(n)]
b_exact = [sum(a*x for a, x in zip(row, s)) % q for row in A]
e = [random.choice([-1, 0, 1]) for _ in range(n)]
b_noisy = [(bi + ei) % q for bi, ei in zip(b_exact, e)]

print(f"secret s           : {s}")
print(f"errors e           : {e}")
print(f"solved without e   : {solve_mod(A, b_exact)}")
print(f"solved with e      : {solve_mod(A, b_noisy)}")
```

```powershell
# === Windows PowerShell ===
& $py lwe_solve.py
```

```text
secret s           : [30, 75, 69, 16]
errors e           : [1, 0, 0, 1]
solved without e   : [30, 75, 69, 16]
solved with e      : [86, 91, 82, 78]
```

오차가 없을 때는 비밀 $[30, 75, 69, 16]$을 정확히 복구하였다. 그러나 두 식에 $+1$씩만 더했는데도 결과는 $[86, 91, 82, 78]$로 비밀과 전혀 닮지 않았다(그림 05-7). 식과 미지수의 수가 같고 $A$가 역행렬을 가지므로, 오차가 있는 연립방정식의 해는 $\mathbf{s} + A^{-1}\mathbf{e} \bmod q$이다. $A^{-1}$의 성분은 보통 $0$부터 $96$ 사이의 큰 수이므로, 작은 $\mathbf{e}$를 곱해도 $A^{-1}\mathbf{e}$는 무작위 벡터처럼 보인다. 소거 과정에서 오차가 큰 계수와 곱해지고 더해지는 것이 바로 이 현상이다.

![같은 연립방정식을 오차 없이 풀면 비밀 [30, 75, 69, 16]을 정확히 복구하지만, 오차 ±1을 넣고 풀면 [86, 91, 82, 78]이라는 전혀 다른 값이 나온다. 소거 과정에서 오차가 곱해지고 더해져 크게 불어나기 때문이다.](/assets/img/posts/2026-12-19-pqc-05-elim-noise.svg){: width="860" height="300" }
_그림 05-7. 오차가 가우스 소거법에 미치는 영향(실측)_

## 3.3 [이론] LWE로 비트 하나를 암호화하기

LWE를 이용하면 공개키 암호를 만들 수 있다. 레게브가 제안한 방식을 단순화하면 다음과 같다(그림 05-8).

1. **키 생성**(밥): 비밀키 $\mathbf{s}$를 정하고, 무작위 행렬 $A$와 작은 오차 $\mathbf{e}$로 $\mathbf{b} = A\mathbf{s} + \mathbf{e}$를 계산한다. 공개키는 $(A, \mathbf{b})$, 즉 '오차가 섞인 방정식 여러 개'이다.
2. **암호화**(앨리스): 공개된 방정식 가운데 몇 개를 무작위로 골라 더한다. 각 방정식을 넣을지 동전 던지기로 정하므로, 방정식이 32개이면 평균 16개가 골라진다. 고른 행들의 합을 $\mathbf{u} = \sum \mathbf{a}_i$, 오른쪽 값의 합을 $v = \sum b_i$라 한다. 보낼 비트가 1이면 $v$에 $\lfloor q/2 \rfloor$를 더한다. 암호문은 $(\mathbf{u}, v)$이다.
3. **복호화**(밥): $d = v - \mathbf{u}\cdot\mathbf{s} \bmod q$를 계산하여(여기서 $\mathbf{u}\cdot\mathbf{s}$는 **내적**(dot product), 즉 대응하는 성분끼리 곱해 모두 더한 값이다), $d$가 $0$ 근처면 0, $q/2$ 근처면 1로 판정한다.

![LWE로 비트 하나를 암호화하는 Regev 방식. ① 키 생성에서 밥은 비밀키 s와 공개키 (A, b=A·s+e)를 만든다. ② 암호화에서 앨리스는 방정식 몇 개를 무작위로 골라 더하고 비트가 1이면 v에 q/2를 더한다. ③ 복호화에서 밥은 d=v-u·s를 계산하여 0 근처면 0, q/2 근처면 1로 판정한다. 골라 더해도 각 방정식의 구조가 유지되므로 v-u·s에는 오차의 합과 비트·q/2만 남는다.](/assets/img/posts/2026-12-19-pqc-05-regev-flow.svg){: width="860" height="420" }
_그림 05-8. LWE를 이용한 비트 암호화(Regev 방식)_

복호화가 가능한 이유는 다음과 같다. 각 방정식이 $b_i = \mathbf{a}_i\cdot\mathbf{s} + e_i$이므로, 골라 더해도 $\sum b_i = (\sum \mathbf{a}_i)\cdot\mathbf{s} + \sum e_i$라는 구조가 그대로 남는다. 그래서 비밀키 $\mathbf{s}$를 아는 밥은 $\mathbf{u}\cdot\mathbf{s}$를 빼서 '오차의 합 + 비트·$q/2$'만 남길 수 있다. 반면 결정 LWE가 어렵다면 공개키 $(A, \mathbf{b})$는 무작위 쌍과 구별되지 않으며, 공개 방정식의 수 $m$이 충분히 크면 $\mathbf{s}$를 모르는 공격자에게 암호문 $(\mathbf{u}, v)$도 무작위 쌍과 구별되지 않는다(Regev, 2005). 3.4절 실습의 $m = 32$는 이 조건을 만족하기에는 작은 원리 확인용 값이다.

![복호화는 원 위에서 0과 q/2 중 어디에 가까운가를 판정하는 일이다. q/4와 3q/4를 잇는 선의 위쪽 절반(0 주변)은 0으로, 아래쪽 절반(q/2 주변)은 1로 판정한다. 실측한 d 값(q=257, E=2)은 비트 0일 때 1, 6, 9, 8, 비트 1일 때 129, 138, 136, 136으로 모두 올바른 영역 안에 들어왔다.](/assets/img/posts/2026-12-19-pqc-05-decrypt-circle.svg){: width="860" height="380" }
_그림 05-9. 원 위에서의 복호 판정_

모듈러 연산의 값은 시계처럼 원을 따라 돈다(그림 05-9). 따라서 $q-1$은 $0$의 바로 옆(즉 $-1$)이다. 오차의 합이 작으면 $d$는 비트에 해당하는 영역 안에 머물지만, 오차의 합이 $q/4$ 정도를 넘으면 반대 영역으로 넘어가 복호화가 틀린다.

> **[참고] 정리 05.3 (복호가 올바를 조건)** 암호화에 쓴 행들의 집합을 $S$라 하고 오차의 합을 $E_S = \sum_{i\in S} e_i$라 하자. $q = 257$이고 판정 규칙이 "$64 < d < 192$이면 1, 아니면 0"일 때, $\lvert E_S \rvert \le 63$이면 복호 결과는 보낸 비트와 언제나 같다.
>
> **증명.** 보낸 비트를 $\mu \in \lbrace 0, 1 \rbrace$라 하자($m$은 공개 방정식의 수를 나타내므로 비트는 $\mu$로 쓴다). 그러면
>
> $$v - \mathbf{u}\cdot\mathbf{s} = \sum_{i\in S} b_i + \mu\lfloor q/2\rfloor - \left(\sum_{i\in S}\mathbf{a}_i\right)\cdot\mathbf{s} = \sum_{i\in S}(b_i - \mathbf{a}_i\cdot\mathbf{s}) + 128\mu = E_S + 128\mu$$
>
> 이다($\lfloor 257/2 \rfloor = 128$). 따라서 $d \equiv E_S + 128\mu \pmod{257}$이다.
>
> - $\mu = 0$이면 $d \equiv E_S$이다. $0 \le E_S \le 63$이면 $d = E_S \le 63$이고, $-63 \le E_S < 0$이면 $d = 257 + E_S \ge 194$이다. 어느 경우든 $64 < d < 192$가 아니므로 0으로 올바르게 판정한다.
> - $\mu = 1$이면 $d = 128 + E_S$이고, $-63 \le E_S \le 63$에서 $65 \le d \le 191$이므로 1로 올바르게 판정한다. $\blacksquare$
>
> 한계 63은 더 늘릴 수 없다. $\mu = 1$이고 $E_S = 64$이면 $d = 192$가 되어 0으로 잘못 판정되기 때문이다.
>
> **따름정리 05.4 (최악의 경우의 오차 한계)** 각 오차가 $-E$ 이상 $E$ 이하의 정수이고 공개 방정식이 32개일 때, $E \le 1$이면 복호는 어떤 경우에도 틀리지 않는다.
>
> **증명.** $\lvert S \rvert \le 32$이므로 $\lvert E_S\rvert \le \sum_{i\in S} \lvert e_i \rvert \le 32E \le 32$이다. $32 \le 63$이므로 정리 05.3에 의해 복호는 올바르다. $E = 2$이면 최악의 경우 $\lvert E_S \rvert$가 $64$가 될 수 있으므로, 이 방법으로 보장되는 범위는 $E \le 1$이다. $\blacksquare$
>
> **따름정리 05.5 (복호 실패 확률, 어림)** 위의 조건에서 $E = 16$이면 복호 실패 확률은 약 10%로 어림된다.
>
> **어림 계산.** 실제로는 오차의 부호가 섞여 서로 상쇄되므로 $E_S$는 최악의 경우보다 훨씬 작다. **분산**(variance)은 값이 평균에서 얼마나 퍼져 있는지를 나타내는 양(평균과의 차이의 제곱의 평균)이고, 그 제곱근이 **표준편차**(standard deviation)이다. $-E$부터 $E$까지의 정수 $2E+1$개가 같은 확률로 나오면 평균은 0이고, 분산은 $\frac{2}{2E+1}\sum_{j=1}^{E} j^2 = \frac{2}{2E+1}\cdot\frac{E(E+1)(2E+1)}{6} = \frac{E(E+1)}{3}$이다. $S$에는 평균 16개의 행이 들어가고 각 오차의 평균이 0이므로, $E_S$의 분산은 $16\cdot\frac{E(E+1)}{3}$이다. $E = 16$이면 분산은 약 1,451, 표준편차는 약 38이다. 많은 작은 값의 합은 근사적으로 종 모양의 **정규분포**(normal distribution)를 따르는데, $63/38 \approx 1.65$이고 정규분포에서 평균으로부터 1.65 표준편차 넘게 벗어날 확률은 양쪽을 합쳐 약 10%이다. 따라서 $\lvert E_S\rvert > 63$일 확률, 곧 복호 실패 확률은 약 10%로 어림된다. 정규분포 근사와 실패 경계(비트 값에 따라 64 또는 65 부근)를 단순화하였으므로 이 값은 어림값이다.
{: .prompt-info }

## 3.4 [체험] 오차를 키우면 복호화가 실패하는 지점 찾기 (Windows)

$q = 257$, 비밀 길이 $n = 16$, 공개 방정식 $m = 32$개로 위의 방식을 구현하고, 오차의 범위 $E$를 키워 가며 복호화 실패율을 측정한다. 이 실습의 파라미터($n = 16$)는 원리 확인용이며 안전하지 않다.

```python
# regev.py : encrypt one bit with LWE (Regev 2005), then make the errors bigger
# usage: python regev.py ERROR_BOUND      (errors are random integers in [-E, E])
import random, sys

q, n, m = 257, 16, 32            # modulus, secret length, number of public samples
E = int(sys.argv[1]) if len(sys.argv) > 1 else 2
random.seed(2026)

def keygen():
    s = [random.randrange(q) for _ in range(n)]                      # secret key
    A = [[random.randrange(q) for _ in range(n)] for _ in range(m)]
    e = [random.randint(-E, E) for _ in range(m)]
    b = [(sum(x*y for x, y in zip(row, s)) + ei) % q for row, ei in zip(A, e)]
    return s, (A, b)                                                  # public key = (A, b)

def encrypt(pk, bit):
    A, b = pk
    S = [i for i in range(m) if random.random() < 0.5]               # random subset of rows
    u = [sum(A[i][j] for i in S) % q for j in range(n)]
    v = (sum(b[i] for i in S) + bit * (q // 2)) % q
    return u, v

def decrypt(s, ct):
    u, v = ct
    d = (v - sum(x*y for x, y in zip(u, s))) % q                     # = (sum of errors) + bit*q/2
    return 1 if q // 4 < d < 3 * q // 4 else 0, d

s, pk = keygen()
msg = [1, 0, 1, 1, 0, 0, 1, 0]
out = []
for bit in msg:
    r, d = decrypt(s, encrypt(pk, bit))
    out.append(r)
    print(f"bit {bit} -> d = {d:3d} -> decrypted {r}")
print(f"message  {msg}\nresult   {out}\n")

print(" E  | decryption errors (2000 tries, new key each time)")
for EB in (2, 4, 6, 8, 10, 12, 14, 16, 20, 24):
    E = EB
    random.seed(EB)
    bad = 0
    for _ in range(2000):
        s, pk = keygen()
        bit = random.randrange(2)
        bad += decrypt(s, encrypt(pk, bit))[0] != bit
    print(f" {EB:2d} | {bad:5d}  ({bad/20:5.1f}%)")
```

```powershell
# === Windows PowerShell ===
& $py regev.py 2
```

```text
bit 1 -> d = 129 -> decrypted 1
bit 0 -> d =   1 -> decrypted 0
bit 1 -> d = 138 -> decrypted 1
bit 1 -> d = 136 -> decrypted 1
bit 0 -> d =   6 -> decrypted 0
bit 0 -> d =   9 -> decrypted 0
bit 1 -> d = 136 -> decrypted 1
bit 0 -> d =   8 -> decrypted 0
message  [1, 0, 1, 1, 0, 0, 1, 0]
result   [1, 0, 1, 1, 0, 0, 1, 0]

 E  | decryption errors (2000 tries, new key each time)
  2 |     0  (  0.0%)
  4 |     0  (  0.0%)
  6 |     0  (  0.0%)
  8 |     3  (  0.1%)
 10 |    28  (  1.4%)
 12 |    47  (  2.4%)
 14 |   104  (  5.2%)
 16 |   205  ( 10.2%)
 20 |   336  ( 16.8%)
 24 |   521  ( 26.1%)
```

시드를 고정했으므로 결과는 누가 실행해도 같다. $E = 2$일 때 8비트 메시지가 그대로 복원되었고, 비트 0의 $d$는 1~9, 비트 1의 $d$는 129~138로 각각 $0$과 $128$ 근처에 모였다. 따름정리 05.4는 $E \le 1$일 때만 '절대 실패하지 않음'을 보장하지만, 실제로는 $E = 6$까지도 2,000번 중 실패가 없었다. 오차의 부호가 서로 상쇄되기 때문이다. $E = 16$에서의 실패율 10.2%는 따름정리 05.5의 어림값(약 10%)과 잘 맞는다(그림 05-10).

![오차를 키우면 복호화가 실패하기 시작한다. q=257에서 오차의 범위 E가 2, 4, 6일 때 실패 0%, 8일 때 0.1%, 10일 때 1.4%, 12일 때 2.4%, 14일 때 5.2%, 16일 때 10.2%, 20일 때 16.8%, 24일 때 26.1%이다.](/assets/img/posts/2026-12-19-pqc-05-error-sweep.svg){: width="860" height="380" }
_그림 05-10. 오차 범위에 따른 복호 실패율(실측)_

이 그래프는 격자 암호 설계의 핵심적인 **균형**(trade-off)을 보여 준다. 오차가 클수록 LWE 문제는 어려워져 안전성이 높아지지만, 복호화 실패도 늘어난다. 실제 ML-KEM은 $q$, 차원, 오차 분포를 정교하게 골라, FIPS 203이 제시하는 ML-KEM-768의 역캡슐화 실패 확률이 $2^{-164.8}$이다(FIPS 203 표 1, 06편 2.1절). 이는 실제로 관측될 수 없을 만큼 작은 확률이다.

---

# 4. 다항식으로 키를 줄이기: Ring-LWE와 Module-LWE

## 4.1 [이론] 일반 LWE의 문제: 공개키가 너무 크다

일반 LWE에서는 공개 행렬 $A$의 성분을 모두 전달해야 한다. 차원이 768이면 $768 \times 768 = 589{,}824$개의 수가 필요하고, 수 하나를 12비트로 저장해도 약 88만 바이트가 된다. 키 설정 한 번에 이만큼을 주고받는 것은 비현실적이다. 물론 일반 LWE도 시드로 $A$를 만들 수 있지만(FrodoKEM이 이 방식이다), 행렬 곱셈의 계산량이 차원의 제곱에 비례하고, 공개키도 FrodoKEM-640이 9,616바이트로 ML-KEM-512(800바이트)의 약 12배이다.

해결책은 행렬 대신 **다항식**(polynomial)을 쓰는 것이다. 다항식 하나가 특별한 구조를 가진 행렬 하나의 역할을 하도록 만들면, 저장해야 할 수가 크게 줄어든다.

## 4.2 [이론] 다항식 환 $\mathbb{Z}_q[x]/(x^n + 1)$

> **정의 05.5 (다항식 환)** $n$이 2의 거듭제곱일 때, 계수가 $\mathbb{Z}_q$의 원소이고 차수가 $n-1$ 이하인 다항식 전체에 계수별 덧셈과 '$x^n = -1$로 바꾸어 정리하는' 곱셈을 준 대수 구조를 **다항식 환**(polynomial ring) $R_q = \mathbb{Z}_q[x]/(x^n + 1)$이라 한다.

여기서 **환**(ring)은 덧셈·뺄셈·곱셈이 정의되고 결합법칙·분배법칙 같은 정수의 계산 규칙이 성립하는 집합을 말하며, $R_q$에서는 곱셈의 교환법칙도 성립한다. ML-KEM은 $n = 256$, $q = 3329$인 환을 쓴다. 덧셈은 같은 차수의 계수끼리 더하면 된다. 곱셈은 보통의 다항식 곱셈을 한 뒤 다음 두 규칙으로 정리한다.

1. 계수는 $q$로 나눈 나머지로 바꾼다.
2. 차수가 $n$ 이상인 항이 생기면 $x^n = -1$로 바꾸어 접어 넣는다. 예를 들어 $n = 4$이면 $x^4 = -1$, $x^5 = -x$이다(그림 05-11).

![다항식 환에서의 곱셈. n=4일 때 x의 0제곱부터 3제곱까지만 사용하고, 넘친 x의 4제곱은 -1로 바뀌어 부호를 바꾼 채 맨 앞으로 돌아온다. 예로 (1+2x)·x³ = x³+2x⁴ = x³-2 ≡ 15+x³ (mod 17)이다.](/assets/img/posts/2026-12-19-pqc-05-ring-wrap.svg){: width="860" height="330" }
_그림 05-11. 다항식 환에서의 곱셈과 반순환 구조_

넘친 항이 부호를 바꾸어 앞으로 돌아오는 이 구조를 **반순환**(negacyclic)이라 한다. 덕분에 다항식 곱셈 결과의 차수가 늘 $n-1$ 이하로 유지된다.

## 4.3 [체험] 다항식 곱셈과 '숨은 행렬' 확인하기 (Windows)

$q = 17$, $n = 4$인 작은 환에서 곱셈을 직접 계산하고, 다항식 $a$를 곱하는 일을 행렬로 나타내 본다. 마지막으로 ML-KEM-768 규모에서 공개 행렬을 저장하는 데 필요한 크기를 비교한다.

```python
# ring.py : multiplying polynomials in Z_q[x]/(x^n + 1), the ring used by ML-KEM
q, n = 17, 4

def polymul(a, b):
    # schoolbook product, then fold x^n = -1 back into the low terms
    c = [0] * n
    for i in range(n):
        for j in range(n):
            k = i + j
            if k < n:
                c[k] = (c[k] + a[i] * b[j]) % q
            else:
                c[k - n] = (c[k - n] - a[i] * b[j]) % q     # x^(n+t) = -x^t
    return c

def show(p): return " + ".join(f"{c}x^{i}" if i else f"{c}" for i, c in enumerate(p))

a = [1, 2, 0, 0]          # 1 + 2x
x3 = [0, 0, 0, 1]         # x^3
print(f"a        = {show(a)}")
print(f"a * x^3  = {show(polymul(a, x3))}     (2x^4 = -2 -> 15 mod 17)")

# one ring element acts like a whole n x n matrix ("negacyclic" matrix)
a = [3, 1, 4, 1]
cols = [polymul(a, [1 if i == j else 0 for i in range(n)]) for j in range(n)]
print("matrix of 'multiply by a = 3 + x + 4x^2 + x^3':")
for r in range(n):
    print("   " + " ".join(f"{cols[c][r]:3d}" for c in range(n)))

# storage: plain LWE public matrix vs Module-LWE (ML-KEM-768: k=3, n=256, q=3329, 12 bits each)
dim = 768
plain = dim * dim * 12 // 8
module = 3 * 3 * 256 * 12 // 8
print(f"public matrix, plain LWE  {dim}x{dim} numbers : {plain:,} bytes")
print(f"public matrix, Module-LWE 3x3 polynomials : {module:,} bytes (ML-KEM sends only a 32-byte seed)")
```

```powershell
# === Windows PowerShell ===
& $py ring.py
```

```text
a        = 1 + 2x^1 + 0x^2 + 0x^3
a * x^3  = 15 + 0x^1 + 0x^2 + 1x^3     (2x^4 = -2 -> 15 mod 17)
matrix of 'multiply by a = 3 + x + 4x^2 + x^3':
     3  16  13  16
     1   3  16  13
     4   1   3  16
     1   4   1   3
public matrix, plain LWE  768x768 numbers : 884,736 bytes
public matrix, Module-LWE 3x3 polynomials : 3,456 bytes (ML-KEM sends only a 32-byte seed)
```

$(1 + 2x)\cdot x^3 = x^3 + 2x^4 = x^3 - 2$이고, $-2 \equiv 15 \pmod{17}$이므로 결과는 $15 + x^3$이다. 다항식 $a = 3 + x + 4x^2 + x^3$을 곱하는 일을 행렬로 쓰면, 첫 열은 $a$의 계수 $(3, 1, 4, 1)$이고 다음 열부터는 한 칸씩 아래로 밀리면서 맨 아래에서 넘친 값이 맨 위로 올라오고 부호가 바뀐다($-1 \equiv 16$, $-4 \equiv 13$). 즉 $4\times 4$ 행렬의 16개 성분이 실제로는 4개의 수로 결정된다(그림 05-12).

![다항식 하나가 행렬 하나의 역할을 한다. a=3+x+4x²+x³를 곱하는 4×4 행렬은 첫 열 (3,1,4,1)을 한 칸씩 밀고 넘어간 값의 부호를 바꾼 것이다. 공개 행렬 A의 저장 크기는 일반 LWE 768×768이 884,736 B, Module-LWE 3×3 다항식이 3,456 B이며, ML-KEM이 실제로 전송하는 것은 32 B 시드이다.](/assets/img/posts/2026-12-19-pqc-05-matrix-size.svg){: width="860" height="380" }
_그림 05-12. 다항식이 나타내는 행렬과 공개 행렬의 저장 크기_

ML-KEM-768 규모에서 공개 행렬은 일반 LWE로 884,736바이트, 다항식을 쓰면 3,456바이트이다. 실제 ML-KEM은 여기서 한 걸음 더 나아가, 행렬 $A$ 자체를 보내지 않고 32바이트 **시드**(seed)만 보낸다. 받는 쪽은 이 시드를 **확장 가능 출력 함수**(eXtendable-Output Function, XOF)인 SHAKE128에 넣어 원하는 만큼 출력을 뽑아 같은 $A$를 다시 만들어 쓴다(06편).

## 4.4 [이론] LWE에서 ML-KEM까지

다항식을 쓰는 방식에는 두 단계가 있다(그림 05-13). 먼저 정의를 정리한다.

> **정의 05.6 (Module-LWE와 Ring-LWE)** 정의 05.4에서 $\mathbb{Z}_q$의 수 대신 환 $R_q$의 다항식을 쓴 문제를 **Module-LWE**(모듈 LWE) 문제라 한다. 즉 공개 행렬 $\mathbf{A}$는 $R_q$의 원소로 이루어진 행렬(ML-KEM에서는 $k\times k$), 비밀 $\mathbf{s}$와 오차 $\mathbf{e}$는 계수가 작은 다항식 $k$개로 이루어진 벡터이며, $(\mathbf{A}, \mathbf{t} = \mathbf{A}\mathbf{s} + \mathbf{e})$에서 $\mathbf{s}$를 찾거나 $(\mathbf{A}, \mathbf{t})$를 균등한 무작위 쌍과 구별하는 문제이다. $k = 1$인 경우를 **Ring-LWE**라 한다.

- **Ring-LWE**(Lyubashevsky·Peikert·Regev, 2010): 행렬 전체를 다항식 하나로 바꾼다. 가장 작고 빠르지만 대수적 구조가 많아, 그 구조를 이용한 공격이 나올 여지를 걱정하는 시각도 있다.
- **Module-LWE**(2012년 이후, Brakerski·Gentry·Vaikuntanathan 2012, Langlois·Stehlé 2015): 다항식들로 이루어진 작은 $k\times k$ 행렬을 쓴다. 일반 LWE와 Ring-LWE의 중간으로, $k$를 바꾸는 것만으로 보안 강도를 조절할 수 있다.

![LWE에서 ML-KEM과 ML-DSA까지. LWE(숫자 벡터와 행렬, Regev 2005)에서 Ring-LWE(다항식 하나, 2010), Module-LWE(다항식의 k×k 행렬, 2012~)로 발전하였다. ML-KEM(FIPS 203)은 n=256, q=3329, k=2,3,4로 ML-KEM-512, 768, 1024가 되고, ML-DSA(FIPS 204)는 Module-LWE와 Module-SIS를 쓴다. ML-KEM-768의 768은 k×n=3×256으로 숨은 격자의 차원이다.](/assets/img/posts/2026-12-19-pqc-05-family.svg){: width="860" height="340" }
_그림 05-13. LWE에서 ML-KEM·ML-DSA까지_

ML-KEM은 Module-LWE를 사용하며 $n = 256$, $q = 3329$를 고정하고 주로 $k$를 바꾼다. 오차 분포와 암호문 압축의 파라미터도 세트마다 조금씩 다른데, 이는 06편 2.6절에서 다룬다. 이름의 숫자는 $k\times n$, 즉 숨은 격자의 차원이다(표 05-2). 보안 범주는 NIST가 정한 안전성 등급으로, 범주 1·3·5는 공격 비용이 각각 AES-128·192·256의 키 전수 탐색 이상이라는 뜻이다(04편).

**표 05-2.** ML-KEM의 파라미터 세트와 숨은 격자의 차원(FIPS 203)

| 파라미터 세트 | $k$ | 차원 $k\times n$ | 보안 범주 |
|---|---|---|---|
| ML-KEM-512 | 2 | 512 | 1 |
| ML-KEM-768 | 3 | 768 | 3 |
| ML-KEM-1024 | 4 | 1024 | 5 |

전자서명 ML-DSA도 Module-LWE와, **짧은 정수 해**(Short Integer Solution, SIS) 문제의 모듈 버전인 Module-SIS에 기반한다(08편). SIS는 $A\mathbf{x} \equiv \mathbf{0} \pmod q$를 만족하는, 영벡터가 아니고 성분이 작은 정수 벡터 $\mathbf{x}$를 찾는 문제이다.

## 4.5 [이론] 쇼어 알고리즘은 왜 격자에 통하지 않는가

02편에서 보았듯이 쇼어 알고리즘은 $a^x \bmod N$처럼 **주기**를 가진 구조에서 양자 푸리에 변환으로 그 주기를 찾아낸다. RSA와 타원곡선 암호가 깨지는 것은 이들 문제에 그런 주기 구조가 숨어 있기 때문이다.

격자 문제와 LWE에서는 쇼어 알고리즘이 이용할 만한 주기 구조가 알려져 있지 않으며, 오차가 규칙성을 흐트러뜨린다. 수십 년 동안 고전·양자 연구자가 공격했지만, 알려진 최선의 양자 공격도 고전 공격의 지수적 비용을 조금 줄이는 정도에 그친다(그림 05-14).

![쇼어 알고리즘이 격자 문제에 통하지 않는 이유. RSA와 ECC는 a^x mod N처럼 숨은 주기가 있는 문제라서 양자 푸리에 변환으로 다항 시간에 풀린다. 격자와 LWE는 이용할 만한 주기 구조가 알려져 있지 않고 오차가 규칙성을 흐트러뜨려, 알려진 최선의 양자 공격도 고전 공격보다 약간 빠를 뿐이다. 다만 이것은 증명이 아니라 경험적 근거이다.](/assets/img/posts/2026-12-19-pqc-05-why-hard.svg){: width="860" height="320" }
_그림 05-14. 쇼어 알고리즘이 격자 문제에 통하지 않는 이유_

다만 이것은 '양자컴퓨터로 절대 풀 수 없음이 **증명**되었다'는 뜻이 아니다. 오랜 연구에도 효율적인 알고리즘이 발견되지 않았다는 **경험적 근거**이다. 04편에서 본 SIKE와 HAWK의 사례처럼 새로운 수학적 관찰이 나올 가능성은 늘 열려 있으며, 그래서 서로 다른 계열의 표준(해시 기반 SLH-DSA)과 예비 KEM(부호 기반 HQC)을 함께 준비하는 것이다.

---

# 5. 요약

- **격자**는 기저 벡터의 정수 결합으로 만든 점 무늬이다. 같은 격자에도 좋은 기저(짧고 수직)와 나쁜 기저(길고 평행)가 있으며, 행렬식이 $\pm 1$인 정수 행렬로 서로 바뀌고 기본 영역의 넓이는 같다.
- 최단 벡터 문제와 최근접 벡터 문제는 고차원에서 어렵다. 같은 격자에서 반올림으로 최근접점을 찾으면 좋은 기저는 1,000번 중 983번, 나쁜 기저는 219번 맞혔다. **좋은 기저는 비밀키, 나쁜 기저(또는 그에 해당하는 정보)는 공개키**가 초기 격자 암호의 기본 아이디어이다.
- 2차원에서는 나쁜 기저를 3단계 만에 좋은 기저로 고칠 수 있지만, 수백 차원에서는 지수적인 시간이 든다.
- **LWE**는 작은 오차가 섞인 연립방정식 $\mathbf{b} = A\mathbf{s} + \mathbf{e}$에서 $\mathbf{s}$를 찾는 문제이다. 오차 $\pm 1$ 두 개만으로도 가우스 소거법이 완전히 실패하였다.
- LWE로 비트를 암호화하면 복호화 값은 '오차의 합 + 비트·$q/2$'가 된다. 오차의 합이 $q/4$ 정도를 넘으면 복호화가 실패하며, 오차를 키울수록 실패율이 늘었다($E = 16$에서 10.2%).
- **Module-LWE**는 다항식의 작은 행렬을 써서 공개 행렬을 884,736바이트에서 3,456바이트로, 실제로는 32바이트 시드로 줄인다. ML-KEM-768의 768은 $k\times n = 3\times 256$이다.
- 다음 06편에서는 이 재료들을 조립하여 **ML-KEM**(FIPS 203)이 실제로 어떻게 동작하는지 손계산과 OpenSSL로 확인한다.

---

# 확인 문제

> **문제 1.** 기저 $(5, 1), (-2, 6)$이 만드는 격자에 속하는 점은?  
> ① $(1, 1)$  
> ② $(3, 7)$  
> ③ $(4, 4)$  
> ④ $(5, 7)$
{: .prompt-tip }

**정답:** **②** $(3, 7) = 1\cdot(5, 1) + 1\cdot(-2, 6)$이다. 나머지는 두 기저의 정수 결합으로 나타낼 수 없다. 예를 들어 $(4, 4) = 1\cdot\mathbf{b}_1 + 0.5\cdot\mathbf{b}_2$로 계수가 하나로 정해지는데, 0.5가 정수가 아니므로 격자점이 아니다(1.1절).

> **문제 2.** 두 기저 $B$와 $B^{\prime} = UB$가 같은 격자를 만들기 위한 정수 행렬 $U$의 조건은?  
> ① $\det U = 0$  
> ② $\det U = \pm 1$  
> ③ $\det U = 2$  
> ④ $U$의 모든 성분이 양수
{: .prompt-tip }

**정답:** **②** $\det U = \pm 1$이면 $U^{-1}$도 정수 행렬이 되어 두 기저가 서로의 격자점을 모두 만들 수 있다. 이때 기본 영역의 넓이 $\lvert\det B\rvert$도 같다(정리 05.1).

> **문제 3.** 같은 격자에서 바바이의 반올림 방법으로 최근접점을 찾을 때에 대한 설명으로 **옳은** 것은?  
> ① 기저가 달라도 정답률은 항상 같다  
> ② 길고 거의 평행한 기저를 쓸수록 정답률이 높다  
> ③ 짧고 거의 수직인 기저를 쓸수록 정답률이 높다  
> ④ 2차원에서는 어떤 기저를 써도 항상 정답을 찾는다
{: .prompt-tip }

**정답:** **③** 실측에서 좋은 기저는 983/1000, 나쁜 기저는 219/1000이었다. 기본 영역이 길쭉하면 반올림한 점이 목표에서 멀어진다(2.2절).

> **문제 4.** LWE 문제에서 공개되는 것은?  
> ① 비밀 벡터 $\mathbf{s}$와 오차 $\mathbf{e}$  
> ② 행렬 $A$와 $\mathbf{b} = A\mathbf{s} + \mathbf{e}$  
> ③ 오차 $\mathbf{e}$만  
> ④ 비밀 벡터 $\mathbf{s}$만
{: .prompt-tip }

**정답:** **②** $A$와 $\mathbf{b}$만 공개하고 $\mathbf{s}$와 $\mathbf{e}$는 숨긴다. 오차를 모르기 때문에 가우스 소거법으로 $\mathbf{s}$를 구할 수 없다(3.1절, 3.2절).

> **문제 5.** $q = 257$인 LWE 비트 암호화에서 비트 1을 보냈고 오차의 합이 $E_S = -5$라면, 복호화 값 $d = v - \mathbf{u}\cdot\mathbf{s} \bmod 257$은?  
> ① 5  
> ② 123  
> ③ 133  
> ④ 252
{: .prompt-tip }

**정답:** **②** $d = E_S + 128 = -5 + 128 = 123$이다. $64 < 123 < 192$이므로 1로 올바르게 복호화된다(정리 05.3).

> **문제 6.** 환 $\mathbb{Z}_{17}[x]/(x^4 + 1)$에서 $x^2 \cdot x^3$을 차수 3 이하로 정리한 결과는?  
> ① $x^5$  
> ② $x$  
> ③ $-x$, 즉 $16x$  
> ④ $1$
{: .prompt-tip }

**정답:** **③** $x^5 = x^4\cdot x = (-1)\cdot x = -x$이고, $-1 \equiv 16 \pmod{17}$이므로 $16x$이다(4.2절, 4.3절).

> **문제 7.** ML-KEM-768의 '768'이 뜻하는 것은?  
> ① 공개키의 바이트 수  
> ② 모듈러 $q$의 값  
> ③ $k\times n = 3\times 256$, 숨은 격자의 차원  
> ④ 보안 비트 수
{: .prompt-tip }

**정답:** **③** ML-KEM은 $n = 256$, $q = 3329$로 고정하고 $k = 2, 3, 4$를 바꾸며, 이름의 숫자는 $k\times n$이다. ML-KEM-768의 공개키는 1,184바이트이고 보안 범주는 3이다(4.4절).

---

# 연습 문제

이 절의 문제는 격자점 판정, 기저 변환, 복호 실패 확률 어림을 손으로 계산하고, 실습 스크립트를 조건을 바꾸어 다시 실행하도록 구성하였다. 각 예제는 풀이 과정 전체를 먼저 보이며, 뒤따르는 연습은 같은 방법으로 풀 수 있다.

## 예제

> **예제 05.1** 기저 $\mathbf{b}_1 = (5, 1)$, $\mathbf{b}_2 = (-2, 6)$이 생성하는 격자를 $L$이라 하자.  
> (1) 점 $(11, 15)$가 $L$에 속하는지 판정하라.  
> (2) $$U = \begin{pmatrix} 1 & 2 \\ 1 & 3 \end{pmatrix}$$로 새 기저 $B^{\prime} = UB$를 만들고, 이것이 $L$의 기저인지 판정하라. 새 기저의 행렬식과, 새 기저로 나타낸 $(11, 15)$의 좌표도 구하라.  
> (3) 새 기저에 대한 정리 05.2의 오차 한계를 구하여, 원래 기저(약 5.7) 및 2.2절에서 계산한 나쁜 기저의 값(약 26.9)와 비교하라.  
> (4) 3.4절의 `regev.py` 설정($q = 257$, 공개 방정식 32개, 판정 $64 < d < 192$)에서 오차 범위가 $E = 12$일 때 복호 실패 확률을 따름정리 05.5의 방법으로 어림하고 실측값과 비교하라.
{: .prompt-info }

**풀이.** (1) $k_1\mathbf{b}_1 + k_2\mathbf{b}_2 = (11, 15)$인 실수 $k_1, k_2$를 구하고, 둘 다 정수인지 본다. 성분별로 쓰면

$$5k_1 - 2k_2 = 11,\qquad k_1 + 6k_2 = 15$$

이다. 둘째 식에서 $k_1 = 15 - 6k_2$이고, 이를 첫째 식에 넣으면 $75 - 30k_2 - 2k_2 = 11$, 곧 $32k_2 = 64$이므로 $k_2 = 2$, $k_1 = 3$이다. 검산하면 $3(5, 1) + 2(-2, 6) = (15 - 4,\ 3 + 12) = (11, 15)$이다. 계수가 모두 정수이므로 $(11, 15)$는 $L$의 격자점이다. 같은 계산을 일반적인 점 $(t_1, t_2)$에 대해 하면 $k_1 = (6t_1 + 2t_2)/32$, $k_2 = (5t_2 - t_1)/32$이며, 분모 32는 $\det B$이다.

(2) $\det U = 1\cdot 3 - 2\cdot 1 = 1$이고 $U$의 성분이 정수이므로 $U$는 단모듈러 행렬이다. 정리 05.1에 의해 $B^{\prime}$은 같은 격자 $L$의 기저이다. $U$의 첫 행 $(1, 2)$와 둘째 행 $(1, 3)$에 따라

$$\mathbf{b}_1^{\prime} = \mathbf{b}_1 + 2\mathbf{b}_2 = (1, 13),\qquad \mathbf{b}_2^{\prime} = \mathbf{b}_1 + 3\mathbf{b}_2 = (-1, 19)$$

이다. 행렬식은 $1\cdot 19 - 13\cdot(-1) = 32$로 원래 기저와 같다. $(11, 15) = x(1, 13) + y(-1, 19)$를 풀면 $x - y = 11$, $13x + 19y = 15$이다. 첫째 식에서 $x = 11 + y$를 둘째 식에 넣으면 $143 + 32y = 15$, 곧 $y = -4$, $x = 7$이다. 검산하면 $7(1, 13) - 4(-1, 19) = (7 + 4,\ 91 - 76) = (11, 15)$이다. 같은 점의 좌표가 원래 기저에서는 $(3, 2)$, 새 기저에서는 $(7, -4)$로 다르지만 둘 다 정수이다.

(3) $\lVert(1, 13)\rVert = \sqrt{170} \approx 13.04$, $\lVert(-1, 19)\rVert = \sqrt{362} \approx 19.03$이므로 정리 05.2의 한계는

$$\tfrac12\left(\sqrt{170} + \sqrt{362}\right) \approx \tfrac12(13.04 + 19.03) \approx 16.03$$

이다. 원래 기저의 약 5.7보다 크고 1.2절의 나쁜 기저의 약 26.9보다 작다. 기본 영역의 넓이는 세 기저 모두 32이지만, 새 기저는 벡터가 더 길고 사이각이 더 작아(두 벡터가 모두 거의 세로 방향이다) 반올림 오차의 상한이 커진다.

(4) 따름정리 05.5의 어림 계산을 그대로 따른다. $-12$부터 $12$까지의 정수가 같은 확률로 나오면 오차 하나의 분산은 $E(E+1)/3 = 12\cdot 13/3 = 52$이다. 평균 16개의 행을 더하므로 $E_S$의 분산은 $16\times 52 = 832$이고, 표준편차는 $\sqrt{832} \approx 28.8$이다. 복호가 틀리려면 $\lvert E_S\rvert$가 약 63을 넘어야 하고, $63/28.8 \approx 2.18$이다. 정규분포에서 평균으로부터 2.18 표준편차 넘게 벗어날 확률은 양쪽을 합쳐 약 2.9%이므로 실패 확률은 약 3%로 어림된다. 3.4절의 실측값은 2,000번 중 47번, 곧 2.4%로 어림값과 같은 규모이다.

> **예제 05.2** 2.2절의 `babai.py`에서 행렬 `U`만 예제 05.1의 $U$로 바꾸어 실행하라. 새 '나쁜 기저'가 최근접점을 맞히는 비율을 예제 05.1 (3)의 오차 한계로 예상한 뒤 실행 결과와 비교하라.
{: .prompt-info }

**풀이.** 예제 05.1 (3)에서 새 기저의 오차 한계는 약 16.03으로, 좋은 기저(약 5.7)와 원래의 나쁜 기저(약 26.9) 사이에 있다. 따라서 정답 비율도 두 기저의 983/1000과 219/1000 사이일 것으로 예상한다. `babai.py`를 `babai2.py`로 복사하고 `U`를 정의하는 줄만 고친다. 나쁜 기저는 이 `U`로 자동 계산된다.

```python
# babai2.py : the one line of babai.py that changes
U = [(1, 2), (1, 3)]                # integer matrix with det = 1
```

```powershell
# === Windows PowerShell ===
& $py babai2.py
```

```text
good basis: [(5, 1), (-2, 6)]  det = 32
bad  basis: [(1, 13), (-1, 19)]  det = 32
target ( 104.21,  -3.52) closest (103, -5)  good-basis (103, -5)  bad-basis (104, 8)
target ( 104.70, -99.62) closest (103, -101)  good-basis (103, -101)  bad-basis (105, -107)
target (  11.00,-108.93) closest (9, -107)  good-basis (9, -107)  bad-basis (11, -113)
found the closest point: good basis 983/1000, bad basis 356/1000
```

시드를 고정했으므로 결과는 누가 실행해도 같다. 결과를 다음 순서로 해석한다.

(1) 둘째 줄의 새 기저 $(1, 13), (-1, 19)$와 행렬식 32는 예제 05.1 (2)의 손계산과 같다. 목표점과 좋은 기저의 결과는 `U`와 관계가 없으므로 2.2절과 같다.

(2) 새 기저의 정답 비율은 356/1000으로, 예상대로 983/1000과 219/1000 사이에 있다. 오차 한계가 클수록 정답 비율이 낮다.

(3) 첫 번째 목표점 $(104.21, -3.52)$에서 새 기저가 내놓은 $(104, 8)$까지의 거리는 $\sqrt{0.21^2 + 11.52^2} \approx 11.5$로, 정답 $(103, -5)$까지의 거리 약 1.9보다 훨씬 멀다. 그러나 정리 05.2의 한계 16.03 안에는 들어 있다. 정리 05.2는 상한만 주므로, 한계를 지키면서도 최근접점이 아닌 점을 내놓을 수 있다.

## 기본 연습

> **연습 05.1** 예제 05.1의 격자 $L$에 대하여, 다음 세 점이 $L$에 속하는지 각각 판정하라. 속하는 점은 $\mathbf{b}_1, \mathbf{b}_2$의 정수 결합으로 나타내라.  
> (1) $(7, -5)$  
> (2) $(6, 10)$  
> (3) $(0, 32)$
{: .prompt-tip }

**풀이:** 예제 05.1 (1)의 공식 $k_1 = (6t_1 + 2t_2)/32$, $k_2 = (5t_2 - t_1)/32$를 쓴다.

(1) $k_1 = (42 - 10)/32 = 1$, $k_2 = (-25 - 7)/32 = -1$이다. 둘 다 정수이므로 격자점이며, $(5, 1) - (-2, 6) = (7, -5)$이다.

(2) $k_1 = (36 + 20)/32 = 7/4$, $k_2 = (50 - 6)/32 = 11/8$이다. 계수가 하나로 정해지는데 정수가 아니므로 격자점이 아니다.

(3) $k_1 = (0 + 64)/32 = 2$, $k_2 = (160 - 0)/32 = 5$이다. 둘 다 정수이므로 격자점이며, $2(5, 1) + 5(-2, 6) = (10 - 10,\ 2 + 30) = (0, 32)$이다.

> **연습 05.2** 예제 05.1의 기저 $B$에 $$U = \begin{pmatrix} 3 & 1 \\ 5 & 2 \end{pmatrix}$$를 적용하여 새 기저 $B^{\prime} = UB$를 만들어라.  
> (1) $B^{\prime}$이 같은 격자의 기저인지 판정하고, 새 기저 벡터와 그 행렬식을 구하라.  
> (2) 정리 05.2의 오차 한계를 구하고, 지금까지 나온 네 기저(원래 기저, 예제 05.1의 기저, 이 기저, 1.2절의 나쁜 기저)를 한계가 작은 순서로 늘어놓아라.
{: .prompt-tip }

**풀이:** (1) $\det U = 3\cdot 2 - 1\cdot 5 = 1$이므로 $U$는 단모듈러 행렬이고, 정리 05.1에 의해 $B^{\prime}$은 같은 격자의 기저이다. 새 기저 벡터는 $\mathbf{b}_1^{\prime} = 3\mathbf{b}_1 + \mathbf{b}_2 = (15 - 2,\ 3 + 6) = (13, 9)$, $\mathbf{b}_2^{\prime} = 5\mathbf{b}_1 + 2\mathbf{b}_2 = (25 - 4,\ 5 + 12) = (21, 17)$이다. 행렬식은 $13\cdot 17 - 9\cdot 21 = 221 - 189 = 32$로 같다.

(2) $\lVert(13, 9)\rVert = \sqrt{250} \approx 15.81$, $\lVert(21, 17)\rVert = \sqrt{730} \approx 27.02$이므로 한계는 $\tfrac12(15.81 + 27.02) \approx 21.41$이다. 작은 순서로 늘어놓으면 원래 기저 $(5, 1), (-2, 6)$이 약 5.71, 예제 05.1의 기저 $(1, 13), (-1, 19)$가 약 16.03, 이 기저 $(13, 9), (21, 17)$이 약 21.41, 1.2절의 나쁜 기저 $(4, 20), (5, 33)$이 약 26.9이다. 이 순서가 바바이 반올림의 정답 비율에 어떻게 나타나는지는 연습 05.4에서 확인한다.

> **연습 05.3** 3.4절의 `regev.py` 설정($q = 257$, 공개 방정식 32개, 판정 $64 < d < 192$)을 생각한다.  
> (1) 비트 0을 보냈고 오차의 합이 $E_S = -20$이면 $d$와 복호 결과는?  
> (2) 비트 1을 보냈고 오차의 합이 $E_S = 70$이면 $d$와 복호 결과는? 정리 05.3과 관련지어 설명하라.  
> (3) 오차 범위가 $E = 8$과 $E = 20$일 때의 복호 실패 확률을 어림하고, 3.4절의 실측값과 비교하라.
{: .prompt-tip }

**풀이:** (1) 정리 05.3의 증명에 의해 $d \equiv E_S + 128\mu \pmod{257}$이다. $\mu = 0$이므로 $d \equiv -20$, 곧 $d = 257 - 20 = 237$이다. $237 \ge 192$이므로 0으로 판정되어 올바르다. 원 위에서 237은 0에서 거꾸로 20만큼 돌아간 점, 곧 $-20$에 해당한다.

(2) $d = 128 + 70 = 198$이다. $198 \ge 192$이므로 0으로 판정되어 복호가 **틀린다**. 정리 05.3은 $\lvert E_S\rvert \le 63$일 때만 올바른 복호를 보장하는데, 70은 이 한계를 넘어 $d$가 비트 0의 영역으로 넘어갔다.

(3) 예제 05.1 (4)와 같은 방법을 쓴다. $E = 8$이면 오차 하나의 분산은 $8\cdot 9/3 = 24$, $E_S$의 분산은 $16\times 24 = 384$, 표준편차는 $\sqrt{384} \approx 19.6$이다. $63/19.6 \approx 3.21$이고, 정규분포에서 3.21 표준편차 넘게 벗어날 확률은 양쪽 합쳐 약 0.13%이다. 3.4절의 실측은 2,000번 중 3번, 곧 0.15%이다(표에는 소수 첫째 자리로 줄여 0.1%로 표시되었다). $E = 20$이면 오차 하나의 분산은 $20\cdot 21/3 = 140$, $E_S$의 분산은 $16\times 140 = 2{,}240$, 표준편차는 약 47.3이다. $63/47.3 \approx 1.33$이고, 1.33 표준편차 넘게 벗어날 확률은 양쪽 합쳐 약 18%이다. 실측은 2,000번 중 336번, 곧 16.8%이다. 두 경우 모두 어림값이 실측값과 같은 규모이며, 오차 범위를 8에서 20으로 2.5배 늘리자 실패율이 100배 넘게 커졌다.

## 실습 연습

> **연습 05.4** (1) `babai.py`의 `U`를 연습 05.2의 행렬로 바꾸어 `babai3.py`로 저장하고 실행하라. 정답 비율이 연습 05.2 (2)의 순서와 맞는지 확인하라.  
> (2) 2.3절의 `reduce2d.py`에서 마지막 부분의 `reduce` 호출을 연습 05.2의 기저 $(13, 9), (21, 17)$로 바꾸어 `reduce3.py`로 저장하고 실행하라. 몇 단계 만에 어떤 기저가 나오는지 확인하고, 그 결과가 원래의 좋은 기저와 같은 격자의 기저인지 설명하라.
{: .prompt-tip }

**풀이:** (1) `U`를 정의하는 줄만 고친다.

```python
# babai3.py : the one line of babai.py that changes
U = [(3, 1), (5, 2)]                # integer matrix with det = 1
```

```powershell
# === Windows PowerShell ===
& $py babai3.py
```

```text
good basis: [(5, 1), (-2, 6)]  det = 32
bad  basis: [(13, 9), (21, 17)]  det = 32
target ( 104.21,  -3.52) closest (103, -5)  good-basis (103, -5)  bad-basis (103, -5)
target ( 104.70, -99.62) closest (103, -101)  good-basis (103, -101)  bad-basis (103, -101)
target (  11.00,-108.93) closest (9, -107)  good-basis (9, -107)  bad-basis (14, -106)
found the closest point: good basis 983/1000, bad basis 246/1000
```

정답 비율은 246/1000이다. 네 기저를 오차 한계가 작은 순서로 놓으면 정답 비율은 983(한계 약 5.71), 356(약 16.03, 예제 05.2), 246(약 21.41), 219(약 26.9)로, 한계가 클수록 정답 비율이 낮다는 연습 05.2 (2)의 예상과 맞는다. 처음 두 목표점은 이 기저로도 우연히 정답을 맞혔지만, 셋째 목표점에서는 $(14, -106)$을 내놓았다. 이처럼 개별 결과는 운에 따라 달라지므로 1,000번의 비율로 비교한다.

(2) 마지막 부분의 호출 줄만 고친다.

```python
# reduce3.py : the one line of reduce2d.py that changes
b1, b2 = reduce((13, 9), (21, 17))
```

```powershell
# === Windows PowerShell ===
& $py reduce3.py
```

```text
step 1: subtract 2 x (13, 9) -> new vector (-5, -1)
step 2: subtract -3 x (-5, -1) -> new vector (-2, 6)
reduced basis: (-5, -1), (-2, 6)  lengths^2 = 26, 40
```

2단계 만에 $(-5, -1), (-2, 6)$이 나왔다. 1단계에서 $(21, 17) - 2(13, 9) = (-5, -1)$이 되고, 2단계에서는 짧아진 $(-5, -1)$을 기준으로 $(13, 9) - (-3)(-5, -1) = (13 - 15,\ 9 - 3) = (-2, 6)$이 된다. 결과는 원래의 좋은 기저 $(5, 1), (-2, 6)$에서 첫 벡터의 부호만 바꾼 것이다. 부호를 바꾸는 변환 $$\begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}$$은 행렬식이 $-1$인 정수 행렬이므로, 정리 05.1에 의해 같은 격자의 기저이다. 길이의 제곱 26과 40도 원래의 좋은 기저와 같다. 2차원에서는 어떤 나쁜 기저에서 출발해도 몇 단계 만에 좋은 기저로 돌아온다는 2.3절의 관찰이 다시 확인된다.

> **연습 05.5** 4.3절의 `ring.py`를 고쳐 `ring2.py`로 저장하라. (가) 행렬로 나타낼 다항식을 $a = 2 + 7x + 5x^3$으로 바꾸고, (나) 공개 행렬의 저장 크기 비교를 ML-KEM-1024 규모($k = 4$, 차원 1,024)로 바꾼다. 실행하기 전에 행렬의 첫 두 열과 두 저장 크기를 손으로 계산하고 실행 결과와 비교하라.
{: .prompt-tip }

**풀이:** 먼저 손으로 계산한다. 행렬의 $j$번째 열은 $a\cdot x^{j}$의 계수이다. 첫 열은 $a$ 자신의 계수 $(2, 7, 0, 5)$이다. 둘째 열은 $a\cdot x = 2x + 7x^2 + 5x^4$이고, $x^4 = -1$이므로 $-5 + 2x + 7x^2$, 곧 $(-5, 2, 7, 0) \equiv (12, 2, 7, 0) \pmod{17}$이다. 저장 크기는 일반 LWE가 $1024\times 1024\times 12/8 = 1{,}572{,}864$바이트, Module-LWE가 $4\times 4\times 256\times 12/8 = 6{,}144$바이트이다. 고칠 줄은 다음 다섯 줄이다.

```python
# ring2.py : the five lines of ring.py that change
# (the new a replaces the second a line, a = [3, 1, 4, 1]; the first a = [1, 2, 0, 0] stays)
a = [2, 7, 0, 5]
print("matrix of 'multiply by a = 2 + 7x + 5x^3':")
dim = 1024
module = 4 * 4 * 256 * 12 // 8
print(f"public matrix, Module-LWE 4x4 polynomials : {module:,} bytes (ML-KEM sends only a 32-byte seed)")
```

```powershell
# === Windows PowerShell ===
& $py ring2.py
```

```text
a        = 1 + 2x^1 + 0x^2 + 0x^3
a * x^3  = 15 + 0x^1 + 0x^2 + 1x^3     (2x^4 = -2 -> 15 mod 17)
matrix of 'multiply by a = 2 + 7x + 5x^3':
     2  12   0  10
     7   2  12   0
     0   7   2  12
     5   0   7   2
public matrix, plain LWE  1024x1024 numbers : 1,572,864 bytes
public matrix, Module-LWE 4x4 polynomials : 6,144 bytes (ML-KEM sends only a 32-byte seed)
```

처음 두 줄은 고치지 않은 부분이므로 4.3절과 같다. 행렬의 첫 두 열은 손계산과 같고, 나머지 열도 같은 규칙으로 한 칸씩 아래로 밀리며 맨 아래에서 넘친 값이 부호를 바꾸어 맨 위로 올라온다. 예를 들어 넷째 열은 $a\cdot x^3 = 2x^3 + 7x^4 + 5x^6 = -7 - 5x^2 + 2x^3$이므로 $(10, 0, 12, 2)$이다($-7 \equiv 10$, $-5 \equiv 12$). 저장 크기의 비는 $1{,}572{,}864/6{,}144 = 256$으로, ML-KEM-768의 비 $884{,}736/3{,}456 = 256$과 같다. $n\times n$ 블록 하나($n^2$개의 수)를 다항식 하나($n$개의 계수)로 바꾸므로 비는 언제나 $n = 256$이다. 실제 ML-KEM은 이 행렬도 보내지 않고 32바이트 시드만 보낸다.

## 응용 연습

> **연습 05.6** 일반 LWE를 쓰는 FrodoKEM은 공개 행렬을 시드로 만들고도 공개키가 ML-KEM보다 훨씬 크다(4.1절). 어느 조직이 "Module-LWE의 대수적 구조가 걱정되므로 ML-KEM 대신 일반 LWE 방식을 쓰겠다"고 주장한다. 이 편의 내용을 근거로 이 주장의 장점과 대가, 그리고 이 선택이 대비하지 **못하는** 위험을 논하라.
{: .prompt-tip }

**풀이 방향:** 다음 세 측면을 정리한다.

(1) 장점: Ring-LWE와 Module-LWE는 다항식 환의 대수적 구조를 쓰므로, 그 구조를 이용한 공격이 나올 여지를 걱정하는 시각이 있다(4.4절). 일반 LWE는 이런 추가 구조가 없어 이 걱정에서 자유롭다. Module-LWE는 일반 LWE와 Ring-LWE의 중간이라는 점도 함께 언급한다.

(2) 대가: 공개키가 FrodoKEM-640에서 9,616바이트로 ML-KEM-512(800바이트)의 약 12배이고, 행렬 곱셈의 계산량이 차원의 제곱에 비례한다(4.1절). 연습 05.5에서 보았듯이 다항식 구조는 공개 행렬을 $n = 256$분의 1로 줄이는데, 일반 LWE는 이 이점을 포기한다. 표준 측면에서도 NIST 표준은 ML-KEM(FIPS 203)이다.

(3) 대비하지 못하는 위험: 일반 LWE도 격자 문제의 어려움에 기댄다(3.1절). 격자 문제 전체를 흔드는 공격이 나오면 두 방식이 함께 위험해지므로, 이 선택은 "대수 구조에 특화된 공격"에만 대비한다. 격자 계열 전체에 대한 대비는 다른 수학 계열, 곧 해시 기반 SLH-DSA와 부호 기반 HQC를 예비로 두는 것이다(4.5절, 04편 3.3절). 또 이 편에서 본 격자 문제의 어려움은 증명이 아니라 경험적 근거라는 점(4.5절)도 판단에 반영한다. 결론으로는 기본값은 표준 ML-KEM으로 두고, 구조 공격이 특히 걱정되는 장기 보관 데이터 등에 한해 추가 수단을 검토하는 절충안을 제시할 수 있다.

---

# 심화 문제

> **문제 1.** 기저 $(5, 1), (-2, 6)$이 생성하는 격자에서 $$U = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$$로 새 기저를 만들고 정리 05.2의 오차 한계를 계산하라. 또 $\det U = 2$인 정수 행렬로 만든 두 벡터가 원래 격자의 기저가 될 수 없는 이유를 기본 영역의 넓이로 설명하라.
{: .prompt-tip }

**풀이 방향:** 새 기저는 $(3, 7), (-2, 6)$이고 한계는 $\tfrac12(\sqrt{58} + \sqrt{40}) \approx 6.97$로, 원래 기저의 약 5.7보다 커진다. $\det U = 2$이면 새 기본 영역의 넓이가 64가 되어 $\det L = 32$와 다르므로, 정리 05.1에 의해 같은 격자의 기저가 아니다(원래 격자의 절반의 점만 생성한다).

> **문제 2.** 3.4절의 `regev.py`에서 $q = 257$을 $q = 521$로 바꾸면(판정 규칙은 $q/4 < d < 3q/4$) 따름정리 05.4가 보장하는 오차 범위 $E$와, $E = 16$에서의 실패 확률 어림값은 어떻게 달라지는가?
{: .prompt-tip }

**풀이 방향:** $\lfloor 521/2 \rfloor = 260$이고 판정 구간은 $130 < d < 390$이므로 $\lvert E_S \rvert \le 129$이면 복호가 올바르다. $32E \le 129$에서 $E \le 4$이다. $E = 16$이면 표준편차는 그대로 약 38이고 $129/38 \approx 3.4$이므로 실패 확률은 약 0.07%로 줄어든다. 대신 같은 오차에 대해 $q$가 커지면 오차가 상대적으로 작아져 LWE가 쉬워지므로, $q$와 오차의 크기는 함께 정해야 한다.

---

# 핵심 용어

| 용어 | 영문 | 뜻 |
|---|---|---|
| 격자 | lattice | 일차독립인 기저 벡터의 정수 결합 전체(정의 05.1) |
| 기저 | basis | 격자를 생성하는 일차독립인 벡터의 모임(정의 05.1) |
| 기본 영역 | fundamental domain | 기저 벡터가 이루는 평행사변형(정의 05.2) |
| 격자의 행렬식 | determinant of a lattice | 기본 영역의 넓이로, 기저와 무관한 값(정의 05.2, 정리 05.1) |
| 단모듈러 행렬 | unimodular matrix | 행렬식이 $\pm 1$인 정수 행렬로, 같은 격자의 기저를 서로 바꾼다(정리 05.1) |
| 최단 벡터 문제 | Shortest Vector Problem, SVP | 영이 아닌 가장 짧은 격자 벡터를 찾는 문제(정의 05.3) |
| 최근접 벡터 문제 | Closest Vector Problem, CVP | 주어진 점에 가장 가까운 격자점을 찾는 문제(정의 05.3) |
| 바바이의 반올림 방법 | Babai's rounding | 목표점의 기저 좌표를 반올림하여 가까운 격자점을 찾는 방법(정리 05.2) |
| 기저 축소 | basis reduction | 같은 격자의 더 짧고 수직에 가까운 기저를 찾는 일(라그랑주-가우스, LLL) |
| 오류 있는 학습 | Learning With Errors, LWE | 작은 오차가 섞인 $\mathbf{b} = A\mathbf{s} + \mathbf{e}$에서 $\mathbf{s}$를 찾는 문제(정의 05.4) |
| 결정 LWE | decision LWE | LWE 표본을 균등한 무작위 쌍과 구별하는 문제(정의 05.4) |
| 복호 실패 | decryption failure | 오차의 합이 판정 경계를 넘어 복호가 틀리는 사건(정리 05.3) |
| 다항식 환 | polynomial ring | $x^n = -1$로 정리하는 다항식의 집합 $R_q$(정의 05.5) |
| 반순환 | negacyclic | 넘친 항이 부호를 바꾸어 앞으로 돌아오는 곱셈 구조 |
| Module-LWE | Module Learning With Errors | $R_q$의 다항식으로 이루어진 행렬을 쓰는 LWE(정의 05.6) |
| 짧은 정수 해 문제 | Short Integer Solution, SIS | $A\mathbf{x} \equiv \mathbf{0}$인 짧은 정수 벡터 $\mathbf{x}$를 찾는 문제 |

# 참고문헌

1. O. Regev, "On lattices, learning with errors, random linear codes, and cryptography," *Proceedings of the 37th Annual ACM Symposium on Theory of Computing (STOC)*, 2005.
2. A. K. Lenstra, H. W. Lenstra Jr., L. Lovász, "Factoring polynomials with rational coefficients," *Mathematische Annalen*, 261, 1982.
3. L. Babai, "On Lovász' lattice reduction and the nearest lattice point problem," *Combinatorica*, 6, 1986.
4. O. Goldreich, S. Goldwasser, S. Halevi, "Public-key cryptosystems from lattice reduction problems," *CRYPTO 1997*, 1997.
5. V. Lyubashevsky, C. Peikert, O. Regev, "On ideal lattices and learning with errors over rings," *EUROCRYPT 2010*, 2010.
6. NIST, *FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard*, 2024.
7. NIST, *FIPS 204: Module-Lattice-Based Digital Signature Standard*, 2024.
8. IETF, *draft-longa-cfrg-frodokem* (FrodoKEM 인터넷 초안, 파라미터별 키 크기).
9. B. Applebaum, D. Cash, C. Peikert, A. Sahai, "Fast Cryptographic Primitives and Circular-Secure Encryption Based on Hard Learning Problems," *CRYPTO 2009*, LNCS 5677, 2009.
10. Z. Brakerski, C. Gentry, V. Vaikuntanathan, "(Leveled) Fully Homomorphic Encryption without Bootstrapping," *ITCS 2012*, 2012.
11. A. Langlois, D. Stehlé, "Worst-case to average-case reductions for module lattices," *Designs, Codes and Cryptography* 75, 2015.
