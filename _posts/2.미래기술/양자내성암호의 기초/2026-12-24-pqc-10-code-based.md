---
title: "[양자내성암호의 기초] 10. 부호 기반 암호 — Classic McEliece와 HQC"
date: 2026-12-24 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - 부호 기반 암호
  - 오류정정부호
  - 해밍 부호
  - McEliece
  - HQC
  - FIPS 207
math: true
mermaid: false
---

> 04편에서 NIST가 ML-KEM의 예비 KEM으로 HQC를 선정했다고 소개하였다. HQC와 Classic McEliece는 격자가 아닌 **오류정정부호**의 어려움에 기대는 **부호 기반 암호**(code-based cryptography)이다. 이 편에서는 통신에서 매일 쓰는 오류정정부호의 원리를 해밍 부호로 직접 확인하고, 1978년의 매클리스 암호와 2025년에 선정된 HQC가 그 원리를 어떻게 암호로 바꾸었는지 장난감 구현으로 따라간다. 마지막으로 두 방식의 키·암호문 크기를 공식으로 계산하여 ML-KEM과 비교한다.
{: .prompt-info }

---

## 0. 실습 환경

| 장비 | 주소 | 이 편에서 하는 일 |
|---|---|---|
| Windows 호스트 | — | 해밍 부호 오류 정정, 장난감 매클리스·HQC 암호, 크기 공식 계산 |

이 편의 실습은 모두 Windows 호스트의 Python으로 한다. Ubuntu 26.04의 OpenSSL 3.5에는 HQC와 Classic McEliece가 들어 있지 않으며, 외부 라이브러리 없이 원리를 보이기 위해 순수 Python 장난감을 직접 만든다. 실습 파일은 `$HOME\pqc\10` 폴더에 저장하며, `mceliece_toy.py`가 `hamming.py`를 불러 쓰므로 같은 폴더에 둔다.

```powershell
# === Windows PowerShell ===
$py = "$HOME\pqc-venv\Scripts\python.exe"
mkdir $HOME\pqc\10 -Force; cd $HOME\pqc\10
```

---

# 1. 오류정정부호

## 1.1 [이론] 여유 비트로 오류를 고친다

통신이나 저장 장치에서는 잡음 때문에 비트가 뒤집히곤 한다. **오류정정부호**(error-correcting code)는 메시지에 계산된 여유 비트를 덧붙여, 받는 쪽이 뒤집힌 비트를 찾아 고칠 수 있게 하는 기술이다. QR 코드, CD·SSD, 위성 통신, 4G·5G 이동통신이 모두 이 기술을 쓴다.

![오류정정부호의 동작. 메시지 1011(4비트)을 부호화하면 1011010(7비트, 여유 3비트)이 되고, 잡음 채널에서 1비트가 뒤집혀 1001010이 되어도 복호 과정에서 오류를 찾아 고쳐 1011을 되찾는다. 통신·저장장치(QR 코드, CD, 위성 통신, 4G·5G)가 매일 쓰는 기술이며, 부호 기반 암호는 이를 거꾸로 써서 일부러 오류를 넣어 메시지를 숨기고 오류를 고치는 비밀 방법을 아는 사람만 메시지를 꺼낸다.](/assets/img/posts/2026-12-24-pqc-10-channel.svg){: width="860" height="300" }

이진 **선형 부호**(linear code)의 용어를 정리한다. 모든 계산은 0과 1만 쓰며, 덧셈은 XOR(1 + 1 = 0)이다.

- **부호어**(codeword): 메시지 $m$($k$비트)에 **생성 행렬**(generator matrix) $G$($k \times n$)를 곱한 $c = mG$($n$비트)이다.
- **검사 행렬**(parity-check matrix) $H$($(n-k) \times n$): $c$가 부호어일 때, 그리고 그때에만 $Hc^{T} = 0$이 되도록 만든 행렬이다.
- **해밍 무게**(Hamming weight): 벡터 속 1의 개수이다. 두 벡터가 다른 자리의 수를 **해밍 거리**(Hamming distance)라 한다.
- **최소 거리** $d$: 서로 다른 두 부호어 사이 해밍 거리의 최솟값이다. 오류가 $\lfloor (d-1)/2 \rfloor$개 이하이면 가장 가까운 부호어가 하나뿐이므로 고칠 수 있다.

1950년 해밍(Richard Hamming)이 만든 **해밍(7,4) 부호**는 4비트 메시지에 3비트를 덧붙여 7비트로 만들며, 최소 거리가 3이어서 오류 1개를 고친다. 받은 벡터 $r$에 검사 행렬을 곱한 $Hr^{T}$를 **신드롬**(syndrome)이라 한다. 신드롬은 오류의 '증상'이라는 뜻으로, 오류가 없으면 0이다.

> **[참고] 증명 — 최소 거리가 $d$이면 오류 $\lfloor (d-1)/2 \rfloor$개를 고칠 수 있고, 해밍(7,4)의 최소 거리는 3이다**
>
> (가) 해밍 거리 $\text{d}(a, b)$는 삼각부등식 $\text{d}(a, c) \le \text{d}(a, b) + \text{d}(b, c)$를 만족한다. $a$를 $c$로 바꿀 때 $b$를 거쳐 가면 바꾸는 자리의 수가 줄어들 수 없기 때문이다. 부호어 $c$에 오류가 $\tau$개($2\tau \le d-1$) 생겨 $r$이 되었다고 하자. 다른 부호어 $c_2$에 대해 $d \le \text{d}(c, c_2) \le \text{d}(c, r) + \text{d}(r, c_2)$이므로 $\text{d}(r, c_2) \ge d - \tau > \tau = \text{d}(r, c)$이다. 따라서 $r$에 가장 가까운 부호어는 $c$ 하나뿐이고, 가장 가까운 부호어를 고르면 오류가 고쳐진다.
>
> (나) 선형 부호에서는 두 부호어의 합(차)도 부호어이므로, 최소 거리는 0이 아닌 부호어의 최소 무게와 같다. 무게 1인 벡터를 $H$에 곱하면 $H$의 한 열, 무게 2인 벡터는 두 열의 합이 된다. 해밍(7,4)의 $H$는 열이 모두 0이 아니고 서로 다르므로 어느 쪽도 0이 될 수 없어, 무게 1·2인 부호어는 없다. 반면 1.2절 그림의 2번 열 $(1,1,0)$, 4번 열 $(1,0,0)$, 5번 열 $(0,1,0)$은 더하면 0이므로 2·4·5번만 1인 무게 3의 부호어가 있다. 따라서 최소 거리는 3이고, (가)에 의해 오류 1개를 고친다. $\blacksquare$
{: .prompt-info }

