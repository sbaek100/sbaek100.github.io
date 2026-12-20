---
title: "[양자내성암호의 기초] 01. 암호 기초 다시 보기 — 양자컴퓨터는 무엇을 위협하는가"
date: 2026-12-15 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - 대칭키암호
  - 공개키암호
  - 해시함수
  - 전자서명
  - KEM
  - RSA
  - Diffie-Hellman
math: true
mermaid: false
---

> 양자내성암호로의 전환은 기존 암호 전체를 바꾸는 일이 아니라, 양자컴퓨터에 취약한 **일부 기술만** 골라 교체하는 일이다. 무엇을 교체해야 하는지 판단하려면 먼저 현대 암호가 어떤 부품으로 이루어져 있고, 각 부품이 어떤 수학 문제에 안전성을 의존하는지 알아야 한다. 이 편에서는 대칭키 암호, 해시 함수, 공개키 암호, 키 합의, 전자서명, 키 캡슐화 메커니즘을 직접 실행하며 정리한다.
{: .prompt-info }

## 학습 목표

이 편을 마치면 다음을 할 수 있다.

1. 네 가지 보안 목표를 정의하고, 각 목표를 달성하는 암호 기술을 대응시킬 수 있다.
2. 대칭키 암호의 키 분배 문제를 설명하고, $n$명의 사용자에게 필요한 대칭키의 개수를 계산할 수 있다.
3. 해시 함수의 세 가지 안전성을 구별하고, 생일 공격의 비용이 약 $2^{n/2}$인 이유를 설명할 수 있다.
4. 작은 수로 RSA와 디피-헬만 키 합의를 계산하고, 각각의 안전성이 기대는 수학 문제를 설명할 수 있다.
5. 전자서명과 키 캡슐화 메커니즘의 구성 알고리즘을 설명하고, OpenSSL로 서명·검증과 캡슐화·역캡슐화를 실행할 수 있다.
6. TLS 1.3 연결에 쓰이는 암호 기술을 구분하고, 양자컴퓨터에 붕괴하는 기술과 약화되는 기술을 판별할 수 있다.

---

## 0. 실습 환경

**표 01-1.** 실습 환경

| 장비 | 주소 | 이 편에서 하는 일 |
|---|---|---|
| Ubuntu 26.04 LTS | `192.168.0.31` | OpenSSL로 AES, SHA-256, RSA, X25519, ECDSA, KEM 실행 |
| Windows 호스트 | — | Python으로 작은 수의 RSA, 디피-헬만, 생일 공격 실험 |

Ubuntu 실습은 모두 `~/pqc01` 디렉터리에서 진행한다.

```bash
# === Ubuntu 26.04 ===
mkdir -p ~/pqc01 && cd ~/pqc01
echo "Meet at the lab at 10 AM." > msg.txt
```

Python 실습 파일은 `$HOME\pqc\01` 폴더에 저장하고, 00편에서 만든 가상환경으로 실행한다.

```powershell
# === Windows PowerShell ===
$py = "$HOME\pqc-venv\Scripts\python.exe"
mkdir $HOME\pqc\01 -Force; cd $HOME\pqc\01
```

---

# 1. 보안 목표와 암호 기술

## 1.1 [이론] 네 가지 보안 목표

정보보호에서 암호가 달성하려는 목표는 일반적으로 다음 네 가지로 정리된다.

> **정의 01.1 (보안 목표)** **기밀성**(confidentiality)은 허가받지 않은 자가 정보의 내용을 알 수 없는 성질이다. **무결성**(integrity)은 정보가 전송·저장 중에 변경되지 않았음을 확인할 수 있는 성질이다. **신원확인**(authentication)은 통신 상대나 메시지 작성자가 주장하는 바로 그 주체임을 확인할 수 있는 성질이다. **부인방지**(non-repudiation)는 메시지를 보낸 주체가 나중에 그 사실을 부인할 수 없는 성질이다.

각 목표는 서로 다른 암호 기술로 달성된다. 그 대응 관계는 그림 01-1과 같다.

![보안 목표와 암호 기술의 대응: 기밀성은 대칭키 암호, 무결성은 해시·MAC과 전자서명, 신원확인과 부인방지는 전자서명. 키 설정은 대칭키 암호에 세션 키를 공급한다. 전자서명과 키 설정이 양자컴퓨터의 직접 공격 대상이다](/assets/img/posts/2026-12-15-pqc-01-security-goals.svg){: width="890" height="440" }
_그림 01-1. 보안 목표와 암호 기술의 대응_

그림 01-1에서 주목할 점은 **키 설정**(key establishment, 정의 00.2)이 보안 목표와 직접 연결되지 않고 대칭키 암호에 키를 공급하는 역할을 한다는 것이다. 실제 데이터를 보호하는 것은 대칭키 암호이지만, 그 키를 안전하게 만들어 나누는 일은 공개키 기술이 맡는다. 양자컴퓨터가 위협하는 것은 바로 이 공개키 기술(붉은 테두리)이다. 이 편의 나머지 부분은 각 기술을 하나씩 실행해 보고, 마지막 9절에서 이 그림을 양자컴퓨터의 관점에서 다시 읽는다.

---

# 2. 대칭키 암호

## 2.1 [이론] 같은 키로 잠그고 여는 암호

> **정의 01.2 (대칭키 암호)** **대칭키 암호**(symmetric-key cipher)는 암호화와 복호화에 같은 비밀 키를 사용하는 암호이다. 송신자와 수신자는 통신에 앞서 이 키를 공유하고 있어야 한다.

대칭키 암호의 현재 표준은 AES(Advanced Encryption Standard, FIPS 197)이며, 키 길이에 따라 AES-128, AES-192, AES-256으로 나뉜다. AES는 128비트(16바이트) 블록 단위로 동작하는 **블록 암호(block cipher)** 이고, 임의 길이의 데이터를 처리하기 위해 CBC, CTR, GCM 같은 **운영 모드(mode of operation)** 와 함께 사용한다. TLS 1.3은 암호화와 무결성 확인을 동시에 수행하는 **인증 암호(Authenticated Encryption with Associated Data, AEAD)** 방식인 AES-GCM을 주로 사용한다.

대칭키 암호는 빠르고, 현재까지 알려진 공격에 대해 충분한 안전성을 갖는다. 그러나 근본적인 한계가 하나 있다(그림 01-2).

![대칭키 암호의 구조: 앨리스와 밥이 같은 키 K로 암호화·복호화하며, 공격자는 암호문만 관찰한다. 같은 키 K를 어떻게 미리 나누어 가질지가 문제이다](/assets/img/posts/2026-12-15-pqc-01-symmetric.svg){: width="860" height="300" }
_그림 01-2. 대칭키 암호의 구조와 키 분배 문제_

송신자와 수신자가 **같은 키 K를 미리 안전하게 나누어 가져야 한다**는 것이다. 이를 **키 분배 문제(key distribution problem)** 라 한다. 사용자가 많아지면 필요한 키의 개수도 급격히 늘어난다(그림 01-3, 정리 01.1).

![키 개수 비교: 사용자 5명이 대칭키만 쓰면 두 사람마다 키 1개씩 10개가 필요하고, 공개키를 쓰면 한 사람당 키 쌍 1개씩 5쌍이면 된다](/assets/img/posts/2026-12-15-pqc-01-key-count.svg){: width="860" height="340" }
_그림 01-3. 대칭키 방식과 공개키 방식의 키 개수(사용자 5명)_

> **[참고] 정리 01.1 (대칭키 방식에 필요한 키의 개수)** $n$명의 사용자가 모든 쌍마다 서로 다른 대칭키를 하나씩 가지려면 키가 $\frac{n(n-1)}{2}$개 필요하다.
>
> **증명.** 키 하나는 서로 다른 두 사용자의 쌍 하나에 대응하므로, 필요한 키의 개수는 $n$명 중 순서 없이 2명을 고르는 경우의 수와 같다.
>
> $$\binom{n}{2} = \frac{n!}{2!\,(n-2)!} = \frac{n(n-1)}{2}$$
>
> 다른 방식으로 세어도 같다. 각 사용자는 나머지 $n-1$명과 키를 하나씩 공유하므로 사용자별 키를 모두 더하면 $n(n-1)$이다. 이때 키 하나는 그 키를 공유하는 두 사용자에게서 각각 한 번씩, 정확히 두 번 세어졌으므로 2로 나눈다. 따라서 필요한 키의 개수는 $\frac{n(n-1)}{2}$이며, 사용자 수의 제곱에 비례하여 증가한다. $\blacksquare$
{: .prompt-info }

## 2.2 [체험] 키 개수 계산 (Windows)

```python
# keycount.py : number of keys needed for n users
for n in [2, 10, 100, 1000, 10000]:
    print(f"users={n:6d}  symmetric={n * (n - 1) // 2:12d}  public-key pairs={n:6d}")
```

```powershell
# === Windows PowerShell ===
& $py keycount.py
```

```
users=     2  symmetric=           1  public-key pairs=     2
users=    10  symmetric=          45  public-key pairs=    10
users=   100  symmetric=        4950  public-key pairs=   100
users=  1000  symmetric=      499500  public-key pairs=  1000
users= 10000  symmetric=    49995000  public-key pairs= 10000
```

사용자 1만 명이면 대칭키만으로는 약 5천만 개의 키를 미리 안전하게 나누어야 한다. 인터넷처럼 처음 만나는 상대와 통신하는 환경에서는 이 방식이 불가능하며, 이 문제를 해결한 것이 4절 이후의 공개키 기술이다.

## 2.3 [체험] AES로 파일 암호화·복호화 (Ubuntu)

```bash
# === Ubuntu 26.04 ===
cd ~/pqc01
openssl enc -aes-256-cbc -pbkdf2 -salt -in msg.txt -out msg.enc -pass pass:correct-horse
wc -c msg.txt msg.enc
xxd msg.enc
```

- `-aes-256-cbc`는 AES-256을 CBC 모드로 사용한다는 뜻이다.
- `-pbkdf2`는 암호(password)로부터 실제 256비트 키를 유도하는 함수(PBKDF2)를 사용하도록 지정한다. 사람이 외울 수 있는 암호는 그 자체로 키가 될 수 없으므로 반드시 키 유도 과정을 거친다.
- 실습 편의를 위해 암호를 명령행에 적었으나, 실제 환경에서는 명령 기록에 남으므로 이렇게 하지 않는다.

실행 결과는 다음과 같다. (`Salted__` 뒤의 값은 실행할 때마다 달라진다.)

```
26 msg.txt
48 msg.enc
74 total
00000000: 5361 6c74 6564 5f5f c01f 433d 38ac 2147  Salted__..C=8.!G
00000010: b718 d603 6dd6 4784 d767 4797 002a 1980  ....m.G..gG..*..
00000020: 8166 01f4 5036 d991 d758 b776 90d8 863a  .f..P6...X.v...:
```

26바이트의 평문이 48바이트가 되었다. 앞의 16바이트는 `Salted__`라는 표식과 8바이트 솔트(salt)이고, 나머지 32바이트가 암호문이다. 26바이트를 블록 크기(16바이트)의 배수로 맞추기 위해 패딩이 붙어 32바이트가 되었다.

이제 올바른 암호와 틀린 암호로 각각 복호화한다.

```bash
# === Ubuntu 26.04 ===
openssl enc -d -aes-256-cbc -pbkdf2 -in msg.enc -pass pass:correct-horse
openssl enc -d -aes-256-cbc -pbkdf2 -in msg.enc -pass pass:wrong-pass > /dev/null
```

```
Meet at the lab at 10 AM.
bad decrypt
40A7B3B9A6790000:error:1C800064:Provider routines:ossl_cipher_unpadblock:bad decrypt:...
```

