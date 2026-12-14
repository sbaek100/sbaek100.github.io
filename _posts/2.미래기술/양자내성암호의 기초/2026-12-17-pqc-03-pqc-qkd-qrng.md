---
title: "[양자내성암호의 기초] 03. 양자 보안 기술 지도 — PQC·QKD·QRNG의 원리와 차이"
date: 2026-12-17 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - 양자키분배
  - QKD
  - BB84
  - 양자난수발생기
  - QRNG
  - 난수
math: true
mermaid: false
---

> "양자 보안"이라는 말 아래에는 성격이 전혀 다른 세 가지 기술이 섞여 있다. 양자컴퓨터의 공격을 **견디도록** 설계한 수학 알고리즘(PQC), 양자역학을 **이용하여** 키를 나누는 장비(QKD), 양자 현상으로 **난수를 만드는** 부품(QRNG)이다. 이 편에서는 BB84 프로토콜을 직접 시뮬레이션하여 QKD가 도청을 알아채는 원리를 확인하고, 치우친 물리 난수를 고르게 만드는 과정을 실습한다. 마지막으로 같은 목표를 ML-KEM으로 달성해 보고 세 기술의 역할을 비교한다.
{: .prompt-info }

## 학습 목표

이 편을 마치면 다음을 할 수 있다.

1. PQC, QKD, QRNG의 정의를 구별하고, 각 기술이 양자와 맺는 관계(대응과 이용)를 설명할 수 있다.
2. 복제 불가 정리를 증명하고, BB84 프로토콜의 절차(전송, 기저 비교, 오류율 추정, 후처리)를 설명할 수 있다.
3. 가로채기-재전송 공격이 남기는 오류율과 그 탐지 확률을 유도하고, 시뮬레이션으로 확인할 수 있다.
4. 거리 한계, 신뢰 노드, 인증 의존 등 QKD의 현실적 제약과 주요국 보안기관의 입장을 설명할 수 있다.
5. 난수 발생기의 종류를 구별하고, 섀넌 엔트로피와 최소 엔트로피를 계산하며, 폰 노이만 추출기로 치우친 난수를 보정할 수 있다.
6. ML-KEM으로 공유 비밀을 만들어 보고, 세 기술의 역할을 비교할 수 있다.

---

## 0. 실습 환경

**표 03-1.** 실습 환경

| 장비 | 주소 | 이 편에서 하는 일 |
|---|---|---|
| Windows 호스트 | — | Python으로 BB84 시뮬레이션, 물리 난수의 치우침 보정, ML-KEM 키 설정 |
| Ubuntu 26.04 LTS | `192.168.0.31` | OpenSSL과 `/dev/urandom`으로 난수를 만들고 압축 시험으로 성질 확인 |

Python 실습 파일은 메모장 등으로 만들어 코드를 붙여 넣은 뒤 `$HOME\pqc\03` 폴더에 저장한다(예: `bb84.py`). 새 PowerShell 창을 열었다면 아래의 `$py`를 다시 지정한다. ML-KEM 실습에는 00편에서 설치한 `cryptography` 패키지를 사용한다.

```powershell
# === Windows PowerShell ===
$py = "$HOME\pqc-venv\Scripts\python.exe"
mkdir $HOME\pqc\03 -Force; cd $HOME\pqc\03
```

---

# 1. '양자'가 붙은 세 가지 보안 기술

## 1.1 [이론] 대응하는 기술과 이용하는 기술

세 기술은 이름에 모두 '양자'가 들어가지만, 양자와 맺는 관계가 다르다. 먼저 세 기술을 정의한다.

> **정의 03.1 (양자내성암호)** **양자내성암호**(post-quantum cryptography, PQC)는 양자컴퓨터로도 효율적으로 풀 수 없다고 여겨지는 수학 문제에 안전성의 근거를 둔 공개키 암호 알고리즘(키 설정과 전자서명)으로, 기존의 컴퓨터와 통신망에서 실행된다.

> **정의 03.2 (양자키분배)** **양자키분배**(quantum key distribution, QKD)는 빛의 알갱이인 **광자**(photon) 등에 실은 양자 상태를 보내고 측정한 결과를, 인증된 고전 채널에서의 후처리와 결합하여 떨어진 두 당사자가 공통의 비밀 비트열(대칭키)을 갖게 하는 기술이다.

> **정의 03.3 (양자난수발생기)** **양자난수발생기**(quantum random number generator, QRNG)는 양자역학적 측정 결과의 본질적인 무작위성을 엔트로피의 원천으로 쓰는 난수 발생기이다.

PQC는 양자역학을 전혀 사용하지 않고 지금의 컴퓨터에서 소프트웨어로 실행되며, 양자컴퓨터라는 위협에 **대응**하는 기술이다. QKD와 QRNG는 양자역학을 **이용**하는 기술이다. QKD는 광자를 주고받는 전용 **장비**가 필요하고, QRNG는 난수를 만드는 **부품**으로서 키를 나누는 기술은 아니다.

비유하자면 PQC는 "더 튼튼한 자물쇠", QKD는 "열어 보면 흔적이 남는 특수 봉투로 열쇠를 전달하는 배송 체계", QRNG는 "아무도 예측할 수 없는 열쇠 깎는 기계"에 해당한다(그림 03-1).

![양자가 붙은 세 가지 보안 기술: PQC는 새로운 수학 문제에 기반한 공개키 알고리즘으로 기존 컴퓨터에서 쓰이며 키 설정과 전자서명을 해결한다. QKD는 광자의 양자 상태로 대칭키를 나누는 장비로 전용 광섬유가 필요하다. QRNG는 양자 현상을 난수의 원천으로 쓰는 부품이다](/assets/img/posts/2026-12-17-pqc-03-three-tech-map.svg){: width="860" height="380" }
_그림 03-1. '양자'가 붙은 세 가지 보안 기술_

## 1.2 [이론] 용어 정리

이 분야의 문서에서는 비슷한 용어가 섞여 쓰이므로, 이 과정에서는 표 03-2와 같이 구분한다.

**표 03-2.** '양자'가 붙은 보안 용어의 구분

| 용어 | 뜻 | 이 과정의 표기 |
|---|---|---|
| Post-Quantum Cryptography | 양자컴퓨터 이후에도 안전한 암호 알고리즘 | 양자내성암호(PQC) |
| Quantum-resistant, Quantum-safe | 양자컴퓨터의 공격을 견딘다는 성질. PQC뿐 아니라 충분히 긴 대칭키도 포함하는 넓은 표현 | 양자 내성, 양자 안전 |
| Quantum Cryptography | 양자역학을 이용하는 암호 기술. 주로 QKD를 가리킨다 | 양자암호(QKD) |
| Quantum Key Distribution | 양자 상태로 대칭키를 공유하는 기술 | 양자키분배(QKD) |
| Quantum Random Number Generator | 양자 현상으로 난수를 만드는 장치 | 양자난수발생기(QRNG) |

한국의 정책 문서와 언론에서는 QKD를 흔히 "양자암호통신"이라고 부른다. "양자암호"와 "양자내성암호"는 이름이 비슷하지만 서로 다른 기술이라는 점에 주의한다.

---

# 2. 양자키분배(QKD)의 원리

## 2.1 [이론] 측정이 상태를 바꾸고, 복제는 불가능하다

QKD는 양자역학의 두 가지 성질에 기대고 있다.

1. **측정은 상태를 바꾼다.** 02편에서 본 것처럼, 큐비트를 측정하면 중첩 상태가 측정 결과 하나로 확정된다. 측정 방법, 즉 **기저**(basis)가 상태와 맞지 않으면 원래 정보는 사라지고 무작위 결과만 남는다.
2. **모르는 양자 상태는 복제할 수 없다.** 이를 **복제 불가 정리**(no-cloning theorem)라 한다(정리 03.1). 도청자는 광자를 복사해 두고 원본은 그대로 보내는 일을 할 수 없다.

일상의 비유로 말하면, 편지는 몰래 복사한 뒤 봉투를 다시 붙일 수 있지만 광자는 "읽는 순간 내용이 바뀌는 편지"이다. 그래서 도청자가 내용을 보려 하면 흔적이 남는다.