> **[참고] 증명 — 해밍(7,4) 부호에서 신드롬은 뒤집힌 비트의 위치를 알려 준다**
>
> 받은 벡터를 $r = c + e$($c$는 부호어, $e$는 오류)라 하자. $Hc^{T} = 0$이므로
>
> $$Hr^{T} = Hc^{T} + He^{T} = He^{T}$$
>
> 이다. 즉 신드롬은 부호어와 무관하고 오류만으로 정해진다. 오류가 $j$번째 비트 하나뿐이면 $e$는 $j$번째만 1인 벡터이므로 $He^{T}$는 $H$의 $j$번째 열이다. 해밍(7,4)의 검사 행렬은 3비트로 만들 수 있는 0이 아닌 열 7개를 모두 한 번씩 쓰므로 열이 서로 다르다. 따라서 신드롬과 같은 열을 찾으면 뒤집힌 비트의 위치가 하나로 정해진다. $\blacksquare$
>
> 오류가 2개이면 신드롬은 두 열의 합이 되는데, 이것도 0이 아닌 3비트이므로 어떤 **다른** 한 열과 같아진다. 그래서 디코더는 엉뚱한 비트를 고친다. 최소 거리 3인 부호는 오류 1개까지만 고칠 수 있다는 것과 같은 이야기이다.
{: .prompt-info }

## 1.2 [체험] 해밍 부호로 오류 고치기 (Windows)

메시지 1011을 부호화한 뒤, 비트를 하나 또는 두 개 뒤집어 복호한다. 비트 번호는 0번부터 센다.

```python
# hamming.py : the Hamming(7,4) code finds and fixes one flipped bit
G = [[1, 0, 0, 0, 0, 1, 1],          # generator matrix G = [I | P]: codeword = message x G (mod 2)
     [0, 1, 0, 0, 1, 0, 1],
     [0, 0, 1, 0, 1, 1, 0],
     [0, 0, 0, 1, 1, 1, 1]]
H = [[0, 1, 1, 1, 1, 0, 0],          # parity-check matrix H = [P^T | I]: H x codeword = 0
     [1, 0, 1, 1, 0, 1, 0],
     [1, 1, 0, 1, 0, 0, 1]]
COLUMNS = [[H[r][j] for r in range(3)] for j in range(7)]   # 7 different non-zero columns

def encode(m):
    return [sum(m[i] * G[i][j] for i in range(4)) % 2 for j in range(7)]

def syndrome(c):
    return [sum(H[r][j] * c[j] for j in range(7)) % 2 for r in range(3)]

def decode(c):
    s, c = syndrome(c), c[:]
    if s != [0, 0, 0]:
        c[COLUMNS.index(s)] ^= 1                  # the syndrome is the column of the flipped bit
    return c[:4]

if __name__ == "__main__":
    m = [1, 0, 1, 1]
    c = encode(m)
    print(f"message {m} -> codeword {c}")
    for flip in ([], [2], [5], [2, 5]):
        r = c[:]
        for f in flip:
            r[f] ^= 1
        out = decode(r)
        print(f"flip {str(flip):6s} received {r} syndrome {syndrome(r)} -> decoded {out} {'OK' if out == m else 'WRONG'}")
```

```powershell
# === Windows PowerShell ===
& $py hamming.py
```

```text
message [1, 0, 1, 1] -> codeword [1, 0, 1, 1, 0, 1, 0]
flip []     received [1, 0, 1, 1, 0, 1, 0] syndrome [0, 0, 0] -> decoded [1, 0, 1, 1] OK
flip [2]    received [1, 0, 0, 1, 0, 1, 0] syndrome [1, 1, 0] -> decoded [1, 0, 1, 1] OK
flip [5]    received [1, 0, 1, 1, 0, 0, 0] syndrome [0, 1, 0] -> decoded [1, 0, 1, 1] OK
flip [2, 5] received [1, 0, 0, 1, 0, 0, 0] syndrome [1, 0, 0] -> decoded [1, 0, 0, 1] WRONG
```

오류가 없으면 신드롬은 (0, 0, 0)이다. 2번 비트를 뒤집으면 신드롬 (1, 1, 0)이 $H$의 2번 열과 같아서 2번을 고치고, 5번 비트도 마찬가지로 고친다. 2번과 5번을 함께 뒤집으면 신드롬 (1, 0, 0)이 4번 열과 같아 엉뚱한 4번을 고쳐 실패한다. 참고 상자의 증명 그대로이다.

![해밍(7,4) 부호의 검사 행렬 H. 열 7개는 모두 다르고 0이 아니다. 2번 비트가 뒤집히면 신드롬 H·r=(1,1,0)이 H의 2번 열과 같아 2번을 다시 뒤집어 복구하고, 5번 비트가 뒤집히면 (0,1,0)=5번 열이므로 5번을 복구한다. 2번과 5번이 함께 뒤집히면 신드롬이 (1,0,0)=4번 열이 되어 엉뚱한 4번을 고쳐 실패하며, 해밍 부호는 오류 1개까지만 고친다.](/assets/img/posts/2026-12-24-pqc-10-hamming.svg){: width="860" height="360" }

---

# 2. 매클리스 암호

## 2.1 [이론] 고치기 쉬운 부호를 무작위 부호로 위장한다

1978년 매클리스(Robert McEliece)는 오류정정부호를 **거꾸로** 쓰는 공개키 암호를 제안했다. RSA(1977)와 거의 같은 나이의 공개키 암호이다.

![부호 기반 암호의 흐름. 1950년 해밍 부호, 1978년 매클리스 암호, 1978년 신드롬 복호 문제의 NP-완전 증명, 1986년 니더라이터 변형, 2017년 HQC·BIKE·Classic McEliece의 NIST 제출, 2025년 HQC 선정(간격은 연대에 비례하지 않는다). 매클리스 암호는 RSA(1977)와 거의 같은 나이지만 공개키가 커서 오랫동안 쓰이지 않았다.](/assets/img/posts/2026-12-24-pqc-10-lineage.svg){: width="860" height="260" }

아이디어는 다음과 같다.

1. **개인키**: 오류를 $t$개까지 효율적으로 고치는 부호의 생성 행렬 $G$, 무작위 **가역 행렬**(invertible matrix) $S$, 무작위 **순열 행렬**(permutation matrix) $P$.
2. **공개키**: $G^{\prime} = SGP$. $S$가 행을 섞고 $P$가 열의 자리를 바꾸어, $G^{\prime}$는 아무 구조 없는 무작위 부호처럼 보인다.
3. **암호화**: 메시지 $m$에 대해 $c = mG^{\prime} + e$. 여기서 $e$는 무작위 위치에 1이 정확히 $t$개인 오류 벡터이다.
4. **복호**: $cP^{-1}$을 계산하고, $G$의 효율적인 복호기로 오류를 고쳐 $mS$를 얻은 뒤 $S^{-1}$을 곱한다.

