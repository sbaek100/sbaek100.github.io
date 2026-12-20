---
title: "[양자내성암호의 기초] 09. 해시 기반 서명 — 램포트에서 SLH-DSA(FIPS 205)까지"
date: 2026-12-23 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - 해시 기반 서명
  - 램포트 서명
  - 머클 트리
  - LMS
  - XMSS
  - SLH-DSA
  - FIPS 205
math: true
mermaid: false
---

> 08편까지의 ML-KEM과 ML-DSA는 '격자 문제가 어렵다'는 가정 위에 서 있다. 이 편에서는 그런 수학적 가정 없이 **해시 함수 하나만으로** 전자서명을 만드는 방법을 처음부터 쌓아 올린다. 한 번만 쓸 수 있는 램포트 서명을 직접 구현하고, 같은 키를 여러 번 쓰면 실제로 위조가 되는 것을 확인한다. 이어 머클 트리로 여러 번 서명하는 상태형 서명(LMS, XMSS)과 그 운영상의 함정, 그리고 상태를 없앤 SLH-DSA(FIPS 205)의 구조를 살펴보고 크기·속도를 측정한다.
{: .prompt-info }

## 학습 목표

이 편을 마치면 다음을 할 수 있다.

1. 램포트 일회용 서명의 키 생성·서명·검증 절차를 설명하고, 그 위조가 해시 함수의 충돌 또는 역상 찾기로 환원됨을 보일 수 있다.
2. 일회용 키를 재사용할 때 잠긴 비트 수의 기댓값을 계산하고, 재사용이 실제 위조로 이어지는 과정을 실습으로 재현할 수 있다.
3. 머클 트리와 인증 경로로 여러 일회용 공개키를 루트 하나로 묶는 원리와 그 안전성을 설명할 수 있다.
4. 빈테르니츠 일회용 서명의 해시 사슬과, 체크섬이 막는 위조를 설명할 수 있다.
5. 상태형 서명(LMS·XMSS)에서 상태 관리가 실패하는 경로와 NIST SP 800-208의 대책을 설명할 수 있다.
6. SLH-DSA의 하이퍼트리·FORS 구조와 서명 크기 공식으로 파라미터 집합 사이의 크기·속도 차이를 설명할 수 있다.

---

## 0. 실습 환경

**표 09-1.** 실습 환경

| 장비 | 주소 | 이 편에서 하는 일 |
|---|---|---|
| Windows 호스트 | — | 램포트 서명·재사용 위조, 머클 트리 서명, 빈테르니츠 체크섬, 상태 복원 사고 재현, SLH-DSA 크기 공식 |
| Ubuntu 26.04 LTS | `192.168.0.31` | OpenSSL로 SLH-DSA 서명·검증, 헤지드·결정적 서명, 속도 비교 |

Python 실습 파일은 `$HOME\pqc\09` 폴더에 저장한다. 1~3절의 파일은 서로를 불러 쓰므로(`import lamport`, `import merkle`) 반드시 같은 폴더에 둔다. 4.3절에는 00편에서 설치한 `slh-dsa` 패키지를 사용한다.

```powershell
# === Windows PowerShell ===
$py = "$HOME\pqc-venv\Scripts\python.exe"
mkdir $HOME\pqc\09 -Force; cd $HOME\pqc\09
```

```bash
# === Ubuntu 26.04 ===
mkdir -p ~/pqc/09 && cd ~/pqc/09
```

---

# 1. 한 번만 쓰는 서명

## 1.1 [이론] 해시 함수만으로 서명할 수 있는가

01편 3.1절에서 본 해시 함수의 **역상 저항성**(preimage resistance)은 '출력 $H(s)$만 보고 입력 $s$를 찾을 수 없다'는 성질이다. 이 성질 하나로 서명을 만들 수 있다. 비밀 $s$를 숨겨 두고 $H(s)$를 공개해 두었다가, 나중에 $s$를 내보이면 '공개해 둔 값의 주인'임을 증명할 수 있기 때문이다. 문제는 이렇게 보이면 $s$가 드러나 다시 쓸 수 없다는 점이다. 그래서 해시 기반 서명은 일회용 서명에서 출발한다.

> **정의 09.1 (일회용 서명)** **일회용 서명**(one-time signature, OTS)은 키 쌍 하나로 메시지 하나에만 서명하도록 설계된 전자서명 방식이다. 같은 개인키로 둘 이상의 메시지에 서명하면 안전성이 보장되지 않는다.

해시 기반 서명은 양자내성 서명 가운데 가장 오래된 계열이다. 그림 09-1처럼 1979년의 아이디어를 40년 넘게 다듬어 오늘의 표준이 되었다.

![해시 기반 서명의 계보. 1979년 램포트 일회용 서명(Lamport)과 머클 트리(Merkle, Winternitz 사슬 포함), 2011년 XMSS(Buchmann 등), 2015년 SPHINCS(상태 없는 서명), 2017~22년 NIST 공모의 SPHINCS+, 2018·19년 RFC 8391 XMSS와 RFC 8554 LMS, 2020년 NIST SP 800-208의 LMS·XMSS 승인, 2024년 FIPS 205 SLH-DSA. 상태형은 펌웨어·코드 서명용, 상태 없는 서명은 범용 예비 수단이다.](/assets/img/posts/2026-12-23-pqc-09-lineage.svg){: width="860" height="330" }
_그림 09-1. 해시 기반 서명의 계보_

## 1.2 [이론] 램포트 일회용 서명

1979년 램포트(Leslie Lamport)가 제안한 **램포트 서명**(Lamport signature)은 다음과 같다. 해시 함수는 SHA-256이라 하자.

1. **키 생성**: 32바이트 난수를 쌍으로 256쌍, 즉 $s_{i,0}, s_{i,1}$($i = 1, \dots, 256$)을 만든다. 이것이 개인키이다. 각각을 해시한 $p_{i,b} = H(s_{i,b})$ 512개가 공개키이다.
2. **서명**: 메시지의 해시 $H(m)$을 256비트 $b_1 b_2 \cdots b_{256}$으로 본다. $i$번째 비트가 $b_i$이면 $s_{i,b_i}$를 내보낸다. 서명은 비밀값 256개이다.
3. **검증**: 서명 속 $i$번째 값을 해시하여 $p_{i,b_i}$와 같은지 256번 확인한다.

그림 09-2는 메시지 해시의 비트에 따라 공개할 비밀을 고르는 과정을 보여 준다.

![램포트 일회용 서명. 개인키는 비트마다 비밀 두 개(s0, s1), 공개키는 각각의 해시 p=H(s)이다. 메시지 해시가 1 0 0 0 0 1 1 0…이면 비트가 0인 자리에서 s0, 1인 자리에서 s1을 서명에 넣는다. 크기는 개인키 16,384 B, 공개키 16,384 B, 서명 8,192 B이다. 검증은 서명 속 값을 해시해 공개키의 해당 칸과 256번 비교하며, 위조하려면 공개되지 않은 s를 p=H(s)에서 거꾸로 찾아야 하므로 해시의 역상 저항성에 기댄다.](/assets/img/posts/2026-12-23-pqc-09-lamport.svg){: width="860" height="400" }
_그림 09-2. 램포트 일회용 서명의 구조_

램포트 서명의 안전성은 다음과 같은 논증으로 해시 함수의 성질에 연결된다.

> **정의 09.2 (안전성 환원)** **안전성 환원**(security reduction)은 어떤 암호 방식을 깨는 공격자가 있다고 가정하고, 그 공격자를 부품으로 써서 바탕 문제(예: 해시 함수의 역상 찾기)를 푸는 알고리즘을 만들 수 있음을 보이는 논증이다. 환원이 성립하면, 바탕 문제가 어려운 한 그 암호 방식도 깨기 어렵다.

> **[참고] 정리 09.1 (램포트 서명의 안전성)** 키 쌍을 한 번만 쓰는 램포트 서명에서, 메시지 $m$ 하나의 서명을 본 공격자가 다른 메시지 $m^{\prime} \ne m$의 유효한 서명을 만들었다면, 그 공격자를 이용해 (가) $H(m^{\prime}) = H(m)$인 **충돌**을 찾거나 (나) 어떤 공개값 $p_{i,b}$의 **역상**을 찾을 수 있다.
>
> **증명.** 두 경우로 나눈다.
>
> (가) $H(m^{\prime}) = H(m)$이면 $m \ne m^{\prime}$인 해시 충돌을 찾은 것이다.
>
> (나) $H(m^{\prime}) \ne H(m)$이면 두 해시가 다른 비트 위치 $j$가 적어도 하나 있다. 그 자리에서 $m^{\prime}$의 서명에 필요한 값은 $s_{j,\,1-b_j}$인데, $m$의 서명에는 $s_{j,\,b_j}$만 들어 있었으므로 $s_{j,\,1-b_j}$는 한 번도 공개된 적이 없다. 그런데 위조 서명이 검증을 통과했으므로 위조 서명 속 $j$번째 값 $x$는 $H(x) = p_{j,\,1-b_j}$를 만족한다. 즉 공격자는 공개값 $p_{j,\,1-b_j}$의 역상 $x$를 찾았다. 실제 환원에서는 역상을 구하고 싶은 값 $y$(무작위 입력의 해시)를 512칸 중 무작위로 고른 한 칸의 공개값 자리에 심어 두고, 나머지 511칸의 비밀값은 환원이 직접 만들어 둔다. $y$는 다른 공개값과 구별되지 않으므로 공격자의 행동은 심은 위치와 무관하다. (나)의 경우에는 $m$의 서명에서 공개되지 않으면서 위조에 쓰이는 칸이 적어도 하나 있으므로, 심은 칸이 바로 그런 칸일 확률은 $1/512$ 이상이다. 그런 칸은 $m$의 서명에 필요하지 않으므로 환원은 $m$에 정상적으로 서명해 줄 수 있다. 따라서 (나)의 경우로 위조에 성공하는 공격자는 적어도 $1/512$의 확률로 $y$의 역상을 찾아 준다.
>
> 따라서 SHA-256에서 충돌이나 역상을 찾기 어렵다면 램포트 서명을 위조하기도 어렵다. $\blacksquare$
>
> 이처럼 '서명을 깨면 해시 함수도 깰 수 있다'는 논리가 정의 09.2의 안전성 환원이다. 해시 기반 서명의 안전성은 모두 이런 환원으로 해시 함수의 성질에 연결된다. 양자컴퓨터는 그로버 알고리즘(02편 3.3절)으로 역상 찾기를 제곱근만큼 빠르게 할 뿐이므로, 해시 출력을 충분히 길게 하면 대응할 수 있다.
{: .prompt-info }

## 1.3 [체험] 램포트 서명 직접 만들기 (Windows)

```python
# lamport.py : Lamport one-time signature built from SHA-256 only
import hashlib, secrets

def H(b): return hashlib.sha256(b).digest()

def bits(digest):                       # 256 bits of the message hash, most significant first
    return [(digest[i // 8] >> (7 - i % 8)) & 1 for i in range(256)]

def keygen():
    sk = [[secrets.token_bytes(32), secrets.token_bytes(32)] for _ in range(256)]
    pk = [[H(a), H(b)] for a, b in sk]
    return sk, pk

def sign(sk, msg):                      # reveal one secret of each pair, chosen by the hash bit
    return [sk[i][b] for i, b in enumerate(bits(H(msg)))]

def verify(pk, msg, sig):
    return all(H(s) == pk[i][b] for i, (s, b) in enumerate(zip(sig, bits(H(msg)))))

if __name__ == "__main__":
    sk, pk = keygen()
    msg = b"pay 10 to Bob"
    sig = sign(sk, msg)
    print(f"private key {256 * 2 * 32} bytes, public key {256 * 2 * 32} bytes, signature {len(sig) * 32} bytes")
    print(f"first hash bits of the message : {''.join(map(str, bits(H(msg))[:16]))}...")
    print(f"verify original message : {verify(pk, msg, sig)}")
    print(f"verify changed message  : {verify(pk, b'pay 90 to Bob', sig)}")
```

```powershell
# === Windows PowerShell ===
& $py lamport.py
```

```text
private key 16384 bytes, public key 16384 bytes, signature 8192 bytes
first hash bits of the message : 1000011010010011...
verify original message : True
verify changed message  : False
```

키는 실행할 때마다 새로 만들지만 결과는 늘 같다. 개인키와 공개키는 각각 16KB, 서명은 8KB이다. 메시지를 바꾸면 해시 비트가 달라져 공개된 적 없는 비밀이 필요하므로 검증에 실패한다. 코드에 쓰인 것은 `hashlib.sha256`과 난수(`secrets`)뿐이다.