틀린 키로 복호화하면 무의미한 바이트열이 나오고, 마지막 블록의 패딩 형식이 맞지 않아 `bad decrypt` 오류가 발생한다. 다만 이 오류는 패딩 검사에서 우연히 발견된 것일 뿐 무결성 검사가 아니다. 틀린 키로도 낮은 확률(약 1/256)로 패딩 형식이 맞아 오류 없이 엉뚱한 평문이 출력될 수 있다. 무결성까지 보장하려면 AES-GCM 같은 인증 암호를 쓰거나 3.4절의 메시지 인증 코드(MAC)를 함께 사용해야 한다.

---

# 3. 해시 함수

## 3.1 [이론] 해시 함수의 세 가지 안전성

> **정의 01.3 (암호학적 해시 함수)** **해시 함수**(hash function) $H$는 임의 길이의 입력을 고정 길이의 출력(해시값, 다이제스트)으로 바꾸는 함수이다. **암호학적 해시 함수**는 다음 세 성질을 갖는 해시 함수이다. (1) **역상 저항성**(preimage resistance): 해시값 $h$가 주어졌을 때 $H(x)=h$인 $x$를 찾기 어렵다. (2) **제2역상 저항성**(second-preimage resistance): 입력 $x$가 주어졌을 때 $H(x^{\prime})=H(x)$인 다른 입력 $x^{\prime}\neq x$를 찾기 어렵다. (3) **충돌 저항성**(collision resistance): $H(x)=H(x^{\prime})$인 서로 다른 두 입력 $x, x^{\prime}$을 찾기 어렵다. 여기서 '어렵다'는 현실적인 계산 자원으로는 성공 확률이 무시할 만큼 작다는 뜻이다.

SHA-256(FIPS 180-4)은 출력이 256비트인 암호학적 해시 함수이다. 그림 01-4는 세 성질과 각각에 대한 일반 공격의 비용을 비교한 것이다.

![해시 함수의 세 가지 안전성: 역상 저항성(2^n), 제2역상 저항성(2^n), 충돌 저항성(2^(n/2)). SHA-256의 경우 각각 2^256, 2^256, 2^128](/assets/img/posts/2026-12-15-pqc-01-hash-properties.svg){: width="860" height="330" }
_그림 01-4. 해시 함수의 세 가지 안전성과 일반 공격의 비용_

$n$비트 해시에 대한 일반 공격 비용은 역상과 제2역상이 약 $2^n$이지만, 충돌은 약 $2^{n/2}$에 불과하다. 충돌을 약 $2^{n/2}$번의 계산으로 찾는 이 일반 공격을 **생일 공격**(birthday attack)이라 한다(정리 01.2). 23명만 모여도 생일이 같은 두 사람이 있을 확률이 50%를 넘는다는 생일 역설과 같은 원리이다. 이 차이 때문에 SHA-256의 충돌 저항성은 128비트 수준으로 평가되며, 이 값이 NIST 양자내성암호의 **보안 범주**(security category, 04편 정의 04.3) 중 범주 2의 기준이 된다.

> **[참고] 정리 01.2 (생일 경계)** 해시값이 $N=2^n$개의 값 가운데에서 균등하고 서로 독립적으로 정해진다고 하자. 서로 다른 입력 $k$개의 해시값 가운데 충돌이 한 번 이상 생길 확률 $P_{\text{col}}(k)$는
>
> $$P_{\text{col}}(k)\ge 1-\exp\left(-\frac{k(k-1)}{2N}\right)$$
>
> 를 만족한다. 특히 $k\ge\sqrt{2\ln 2\cdot N}+1$이면 $P_{\text{col}}(k)\ge\tfrac{1}{2}$이다. $\sqrt{2\ln 2}\approx 1.177$이므로, 약 $1.177\cdot 2^{n/2}$개의 해시값을 계산하면 충돌이 절반 이상의 확률로 생긴다.
>
> **증명.** 충돌이 **한 번도 없을** 확률을 $P_{\text{none}}(k)$라 하자. $(i+1)$번째 값이 앞의 $i$개와 모두 달라야 하므로
>
> $$P_{\text{none}}(k)=\prod_{i=1}^{k-1}\left(1-\frac{i}{N}\right)$$
>
> 이다. 모든 실수 $x$에 대해 $1-x\le e^{-x}$가 성립하므로
>
> $$P_{\text{none}}(k)\le\prod_{i=1}^{k-1}e^{-i/N}=\exp\left(-\frac{1}{N}\sum_{i=1}^{k-1}i\right)=\exp\left(-\frac{k(k-1)}{2N}\right)$$
>
> 이고, 따라서 $P_{\text{col}}(k)=1-P_{\text{none}}(k)\ge 1-e^{-k(k-1)/(2N)}$이다. 이제 $s=\sqrt{2\ln 2\cdot N}$이라 하자. $k\ge s+1$이면 $k(k-1)\ge (s+1)s\ge s^2=2\ln 2\cdot N$이므로 $e^{-k(k-1)/(2N)}\le e^{-\ln 2}=\tfrac{1}{2}$이고, 곧 $P_{\text{col}}(k)\ge\tfrac{1}{2}$이다. $\blacksquare$
>
> $x$가 작을 때 $1-x\approx e^{-x}$는 매우 정확한 근사이므로 이 하한은 실제 확률과 거의 같다. 따라서 충돌은 $2^{n/2}$ 정도의 계산으로 찾을 수 있다. 예를 들어 $n=24$이면 $\sqrt{N}=4096$이고, $k\approx 1.177\times 4096\approx 4{,}823$에서 충돌 확률이 약 50%가 된다.
{: .prompt-info }

## 3.2 [체험] 쇄도 효과 확인 (Ubuntu)

```bash
# === Ubuntu 26.04 ===
echo -n "PQC" | sha256sum
echo -n "PQc" | sha256sum
```

```
1e16ce798739675ee8982731c150775400a43da4b29be996358764468119b13a  -
0b06f8d43135bc962afeaeb721d31b84e72327a0a4ef3761a881769cc24e83c0  -
```

입력에서 대문자 `C` 하나를 소문자 `c`로 바꾸었을 뿐인데(1비트 차이) 출력은 전혀 다른 값이 되었다. 이를 **쇄도 효과(avalanche effect)** 라 한다. `echo`의 `-n` 옵션은 줄바꿈 문자를 붙이지 않게 한다. 이 옵션을 빼면 입력이 달라져 다른 해시값이 나온다.

## 3.3 [체험] 생일 공격 실험 (Windows)

SHA-256 전체(256비트)의 충돌을 찾는 것은 불가능하므로, 출력의 앞 24비트만 잘라 쓰는 "작은 해시"를 만들어 충돌을 찾는다.

```python
# birthday.py : find a collision of SHA-256 truncated to n bits
import hashlib, math, os, sys

nbits = int(sys.argv[1]) if len(sys.argv) > 1 else 24
trials = []
for run in range(5):
    seen = {}
    count = 0
    while True:
        msg = os.urandom(8)
        h = int.from_bytes(hashlib.sha256(msg).digest(), "big") >> (256 - nbits)
        count += 1
        if h in seen and seen[h] != msg:
            break
        seen[h] = msg
    trials.append(count)
    print(f"run {run + 1}: collision after {count} hashes")
print("average        :", sum(trials) // len(trials))
print("sqrt(pi/2*2^n) :", round(math.sqrt(math.pi / 2 * 2 ** nbits)))
print("2^n            :", 2 ** nbits)
```

```powershell
# === Windows PowerShell ===
& $py birthday.py 24
```

실행 결과의 예는 다음과 같다. (무작위 입력을 쓰므로 횟수는 실행마다 다르다.)

```
run 1: collision after 3394 hashes
run 2: collision after 3549 hashes
run 3: collision after 2388 hashes
run 4: collision after 1899 hashes
run 5: collision after 11316 hashes
average        : 4509
sqrt(pi/2*2^n) : 5134
2^n            : 16777216
```

가능한 해시값은 약 1,677만 개이지만 평균 수천 번 만에 충돌이 발생하였다. `sqrt(pi/2*2^n)`은 첫 충돌이 일어나기까지 필요한 횟수의 기댓값을 근사한 $\sqrt{\pi N/2}$이다. 실측값을 정리 01.2의 확률 곡선 위에 나타내면 그림 01-5와 같다.

![24비트 해시의 충돌 확률 곡선: 약 4,823회에서 충돌 확률이 50%에 이르며, 실측 5회(1,899~11,316회)가 곡선 위에 분포한다](/assets/img/posts/2026-12-15-pqc-01-birthday-curve.svg){: width="860" height="380" }
_그림 01-5. 24비트 해시의 충돌 확률과 실측값(정리 01.2)_

비트 수를 명령행 인자로 주어 `& $py birthday.py 32`로 실행하면 약 8만 번 안팎에서 충돌이 나온다. 비트 수가 8 늘 때 필요한 횟수가 $2^{8/2}=16$배 늘어나는지 확인해 본다.

## 3.4 [이론] 메시지 인증 코드

해시 함수는 누구나 계산할 수 있으므로, 공격자가 메시지를 바꾸고 해시값도 새로 계산하여 함께 바꾸어 넣으면 수신자는 변조를 알아챌 수 없다. 변조를 탐지하려면 **키를 아는 사람만 계산할 수 있는** 검사값이 필요하다.

> **정의 01.4 (메시지 인증 코드)** **메시지 인증 코드**(message authentication code, MAC)는 비밀 키 $K$와 메시지 $M$으로부터 짧은 **태그**(tag) $t=\mathrm{MAC}_K(M)$를 계산하는 함수이다. 송신자는 $(M, t)$를 보내고, 같은 키를 가진 수신자는 $\mathrm{MAC}_K(M)$을 다시 계산하여 $t$와 같은지 확인한다. 키를 모르는 공격자가 아직 태그를 본 적 없는 메시지에 대해 올바른 태그를 만들 수 없을 때 그 MAC은 안전하다(위조 불가능성, unforgeability). 해시 함수로 만든 대표적 MAC이 **HMAC**(RFC 2104, FIPS 198-1)이며, $\mathrm{HMAC}_K(M)=H\big((K\oplus opad)\parallel H((K\oplus ipad)\parallel M)\big)$로 정의된다.

MAC은 대칭키 방식이므로 무결성과 신원확인(같은 키를 가진 상대가 만들었다는 사실)을 제공하지만, 부인방지는 제공하지 못한다. 수신자도 같은 키로 똑같은 태그를 만들 수 있기 때문이다. 부인방지는 6절의 전자서명이 맡는다. TLS 1.3에서는 HMAC이 키 유도(HKDF)와 핸드셰이크의 Finished 메시지에 쓰인다(8절).

## 3.5 [체험] HMAC으로 변조 탐지 (Ubuntu)

```bash
# === Ubuntu 26.04 ===
cd ~/pqc01
openssl dgst -sha256 -hmac lab-secret msg.txt
sed 's/10 AM/11 AM/' msg.txt > msg-mod.txt
openssl dgst -sha256 -hmac lab-secret msg-mod.txt
openssl dgst -sha256 -hmac wrong-secret msg.txt
```

```
HMAC-SHA2-256(msg.txt)= 507e288763f64a2d937cc9e3746f8d7edc7455abe982984b391fa0407b54f54e
HMAC-SHA2-256(msg-mod.txt)= 10aecae19df7e4400f8c151a4630339383834d2287ee86509c9ff419f78b80af
HMAC-SHA2-256(msg.txt)= f7984f0bab645c09ac0ed7cdf12bd616cd3c5b6e58088302c1f9abb57966bf7b
```