![매클리스 암호(1978). 섞는 가역 행렬 S, 고치기 쉬운 부호 G(실제는 고파 부호), 자리를 바꾸는 순열 P를 곱한 G′=SGP가 공개키이며 무작위처럼 보인다. 암호화는 누구나 c=mG′+e(e는 무작위 위치에 1이 t개인 오류)로 하고, 공격자는 G′만 보므로 무작위 부호의 오류 고치기라는 어려운 문제를 풀어야 한다. 복호는 개인키 S, G, P를 아는 사람이 cP⁻¹=(mS)G+eP⁻¹을 계산해, 자리만 바뀐 오류이므로 개수는 그대로 t개임을 이용해 G의 복호기로 mS를 얻고 S⁻¹을 곱해 m을 얻는다.](/assets/img/posts/2026-12-24-pqc-10-mceliece.svg){: width="860" height="380" }

> **[참고] 증명 — 매클리스 복호는 항상 원래 메시지를 돌려준다**
>
> $P$는 순열 행렬이므로 가역이고, $eP^{-1}$은 $e$의 성분 자리만 바꾼 벡터이다. 따라서 해밍 무게가 같다: $\text{wt}(eP^{-1}) = \text{wt}(e) = t$. 이제
>
> $$cP^{-1} = mSGPP^{-1} + eP^{-1} = (mS)G + eP^{-1}$$
>
> 이므로 $cP^{-1}$은 부호어 $(mS)G$에 무게 $t$인 오류가 더해진 것이다. $G$의 복호기는 오류 $t$개까지 고치므로 정확히 부호어 $(mS)G$를 되찾는다. $G$의 행은 일차독립이므로 이 부호어에서 $mS$가 하나로 정해지고, $S$가 가역이므로 $(mS)S^{-1} = m$이다. $\blacksquare$
{: .prompt-info }

실제로 매클리스가 쓴 것은 **이진 고파 부호**(binary Goppa code)이다. 고파 부호는 1970년 고파(Valery Goppa)가 만든 부호로, 유한체 위의 다항식 $g(x)$를 비밀로 삼아 정의된다. 오류 $t$개를 고치는 데 여유 비트가 $mt$개($m$은 4.1절에서 설명)만 필요하며, $g(x)$를 모르면 효율적으로 복호할 방법이 알려져 있지 않다. 고파 부호는 오류를 많이 고치면서도, 순열로 위장했을 때 원래 구조를 찾아내기 어렵다는 점이 40년 넘게 유지되었다.

다른 부호로 바꾼 변형들은 위장이 벗겨져 여럿 깨졌다. 1986년 니더라이터(Harald Niederreiter)의 원래 제안도 **리드-솔로몬 부호**(Reed-Solomon code) 계열을 써서 1992년 시델니코프(Vladimir Sidelnikov)와 셰스타코프(Sergey Shestakov)에게 깨졌다. NIST 공모에 제출된 **Classic McEliece**는 니더라이터에게서 '암호문으로 $c$ 대신 신드롬 $He^{T}$를 보내는' 형식만 빌리고, 부호는 고파 부호를 그대로 쓴다. 그래서 암호문이 매우 작다(4.1절).

## 2.2 [체험] 장난감 매클리스 (Windows)

해밍(7,4) 부호를 $G$로 써서 매클리스 암호를 만든다. 오류는 1개($t = 1$)이다. 행렬의 역은 0과 1 위에서 가우스-조르당 소거로 구한다.

```python
# mceliece_toy.py : McEliece encryption with a disguised Hamming(7,4) code (toy, NOT secure)
import random
from hamming import G, decode

random.seed(10)
def mat_mul(A, B):
    return [[sum(A[i][k] * B[k][j] for k in range(len(B))) % 2 for j in range(len(B[0]))] for i in range(len(A))]

def inverse(M):                                   # Gauss-Jordan elimination over GF(2)
    n = len(M)
    A = [row[:] + [int(i == j) for j in range(n)] for i, row in enumerate(M)]
    for col in range(n):
        piv = next((r for r in range(col, n) if A[r][col]), None)
        if piv is None:
            return None
        A[col], A[piv] = A[piv], A[col]
        for r in range(n):
            if r != col and A[r][col]:
                A[r] = [(x + y) % 2 for x, y in zip(A[r], A[col])]
    return [row[n:] for row in A]

# private key: S (scrambler), the Hamming code G, P (permutation)
while True:
    S = [[random.randint(0, 1) for _ in range(4)] for _ in range(4)]
    S_inv = inverse(S)
    if S_inv:
        break
perm = random.sample(range(7), 7)
P = [[int(perm[i] == j) for j in range(7)] for i in range(7)]
P_inv = [list(col) for col in zip(*P)]            # a permutation matrix's inverse is its transpose
G_pub = mat_mul(mat_mul(S, G), P)                 # public key: looks like a random 4x7 matrix
print("public key G' = S G P:")
for row in G_pub:
    print("   ", row)

m = [1, 0, 1, 1]
e = [0] * 7; e[random.randrange(7)] = 1           # one random error bit
c = [(x + y) % 2 for x, y in zip(mat_mul([m], G_pub)[0], e)]
print(f"message {m}, error {e}\nciphertext c = m G' + e = {c}")

c1 = mat_mul([c], P_inv)[0]                       # undo the permutation: (m S) G + e P^-1
mS = decode(c1)                                   # the Hamming decoder removes the single error
m_out = mat_mul([mS], S_inv)[0]                   # undo the scrambler
print(f"c P^-1 = {c1} -> Hamming decode -> m S = {mS} -> m = {m_out} {'OK' if m_out == m else 'WRONG'}")
```

```powershell
# === Windows PowerShell ===
& $py mceliece_toy.py
```

```text
public key G' = S G P:
    [1, 0, 1, 0, 0, 1, 1]
    [1, 1, 0, 1, 0, 1, 0]
    [0, 1, 0, 0, 0, 1, 1]
    [0, 1, 0, 1, 1, 0, 0]
message [1, 0, 1, 1], error [0, 0, 1, 0, 0, 0, 0]
ciphertext c = m G' + e = [1, 0, 0, 1, 1, 0, 0]
c P^-1 = [1, 0, 0, 0, 1, 1, 0] -> Hamming decode -> m S = [1, 1, 0, 0] -> m = [1, 0, 1, 1] OK
```