## 1.4 [체험] 같은 키로 여러 번 서명하면 (Windows)

같은 램포트 키로 두 번째 메시지에 서명하면, 두 메시지의 해시 비트가 다른 자리에서는 $s_{i,0}$과 $s_{i,1}$이 **둘 다** 공개된다. 그 자리는 공격자가 0과 1을 마음대로 고를 수 있게 된다. 아직 한쪽만 공개된 자리를 이 편에서는 **잠긴 비트**라고 부른다. 위조하려면 잠긴 비트가 모두 맞아떨어지는 메시지를 찾아야 하므로, 위조에 필요한 시도는 약 $2^{(\text{잠긴 비트 수})}$번이다. 아래 실습은 메시지 8개에 차례로 서명하면서 잠긴 비트를 세고, 마지막에 실제로 위조한다.

```python
# lamport_reuse.py : what happens when one Lamport key signs many messages
import random
from lamport import keygen, sign, verify, bits, H

random.seed(9)
sk, pk = keygen()
known = [[None, None] for _ in range(256)]      # secrets the attacker has seen in signatures
print("signatures  locked bits  forgery work")
for k in range(1, 9):
    msg = f"invoice {k}".encode()
    for i, (s, b) in enumerate(zip(sign(sk, msg), bits(H(msg)))):
        known[i][b] = s
    locked = sum(1 for a, b in known if a is None or b is None)
    print(f"{k:10d}  {locked:11d}  about 2^{locked}")

# with 8 signatures only a few bits are locked: search for a message the attacker can sign
tries = 0
while True:
    tries += 1
    fake = f"pay {random.randint(1000, 999999)} to Eve".encode()
    hb = bits(H(fake))
    if all(known[i][b] is not None for i, b in enumerate(hb)):
        forged = [known[i][b] for i, b in enumerate(hb)]
        break
print(f"forged message {fake.decode()!r} after {tries} tries, verifies: {verify(pk, fake, forged)}")
```

```powershell
# === Windows PowerShell ===
& $py lamport_reuse.py
```

```text
signatures  locked bits  forgery work
         1          256  about 2^256
         2          134  about 2^134
         3           61  about 2^61
         4           30  about 2^30
         5           18  about 2^18
         6           12  about 2^12
         7            7  about 2^7
         8            5  about 2^5
forged message 'pay 5062 to Eve' after 88 tries, verifies: True
```

서명할 메시지와 위조 시도용 난수 시드를 고정했으므로 이 결과는 누가 실행해도 같다(키는 매번 다르지만 잠긴 비트는 메시지의 해시로만 정해진다). 두 번만 써도 안전성이 256비트에서 134비트로 절반 가까이 줄고, 네 번이면 $2^{30}$(약 10억 번)으로 일반 PC로 계산할 수 있는 수준이 된다. 여덟 번 쓴 키는 88번의 시도만으로 'Eve에게 5,062를 지급하라'는 위조 서명을 만들어 냈다. 잠긴 비트가 5개이면 무작위 메시지 하나가 통과할 확률은 $1/2^5$이므로 평균 32번 시도가 필요하며, 이번 실행의 88번은 평균보다 시도가 많았던 경우이다. 참고로 한 번만 쓴 키의 $2^{256}$은 이미 서명된 메시지를 보고 다른 메시지를 위조하는 비용이다. 공격자가 서명받을 메시지를 고를 수 있다면 정리 09.1 (가)의 충돌 찾기($2^{128}$)가 공격 비용의 상한이 된다.

> **[참고] 정리 09.2 (잠긴 비트의 기댓값)** 서로 다른 메시지 $k$개($k \ge 1$)의 해시 비트가 각 자리에서 서로 독립이고 0과 1이 반반이라고 가정하자(해시 함수를 무작위 함수로 보는 가정). 같은 램포트 키로 이 $k$개 메시지에 서명한 뒤 잠긴 비트 수의 기댓값은 $256 / 2^{k-1}$이다.
>
> **증명.** 어떤 자리가 잠겨 있으려면 $k$개 메시지의 그 자리 비트가 모두 같아야 한다. 모두 0일 확률과 모두 1일 확률이 각각 $(1/2)^k$이므로 한 자리가 잠겨 있을 확률은
>
> $$2 \times \left(\tfrac{1}{2}\right)^{k} = \frac{1}{2^{k-1}}$$
>
> 이다. 기댓값의 선형성에 의해 256자리 중 잠긴 자리 수의 기댓값은 $256 / 2^{k-1}$, 즉 $k = 1, 2, \dots, 8$에서 256, 128, 64, 32, 16, 8, 4, 2이다. $\blacksquare$
>
> 실측값 256, 134, 61, 30, 18, 12, 7, 5는 이 기댓값 근처에서 흔들린다(그림 09-3). 한 번의 실행에서 나온 값이므로 이 정도 차이는 자연스럽다.
{: .prompt-info }

![같은 램포트 키로 여러 번 서명할 때 잠긴 비트 수의 실측값. 1번 256, 2번 134, 3번 61, 4번 30, 5번 18, 6번 12, 7번 7, 8번 5이며 점선은 이론값 256/2^(k−1)이다. 위조에 필요한 시도는 약 2^(잠긴 비트)이고, 8번 서명 후에는 5비트만 잠겨 88번 시도로 위조에 성공하였다.](/assets/img/posts/2026-12-23-pqc-09-reuse.svg){: width="860" height="360" }
_그림 09-3. 램포트 키를 재사용할 때 잠긴 비트 수(실측값과 이론값)_

이것이 '일회용'의 의미이다. 07편 3절에서 슈노르 서명의 nonce를 다시 쓰면 비밀키가 통째로 드러났던 것처럼, 해시 기반 서명에서는 일회용 키를 다시 쓰는 순간 위조가 가능해진다.

---

# 2. 여러 번 서명하기: 머클 트리와 상태

## 2.1 [이론] 머클 트리로 일회용 공개키를 묶는다

일회용 키 쌍을 미리 여러 개 만들어 두면 여러 번 서명할 수 있다. 하지만 공개키가 키 개수만큼 늘어나면 곤란하다. 1979년 머클(Ralph Merkle)은 일회용 공개키들을 **머클 트리**(Merkle tree, 해시 트리)로 묶어 루트 하나만 공개하는 방법을 제안했다.

> **정의 09.3 (머클 트리와 인증 경로)** 높이 $h$인 **머클 트리**(Merkle tree)는 일회용 공개키 $2^{h}$개 각각의 해시를 **잎**(leaf)으로 두고, 이웃한 두 노드를 이어 붙여 해시한 값을 부모 노드로 삼는 일을 **루트**(root)에 이를 때까지 반복한 이진 트리이다. 한 잎의 **인증 경로**(authentication path)는 그 잎에서 루트까지 올라가는 길 위 각 노드의 **형제 노드**(sibling node)를 차례로 모은 해시 $h$개이다.

이 방식에서 공개키는 루트 32바이트뿐이다(그림 09-4).

![머클 트리. 일회용 공개키 pk0~pk7을 해시한 잎 8개를 둘씩 이어 붙여 해시하며 루트까지 올라간다. 잎 5로 서명할 때 검증자는 잎 5, h1·2, h2·1, 루트(파란 칸)를 계산하고, 서명에는 형제 노드인 잎 4, h1·3, h2·0(붉은 칸, 인증 경로) 3개를 넣어 준다.](/assets/img/posts/2026-12-23-pqc-09-merkle.svg){: width="860" height="400" }
_그림 09-4. 머클 트리와 인증 경로_

서명할 때는 $i$번째 일회용 키로 서명하고, 그 일회용 공개키와 함께 $i$번째 잎의 인증 경로를 넣어 준다. 높이 $h$인 트리에서 인증 경로는 해시 $h$개이다. 검증자는 일회용 서명을 확인한 뒤, 잎에서 시작해 인증 경로로 루트를 다시 계산하여 공개된 루트와 비교한다.

> **[참고] 정리 09.3 (머클 트리 서명의 정확성과 안전성)** (가) 정직하게 만든 머클 트리 서명은 항상 검증을 통과한다. (나) 각 일회용 키를 한 번만 쓸 때, 머클 트리 서명을 위조하는 공격자를 이용하면 해시 함수의 충돌을 찾거나 일회용 서명을 위조할 수 있다.
>
> **증명.** (가) **정확성.** 서명자가 정직하면 인증 경로는 실제 트리의 형제 노드이다. 검증자가 잎에서 시작해 각 높이에서 (자기 노드, 형제 노드)를 올바른 순서로 이어 붙여 해시하는 과정은 트리를 만들 때의 계산과 똑같으므로, 마지막에 얻는 값은 루트와 같다.
>
> (나) **안전성.** 공격자가 주장한 잎 번호의 실제 일회용 공개키 $pk$와 다른 $pk^{\ast}$(다른 잎의 키를 끌어다 쓴 경우 포함)로 검증을 통과했다고 하자. 검증자가 계산한 노드열을 $v_0 = H(pk^{\ast}), v_1, \dots, v_h = \text{루트}$라 하고, 실제 트리에서 같은 잎 번호 위치의 노드열을 $u_0, u_1, \dots, u_h = \text{루트}$라 하자. $v_0 \ne u_0$이거나 $pk^{\ast} \ne pk$이면서 $v_0 = u_0$인 경우로 나뉜다. 뒤의 경우는 곧바로 $H(pk^{\ast}) = H(pk)$인 충돌이다. 앞의 경우, $v_h = u_h$이므로 $v_j \ne u_j$이면서 $v_{j+1} = u_{j+1}$인 가장 높은 $j$가 존재한다. 그 높이에서 해시의 입력은 ($v_j$와 형제 노드를 이은 것)과 ($u_j$와 실제 형제를 이은 것)으로 서로 다르지만(잎 번호가 같으므로 $v_j$와 $u_j$는 이어 붙이는 순서상 같은 자리에 놓이고, 길이도 같다) 출력은 같으므로, 이것도 해시 충돌이다. 따라서 해시 충돌을 찾기 어렵다면 트리에 없는 키를 끼워 넣을 수 없고, 공격자는 트리에 있는 일회용 키의 서명을 위조해야 하는데 이는 정리 09.1에 의해 어렵다. 엄밀한 환원에서는 공격자가 어느 잎을 노릴지 미리 알 수 없으므로 하나의 잎을 추측하여 일회용 서명 문제를 심어 두며, 이 때문에 성공 확률이 최대 $2^h$배 줄어든다(잎의 수만큼의 손실). $\blacksquare$
{: .prompt-info }

## 2.2 [체험] 머클 트리 서명 (Windows)

1.3절의 `lamport.py`를 불러 써서, 램포트 키 8개를 높이 3인 머클 트리로 묶는다.

```python
# merkle.py : many one-time keys under one Merkle root (a tiny stateful signature)
from lamport import keygen, sign, verify, H

HEIGHT = 3                                    # 2^3 = 8 one-time keys
keys = [keygen() for _ in range(2 ** HEIGHT)]
leaves = [H(b"".join(a + b for a, b in pk)) for sk, pk in keys]

levels = [leaves]                             # levels[0] = leaves, levels[-1] = [root]
while len(levels[-1]) > 1:
    prev = levels[-1]
    levels.append([H(prev[i] + prev[i + 1]) for i in range(0, len(prev), 2)])
root = levels[-1][0]

def mt_sign(index, msg):
    sk, pk = keys[index]
    path, i = [], index
    for level in levels[:-1]:                 # sibling of each node on the way up
        path.append(level[i ^ 1])
        i //= 2
    return index, sign(sk, msg), pk, path

def mt_verify(root, msg, signature):
    index, ots_sig, pk, path = signature
    if not verify(pk, msg, ots_sig):          # 1) one-time signature is valid for this pk
        return False
    node, i = H(b"".join(a + b for a, b in pk)), index
    for sibling in path:                      # 2) this pk really is leaf 'index' under root
        node = H(node + sibling) if i % 2 == 0 else H(sibling + node)
        i //= 2
    return node == root

if __name__ == "__main__":
    print(f"public key = root only: {root.hex()[:16]}... ({len(root)} bytes)")
    s = mt_sign(5, b"firmware v1.2")
    print(f"signed with leaf {s[0]}, auth path = {len(s[3])} hashes: " + ", ".join(p.hex()[:8] for p in s[3]))
    print(f"signature size: index + Lamport 8192 + Lamport pk 16384 + path {32 * HEIGHT} = {4 + 8192 + 16384 + 32 * HEIGHT} bytes")
    print(f"verify            : {mt_verify(root, b'firmware v1.2', s)}")
    print(f"verify other msg  : {mt_verify(root, b'firmware v6.6', s)}")
    fake = (4, s[1], s[2], s[3])              # claim the same signature came from leaf 4
    print(f"verify wrong index: {mt_verify(root, b'firmware v1.2', fake)}")
```