> **[참고] 정리 03.1 (복제 불가 정리)** 모든 상태 $\lvert\psi\rangle$에 대해 $U(\lvert\psi\rangle\otimes\lvert 0\rangle) = \lvert\psi\rangle\otimes\lvert\psi\rangle$를 만족하는 유니터리 연산 $U$는 존재하지 않는다.
>
> **기호 읽기.** $\lvert 0\rangle\otimes\lvert 0\rangle$은 큐비트 두 개를 나란히 놓은 상태이며 $\lvert 0\rangle\lvert 0\rangle$ 또는 $\lvert 00\rangle$으로 줄여 쓴다. **유니터리 연산**(unitary operation)은 양자 장치가 상태에 가하는 되돌릴 수 있는 변환이다. 양자 연산이 **선형**(linear)이라는 것은, 중첩 상태에 연산을 적용한 결과가 각 성분에 따로 적용하여 더한 것과 같다는 뜻이다.
>
> **증명.** 그러한 $U$가 있다고 가정하고, 기저 상태 $\lvert 0\rangle$과 $\lvert 1\rangle$에 적용하면
>
> $$U(\lvert 0\rangle\lvert 0\rangle)=\lvert 0\rangle\lvert 0\rangle,\qquad U(\lvert 1\rangle\lvert 0\rangle)=\lvert 1\rangle\lvert 1\rangle$$
>
> 이다. 양자역학의 연산은 **선형**이므로, 중첩 상태 $\lvert +\rangle = \frac{1}{\sqrt2}(\lvert 0\rangle + \lvert 1\rangle)$에 대해서는
>
> $$U(\lvert +\rangle\lvert 0\rangle) = \frac{1}{\sqrt2}\big(U\lvert 0\rangle\lvert 0\rangle + U\lvert 1\rangle\lvert 0\rangle\big) = \frac{1}{\sqrt2}\big(\lvert 00\rangle + \lvert 11\rangle\big)$$
>
> 가 되어야 한다. 그러나 복제가 성공했다면 결과는
>
> $$\lvert +\rangle\lvert +\rangle = \frac12\big(\lvert 00\rangle + \lvert 01\rangle + \lvert 10\rangle + \lvert 11\rangle\big)$$
>
> 이어야 한다. 두 상태는 서로 다르므로($\lvert 01\rangle$ 성분의 진폭이 0과 $\frac12$로 다르다) 모순이다. 따라서 모든 상태를 복제하는 $U$는 존재하지 않는다. $\blacksquare$
>
> 서로 직교하는 상태($\lvert 0\rangle$과 $\lvert 1\rangle$)만 복제하는 장치는 만들 수 있다(위의 두 식을 만족하는 $U$는 실제로 존재한다). 그러나 직교하지 않는 두 상태는 그 둘만이라도 복제할 수 없다. 유니터리 연산은 두 상태의 **내적**(겹치는 정도) $\langle\psi\vert\varphi\rangle$을 보존하므로, $U$가 $\lvert\psi\rangle$과 $\lvert\varphi\rangle$을 모두 복제한다면 복제 전후의 내적을 비교하여 $\langle\psi\vert\varphi\rangle = \langle\psi\vert\varphi\rangle^2$, 곧 $\langle\psi\vert\varphi\rangle$이 0 또는 1이어야 한다. $\langle 0\vert +\rangle = 1/\sqrt2$이므로 $\lvert 0\rangle$과 $\lvert +\rangle$을 모두 복제하는 장치는 없다. BB84는 바로 이런 비직교 상태를 섞어 보내므로, 도청자는 광자를 복제해 둘 수 없다. 이 정리는 1982년 우터스(W. K. Wootters)·주렉(W. H. Zurek)과 디크스(D. Dieks)가 각각 발표하였다(참고문헌 2, 3).
{: .prompt-info }

BB84는 광자의 **편광**(polarization), 즉 빛이 진동하는 방향을 큐비트로 사용하며, 두 종류의 기저를 쓴다. 직선 기저(+)에서는 수평이 0, 수직이 1이고, 대각 기저(×)에서는 45°가 0, 135°가 1이다. 수식으로는 수평 $=\lvert 0\rangle$, 수직 $=\lvert 1\rangle$, 45° $=\lvert +\rangle$, 135° $=\lvert -\rangle$로 쓴다. 같은 기저로 측정하면 보낸 비트가 그대로 나오지만, 다른 기저로 측정하면 0과 1이 반반의 확률로 무작위로 나온다(그림 03-2). 예를 들어 $\lvert +\rangle = \frac{1}{\sqrt2}(\lvert 0\rangle + \lvert 1\rangle)$을 직선 기저로 측정하면 0과 1이 각각 $\lvert 1/\sqrt2\rvert^2 = \frac12$의 확률로 나온다(02편 정의 02.1). 45° 기울어진 광자는 수평 방향과 수직 방향에 정확히 절반씩 걸쳐 있는 것이다.

![BB84의 두 기저: 직선 기저(+)는 수평이 0, 수직이 1이고, 대각 기저(×)는 45°가 0, 135°가 1이다. 보낸 기저와 측정 기저가 같으면 비트가 그대로 나오고, 다르면 0과 1이 각각 1/2 확률로 나오며 원래 상태는 사라진다](/assets/img/posts/2026-12-17-pqc-03-bases.svg){: width="860" height="330" }
_그림 03-2. BB84의 두 기저와 측정 결과_

## 2.2 [이론] BB84 프로토콜

BB84는 베넷(Charles Bennett)과 브라사르(Gilles Brassard)가 1984년에 제안한 최초의 QKD 프로토콜이다. 송신자를 앨리스, 수신자를 밥, 도청자를 이브라 하면 절차는 다음과 같다.

1. 앨리스는 광자마다 무작위 비트(0 또는 1)와 무작위 기저(+ 또는 ×)를 골라, 그에 맞는 편광의 광자를 보낸다.
2. 밥은 광자마다 무작위 기저를 골라 측정한다.
3. **기저 비교**(sifting): 두 사람은 공개 채널로 **기저만** 서로 알려 주고, 기저가 같았던 위치의 비트만 남긴다. 기저가 같을 확률은 1/2이므로 약 절반이 남는다.
4. **오류율 추정**: 남은 비트 중 일부를 공개하여 비교하고, 서로 다른 비율인 **양자 비트 오류율**(QBER, 정의 03.4)을 계산한다. 공개한 비트는 키에서 버린다.
5. QBER가 문턱값보다 크면 도청이 있었다고 보고 전체를 폐기한다.
6. 작으면 **오류 정정**(error correction)으로 서로 다른 비트를 고치고, **비밀성 증폭**(privacy amplification)으로 이브가 알았을 수 있는 부분 정보를 제거하여 최종 키를 만든다. 비밀성 증폭은 공유한 비트열을 해시 함수(범용 해시 함수 등)로 더 짧게 압축하는 단계로, 이브가 일부 비트를 알고 있더라도 최종 키에 대해서는 거의 아무것도 모르게 만든다.

> **정의 03.4 (양자 비트 오류율)** **양자 비트 오류율**(quantum bit error rate, QBER)은 기저 비교를 통과한 비트 가운데 앨리스와 밥의 값이 서로 다른 비트의 비율이다. 실제로는 그 가운데 일부를 공개 비교한 표본으로 추정한다.

전체 절차는 그림 03-3과 같다.

![BB84 절차: 앨리스와 밥은 양자 채널(광섬유)과 고전 채널(인터넷)을 함께 사용한다. ① 앨리스가 무작위 비트와 기저로 광자 전송, ② 밥이 무작위 기저로 측정, ③ 기저 비교, ④ 오류율 추정, ⑤ 문턱값 초과 시 폐기, ⑥ 오류 정정과 비밀성 증폭으로 최종 키](/assets/img/posts/2026-12-17-pqc-03-bb84-flow.svg){: width="860" height="420" }
_그림 03-3. BB84 프로토콜의 절차_

핵심은 비트 값은 한 번도 공개되지 않고 **기저만** 공개된다는 점이다. 이브가 공개 채널을 엿들어 "3번 광자는 대각 기저였다"는 사실을 알아도, 그때는 이미 광자가 밥에게 도착한 뒤이므로 소용이 없다.

## 2.3 [체험] BB84 시뮬레이션: 도청자가 없을 때 (Windows)

광자 한 개를 큐비트 하나로 보고, 2.1절의 측정 규칙(같은 기저면 그대로, 다른 기저면 무작위)만으로 BB84를 시뮬레이션한다. 실행 인자는 광자 수, 이브가 가로채는 비율, 채널 잡음, 난수 시드이다. 시드를 고정하면 매번 같은 결과가 나온다.

```python
# bb84.py : simulate the BB84 quantum key distribution protocol
# usage: python bb84.py PHOTONS EVE_FRACTION NOISE SEED
#   EVE_FRACTION: share of photons Eve intercepts (0.0 - 1.0)
#   NOISE: probability that the channel flips a bit by itself
import random, sys

n     = int(sys.argv[1])   if len(sys.argv) > 1 else 2000
eve_f = float(sys.argv[2]) if len(sys.argv) > 2 else 0.0
noise = float(sys.argv[3]) if len(sys.argv) > 3 else 0.0
rng   = random.Random(int(sys.argv[4]) if len(sys.argv) > 4 else 1)

def measure(bit, prep_basis, meas_basis):
    """same basis -> same bit, different basis -> 50/50 random"""
    return bit if prep_basis == meas_basis else rng.randint(0, 1)

a_bits  = [rng.randint(0, 1) for _ in range(n)]
a_bases = [rng.choice("+x") for _ in range(n)]
b_bases = [rng.choice("+x") for _ in range(n)]
rows, b_bits = [], []
for i in range(n):
    bit, basis, eve = a_bits[i], a_bases[i], "-"
    if rng.random() < eve_f:                      # intercept-resend attack
        eve = rng.choice("+x")
        bit, basis = measure(bit, basis, eve), eve   # Eve resends in her basis
    r = measure(bit, basis, b_bases[i])
    if rng.random() < noise:                      # channel noise
        r ^= 1
    b_bits.append(r)
    rows.append((a_bits[i], a_bases[i], eve, b_bases[i], r))

# sifting: keep only positions where the bases match (announced publicly)
keep = [i for i in range(n) if a_bases[i] == b_bases[i]]
errors = sum(a_bits[i] != b_bits[i] for i in keep)
# Alice and Bob reveal half of the sifted bits to estimate the error rate
sample = keep[::2]
s_err = sum(a_bits[i] != b_bits[i] for i in sample)

print("first 10 photons: A_bit A_basis Eve_basis B_basis B_bit -> keep?")
for i in range(10):
    ab, aba, ev, bba, bb = rows[i]
    print(f"  #{i:<2d}  {ab}  {aba}  {ev}  {bba}  {bb}  -> {'keep' if aba == bba else 'drop'}")
print(f"photons sent      : {n}")
print(f"sifted key length : {len(keep)} ({len(keep)/n:.1%})")
print(f"sample checked    : {len(sample)} bits, errors {s_err}")
print(f"estimated QBER    : {s_err/len(sample):.1%}")
print(f"verdict           : {'ABORT (eavesdropper suspected)' if s_err/len(sample) > 0.11 else 'OK -> error correction, privacy amplification'}")
```