시드를 고정했으므로 결과는 누가 실행해도 같다. 공개키 $G^{\prime}$에는 해밍 부호의 단위 행렬 부분($G$의 왼쪽 4열)이 보이지 않는다. 오류가 2번 비트에 들어간 암호문을 $P^{-1}$로 되돌리면 오류는 2번에서 1번 자리로 옮겨질 뿐 여전히 1개이므로(부호어 $(mS)G = 1100110$과 1000110은 1번 비트만 다르다), 해밍 복호기가 고쳐 $mS = 1100$을 얻고, $S^{-1}$을 곱해 원래 메시지 1011을 되찾는다.

![장난감 매클리스 실행(mceliece_toy.py, 해밍(7,4) 부호 사용). m=1011을 c=mG′+e=1001100으로 암호화하고, cP⁻¹=1000110을 해밍 복호하여 mS=1100을 얻은 뒤 S⁻¹을 곱해 m=1011을 되찾는다. 오류 e=0010000(1비트)이고 공개키 G′는 4×7 행렬로 해밍 부호의 모양이 드러나지 않는다. 그러나 메시지가 16가지뿐이라 전부 대입하면 바로 풀리므로 원리 확인용이다. 실제 Classic McEliece 348864는 길이 3,488비트, 오류 64개로 오류 위치의 경우의 수가 약 2⁴⁵⁶이다.](/assets/img/posts/2026-12-24-pqc-10-toy-run.svg){: width="860" height="300" }

물론 이 장난감은 메시지가 16가지, 오류 위치가 7가지뿐이어서 공격자가 전부 대입해 보면 곧바로 풀린다. 위장도 약하다. 길이 7, 메시지 4비트, 최소 거리 3인 이진 부호는 사실상 해밍 부호 하나뿐이어서 $G^{\prime}$만 보고도 어떤 부호인지 알 수 있다. 신드롬 복호는 부호 길이 $n$과 오류 수 $t$가 충분히 커야 비로소 어렵다. 실제 Classic McEliece 348864는 부호 길이 $n = 3{,}488$, 고치는 오류 $t = 64$개이다. 이름 348864는 $n = 3488$과 $t = 64$를 이어 쓴 것이다.

## 2.3 [이론] 바탕 문제: 신드롬 복호 문제

공격자가 보는 것은 무작위처럼 보이는 공개 행렬과 암호문뿐이다. 이를 풀려면 다음 문제를 풀어야 한다.

> **신드롬 복호 문제**(syndrome decoding problem): 무작위 검사 행렬 $H$와 신드롬 $s$가 주어졌을 때, $He^{T} = s$이면서 해밍 무게가 $t$ 이하인 오류 벡터 $e$를 찾아라.

1978년 벌리캠프(Elwyn Berlekamp), 매클리스, 판 틸보르흐(Henk van Tilborg)는 이 문제의 일반형이 **NP-완전**(NP-complete)임을 증명했다. NP-완전 문제는 효율적인 풀이법이 알려지지 않은 대표적인 어려운 문제들이다. 다만 NP-완전성은 '가장 어려운 경우'가 있다는 뜻일 뿐, 무작위로 만든 문제나 고파 부호를 숨긴 공개키가 늘 어렵다는 증명은 아니다. 매클리스 암호의 안전성은 40년 넘게 공격을 견뎌 온 경험적 근거에 기댄다.

![부호 기반 암호의 바탕 문제인 신드롬 복호 문제. 무작위처럼 보이는 검사 행렬 H와 신드롬 s가 주어질 때 H·e=s이면서 해밍 무게가 t 이하인 오류 벡터 e를 찾는다. 1978년 벌리캠프·매클리스·판 틸보르흐가 일반 선형 부호의 복호가 NP-완전임을 증명하였다. 가장 좋은 공격은 정보 집합 복호(ISD)로 40년 넘게 개선되었지만 여전히 지수 시간이다. 양자컴퓨터의 쇼어 알고리즘은 해당이 없고, 그로버 등으로 ISD를 일부 빠르게 할 뿐이어서 파라미터로 대응한다.](/assets/img/posts/2026-12-24-pqc-10-sdp.svg){: width="860" height="330" }

오류 위치를 모두 대입해 보는 방법은 $\binom{n}{t}$가지를 시도해야 한다. Classic McEliece 348864에서는 $\binom{3488}{64} \approx 2^{456}$이다. 실제로 가장 좋은 공격은 1962년 프레인지(Eugene Prange)가 시작한 **정보 집합 복호**(information set decoding, ISD)로, 오류가 없을 것 같은 자리를 무작위로 골라 그 자리만으로 메시지를 풀어 보는 방법이다. 348864에서 무작위로 고른 2,720자리가 모두 오류 없는 자리일 확률은 약 $2^{-143}$이므로, 프레인지의 방법은 약 $2^{143}$번 시도해야 한다. 전수 조사보다 훨씬 빠르지만 여전히 지수 시간이며, 이후 개선된 ISD들을 고려하여 348864는 제출팀이 NIST 보안 범주 1(AES-128 수준, 04편 2.2절)로 제시한 파라미터이다. 양자컴퓨터는 그로버 알고리즘으로 ISD의 일부를 빠르게 할 뿐이어서, 부호 길이를 늘려 대응한다.

---

# 3. HQC

## 3.1 [이론] 이진수 위의 LWE

매클리스 암호는 '고치기 쉬운 부호를 숨긴다'는 발상이어서, 숨긴 구조가 드러나면 끝이다. 2016년 아길라르-멜쇼르(Carlos Aguilar-Melchor) 등이 제안한 **HQC**(Hamming Quasi-Cyclic)는 다른 길을 택했다. 부호는 모두가 아는 것을 쓰고, 비밀은 **해밍 무게가 작은 벡터**로 둔다. 구조를 보면 05·06편의 LWE·ML-KEM과 매우 닮았다.

![HQC는 이진수 위의 LWE처럼 생겼다. LWE·ML-KEM은 숫자가 0~q−1(q=3,329)이고 작다는 것은 계수의 절댓값이 작다는 뜻이며 공개키 t=A·s+e, 암호문 u=Aᵀr+e₁, v=tᵀr+e₂+⌈q/2⌋·m, 복호 v−sᵀu 후 반올림, 남는 잡음 eᵀr+e₂−sᵀe₁, 바탕 문제 Module-LWE이다. HQC는 숫자가 0과 1(더하기=XOR)이고 작다는 것은 1의 개수(해밍 무게)가 적다는 뜻이며 공개키 s=x+h·y, 암호문 u=r₁+h·r₂, v=부호(m)+s·r₂+e, 복호 v−u·y 후 오류정정부호로 복호, 남는 잡음 x·r₂+r₁·y+e, 바탕 문제 준순환 신드롬 복호(QCSD)이다. HQC에는 매클리스 같은 숨긴 부호가 없고 비밀은 무게가 작은 x, y뿐이다.](/assets/img/posts/2026-12-24-pqc-10-lwe-vs-hqc.svg){: width="860" height="400" }