```powershell
# === Windows PowerShell ===
& $py merkle.py
```

```text
public key = root only: be25cafc54620441... (32 bytes)
signed with leaf 5, auth path = 3 hashes: bf874452, cc53851e, c20ff35c
signature size: index + Lamport 8192 + Lamport pk 16384 + path 96 = 24676 bytes
verify            : True
verify other msg  : False
verify wrong index: False
```

해시 값은 키가 매번 새로 만들어지므로 실행마다 다르고, 나머지는 같다. 공개키는 32바이트로 줄었다. 인증 경로는 해시 3개이며, 서명을 '잎 4에서 나온 것'이라고 거짓 표시하면 루트 계산이 어긋나 검증에 실패한다. 이 장난감은 램포트 공개키를 통째로 서명에 넣어 24,676바이트나 되지만, 실제 방식은 2.3절의 빈테르니츠 서명을 써서 일회용 공개키를 서명에 넣지 않으므로 훨씬 작다(2.3절 끝에서 설명한다). 그림 09-5는 서명의 구성과 검증 단계를 정리한 것이다.

![머클 서명의 구성과 검증(merkle.py: 높이 3, 잎 8개). 서명은 잎 번호 4 B, 램포트 서명 8,192 B, 램포트 공개키 16,384 B, 인증 경로 32×3=96 B로 합계 24,676 B이며, 트리를 키워도 늘어나는 것은 인증 경로(높이×32 B)뿐이다. 검증은 ① 램포트 서명이 램포트 공개키로 검증되는지, ② 공개키를 해시한 잎에서 경로로 올라가 루트를 계산하고, ③ 계산한 루트가 공개된 루트와 같은지 확인한다. 잎마다 한 번만 쓸 수 있으므로 서명자는 다음 잎 번호를 기억해야 한다.](/assets/img/posts/2026-12-23-pqc-09-merkle-sig.svg){: width="860" height="300" }
_그림 09-5. 머클 서명의 구성과 검증_

## 2.3 [이론] 빈테르니츠 일회용 서명: 해시 사슬

램포트 서명은 비트 하나마다 32바이트 값을 하나씩 내보내므로 크다. 빈테르니츠 서명은 비트 여러 개를 묶은 '숫자' 하나를 해시 사슬 하나로 서명한다.

> **정의 09.4 (해시 사슬과 빈테르니츠 일회용 서명)** 비밀값 $sk$에 해시 함수 $H$를 $j$번 거듭 적용한 값을 $H^{j}(sk)$라 할 때, 열 $sk, H(sk), \dots, H^{w-1}(sk)$를 길이 $w$의 **해시 사슬**(hash chain)이라 한다. **빈테르니츠 일회용 서명**(Winternitz one-time signature, WOTS)은 사슬의 끝값 $pk = H^{w-1}(sk)$를 공개키로 두고, 숫자 $x$($0 \le x \le w-1$)의 서명으로 $H^{x}(sk)$를 내보내는 일회용 서명이다. 검증자는 서명에 $H$를 $w-1-x$번 더 적용한 값이 $pk$와 같은지 확인한다. 실제로는 메시지 해시를 숫자 여러 개로 나누어 숫자마다 사슬 하나를 쓰고, 정의 09.5의 체크섬 숫자도 함께 서명한다.

![빈테르니츠 일회용 서명. sk에서 H1, H2, …, H8을 거쳐 pk까지 해시 사슬을 만든다. 숫자 6을 서명하려면 sk를 6번 해시한 값(H6)을 내보내고, 검증자는 이를 9−6=3번 더 해시해 pk와 비교한다(이 그림은 w=10). w=16(XMSS·SLH-DSA, LMS에서는 w=4비트 설정)이면 SHA-256 해시 256비트를 4비트 숫자 64개로 나누고 체크섬 숫자 3개를 더해 사슬 67개, 서명 67×32=2,144 B로 램포트의 8,192 B보다 작다. 사슬이 길수록 서명은 작지만 계산이 늘고, 누구나 사슬을 앞으로 더 해시할 수 있으므로 숫자를 키우는 위조를 체크섬으로 막는다.](/assets/img/posts/2026-12-23-pqc-09-wots.svg){: width="860" height="340" }
_그림 09-6. 빈테르니츠 일회용 서명의 해시 사슬_

그림 09-6은 $w = 10$인 사슬의 예이다. $w = 16$이면 숫자 하나가 4비트이므로 256비트 해시는 숫자 64개가 되고, 사슬 64개(+ 체크섬 3개)로 서명한다. 서명은 $67 \times 32 = 2{,}144$바이트로 램포트의 4분의 1 정도이다. 대신 서명·검증에 해시 계산이 더 든다. 이 $w$가 크기와 속도를 맞바꾸는 손잡이이며, LMS·XMSS·SLH-DSA 모두 이 사슬을 기본 부품으로 쓴다.

WOTS에는 머클 서명을 작게 만드는 성질이 하나 더 있다. 검증자가 서명 값을 사슬 끝까지 더 해시하면 일회용 공개키가 저절로 계산되므로, 공개키를 서명에 넣을 필요가 없다. 검증자는 이렇게 계산한 공개키의 해시를 잎으로 삼아 루트까지 올라가면 된다. 그래서 실제 머클 서명은 'WOTS 서명 + 인증 경로'뿐이다.

해시 사슬에는 약점이 하나 있다. 숫자 $x$의 서명 $H^x(sk)$를 본 사람은 누구나 한 번 더 해시하여 $x+1$의 서명을 만들 수 있다. 즉 **숫자를 키우는** 위조는 아무 비용 없이 가능하다. 이를 막는 장치가 체크섬이다.

> **정의 09.5 (체크섬)** 메시지 숫자열 $x_1, \dots, x_\ell$($0 \le x_i \le w-1$)의 **체크섬**(checksum)은 $C = \sum_{i} (w-1-x_i)$이다. WOTS는 $C$를 최댓값 $\ell(w-1)$까지 담을 수 있는 고정된 자릿수의 $w$진법 숫자로 적고, 그 숫자들도 메시지 숫자와 똑같이 사슬로 서명한다.

> **[참고] 정리 09.4 (체크섬의 역할)** 서로 다른 두 메시지 숫자열에 각각 체크섬 숫자를 붙인 두 숫자열을 자리별로 비교하면, 위조하려는 쪽에는 서명된 쪽의 같은 자리 숫자보다 작은 숫자가 적어도 하나 있다. 따라서 공개된 WOTS 서명에서 사슬을 앞으로만 계산하여 다른 메시지 숫자열의 서명을 만들 수는 없으며, 적어도 한 사슬에서 해시의 역상을 찾아야 한다.
>
> **증명.** 서명된 숫자열을 $x_1, \dots, x_\ell$, 위조하려는 숫자열을 $$x^{\prime}_1, \dots, x^{\prime}_\ell$$(서로 다름)이라 하고, 체크섬을 $C = \sum_i (w-1-x_i)$, $C^{\prime} = \sum_i (w-1-x^{\prime}_i)$라 하자. 사슬은 앞으로만 계산할 수 있으므로, 공격자가 공개된 값만으로 위조하려면 메시지 숫자와 체크섬 숫자 모두 **줄어들지 않아야** 한다.
>
> 어떤 메시지 숫자가 하나라도 줄어들면($x^{\prime}_i < x_i$) 그 사슬을 뒤로 계산해야 하므로 곧바로 역상 찾기가 된다. 따라서 남은 경우는 메시지 숫자가 모두 줄어들지 않는 경우뿐이다. 메시지 숫자가 모두 줄어들지 않고($x^{\prime}_i \ge x_i$) 적어도 하나는 커졌다면, $C^{\prime} = \sum_i (w-1-x^{\prime}_i) < \sum_i (w-1-x_i) = C$이다. 체크섬은 최댓값 $\ell(w-1)$까지 담을 수 있는 고정된 자릿수의 $w$진법 숫자로 적으므로, $C^{\prime} < C$이면 두 수를 높은 자리부터 비교할 때 처음 달라지는 자리에서 $C^{\prime}$의 숫자가 $C$의 숫자보다 작다. 즉 체크섬 숫자 중 적어도 하나는 **줄어들어야** 하고, 그 사슬은 뒤로 계산해야 한다. 이는 해시의 역상을 찾는 일이다. $\blacksquare$
{: .prompt-info }

## 2.4 [체험] 체크섬이 없을 때와 있을 때 (Windows)

이해를 돕기 위해 0~9의 숫자 네 개로 된 '금액'을 직접 서명하는 장난감을 만든다($w = 10$). 0100을 서명한 뒤, 공격자가 사슬을 앞으로 해시하여 0900을 위조해 본다.

```python
# wots.py : Winternitz hash chains, and why the checksum is needed (toy: sign 4 decimal digits)
import hashlib, secrets

W = 10                                        # each digit 0..9 -> a chain of 9 hash steps
def H(b): return hashlib.sha256(b).digest()
def chain(x, steps):
    for _ in range(steps):
        x = H(x)
    return x

def digits_with_checksum(amount, use_checksum):
    d = [int(c) for c in f"{amount:04d}"]
    if use_checksum:                          # checksum = sum of (9 - digit), written as 2 digits
        cs = sum(W - 1 - x for x in d)
        d += [cs // 10, cs % 10]
    return d

def keygen(n):
    sk = [secrets.token_bytes(32) for _ in range(n)]
    return sk, [chain(s, W - 1) for s in sk]  # public key = end of each chain

def sign(sk, digits):   return [chain(s, x) for s, x in zip(sk, digits)]
def verify(pk, digits, sig):
    return all(chain(s, W - 1 - x) == p for s, x, p in zip(sig, digits, pk))

for use_checksum in (False, True):
    n = 6 if use_checksum else 4
    sk, pk = keygen(n)
    d = digits_with_checksum(100, use_checksum)
    sig = sign(sk, d)
    # attacker wants amount 0900: move every chain FORWARD where the new digit is larger
    d_fake = digits_with_checksum(900, use_checksum)
    forged = [chain(s, y - x) if y >= x else s for s, x, y in zip(sig, d, d_fake)]
    blocked = [i for i, (x, y) in enumerate(zip(d, d_fake)) if y < x]
    print("with checksum:" if use_checksum else "without checksum:")
    print(f"   signed 0100 as digits {d} -> verify {verify(pk, d, sig)}")
    print(f"   forged 0900 as digits {d_fake} -> verify {verify(pk, d_fake, forged)}, chains needing a backward step: {blocked}")
print(f"signature size for SHA-256 digests with w=16: 64 + 3 chains = 67 x 32 = {67 * 32} bytes (Lamport 8192)")
```

```powershell
# === Windows PowerShell ===
& $py wots.py
```

```text
without checksum:
   signed 0100 as digits [0, 1, 0, 0] -> verify True
   forged 0900 as digits [0, 9, 0, 0] -> verify True, chains needing a backward step: []
with checksum:
   signed 0100 as digits [0, 1, 0, 0, 3, 5] -> verify True
   forged 0900 as digits [0, 9, 0, 0, 2, 7] -> verify False, chains needing a backward step: [4]
signature size for SHA-256 digests with w=16: 64 + 3 chains = 67 x 32 = 2144 bytes (Lamport 8192)
```

체크섬이 없으면 두 번째 사슬을 8번 더 해시하는 것만으로 0100이 0900으로 위조된다. 체크섬이 있으면 0900의 체크섬은 27로, 0100의 35보다 작다. 둘째 체크섬 숫자(5 → 7)는 앞으로 갈 수 있지만, 첫째 체크섬 숫자(3 → 2)는 뒤로 가야 하므로 위조가 실패한다(그림 09-7).

![체크섬의 역할. 서명한 0100은 숫자 [0,1,0,0]과 체크섬 [3,5], 위조할 0900은 [0,9,0,0]과 체크섬 [2,7]이다. 1→9와 5→7은 사슬을 앞으로 해시하면 되지만 3→2는 뒤로 가야 한다. 체크섬이 없으면 위조가 성공하고, 체크섬이 있으면 숫자를 키운 만큼 체크섬이 줄어 어떤 체크섬 숫자는 반드시 뒤로 가야 하므로 역상 찾기가 필요해 검증에 실패한다.](/assets/img/posts/2026-12-23-pqc-09-checksum.svg){: width="860" height="310" }
_그림 09-7. 체크섬이 막는 위조_