- 첫 줄은 키 `lab-secret`으로 계산한 원래 메시지의 태그이다. 같은 파일과 같은 키로 계산하면 누구나 같은 값을 얻는다.
- 메시지를 한 글자만 바꾸면(둘째 줄) 태그가 완전히 달라진다. 수신자는 받은 태그와 다시 계산한 태그가 다르므로 변조를 탐지한다.
- 같은 메시지라도 키가 다르면(셋째 줄) 태그가 다르다. 따라서 키를 모르는 공격자는 변조한 메시지에 맞는 태그를 만들 수 없다. 이 점이 키 없이 누구나 계산하는 해시값(3.2절)과의 차이이다.


---

# 4. 공개키 암호와 RSA

## 4.1 [이론] 공개키와 개인키

> **정의 01.5 (공개키 암호)** **공개키 암호**(public-key cryptography)는 각 사용자가 **공개키**(public key)와 **개인키**(private key)의 쌍을 가지며, 공개키는 누구에게나 공개하고 개인키는 본인만 보관하는 암호 방식이다. 공개키 암호화에서는 공개키로 암호화한 것을 대응하는 개인키로만 복호화할 수 있다.

그림 01-6은 공개키 암호화의 과정을 나타낸다.

![공개키 암호: 밥이 키 쌍을 만들어 공개키를 공개하고, 앨리스는 밥의 공개키로 암호화하며, 밥은 개인키로 복호화한다. 공격자는 공개키와 암호문을 보아도 평문을 얻을 수 없다](/assets/img/posts/2026-12-15-pqc-01-public-key.svg){: width="860" height="340" }
_그림 01-6. 공개키 암호화와 복호화_

공개키 암호화는 다음 성질을 갖는 함수에 기반한다.

> **정의 01.6 (트랩도어 일방향 함수)** **트랩도어 일방향 함수**(trapdoor one-way function)는 누구나 쉽게 계산할 수 있지만 그 역을 구하기는 어렵고, 특별한 비밀 정보인 **트랩도어**(trapdoor)를 아는 사람만 역을 쉽게 구할 수 있는 함수이다.

RSA에서 이 함수는 $x\mapsto x^e \bmod n$이고 트랩도어는 개인키 $d$이다. $n=pq$의 두 소인수 $p, q$를 알면 $d$를 계산할 수 있으므로, RSA의 안전성은 $n$만 보고 $p$와 $q$를 찾는 **소인수분해 문제**(integer factorization problem)가 어렵다는 가정에 기대고 있다. 거꾸로 RSA를 깨는 일이 소인수분해만큼 어려운지는 증명되어 있지 않다.

RSA의 동작은 다음과 같다.

1. **키 생성**: 큰 소수 $p, q$를 고르고 $n=pq$, $\varphi(n)=(p-1)(q-1)$을 계산한다. $\gcd(e,\varphi(n))=1$인 $e$를 고르고, $ed\equiv 1 \pmod{\varphi(n)}$인 $d$를 구한다(정리 01.3). 공개키는 $(n, e)$, 개인키는 $d$이다. 표준 문서 FIPS 186-5는 $\varphi(n)$ 대신 $\lambda(n)=\mathrm{lcm}(p-1, q-1)$을 법으로 쓰지만, $\lambda(n)$도 $p-1$과 $q-1$의 공배수이므로 아래 정리 01.4의 증명은 같은 방식으로 성립한다(키 생성 절차의 세부는 NIST SP 800-56B Rev. 2와 FIPS 186-5 부록 A).
2. **암호화**: 평문 $m$ ($0\le m<n$)에 대해 $c = m^e \bmod n$
3. **복호화**: $m = c^d \bmod n$

작은 수로 이 과정을 따라가면 그림 01-7과 같다.

![작은 수의 RSA: p=61, q=53에서 n=3233, φ(n)=3120, e=17, d=2753. 평문 65는 암호문 2790이 되고 다시 65로 복원된다. n을 53×61로 인수분해하면 d를 복원할 수 있다](/assets/img/posts/2026-12-15-pqc-01-rsa-toy.svg){: width="860" height="420" }
_그림 01-7. 작은 수의 RSA(p = 61, q = 53)_

> **[참고] 정리 01.3 (모듈러 역원의 존재와 계산)** 양의 정수 $e, m$에 대해 $\gcd(e,m)=1$이면 $ed\equiv 1\pmod m$을 만족하는 정수 $d$가 법 $m$에 대해 유일하게 존재하며, **확장 유클리드 알고리즘**(extended Euclidean algorithm)으로 계산할 수 있다.
>
> **증명.** 유클리드 호제법은 $m$을 $e$로 나눈 나머지, $e$를 그 나머지로 나눈 나머지, … 를 차례로 구하며, 각 단계의 나머지는 '앞앞 단계의 수 − 몫 × 앞 단계의 수'이다. 처음 두 수 $m=1\cdot m+0\cdot e$와 $e=0\cdot m+1\cdot e$는 $m$과 $e$의 정수 계수 일차결합이고, 일차결합끼리의 차와 정수배도 일차결합이므로, 귀납적으로 모든 나머지는 $xm+ye$($x, y$는 정수) 꼴이다. 마지막 0이 아닌 나머지가 $\gcd(m,e)=1$이므로 $1=xm+ye$인 정수 $x, y$가 있고, 양변을 법 $m$으로 보면 $ye\equiv 1\pmod m$이다. 따라서 $d=y \bmod m$이 원하는 값이다. 유일성은, $ed\equiv ed^{\prime}\equiv 1$이면 $d\equiv d(ed^{\prime})=(de)d^{\prime}\equiv d^{\prime}\pmod m$이기 때문이다. $\blacksquare$
>
> **예.** $m=3120$, $e=17$일 때 $17d\equiv 1\pmod{3120}$을 만족하는 $d$를 구한다. 먼저 유클리드 호제법으로 $\gcd(3120, 17)$을 계산한다.
>
> $$3120 = 183\cdot 17 + 9,\qquad 17 = 1\cdot 9 + 8,\qquad 9 = 1\cdot 8 + 1$$
>
> 나머지가 1이므로 $\gcd(3120,17)=1$이고 역원이 존재한다. 이제 식을 거꾸로 대입한다.
>
> $$1 = 9 - 8 = 9 - (17 - 9) = 2\cdot 9 - 17 = 2\,(3120 - 183\cdot 17) - 17 = 2\cdot 3120 - 367\cdot 17$$
>
> 양변을 $3120$으로 나눈 나머지를 취하면 $-367\cdot 17\equiv 1\pmod{3120}$이다. 따라서 $d\equiv -367\equiv 3120-367 = 2753\pmod{3120}$이다. 검산하면 $17\times 2753 = 46801 = 15\times 3120 + 1$이다.
{: .prompt-info }

> **[참고] 정리 01.4 (RSA의 정확성)** $p, q$가 서로 다른 소수이고 $n=pq$, $ed\equiv 1\pmod{\varphi(n)}$이면, 모든 정수 $0\le m<n$에 대해 $(m^e \bmod n)^d \bmod n = m$이다.
>
> **증명.** $(m^e)^d\equiv m\pmod n$임을 보이면 된다. $ed\equiv 1\pmod{\varphi(n)}$이므로 어떤 정수 $k\ge 0$에 대해 $ed = 1 + k(p-1)(q-1)$이다.
>
> **(1) 법 $p$에서.** $p\mid m$이면 양변이 모두 $0$이므로 $m^{ed}\equiv m\pmod p$이다. $p\nmid m$이면 페르마의 소정리에 의해 $m^{p-1}\equiv 1\pmod p$이므로
>
> $$m^{ed} = m\cdot\left(m^{p-1}\right)^{k(q-1)}\equiv m\cdot 1^{k(q-1)} = m\pmod p.$$
>
> **(2) 법 $q$에서.** 같은 논리로 $m^{ed}\equiv m\pmod q$이다.
>
> **(3) 결합.** $p$와 $q$는 서로 다른 소수이므로 $p\mid(m^{ed}-m)$이고 $q\mid(m^{ed}-m)$이면 $pq\mid(m^{ed}-m)$이다($p$와 $q$가 서로소이기 때문이다). 따라서 $m^{ed}\equiv m\pmod n$이고, $0\le m<n$이므로 $c^d \bmod n = m$이다. $\blacksquare$
>
> 이 증명은 $\gcd(m,n)\neq 1$인 경우까지 포함한다. 오일러 정리 $m^{\varphi(n)}\equiv 1$만으로 증명하면 $\gcd(m,n)=1$인 경우만 다루게 된다는 점에 주의한다.
{: .prompt-info }

## 4.2 [체험] 작은 수의 RSA와 인수분해 공격 (Windows)

```python
# toy_rsa.py : textbook RSA with tiny primes (NOT secure)
p, q = 61, 53
n = p * q
phi = (p - 1) * (q - 1)
e = 17
d = pow(e, -1, phi)            # modular inverse of e mod phi
print("n =", n, " phi =", phi, " e =", e, " d =", d)
print("e*d mod phi =", (e * d) % phi)

m = 65                         # message (must be < n)
c = pow(m, e, n)               # encryption: c = m^e mod n
m2 = pow(c, d, n)              # decryption: m = c^d mod n
print("m =", m, " c =", c, " decrypted =", m2)

# attacker: factor n by trial division -> recover d
for f in range(2, n):
    if n % f == 0:
        break
d_attack = pow(e, -1, (f - 1) * (n // f - 1))
print("factor found:", f, n // f, " recovered d =", d_attack)
```

```powershell
# === Windows PowerShell ===
& $py toy_rsa.py
```

```
n = 3233  phi = 3120  e = 17  d = 2753
e*d mod phi = 1
m = 65  c = 2790  decrypted = 65
factor found: 53 61  recovered d = 2753
```