HQC의 벡터는 길이 $n$의 비트열이며, 곱셈은 다항식 환 $\mathbb{F}_2[X]/(X^n - 1)$에서 한다. $\mathbb{F}_2$는 0과 1만 있는 체로, 덧셈이 XOR이다. 05편 4.2절의 다항식 곱셈과 같되 계수가 0과 1이고, 05편에서는 $x^n = -1$이어서 넘친 항이 부호를 바꾸어 돌아왔지만 여기서는 $X^n = 1$이어서 그대로 앞으로 돌아온다. 이를 **순환**(cyclic) 곱셈이라 한다. $h$를 곱하는 일은 $h$를 한 칸씩 돌려 쌓은 $n \times n$ **순환 행렬**(circulant matrix)을 곱하는 것과 같고, 이런 순환 행렬 블록으로 이루어진 부호를 **준순환 부호**(quasi-cyclic code)라 한다. 바탕 문제는 **준순환 신드롬 복호**(quasi-cyclic syndrome decoding, QCSD) 문제이다.

1. **키 생성**: 무작위 벡터 $h$, 무게가 $w$로 작은 비밀 $x, y$를 뽑아 $s = x + h\cdot y$를 계산한다. 공개키는 $(h, s)$, 개인키는 $(x, y)$이다(복호에는 $y$만 쓴다). 실제로는 $h$ 대신 $h$를 만드는 32바이트 시드를 보낸다(4.1절).
2. **암호화**: 무게가 작은 $r_1, r_2, e$를 뽑아 $u = r_1 + h\cdot r_2$, $v = \text{부호화}(m) + s\cdot r_2 + e$를 보낸다.
3. **복호**: $v - u\cdot y$를 계산하면 부호화된 메시지에 '무게가 작은 잡음'이 더해진 값이 남는다. 이를 공개된 오류정정부호의 복호기로 고친다.

LWE와 기호를 맞대어 보면 $A \leftrightarrow h$, LWE의 비밀 $s \leftrightarrow y$, 오차 $e \leftrightarrow x$, LWE의 공개키 $t \leftrightarrow s$이다. HQC에서는 $s$가 비밀이 아니라 공개키라는 점에 주의한다.

> **[참고] 증명 — HQC 복호에서 남는 잡음은 무게가 작다**
>
> $\mathbb{F}_2$에서는 빼기와 더하기가 같고(XOR), 다항식 곱셈은 교환법칙이 성립한다. 정의를 대입하면
>
> $$v + u\cdot y = \text{부호화}(m) + (x + hy)\,r_2 + e + (r_1 + hr_2)\,y = \text{부호화}(m) + x r_2 + r_1 y + e$$
>
> 이다. $hyr_2$와 $hr_2y$가 같은 값이어서 지워졌기 때문이다. 남은 잡음 $x r_2 + r_1 y + e$의 무게는, 무게 $a$인 벡터와 무게 $b$인 벡터의 곱이 1을 많아야 $ab$개 가지므로
>
> $$\text{wt}(x r_2 + r_1 y + e) \le w\cdot w_r + w_r\cdot w + w_e$$
>
> 를 넘지 않는다($w_r$, $w_e$는 $r_i$, $e$의 무게). 이 잡음이 오류정정부호가 고칠 수 있는 범위 안에 있으면 복호에 성공한다. $\blacksquare$
>
> 이 상한은 1이 한곳에 몰리는 최악의 경우이다. 실제 HQC-1에서는 상한이 $2 \cdot 66 \cdot 75 + 75 = 9{,}975$로 부호 길이의 절반을 넘으므로, 상한만으로는 복호를 보장할 수 없다. 대신 잡음 비트가 고르게 흩어진다는 확률적 성질을 분석하여 실패 확률을 계산한다. 3.2절의 장난감에서도 상한은 $78$이지만 실측 잡음은 64비트였고, 여러 묶음에 나뉘어 들어갔다.
>
> 06편 2.1절의 ML-KEM에서 $\mathbf{e}^{T}\mathbf{r} + e_2 - \mathbf{s}^{T}\mathbf{e}_1$이 작아서 반올림으로 지울 수 있었던 것과 같은 구조이다. 다만 공격자는 $y$를 모르므로 $hr_2y$ 항을 지울 수 없어, $v$에서 메시지를 꺼낼 수 없다.
{: .prompt-info }

## 3.2 [체험] 장난감 HQC (Windows)

$n = 307$, 비밀 무게 $w = 6$인 장난감 HQC를 만든다. 오류정정부호로는 가장 단순한 **반복 부호**(repetition code)를 쓴다. 메시지 비트 하나를 37번 반복해 보내고, 받는 쪽은 37개 가운데 **다수결**(majority vote)로 원래 비트를 정한다. 비트열은 Python의 큰 정수 하나로 나타내고, 순환 곱셈은 자리 이동과 XOR로 계산한다. 마지막에는 비밀의 무게를 늘려 가며 복호 실패 횟수를 센다.

```python
# hqc_toy.py : the HQC idea with a repetition code (toy parameters, NOT secure)
import random
random.seed(11)
N, W, REP = 307, 6, 37             # ring size (prime), weight of secret vectors, repetitions per bit

def rand_vec():                    # random vector of length N stored as an int (bit i = coefficient i)
    return random.getrandbits(N)
def sparse(w):                     # random vector with exactly w ones
    v = 0
    for i in random.sample(range(N), w):
        v |= 1 << i
    return v
def mul(a, b):                     # product in GF(2)[X]/(X^N - 1): cyclic shifts added with XOR
    out, i = 0, 0
    while b:
        if b & 1:
            out ^= ((a << i) | (a >> (N - i))) & ((1 << N) - 1)
        b >>= 1; i += 1
    return out
def weight(v): return bin(v).count("1")

def encode(bits):                  # repetition code: each bit copied REP times
    return sum(((1 << REP) - 1) << (REP * i) for i, b in enumerate(bits) if b)
def decode(v, k):                  # majority vote inside each block
    return [int(weight((v >> (REP * i)) & ((1 << REP) - 1)) > REP // 2) for i in range(k)]

# key generation: public (h, s = x + h*y), private (x, y) -- both x and y are sparse
h = rand_vec(); x, y = sparse(W), sparse(W)
s = x ^ mul(h, y)

def encrypt(m):
    r1, r2, e = sparse(W), sparse(W), sparse(W)
    u = r1 ^ mul(h, r2)
    v = encode(m) ^ mul(s, r2) ^ e
    return u, v
def decrypt(u, v, k):
    noisy = v ^ mul(u, y)          # = encode(m) + x*r2 + r1*y + e   (the h*y*r2 terms cancel)
    return decode(noisy, k), noisy

m = [1, 0, 1, 1, 0, 0, 1, 0]
u, v = encrypt(m)
out, noisy = decrypt(u, v, len(m))
print(f"message {m} -> decrypted {out} {'OK' if out == m else 'WRONG'}")
noise = noisy ^ encode(m)
blocks = [weight((noise >> (REP * i)) & ((1 << REP) - 1)) for i in range(len(m))]
print(f"noise weight {weight(noise)} of {N} bits, flipped bits per block of {REP}: {blocks}")

# heavier secrets are harder to find but make more noise: count decryption failures
for W in (6, 7, 8, 10):
    h = rand_vec(); x, y = sparse(W), sparse(W)
    s = x ^ mul(h, y)
    fails = sum(decrypt(*encrypt(msg), 8)[0] != msg
                for msg in ([random.randint(0, 1) for _ in range(8)] for _ in range(2000)))
    print(f"weight {W:2d}: {fails:4d} decryption failures in 2000 messages")
```