---

# 3. 상태형 서명: LMS와 XMSS

## 3.1 [이론] LMS와 XMSS

빈테르니츠 일회용 서명을 머클 트리로 묶어 실제로 표준화한 방식이 상태형 해시 기반 서명이다.

> **정의 09.6 (상태형 해시 기반 서명)** **상태형 해시 기반 서명**(stateful hash-based signature)은 일회용 서명 키 여러 개를 머클 트리로 묶은 서명 방식으로, 서명자가 다음에 쓸 잎 번호라는 **상태**(state)를 기억하고 서명할 때마다 갱신해야 한다. 서명할 수 있는 횟수는 트리의 잎 수로 제한된다.

표준화된 상태형 서명은 XMSS와 LMS이다.

- **XMSS**(eXtended Merkle Signature Scheme): 2011년 부흐만(Johannes Buchmann) 등이 제안하였고 2018년 RFC 8391로 공개되었다.
- **LMS**(Leighton-Micali Signature): 1995년 등록된(1993년 출원) 레이턴(Tom Leighton)과 미칼리(Silvio Micali)의 특허에서 출발하여 2019년 RFC 8554로 공개되었다. 트리를 여러 층으로 쌓은 HSS(Hierarchical Signature System)도 함께 정의한다.
- NIST는 2020년 10월 **SP 800-208**로 LMS·HSS와 XMSS·XMSS^MT를 승인하였다. 미국 국가안보시스템용 CNSA 2.0은 소프트웨어·펌웨어 서명에 LMS·XMSS를 쓰도록 하였으며, CNSA 2.0에는 SLH-DSA가 포함되어 있지 않다.

잎을 다시 쓰면 1.4절처럼 일회용 키를 재사용한 것이 되어 위조가 가능해진다. 또 높이 20인 트리로는 $2^{20}$번, 약 100만 번만 서명할 수 있다. 높이 20인 트리의 서명 크기는 표 09-2와 같다.

**표 09-2.** 높이 20 트리의 상태형 서명 크기(SHA-256, $n = 32$바이트, 단일 트리)

| 방식 | 숫자 하나의 크기 | WOTS 사슬 수 | 서명 크기 |
|---|---|---|---|
| LMS (LM-OTS W8) | 8비트 | 34 | 1,772 B |
| LMS (LM-OTS W4) | 4비트 ($w = 16$) | 67 | 2,828 B |
| XMSS | 4비트 ($w = 16$) | 67 | 2,820 B |

LMS 서명은 잎 번호 4바이트, 일회용 서명(형식 식별자 4바이트 + 무작위값 32바이트 + 사슬 수 × 32바이트), 형식 식별자 4바이트, 인증 경로 $20 \times 32$바이트로 이루어진다(RFC 8554). XMSS 서명은 잎 번호 4바이트, 무작위값 32바이트, WOTS 서명, 인증 경로로 이루어진다(RFC 8391). 그림 09-8은 상태형 서명과 4절의 상태 없는 서명을 비교한 것이다.

![상태형(LMS·XMSS)과 상태 없는(SLH-DSA) 해시 기반 서명 비교. LMS/XMSS는 RFC 8554/8391과 NIST SP 800-208(2020) 표준으로 잎 번호를 절대 되돌리면 안 되는 상태 관리가 필수이고, 서명 수는 트리 크기로 제한(예: 2²⁰개)되며 서명은 수 KB(높이 20, SHA-256 기준 LMS w=8 약 1.8 KB, XMSS·LMS w=4 약 2.8 KB), 주 용도는 HSM 안에서의 펌웨어·부트로더·코드 서명이다. SLH-DSA는 FIPS 205(2024)로 상태 관리가 불필요하고 서명 수는 사실상 제한이 없으며(2⁶⁴까지 분석) 서명은 7.9~49.9 KB, 범용 서명의 보수적 예비 수단이다. 미국 CNSA 2.0은 소프트웨어·펌웨어 서명에 LMS·XMSS를 지정하였다.](/assets/img/posts/2026-12-23-pqc-09-stateful.svg){: width="860" height="350" }
_그림 09-8. 상태형 서명과 상태 없는 서명의 비교_

그래서 상태형 서명은 서명하는 곳이 한 군데로 정해져 있고, 서명 횟수가 많지 않으며, 검증하는 쪽이 오래 쓰이는 용도에 알맞다. 대표적인 예가 **펌웨어 서명**과 **보안 부팅**(secure boot)이다. 제조사는 하드웨어 보안 모듈(hardware security module, HSM) 안에서 가끔 펌웨어에 서명하고, 장치는 수십 년 동안 그 서명을 검증한다. 검증 코드는 해시 함수만 있으면 되므로 작은 부트로더에도 넣기 쉽다.

## 3.2 [체험] 백업 복원이 부른 잎 재사용 (Windows)

상태 관리가 왜 까다로운지 재현해 본다. 2.2절의 `merkle.py`로 펌웨어에 서명하면서 '다음 잎 번호'를 파일에 저장하고, 중간에 야간 백업에서 상태 파일을 되살린다.

```python
# state_restore.py : a stateful signer whose state file is restored from an old backup
import json, os, shutil
from merkle import mt_sign, mt_verify, root, H
from lamport import bits

STATE, BACKUP = "state.json", "state.bak"
json.dump({"next": 0}, open(STATE, "w"))

def signer(msg):                              # use the next unused leaf, then save the state
    st = json.load(open(STATE))
    s = mt_sign(st["next"], msg)
    st["next"] += 1
    json.dump(st, open(STATE, "w"))
    return s

published = [signer(b"firmware v1.0")]
shutil.copy(STATE, BACKUP)                    # nightly backup: next = 1
published += [signer(b"firmware v1.1"), signer(b"firmware v1.2")]
shutil.copy(BACKUP, STATE)                    # disk failure -> restore last night's backup
published += [signer(b"firmware v2.0")]

for s, m in zip(published, ["v1.0", "v1.1", "v1.2", "v2.0"]):
    print(f"firmware {m}: leaf {s[0]}, verifies {mt_verify(root, ('firmware ' + m).encode(), s)}")
leaf = [s[0] for s in published]
reused = sorted({i for i in leaf if leaf.count(i) > 1})
print(f"leaves used: {leaf} -> reused leaf: {reused}")
a, b = bits(H(b"firmware v1.1")), bits(H(b"firmware v2.0"))
print(f"bits where the two messages differ: {sum(x != y for x, y in zip(a, b))} of 256 (both secrets now public)")
os.remove(STATE); os.remove(BACKUP)
```

```powershell
# === Windows PowerShell ===
& $py state_restore.py
```

```text
firmware v1.0: leaf 0, verifies True
firmware v1.1: leaf 1, verifies True
firmware v1.2: leaf 2, verifies True
firmware v2.0: leaf 1, verifies True
leaves used: [0, 1, 2, 1] -> reused leaf: [1]
bits where the two messages differ: 129 of 256 (both secrets now public)
```

네 서명은 모두 정상적으로 검증된다. 서명자 쪽에서는 아무 오류도 나지 않았지만, 백업을 되살린 탓에 잎 1이 v1.1과 v2.0에 두 번 쓰였다. 두 메시지의 해시가 다른 129개 자리에서 비밀 두 개가 모두 공개되었으므로, 1.4절과 같은 위조의 길이 열린다. 가상머신 스냅숏 복원, 서명 서버의 이중화(두 서버가 같은 키를 나눠 쓰는 경우)도 똑같은 사고를 낸다(그림 09-9).

![상태형 서명의 사고. v1.0 서명(잎 0) → 야간 백업(next=1) → v1.1 서명(잎 1) → v1.2 서명(잎 2) → 디스크 고장으로 백업 복원(next=1) → v2.0 서명(잎 1 재사용). 네 서명 모두 검증에 성공하지만 공개된 서명만 봐도 잎 1이 두 번 쓰인 것이 보이고, 두 메시지의 해시가 다른 129비트에서 s0·s1이 모두 공개된다. 대책(NIST SP 800-208)은 키 생성·서명을 HSM 안에서 하고, 개인키와 상태를 밖으로 복사·백업하지 않으며, 서명 전에 상태를 먼저 갱신해 저장하는 것이다. 가상머신 스냅숏 복원도 같은 사고를 낸다.](/assets/img/posts/2026-12-23-pqc-09-state.svg){: width="860" height="330" }
_그림 09-9. 백업 복원으로 인한 잎 재사용_

NIST SP 800-208은 이 위험 때문에 상태형 서명의 키 생성과 서명을 **하드웨어 보안 모듈 안에서만** 하고, 개인키를 밖으로 내보내지 않도록 요구한다. 또 서명을 내보내기 **전에** 갱신된 상태를 먼저 저장해야 한다. 서명 직후 전원이 꺼져도 같은 잎이 다시 쓰이지 않게 하기 위해서이다. 참고로 이 편의 Ubuntu 26.04 OpenSSL 3.5에는 LMS와 XMSS가 들어 있지 않으며(4.4절에서 확인), 실제 사용은 HSM 제조사의 구현이나 별도 라이브러리를 통한다. OpenSSL 3.6에는 LMS 서명 **검증** 기능이 추가되었지만 기본으로는 꺼져 있어 빌드 옵션 `enable-lms`가 필요하며, 서명 생성 기능은 제공하지 않는다(SP 800-208은 서명 생성을 HSM 안에서 하도록 요구한다). 실습의 Kali(OpenSSL 3.6)도 이 옵션 없이 빌드되어 있으므로 같은 명령으로 확인하면 LMS가 나타나지 않는다.

---

# 4. 상태를 없앤 서명: SLH-DSA (FIPS 205)

## 4.1 [이론] 하이퍼트리와 FORS

상태 관리의 부담을 없애는 방법도 있다. 2015년 번스타인(Daniel J. Bernstein) 등이 제안한 **SPHINCS**는 '어느 잎을 쓸지 기억하는 대신, 메시지의 해시로 잎을 정한다'는 발상으로 이 문제를 풀었다. 개량판 **SPHINCS+**가 NIST 공모에서 선정되어 2024년 8월 **SLH-DSA**(Stateless Hash-Based Digital Signature Algorithm, 상태 없는 해시 기반 전자서명 알고리즘), FIPS 205가 되었다.

잎을 무작위로 골라도 겹치지 않으려면 잎이 매우 많아야 한다. SLH-DSA-128s는 잎이 $2^{63}$개이다. 이런 거대한 트리를 한 번에 만들 수는 없으므로 작은 트리를 여러 층으로 쌓는다.

> **정의 09.7 (하이퍼트리)** **하이퍼트리**(hypertree)는 높이 $h/d$인 머클 트리(XMSS 트리)를 $d$개 층으로 쌓은 구조로, 위층 트리의 각 잎에 있는 WOTS 키가 바로 아래층 트리 하나의 루트에 서명한다. 맨 아래층 잎은 모두 $2^{h}$개이다.

맨 아래에는 메시지에 직접 서명하는 FORS가 있다.

> **정의 09.8 (소수회 서명과 FORS)** **소수회 서명**(few-time signature)은 같은 키로 적은 횟수만큼 서명해도 안전성이 한꺼번에 무너지지 않고 서명 횟수에 따라 조금씩 줄어드는 서명 방식이다. **FORS**(Forest of Random Subsets)는 높이 $a$인 머클 트리 $k$개로 이루어진 소수회 서명으로, 메시지 해시를 $a$비트씩 $k$조각으로 나누어 각 트리에서 그 조각이 가리키는 잎 하나의 비밀값과 인증 경로를 공개한다.

1.2절의 램포트 서명은 FORS에 견주면 '잎이 2개인 트리 256개'인 셈이다. 같은 FORS 키를 두 번 쓰면 트리마다 비밀이 하나씩 더 드러날 뿐이므로, 위조하려면 $k$개 조각이 모두 이미 공개된 잎에 맞아야 하여 안전성이 조금씩만 줄어든다.

위층 WOTS 키는 여러 서명에 거듭 쓰이지만 일회용 원칙을 어기지 않는다. 모든 키가 비밀 시드에서 결정적으로 다시 만들어지므로 아래층 루트도 매번 같고, 위층 WOTS는 늘 **같은** 아래층 루트에 같은 서명을 다시 내는 것이기 때문이다. 서로 다른 메시지를 받는 것은 맨 아래 FORS뿐이다. 그림 09-10은 이 구조를 보여 준다.