마지막 줄은 공격자의 관점이다. 공개된 $n$을 인수분해하면 $\varphi(n)$을 계산할 수 있고, 그러면 개인키 $d$를 곧바로 복원할 수 있다. $n=3233$은 나눗셈 몇 번으로 인수분해되지만, 실제 RSA의 $n$은 2048비트(약 617자리 십진수)이므로 현재 알려진 고전 알고리즘으로는 현실적인 시간 안에 인수분해할 수 없다. 그러나 **쇼어 알고리즘(Shor's algorithm)** 을 실행할 수 있는 양자컴퓨터는 인수분해를 다항 시간에 수행한다. 이것이 RSA가 양자컴퓨터에 취약한 이유이며, 02편에서 그 원리를 다룬다.

> 위 코드는 원리 확인용 **교과서 RSA(textbook RSA)** 이다. 같은 평문이 항상 같은 암호문이 되는 등 여러 약점이 있으므로, 실제로는 무작위성을 더하는 패딩(OAEP)과 함께 사용한다.
{: .prompt-warning }

## 4.3 [체험] OpenSSL로 RSA-2048 사용 (Ubuntu)

```bash
# === Ubuntu 26.04 ===
openssl genpkey -quiet -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out rsa.key
openssl pkey -in rsa.key -pubout -out rsa.pub
openssl pkey -in rsa.pub -pubin -noout -text | head -2
openssl pkeyutl -encrypt -pubin -inkey rsa.pub -pkeyopt rsa_padding_mode:oaep -in msg.txt -out msg.rsa
wc -c msg.rsa
openssl pkeyutl -decrypt -inkey rsa.key -pkeyopt rsa_padding_mode:oaep -in msg.rsa
```

```
Public-Key: (2048 bit)
Modulus:
256 msg.rsa
Meet at the lab at 10 AM.
```

- 26바이트의 평문이 256바이트(2048비트)의 암호문이 되었다. RSA의 암호문은 항상 $n$과 같은 크기이다.
- RSA는 연산이 느리고 한 번에 암호화할 수 있는 길이도 $n$보다 작아야 하므로, 실제로는 데이터 자체가 아니라 **대칭키를 암호화하여 전달하는 용도**로 쓰였다(RSA 키 전송). 이 방식은 TLS 1.3에서 제거되었고, 그 자리를 5절의 디피-헬만 키 합의가 대신한다.

---

# 5. 디피-헬만 키 합의

## 5.1 [이론] 공개된 값만으로 같은 비밀을 만드는 방법

1976년 디피(Diffie)와 헬만(Hellman)은 미리 비밀을 공유하지 않은 두 사람이 **공개된 채널에서 값을 주고받는 것만으로** 같은 비밀값을 만드는 방법을 제안하였다. 이를 **디피-헬만 키 합의(Diffie-Hellman key agreement)** 라 한다.

1. 공개 파라미터로 소수 $p$와 생성원 $g$를 정한다.
2. 앨리스는 비밀 $a$를 골라 $A=g^a \bmod p$를, 밥은 비밀 $b$를 골라 $B=g^b \bmod p$를 상대에게 보낸다.
3. 앨리스는 $B^a \bmod p$를, 밥은 $A^b \bmod p$를 계산한다. 두 값은 같다(정리 01.5).

![작은 수의 디피-헬만: p=23, g=5. 앨리스의 비밀 a=6에서 A=8, 밥의 비밀 b=15에서 B=19. 두 사람 모두 공유 비밀 2를 얻는다. 도청자는 5^x ≡ 8 (mod 23)을 풀어야 한다](/assets/img/posts/2026-12-15-pqc-01-dh-toy.svg){: width="860" height="430" }
_그림 01-8. 작은 수의 디피-헬만 키 합의(p = 23, g = 5)_

도청자는 $p, g, A, B$를 모두 볼 수 있다(그림 01-8). 도청자가 공유 비밀을 계산하는 가장 직접적인 방법은 $A$에서 $a$를 구하는 것이며, 이는 다음 문제이다.

> **정의 01.7 (이산로그 문제)** 소수 $p$와 생성원 $g$, 그리고 $A=g^a \bmod p$가 주어졌을 때 지수 $a$를 구하는 문제를 법 $p$에 대한 **이산로그 문제**(discrete logarithm problem)라 한다. 타원곡선 위의 점 $P$와 그 $a$배인 점 $aP$로부터 $a$를 구하는 문제는 **타원곡선 이산로그 문제**(elliptic curve discrete logarithm problem, ECDLP)라 한다.

큰 $p$에 대해서는 이 문제를 효율적으로 푸는 고전 알고리즘이 알려져 있지 않다. 현재 TLS 1.3과 SSH는 같은 원리를 타원곡선 위에서 구현한 **타원곡선 디피-헬만(ECDH)**, 특히 X25519를 사용한다.

> **[참고] 정리 01.5 (디피-헬만의 정확성)** 공개 파라미터 $p, g$와 비밀 $a, b$에 대해 $A=g^a \bmod p$, $B=g^b \bmod p$이면 $B^a\equiv A^b\equiv g^{ab}\pmod p$이다.
>
> **증명.** 지수 법칙 $(x^s)^t = x^{st}$와 곱셈의 교환법칙 $ab=ba$에 의해
>
> $$B^a = (g^b)^a = g^{ba} = g^{ab} = (g^a)^b = A^b \pmod p$$
>
> 이다. 모듈러 연산에서도 지수 법칙이 그대로 성립하므로 두 사람은 항상 같은 값 $g^{ab}\bmod p$를 얻는다. $\blacksquare$
>
> 정확성과 달리 **안전성은 증명된 것이 아니라 가정**이다. "$g, g^a, g^b$로부터 $g^{ab}$를 계산하기 어렵다"는 가정을 계산적 디피-헬만(Computational Diffie-Hellman, CDH) 가정이라 한다. 쇼어 알고리즘은 이산로그 문제를 다항 시간에 풀므로, 양자컴퓨터 앞에서는 이 가정이 성립하지 않는다.
{: .prompt-info }

## 5.2 [체험] 작은 수의 디피-헬만과 이산로그 공격 (Windows)

```python
# toy_dh.py : Diffie-Hellman with a tiny prime (NOT secure)
p, g = 23, 5                   # public parameters
a, b = 6, 15                   # secrets of Alice and Bob
A = pow(g, a, p)               # Alice sends A
B = pow(g, b, p)               # Bob sends B
print("public: p =", p, " g =", g, " A =", A, " B =", B)
print("Alice computes B^a mod p =", pow(B, a, p))
print("Bob   computes A^b mod p =", pow(A, b, p))

# eavesdropper: brute-force discrete log of A
x = next(x for x in range(p) if pow(g, x, p) == A)
print("eavesdropper finds a =", x, " -> secret =", pow(B, x, p))
```

```powershell
# === Windows PowerShell ===
& $py toy_dh.py
```

```
public: p = 23  g = 5  A = 8  B = 19
Alice computes B^a mod p = 2
Bob   computes A^b mod p = 2
eavesdropper finds a = 6  -> secret = 2
```

$p=23$이면 가능한 지수가 22개뿐이므로 도청자가 모두 대입해 $a$를 찾는다. 실제 X25519는 약 $2^{251}$개의 가능한 비밀값을 가지므로 이런 전수조사는 불가능하다.

## 5.3 [체험] X25519 키 합의 (Ubuntu)

```bash
# === Ubuntu 26.04 ===
for u in alice bob; do
  openssl genpkey -algorithm X25519 -out $u.key
  openssl pkey -in $u.key -pubout -out $u.pub
done
openssl pkey -in alice.pub -pubin -noout -text
openssl pkeyutl -derive -inkey alice.key -peerkey bob.pub -out s_alice.bin
openssl pkeyutl -derive -inkey bob.key -peerkey alice.pub -out s_bob.bin
xxd -p -c 32 s_alice.bin
xxd -p -c 32 s_bob.bin
cmp s_alice.bin s_bob.bin && echo "SAME"
```

실행 결과는 다음과 같다. (키는 무작위로 생성되므로 값은 실행마다 다르다.)

```
X25519 Public-Key:
pub:
    37:cd:d3:0b:ee:a2:e3:d4:e0:2b:50:93:36:78:a1:
    9c:f5:22:d9:24:8a:ef:2a:c5:f3:bd:46:a1:c3:d4:
    23:1c
006914fe3895f5847be8e389c48526b85284452380988df9449753718fbfb51d
006914fe3895f5847be8e389c48526b85284452380988df9449753718fbfb51d
SAME
```

- X25519의 공개키는 **32바이트**이다. 00편에서 본 TLS의 `key_share`가 X25519만 쓸 때 32바이트였던 것과 같은 값이다.
- `-derive`는 내 개인키와 상대의 공개키로 공유 비밀을 계산한다. 앨리스와 밥이 각자 계산한 32바이트 값이 일치한다.

---

# 6. 전자서명

## 6.1 [이론] 개인키로 서명하고 공개키로 검증한다

> **정의 01.8 (전자서명)** **전자서명 기법**(digital signature scheme)은 세 알고리즘 $\mathsf{KeyGen}() \rightarrow (pk, sk)$, $\mathsf{Sign}(sk, M) \rightarrow \sigma$, $\mathsf{Verify}(pk, M, \sigma) \rightarrow$ 참 또는 거짓으로 이루어진다. 올바르게 만든 서명은 항상 검증을 통과해야 하고(**정확성**), 개인키를 모르는 자는 서명받은 적이 없는 메시지에 대해 검증을 통과하는 서명을 만들 수 없어야 한다(**위조 불가능성**, unforgeability).

서명자는 **개인키**로 서명을 만들고, 누구나 서명자의 **공개키**로 그 서명을 검증한다(그림 01-9). 개인키는 서명자만 가지고 있으므로 올바른 서명은 서명자만 만들 수 있다.

![전자서명의 생성과 검증: 앨리스는 메시지의 SHA-256 해시를 개인키로 서명하고, 밥은 수신한 메시지의 해시와 서명을 앨리스의 공개키로 검증한다. 메시지가 1비트라도 바뀌면 검증에 실패한다](/assets/img/posts/2026-12-15-pqc-01-signature.svg){: width="860" height="330" }
_그림 01-9. 전자서명의 생성과 검증_

RSA 서명과 ECDSA는 메시지 전체가 아니라 메시지의 해시값에 서명한다(hash-then-sign). 따라서 이러한 서명의 안전성은 서명 알고리즘의 안전성과 해시 함수의 충돌 저항성 모두에 의존한다. 충돌하는 두 메시지를 찾을 수 있다면 한쪽에 받은 서명을 다른 쪽에 그대로 붙일 수 있기 때문이다.

전자서명은 무결성, 신원확인, 부인방지를 동시에 제공하며, 인증서와 공개키 기반 구조(Public Key Infrastructure, PKI), 소프트웨어 업데이트 서명, 전자문서 등 신뢰의 기반이 되는 거의 모든 곳에 쓰인다. 현재 주로 쓰이는 RSA 서명과 ECDSA는 각각 소인수분해와 (타원곡선) 이산로그 문제에 기반하므로 역시 양자컴퓨터에 취약하다.

## 6.2 [체험] ECDSA 서명과 위변조 탐지 (Ubuntu)

```bash
# === Ubuntu 26.04 ===
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out ec.key
openssl pkey -in ec.key -pubout -out ec.pub
openssl dgst -sha256 -sign ec.key -out msg.sig msg.txt
wc -c msg.sig
openssl dgst -sha256 -verify ec.pub -signature msg.sig msg.txt
echo "Meet at the lab at 11 AM." > msg2.txt
openssl dgst -sha256 -verify ec.pub -signature msg.sig msg2.txt
```

```
71 msg.sig
Verified OK
40D781A93C7D0000:error:030000EA:digital envelope routines:EVP_DigestVerifyFinal:provider signature failure:...
Verification failure
```

- ECDSA P-256 서명은 두 정수 $(r, s)$를 DER 형식으로 담은 것으로, 대개 70~72바이트이다.
- 오류 줄(표준 오류)과 `Verification failure` 줄(표준 출력)의 순서는 터미널에 따라 바뀌어 보일 수 있다.
- 메시지의 `10`을 `11`로 한 글자만 바꾸었는데 검증에 실패하였다. 해시값이 완전히 달라지기 때문이다(3.2절).

---

# 7. 키 캡슐화 메커니즘

## 7.1 [이론] 키 합의와 키 캡슐화

NIST가 표준화한 양자내성 키 설정 알고리즘 ML-KEM은 디피-헬만 같은 키 합의가 아니라 **키 캡슐화 메커니즘**이다.

> **정의 01.9 (키 캡슐화 메커니즘)** **키 캡슐화 메커니즘**(key encapsulation mechanism, KEM)은 다음 세 알고리즘으로 이루어진다. $\mathsf{KeyGen}() \rightarrow (pk, sk)$는 수신자의 공개키와 개인키를 만든다. $\mathsf{Encaps}(pk) \rightarrow (K, ct)$는 송신자가 실행하며, 무작위 공유 비밀 $K$와 이를 $pk$로 "포장한" 암호문 $ct$를 만든다. $\mathsf{Decaps}(sk, ct) \rightarrow K$는 수신자가 실행하며, 개인키로 포장을 풀어 $K$를 얻는다. 올바르게 만든 $(K, ct)$에 대해 $\mathsf{Decaps}(sk, ct)=K$가 성립해야 한다(**정확성**).

ML-KEM처럼 정확성이 무시할 만큼 작은 확률로 깨질 수 있는 KEM도 있다(06편). 그림 01-10은 디피-헬만 키 합의와 KEM의 메시지 흐름을 비교한 것이다.

![키 합의와 KEM의 비교: 디피-헬만은 두 사람이 대칭적으로 공개값을 교환하고, KEM은 수신자의 공개키로 송신자가 K를 캡슐화한 암호문을 보내 한 번의 왕복으로 K를 전달한다. 암호문 크기는 DHKEM(X25519) 32 B, RSASVE 256 B, ML-KEM-768 1,088 B](/assets/img/posts/2026-12-15-pqc-01-kem-vs-dh.svg){: width="860" height="420" }
_그림 01-10. 키 합의와 키 캡슐화 메커니즘의 비교_

KEM은 공개키 암호와 비슷해 보이지만, 송신자가 원하는 메시지를 암호화하는 것이 아니라 **알고리즘이 무작위로 만든 키**를 전달한다는 점이 다르다. 사용 목적을 "키 하나를 안전하게 전달하는 것"으로 좁혔기 때문에 설계와 안전성 증명이 단순해지고, 디피-헬만, RSA, 격자 기반 암호를 모두 같은 인터페이스로 다룰 수 있다. 실제로 디피-헬만과 RSA도 KEM 형태로 바꾸어 쓸 수 있다.

> **[참고] 정리 01.6 (DHKEM의 정확성)** 아래와 같이 디피-헬만으로 만든 KEM(DHKEM을 단순화한 형태)에서, $\mathsf{Decaps}$는 항상 $\mathsf{Encaps}$가 출력한 것과 같은 $K$를 낸다.
>
> 수신자의 키 쌍을 $sk=s$, $pk=g^s$라 하고, $H$를 해시(키 유도) 함수라 하자.
>
> - $\mathsf{Encaps}(pk)$: 무작위 $r$을 골라 $ct=g^r$, $K=H\left(pk^{\,r}\right)=H\left(g^{sr}\right)$을 출력한다.
> - $\mathsf{Decaps}(sk, ct)$: $K^{\prime}=H\left(ct^{\,s}\right)=H\left(g^{rs}\right)$을 출력한다.
>
> **증명.** $sr=rs$이므로 $g^{sr}=g^{rs}$이고, 같은 입력에 대한 해시값은 같으므로 $K^{\prime}=K$이다. 즉 DHKEM은 5.1절의 디피-헬만에서 송신자가 매번 새로운 일회용 키 $r$을 쓰는 경우와 같다. $\blacksquare$
>
> RSA로도 같은 방식의 KEM을 만들 수 있다.
>
> **따름정리 01.7 (RSASVE의 정확성)** 송신자가 무작위 정수 $z$($1<z<n-1$)를 골라 $ct=z^e \bmod n$을 보내고 $z$를 공유 비밀로 쓰면, 수신자는 $ct^d\bmod n = z$로 같은 값을 얻는다. 이 KEM을 RSASVE(RSA secret-value encapsulation)라 한다.
>
> **증명.** 정리 01.4에서 $m=z$로 두면 된다. $\blacksquare$
{: .prompt-info }

## 7.2 [체험] 세 가지 KEM 비교 (Ubuntu)

OpenSSL 3.5는 X25519와 RSA에 대해서도 KEM 인터페이스(`-encap`, `-decap`)를 제공한다. 5.3절과 4.3절에서 만든 키를 그대로 쓰고, ML-KEM-768 키를 새로 만들어 세 방식을 비교한다.

```bash
# === Ubuntu 26.04 ===
# 1) DHKEM with X25519 (Bob's key from 5.3)
openssl pkeyutl -encap -inkey bob.pub -pubin -kemop DHKEM -out ct.bin -secret ss_send.bin
openssl pkeyutl -decap -inkey bob.key -kemop DHKEM -in ct.bin -secret ss_recv.bin
wc -c ct.bin ss_send.bin; cmp ss_send.bin ss_recv.bin && echo "SAME"

# 2) RSASVE with RSA-2048 (key from 4.3)
openssl pkeyutl -encap -inkey rsa.pub -pubin -kemop RSASVE -out rct.bin -secret rss_send.bin
openssl pkeyutl -decap -inkey rsa.key -kemop RSASVE -in rct.bin -secret rss_recv.bin
wc -c rct.bin rss_send.bin; cmp rss_send.bin rss_recv.bin && echo "SAME"

# 3) ML-KEM-768 (post-quantum)
openssl genpkey -algorithm ML-KEM-768 -out mk.key
openssl pkey -in mk.key -pubout -out mk.pub
openssl pkeyutl -encap -inkey mk.pub -pubin -out mct.bin -secret mss_send.bin
openssl pkeyutl -decap -inkey mk.key -in mct.bin -secret mss_recv.bin
wc -c mct.bin mss_send.bin; cmp mss_send.bin mss_recv.bin && echo "SAME"
```

```
32 ct.bin
32 ss_send.bin
64 total
SAME
256 rct.bin
256 rss_send.bin
512 total
SAME
1088 mct.bin
  32 mss_send.bin
1120 total
SAME
```

**표 01-2.** 세 가지 KEM의 비교(실측)

| KEM | 기반 문제 | 암호문 | 공유 비밀 | 양자컴퓨터 |
|---|---|---|---|---|
| DHKEM (X25519) | 타원곡선 이산로그 | 32 B | 32 B | 취약 |
| RSASVE (RSA-2048) | 소인수분해 | 256 B | 256 B | 취약 |
| ML-KEM-768 | 모듈 격자(Module-LWE) | 1,088 B | 32 B | 안전 |

세 방식 모두 **같은 명령, 같은 인터페이스**로 동작한다(표 01-2). 이것이 KEM이라는 추상화의 장점이며, 알고리즘을 교체하기 쉬운 구조, 즉 **암호 민첩성(crypto-agility)** 의 출발점이다. 동시에 ML-KEM의 암호문은 X25519보다 34배 크다는 점도 확인할 수 있다. 이 크기 차이가 통신에 주는 영향은 11편에서 측정한다.

---

# 8. 실제 통신에서의 조합: TLS 1.3

## 8.1 [이론] 하나의 연결에 쓰이는 암호 기술들

지금까지 다룬 기술은 실제로 하나의 TLS 1.3 연결 안에서 함께 동작한다(그림 01-11).

![TLS 1.3 핸드셰이크와 암호 기술의 대응: key_share는 키 설정, Certificate와 CertificateVerify는 전자서명, Finished는 MAC, Application Data는 AES-256-GCM, 세션 키는 HKDF-SHA384로 유도한다](/assets/img/posts/2026-12-15-pqc-01-tls13-map.svg){: width="860" height="520" }
_그림 01-11. TLS 1.3 핸드셰이크와 암호 기술의 대응_

1. **키 설정**: ClientHello와 ServerHello의 `key_share`로 공유 비밀을 만든다.
2. **키 유도**: 해시 기반 키 유도 함수(HKDF)로 공유 비밀에서 여러 세션 키를 유도한다.
3. **서버 인증**: 서버가 인증서(CA의 서명)와 CertificateVerify(서버 개인키의 서명)로 신원을 증명한다.
4. **핸드셰이크 무결성**: Finished 메시지의 MAC으로 핸드셰이크 전체가 변조되지 않았음을 확인한다.
5. **데이터 보호**: 이후 모든 데이터를 AES-GCM으로 암호화한다.

## 8.2 [체험] 실제 연결에서 각 기술 확인 (Ubuntu)

```bash
# === Ubuntu 26.04 ===
echo | openssl s_client -connect www.cloudflare.com:443 \
  -servername www.cloudflare.com -brief 2>&1 | head -10
```

```
Connecting to 104.16.123.96
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=www.cloudflare.com
Hash used: SHA256
Signature type: ecdsa_secp256r1_sha256
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
DONE
```

**표 01-3.** `s_client` 출력의 각 줄과 암호 기술

| 출력 줄 | 의미 | 기술 | 양자컴퓨터 |
|---|---|---|---|
| `Negotiated TLS1.3 group: X25519MLKEM768` | 키 설정 방식 | 하이브리드 KEM | 안전 |
| `Ciphersuite: TLS_AES_256_GCM_SHA384` | 데이터 암호화와 키 유도 | AES-256-GCM, SHA-384 | 영향 작음 |
| `Signature type: ecdsa_secp256r1_sha256` | 서버 인증 | ECDSA P-256 | **취약** |
| `Hash used: SHA256` | 서명에 쓰인 해시 | SHA-256 | 영향 작음 |

이 연결의 키 설정은 이미 양자내성 방식이지만, **서버 인증은 여전히 ECDSA**이다. 키 설정과 서명은 서로 다른 시점의 위협을 받는다. 키 설정은 오늘 기록된 통신이 미래에 해독되는 위협을, 서명은 양자컴퓨터가 등장한 이후 위조되는 위협을 받는다. 이 차이 때문에 여러 국가의 전환 계획은 키 설정의 전환 기한을 서명보다 앞에 둔다. 예를 들어 미국 행정명령 14412(2026년 6월)는 고가치 시스템의 키 설정을 2030년 말까지, 서명을 2031년 말까지 전환하도록 정하였다. 전환의 순서는 14·15편에서, 각국의 정책은 16편에서 다룬다.

---

# 9. 양자컴퓨터의 관점에서 다시 보기

## 9.1 [이론] 붕괴하는 것과 약해지는 것

양자컴퓨터 알고리즘 중 암호에 중요한 것은 두 가지이다.

- **쇼어 알고리즘**: 소인수분해와 이산로그 문제를 다항 시간에 푼다. 이 문제에 기반한 RSA, 디피-헬만, ECDH, ECDSA, EdDSA는 **붕괴**한다.
- **그로버 알고리즘(Grover's algorithm)**: 정렬되지 않은 탐색을 제곱근 횟수로 줄인다. AES와 해시 함수의 안전성 여유가 **줄어들지만 붕괴하지는 않는다.** 실제 효과가 이론보다 작은 이유는 02편에서 다룬다.

그림 01-12는 두 알고리즘이 각 암호 기술에 미치는 영향과 대체 기술을 정리한 것이다.

![양자컴퓨터의 영향: 쇼어 알고리즘으로 RSA, DH·ECDH, ECDSA·EdDSA가 붕괴하고, 그로버 알고리즘으로 AES, SHA, HMAC은 약화되지만 유지되며, 대체 기술은 ML-KEM, ML-DSA·FN-DSA, SLH-DSA·LMS이다](/assets/img/posts/2026-12-15-pqc-01-quantum-impact.svg){: width="860" height="380" }
_그림 01-12. 양자컴퓨터가 암호 기술에 미치는 영향_

따라서 양자내성암호 전환의 대상은 **공개키 기술(키 설정과 전자서명)** 이다. 대칭키 암호와 해시 함수는 충분한 길이를 쓰는 한 계속 사용한다. 어느 길이를 충분하다고 볼지는 기관마다 관점이 다르다. 국가정보원의 기준 초안과 EU는 AES-128을 계속 허용하지만, 미국 NSA의 CNSA 2.0은 AES-256을 요구한다(02편). 「민간 양자내성암호 전환 가이드」(과학기술정보통신부·한국인터넷진흥원, 2026년 12월 초안)도 대칭키 암호와 해시 함수를 공개키 암호와 같은 수준의 취약 대상으로 분류하는 것은 적절하지 않다고 명시한다.

## 9.2 [이론] 키 설정이 깨지면 AES도 소용없다

그러나 AES-256으로 암호화한 통신이라고 해서 안전하다고 할 수는 없다. 그림 01-13은 오늘 기록된 TLS 통신이 미래에 해독되는 과정이다.

![HNDL 공격의 연쇄: 오늘 TLS 핸드셰이크와 암호문을 저장하고, 미래에 양자컴퓨터로 key_share의 X25519 공개값에서 비밀값을 복원하면 공유 비밀, HKDF 세션 키, AES 키를 차례로 얻어 평문이 노출된다. 하이브리드 X25519MLKEM768이었다면 세션 키를 복원할 수 없다](/assets/img/posts/2026-12-15-pqc-01-hndl-chain.svg){: width="860" height="330" }
_그림 01-13. HNDL 공격의 연쇄_

AES-256 자체는 깨지지 않았다. 그러나 AES 키는 키 설정에서 만든 공유 비밀로부터 유도되므로, 키 설정이 깨지면 AES 키도 드러난다. 암호 시스템의 안전성은 **가장 약한 고리**에 의해 결정된다. 이처럼 지금 수집하고 나중에 해독하는 공격을 HNDL(Harvest Now, Decrypt Later)이라 하며, 02편에서 실제 패킷으로 재현한다.

---

# 10. 요약

**표 01-4.** 암호 기술별 양자컴퓨터의 영향

| 기술 | 대표 알고리즘 | 안전성의 근거 | 양자컴퓨터 | 대체 기술 |
|---|---|---|---|---|
| 대칭키 암호 | AES-256 | 알려진 구조적 공격 없음 | 약화(유지) | — |
| 해시 함수 | SHA-256 | 충돌 저항성 $2^{128}$ | 약화(유지) | — |
| 키 설정 | RSA, ECDH(X25519) | 소인수분해, 이산로그 | **붕괴** | ML-KEM |
| 전자서명 | RSA, ECDSA | 소인수분해, 이산로그 | **붕괴** | ML-DSA, SLH-DSA (FN-DSA는 표준 제정 중) |

- 대칭키 암호는 빠르지만 키 분배 문제가 있고, 이를 공개키 기술(키 설정)이 해결한다.
- 해시 함수의 충돌 저항성은 출력 길이의 절반($2^{n/2}$) 수준이다.
- RSA는 소인수분해, 디피-헬만과 ECDSA는 이산로그 문제의 어려움에 기반하며, 두 문제 모두 쇼어 알고리즘으로 풀린다.
- KEM은 키 하나를 안전하게 전달하는 데 특화된 인터페이스이며, ML-KEM은 이 형태로 표준화되었다.
- 대칭키 암호가 안전해도 키 설정이 깨지면 통신 전체가 노출된다.
- 다음 02편에서는 양자컴퓨터가 어떻게 소인수분해를 빠르게 하는지, 그리고 그 위협이 언제 현실이 되는지를 다룬다.

---

# 확인 문제

> **문제 1.** 사용자 50명이 모든 쌍마다 서로 다른 대칭키를 하나씩 가지려면 필요한 키의 개수는?  
> ① 50개  
> ② 100개  
> ③ 1,225개  
> ④ 2,500개
{: .prompt-tip }

**정답:** **③** $\frac{n(n-1)}{2}=\frac{50\times 49}{2}=1{,}225$개이다. 공개키 방식이라면 키 쌍 50개로 충분하다(2.1절, 정리 01.1).

> **문제 2.** 출력이 256비트인 해시 함수에서 충돌을 찾는 일반 공격(생일 공격)의 비용으로 가장 적절한 것은?  
> ① $2^{64}$  
> ② $2^{128}$  
> ③ $2^{256}$  
> ④ $2^{512}$
{: .prompt-tip }

**정답:** **②** 생일 공격의 비용은 $n$비트 해시에 대해 약 $2^{n/2}$이다. 역상과 제2역상 공격의 비용이 $2^{256}$이다(3.1절, 정리 01.2).

> **문제 3.** RSA에서 $p=11$, $q=17$, $e=7$일 때 개인키 $d$는?  
> ① 23  
> ② 103  
> ③ 137  
> ④ 160
{: .prompt-tip }

**정답:** **①** $\varphi(n)=10\times 16=160$이다. $7d\equiv 1\pmod{160}$을 풀면 $160=22\cdot 7+6$, $7=1\cdot 6+1$에서 $1=7-6=7-(160-22\cdot 7)=23\cdot 7-160$이므로 $d=23$이다. 검산: $7\times 23=161=160+1$(4.1절, 정리 01.3).

> **문제 4.** 디피-헬만 키 합의에서 도청자가 관찰할 수 **없는** 값은?  
> ① 소수 $p$와 생성원 $g$  
> ② 앨리스가 보낸 $A=g^a \bmod p$  
> ③ 밥이 보낸 $B=g^b \bmod p$  
> ④ 공유 비밀 $g^{ab} \bmod p$
{: .prompt-tip }

**정답:** **④** $p, g, A, B$는 모두 공개 채널로 전달된다. 공유 비밀은 전송되지 않으며, 계산하려면 이산로그 문제를 풀어야 한다(5.1절).

> **문제 5.** 키 캡슐화 메커니즘(KEM)에 대한 설명으로 **틀린** 것은?  
> ① 송신자는 수신자의 공개키로 Encaps를 수행한다  
> ② 전달되는 비밀키 $K$는 송신자가 원하는 임의의 메시지로 정할 수 있다  
> ③ 수신자는 개인키와 암호문으로 Decaps를 수행하여 $K$를 얻는다  
> ④ 디피-헬만과 RSA도 KEM 형태로 사용할 수 있다
{: .prompt-tip }

**정답:** **②** KEM의 $K$는 Encaps 알고리즘이 무작위로 생성한다. 송신자가 메시지를 골라 암호화하는 것은 공개키 암호화이다(7.1절).

> **문제 6.** 8.2절의 출력에서 양자컴퓨터에 **취약한** 항목은?  
> ① `Negotiated TLS1.3 group: X25519MLKEM768`  
> ② `Ciphersuite: TLS_AES_256_GCM_SHA384`  
> ③ `Signature type: ecdsa_secp256r1_sha256`  
> ④ `Protocol version: TLSv1.3`
{: .prompt-tip }

**정답:** **③** ECDSA는 타원곡선 이산로그 문제에 기반하므로 쇼어 알고리즘으로 깨진다. 키 설정은 하이브리드 양자내성 방식이고, AES-256과 SHA-384는 그로버 알고리즘의 영향을 받아도 충분한 안전성을 유지한다(8.2절).

> **문제 7.** "AES-256으로 암호화했으므로 양자컴퓨터가 등장해도 오늘의 통신 내용은 안전하다"는 주장의 문제점으로 가장 적절한 것은?  
> ① AES-256은 그로버 알고리즘으로 즉시 깨진다  
> ② AES 키를 만든 키 설정이 양자컴퓨터에 취약하면 AES 키도 복원된다  
> ③ AES는 블록 암호이므로 통신에 쓸 수 없다  
> ④ AES-256의 키 길이는 양자컴퓨터에서 128비트로 줄어 즉시 해독된다
{: .prompt-tip }

**정답:** **②** 세션의 AES 키는 키 설정의 공유 비밀에서 유도된다. 키 설정이 X25519 같은 기존 방식이면, 기록해 둔 핸드셰이크로부터 미래에 공유 비밀과 AES 키를 복원할 수 있다(9.2절).

---

# 연습 문제

이 절의 각 예제는 풀이 과정 전체를 먼저 보이고, 뒤따르는 연습은 같은 방법으로 풀도록 구성한다. 예제의 풀이를 한 단계씩 따라간 뒤 연습을 스스로 풀고, 아래의 풀이와 비교한다.

## 예제

> **예제 01.1** 작은 수의 RSA에서 $p=7$, $q=11$, $e=7$이다. (1) $n$과 $\varphi(n)$을 구하라. (2) 확장 유클리드 알고리즘으로 개인키 $d$를 구하라. (3) 평문 $m=2$를 암호화하라. (4) 정리 01.4의 증명처럼 법 $p$와 법 $q$로 나누어 계산하는 방법으로 암호문을 손으로 복호화하라.
{: .prompt-info }

**풀이.**

(1) $n=pq=7\times 11=77$이고 $\varphi(n)=(p-1)(q-1)=6\times 10=60$이다. $60=2^2\cdot 3\cdot 5$이고 7은 이 소인수들과 다른 소수이므로 $\gcd(7,60)=1$이다. 따라서 정리 01.3에 의해 $d$가 존재한다.

(2) 유클리드 호제법으로 $\gcd(60,7)$을 계산한다.

$$60 = 8\cdot 7 + 4,\qquad 7 = 1\cdot 4 + 3,\qquad 4 = 1\cdot 3 + 1$$

나머지가 1이 되었으므로 각 식을 '나머지 = 앞의 수 − 몫 × 뒤의 수' 꼴로 바꾸어 거꾸로 대입한다.

$$1 = 4 - 3 = 4 - (7 - 4) = 2\cdot 4 - 7 = 2\,(60 - 8\cdot 7) - 7 = 2\cdot 60 - 17\cdot 7$$

양변을 법 60으로 보면 $-17\cdot 7\equiv 1\pmod{60}$이므로 $d\equiv -17\equiv 60-17=43\pmod{60}$이다. 검산하면 $7\times 43=301=5\times 60+1$이다.

(3) $c = 2^7 \bmod 77 = 128 \bmod 77 = 51$이다.

(4) $51^{43}\bmod 77$을 직접 계산하는 대신, 정리 01.4의 증명처럼 법 7과 법 11에서 따로 계산한다.

- **법 7.** $51 = 7\cdot 7 + 2$이므로 $51\equiv 2$이다. 페르마의 소정리에 의해 $2^6\equiv 1\pmod 7$이고 $43 = 7\cdot 6 + 1$이므로 $2^{43} = (2^6)^7\cdot 2\equiv 2\pmod 7$이다.
- **법 11.** $51 = 4\cdot 11 + 7$이므로 $51\equiv 7$이다. $7^{10}\equiv 1\pmod{11}$이고 $43 = 4\cdot 10 + 3$이므로 $7^{43}\equiv 7^3 = 343 = 31\cdot 11 + 2\equiv 2\pmod{11}$이다.
- **결합.** 복호 결과를 $m^{\prime}$이라 하면 $m^{\prime}-2$는 7과 11로 모두 나누어떨어진다. 7과 11은 서로소이므로 $77\mid m^{\prime}-2$이고, $0\le m^{\prime}<77$이므로 $m^{\prime}=2$이다. 원래의 평문이 복원되었다.

이 방법은 지수 43을 $p-1=6$과 $q-1=10$으로 나눈 나머지만큼만 거듭제곱하면 되므로 손으로도 계산할 수 있다.

> **예제 01.2** 3.3절의 `birthday.py`를 비트 수 20으로 실행하고, 그 결과를 정리 01.2 및 3.3절의 24비트 실행 결과와 비교하여 해석하라.
{: .prompt-info }

**풀이.** 3.3절과 같은 폴더(`$HOME\pqc\01`)에서 인자만 바꾸어 실행한다.

```powershell
# === Windows PowerShell ===
& $py birthday.py 20
```

실행 결과의 예는 다음과 같다. (무작위 입력을 쓰므로 횟수는 실행마다 다르다.)

```
run 1: collision after 1048 hashes
run 2: collision after 1593 hashes
run 3: collision after 2532 hashes
run 4: collision after 984 hashes
run 5: collision after 1774 hashes
average        : 1586
sqrt(pi/2*2^n) : 1283
2^n            : 1048576
```

(1) 가능한 해시값은 $N=2^{20}=1{,}048{,}576$개이다. 첫 충돌까지 필요한 횟수의 기댓값은 $\sqrt{\pi N/2}\approx 1{,}283$이다.

(2) 정리 01.2에 의하면 $k\ge\sqrt{2\ln 2\cdot N}+1\approx 1.177\times 1{,}024+1\approx 1{,}206.7$, 즉 $k\ge 1{,}207$이면 충돌 확률이 $\tfrac12$ 이상이다. 실측 다섯 번(984~2,532회)은 이 값의 앞뒤에 고르게 흩어져 있다. 횟수 자체가 확률적으로 정해지므로 다섯 번의 평균(이 예에서는 1,586)은 기댓값에서 상당히 벗어날 수 있다.

(3) 24비트의 기댓값 5,134와 비교하면 $5{,}134\div 1{,}283\approx 4.0$이다. 비트 수가 4 줄었으므로 횟수는 $2^{4/2}=4$배 줄어든 것이다. 필요한 횟수가 $2^{n}$이 아니라 $2^{n/2}$에 비례한다는 정리 01.2의 결론과 일치한다.

(4) 백만 개가 넘는 해시값 가운데 약 1,300개만 계산해도 충돌이 나왔다. 같은 원리로 SHA-256의 충돌 저항성은 $2^{256}$이 아니라 $2^{128}$ 수준으로 평가된다(3.1절).

## 기본 연습

> **연습 01.1** 작은 수의 RSA에서 $p=5$, $q=13$, $e=5$이다. 예제 01.1과 같은 순서로 $n$, $\varphi(n)$, $d$를 구하고, 평문 $m=3$을 암호화한 뒤 법 $p$와 법 $q$로 나누어 복호화하라.
{: .prompt-tip }

**풀이:**

(1) $n=5\times 13=65$, $\varphi(n)=4\times 12=48=2^4\cdot 3$이다. 5는 2와 3이 아닌 소수이므로 $\gcd(5,48)=1$이다.

(2) $48=9\cdot 5+3$, $5=1\cdot 3+2$, $3=1\cdot 2+1$이다. 거꾸로 대입하면

$$1 = 3 - 2 = 3 - (5 - 3) = 2\cdot 3 - 5 = 2\,(48 - 9\cdot 5) - 5 = 2\cdot 48 - 19\cdot 5$$

이므로 $d\equiv -19\equiv 29\pmod{48}$이다. 검산하면 $5\times 29=145=3\times 48+1$이다.

(3) $c=3^5 \bmod 65 = 243 \bmod 65 = 243-195 = 48$이다.

(4) $48^{29}\bmod 65$를 법 5와 법 13에서 계산한다.

- **법 5.** $48\equiv 3$이고 $3^4\equiv 1\pmod 5$이며 $29=7\cdot 4+1$이므로 $3^{29}\equiv 3\pmod 5$이다.
- **법 13.** $48=3\cdot 13+9$이므로 $48\equiv 9$이다. $9^{12}\equiv 1\pmod{13}$이고 $29=2\cdot 12+5$이므로 $9^{29}\equiv 9^5\pmod{13}$이다. $9^2=81=6\cdot 13+3\equiv 3$, $9^4\equiv 3^2=9$, $9^5\equiv 9\cdot 9=81\equiv 3\pmod{13}$이다.
- **결합.** $m^{\prime}\equiv 3\pmod 5$이고 $m^{\prime}\equiv 3\pmod{13}$이므로 $65\mid m^{\prime}-3$이고, $0\le m^{\prime}<65$에서 $m^{\prime}=3$이다.

> **연습 01.2** 5.1절의 디피-헬만에서 공개 파라미터는 $p=23$, $g=5$이고, 앨리스의 비밀은 $a=4$, 밥의 비밀은 $b=9$이다. (1) 두 사람이 보내는 $A$, $B$를 구하라. (2) 두 사람이 각자 계산하는 공유 비밀이 같음을 확인하라. (3) 5.2절의 도청자처럼 지수를 0부터 차례로 대입하면 몇 번째에 $a$를 찾는가?
{: .prompt-tip }

**풀이:**

(1) 거듭제곱을 제곱을 반복하여 계산한다. $5^2=25\equiv 2$, $5^4\equiv 2^2=4\pmod{23}$이므로 $A=4$이다. $5^8\equiv 4^2=16$이고 $5^9=5^8\cdot 5\equiv 16\cdot 5=80=3\cdot 23+11\equiv 11$이므로 $B=11$이다.

(2) 앨리스는 $B^a=11^4$을 계산한다. $11^2=121=5\cdot 23+6\equiv 6$, $11^4\equiv 6^2=36\equiv 13\pmod{23}$이다. 밥은 $A^b=4^9$를 계산한다. $4^2=16$, $4^4\equiv 16^2=256=11\cdot 23+3\equiv 3$, $4^8\equiv 9$, $4^9\equiv 9\cdot 4=36\equiv 13\pmod{23}$이다. 두 값이 모두 13이며, 이는 정리 01.5의 $g^{ab}=5^{36}\bmod 23$과 같다.

(3) $5^0=1$, $5^1=5$, $5^2\equiv 2$, $5^3\equiv 10$, $5^4\equiv 4$이므로 $x=4$에서 $A=4$와 일치한다. 지수 0부터 세면 다섯 번째 시도에서 $a=4$를 찾고, 곧바로 $B^4\bmod 23=13$을 계산하여 공유 비밀을 얻는다. $p$가 작으면 이처럼 이산로그 문제(정의 01.7)를 전수조사로 풀 수 있다.

> **연습 01.3** 정리 01.6의 DHKEM을 $p=23$, $g=5$로 실행한다. 수신자의 개인키는 $s=7$이고, 송신자는 일회용 비밀 $r=3$을 고른다. (1) 수신자의 공개키 $pk$와 암호문 $ct$를 구하라. (2) 송신자가 해시에 넣는 값 $pk^{\,r}\bmod 23$과 수신자가 해시에 넣는 값 $ct^{\,s}\bmod 23$을 각각 계산하여 같음을 확인하라.
{: .prompt-tip }

**풀이:**

(1) $5^2\equiv 2$, $5^4\equiv 4$이므로 $pk=5^7=5^4\cdot 5^2\cdot 5\equiv 4\cdot 2\cdot 5=40\equiv 17\pmod{23}$이다. $ct=5^3=125=5\cdot 23+10\equiv 10$이다.

(2) 송신자: $17^2=289=12\cdot 23+13\equiv 13$이고 $17^3\equiv 13\cdot 17=221=9\cdot 23+14\equiv 14\pmod{23}$이다.

수신자: $10^2=100=4\cdot 23+8\equiv 8$, $10^4\equiv 8^2=64=2\cdot 23+18\equiv 18$이고, $10^7=10^4\cdot 10^2\cdot 10\equiv 18\cdot 8\cdot 10=1440=62\cdot 23+14\equiv 14\pmod{23}$이다.

두 값이 모두 14이므로 같은 해시 함수 $H$를 적용한 $K=H(14)$도 같다. 이 값은 $g^{sr}=5^{21}\bmod 23$이며, 암호문 $ct$가 디피-헬만의 $A$, 일회용 비밀 $r$이 $a$의 역할을 한다는 정리 01.6의 증명과 일치한다.

## 실습 연습

> **연습 01.4** 4.2절의 `toy_rsa.py`를 복사하여 `toy_rsa2.py`로 저장하고, 소수를 $p = 101$, $q = 113$으로, 공개 지수를 $e = 3$으로 바꾸어 실행하라. 출력의 각 줄을 손으로 검산하라. 이어서 $e=5$로 바꾸어 다시 실행하고, 그 결과를 정리 01.3으로 설명하라.
{: .prompt-tip }

**풀이:** `toy_rsa2.py`에서 다음 두 줄만 바꾼다(나머지는 `toy_rsa.py`와 같다).

```python
# toy_rsa2.py : change only these two lines of toy_rsa.py
p, q = 101, 113
e = 3
```

```powershell
# === Windows PowerShell ===
& $py toy_rsa2.py
```

```
n = 11413  phi = 11200  e = 3  d = 7467
e*d mod phi = 1
m = 65  c = 713  decrypted = 65
factor found: 101 113  recovered d = 7467
```

1. $n=101\times 113=11{,}413$, $\varphi(n)=100\times 112=11{,}200$이다.
2. $3\times 7{,}467=22{,}401=2\times 11{,}200+1$이므로 $d=7{,}467$이 맞다. 확장 유클리드 알고리즘으로는 $11{,}200=3{,}733\cdot 3+1$에서 $1=11{,}200-3{,}733\cdot 3$이므로 $d\equiv -3{,}733\equiv 7{,}467$이다.
3. $65^3=274{,}625=24\times 11{,}413+713$이므로 $c=713$이다.
4. 공격자의 시행 나눗셈은 2부터 차례로 나누어 101에서 멈추므로 100번 만에 인수를 찾는다. 인수를 알면 $\varphi(n)$과 $d$를 곧바로 복원한다.

$e = 5$로 바꾸어 실행하면 `d = pow(e, -1, phi)` 줄에서 다음 오류가 발생한다.

```
ValueError: base is not invertible for the given modulus
```

$\varphi(n)=11{,}200=2^6\cdot 5^2\cdot 7$은 5의 배수이므로 $\gcd(5,11{,}200)=5\ne 1$이다. 정리 01.3의 조건 $\gcd(e,\varphi(n))=1$이 성립하지 않으므로 $5d\equiv 1\pmod{11{,}200}$인 $d$가 존재하지 않는다. 실제로 $5d$는 항상 5의 배수이고 $11{,}200$의 배수에 1을 더한 수는 5로 나누면 나머지가 1이므로 두 값은 같아질 수 없다. 같은 이유로 $e=7$도 쓸 수 없으며, RSA의 키 생성에서 $\gcd(e,\varphi(n))=1$을 확인하는 단계(4.1절)가 반드시 필요하다.

> **연습 01.5** 7.2절의 명령을 응용하여 ML-KEM-512, ML-KEM-1024, RSA-3072(RSASVE)의 암호문과 공유 비밀의 크기를 측정하라. 실행하기 전에 각 크기를 예측하고, 그 근거를 쓰라.
{: .prompt-tip }

**풀이:** `~/pqc01`에서 다음을 실행한다.

```bash
# === Ubuntu 26.04 ===
cd ~/pqc01
for alg in ML-KEM-512 ML-KEM-1024; do
  openssl genpkey -algorithm $alg -out $alg.key
  openssl pkey -in $alg.key -pubout -out $alg.pub
  openssl pkeyutl -encap -inkey $alg.pub -pubin -out $alg.ct -secret $alg.ss1
  openssl pkeyutl -decap -inkey $alg.key -in $alg.ct -secret $alg.ss2
  wc -c $alg.ct $alg.ss1; cmp $alg.ss1 $alg.ss2 && echo "SAME"
done
openssl genpkey -quiet -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out rsa3072.key
openssl pkey -in rsa3072.key -pubout -out rsa3072.pub
openssl pkeyutl -encap -inkey rsa3072.pub -pubin -kemop RSASVE -out r3.ct -secret r3.ss1
openssl pkeyutl -decap -inkey rsa3072.key -kemop RSASVE -in r3.ct -secret r3.ss2
wc -c r3.ct r3.ss1; cmp r3.ss1 r3.ss2 && echo "SAME"
```

1. **ML-KEM-512**: 암호문 768바이트, 공유 비밀 32바이트, 그리고 `SAME`이 출력된다. 암호문의 크기는 FIPS 203에 고정된 값이다.
2. **ML-KEM-1024**: 암호문 1,568바이트, 공유 비밀 32바이트, 그리고 `SAME`이 출력된다. ML-KEM은 파라미터 세트가 바뀌어도 공유 비밀이 항상 32바이트이다.
3. **RSA-3072(RSASVE)**: 암호문 384바이트, 공유 비밀 384바이트, 그리고 `SAME`이 출력된다. RSA의 암호문은 항상 $n$과 같은 크기이므로(4.3절) 3,072비트 ÷ 8 = 384바이트이고, RSASVE는 $n$보다 작은 무작위 정수 $z$를 그대로 공유 비밀로 쓰므로(따름정리 01.7) 공유 비밀도 같은 크기이다. 7.2절의 RSA-2048 결과(256바이트)와 같은 원리이다.
4. 세 경우 모두 같은 `-encap`·`-decap` 명령으로 동작한다. 알고리즘 이름이나 키 파일만 바꾸면 되는 이 구조가 7.2절에서 말한 암호 민첩성의 출발점이다. 또 ML-KEM-1024의 암호문(1,568바이트)은 ML-KEM-768(1,088바이트)보다 480바이트 크므로, 안전성 여유를 높이는 대가로 전송량이 늘어난다는 점도 확인할 수 있다.

## 응용 연습

> **연습 01.6** 어느 기관이 사용하는 암호를 조사하였더니 다음과 같았다.  
> (가) 원격 근무용 VPN: 타원곡선 디피-헬만(P-256)으로 키를 설정하고 AES-256으로 데이터를 암호화  
> (나) 백업 파일: 담당자가 직접 관리하는 대칭키로 AES-128-GCM 암호화  
> (다) 소프트웨어 업데이트: RSA-2048 서명  
> (라) 사용자 비밀번호 저장: SHA-256 기반의 키 유도 함수  
> (마) 대외 웹 서비스: TLS 1.3, 키 설정은 `X25519MLKEM768`, 서버 인증서는 ECDSA P-256  
> 그림 01-12와 9절의 내용을 이용하여 각 항목의 구성 요소를 '붕괴'와 '약화(유지)'로 분류하고, 전환의 우선순위를 근거와 함께 제시하라.
{: .prompt-tip }

**풀이 방향:**

- **분류.** (가)의 ECDH 키 설정은 이산로그 문제에 기반하므로 붕괴하고, AES-256은 약화되지만 유지한다. (나)는 공개키 기술이 없으므로 약화(유지)이며, AES-128을 그대로 쓸지 AES-256으로 높일지는 기관이 따르는 기준에 달린 관점의 문제이다(9.1절). (다)의 RSA 서명은 소인수분해에 기반하므로 붕괴한다. (라)는 해시 함수이므로 약화(유지)이다. (마)의 키 설정은 이미 하이브리드 양자내성 방식이지만, ECDSA 서명은 붕괴한다(8.2절).
- **1순위: (가)의 키 설정.** 오늘 기록된 VPN 통신은 미래에 키 설정이 깨지면 AES-256 키까지 드러난다(9.2절, 그림 01-13). 데이터 보호가 AES-256이라는 사실만으로는 안전하지 않다.
- **2순위: (다)와 (마)의 서명.** 서명은 양자컴퓨터가 등장한 이후의 위조가 위협이므로 키 설정보다 기한이 늦다(8.2절). 다만 업데이트 서명은 위조되면 악성 코드가 정상 업데이트로 배포될 수 있으므로 서명 가운데에서도 앞에 둔다.
- **유지: (나)와 (라).** 알고리즘 교체가 아니라 충분한 키 길이와 출력 길이를 쓰는지 점검하는 대상이다.
- **결론.** 모범 답안은 "전환의 대상은 공개키 기술이며, 그중 키 설정이 가장 시급하다"는 판단과, 같은 시스템 안에서도 구성 요소마다 판정이 다르다는 점((가)와 (마))을 담아야 한다.

---

# 심화 문제

> **문제 1.** 출력이 32비트와 40비트인 해시 함수 각각에 대하여, 정리 01.2를 이용해 충돌 확률이 $\tfrac12$ 이상이 되도록 보장하는 최소 입력 개수 $k$와 첫 충돌까지의 기댓값 근사 $\sqrt{\pi N/2}$를 구하라. 두 결과의 비를 계산하고, 이를 근거로 "해시의 출력 길이를 두 배로 늘리면 충돌 공격의 비용은 제곱이 된다"는 주장을 설명하라.
{: .prompt-tip }

**풀이 방향:** $n=32$이면 $N=2^{32}$, $\sqrt{2\ln 2\cdot N}+1\approx 1.17741\times 65{,}536+1\approx 77{,}163.7$이므로 $k\ge 77{,}164$이고, $\sqrt{\pi N/2}\approx 1.25331\times 65{,}536\approx 82{,}137$이다(3.3절의 "약 8만 번 안팎"과 일치). $n=40$이면 $\sqrt N=2^{20}=1{,}048{,}576$이므로 $k\ge 1{,}234{,}605$이고, 기댓값은 약 1,314,195이다. 두 값의 비는 모두 $2^{(40-32)/2}=16$이다. 일반적으로 비용은 $2^{n/2}$에 비례하므로 출력 길이를 $n$에서 $2n$으로 늘리면 비용은 $2^{n/2}$에서 $2^{n}=(2^{n/2})^2$으로 제곱이 된다. 128비트 충돌 저항성을 얻으려면 256비트 출력이 필요한 이유이다.

> **문제 2.** 6.1절의 hash-then-sign 방식의 서명에서, 서로 다른 두 메시지 $M$, $M^{\prime}$에 대해 $H(M)=H(M^{\prime})$이라 하자. (1) $M$에 대한 올바른 서명 $\sigma$가 $M^{\prime}$에 대해서도 검증을 통과함을 보여라. (2) 공격자가 이 성질을 이용하여 정의 01.8의 위조 불가능성을 깨는 시나리오를 구성하라. (3) 출력이 256비트인 해시를 쓸 때 이 공격의 일반적인 비용을 쓰라.
{: .prompt-tip }

**풀이 방향:** (1) 서명은 메시지가 아니라 해시값에 대해 만들어지고 검증도 해시값으로 이루어지므로, $\mathsf{Verify}(pk,M^{\prime},\sigma)$가 계산하는 값은 $\mathsf{Verify}(pk,M,\sigma)$와 같은 $H(M^{\prime})=H(M)$에 대한 검증이 되어 결과도 같다. (2) 공격자는 무해한 계약서 $M$과 불리한 계약서 $M^{\prime}$의 충돌 쌍을 미리 만든 뒤, 서명자에게 $M$에만 서명을 받는다. 이후 $(M^{\prime},\sigma)$를 제시하면 서명자가 서명한 적이 없는 메시지 $M^{\prime}$에 대해 검증을 통과하는 서명이 생기므로 위조 불가능성이 깨진다. (3) 충돌을 찾는 일반 공격은 생일 공격이므로 약 $2^{128}$번의 해시 계산이 필요하다(정리 01.2). 서명 알고리즘이 안전해도 해시의 충돌 저항성이 약하면 서명 전체가 약해지므로, 서명의 안전성은 두 요소 모두에 의존한다.

---

# 핵심 용어

| 용어 | 영문 | 뜻 |
|---|---|---|
| 기밀성 | confidentiality | 허가받지 않은 자가 정보의 내용을 알 수 없는 성질(정의 01.1) |
| 무결성 | integrity | 정보가 변경되지 않았음을 확인할 수 있는 성질(정의 01.1) |
| 신원확인 | authentication | 상대가 주장하는 바로 그 주체임을 확인할 수 있는 성질(정의 01.1) |
| 부인방지 | non-repudiation | 보낸 사실을 나중에 부인할 수 없는 성질(정의 01.1) |
| 대칭키 암호 | symmetric-key cipher | 암호화와 복호화에 같은 비밀 키를 쓰는 암호(정의 01.2) |
| 키 분배 문제 | key distribution problem | 대칭키를 미리 안전하게 나누어 가져야 하는 문제(정리 01.1) |
| 인증 암호 | authenticated encryption with associated data, AEAD | 암호화와 무결성 확인을 함께 제공하는 대칭키 암호 방식(예: AES-GCM) |
| 암호학적 해시 함수 | cryptographic hash function | 역상·제2역상·충돌 저항성을 갖는 해시 함수(정의 01.3) |
| 메시지 인증 코드 | message authentication code, MAC | 비밀 키로 계산하여 무결성과 신원확인을 제공하는 짧은 태그, 대표 예는 HMAC(정의 01.4) |
| 생일 공격 | birthday attack | 약 $2^{n/2}$번의 계산으로 $n$비트 해시의 충돌을 찾는 일반 공격(정리 01.2) |
| 공개키 암호 | public-key cryptography | 공개키와 개인키의 쌍을 쓰는 암호 방식(정의 01.5) |
| 트랩도어 일방향 함수 | trapdoor one-way function | 트랩도어를 아는 사람만 역을 쉽게 구하는 일방향 함수(정의 01.6) |
| 이산로그 문제 | discrete logarithm problem | $g^a \bmod p$에서 $a$를 구하는 문제(정의 01.7) |
| 디피-헬만 키 합의 | Diffie-Hellman key agreement | 공개된 값의 교환만으로 같은 비밀을 만드는 방법(정리 01.5) |
| 전자서명 | digital signature | 개인키로 서명하고 공개키로 검증하는 기법(정의 01.8) |
| 키 캡슐화 메커니즘 | key encapsulation mechanism, KEM | 공개키로 무작위 공유 비밀을 캡슐화하여 전달하는 기법(정의 01.9) |
| 암호 민첩성 | crypto-agility | 시스템을 크게 바꾸지 않고 암호 알고리즘을 교체할 수 있는 성질 |

# 참고문헌

1. NIST, *FIPS 197: Advanced Encryption Standard (AES)*, 2001 (2023 개정).
2. NIST, *FIPS 180-4: Secure Hash Standard (SHS)*, 2015.
3. W. Diffie, M. E. Hellman, "New Directions in Cryptography," *IEEE Transactions on Information Theory*, 22(6), 1976.
4. R. L. Rivest, A. Shamir, L. Adleman, "A Method for Obtaining Digital Signatures and Public-Key Cryptosystems," *Communications of the ACM*, 21(2), 1978.
5. NIST, *FIPS 186-5: Digital Signature Standard (DSS)*, 2023.
6. NIST, *SP 800-56B Rev. 2: Recommendation for Pair-Wise Key-Establishment Using Integer Factorization Cryptography*, 2019.
7. R. Barnes, K. Bhargavan, B. Lipp, C. Wood, *RFC 9180: Hybrid Public Key Encryption*, IRTF, 2022.
8. NIST, *FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard*, 2024.
9. NIST, *SP 800-227: Recommendations for Key-Encapsulation Mechanisms*, 2025.
10. E. Rescorla, *RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3*, IETF, 2018.
11. P. W. Shor, "Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer," *SIAM Journal on Computing*, 26(5), 1997.
12. L. K. Grover, "A Fast Quantum Mechanical Algorithm for Database Search," *Proceedings of the 28th Annual ACM Symposium on Theory of Computing*, 1996.
13. 과학기술정보통신부·한국인터넷진흥원, 「민간 양자내성암호 전환 가이드」(초안), 2026.
14. H. Krawczyk, M. Bellare, R. Canetti, *RFC 2104: HMAC: Keyed-Hashing for Message Authentication*, IETF, 1997. / NIST, *FIPS 198-1: The Keyed-Hash Message Authentication Code (HMAC)*, 2008.
15. The White House, *Executive Order 14412: Securing the Nation Against Advanced Cryptographic Attacks*, 2026.
16. NSA, *Commercial National Security Algorithm Suite 2.0 (CNSA 2.0)*, 2022.