```powershell
# === Windows PowerShell ===
& $py hqc_toy.py
```

```text
message [1, 0, 1, 1, 0, 0, 1, 0] -> decrypted [1, 0, 1, 1, 0, 0, 1, 0] OK
noise weight 64 of 307 bits, flipped bits per block of 37: [6, 12, 4, 9, 5, 8, 5, 12]
weight  6:    0 decryption failures in 2000 messages
weight  7:    5 decryption failures in 2000 messages
weight  8:   53 decryption failures in 2000 messages
weight 10:  938 decryption failures in 2000 messages
```

시드를 고정했으므로 결과는 누가 실행해도 같다. 8비트 메시지는 307비트에 실려 가며, 복호 직전에 남은 잡음은 64비트이다. 각 37비트 묶음에서 뒤집힌 비트는 많아야 12개로 절반(18.5)에 못 미치므로 다수결이 8비트를 모두 바로잡았다.

![HQC 복호에서 남은 잡음을 오류정정부호가 걸러 내는 모습(hqc_toy.py, 반복 부호). 각 칸은 같은 비트를 37번 반복한 묶음이고 붉은 부분은 뒤집힌 비트 수(실측값)로, 비트 1~8 순서대로 6, 12, 4, 9, 5, 8, 5, 12개이다. 다수결에서는 묶음 안에서 뒤집힌 비트가 18개 이하(점선 아래)이면 원래 비트를 되찾는다. 실측에서 307비트 중 잡음은 64비트(묶음 밖 3비트 포함)이고 가장 나쁜 묶음도 12/37이라 8비트 모두 복구되었다. 실제 HQC는 반복 부호 대신 리드-뮬러와 리드-솔로몬 연접 부호로 훨씬 효율적으로 고친다.](/assets/img/posts/2026-12-24-pqc-10-hqc-noise.svg){: width="860" height="330" }

비밀의 무게를 늘리면 공격자가 비밀을 찾기는 어려워지지만, 참고 상자의 상한 $2w\cdot w_r + w_e$도 커져 잡음이 늘어난다. 무게 6에서는 2,000번 중 한 번도 실패하지 않았지만, 7에서 5번, 8에서 53번, 10에서는 938번 실패했다. 이 실험의 무게 변화는 키와 암호화 양쪽($w = w_r = w_e$)에 함께 적용된다.

![비밀의 무게와 복호 실패의 관계. 2,000번 중 실패 횟수는 무게 6에서 0회(막대 없음), 7에서 5회, 8에서 53회, 10에서 938회이다. 06편 ML-KEM과 같은 균형으로, 실제 HQC는 실패 확률을 2^−128 수준 이하로 맞춘 파라미터를 쓴다.](/assets/img/posts/2026-12-24-pqc-10-failures.svg){: width="860" height="330" }

## 3.3 [이론] 실제 HQC

실제 HQC는 장난감과 같은 구조에 다음을 더한다.

- **길이와 무게**: HQC-1은 $n = 17{,}669$, 비밀 무게 $w = 66$, 암호화용 무게 $w_r = w_e = 75$이다.
- **연접 부호**(concatenated code): 반복 부호 대신, 바깥에 리드-솔로몬 부호를, 안쪽에 **리드-뮬러 부호**(Reed-Muller code)를 겹쳐 쓴다. 안쪽 리드-뮬러 부호는 비트가 많이 뒤집힌 짧은 조각(384비트)을 1바이트로 되돌리고, 바깥 리드-솔로몬 부호는 그래도 틀린 바이트 몇 개를 바이트 단위로 고친다(QR 코드도 리드-솔로몬 부호를 쓴다). HQC-1에서는 복호 직전 비트의 약 3분의 1이 뒤집혀 있을 만큼 잡음이 심하다(장난감은 약 5분의 1). 같은 길이의 반복 부호로는 실패 확률을 약 $2^{-7}$까지밖에 낮추지 못하지만, 연접 부호는 이를 $2^{-128}$ 아래로 낮춘다.
- **복호 실패 확률**: HQC-1의 복호 실패 확률은 $2^{-128}$보다 작도록 설계되었다. 06편 2.3절에서 본 것처럼 복호 실패는 개인키를 알아내는 공격의 실마리가 될 수 있기 때문이다.
- **FO 변환**: 06편 3절의 ML-KEM과 같이 후지사키-오카모토 변환으로 암호문 변조 공격을 막아 IND-CCA2 안전성을 얻는다.

---

# 4. 크기와 표준화

## 4.1 [체험] 키와 암호문 크기 계산 (Windows)

두 방식의 크기는 파라미터로부터 계산할 수 있다. Classic McEliece의 검사 행렬은 $mt \times n$ 크기이며, **체계적 형태**(systematic form) $H = [\,I_{mt} \mid T\,]$로 바꾸면 단위 행렬 $I_{mt}$는 보낼 필요가 없으므로 나머지 $T$($mt \times (n - mt)$)만 공개키로 쓴다. 암호문은 길이 $mt$비트의 신드롬이다. 여기서 $m$은 메시지가 아니라, 고파 부호가 쓰는 유한체 $\mathbb{F}_{2^m}$의 원소 하나를 나타내는 비트 수이다. HQC의 공개키는 시드 32바이트와 $s$($n$비트), 암호문은 $u$($n$비트), $v$($n_1 n_2$비트, 연접 부호의 길이), 그리고 16바이트 **솔트**(salt)이다. 솔트는 암호문마다 새로 뽑는 난수로, 많은 암호문을 한꺼번에 노리는 공격을 어렵게 한다.