![SLH-DSA의 구조. 맨 위 층 d−1부터 층 0까지 머클 트리(XMSS)를 여러 층 쌓은 하이퍼트리와 맨 아래 FORS(k개의 작은 트리)로 이루어진다. 공개키는 맨 위 트리의 루트와 공개 시드이다. 각 층의 트리는 높이 h/d이고 잎마다 WOTS 키가 있어, 위층 잎의 WOTS가 아래층 트리의 루트에 서명한다(128s: 7층×높이 9=63). FORS는 메시지 해시에 서명한다. 어느 잎을 쓸지를 메시지와 난수의 해시로 정하며, 잎이 2⁶³개라 겹칠 일이 드물고 겹쳐도 FORS가 몇 번은 버티므로 상태가 필요 없다. 서명에는 무작위값 R, FORS 서명, 층마다 WOTS 서명과 인증 경로가 들어간다.](/assets/img/posts/2026-12-23-pqc-09-hypertree.svg){: width="860" height="440" }
_그림 09-10. SLH-DSA의 하이퍼트리와 FORS_

서명 과정을 정리하면 다음과 같다.

1. 개인키에 들어 있는 서명용 PRF 키 SK.prf와 (선택적으로) 새 난수, 메시지로 무작위값 $R$을 만든다.
2. $R$, 공개키, 메시지를 해시하여 **FORS에 서명할 값**과 **사용할 잎의 위치**를 함께 얻는다.
3. 그 위치의 FORS 키로 메시지 해시에 서명한다.
4. FORS 공개키를 층 0 트리의 WOTS로 서명하고, 그 트리의 루트를 층 1의 WOTS로 서명하는 식으로 맨 위까지 올라간다.

서명은 $R$, FORS 서명, 그리고 층마다의 (WOTS 서명 + 인증 경로)로 이루어진다. 공개키는 맨 위 루트와 시드뿐이어서 32~64바이트로 아주 작다. 서명 크기는 다음 식으로 정해진다($n$은 해시 출력 바이트 수, $\text{len}$은 WOTS 사슬 수).

$$\text{서명 크기} = n\,\bigl(1 + k(a+1) + h + d\cdot\text{len}\bigr)$$

괄호 속의 $1$은 $R$, $k(a+1)$은 FORS(트리 $k$개 × (비밀값 1 + 인증 경로 $a$)), $h$는 층마다의 인증 경로를 모두 더한 높이, $d \cdot \text{len}$은 층마다의 WOTS 서명이다.

> **[참고] 정리 09.5 (잎이 겹칠 확률의 상한)** 잎이 $L = 2^{h}$개이고 서명마다 잎을 독립적으로 균등하게 고를 때, 서명 $N$개 가운데 어떤 두 서명이 같은 잎을 쓸 확률은 $N^2/2^{h+1}$보다 작다.
>
> **증명.** 서명 $N$개 가운데 어떤 두 개가 같은 잎을 쓸 확률은, 쌍 하나가 겹칠 확률 $1/L$에 쌍의 수 $\binom{N}{2}$를 곱한 값을 넘지 않는다(합집합 상한).
>
> $$\Pr[\text{겹침}] \le \binom{N}{2}\frac{1}{L} < \frac{N^2}{2L} = \frac{N^2}{2^{h+1}}$$
>
> SLH-DSA-128s($h = 63$)로 서명을 $N = 2^{20}$(약 100만)개 만들어도 겹칠 확률은 $2^{40}/2^{64} = 2^{-24}$(약 1,680만분의 1) 미만이다. $\blacksquare$
>
> 이것은 01편 3.1절에서 증명한 생일 공격의 비용과 같은 계산을 반대 방향에서 본 것이다. 01편에서는 충돌이 '생길' 확률의 하한으로 공격 비용을 구했고, 여기서는 충돌이 생길 확률의 상한으로 안전성을 보였다. FIPS 205는 키 하나로 최대 $2^{64}$개까지 서명하는 상황을 상정하는데, 그 정도가 되면 잎이 겹치는 일이 실제로 생긴다. 그래서 맨 아래에 '몇 번 겹쳐도 버티는' FORS를 두어, 겹치더라도 안전성이 한꺼번에 무너지지 않고 조금씩만 줄어들게 한 것이다.
{: .prompt-info }

## 4.2 [이론] s와 f: 작게 할 것인가, 빠르게 할 것인가

FIPS 205는 해시 함수(SHA-2 또는 SHAKE)와 보안 수준(128·192·256비트, 각각 NIST 보안 범주 1·3·5)마다 **s**(small, 작은 서명)와 **f**(fast, 빠른 서명) 두 가지를 두어 모두 12개의 파라미터 집합을 정의한다. s는 층 수가 적고 각 트리가 높아서 서명이 작지만, 서명할 때마다 큰 트리를 계산해야 하므로 느리다. f는 낮은 트리를 많이 쌓아 빠르지만 층마다 WOTS 서명이 붙어 서명이 크다.

## 4.3 [체험] SLH-DSA 파라미터와 서명 크기 공식 (Windows)

`slh-dsa` 패키지에 들어 있는 FIPS 205 파라미터로 4.1절의 공식을 계산하여 표준의 서명 크기와 비교한다(SHAKE 계열, SHA-2 계열도 크기는 같다). WOTS 사슬 수 $\text{len}$은 $w = 16$일 때 $2n$(메시지 숫자) $+ 3$(체크섬)이다.

```python
# slh_params.py : SLH-DSA (FIPS 205) parameter sets and the signature-size formula
from slhdsa.lowlevel import parameters as P

print("set              n   h   d  h/d  a   k  | sig = n*(1 + k*(a+1) + h + d*len)       pk")
for name in ["shake_128s", "shake_128f", "shake_192s", "shake_192f", "shake_256s", "shake_256f"]:
    p = getattr(P, name)
    len1 = 8 * p.n // p.lgw                   # message digits (w = 16 -> 4 bits per digit)
    len2 = 3                                  # checksum digits (3 for every FIPS 205 set)
    wots = len1 + len2
    sig = p.n * (1 + p.k * (p.a + 1) + p.h + p.d * wots)
    print(f"{name:15s} {p.n:2d} {p.h:3d} {p.d:3d} {p.h // p.d:3d} {p.a:3d} {p.k:3d}  | "
          f"{p.n}*(1 + {p.k}*{p.a + 1} + {p.h} + {p.d}*{wots}) = {sig:6d}  {2 * p.n}")
```

```powershell
# === Windows PowerShell ===
& $py slh_params.py
```

```text
set              n   h   d  h/d  a   k  | sig = n*(1 + k*(a+1) + h + d*len)       pk
shake_128s      16  63   7   9  12  14  | 16*(1 + 14*13 + 63 + 7*35) =   7856  32
shake_128f      16  66  22   3   6  33  | 16*(1 + 33*7 + 66 + 22*35) =  17088  32
shake_192s      24  63   7   9  14  17  | 24*(1 + 17*15 + 63 + 7*51) =  16224  48
shake_192f      24  66  22   3   8  33  | 24*(1 + 33*9 + 66 + 22*51) =  35664  48
shake_256s      32  64   8   8  14  22  | 32*(1 + 22*15 + 64 + 8*67) =  29792  64
shake_256f      32  68  17   4   9  35  | 32*(1 + 35*10 + 68 + 17*67) =  49856  64
```

여섯 파라미터 집합 모두 FIPS 205의 서명 크기(7,856 ~ 49,856바이트)와 정확히 일치한다. 예를 들어 128s는 $h = 63$을 $d = 7$층으로 나누어 층마다 높이 9인 트리를 쓰고, 128f는 $h = 66$을 $d = 22$층으로 나누어 높이 3인 트리를 쓴다. 128f의 서명이 두 배 넘게 큰 것은 주로 층 수 $d$가 커서 WOTS 서명($d \times 35 \times 16$바이트)이 많기 때문이다.

## 4.4 [체험] OpenSSL로 SLH-DSA 서명과 속도 측정 (Ubuntu 26.04)

먼저 이 OpenSSL에 들어 있는 해시 기반 서명을 확인한다.

```bash
# === Ubuntu 26.04 ===
openssl list -signature-algorithms | grep -i -c "slh-dsa"
openssl list -signature-algorithms | grep -i -c -E "lms|xmss"
```

```text
12
0
```

SLH-DSA 12개 파라미터 집합은 모두 있고, LMS와 XMSS는 없다(3.2절). 다음으로 128s와 128f로 펌웨어 파일에 서명하고 크기를 확인한다.

```bash
# === Ubuntu 26.04 ===
echo -n "firmware v1.2" > fw.txt
for a in SLH-DSA-SHA2-128s SLH-DSA-SHA2-128f; do
  openssl genpkey -algorithm $a -out $a.key
  openssl pkey -in $a.key -pubout -out $a.pub
  openssl pkeyutl -sign -inkey $a.key -rawin -in fw.txt -out $a.sig
  echo "$a: private DER $(openssl pkey -in $a.key -outform DER | wc -c), public DER $(openssl pkey -pubin -in $a.pub -outform DER | wc -c), signature $(wc -c < $a.sig)"
done
openssl pkeyutl -verify -pubin -inkey SLH-DSA-SHA2-128s.pub -rawin -in fw.txt -sigfile SLH-DSA-SHA2-128s.sig
openssl pkey -in SLH-DSA-SHA2-128s.key -text -noout | grep -E "^[a-zA-Z]"
```

```text
SLH-DSA-SHA2-128s: private DER 84, public DER 50, signature 7856
SLH-DSA-SHA2-128f: private DER 84, public DER 50, signature 17088
Signature Verified Successfully
SLH-DSA-SHA2-128s Private-Key:
priv:
pub:
```

서명은 4.3절의 공식대로 7,856바이트와 17,088바이트이다. 반면 키는 아주 작다. 공개키는 32바이트(맨 위 루트 16 + 공개 시드 16)에 식별 정보 18바이트를 더한 50바이트, 개인키는 64바이트(비밀 시드 SK.seed 16 + 서명용 PRF 키 SK.prf 16 + 공개키 32)에 형식 정보 20바이트를 더한 84바이트이다. 위 `-text` 출력에서도 `priv`의 뒤 32바이트가 `pub`과 같다. 개인키가 이렇게 작은 것은 수많은 WOTS·FORS 비밀값을 서명할 때마다 SK.seed에서 의사난수로 다시 만들어 내기 때문이다. ML-DSA와 반대로 **키는 작고 서명은 큰** 방식이다.

SLH-DSA도 08편의 ML-DSA처럼 기본은 새 난수를 섞는 헤지드(hedged) 서명이고, 결정적 서명을 고를 수 있다.

```bash
# === Ubuntu 26.04 ===
k=SLH-DSA-SHA2-128f.key
openssl pkeyutl -sign -inkey $k -rawin -in fw.txt -out r1.sig
openssl pkeyutl -sign -inkey $k -rawin -in fw.txt -out r2.sig
cmp -s r1.sig r2.sig && echo "default: identical" || echo "default (randomized): different signatures"
openssl pkeyutl -sign -inkey $k -rawin -in fw.txt -pkeyopt deterministic:1 -out d1.sig
openssl pkeyutl -sign -inkey $k -rawin -in fw.txt -pkeyopt deterministic:1 -out d2.sig
cmp -s d1.sig d2.sig && echo "deterministic: identical signatures"
```

```text
default (randomized): different signatures
deterministic: identical signatures
```

헤지드 서명에서는 4.1절의 $R$이 매번 달라지므로 쓰는 잎도 (거의 확실히) 달라진다. 결정적 서명에서는 같은 메시지에 늘 같은 잎을 쓰므로 서명도 같다. 같은 잎으로 **같은 메시지**에 다시 서명하는 것은 같은 서명을 한 번 더 내는 것일 뿐이므로 위험하지 않다. 위험한 것은 같은 잎으로 **다른 메시지**에 서명하는 경우이다. 어느 쪽이든 서명자가 상태를 기억할 필요는 없다.

마지막으로 `openssl speed`로 서명·검증 속도를 Ed25519, ML-DSA-44와 비교한다. 각 알고리즘을 2초씩 반복 실행하므로 20초 남짓 걸린다.

```bash
# === Ubuntu 26.04 ===
openssl speed -seconds 2 SLH-DSA-SHA2-128s SLH-DSA-SHA2-128f ML-DSA-44 ed25519 2>/dev/null | grep -E "sign|DSA|Ed25519"
```