먼저 이브가 없는 경우(가로채는 비율 0)를 실행한다.

```powershell
# === Windows PowerShell ===
& $py bb84.py 2000 0 0 1
```

```
first 10 photons: A_bit A_basis Eve_basis B_basis B_bit -> keep?
  #0   0  +  -  +  0  -> keep
  #1   0  +  -  +  0  -> keep
  #2   1  x  -  x  1  -> keep
  #3   0  +  -  x  0  -> drop
  #4   1  +  -  x  1  -> drop
  #5   1  +  -  x  1  -> drop
  #6   1  x  -  x  1  -> keep
  #7   1  +  -  x  1  -> drop
  #8   0  x  -  x  0  -> keep
  #9   0  +  -  x  0  -> drop
photons sent      : 2000
sifted key length : 989 (49.5%)
sample checked    : 495 bits, errors 0
estimated QBER    : 0.0%
verdict           : OK -> error correction, privacy amplification
```

처음 10개 광자를 그림으로 정리하면 그림 03-4와 같다. 기저가 같은 5개 위치에서는 밥의 측정값이 앨리스의 비트와 정확히 같다. 기저가 다른 위치(#3, #4, #5, #7, #9)의 밥 측정값은 무작위 결과이므로, 이 시드에서는 우연히 같게 나왔지만 키로 쓸 수 없다.

![bb84.py 실행 결과의 처음 10개 광자: 앨리스와 밥의 기저가 같은 #0, #1, #2, #6, #8은 남기고 나머지는 버린다. 남긴 위치의 비트 0, 0, 1, 1, 0이 두 사람의 공통 비트가 된다](/assets/img/posts/2026-12-17-pqc-03-bb84-example.svg){: width="860" height="330" }
_그림 03-4. BB84 시뮬레이션의 처음 10개 광자(도청 없음)_

광자 2,000개 중 989개(49.5%)가 기저 비교를 통과하였고, 그중 절반인 495비트를 공개하여 비교한 결과 오류가 없었다. 남은 494비트가 키의 재료가 된다.

## 2.4 [이론] 도청은 오류율로 드러난다

이브가 쓸 수 있는 가장 단순한 공격은 **가로채기-재전송**(intercept-resend)이다. 이브는 광자를 가로채 자기가 고른 기저로 측정하고, 측정 결과에 맞는 광자를 새로 만들어 밥에게 보낸다. 이브는 앨리스의 기저를 모르므로 절반의 확률로 틀린 기저를 고르게 되고, 그때마다 광자의 상태를 망가뜨린다(그림 03-5).

![가로채기-재전송 공격의 확률 나무: 기저 비교를 통과한 비트에서 이브가 같은 기저를 고를 확률 1/2이면 오류가 없고, 다른 기저를 고를 확률 1/2이면 밥의 결과가 1/2 확률로 틀린다. 따라서 오류 확률은 1/4 = 25%이다](/assets/img/posts/2026-12-17-pqc-03-eve-tree.svg){: width="860" height="380" }
_그림 03-5. 가로채기-재전송 공격의 오류 확률 나무(정리 03.2)_

> **[참고] 정리 03.2 (가로채기-재전송 공격의 오류율과 탐지 확률)** 채널 잡음이 없고, 이브가 각 광자를 확률 $f$로 가로채어 무작위로 고른 기저로 측정한 뒤 그 결과대로 재전송한다고 하자. 그러면 기저 비교를 통과한 비트의 오류율은 $\mathrm{QBER} = f/4$이다. 특히 $f=1$일 때 공개 비교한 $m$비트가 모두 일치할 확률은 $(3/4)^m$이다.
>
> **증명.** **(1) 오류율.** 기저 비교를 통과한 비트, 즉 앨리스와 밥의 기저가 같은 비트만 생각한다. 먼저 이브가 모든 광자를 가로채는 경우($f=1$)를 본다.
>
> - 이브가 앨리스와 **같은** 기저를 고를 확률은 $\frac12$이다. 이때 이브는 정확한 비트를 얻고 같은 상태의 광자를 보내므로, 밥의 결과는 앨리스와 같다. 오류 확률은 0이다.
> - 이브가 **다른** 기저를 고를 확률은 $\frac12$이다. 이때 이브의 측정 결과는 무작위이고, 이브가 보낸 광자는 이브의 기저로 준비된 상태이다. 밥은 앨리스의 기저로 측정하므로 이브의 기저와 다르고, 결과는 0과 1이 각각 $\frac12$이다. 따라서 오류 확률은 $\frac12$이다.
>
> 경우를 나누어 (그 경우의 확률)×(그 경우의 오류 확률)을 모두 더하면(**전확률 공식**, law of total probability)
>
> $$P(\text{오류}) = \frac12\cdot 0 + \frac12\cdot\frac12 = \frac14 = 25\%$$
>
> 이다. 이브가 각 광자를 확률 $f$로만 가로챈다면, 가로챈 광자의 오류 확률은 $\frac14$이고 나머지는 오류가 없으므로 전확률 공식에 의해 $\mathrm{QBER} = f\cdot\frac14 + (1-f)\cdot 0 = \frac{f}{4}$이다.
>
> **(2) 탐지 확률.** 이브가 모든 광자를 가로챌 때, 공개 비교한 비트 하나가 일치할 확률은 $\frac34$이다. 각 비트의 결과는 서로 독립이므로, $m$개를 비교하여 모두 일치할(이브가 들키지 않을) 확률은 $\left(\frac34\right)^m$이고, 탐지 확률은
>
> $$P(\text{탐지}) = 1 - \left(\frac34\right)^m$$
>
> 이다. 잡음이 없는 채널에서는 오류가 하나라도 나오면 도청으로 판정할 수 있으므로, 이것이 곧 탐지 확률이다. $m=20$이면 약 $99.7\%$, $m=72$이면 $1-10^{-9}$ 수준이다. $\blacksquare$
{: .prompt-info }

실제 광섬유에도 잡음이 있어 도청이 없어도 QBER가 0이 되지는 않는다. 그래서 프로토콜은 QBER가 일정한 **문턱값**보다 작을 때만 키를 만든다. 단일 광자를 쓰는 BB84에서 일방향(한쪽에서 다른 쪽으로만 정정 정보를 보내는) 오류 정정과 비밀성 증폭을 쓰는 표준 방식으로는, QBER가 약 11% 이하일 때 안전한 키를 뽑아낼 수 있음이 쇼어(Peter Shor)와 프레스킬(John Preskill)의 2000년 증명으로 알려져 있다(참고문헌 4). 이 증명에 따르면 QBER가 $e$일 때 기저 비교를 통과한 비트 하나당 얻을 수 있는 비밀키는 $1-2H(e)$비트이며($H$는 정의 03.7의 섀넌 엔트로피), 이 값이 0이 되는 $e\approx 11.0\%$가 문턱값이다. 양방향 후처리를 쓰면 이보다 높은 오류율도 견딜 수 있지만, 이 과정에서는 약 11%를 기준으로 삼는다.

## 2.5 [체험] 도청자가 있을 때와 잡음이 있을 때 (Windows)

같은 시드로 이브가 모든 광자를 가로채게 한다(가로채는 비율 1).

```powershell
# === Windows PowerShell ===
& $py bb84.py 2000 1 0 1
```

```
first 10 photons: A_bit A_basis Eve_basis B_basis B_bit -> keep?
  #0   0  +  +  +  0  -> keep
  #1   0  +  x  +  0  -> keep
  #2   1  x  +  x  1  -> keep
  #3   0  +  x  x  1  -> drop
  #4   1  +  +  x  0  -> drop
  #5   1  +  +  x  1  -> drop
  #6   1  x  +  x  1  -> keep
  #7   1  +  +  x  0  -> drop
  #8   0  x  +  x  0  -> keep
  #9   0  +  x  x  1  -> drop
photons sent      : 2000
sifted key length : 989 (49.5%)
sample checked    : 495 bits, errors 133
estimated QBER    : 26.9%
verdict           : ABORT (eavesdropper suspected)
```

QBER가 26.9%로 정리 03.2의 이론값 25%에 가깝게 나타나고, 프로토콜은 키를 폐기한다. #1, #2, #6, #8에서는 이브가 틀린 기저를 골랐지만, 밥의 결과가 우연히 앨리스와 같아서 오류가 드러나지 않았다. 이브가 틀린 기저를 고르는 비율은 50%이지만 그중 절반은 이처럼 우연히 맞는 결과가 나오므로, 오류율은 25%가 된다.

다음으로 이브 없이 채널 잡음만 3% 넣는다. 출력의 마지막 세 줄만 본다.

```powershell
# === Windows PowerShell ===
& $py bb84.py 2000 0 0.03 1 | Select-Object -Last 3
```

```
sample checked    : 495 bits, errors 17
estimated QBER    : 3.4%
verdict           : OK -> error correction, privacy amplification
```

잡음으로 생긴 3.4%의 오류는 문턱값 아래이므로 오류 정정으로 고친 뒤 키를 만든다. 프로토콜은 오류의 원인이 잡음인지 도청인지 구분하지 않고, **모든 오류를 도청으로 간주**하여 그만큼 비밀성 증폭으로 키를 더 줄인다.

마지막으로 이브가 가로채는 비율을 0%에서 100%까지 바꾸며 QBER를 측정하는 스크립트를 실행한다. 이 스크립트는 `bb84.py`를 불러 쓰므로, 두 파일을 같은 폴더(`$HOME\pqc\03`)에 저장하고 그 폴더에서 실행한다.

```python
# qber_sweep.py : QBER as a function of the share of intercepted photons
import subprocess, sys, re
for f in [0.0, 0.2, 0.4, 0.6, 0.8, 1.0]:
    out = subprocess.run([sys.executable, "bb84.py", "20000", str(f), "0", "7"],
                         capture_output=True, text=True).stdout
    q = re.search(r"estimated QBER\s+: ([\d.]+)%", out).group(1)
    print(f"Eve intercepts {f:4.0%} -> QBER {q:>5s}%   (theory {f*25:4.1f}%)")
```

```powershell
# === Windows PowerShell ===
& $py qber_sweep.py
```

```
Eve intercepts   0% -> QBER   0.0%   (theory  0.0%)
Eve intercepts  20% -> QBER   4.9%   (theory  5.0%)
Eve intercepts  40% -> QBER   9.7%   (theory 10.0%)
Eve intercepts  60% -> QBER  14.8%   (theory 15.0%)
Eve intercepts  80% -> QBER  20.0%   (theory 20.0%)
Eve intercepts 100% -> QBER  24.1%   (theory 25.0%)
```

![도청 비율에 따른 오류율 실측 그래프: 이브가 가로챈 광자 비율이 0, 20, 40, 60, 80, 100%일 때 QBER는 0.0, 4.9, 9.7, 14.8, 20.0, 24.1%로 이론선 25%×비율과 일치한다. 폐기 문턱값 약 11%는 가로챈 비율 약 44%에 해당한다](/assets/img/posts/2026-12-17-pqc-03-qber-sweep.svg){: width="860" height="340" }
_그림 03-6. 도청 비율에 따른 QBER(실측과 이론)_

측정값이 정리 03.2의 이론식 $\mathrm{QBER}=f/4$와 거의 일치한다(그림 03-6). 이브가 광자의 40%만 가로채도 QBER가 약 10%에 이르러 문턱값에 가까워진다. 이브가 들키지 않으려면 가로채는 양을 줄여야 하고, 그만큼 얻는 정보도 줄어든다. 남은 부분 정보는 비밀성 증폭 단계에서 제거된다.

## 2.6 [이론] 원리상 안전함과 현실의 안전함

> **정의 03.5 (정보 이론적 안전성)** **정보 이론적 안전성**(information-theoretic security)은 공격자의 계산 능력과 시간에 제한이 없다고 가정하여도 성립하는 안전성이다. 이와 달리 공격자의 계산 능력이 제한되어 있고 특정 수학 문제가 어렵다는 가정 아래에서 성립하는 안전성을 **계산적 안전성**(computational security)이라 한다.

BB84의 안전성은 수학 문제의 어려움이 아니라 물리 법칙에 기대므로 정보 이론적 안전성을 주장할 수 있다. 이것이 QKD의 가장 큰 장점이다. PQC를 포함한 공개키 암호의 안전성은 계산적 안전성이다. 그러나 이 주장은 다음 전제가 모두 성립할 때만 유효하다.

- 장비가 이론 모형대로 정확히 동작한다(예: 광자를 정확히 한 개씩 보낸다).
- 고전 채널의 메시지가 **인증**되어 있다(상대가 진짜 밥이다).
- 키가 만들어지는 구간 전체가 하나의 QKD 연결이다.

3절에서 보듯이 현실에서는 이 전제들이 쉽게 깨진다.

---

# 3. QKD의 현실적 제약

## 3.1 [이론] 거리의 한계

광섬유는 빛을 조금씩 흡수한다. 손실은 **데시벨**(decibel, dB)로 나타내는데, dB는 비율을 로그로 나타낸 단위로 10 dB마다 세기가 1/10로 줄어든다. 통신용 광섬유의 손실은 파장 1550 nm에서 대략 km당 0.2 dB이며, 손실이 $D$ dB이면 도달하는 광자의 비율은 $10^{-D/10}$이다. 따라서 길이 $L$ km에서는 $10^{-0.02L}$만 도달한다. 100 km에서는 1%, 200 km에서는 0.01%, 400 km에서는 1억분의 1로 줄어든다(그림 03-7).

![광섬유 길이에 따라 수신자에게 도달하는 광자의 비율(손실 0.2 dB/km 가정): 50 km 10%, 100 km 1%, 200 km 0.01%, 400 km 10⁻⁸로 지수적으로 감소한다](/assets/img/posts/2026-12-17-pqc-03-fiber-loss.svg){: width="860" height="340" }
_그림 03-7. 광섬유 길이에 따른 광자 도달 비율(손실 0.2 dB/km)_

일반 광통신은 중간에 증폭기를 두어 약해진 신호를 키운다. 그러나 미지의 양자 상태를 그대로 증폭하는 것은 그 상태를 복제하는 일이므로, 복제 불가 정리(정리 03.1) 때문에 QKD 광자에는 쓸 수 없다. 그 결과 실험실에서는 수백 km 이상의 기록도 있지만, 실용 장비의 QKD 연결은 대략 100 km 안팎으로 제한되며, 거리가 늘수록 키를 만드는 속도가 지수적으로 떨어진다.

## 3.2 [이론] 신뢰 노드

거리를 늘리기 위해 실제 QKD 망은 다음과 같은 중계 노드를 사용한다.

> **정의 03.6 (신뢰 노드)** **신뢰 노드**(trusted node)는 QKD 망에서 이웃한 두 구간의 QKD 키를 각각 보유하고, 앞 구간의 키로 보호되어 온 비밀을 복호화한 뒤 다음 구간의 키로 다시 암호화하여 전달하는 중계 노드이다. 전달하는 비밀을 평문으로 다루므로, 노드가 정직하고 침해되지 않았다는 신뢰를 전제로 한다.

서울에서 부산까지 직접 QKD를 할 수 없으므로, 중간 노드마다 이웃과 별도로 QKD 키를 만든다. 노드는 앞 구간의 키로 암호화되어 온 비밀을 **복호화한 뒤** 다음 구간의 키로 다시 암호화하여 전달한다(그림 03-8).

![신뢰 노드 구조: 서울, 노드 1, 노드 2, 부산이 각 구간마다 서로 다른 QKD 키 K1, K2, K3를 만든다. 중간 노드는 받은 키를 복호화한 뒤 다음 키로 재암호화하므로, 노드 안에서는 전달하는 키가 평문으로 존재한다](/assets/img/posts/2026-12-17-pqc-03-trusted-node.svg){: width="860" height="330" }
_그림 03-8. 신뢰 노드로 거리를 늘리는 구조_

이 방식에서는 각 노드 안에서 전달되는 키가 평문으로 존재한다. 즉 보안은 물리 법칙이 아니라 **모든 중간 노드를 믿을 수 있느냐**에 달려 있으며, 종단 간(end-to-end) 보안이 아니다. 노드 하나가 침해되면 그 노드를 지나는 모든 키가 노출된다. 위성을 중계 노드로 쓰는 방식도 연구되고 있지만, 위성 역시 신뢰 노드 역할을 하는 경우가 많다.

## 3.3 [이론] 인증은 다른 기술에 기댄다

QKD는 "지금 통신하는 상대가 진짜 밥인가"를 스스로 확인하지 못한다. 이브가 앨리스와 밥 사이에 끼어들어 양쪽과 각각 QKD를 수행하면, 두 연결 모두 QBER가 정상 범위이므로 아무도 이상을 알아채지 못한다. 이것이 **중간자 공격**(man-in-the-middle attack)이다(그림 03-9).

![QKD에 대한 중간자 공격: 이브가 앨리스, 밥과 각각 QKD를 수행하면 두 연결 모두 QBER가 정상 범위여서 탐지되지 않는다. 해결하려면 고전 채널의 메시지를 미리 나눈 키(PSK)나 양자내성 전자서명으로 인증해야 하며, 결국 처음 연결할 때는 PQC나 사전 공유 키에 의존한다](/assets/img/posts/2026-12-17-pqc-03-qkd-auth.svg){: width="860" height="330" }
_그림 03-9. QKD에 대한 중간자 공격과 인증의 필요성_

이를 막으려면 2.2절의 고전 채널 메시지(기저 공개, 오류율 비교 등)를 **인증**해야 한다. 인증 수단은 두 사람이 미리 나눈 **사전 공유 키**(Pre-Shared Key, PSK)이거나 전자서명이다. 그런데 사전 공유 키를 쓸 수 있다면 그 키로 대칭키 암호를 바로 쓸 수도 있고, 전자서명을 쓴다면 양자 시대에는 결국 **양자내성 전자서명**(PQC)이 필요하다. QKD를 지지하는 쪽은 짧은 사전 공유 키로 인증을 시작한 뒤 훨씬 긴 키를 계속 만들어 낼 수 있다는 점(키 확장)을 장점으로 든다. 그러나 어느 경우든 QKD는 PQC를 대체하지 못하고, 처음 연결의 인증은 PQC나 사전 공유 키에 기댄다.

## 3.4 [이론] 그 밖의 문제와 각국의 입장

이 밖에도 다음 문제가 지적된다.

- **전용 장비**: 광원, 광검출기, 전용 광섬유(또는 전용 파장)가 구간마다 필요하며, 기존 인터넷 장비나 소프트웨어 갱신으로는 도입할 수 없다.
- **서비스 거부**: 도청이 감지되면 키를 폐기하므로, 공격자는 광섬유에 약간의 간섭만 주어도 통신을 멈추게 할 수 있다. "도청 탐지" 기능이 곧 **서비스 거부 공격**(Denial of Service, DoS)의 수단이 된다.
- **구현 공격**: 실제 장비는 이론 모형과 다르다. 한 번에 광자를 두 개 이상 내보내는 광원의 약점을 노린 **광자수 분할 공격**(photon-number-splitting attack, PNS)이 2000년에 제시되었고(참고문헌 5), 강한 빛으로 검출기를 마비시켜 원하는 결과를 내게 하는 **검출기 블라인딩 공격**(detector blinding attack)은 2010년 상용 QKD 장비에 대해 실험으로 시연되었다(참고문헌 7). 광자수 분할 공격은 **미끼 상태**(decoy state) 기법으로 막을 수 있지만(참고문헌 6), 장비마다 새로운 약점이 계속 보고되고 있다. 안전성 증명은 모형에 대한 것이므로 장비의 결함까지 보장하지 않는다.

이런 이유로 주요국 보안기관의 입장은 대체로 신중하다. 미국 국가안보국(NSA), 영국 국가사이버보안센터(NCSC, 2025-08 백서), 호주 신호국(ASD)은 정부·국방 시스템에 QKD를 권고하지 않는다. 프랑스 국가정보시스템보안청(ANSSI), 독일 연방정보보안청(BSI), 네덜란드 국가통신보안청(NLNCSA), 스웨덴 군(Swedish Armed Forces)은 2024년 1월 공동 입장문에서 QKD를 틈새 용도로 한정하고 PQC를 우선하라고 권고하였다(참고문헌 9, 그림 03-10).

![각국의 QKD에 대한 입장: 미국 NSA, 영국 NCSC, 호주 ASD는 권고하지 않는다. 프랑스·독일·네덜란드·스웨덴은 2024년 1월 공동 입장에서 틈새 용도로 제한하고 PQC를 우선한다. 한국(PQC와 병행), EU, 중국은 QKD망을 구축하거나 투자한다. 주요국 보안기관 가운데 PQC 대신 QKD를 권고한 곳은 없다](/assets/img/posts/2026-12-17-pqc-03-country-stance.svg){: width="860" height="380" }
_그림 03-10. QKD에 대한 각국 보안기관과 정부의 입장_

한편 QKD에 투자하는 나라도 있다. 한국은 2022년 6월 국가융합망 백본 약 800 km 구간에 양자암호통신을 적용하였고, 2023년 4월 국가정보원이 양자암호통신장비 보안기능 검증제도를 시행하였다. 정부의 기조는 PQC와 QKD를 **병행**하는 것이다. 유럽연합은 범유럽 양자통신망(EuroQCI)을 추진하고 있으며, 그 일환인 QKD 위성 EAGLE-1의 발사는 2027년 2월로 예정되어 있다. 중국은 2021년에 총 4,600 km 규모의 지상·위성 결합 QKD 망을 발표하였다(참고문헌 8). 입장은 다르지만, 앞에서 살펴본 주요국 보안기관 가운데 "PQC 대신 QKD"를 권고한 곳은 없다는 점이 중요하다. 쟁점은 PQC에 더하여 QKD를 **추가로** 쓸 것인가이다.

---

# 4. 양자난수발생기(QRNG)

## 4.1 [이론] 키는 난수에서 나온다

AES 키, ML-KEM의 무작위 값, 전자서명의 일회용 값은 모두 **난수**(random number)로 만든다. 난수가 예측 가능하면 알고리즘이 아무리 튼튼해도 소용이 없다. 실제로 난수 발생기의 결함 때문에 대량의 암호 키가 깨진 사고가 여러 번 있었다. 예를 들어 2008년에 공개된 데비안(Debian) 리눅스의 OpenSSL 결함은 2006년의 코드 수정 실수로 난수 생성에 프로세스 번호 외의 엔트로피를 거의 쓰지 않게 된 것으로, 그 기간에 데비안 계열 시스템에서 만들어진 SSH·SSL 키는 수만 가지 경우만 시도하여 찾아낼 수 있었다(참고문헌 14).

난수 발생기는 원천에 따라 세 가지로 나눈다.

- **의사난수 발생기**(Pseudo-Random Number Generator, PRNG): 짧은 **시드**(seed)를 수학 공식으로 길게 늘린다. 빠르지만 시드를 알면 전체를 재현할 수 있다.
- **물리 난수 발생기**(True Random Number Generator, TRNG): 전자 회로의 열잡음, 클록의 흔들림(지터) 같은 물리 현상을 측정한다.
- **양자 난수 발생기**(QRNG): 광자의 경로나 도착 시간처럼 양자역학적으로 무작위인 현상을 측정한다. 넓게 보면 물리 난수 발생기의 한 종류로, 고전 물리 현상 대신 양자 현상을 원천으로 쓴다는 점이 다르다.

실제 시스템은 TRNG나 QRNG에서 얻은 예측 불가능성, 즉 **엔트로피**(entropy)를 시드로 삼아 **암호용 의사난수 발생기**(Cryptographically Secure PRNG, CSPRNG)가 빠르게 난수를 만들어 내는 구조를 쓴다. 리눅스의 `/dev/urandom`, OpenSSL의 난수 생성기, Python의 `secrets` 모듈이 모두 이 구조이다(그림 03-11).

![난수 발생기의 종류: 의사난수 발생기(PRNG)는 시드를 수학 공식으로 확장하며 시드를 알면 재현된다. 물리 난수 발생기(TRNG)는 열잡음 등 고전 물리 현상을, 양자 난수 발생기(QRNG)는 광자의 경로 등 양자 현상을 측정한다. 암호용 의사난수 발생기(CSPRNG)는 TRNG·QRNG의 엔트로피를 시드로 써서 빠르게 대량 생성한다](/assets/img/posts/2026-12-17-pqc-03-rng-types.svg){: width="860" height="340" }
_그림 03-11. 난수 발생기의 종류_

QRNG의 대표적인 원리는 **빔 분할기**(beam splitter)이다. 빛을 절반은 통과시키고 절반은 반사하는 거울에 광자를 한 개씩 보내면, 각 광자가 어느 쪽 검출기에 도달할지는 원리적으로 예측할 수 없다. 한쪽을 1, 다른 쪽을 0으로 기록하면 난수가 된다(그림 03-12).

![빔 분할기를 이용한 양자 난수 발생: 광원이 광자를 한 개씩 보내면 빔 분할기에서 1/2 확률로 투과하여 검출기 A(1), 1/2 확률로 반사하여 검출기 B(0)에 도달한다. 검출기 효율 차이 등으로 치우침이 생길 수 있어 후처리가 필요하다](/assets/img/posts/2026-12-17-pqc-03-beam-splitter.svg){: width="860" height="320" }
_그림 03-12. 빔 분할기를 이용한 양자 난수 발생_

QRNG는 엔트로피의 원천을 더 확실하게 만드는 기술이다. 그러나 RSA나 ECC를 양자컴퓨터로부터 지켜 주지는 않는다. 좋은 난수로 만든 RSA 키도 쇼어 알고리즘 앞에서는 똑같이 깨진다.

## 4.2 [이론] 치우친 난수를 고르게 만들기

실제 장치는 이상적이지 않다. 예를 들어 두 검출기의 감도가 조금 다르면, 각 비트는 여전히 예측할 수 없지만 1이 0보다 자주 나오는 **치우침**(bias)이 생긴다. 치우친 원천이 비트당 담고 있는 예측 불가능성은 다음 두 양으로 잰다.

> **정의 03.7 (섀넌 엔트로피와 최소 엔트로피)** 각 비트가 서로 독립이고 확률 $p$로 1인 원천에 대하여, 비트당 **섀넌 엔트로피**(Shannon entropy)와 **최소 엔트로피**(min-entropy)는 각각
>
> $$H(p) = -p\log_2 p - (1-p)\log_2(1-p),\qquad H_{\min}(p) = -\log_2 \max(p,\ 1-p)$$
>
> 이다(단위는 비트). 최소 엔트로피는 공격자가 가장 가능성이 높은 값을 추측하여 맞힐 확률 $\max(p, 1-p)$로 정해진다.

두 값 모두 $p=\frac12$일 때 최댓값 1비트이고 치우칠수록 작아진다. $p=0.6$이면 $H(0.6)\approx 0.971$비트이지만, 최소 엔트로피는 $-\log_2 0.6\approx 0.737$비트로 더 작다. 암호 표준(NIST SP 800-90B)은 공격자에게 가장 유리한 경우를 기준으로 하는 최소 엔트로피를 쓴다.

이런 원천은 그대로 쓰지 않고 **후처리**(post-processing)를 거친다. 가장 간단한 방법은 1951년 폰 노이만(John von Neumann)이 제안한 다음 방법이다.

> **정의 03.8 (폰 노이만 추출기)** **폰 노이만 추출기**(von Neumann extractor)는 입력 비트열을 겹치지 않게 두 개씩 묶어, 쌍이 `10`이면 1, `01`이면 0을 출력하고 `00`과 `11`은 버리는 후처리 방법이다.

그림 03-13은 16비트 입력에 이 규칙을 적용한 예이다.

![폰 노이만 추출기: 16개의 치우친 비트 1101101001110110을 두 개씩 묶어 10은 1, 01은 0으로 출력하고 00과 11은 버린다. P(10)=P(01)=p(1−p)이므로 출력의 0과 1은 같은 확률을 가지며, 대가로 출력 길이가 줄어든다](/assets/img/posts/2026-12-17-pqc-03-von-neumann.svg){: width="860" height="330" }
_그림 03-13. 폰 노이만 추출기의 동작(정의 03.8)_

> **[참고] 정리 03.3 (폰 노이만 추출기의 무편향성)** 입력 비트 $b_1, b_2, \ldots$가 서로 독립이고 각각 $P(b_i=1)=p$, $P(b_i=0)=1-p$ ($0<p<1$)이면, 폰 노이만 추출기의 출력 비트들은 서로 독립이고 각각 확률 $\frac12$로 1이다. 또 입력 비트 하나당 기대 출력 길이는 $p(1-p)$비트이다. 이때 $p$의 값은 몰라도 된다.
>
> **증명.** 한 쌍 $(b_{2k-1}, b_{2k})$에 대해 독립성에 의해
>
> $$P(10) = p(1-p),\qquad P(01) = (1-p)p$$
>
> 이므로 두 확률은 같다. 출력은 쌍이 $10$ 또는 $01$일 때만 나오므로, 출력이 1일 확률은 조건부 확률($P(A\mid B)$는 $B$가 일어났다는 조건 아래 $A$의 확률)로
>
> $$P(\text{출력}=1 \mid \text{출력 있음}) = \frac{P(10)}{P(10)+P(01)} = \frac{p(1-p)}{2p(1-p)} = \frac12$$
>
> 이다. 서로 다른 쌍은 서로 다른 입력 비트로 만들어지므로, 각 쌍이 출력을 내는지와 그 값은 쌍마다 독립으로 정해진다. 따라서 출력은 치우침이 없는 독립 비트열이다. 마지막으로 한 쌍에서 출력이 나올 확률은 $P(10)+P(01) = 2p(1-p)$이고 한 쌍은 입력 비트 2개이므로, 입력 비트 하나당 기대 출력 길이는 $p(1-p)$비트이다. $\blacksquare$
>
> $p=0.6$이면 기대 출력 길이는 입력 비트당 $0.24$비트이다. 정리가 **독립성**을 가정한다는 점에 주의한다. 실제 장치의 비트가 서로 상관되어 있으면 이 방법만으로는 부족하다. 미국 표준 NIST SP 800-90B는 엔트로피 원천의 최소 엔트로피 평가와 상시 건강성 시험(health test)을 요구하고, 필요하면 해시·블록암호 기반의 조건화(conditioning) 함수로 출력을 정리하도록 규정한다.
{: .prompt-info }

## 4.3 [체험] 치우친 물리 난수의 보정 (Windows)

검출기 1이 조금 더 민감하여 $P(1)=0.6$인 물리 원천을 흉내 내어 10만 비트를 만들고, 폰 노이만 추출기를 적용한 결과를 운영체제의 CSPRNG(`secrets`)와 비교한다.

```python
# qrng_sim.py : a biased physical random source and von Neumann debiasing
import math, random, secrets

def stats(bits):
    p = sum(bits) / len(bits)
    h = 0.0 if p in (0, 1) else -(p * math.log2(p) + (1 - p) * math.log2(1 - p))
    return p, h

# physical source: photon at a beam splitter, but detector "1" is a bit more
# sensitive than detector "0" -> P(1) = 0.6 (biased, yet each bit is unpredictable)
src = random.Random(2026)
raw = [1 if src.random() < 0.6 else 0 for _ in range(100000)]

# von Neumann extractor: read pairs, 01 -> 0, 10 -> 1, 00/11 -> discard
vn = [a for a, b in zip(raw[0::2], raw[1::2]) if a != b]

os_bits = [int(b) for byte in secrets.token_bytes(12500) for b in f"{byte:08b}"]

print("source                      bits    P(1)   entropy/bit")
for name, bits in [("raw detector (biased)", raw), ("after von Neumann", vn),
                   ("OS CSPRNG (secrets)", os_bits)]:
    p, h = stats(bits)
    print(f"{name:24s} {len(bits):7d}   {p:.4f}   {h:.4f}")
print(f"von Neumann output rate: {len(vn)/len(raw):.3f} bits per raw bit (theory 2*0.6*0.4/2 = 0.240)")
```

```powershell
# === Windows PowerShell ===
& $py qrng_sim.py
```

```
source                      bits    P(1)   entropy/bit
raw detector (biased)     100000   0.5999   0.9710
after von Neumann          24080   0.5011   1.0000
OS CSPRNG (secrets)       100000   0.5005   1.0000
von Neumann output rate: 0.241 bits per raw bit (theory 2*0.6*0.4/2 = 0.240)
```

`secrets` 행의 값은 실행할 때마다 조금씩 달라진다. 원천의 1의 비율 0.5999는 보정 후 0.5011로 1/2에 가까워졌고, 1의 빈도로 계산한 비트당 엔트로피 추정값(소수 넷째 자리까지)도 1.0000이 되었다. 이 추정값은 빈도만 보므로 `0101…`처럼 규칙적인 수열도 1.0이 나온다는 한계가 있다. 그 대가로 10만 비트가 24,080비트로 줄었으며, 이는 정리 03.3의 이론값(입력 비트당 0.24비트)과 일치한다. 원천 전체의 섀넌 엔트로피는 약 97,100비트($100{,}000\times 0.971$)였으므로, 추출기가 상당한 엔트로피를 버린다는 점도 알 수 있다. 여기서 원천은 Python의 의사난수로 흉내 낸 것이므로 진짜 양자 난수는 아니다. 실습의 목적은 **치우침을 측정하고 보정하는 과정**을 보는 데 있다.

## 4.4 [체험] 좋은 난수는 압축되지 않는다 (Ubuntu)

좋은 난수에는 규칙이 없으므로 압축 프로그램이 줄일 수 있는 부분이 없다. Ubuntu에서 OpenSSL과 커널의 CSPRNG로 각각 100,000바이트를 만들고, 같은 문장을 반복한 텍스트와 함께 압축하여 비교한다.

```bash
# === Ubuntu 26.04 ===
mkdir -p ~/pqc03 && cd ~/pqc03
openssl rand -hex 16
openssl rand -hex 16
openssl rand -out rand.bin 100000
head -c 100000 /dev/urandom > urandom.bin
yes "Meet at the lab at 10 AM." | head -c 100000 > text.txt
gzip -k -9 rand.bin urandom.bin text.txt
ls -l rand.bin* urandom.bin* text.txt* | awk '{print $5, $9}'
cat /proc/sys/kernel/random/entropy_avail
```

```
42e5418ae78d2e8d0777c41fc5303694
ba235584ff0720b4cd146f9d7291db73
100000 rand.bin
100047 rand.bin.gz
100000 text.txt
317 text.txt.gz
100000 urandom.bin
100050 urandom.bin.gz
256
```

`openssl rand -hex 16`은 128비트 난수를 16진수로 출력하며, 실행할 때마다 다른 값이 나온다. 반복 문장 100,000바이트는 317바이트(약 0.3%)로 줄었지만, 두 난수 파일은 전혀 줄지 않고 압축 형식의 머리말만큼 오히려 커졌다(그림 03-14). 마지막 줄의 256은 커널 CSPRNG가 충분한 엔트로피(256비트)로 초기화되어 있음을 뜻한다. 리눅스 커널 5.18 이후에는 초기화가 끝나면 이 값이 항상 256으로 표시된다.

![100,000바이트를 gzip -9로 압축한 결과: 반복 문장 text.txt는 317바이트로 줄고, openssl rand와 /dev/urandom으로 만든 난수 파일은 각각 100,047바이트와 100,050바이트로 오히려 조금 커진다](/assets/img/posts/2026-12-17-pqc-03-compress.svg){: width="860" height="290" }
_그림 03-14. 100,000바이트 파일의 gzip 압축 결과(실측)_

압축 시험은 난수의 품질을 **증명**하지는 않는다. 압축되지 않는다는 것은 좋은 난수의 필요조건일 뿐이며, 예측 가능한 의사난수(시드가 알려진 PRNG)도 압축되지 않는다. 난수 발생기의 안전성은 엔트로피 원천 평가(NIST SP 800-90B)와 통계 검정(NIST SP 800-22 등)으로 판단한다.

---

# 5. 같은 일을 PQC로 하면

## 5.1 [체험] ML-KEM으로 256비트 공유 비밀 만들기 (Windows)

QKD의 목표는 두 사람이 같은 비밀키를 갖는 것이다. 같은 목표를 PQC의 **키 캡슐화 메커니즘**(Key Encapsulation Mechanism, KEM)인 ML-KEM-768로 달성해 본다. 01편 7절에서 OpenSSL로 했던 과정을 Python의 `cryptography` 패키지로 수행하고 속도를 잰다.

```python
# mlkem_demo.py : the same job as QKD (sharing a 256-bit key) done with ML-KEM
import time
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import mlkem

t0 = time.perf_counter()
bob_sk = mlkem.MLKEM768PrivateKey.generate()             # Bob: key pair
bob_pk = bob_sk.public_key()
ss_alice, ct = bob_pk.encapsulate()                      # Alice: shared secret + ciphertext
ss_bob = bob_sk.decapsulate(ct)                          # Bob: recover the secret
t1 = time.perf_counter()

pk_raw = bob_pk.public_bytes(serialization.Encoding.Raw, serialization.PublicFormat.Raw)
print(f"public key   : {len(pk_raw)} bytes")
print(f"ciphertext   : {len(ct)} bytes")
print(f"shared secret: {len(ss_alice)} bytes, equal = {ss_alice == ss_bob}")
print(f"one exchange : {(t1 - t0) * 1000:.2f} ms")

N = 1000
t0 = time.perf_counter()
for _ in range(N):
    sk = mlkem.MLKEM768PrivateKey.generate()
    ss, c = sk.public_key().encapsulate()
    assert sk.decapsulate(c) == ss
t1 = time.perf_counter()
print(f"{N} exchanges : {(t1 - t0):.2f} s  ({(t1 - t0) / N * 1000:.3f} ms each)")
print("hardware     : this laptop, no optical fiber, no photon detector")
```

```powershell
# === Windows PowerShell ===
& $py mlkem_demo.py
```

```
public key   : 1184 bytes
ciphertext   : 1088 bytes
shared secret: 32 bytes, equal = True
one exchange : 10.72 ms
1000 exchanges : 0.19 s  (0.189 ms each)
hardware     : this laptop, no optical fiber, no photon detector
```

시간 값은 컴퓨터마다 다르다. 첫 번째 교환(10.72 ms)에는 첫 호출에서 한 번만 일어나는 내부 초기화 시간이 포함되어 있으며, 1,000번 반복한 평균은 한 번에 약 0.19 ms이다. 공개키 1,184바이트와 암호문 1,088바이트를 주고받아 32바이트(256비트) 공유 비밀을 만들었고, 두 값이 같다. 노트북 한 대의 소프트웨어만으로 충분하며, 상대가 인터넷 어디에 있든 상관없다. 다만 그 안전성은 물리 법칙이 아니라 격자 문제가 어렵다는 **계산 복잡도 가정**에 기댄다(05·06편). 또한 이 교환도 그 자체로는 상대를 인증하지 않으므로 3.3절과 같은 중간자 공격에 노출된다. 실제 TLS에서는 서버가 인증서의 서명 키(PQC로 전환하면 ML-DSA 등)로 핸드셰이크 전체에 서명하여 키 설정을 인증한다(13편). 두 방법을 비교하면 그림 03-15와 같다.

![같은 목표(256비트 공유 비밀)를 이루는 두 방법: QKD는 전용 광원·광섬유·광검출기, 약 100 km 거리 제한, 인증용 사전 공유 키 또는 PQC 서명이 필요하고 안전성은 물리 법칙과 장비 구현에 기댄다. ML-KEM은 기존 컴퓨터의 소프트웨어로 인터넷 어디서나 쓰이며, 인증은 ML-DSA, 안전성은 격자 문제의 어려움(가정)에 기대고, 교환 1회는 약 0.19 ms이다](/assets/img/posts/2026-12-17-pqc-03-same-job.svg){: width="860" height="360" }
_그림 03-15. 256비트 공유 비밀을 만드는 두 방법(QKD와 ML-KEM)_

## 5.2 [이론] 세 기술의 종합 비교

지금까지 살펴본 세 기술을 비교하면 표 03-3과 같다.

**표 03-3.** PQC·QKD·QRNG의 종합 비교

| 항목 | PQC | QKD | QRNG |
|---|---|---|---|
| 해결하는 문제 | 키 설정, 전자서명 | 대칭키 분배(일부 구간) | 좋은 난수의 공급 |
| 안전성의 근거 | 수학 문제의 어려움(계산 복잡도 가정) | 양자역학의 법칙 + 장비 구현 | 양자 현상의 무작위성 + 후처리 |
| 필요한 것 | 소프트웨어 갱신 | 전용 광학 장비와 광섬유 | 난수 칩·카드 |
| 거리 | 제한 없음 | 약 100 km(넘으면 신뢰 노드) | 해당 없음 |
| 인증 | 자체 제공(ML-DSA 등) | 제공하지 않음(PSK·PQC 필요) | 해당 없음 |
| 표준화 | NIST FIPS 203·204·205 | ITU-T Y.3800, ETSI GS QKD 등 | NIST SP 800-90B 등(엔트로피원 일반) |
| 양자컴퓨터 위협 대응 | 직접 대응 | 키 분배에 한해 대응 | 대응하지 않음 |

세 기술은 경쟁 관계라기보다 역할이 다르다. 인터넷 전체의 키 설정과 전자서명을 지키는 기본 수단은 PQC이다. QRNG는 PQC와 QKD 모두에 좋은 난수를 공급하는 부품으로 쓰일 수 있고, QKD는 고정된 일부 구간에서 추가적인 키 공급 수단으로 쓰일 수 있지만, 그 인증에는 다시 PQC나 사전 공유 키가 필요하다(그림 03-16).

![세 기술의 관계: QRNG는 PQC의 키 생성용 난수와 QKD의 기저·비트 선택에 엔트로피를 공급한다. PQC는 키 설정과 전자서명으로 인터넷 전체의 기본 수단이 되고, QKD는 일부 고정 구간의 대칭키를 공급하되 인증은 PQC나 사전 공유 키에 의존한다](/assets/img/posts/2026-12-17-pqc-03-fit-together.svg){: width="860" height="360" }
_그림 03-16. 세 기술의 관계_

이 과정의 나머지 편은 모두 PQC를 다룬다. 양자컴퓨터 위협에 대한 대응의 중심이 PQC이기 때문이다.

---

# 6. 요약

- '양자 보안' 기술은 셋으로 나뉜다. PQC는 양자컴퓨터에 **대응**하는 수학 알고리즘이고, QKD와 QRNG는 양자역학을 **이용**하는 장비이다.
- BB84는 무작위 기저와 기저 비교를 이용한다. 측정이 상태를 바꾸고 복제가 불가능하므로, 가로채기-재전송 공격은 약 25%의 오류율을 남긴다(실측 24.1~26.9%).
- QKD는 거리 제한(약 100 km), 신뢰 노드, 인증 의존, 전용 장비, 서비스 거부, 구현 공격이라는 현실적 제약을 가진다. 주요국 보안기관은 PQC를 우선하며, 한국은 PQC와 QKD를 병행한다.
- QRNG는 좋은 엔트로피의 원천이며, 치우친 원천은 폰 노이만 추출기 같은 후처리로 보정한다. QRNG만으로는 RSA·ECC의 취약성이 해결되지 않는다.
- ML-KEM은 노트북 한 대에서 약 0.19 ms 만에 256비트 공유 비밀을 만든다.
- 다음 04편에서는 PQC 표준이 어떤 과정을 거쳐 만들어졌는지, 그 역사와 현재 상태를 살펴본다.

---

# 확인 문제

> **문제 1.** 세 기술에 대한 설명으로 **옳은** 것은?  
> ① PQC는 광자의 양자 상태를 이용하는 암호 알고리즘이다  
> ② QKD는 기존 컴퓨터의 소프트웨어 갱신만으로 도입할 수 있다  
> ③ QRNG를 도입하면 RSA 키가 쇼어 알고리즘에 안전해진다  
> ④ PQC는 양자역학을 사용하지 않고, 기존 컴퓨터에서 실행된다
{: .prompt-tip }

**정답:** **④** PQC는 수학 문제의 어려움에 기반한 알고리즘이다. QKD는 전용 광학 장비가 필요하고, QRNG는 난수의 품질을 높일 뿐 RSA의 수학적 취약성과는 무관하다(1.1절, 4.1절).

> **문제 2.** BB84의 기저 비교(sifting) 단계에서 앨리스와 밥이 공개 채널로 서로 알려 주는 정보는?  
> ① 각 광자의 비트 값 전부  
> ② 각 광자의 기저 전부  
> ③ 최종 키 전체  
> ④ 아무것도 알려 주지 않는다
{: .prompt-tip }

**정답:** **②** 기저 비교 단계에서는 기저만 공개하고 비트 값은 공개하지 않는다. 오류율 추정을 위해 일부 비트를 공개하기도 하지만, 그 비트는 키에서 버린다(2.2절).

> **문제 3.** 이브가 모든 광자에 가로채기-재전송 공격을 하면, 기저 비교를 통과한 비트의 오류율은 이론적으로 얼마인가?  
> ① 0%  
> ② 12.5%  
> ③ 25%  
> ④ 50%
{: .prompt-tip }

**정답:** **③** 이브가 틀린 기저를 고를 확률 $\frac12$와, 그때 밥의 결과가 틀릴 확률 $\frac12$를 곱하여 $\frac14$이다. 실측값은 24.1~26.9%였다(정리 03.2, 2.5절).

> **문제 4.** 이브가 모든 광자를 가로챌 때, 공개 비교한 비트 10개에서 이브가 **들키지 않을** 확률에 가장 가까운 것은?  
> ① 약 0.1%  
> ② 약 5.6%  
> ③ 약 25%  
> ④ 약 75%
{: .prompt-tip }

**정답:** **②** 비트 하나가 일치할 확률이 $\frac34$이므로 $\left(\frac34\right)^{10}\approx 0.056$이다. 비교하는 비트를 늘리면 이 확률은 지수적으로 작아진다(정리 03.2).

> **문제 5.** QKD 신뢰 노드에 대한 설명으로 **옳은** 것은?  
> ① 노드는 광자를 증폭하여 다음 구간으로 보낸다  
> ② 노드 안에서는 전달하는 키가 평문으로 존재하므로 노드를 신뢰해야 한다  
> ③ 신뢰 노드를 쓰면 종단 간 정보 이론적 안전성이 보장된다  
> ④ 신뢰 노드는 인증 문제를 해결한다
{: .prompt-tip }

**정답:** **②** 노드는 받은 키를 복호화하고 다음 구간 키로 재암호화한다. 광자의 증폭은 복제 불가 정리 때문에 불가능하며, 신뢰 노드 방식은 종단 간 보안이 아니다(3.1절, 3.2절).

> **문제 6.** $P(1)=0.8$인 독립 비트열에 폰 노이만 추출기를 적용할 때, 입력 비트 1,000개당 기대 출력 비트 수는?  
> ① 80개  
> ② 160개  
> ③ 320개  
> ④ 500개
{: .prompt-tip }

**정답:** **②** 입력 비트당 평균 출력은 $p(1-p)=0.8\times 0.2=0.16$비트이므로 1,000비트당 160비트이다. 출력의 0과 1은 정확히 같은 확률을 가진다(정리 03.3).

> **문제 7.** 다음 중 주요국 보안기관이 QKD에 신중한 이유로 **적절하지 않은** 것은?  
> ① 상대를 인증하는 기능이 없어 PSK나 PQC 서명이 필요하다  
> ② 도청 탐지 기능이 서비스 거부 공격의 수단이 될 수 있다  
> ③ 실제 장비가 이론 모형과 달라 구현 공격이 가능하다  
> ④ 쇼어 알고리즘으로 BB84의 키를 계산할 수 있다
{: .prompt-tip }

**정답:** **④** BB84의 안전성은 수학 문제가 아니라 물리 법칙에 기반하므로 쇼어 알고리즘의 대상이 아니다. ①~③은 각국 보안기관이 실제로 지적하는 제약이다(3.3절, 3.4절).

---

# 심화 문제

> **문제 1.** 이브가 각 광자를 확률 $f$로 가로채는 가로채기-재전송 공격을 한다. 문턱값 11%에 걸리지 않으려면 $f$를 얼마 이하로 해야 하는가? 그때 이브는 기저 비교를 통과한 비트 가운데 몇 %의 값을 정확히 알게 되는가?
{: .prompt-tip }

**풀이 방향:** 정리 03.2에서 $f/4\le 0.11$이므로 $f\le 0.44$이다. 이브는 가로챈 광자 가운데 앨리스와 같은 기저를 고른 절반에서만 비트 값을 정확히 알게 되므로, 기저 비교를 통과한 비트의 $f/2 = 22\%$를 안다. 문턱값 아래에서도 이브가 상당한 정보를 가질 수 있으므로, 오류율에 맞추어 키를 줄이는 비밀성 증폭이 반드시 필요하다.

> **문제 2.** 광원이 초당 $10^9$개의 광자를 보내고 광섬유 손실이 0.2 dB/km라 하자. 검출기 효율과 잡음을 무시할 때, 거리 100 km와 200 km에서 기저 비교를 통과하는 비트는 초당 몇 개인가?
{: .prompt-tip }

**풀이 방향:** 도달 비율은 $10^{-0.02L}$이므로 100 km에서 $10^{7}$개, 200 km에서 $10^{5}$개가 도달하고, 기저 비교로 절반이 남아 각각 초당 $5\times 10^{6}$개와 $5\times 10^{4}$개이다. 거리가 두 배가 되면 키 생성 속도는 100분의 1로 떨어진다(3.1절).

---

# 핵심 용어

| 용어 | 영문 | 뜻 |
|---|---|---|
| 양자내성암호 | post-quantum cryptography, PQC | 양자컴퓨터로도 풀기 어렵다고 여겨지는 수학 문제에 기반한 공개키 암호(정의 03.1) |
| 양자키분배 | quantum key distribution, QKD | 양자 상태의 전송·측정과 고전 후처리로 대칭키를 공유하는 기술(정의 03.2) |
| 양자난수발생기 | quantum random number generator, QRNG | 양자 측정의 무작위성을 엔트로피 원천으로 쓰는 난수 발생기(정의 03.3) |
| 기저 | basis | 큐비트를 측정하는 방법. BB84는 직선 기저와 대각 기저를 쓴다 |
| 복제 불가 정리 | no-cloning theorem | 미지의 양자 상태를 복제하는 연산은 존재하지 않는다는 정리(정리 03.1) |
| 기저 비교 | sifting | 기저만 공개하여 기저가 같은 위치의 비트만 남기는 단계 |
| 양자 비트 오류율 | quantum bit error rate, QBER | 기저 비교 후 남은 비트 가운데 값이 다른 비트의 비율(정의 03.4) |
| 가로채기-재전송 공격 | intercept-resend attack | 광자를 가로채 측정한 뒤 결과대로 다시 보내는 공격(정리 03.2) |
| 비밀성 증폭 | privacy amplification | 공유 비트열을 압축하여 도청자의 부분 정보를 제거하는 단계 |
| 정보 이론적 안전성 | information-theoretic security | 계산 능력이 무한한 공격자에게도 성립하는 안전성(정의 03.5) |
| 신뢰 노드 | trusted node | 구간별 QKD 키로 복호화·재암호화하여 비밀을 중계하는 노드(정의 03.6) |
| 사전 공유 키 | pre-shared key, PSK | 통신 전에 미리 안전하게 나누어 둔 대칭키. QKD의 인증에 쓰인다 |
| 광자수 분할 공격 | photon-number-splitting attack, PNS | 광자가 여러 개 나온 펄스에서 일부를 빼내는 구현 공격 |
| 의사난수 발생기 | pseudo-random number generator, PRNG | 짧은 시드로부터 수학 공식으로 난수처럼 보이는 수열을 만드는 장치 |
| 물리 난수 발생기 | true random number generator, TRNG | 열잡음 등 물리 현상에서 예측 불가능한 비트를 얻는 장치 |
| 섀넌 엔트로피 | Shannon entropy | 확률분포의 평균적 불확실성을 비트 단위로 나타낸 양(정의 03.7) |
| 최소 엔트로피 | min-entropy | 가장 가능성 높은 값을 맞힐 확률로 정한 엔트로피(정의 03.7) |
| 폰 노이만 추출기 | von Neumann extractor | 두 비트씩 묶어 10→1, 01→0으로 치우침을 없애는 후처리(정의 03.8, 정리 03.3) |
| 암호용 의사난수 발생기 | cryptographically secure PRNG, CSPRNG | 엔트로피를 시드로 써서 예측 불가능한 난수를 빠르게 만드는 발생기 |

# 참고문헌

1. C. H. Bennett, G. Brassard, "Quantum cryptography: Public key distribution and coin tossing," *Proc. IEEE International Conference on Computers, Systems and Signal Processing*, 1984.
2. W. K. Wootters, W. H. Zurek, "A single quantum cannot be cloned," *Nature* 299, 1982.
3. D. Dieks, "Communication by EPR devices," *Physics Letters A* 92, 1982.
4. P. W. Shor, J. Preskill, "Simple proof of security of the BB84 quantum key distribution protocol," *Physical Review Letters* 85, 2000.
5. G. Brassard, N. Lütkenhaus, T. Mor, B. C. Sanders, "Limitations on practical quantum cryptography," *Physical Review Letters* 85, 2000.
6. H.-K. Lo, X. Ma, K. Chen, "Decoy state quantum key distribution," *Physical Review Letters* 94, 2005.
7. L. Lydersen 외, "Hacking commercial quantum cryptography systems by tailored bright illumination," *Nature Photonics* 4, 2010.
8. Y.-A. Chen 외, "An integrated space-to-ground quantum communication network over 4,600 kilometres," *Nature* 589, 2021.
9. ANSSI, BSI, NLNCSA, Swedish Armed Forces, *Position Paper on Quantum Key Distribution*, 2024년 1월.
10. NCSC(UK National Cyber Security Centre), 양자 보안 기술(QKD·QRNG)에 관한 백서, 2025년 8월.
11. J. von Neumann, "Various techniques used in connection with random digits," *NBS Applied Mathematics Series* 12, 1951.
12. NIST, *SP 800-90B: Recommendation for the Entropy Sources Used for Random Bit Generation*, 2018.
13. NIST, *SP 800-22 Rev. 1a: A Statistical Test Suite for Random and Pseudorandom Number Generators for Cryptographic Applications*, 2010.
14. Debian, *DSA-1571-1: openssl — predictable random number generator*, 2008.
15. NIST, *FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard*, 2024.
16. ITU-T, *Recommendation Y.3800: Overview on networks supporting quantum key distribution*, 2019.