```python
# code_sizes.py : public key and ciphertext sizes of code-based KEMs from their parameters
from math import ceil

print("Classic McEliece   m     n    t | public key = mt * ceil((n-mt)/8) | ciphertext = ceil(mt/8)")
for name, m, n, t in (("348864", 12, 3488, 64), ("460896", 13, 4608, 96), ("6688128", 13, 6688, 128),
                      ("6960119", 13, 6960, 119), ("8192128", 13, 8192, 128)):
    mt = m * t
    print(f"  {name:9s}  {m:5d} {n:5d} {t:4d} | {mt} * {ceil((n - mt) / 8)} = {mt * ceil((n - mt) / 8):>9,} B | {ceil(mt / 8):4d} B")

print("\nHQC          n      n1 x n2 | public key = 32 + ceil(n/8) | ciphertext = ceil(n/8) + n1*n2/8 + 16")
for name, n, n1, n2 in (("HQC-1", 17669, 46, 384), ("HQC-3", 35851, 56, 640), ("HQC-5", 57637, 90, 640)):
    nb = ceil(n / 8)
    print(f"  {name}  {n:6d}  {n1:3d} x {n2:3d} | 32 + {nb} = {32 + nb:6,} B | {nb} + {n1 * n2 // 8} + 16 = {nb + n1 * n2 // 8 + 16:6,} B")

print("\nfor comparison  ML-KEM-512: public key   800 B, ciphertext   768 B (category 1, 06)")
print("                ML-KEM-768: public key 1,184 B, ciphertext 1,088 B (category 3, 06)")
```

```powershell
# === Windows PowerShell ===
& $py code_sizes.py
```

```text
Classic McEliece   m     n    t | public key = mt * ceil((n-mt)/8) | ciphertext = ceil(mt/8)
  348864        12  3488   64 | 768 * 340 =   261,120 B |   96 B
  460896        13  4608   96 | 1248 * 420 =   524,160 B |  156 B
  6688128       13  6688  128 | 1664 * 628 = 1,044,992 B |  208 B
  6960119       13  6960  119 | 1547 * 677 = 1,047,319 B |  194 B
  8192128       13  8192  128 | 1664 * 816 = 1,357,824 B |  208 B

HQC          n      n1 x n2 | public key = 32 + ceil(n/8) | ciphertext = ceil(n/8) + n1*n2/8 + 16
  HQC-1   17669   46 x 384 | 32 + 2209 =  2,241 B | 2209 + 2208 + 16 =  4,433 B
  HQC-3   35851   56 x 640 | 32 + 4482 =  4,514 B | 4482 + 4480 + 16 =  8,978 B
  HQC-5   57637   90 x 640 | 32 + 7205 =  7,237 B | 7205 + 7200 + 16 = 14,421 B

for comparison  ML-KEM-512: public key   800 B, ciphertext   768 B (category 1, 06)
                ML-KEM-768: public key 1,184 B, ciphertext 1,088 B (category 3, 06)
```

계산 결과는 각 방식의 제출 문서와 HQC 사양이 밝힌 크기와 일치한다. Classic McEliece 348864와 HQC-1은 NIST 보안 범주 1이므로 같은 범주의 ML-KEM-512와 비교하는 것이 공정하다. Classic McEliece 348864의 공개키는 261,120바이트(약 261 KB)로 ML-KEM-512 공개키의 326배이지만, 암호문은 96바이트로 ML-KEM-512 암호문(768바이트)의 8분의 1이다. HQC-1은 공개키 2,241바이트, 암호문 4,433바이트로 ML-KEM-512보다 약 3~6배 크다.

![KEM 공개키·암호문 크기 비교(로그 눈금, 눈금 한 칸이 10배, 바이트). ML-KEM-512는 공개키 800, 암호문 768, ML-KEM-768은 1,184와 1,088, HQC-1은 2,241과 4,433, HQC-3은 4,514와 8,978, HQC-5는 7,237과 14,421, McEliece 348864는 261,120과 96, McEliece 6688128은 1,044,992와 208이다. McEliece는 공개키가 수백 KB~1 MB를 넘지만 암호문은 가장 작고, HQC는 같은 범주의 ML-KEM보다 3~19배 크다.](/assets/img/posts/2026-12-24-pqc-10-sizes.svg){: width="860" height="490" }

## 4.2 [이론] 표준화 현황과 쓰임새

2026년 12월 현재 부호 기반 KEM의 상황은 다음과 같다.

- **HQC**: 2025년 3월 NIST가 ML-KEM의 예비 KEM으로 선정하였고, **FIPS 207**로 표준화할 예정이다. 다만 초안은 아직 공개되지 않았다.
- **Classic McEliece**: NIST 4라운드에서 선정을 보류하고 국제 표준화의 진행을 지켜보기로 했다. 국제 표준 ISO/IEC 18033-2의 2026년 추록(Amd 2)에는 ML-KEM, FrodoKEM과 함께 포함되었다.
- **BIKE**: HQC와 같은 준순환 부호 기반 4라운드 후보였으나, 2025년 3월 선정되지 않았다.

![부호 기반 KEM의 표준화 현황(2026년 12월). HQC는 2025-03 NIST 선정으로 ML-KEM의 예비 KEM이며 FIPS 207 예정이지만 초안은 미공개이다. Classic McEliece는 NIST 4라운드에서 보류되었고 ISO/IEC 18033-2 Amd 2:2026에 포함되었으며 독일 BSI 등이 권고한다. BIKE는 HQC와 같은 준순환 구조의 4라운드 후보였으나 2025-03 미선정되었다. ML-KEM(격자)에 예상 못 한 약점이 발견될 때를 대비해 전혀 다른 수학(부호)에 기대는 KEM을 준비해 두는 것이다(04편 3.3절).](/assets/img/posts/2026-12-24-pqc-10-status.svg){: width="860" height="330" }

크기의 차이는 쓰임새를 가른다. TLS 1.3처럼 연결마다 새 공개키를 보내는 프로토콜에서는 1 MB 가까운 공개키를 매번 보낼 수 없으므로 Classic McEliece는 어울리지 않는다. 반대로 공개키를 한 번 배포해 두고 짧은 암호문만 자주 주고받는 곳에서는, 오랜 검증을 거친 안전성과 작은 암호문이 장점이 된다. 예를 들어 WireGuard VPN에 양자내성 키 교환을 덧붙이는 오픈소스 Rosenpass는 미리 교환해 두는 장기 고정 키에 Classic McEliece를 쓴다. HQC는 ML-KEM보다 크고 느리지만 일반 프로토콜에도 쓸 수 있는 크기여서, 격자와 다른 수학에 기대는 예비 KEM 역할에 알맞다.