```text
                              sign    verify    sign/s verify/s
 253 bits EdDSA (Ed25519)   0.0000s   0.0001s  47765.5  18188.9
                               keygen     signs    verify keygens/s    sign/s  verify/s
                  ML-DSA-44 0.000064s 0.000367s 0.000070s   15649.5    2725.0   14206.5
          SLH-DSA-SHA2-128s 0.024815s 0.194545s 0.000183s      40.3       5.1    5453.5
          SLH-DSA-SHA2-128f 0.000392s 0.009259s 0.000513s    2553.0     108.0    1949.2
```

속도는 컴퓨터마다 다르지만 비율은 비슷하게 나온다. SLH-DSA-128s는 서명 하나에 약 0.19초(초당 5.1회)로, ML-DSA-44(초당 2,725회)보다 500배 이상 느리다. 128f는 약 9.3밀리초(초당 108회)로 128s보다 약 21배 빠르다. 반면 검증은 두 방식 모두 1밀리초 미만으로 빠르다. 검증할 때는 서명 속 값에서 루트까지 한 번만 올라가면 되기 때문이다. 검증은 오히려 128s(약 0.18밀리초)가 128f(약 0.51밀리초)보다 빠른데, 128f는 층이 22개로 많아 검증할 WOTS 사슬이 더 많기 때문이다. 그림 09-11은 두 파라미터 집합을 비교한 것이다.

![SLH-DSA-SHA2-128s와 128f 비교(Ubuntu 26.04 실측). 128s(small)는 층 7×높이 9, FORS 14×2¹²로 서명 7,856 B, 서명 시간 약 0.19초(초당 5.1회), 검증 0.18 ms이며 큰 트리를 매번 계산하므로 느리다. 128f(fast)는 층 22×높이 3, FORS 33×2⁶으로 서명 17,088 B, 서명 시간 약 9.3 ms(초당 108회), 검증 0.51 ms이며 작은 트리가 많아 서명이 커진다. 공개키는 둘 다 32 B이고, 같은 보안 수준에서 서명 크기와 서명 시간을 맞바꾼 것이다(128s는 약 2.2배 작고 약 21배 느리다).](/assets/img/posts/2026-12-23-pqc-09-s-vs-f.svg){: width="860" height="340" }
_그림 09-11. SLH-DSA-SHA2-128s와 128f의 비교(실측)_

---

# 5. 양자내성 서명 한눈에 보기

## 5.1 [이론] 무엇을 언제 쓰는가

![전자서명 크기와 서명 속도 비교(로그 눈금, 눈금 한 칸이 10배). 서명 크기는 Ed25519 64 B, ML-DSA-44 2,420 B, FN-DSA-512 666 B, SLH-DSA-128s 7,856 B, SLH-DSA-128f 17,088 B이다. 초당 서명 횟수(openssl speed 실측)는 Ed25519 47,766회, ML-DSA-44 2,725회, SLH-DSA-128s 5.1회, SLH-DSA-128f 108회이며 FN-DSA는 OpenSSL 3.5에서 지원하지 않는다(FIPS 206 대기). SLH-DSA는 해시 함수만 믿으면 되는 대신 크기와 속도 모두에서 대가를 치른다.](/assets/img/posts/2026-12-23-pqc-09-compare.svg){: width="860" height="430" }
_그림 09-12. 전자서명의 서명 크기와 서명 속도 비교_

SLH-DSA는 크기와 속도에서 ML-DSA보다 불리하다(그림 09-12). 그런데도 표준이 된 이유는 안전성의 근거가 가장 단순하기 때문이다(그림 09-13).

![해시 기반 서명이 가장 보수적인 선택인 이유. ML-DSA·FN-DSA는 격자 문제가 어렵다는 가정과 해시 함수의 안전성이라는 두 겹의 가정에 기대지만, SLH-DSA·LMS·XMSS는 해시 함수의 안전성(역상·제2역상 저항성 등)이라는 한 겹의 가정에만 기댄다. 양자컴퓨터의 쇼어 알고리즘은 해당이 없고, 그로버 알고리즘은 역상 찾기를 제곱근으로 줄일 뿐이어서 출력 길이로 대응한다(02편). 격자 위에서 예상 못 한 공격이 나와도 해시 함수가 버티는 한 해시 기반 서명은 그대로 안전하다.](/assets/img/posts/2026-12-23-pqc-09-basis.svg){: width="860" height="270" }
_그림 09-13. 해시 기반 서명의 안전성 가정_

정리하면 다음과 같이 나누어 쓴다.

- **ML-DSA**(08편): 대부분의 용도에 쓰는 범용 기본값이다. 서명·검증이 빠르고 크기도 적당하다.
- **FN-DSA**(08편): 서명 크기가 특히 중요한 곳을 위한 선택지이다. 아직 표준이 확정되지 않았다.
- **SLH-DSA**: 서명 횟수가 많지 않고 오래 유지되는 신뢰의 뿌리, 예를 들어 루트 인증서나 장기 보관 문서처럼 '격자에 문제가 생겨도 무너지면 안 되는' 곳에 보수적으로 쓴다.
- **LMS·XMSS**: 상태 관리를 HSM이 책임질 수 있는 펌웨어·보안 부팅·코드 서명에 쓴다.

04편 3.3절에서 본 것처럼 NIST가 격자 계열 서명 외에 SLH-DSA를 함께 표준으로 둔 것은, 서로 다른 수학에 기대는 예비 수단을 마련해 두기 위해서이다.

---

# 6. 요약

- **램포트 서명**은 비밀값 쌍을 해시한 값을 공개키로 두고, 메시지 해시의 비트에 따라 비밀 하나씩을 공개하는 일회용 서명이다. 위조는 해시의 역상이나 충돌을 찾는 것으로 환원된다.
- 같은 일회용 키를 $k$번 쓰면 잠긴 비트가 약 $256/2^{k-1}$개로 줄어든다. 실측에서 8번 쓴 키는 88번의 시도로 위조되었다.
- **머클 트리**는 일회용 공개키 여러 개를 루트 하나로 묶는다. 서명에는 인증 경로(높이 × 32바이트)가 붙고, 트리에 없는 키를 끼워 넣는 것은 해시 충돌을 찾는 것과 같다.
- **빈테르니츠 서명**은 해시 사슬로 숫자를 서명하여 크기를 줄이며, **체크섬**으로 사슬을 앞으로 미는 위조를 막는다.
- **LMS·XMSS**(SP 800-208)는 상태형 서명으로, 잎 번호를 절대 되돌리면 안 된다. 백업 복원만으로도 잎이 재사용되는 것을 확인하였다. 펌웨어·코드 서명에 HSM과 함께 쓴다.
- **SLH-DSA**(FIPS 205)는 하이퍼트리와 FORS로 상태를 없앴다. 공개키 32~64바이트(128 집합은 32바이트), 서명 7,856~49,856바이트이며, 128s는 초당 약 5회, 128f는 약 108회 서명하였다.
- 해시 기반 서명은 해시 함수의 안전성 하나에만 기대므로 가장 보수적인 선택이다.
- 다음 10편에서는 또 다른 비격자 계열인 **부호 기반 암호**, HQC와 Classic McEliece를 다룬다.

---

# 확인 문제

> **문제 1.** 램포트 서명의 안전성이 기대는 해시 함수의 성질로 가장 알맞은 것은?  
> ① 해시 값이 짧다는 성질  
> ② 출력에서 입력을 찾기 어렵다는 역상 저항성(과 충돌 저항성)  
> ③ 해시 계산이 빠르다는 성질  
> ④ 해시 값이 항상 짝수라는 성질
{: .prompt-tip }

**정답:** **②** 위조하려면 공개되지 않은 비밀의 해시 값에서 비밀을 거꾸로 찾거나 메시지 해시의 충돌을 찾아야 한다(1.2절, 정리 09.1).

> **문제 2.** 같은 램포트 키로 서로 다른 메시지 3개에 서명했을 때, 잠긴 비트 수의 기댓값은?  
> ① 256  
> ② 128  
> ③ 64  
> ④ 0
{: .prompt-tip }

**정답:** **③** 잠긴 비트의 기댓값은 $256/2^{k-1}$이므로 $k = 3$이면 $256/4 = 64$이다. 실측값은 61이었다(1.4절, 정리 09.2).

> **문제 3.** 높이 20인 머클 트리로 묶은 상태형 서명에서 인증 경로의 크기는? (해시 출력은 32바이트)  
> ① 32바이트  
> ② 640바이트  
> ③ 20,480바이트  
> ④ $2^{20} \times 32$바이트
{: .prompt-tip }

**정답:** **②** 인증 경로는 높이만큼의 형제 노드이므로 $20 \times 32 = 640$바이트이다. 잎이 100만 개가 넘어도 경로는 640바이트뿐이다(2.1절, 정의 09.3).

> **문제 4.** 빈테르니츠 서명에서 체크섬이 막는 공격은?  
> ① 해시 사슬을 앞으로 더 해시하여 서명된 숫자를 키우는 위조  
> ② 개인키를 훔치는 공격  
> ③ 양자컴퓨터의 쇼어 알고리즘  
> ④ 서명 크기를 늘리는 공격
{: .prompt-tip }

**정답:** **①** 숫자를 키우면 체크섬이 줄어들어, 어떤 체크섬 숫자는 사슬을 뒤로 계산해야 한다. 이는 역상 찾기이므로 계산상 어렵다(정리 09.4, 2.4절).

> **문제 5.** LMS·XMSS 서명 서버를 운영할 때 가장 위험한 행동은?  
> ① 서명 전에 상태를 먼저 저장한다  
> ② 개인키와 상태 파일을 백업해 두었다가 장애 후 되살린다  
> ③ 하드웨어 보안 모듈 안에서 서명한다  
> ④ 서명 횟수가 트리 크기를 넘지 않게 관리한다
{: .prompt-tip }

**정답:** **②** 예전 상태를 되살리면 이미 쓴 잎 번호를 다시 쓰게 되어 일회용 키가 재사용된다. `state_restore.py`에서 잎 1이 두 번 쓰였다(3.2절).

> **문제 6.** SLH-DSA가 상태 없이 동작할 수 있는 이유로 옳은 것은?  
> ① 서명할 때마다 키를 새로 만들기 때문에  
> ② 사용할 잎을 메시지와 난수의 해시로 정하고, 잎이 매우 많으며, 맨 아래 FORS가 몇 번의 재사용을 견디기 때문에  
> ③ 격자 문제를 함께 쓰기 때문에  
> ④ 서명 횟수를 서버가 대신 세어 주기 때문에
{: .prompt-tip }

**정답:** **②** 128s의 잎은 $2^{63}$개라 겹칠 확률이 아주 작고, 겹쳐도 소수회 서명인 FORS가 안전성을 조금씩만 잃게 한다(4.1절, 정리 09.5).

> **문제 7.** SLH-DSA-SHA2-128s와 128f에 대한 설명으로 옳은 것은?  
> ① 128s가 서명도 작고 서명도 빠르다  
> ② 128f가 서명도 작고 서명도 빠르다  
> ③ 128s는 서명이 작고(7,856바이트) 느리며, 128f는 서명이 크고(17,088바이트) 빠르다  
> ④ 둘의 공개키 크기가 크게 다르다
{: .prompt-tip }

**정답:** **③** 같은 보안 수준에서 서명 크기와 서명 시간을 맞바꾼 것이다. 공개키는 둘 다 32바이트이다(4.2절, 4.4절).

---

# 연습 문제

이 절의 각 예제는 풀이 전체를 먼저 보여 준다. 이어지는 연습은 바로 앞 예제와 같은 방법으로 풀도록 구성하였으므로, 막히면 예제의 풀이 단계를 그대로 따라가면 된다.

## 예제

> **예제 09.1** 2.4절의 장난감 빈테르니츠 서명($w = 10$, 0~9의 숫자 네 개로 된 금액)을 생각한다. (가) 금액 0305에 체크섬을 붙인 숫자열을 구하고, 공격자가 이 서명만으로 금액 0705의 서명을 위조할 수 있는지 판정하라. (나) 이 장난감이 체크섬을 두 자리로 적는 이유를 정의 09.5로 설명하고, 같은 방법으로 $w = 16$인 SHA-256 서명의 사슬 수 67을 유도하라.
{: .prompt-info }

**풀이.** (가) 자리 번호는 `wots.py`와 같이 0번부터 센다.