![어디에 어울리는가. Classic McEliece는 공개키 261 KB~1.4 MB, 암호문 96~208 B로 공개키를 한 번 배포해 두고 암호문만 자주 오가는 곳(장기 고정 키, 미리 설치하는 장치 키)에 어울린다. HQC는 공개키 2.2~7.2 KB, 암호문 4.4~14.4 KB로 연결마다 키를 주고받는 TLS 같은 일반 프로토콜에도 쓸 만하며 ML-KEM보다 크고 느리지만 예비로 충분하다. TLS 1.3처럼 매 연결마다 새 공개키를 보내는 프로토콜에 1 MB 공개키는 비현실적이다.](/assets/img/posts/2026-12-24-pqc-10-where.svg){: width="860" height="300" }

---

# 5. 이 편의 정리

- **오류정정부호**는 여유 비트를 덧붙여 뒤집힌 비트를 고친다. 해밍(7,4) 부호에서 신드롬 $Hr^{T}$는 뒤집힌 비트에 해당하는 $H$의 열과 같아 오류 1개를 고쳤고, 오류 2개는 고치지 못했다.
- **매클리스 암호**(1978)는 오류를 잘 고치는 고파 부호를 $G^{\prime} = SGP$로 위장해 공개하고, 무게 $t$인 오류를 일부러 더해 암호화한다. 순열은 오류의 무게를 바꾸지 않으므로 개인키로는 항상 복호된다.
- 공격자는 무작위 부호의 **신드롬 복호 문제**(NP-완전)를 풀어야 한다. 가장 좋은 공격인 정보 집합 복호도 지수 시간이 걸리고, 쇼어 알고리즘은 해당하지 않는다.
- **HQC**는 공개된 부호와 무게가 작은 비밀을 쓰는 '이진수 위의 LWE'이다. 복호하면 무게가 작은 잡음 $xr_2 + r_1y + e$만 남고, 오류정정부호가 이를 고친다. 장난감 실험에서 비밀이 무거울수록 복호 실패가 늘었다(0 → 5 → 53 → 938회).
- Classic McEliece 348864는 공개키 261,120바이트, 암호문 96바이트이고, HQC-1은 공개키 2,241바이트, 암호문 4,433바이트이다.
- HQC는 2025년 3월 ML-KEM의 예비 KEM으로 선정되어 FIPS 207이 될 예정이며, Classic McEliece는 ISO/IEC 18033-2에 포함되었다.
- 다음 11편에서는 지금까지 배운 PQC 알고리즘의 속도와 크기를 OpenSSL로 직접 재어 한자리에서 비교한다.

---

# 확인 문제

> 1. 해밍(7,4) 부호에서 받은 벡터의 신드롬이 0이 아닐 때, 그 값이 뜻하는 것은?
>    ① 메시지 자체
>    ② 뒤집힌 비트 하나에 해당하는 검사 행렬 $H$의 열
>    ③ 부호어의 해밍 무게
>    ④ 생성 행렬 $G$의 행
{: .prompt-tip }

**정답:** **②** $Hr^{T} = He^{T}$이고, 오류가 $j$번째 비트 하나뿐이면 이는 $H$의 $j$번째 열이다(1.1절 참고 상자, 1.2절).

> 2. 매클리스 암호의 공개키 $G^{\prime} = SGP$에서 순열 행렬 $P$의 역할로 가장 알맞은 것은?
>    ① 메시지를 압축한다
>    ② 열의 자리를 바꾸어 고치기 쉬운 부호의 구조를 숨긴다
>    ③ 오류의 개수를 늘린다
>    ④ 암호문을 짧게 만든다
{: .prompt-tip }

**정답:** **②** $S$와 $P$는 고파 부호의 구조를 숨겨 $G^{\prime}$가 무작위 부호처럼 보이게 한다. $P$는 오류의 무게를 바꾸지 않으므로 복호에는 지장이 없다(2.1절).

> 3. 매클리스 복호에서 $cP^{-1}$을 계산한 뒤에도 $G$의 복호기로 오류를 고칠 수 있는 이유는?
>    ① 순열은 오류 벡터의 해밍 무게를 바꾸지 않기 때문에
>    ② $P^{-1}$이 오류를 없애기 때문에
>    ③ 오류가 항상 0이기 때문에
>    ④ $S$가 오류를 고치기 때문에
{: .prompt-tip }

**정답:** **①** $\text{wt}(eP^{-1}) = \text{wt}(e) = t$이므로 $cP^{-1}$은 부호어에 오류 $t$개가 더해진 것이다(2.1절 참고 상자).

> 4. HQC 복호 식 $v + u\cdot y$에서 $h$가 들어 있는 항이 사라지는 이유는?
>    ① $h$가 0이기 때문에
>    ② $hyr_2$와 $hr_2y$가 같은 값이고, 이진수에서는 같은 값을 더하면 0이 되기 때문에
>    ③ 오류정정부호가 $h$를 지우기 때문에
>    ④ $y$가 $h$의 역원이기 때문에
{: .prompt-tip }

**정답:** **②** 다항식 곱셈의 교환법칙과 XOR의 성질($a + a = 0$) 때문이다(3.1절 참고 상자).

> 5. `hqc_toy.py`에서 비밀의 무게를 6에서 10으로 늘렸을 때 일어난 일은?
>    ① 복호 실패가 0회로 줄었다
>    ② 남는 잡음이 커져 복호 실패가 2,000번 중 938회로 늘었다
>    ③ 공개키 크기가 두 배가 되었다
>    ④ 아무 변화가 없었다
{: .prompt-tip }

**정답:** **②** 잡음 무게의 상한 $2w\cdot w_r + w_e$가 커져 반복 부호가 고칠 수 있는 범위를 넘는 경우가 많아졌다(3.2절).

> 6. Classic McEliece 348864에 대한 설명으로 옳은 것은?
>    ① 공개키와 암호문이 모두 ML-KEM보다 작다
>    ② 공개키는 261,120바이트로 매우 크지만 암호문은 96바이트로 매우 작다
>    ③ 2025년 NIST가 FIPS 207로 선정하였다
>    ④ 격자 문제에 기반한다
{: .prompt-tip }

**정답:** **②** 공개키 $mt \times \lceil (n - mt)/8 \rceil = 768 \times 340$바이트, 암호문 $mt/8 = 96$바이트이다. FIPS 207로 예정된 것은 HQC이다(4.1절, 4.2절).

> 7. NIST가 ML-KEM 외에 HQC를 예비 KEM으로 선정한 가장 중요한 이유는?
>    ① HQC가 ML-KEM보다 빠르기 때문에
>    ② HQC의 키가 더 작기 때문에
>    ③ 격자가 아닌 다른 수학(부호)에 기대므로, 격자에 문제가 생겨도 대안이 되기 때문에
>    ④ HQC는 양자컴퓨터로만 구현할 수 있기 때문에
{: .prompt-tip }

**정답:** **③** HQC는 ML-KEM보다 크고 느리지만, 안전성의 근거가 격자와 독립적이라는 점에서 예비 수단이 된다(4.2절).