1. 0305의 메시지 숫자열은 (0, 3, 0, 5)이다. 정의 09.5에 따라 체크섬은 $C = (9-0) + (9-3) + (9-0) + (9-5) = 9 + 6 + 9 + 4 = 28$이고, 두 자리로 적으면 (2, 8)이다. 따라서 실제로 서명되는 숫자열은 (0, 3, 0, 5, 2, 8)이다.
2. 위조 목표 0705의 메시지 숫자열은 (0, 7, 0, 5), 체크섬은 $9 + 2 + 9 + 4 = 24$, 곧 (2, 4)이다. 전체 숫자열은 (0, 7, 0, 5, 2, 4)이다.
3. 두 숫자열을 자리별로 비교한다. 1번 자리는 3에서 7로 커지므로 공개된 서명값을 앞으로 4번 더 해시하면 된다. 0·2·3·4번 자리는 그대로이다. 5번 자리는 8에서 4로 **작아지므로** 사슬을 뒤로 4단계 계산해야 하며, 이는 해시 함수의 역상을 찾는 일이다.
4. 따라서 위조는 실패한다. 메시지 숫자를 4만큼 키운 대가로 체크섬이 정확히 4만큼 줄었고(28 → 24), 그 감소가 체크섬의 아랫자리에 나타났다. 정리 09.4의 증명이 말하는 '적어도 하나는 줄어드는 체크섬 숫자'가 바로 5번 자리이다.

(나) 체크섬 자릿수는 다음 순서로 정한다.

1. 정의 09.5에 따라 체크섬은 최댓값 $\ell(w-1)$을 담을 수 있는 고정된 자릿수로 적어야 한다. 장난감은 $\ell = 4$, $w = 10$이므로 최댓값은 $4 \times 9 = 36$이다. 십진법 한 자리(최대 9)로는 부족하고 두 자리(최대 99)면 충분하므로 체크섬을 두 자리로 적는다.
2. $w = 16$이면 숫자 하나가 4비트이므로, SHA-256 출력 256비트는 메시지 숫자 $\ell = 256/4 = 64$개가 된다.
3. 체크섬의 최댓값은 $64 \times 15 = 960$이다. 16진법 두 자리는 최대 $16^2 - 1 = 255$로 부족하고, 세 자리는 최대 $16^3 - 1 = 4{,}095$로 충분하므로 체크섬 숫자는 3개이다.
4. 사슬 수는 $64 + 3 = 67$이고 서명은 $67 \times 32 = 2{,}144$바이트이다. 2.3절과 `wots.py` 마지막 줄의 값과 같다.

> **예제 09.2** 예제 09.1 (가)의 판정을 2.4절의 `wots.py`로 확인하라. 서명할 금액 100과 위조할 금액 900을 각각 305와 705로 바꾼 사본 `wots_ex.py`를 만들어 실행하고, 출력의 각 줄이 예제 09.1의 손 계산과 어떻게 대응하는지 설명하라.
{: .prompt-info }

**풀이.** `wots.py`에서 서명할 금액은 `digits_with_checksum(100, ...)`의 첫 인자이고, 위조할 금액은 `digits_with_checksum(900, ...)`의 첫 인자이다. 출력 문구 속의 `0100`과 `0900`은 화면에 보이기 위한 문자열이다. 아래 명령은 파일 내용을 읽어 이 네 문자열을 그대로 바꾼 뒤(`Replace`), 사본으로 저장하고 실행한다. 원본 `wots.py`는 바뀌지 않는다. `$py`는 0절에서 정한 변수이다.

```powershell
# === Windows PowerShell ===
cd $HOME\pqc\09
$t = Get-Content wots.py -Raw
$t = $t.Replace('(100,', '(305,').Replace('(900,', '(705,').Replace('0100', '0305').Replace('0900', '0705')
Set-Content wots_ex.py $t
& $py wots_ex.py
```

```text
without checksum:
   signed 0305 as digits [0, 3, 0, 5] -> verify True
   forged 0705 as digits [0, 7, 0, 5] -> verify True, chains needing a backward step: []
with checksum:
   signed 0305 as digits [0, 3, 0, 5, 2, 8] -> verify True
   forged 0705 as digits [0, 7, 0, 5, 2, 4] -> verify False, chains needing a backward step: [5]
signature size for SHA-256 digests with w=16: 64 + 3 chains = 67 x 32 = 2144 bytes (Lamport 8192)
```

출력은 다음과 같이 해석한다.

1. 체크섬이 없을 때 (0, 3, 0, 5)에서 (0, 7, 0, 5)로 가려면 1번 사슬만 앞으로 4번 해시하면 된다. 뒤로 가야 하는 사슬이 없으므로(`[]`) 위조 서명이 검증을 통과한다(`verify True`).
2. 체크섬이 있을 때 프로그램이 만든 숫자열 `[0, 3, 0, 5, 2, 8]`과 `[0, 7, 0, 5, 2, 4]`는 예제 09.1 (가)의 1·2단계 손 계산과 같다.
3. 뒤로 가야 하는 사슬은 `[5]`, 곧 체크섬의 아랫자리 하나로, 손 계산의 3단계와 같다. 프로그램은 그 자리의 서명값을 바꾸지 못하고 원래 값을 그대로 두므로 위조 서명은 검증에 실패한다(`verify False`).
4. 키는 실행할 때마다 새로 만들지만, 숫자열과 판정은 금액만으로 정해지므로 이 출력은 누가 실행해도 같다.

## 기본 연습

> **연습 09.1** 장난감 빈테르니츠 서명($w = 10$)으로 금액 0205에 서명하였다. 공격자가 이 서명만으로 금액 0995의 서명을 위조할 수 있는지 예제 09.1 (가)의 방법으로 판정하라. 뒤로 계산해야 하는 사슬은 몇 개이며 어느 자리인가?
{: .prompt-tip }

**풀이:**

1. 0205의 숫자열은 (0, 2, 0, 5), 체크섬은 $9 + 7 + 9 + 4 = 29$, 곧 (2, 9)이다. 서명되는 숫자열은 (0, 2, 0, 5, 2, 9)이다.
2. 0995의 숫자열은 (0, 9, 9, 5), 체크섬은 $9 + 0 + 0 + 4 = 13$, 곧 (1, 3)이다. 전체 숫자열은 (0, 9, 9, 5, 1, 3)이다.
3. 메시지 숫자 1번(2 → 9)과 2번(0 → 9)은 커지므로 앞으로 해시하면 된다. 체크섬 4번 자리(2 → 1)와 5번 자리(9 → 3)는 모두 작아진다.
4. 뒤로 계산해야 하는 사슬이 4번과 5번, 두 개이므로 위조는 실패한다. 메시지 숫자를 모두 합해 $7 + 9 = 16$만큼 키웠기 때문에 체크섬이 29에서 13으로 16만큼 줄었고, 이번에는 체크섬의 두 자리 모두에서 감소가 나타났다. 체크섬이 없었다면 메시지 숫자가 모두 커지기만 하므로 위조는 성공한다.

> **연습 09.2** 같은 장난감으로 금액 0910에 서명하였다. 공격자가 노리는 금액은 0190이다. 두 금액의 체크섬을 각각 구하고, 두 체크섬이 같다는 사실이 위조를 가능하게 하는지 판정하라.
{: .prompt-tip }

**풀이:**

1. 0910의 숫자열은 (0, 9, 1, 0), 체크섬은 $9 + 0 + 8 + 9 = 26$, 곧 (2, 6)이다.
2. 0190의 숫자열은 (0, 1, 9, 0), 체크섬은 $9 + 8 + 0 + 9 = 26$, 곧 (2, 6)이다. 두 체크섬이 같으므로 체크섬 사슬은 건드릴 필요가 없다.
3. 그러나 메시지 숫자 1번이 9에서 1로 작아지므로 그 사슬을 뒤로 8단계 계산해야 한다. 2번 자리(1 → 9)는 앞으로 해시하면 된다.
4. 따라서 위조는 실패한다. 이는 정리 09.4 증명의 첫 경우, 곧 '메시지 숫자가 하나라도 줄어들면 곧바로 역상 찾기가 된다'는 경우이다. 체크섬은 메시지 숫자가 하나도 줄지 않는 위조를 막기 위한 장치이며, 메시지 숫자가 줄어드는 위조는 체크섬이 없어도 이미 막혀 있다. 그러므로 체크섬이 같다는 사실은 위조를 돕지 못한다.

> **연습 09.3** 숫자 하나를 8비트($w = 256$)로 하는 빈테르니츠 서명(SHA-256, $n = 32$바이트)의 사슬 수를 예제 09.1 (나)의 방법으로 구하여 표 09-2의 LMS(LM-OTS W8) 사슬 수 34와 비교하라. 이어 3.1절의 LMS 서명 구성으로 높이 20인 트리의 서명 크기 1,772바이트를 확인하라. 숫자 하나를 2비트($w = 4$)로 하면 사슬 수와 WOTS 서명 크기는 얼마가 되는가?
{: .prompt-tip }

**풀이:**

1. $w = 256$이면 메시지 숫자는 $\ell = 256/8 = 32$개이다.
2. 체크섬의 최댓값은 $32 \times 255 = 8{,}160$이다. 256진법 한 자리(최대 255)로는 부족하고 두 자리(최대 $256^2 - 1 = 65{,}535$)면 충분하므로 체크섬 숫자는 2개이다.
3. 사슬 수는 $32 + 2 = 34$로 표 09-2와 같다.
4. LMS 서명은 잎 번호 4바이트, 일회용 서명(형식 식별자 4바이트 + 무작위값 32바이트 + $34 \times 32 = 1{,}088$바이트), 형식 식별자 4바이트, 인증 경로 $20 \times 32 = 640$바이트로 이루어지므로 $4 + (4 + 32 + 1{,}088) + 4 + 640 = 1{,}772$바이트이다.
5. $w = 4$이면 $\ell = 256/2 = 128$이고 체크섬의 최댓값은 $128 \times 3 = 384$이다. 4진법 네 자리는 최대 $4^4 - 1 = 255$로 부족하고 다섯 자리는 최대 $4^5 - 1 = 1{,}023$으로 충분하므로 체크섬 숫자는 5개, 사슬 수는 $128 + 5 = 133$이다. WOTS 서명은 $133 \times 32 = 4{,}256$바이트로 $w = 16$일 때(2,144바이트)의 약 두 배이다. 사슬이 짧아 계산은 줄지만 서명은 커지는 것으로, 2.3절에서 말한 크기와 속도의 맞바꿈이다.

## 실습 연습

> **연습 09.4** 예제 09.2와 같은 방법으로 `wots.py`의 금액을 0910(서명)과 0190(위조 목표)으로 바꾸어 실행하고, 연습 09.2의 판정과 비교하라. 체크섬이 없는 경우의 결과가 예제 09.2와 다른 이유도 설명하라.
{: .prompt-tip }

**풀이:** 바꿀 네 곳은 예제 09.2와 같고 숫자만 다르다.

```powershell
# === Windows PowerShell ===
cd $HOME\pqc\09
$t = Get-Content wots.py -Raw
$t = $t.Replace('(100,', '(910,').Replace('(900,', '(190,').Replace('0100', '0910').Replace('0900', '0190')
Set-Content wots_ex.py $t
& $py wots_ex.py
```

```text
without checksum:
   signed 0910 as digits [0, 9, 1, 0] -> verify True
   forged 0190 as digits [0, 1, 9, 0] -> verify False, chains needing a backward step: [1]
with checksum:
   signed 0910 as digits [0, 9, 1, 0, 2, 6] -> verify True
   forged 0190 as digits [0, 1, 9, 0, 2, 6] -> verify False, chains needing a backward step: [1]
signature size for SHA-256 digests with w=16: 64 + 3 chains = 67 x 32 = 2144 bytes (Lamport 8192)
```

체크섬이 있을 때 두 숫자열의 체크섬 자리는 모두 (2, 6)으로 같고, 뒤로 가야 하는 사슬은 메시지의 1번 자리 하나(`[1]`)이다. 연습 09.2의 판정과 같다. 예제 09.2에서는 체크섬이 없으면 위조가 성공했지만, 이번에는 체크섬이 없어도 실패한다(`verify False`). 9에서 1로 메시지 숫자를 줄이는 위조는 체크섬과 상관없이 사슬을 뒤로 계산해야 하기 때문이다. 두 실행을 나란히 놓으면 체크섬이 '숫자를 키우는' 위조만을 겨냥한 장치임을 확인할 수 있다. 이 출력도 금액만으로 정해지므로 누가 실행해도 같다.

> **연습 09.5** Ubuntu 26.04에서 4.4절의 서명 명령을 SLH-DSA-SHA2-192s와 SLH-DSA-SHA2-192f로 바꾸어 실행하라. 실행 전에 4.3절의 출력으로 두 서명의 크기와 공개키·개인키의 크기를 예측하고, 실행 결과와 비교하라.
{: .prompt-tip }

**풀이:** 먼저 예측한다. 4.3절의 출력에서 192 집합은 $n = 24$이고 서명은 192s가 16,224바이트, 192f가 35,664바이트이다(SHA-2 계열도 크기가 같다). 공개키는 맨 위 루트와 공개 시드로 $2n = 48$바이트, 개인키는 SK.seed, SK.prf, 공개키로 $4n = 96$바이트이다. 4.4절에서 128 집합의 DER 파일은 공개키에 18바이트, 개인키에 20바이트의 형식 정보가 붙어 각각 50바이트와 84바이트였으므로, 같은 구조라면 192 집합은 공개키 DER $48 + 18 = 66$바이트, 개인키 DER $96 + 20 = 116$바이트가 된다.

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/09
echo -n "firmware v1.2" > fw.txt
for a in SLH-DSA-SHA2-192s SLH-DSA-SHA2-192f; do
  openssl genpkey -algorithm $a -out $a.key
  openssl pkey -in $a.key -pubout -out $a.pub
  openssl pkeyutl -sign -inkey $a.key -rawin -in fw.txt -out $a.sig
  echo "$a: private DER $(openssl pkey -in $a.key -outform DER | wc -c), public DER $(openssl pkey -pubin -in $a.pub -outform DER | wc -c), signature $(wc -c < $a.sig)"
done
openssl pkeyutl -verify -pubin -inkey SLH-DSA-SHA2-192s.pub -rawin -in fw.txt -sigfile SLH-DSA-SHA2-192s.sig
```

출력의 `signature` 값은 FIPS 205가 정한 크기이므로 반드시 16224와 35664가 나와야 하고, 마지막 줄에는 `Signature Verified Successfully`가 나와야 한다. 두 DER 크기가 예상(66, 116)과 같다면 형식 정보의 길이가 보안 수준과 무관하게 일정하고, 키 크기의 차이는 모두 $n$이 16에서 24로 커진 데서 온다는 뜻이다. 서명 크기의 비는 $35{,}664 / 16{,}224 \approx 2.2$로 128 집합($17{,}088 / 7{,}856 \approx 2.2$)과 거의 같다. 속도를 비교하려면 4.4절의 `openssl speed` 명령에서 알고리즘 이름만 바꾸면 되며, 4.2절의 설명대로 192s의 서명이 192f보다 훨씬 느리게 나와야 한다. 구체적인 초당 횟수는 컴퓨터마다 다르다.

## 응용 연습

> **연습 09.6** 한 산업용 제어 장치 제조사가 앞으로 20년 동안 펌웨어를 1년에 최대 200번 서명하려 한다. 장치의 부트로더는 출고 후 바꿀 수 없고, 서명 키는 하드웨어 보안 모듈(HSM) 한 대에 보관할 계획이다. LMS(높이 20, LM-OTS W8)와 SLH-DSA-SHA2-128s 가운데 무엇을 고를지, 서명 가능 횟수·서명 크기·서명 속도·상태 관리·규제 요구의 다섯 관점에서 비교하여 권고안을 작성하라.
{: .prompt-tip }

**풀이 방향:**

- **서명 가능 횟수**: 필요한 서명은 모두 $20 \times 200 = 4{,}000$번이다. LMS 높이 20은 $2^{20} = 1{,}048{,}576$번까지 서명할 수 있으므로 충분하다. SLH-DSA-128s는 정리 09.5에 따라 잎이 겹칠 확률이 $4{,}000^2 / 2^{64} \approx 8.7 \times 10^{-13}$ 미만이어서 무시할 수 있다.
- **서명 크기**: LMS는 1,772바이트(표 09-2), SLH-DSA-128s는 7,856바이트이다. 펌웨어 이미지 하나에 서명 하나만 붙으므로 어느 쪽이든 부담이 크지 않다. 다만 저장 공간이 아주 작은 장치라면 LMS가 유리하다.
- **서명 속도**: SLH-DSA-128s의 서명은 약 0.19초(4.4절)이지만 1년에 200번이면 문제가 되지 않는다. 검증은 두 방식 모두 빠르고 해시 함수만 있으면 되므로 부트로더에 넣기 쉽다(3.1절).
- **상태 관리**: LMS는 잎 번호를 절대 되돌리면 안 된다(3.2절). SP 800-208에 따라 키 생성과 서명을 HSM 안에서만 하고, 개인키와 상태를 밖으로 복사·백업하지 않으며, 서명을 내보내기 전에 상태를 먼저 저장해야 한다. 그 결과 HSM 한 대가 고장 나면 그 키로는 더 이상 서명할 수 없으므로, 별도 HSM에서 만든 독립된 예비 키 쌍의 공개키를 출고 시 부트로더에 함께 넣어 두는 설계가 필요하다. SLH-DSA는 상태가 없어 백업과 이중화가 자유롭다.
- **규제 요구**: 미국 국가안보시스템에 납품한다면 CNSA 2.0이 소프트웨어·펌웨어 서명에 LMS·XMSS를 지정하고 SLH-DSA를 포함하지 않으므로(3.1절) LMS를 골라야 한다. 그런 요구가 없다면 운영 사고의 위험이 작은 SLH-DSA-128s도 합리적인 선택이다.
- **결론의 형식**: 규제 요구에 따라 결론이 갈린다는 점을 먼저 밝히고, LMS를 고를 경우에는 HSM 운영 절차(백업 금지, 상태 선저장, 예비 키)를 반드시 함께 제시해야 한다. 어느 쪽이든 해시 함수 하나에만 기대므로 격자 문제에 예상 못 한 약점이 생겨도 영향을 받지 않는다는 점(5.1절)이 장기간 쓰는 장치에 맞는 근거가 된다.

---

# 심화 문제

> **문제 1.** 높이 10인 단일 트리 XMSS(SHA-256, $n = 32$, $w = 16$)의 서명 크기를 표 09-2의 구성으로 계산하라. 높이를 10에서 20으로 늘리면 서명 크기와 서명 가능 횟수는 각각 어떻게 달라지는가?
{: .prompt-tip }

**풀이 방향:** 서명은 잎 번호 4바이트, 무작위값 32바이트, WOTS 서명 $67 \times 32 = 2{,}144$바이트, 인증 경로 $10 \times 32 = 320$바이트로 모두 2,500바이트이다. 높이를 20으로 늘리면 인증 경로만 320바이트 늘어 2,820바이트가 되지만, 서명 가능 횟수는 $2^{10}$에서 $2^{20}$으로 1,024배가 된다.

> **문제 2.** 어떤 기관이 SLH-DSA-128s 키 하나로 하루에 $2^{20}$개(약 100만 개)씩 10년(3,650일) 동안 서명한다고 하자. (1) 정리 09.5로 두 서명이 같은 잎을 쓸 확률의 상한을 구하라. (2) 그 상한이 작지 않은데도 SLH-DSA가 이 사용량에서 곧바로 위조 가능해지지 않는 이유를 정의 09.8로 설명하라.
{: .prompt-tip }

**풀이 방향:** (1) 서명 수는 $N = 3{,}650 \times 2^{20} = 3{,}827{,}302{,}400 \approx 2^{31.8}$이다. 상한은 $N^2/2^{64} \approx 0.79$이므로, 10년 사이에 어떤 두 서명이 같은 잎을 쓸 가능성을 배제할 수 없다. (2) 맨 아래에서 메시지에 서명하는 것은 일회용 서명이 아니라 소수회 서명인 FORS이다. 같은 FORS 키를 두 번 쓰면 $k$개 트리마다 비밀이 하나씩 더 드러날 뿐이고, 위조하려면 새 메시지 해시의 $k$개 조각이 모두 이미 공개된 잎에 맞아야 하므로 안전성은 사용 횟수에 따라 조금씩만 줄어든다. 위층 WOTS 키는 늘 같은 아래층 루트에 서명하므로 거듭 쓰여도 일회용 원칙을 어기지 않는다(4.1절). 잎이 한두 번 겹치는 것을 견디도록 설계된 것이 상태 없는 서명의 핵심이며, FIPS 205가 상정하는 키당 최대 $2^{64}$개는 이 사용량보다 훨씬 크다.

---

# 핵심 용어

| 용어 | 영문 | 뜻 |
|---|---|---|
| 일회용 서명 | one-time signature, OTS | 키 쌍 하나로 메시지 하나에만 서명하도록 설계된 서명(정의 09.1) |
| 램포트 서명 | Lamport signature | 해시 비트마다 비밀 두 개 중 하나를 공개하는 일회용 서명(정리 09.1) |
| 안전성 환원 | security reduction | 방식을 깨는 공격자로 바탕 문제를 푸는 알고리즘을 만드는 논증(정의 09.2) |
| 역상 저항성 | preimage resistance | 해시 출력에서 입력을 찾기 어렵다는 성질(01편 3.1절) |
| 잠긴 비트 | (이 편의 용어) | 재사용된 램포트 키에서 아직 한쪽 비밀만 공개된 비트 자리(정리 09.2) |
| 머클 트리 | Merkle tree | 일회용 공개키의 해시를 잎으로 하는 이진 해시 트리(정의 09.3) |
| 인증 경로 | authentication path | 잎에서 루트까지의 형제 노드 $h$개(정의 09.3) |
| 해시 사슬 | hash chain | 해시 함수를 거듭 적용해 만든 값의 열(정의 09.4) |
| 빈테르니츠 일회용 서명 | Winternitz one-time signature, WOTS | 해시 사슬로 숫자를 서명하는 일회용 서명(정의 09.4) |
| 체크섬 | checksum | 숫자를 키우는 위조를 막기 위해 함께 서명하는 값(정의 09.5, 정리 09.4) |
| 상태형 해시 기반 서명 | stateful hash-based signature | 다음 잎 번호를 기억하고 갱신해야 하는 서명(LMS·XMSS, 정의 09.6) |
| 하이퍼트리 | hypertree | 머클 트리를 여러 층으로 쌓은 구조(정의 09.7) |
| 소수회 서명 | few-time signature | 몇 번 재사용해도 안전성이 조금씩만 줄어드는 서명(정의 09.8) |
| FORS | Forest of Random Subsets | SLH-DSA의 맨 아래에서 메시지에 서명하는 소수회 서명(정의 09.8) |
| 헤지드 서명 | hedged signing | 서명할 때마다 새 난수를 섞는 서명 방식 |
| 하드웨어 보안 모듈 | hardware security module, HSM | 개인키를 밖으로 내보내지 않고 내부에서 암호 연산을 하는 장치 |

# 참고문헌

1. L. Lamport, "Constructing Digital Signatures from a One Way Function," Technical Report CSL-98, SRI International, 1979.
2. R. C. Merkle, "A Certified Digital Signature," *Advances in Cryptology — CRYPTO '89*, LNCS 435, Springer, 1990.
3. F. T. Leighton, S. Micali, "Large Provably Fast and Secure Digital Signature Schemes Based on Secure Hash Functions," 미국 특허 5,432,852, 1995.
4. J. Buchmann, E. Dahmen, A. Hülsing, "XMSS — A Practical Forward Secure Signature Scheme Based on Minimal Security Assumptions," *PQCrypto 2011*, LNCS 7071, Springer, 2011.
5. D. J. Bernstein 외, "SPHINCS: Practical Stateless Hash-Based Signatures," *EUROCRYPT 2015*, LNCS 9056, Springer, 2015.
6. A. Hülsing, D. Butin, S. Gazdag, J. Rijneveld, A. Mohaisen, *RFC 8391: XMSS: eXtended Merkle Signature Scheme*, IRTF, 2018.
7. D. McGrew, M. Curcio, S. Fluhrer, *RFC 8554: Leighton-Micali Hash-Based Signatures*, IRTF, 2019.
8. NIST, *SP 800-208: Recommendation for Stateful Hash-Based Signature Schemes*, 2020.
9. NIST, *FIPS 205: Stateless Hash-Based Digital Signature Standard*, 2024.
10. NIST, *FIPS 204: Module-Lattice-Based Digital Signature Standard*, 2024.
11. NSA, *CNSA 2.0*(국가안보시스템용 상용 암호 알고리즘 모음 2.0) 발표 권고문, 2022.
12. OpenSSL Project, *EVP_SIGNATURE-SLH-DSA(7)*, OpenSSL 3.5 매뉴얼; *EVP_SIGNATURE-LMS(7)*, OpenSSL 3.6 매뉴얼.
13. D. J. Bernstein, A. Hülsing, S. Kölbl, R. Niederhagen, J. Rijneveld, P. Schwabe, "The SPHINCS+ Signature Framework," *ACM CCS 2019*, 2019.
