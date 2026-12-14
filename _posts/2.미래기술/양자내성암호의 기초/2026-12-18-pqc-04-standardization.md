---
title: "[양자내성암호의 기초] 04. PQC 표준화의 역사와 현재 — 공모, 붕괴, 그리고 2026년의 지도"
date: 2026-12-18 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - NIST
  - 표준화
  - ML-KEM
  - ML-DSA
  - SLH-DSA
  - KpqC
  - OpenSSL
math: true
mermaid: false
---

> 양자내성암호는 어느 날 갑자기 등장한 기술이 아니다. 그 수학적 뿌리는 1970년대까지 거슬러 올라가며, 오늘의 표준은 전 세계 연구자가 8년 가까이 공격하고도 살아남은 알고리즘들이다. 이 편에서는 공개키 암호 50년의 흐름 위에 NIST 표준화 공모의 경과를 정리하고, 공모 도중 무너진 후보들이 남긴 교훈을 살펴본다. 실습에서는 해시 충돌 실험으로 '보안 범주'의 의미를 체험하고, 옛 Kyber와 표준 ML-KEM이 호환되지 않음을 확인하며, 내 OpenSSL이 어떤 PQC 알고리즘을 지원하는지 직접 조회한다.
{: .prompt-info }

## 학습 목표

이 편을 마치면 다음을 할 수 있다.

1. 널리 쓰이는 공개키 암호가 양자컴퓨터에 한꺼번에 위협받는 이유와, 양자내성암호 각 계열의 수학적 뿌리를 설명할 수 있다.
2. NIST가 공개 공모로 표준을 정하는 이유를 케르크호프스의 원리와 관련지어 설명하고, PQC 공모의 경과를 연도별로 정리할 수 있다.
3. NIST 보안 범주 1~5의 기준을 설명하고, 생일 경계로 해시 충돌 탐색의 비용을 어림할 수 있다.
4. Rainbow·SIKE·HAWK의 탈락 사례를 들어 알고리즘 다변화가 필요한 이유를 설명할 수 있다.
5. 공모 때의 이름과 표준 이름(FIPS 번호)을 대응시키고, 초안 Kyber와 표준 ML-KEM이 호환되지 않음을 실습으로 확인할 수 있다.
6. OpenSSL로 PQC 알고리즘의 지원 여부를 조회하고, 알고리즘·프로토콜·제품의 세 층과 국내 표준화·검증 일정을 설명할 수 있다.

---

## 0. 실습 환경

**표 04-1.** 실습 환경

| 장비 | 주소 | 이 편에서 하는 일 |
|---|---|---|
| Windows 호스트 | — | 해시 충돌 실험, Kyber와 ML-KEM 비교 |
| Ubuntu 26.04 LTS | `192.168.0.31` | OpenSSL 3.5의 PQC 알고리즘 목록 조회, 표준 이름으로 TLS 접속 |
| Ubuntu 24.04 LTS | `192.168.0.30` | 레거시 OpenSSL 3.0과 비교 |

Python 실습 파일은 메모장 등으로 만들어 코드를 붙여 넣은 뒤 `$HOME\pqc\04` 폴더에 저장한다. 새 PowerShell 창을 열었다면 `$py`를 다시 지정한다. Kyber와 ML-KEM 비교에는 00편에서 설치한 `kyber-py` 패키지를 사용한다.

```powershell
# === Windows PowerShell ===
$py = "$HOME\pqc-venv\Scripts\python.exe"
mkdir $HOME\pqc\04 -Force; cd $HOME\pqc\04
```

---

# 1. 공개키 암호 50년과 양자내성암호의 뿌리

## 1.1 [이론] 공개키 암호의 탄생과 양자 알고리즘의 등장

1976년 디피(Whitfield Diffie)와 헬만(Martin Hellman)은 만난 적 없는 두 사람이 공개된 통신만으로 비밀 키를 공유하는 방법을 발표하였다. 이듬해인 1977년 리베스트(Ron Rivest)·샤미르(Adi Shamir)·애들먼(Leonard Adleman)이 **RSA**를, 1985년에는 코블리츠(Neal Koblitz)와 밀러(Victor Miller)가 각각 **타원곡선 암호**(Elliptic Curve Cryptography, ECC)를 제안하였다. 오늘날 인터넷의 전자서명과 키 설정은 대부분 이 세 가지에 기대고 있다(01편). 키 설정은 2024년 이후 ML-KEM과 결합한 하이브리드 방식으로 빠르게 바뀌는 중이다.

그런데 1994년 쇼어 알고리즘이, 1996년 그로버 알고리즘이 발표되면서 상황이 바뀌었다. 쇼어 알고리즘은 RSA·디피-헬만·ECC가 기대는 인수분해와 이산로그 문제를 양자컴퓨터로 효율적으로 푼다(02편). 즉 현재 널리 쓰이는 공개키 암호는 모두 쇼어 알고리즘이 푸는 '주기 찾기' 문제로 바꿀 수 있는 **같은 뿌리**를 가졌기 때문에 **한꺼번에** 위협을 받는다. 그림 04-1은 공개키 암호와 양자내성암호의 역사를 한 연표에 나타낸 것이다.

![공개키 암호와 양자내성암호의 50년 연표. 위쪽에는 1976 디피-헬만, 1977 RSA, 1985 타원곡선, 1994 쇼어, 1996 그로버가, 아래쪽에는 1978 McEliece, 1979 머클 서명, 1996 Ajtai와 NTRU, 2005 LWE, 2016 NIST 공모, 2022 SIKE와 Rainbow 붕괴, 2024 FIPS 203·204·205가 표시되어 있다.](/assets/img/posts/2026-12-18-pqc-04-timeline.svg){: width="860" height="400" }
_그림 04-1. 공개키 암호와 양자내성암호의 연표_

## 1.2 [이론] 양자내성암호의 수학은 오래되었다

연표의 아래쪽을 보면, 양자내성암호의 수학적 뿌리가 쇼어 알고리즘보다 **먼저** 또는 비슷한 시기에 나왔다는 점을 알 수 있다.

- **부호(코드) 기반 암호**(code-based cryptography): 1978년 매클리스(Robert McEliece)가 오류정정 부호를 이용한 공개키 암호를 제안하였다. 그 원래 설계(이진 Goppa 부호)는 50년 가까이 분석되었지만, 공격 기법의 발전에 맞추어 파라미터를 키워 온 것 외에 근본적인 약점은 발견되지 않았다.
- **해시 기반 서명**(hash-based signature): 1979년 머클(Ralph Merkle)이 해시 함수만으로 전자서명을 만드는 방법을 제시하였다.
- **격자 기반 암호**(lattice-based cryptography): 1996년 아이타이(Miklós Ajtai)가 격자 문제의 '최악의 경우 어려움'을 암호에 연결하였고, 같은 해 NTRU가 발표되었다. 2005년 레게브(Oded Regev)의 **오류 있는 학습**(Learning With Errors, LWE) 문제가 오늘날 ML-KEM·ML-DSA의 직접적인 토대가 되었다(05편).

당시에는 RSA보다 키가 크거나 느리다는 이유로 주목받지 못했지만, 양자컴퓨터의 위협이 현실화하면서 이 오래된 아이디어들이 다시 무대 중앙으로 나왔다. 오래 분석되었다는 사실 자체가 신뢰의 근거가 된다는 점을 기억해 둘 필요가 있다. 이것은 3절에서 다시 중요해진다.

---

# 2. NIST 표준화 공모

## 2.1 [이론] 왜 '공모'로 표준을 정하는가

미국 국립표준기술연구소(National Institute of Standards and Technology, NIST)는 중요한 암호 표준을 다음 방식으로 정해 왔다.

> **정의 04.1 (공개 공모)** 암호 표준화에서 **공개 공모**(open competition)는 표준화 기관이 공개 요청으로 후보 알고리즘을 받아 그 설계를 모두 공개하고, 여러 해에 걸친 공개 분석과 여러 차례의 평가 라운드를 거쳐 표준으로 채택할 알고리즘을 정하는 방식이다.

1997~2000년 AES 공모에서는 15개 후보 가운데 Rijndael이, 2007~2012년 SHA-3 공모에서는 64개 제출 가운데 Keccak이 선정되었다.

공모 방식의 핵심은 **누구나 제출하고, 누구나 공격한다**는 것이다. 알고리즘의 설계를 모두 공개하고, 전 세계 연구자가 수년간 약점을 찾게 한 뒤 살아남은 것을 표준으로 정한다. 이는 다음 원리에 따른 것이다.

> **정의 04.2 (케르크호프스의 원리)** **케르크호프스의 원리**(Kerckhoffs's principle)는 암호 체계가 키를 제외한 모든 것, 곧 알고리즘의 설계가 공개되더라도 안전해야 한다는 원칙이다. 따라서 암호 체계의 안전성은 키의 비밀성에만 의존해야 한다.

비유하면, 자물쇠의 설계도를 공개하고 전 세계 열쇠공에게 몇 년 동안 따 보게 한 뒤, 끝까지 버틴 자물쇠를 표준으로 삼는 셈이다(그림 04-2).

![NIST 공개 공모의 세 사례. AES 공모(1997~2000, 15개에서 Rijndael), SHA-3 공모(2007~2012, 64개에서 Keccak), PQC 표준화(2016~현재, 82개에서 4개와 HQC). 아래에 누구나 제출하고 누구나 공격한다는 원칙과 케르크호프스의 원리가 적혀 있다.](/assets/img/posts/2026-12-18-pqc-04-competitions.svg){: width="860" height="300" }
_그림 04-2. NIST 공개 공모의 세 사례_

NIST는 2016년 양자내성암호 보고서(NIST IR 8105, IR은 Interagency or Internal Report의 약자)를 내고, 같은 해 12월 공식 공모를 시작하였다. 공모는 두 종류의 알고리즘을 찾았다.

- **키 캡슐화 메커니즘**(Key Encapsulation Mechanism, KEM): 공개키로 비밀 값을 '캡슐'에 넣어 보내 공유 비밀을 만든다. 디피-헬만·RSA 키 설정을 대신한다(01편 정의 01.9).
- **전자서명**(digital signature): RSA 서명·ECDSA를 대신한다.

## 2.2 [이론] 보안 범주: 무엇과 비교하여 '안전'한가

새 알고리즘의 강도를 나타내기 위해 NIST는 이미 잘 이해된 대칭 암호 공격을 기준으로 다섯 단계의 범주를 정의하였다.

> **정의 04.3 (보안 범주)** NIST의 **보안 범주**(security category) 1, 3, 5에 속하는 알고리즘은, 그 안전성을 깨는 모든 공격이 각각 AES-128, AES-192, AES-256의 키 전수 탐색에 필요한 것 이상의 계산 자원을 요구하는 알고리즘이다. 범주 2와 4는 같은 방식으로 각각 출력이 256비트, 384비트인 해시 함수(예: SHA-256, SHA-384)의 충돌 탐색을 기준으로 정의한다. 계산 자원은 고전 컴퓨터와 양자컴퓨터를 모두 고려하여 평가한다.

예를 들어 범주 1은 "이 알고리즘을 깨는 일은 적어도 AES-128의 키를 전수 탐색하는 일만큼 어렵다"는 뜻이다. 그림 04-3은 각 범주에 해당하는 표준 알고리즘의 파라미터를 보여 준다.

![NIST 보안 범주 1~5. 범주 1은 AES-128 키 탐색, 2는 SHA-256 충돌 탐색, 3은 AES-192 키 탐색, 4는 SHA-384 충돌 탐색, 5는 AES-256 키 탐색을 기준으로 하며, 각 범주에 해당하는 ML-KEM, ML-DSA, SLH-DSA, FN-DSA 파라미터가 표시되어 있다.](/assets/img/posts/2026-12-18-pqc-04-categories.svg){: width="860" height="330" }
_그림 04-3. NIST 보안 범주와 해당 파라미터_

범주 2와 4는 '키 탐색'이 아니라 해시 함수의 **충돌 탐색**(collision search), 즉 해시 값이 같은 서로 다른 두 입력을 찾는 일을 기준으로 한다. SHA-256의 출력은 256비트이지만, 그 충돌 탐색은 AES-128(128비트 키)의 키 탐색과 비슷한 급으로 취급된다. 그 이유는 **생일 역설**(birthday paradox)에 있다. 한 반에 23명만 있어도 생일이 같은 두 사람이 있을 확률이 50%를 넘는 것처럼, 특정 값을 찾는 것보다 '아무 둘이나 같은 쌍'을 찾는 것이 훨씬 쉽다.

01편 3.1절에서 증명한 **생일 경계**(birthday bound, 정리 01.2)에 따르면, 출력이 $n$비트인 해시 함수의 값이 고르게 무작위인 것처럼 행동한다고 가정할 때 약 $2^{n/2}$번 계산하면 충돌이 생긴다. 따라서 고전 컴퓨터 기준으로 SHA-256($n = 256$)의 충돌 탐색은 약 $2^{128}$번으로 AES-128 키 전수 탐색과 같은 급이다. 다만 양자 알고리즘까지 고려하면 충돌 탐색은 키 탐색만큼 빨라지지 않으므로, NIST는 이를 범주 1보다 한 단계 높은 범주 2로 분류한다.

## 2.3 [체험] 해시 크기에 따라 충돌 탐색 비용이 커지는 모습 (Windows)

01편 3.3절에서는 한 가지 비트 수로 충돌을 찾아보았다. 이번에는 SHA-256의 출력을 앞쪽 $n$비트만 남기도록 자르되 $n$을 16부터 32까지 바꾸어 가며, 충돌까지의 시도 횟수가 어떤 규모로 커지는지 본다. $n = 32$이면 가능한 값은 약 43억($2^{32}$) 가지이다.

```python
# collision_scaling.py : how the cost of finding a collision grows with the hash size
# We cut SHA-256 down to n bits so that a laptop can find collisions.
import hashlib, math, sys

def trial(nbits, start):
    seen = {}
    i = start
    while True:
        h = int.from_bytes(hashlib.sha256(str(i).encode()).digest(), "big") >> (256 - nbits)
        if h in seen:
            return i - start + 1, seen[h], i
        seen[h] = i
        i += 1

print(" bits | avg tries (20 runs) | sqrt(pi/2 * 2^n) | 2^(n/2)")
for n in (16, 20, 24, 28, 32):
    tries = [trial(n, k * 10**7)[0] for k in range(20)]
    avg = sum(tries) / len(tries)
    print(f"  {n:2d}  | {avg:17,.0f}   | {math.sqrt(math.pi / 2 * 2**n):14,.0f}   | {2**(n/2):9,.0f}")

c, a, b = trial(32, 0)
ha = hashlib.sha256(str(a).encode()).hexdigest()[:8]
hb = hashlib.sha256(str(b).encode()).hexdigest()[:8]
print(f"example (32 bits): '{a}' and '{b}' -> both start with {ha} / {hb}")
```

```powershell
# === Windows PowerShell ===
& $py collision_scaling.py
```

```text
 bits | avg tries (20 runs) | sqrt(pi/2 * 2^n) | 2^(n/2)
  16  |               356   |            321   |       256
  20  |             1,553   |          1,283   |     1,024
  24  |             6,698   |          5,134   |     4,096
  28  |            22,748   |         20,534   |    16,384
  32  |            90,259   |         82,137   |    65,536
example (32 bits): '69235' and '95303' -> both start with c11eb5e6 / c11eb5e6
```

각 실행은 정해진 시작점(0, 1천만, 2천만, …)부터 차례로 입력을 넣으므로 결과는 누가 실행해도 같다. 문자열 `69235`와 `95303`의 SHA-256 값은 앞 32비트(`c11eb5e6`)가 같다. 가능한 값이 43억 가지인데 9만 번 남짓 만에 충돌이 나왔다. 20번 평균은 충돌까지의 평균 시도 횟수의 이론값 $\sqrt{\pi N/2}$(약 $1.25\sqrt{N}$)과 같은 규모이다. 충돌까지의 시도 횟수는 실행마다 크게 흩어지며(표준편차가 평균의 약 52%), 20번 평균의 표준오차는 평균의 약 12%이다. 따라서 실측 평균이 이론값보다 10~30% 큰 것은 대부분 표본 오차로 설명된다(24비트의 30%는 표준오차의 약 2.6배로 다소 큰 편이다). 또 비트 수가 4 늘 때마다 시도 횟수는 약 4배($2^{4/2}$)씩 늘었다. 반면 **특정** 해시 값을 갖는 입력을 찾는 **역상 탐색**(preimage search)에는 평균 $2^{32}$번 정도가 필요하다(그림 04-4).

![n비트로 자른 해시에서 충돌을 찾는 데 필요한 시도 횟수 그래프. 실측한 충돌 시도 횟수는 16비트 356번에서 32비트 약 9만 번(2의 16.5제곱)으로 완만하게 늘고, 특정 값을 찾는 역상 탐색은 2의 n제곱으로 훨씬 가파르게 늘어난다.](/assets/img/posts/2026-12-18-pqc-04-birthday.svg){: width="860" height="380" }
_그림 04-4. 해시 길이에 따른 충돌 탐색 비용(실측)_

## 2.4 [이론] 공모의 경과: 82개에서 5개까지

공모의 경과는 깔때기처럼 좁아졌다(그림 04-5).

1. **2017년 11월 마감**: 82개 알고리즘이 제출되었고, 요건을 갖춘 69개가 2017년 12월 1라운드 후보로 공개되었다.
2. **2019년 1월 2라운드**: 26개(KEM 17, 서명 9)로 줄었다.
3. **2020년 7월 3라운드**: 최종 후보(finalist) 7개와 대체 후보(alternate) 8개, 모두 15개가 남았다.
4. **2022년 7월 선정**: KEM으로 CRYSTALS-Kyber, 서명으로 CRYSTALS-Dilithium·Falcon·SPHINCS+가 선정되었다. 동시에 KEM 후보 BIKE·Classic McEliece·HQC·SIKE가 4라운드로 넘어갔다.
5. **2024년 8월 13일**: 첫 세 표준 FIPS 203(ML-KEM), FIPS 204(ML-DSA), FIPS 205(SLH-DSA)가 최종 발표되었다.
6. **2025년 3월**: 4라운드에서 HQC가 ML-KEM의 **예비 KEM**으로 추가 선정되었다.

![NIST PQC 표준화 공모의 경과를 나타낸 깔때기 그림. 2017-11 접수 82개, 2017-12 1라운드 69개, 2019-01 2라운드 26개, 2020-07 3라운드 15개, 2022-07 선정 4개(Kyber, Dilithium, Falcon, SPHINCS+), 2025-03 추가 선정 1개(HQC).](/assets/img/posts/2026-12-18-pqc-04-funnel.svg){: width="860" height="400" }
_그림 04-5. NIST PQC 표준화 공모의 경과_

공모가 시작된 2016년 말부터 HQC가 선정된 2025년 3월까지 8년 남짓 동안, 1라운드 후보 69개 가운데 90% 이상이 탈락하였다. 탈락 이유는 공격이 발견된 경우도 있지만, 성능이나 크기에서 다른 후보에 밀리거나 설계가 비슷한 후보끼리 정리된 경우도 많다.

---

# 3. 무너진 후보들과 그 교훈

## 3.1 [이론] Rainbow와 SIKE: 고전 컴퓨터로 깨진 후반 라운드 후보

공모의 가장 극적인 장면은 **후반 라운드까지 올라간 후보가 노트북 한 대 수준의 컴퓨터로 깨진 사건**이다(그림 04-6).

- **Rainbow**(다변수 서명, 3라운드 최종 후보): 2022년 2월 뵐렌스(Ward Beullens)가 새로운 공격을 발표하여, 보안 범주 1 파라미터의 키를 노트북 한 대로 주말 동안 복구하였다. 다변수 암호는 여러 개의 2차 다항식으로 이루어진 연립방정식을 푸는 어려움에 기반하는데, Rainbow 특유의 층 구조가 약점이 되었다.
- **SIKE**(아이소제니 KEM, 4라운드 후보): 2022년 7월 카스트릭(Wouter Castryck)과 데크뤼(Thomas Decru)가 SIKEp434의 비밀키를 단일 코어로 약 1시간 만에 복구하는 공격을 발표하였다. 4라운드 진출이 발표된 지 한 달도 지나지 않은 때였다.

![공모 도중 무너진 후보 세 가지. Rainbow(다변수 서명, 2022-02, Beullens, 노트북 한 대로 주말 동안), SIKE(아이소제니 KEM, 2022-07, Castryck와 Decru, 단일 코어 약 1시간), HAWK(격자 서명, 2026-07, AI가 구조적 약점을 발견하여 강도가 2의 150제곱에서 2의 108제곱으로 낮아져 철회). 세 경우 모두 양자컴퓨터가 아니라 새로운 수학적 관찰로 무너졌다.](/assets/img/posts/2026-12-18-pqc-04-broken.svg){: width="860" height="380" }
_그림 04-6. 공모 도중 무너진 후보들_

두 공격 모두 **양자컴퓨터를 쓰지 않았다**는 점에 주목해야 한다. 양자내성암호는 양자컴퓨터만이 아니라 **고전 컴퓨터의 새로운 수학적 공격**도 견뎌야 한다. 그리고 그런 공격은 수년간의 검토를 통과한 뒤에도 나올 수 있다. 공개 공모가 바로 이런 약점을 표준이 되기 **전에** 걸러 내는 장치였다.

## 3.2 [이론] HAWK 철회: AI가 찾은 약점 (2026)

NIST는 2022년 9월, 격자가 아닌 다른 수학에 기반한 짧은 서명을 확보하기 위해 **추가 서명 공모**(이른바 on-ramp)를 시작하였다. 주로 격자가 아닌 서명을 원했지만, 기존 표준과 구조가 다른 격자 서명도 함께 받아들였다. 2026년 5월 14일 3라운드 후보 9종이 발표되었는데, 그 가운데 격자 서명 HAWK가 2026년 7월 29일 철회되었다.

계기는 AI였다. Anthropic의 AI 모델(Claude Mythos Preview)이 HAWK가 사용하는 격자에서 자명하지 않은 **자기동형**(automorphism), 즉 격자를 자기 자신으로 옮기는 숨은 대칭을 찾아냈고, 이를 이용하면 HAWK-512의 추정 보안 강도가 약 $2^{150}$에서 약 $2^{108}$로 낮아졌다(국제암호학회의 논문 공개 저장소 IACR ePrint, 2026/1593). 같은 격자 계열이지만 구조가 다른 Falcon(FN-DSA)은 이 결과와 무관하다.

이 사건은 두 가지를 보여 준다. 첫째, AI가 암호 분석에 실질적으로 기여할 수 있다. 둘째, 그럼에도 공개 검증 절차는 여전히 제대로 작동하였다. 약점은 표준이 되기 전에 발견되었고, HAWK는 3라운드에서 철회되었다. 추가 서명 공모의 경과는 그림 04-7과 같다.

![추가 서명 공모의 경과. 2023-07 1라운드 40종, 2024-10 2라운드 14종, 2026-05 3라운드 9종, 2026-07 HAWK 철회 후 8종. 남은 8종은 FAEST, MAYO, MQOM, QR-UOV, SDitH, SNOVA, SQIsign, UOV이다.](/assets/img/posts/2026-12-18-pqc-04-onramp.svg){: width="860" height="300" }
_그림 04-7. 추가 서명 공모의 경과_

## 3.3 [이론] 한 계열에만 기대지 않는다: 알고리즘 다변화

현재 주력 표준인 ML-KEM과 ML-DSA는 모두 **격자** 계열이다. 만약 격자 문제 전체를 흔드는 공격이 나온다면 KEM과 서명이 동시에 위험해진다. 그래서 NIST는 **다른 수학 계열의 표준과 예비 표준**(해시 기반 SLH-DSA, 부호 기반 HQC)을 함께 마련하고 있다.

- KEM: ML-KEM(격자) + **HQC**(부호 기반)
- 서명: ML-DSA·FN-DSA(격자) + **SLH-DSA**(해시 기반). SLH-DSA는 해시 함수의 안전성만 가정하므로 가장 보수적인 선택이다.

비유하면 같은 회사의 자물쇠 두 개를 다는 것보다, 원리가 다른 회사의 자물쇠를 하나씩 준비해 두는 편이 안전하다는 것이다. 이 효과는 성질 04.1과 그림 04-8로 정리할 수 있다.

![서로 다른 수학 계열로 예비 표준을 두는 이유. ML-KEM(격자, 주 표준)과 HQC(오류정정 부호, 예비 표준)가 독립적이라고 가정하면 둘 다 깨질 확률은 각 확률의 곱(예: 0.01 곱하기 0.01은 0.0001)이 된다. 서명도 ML-DSA·FN-DSA(격자)와 SLH-DSA(해시)로 같은 전략을 쓴다.](/assets/img/posts/2026-12-18-pqc-04-diversify.svg){: width="860" height="300" }
_그림 04-8. 서로 다른 수학 계열로 예비 표준을 두는 이유(성질 04.1)_

> **[참고] 성질 04.1 (다변화의 효과)** 사건 $A$를 "격자 계열이 실용적으로 깨진다", 사건 $B$를 "부호 계열이 실용적으로 깨진다"라 하자. 둘 다 깨진다는 것은 갈아탈 대안이 남지 않는다는 뜻이다. 이때 (1) 항상 $P(A \cap B) \le \min\lbrace P(A), P(B)\rbrace$이고, (2) $A$와 $B$가 독립이면 $P(A \cap B) = P(A)\,P(B)$이다.
>
> **증명.** (1) $A\cap B$는 $A$에도, $B$에도 포함되므로 확률의 단조성에 의해 $P(A\cap B)\le P(A)$이고 $P(A\cap B)\le P(B)$이다. 즉 독립 여부와 관계없이, 대안이 모두 사라질 확률은 어느 한 계열이 깨질 확률보다 크지 않다.
>
> (2) $P(A)>0$이면 곱셈 정리에 의해 $P(A\cap B) = P(A)\,P(B \mid A)$이다. 여기서 $P(B\mid A)$는 $A$가 일어났다는 조건 아래 $B$의 확률이며, 두 사건이 **독립**이면 $P(B\mid A) = P(B)$이므로
>
> $$P(A \cap B) = P(A)\,P(B)$$
>
> 이다. $P(A)=0$이면 (1)에 의해 양변이 모두 0이다. $\blacksquare$
>
> 예를 들어 각각 1%라면 둘 다 깨질 확률은 0.01%이다. 여기서 확률은 각 계열이 깨질 가능성에 대한 주관적 평가이며, (2)는 독립성 가정에 기댄다. 두 계열이 비슷한 수학적 구조를 공유할수록 효과는 줄어든다. 그래서 **서로 가장 다른** 계열(격자와 부호, 격자와 해시)을 짝짓는 것이다.
{: .prompt-info }

---

# 4. 2026년 12월의 표준 지도

## 4.1 [이론] 공모 때의 이름과 표준 이름

공모에서 선정된 알고리즘은 다음과 같은 표준 문서가 되면서 이름이 바뀌었다.

> **정의 04.4 (연방 정보 처리 표준)** **연방 정보 처리 표준**(Federal Information Processing Standard, FIPS)은 NIST가 미국 연방 정부 기관의 정보 시스템에 적용하기 위해 제정하여 공포하는 표준이다.

표준 확정 전의 자료, 특히 2023년 8월 표준 초안이 공개되기 전의 자료를 읽을 때 가장 자주 혼동하는 부분이 이 이름이다. 공모 때의 이름과 표준 이름의 대응은 표 04-2와 같다.

**표 04-2.** 공모 때의 이름과 표준 이름(2026년 12월 기준)

| 공모 때의 이름 | 표준 이름 | 이름의 뜻 | 표준 문서 | 수학 계열 |
|---|---|---|---|---|
| CRYSTALS-Kyber | **ML-KEM** | Module-Lattice-based KEM(모듈 격자 기반 KEM) | **FIPS 203** (2024-08) | 격자 |
| CRYSTALS-Dilithium | **ML-DSA** | Module-Lattice-based Digital Signature Algorithm(모듈 격자 기반 전자서명) | **FIPS 204** (2024-08) | 격자 |
| SPHINCS+ | **SLH-DSA** | StateLess Hash-based DSA(무상태 해시 기반 서명) | **FIPS 205** (2024-08) | 해시 |
| Falcon | **FN-DSA** | FFT(고속 푸리에 변환) over NTRU-lattice DSA | **FIPS 206 예정** (초안 미공개) | 격자 |
| HQC | **HQC** (이름 유지) | Hamming Quasi-Cyclic | **FIPS 207 예정** (초안 미공개) | 부호 |

그림 04-9는 이 대응을 한눈에 보여 준다.

![공모 때의 이름과 표준 이름 대응도. CRYSTALS-Kyber는 ML-KEM(FIPS 203, 격자), CRYSTALS-Dilithium은 ML-DSA(FIPS 204, 격자), SPHINCS+는 SLH-DSA(FIPS 205, 해시), Falcon은 FN-DSA(FIPS 206 초안 미공개, 격자), HQC는 HQC(FIPS 207 예정, 초안 미공개, 부호)이다.](/assets/img/posts/2026-12-18-pqc-04-name-map.svg){: width="860" height="360" }
_그림 04-9. 공모 때의 이름과 표준 이름의 대응_

이름만 바뀐 것이 아니다. 표준화 과정에서 세부 알고리즘도 다듬어졌다. 예를 들어 Kyber에서 ML-KEM으로 넘어오면서 공유 비밀을 유도하는 마지막 단계가 단순해졌고, 캡슐화 때 난수 메시지를 한 번 더 해시하던 단계가 빠졌으며, 키 생성 입력에 파라미터 집합을 구분하는 영역 분리 바이트가 추가되었다. 또한 입력된 공개키와 비밀키가 올바른 형식인지 검사하는 절차가 들어갔다(FIPS 203 1.3절). 여기서 영역 분리는 다음 기법을 말한다.

> **정의 04.5 (영역 분리)** **영역 분리**(domain separation)는 같은 해시 함수를 여러 용도로 쓸 때, 용도마다 다른 고정 값(꼬리표)을 입력에 덧붙여 서로 다른 용도의 출력이 섞이지 않게 하는 기법이다.

다음 실습에서 이 작은 차이가 어떤 결과를 낳는지 확인한다.

## 4.2 [체험] Kyber와 ML-KEM은 같은가 (Windows)

`kyber-py` 패키지에는 3라운드 Kyber와 표준 ML-KEM이 모두 들어 있다. 같은 보안 수준(Kyber768, ML-KEM-768)의 두 구현으로 키를 만들고, 서로 섞어 써 본다.

```python
# kyber_vs_mlkem.py : round-3 Kyber768 vs standardized ML-KEM-768 (FIPS 203)
# Same parameters (k=3, q=3329) and same key sizes -> are they compatible?
from kyber_py.kyber import Kyber768
from kyber_py.ml_kem import ML_KEM_768

pk_k, sk_k = Kyber768.keygen()
ek_m, dk_m = ML_KEM_768.keygen()
print(f"Kyber768   : public key {len(pk_k)} B, secret key {len(sk_k)} B")
print(f"ML-KEM-768 : public key {len(ek_m)} B, secret key {len(dk_m)} B")

# each scheme works with itself
key_k, c_k = Kyber768.encaps(pk_k)
key_m, c_m = ML_KEM_768.encaps(ek_m)
print(f"ciphertext : Kyber {len(c_k)} B, ML-KEM {len(c_m)} B")
print(f"Kyber  encaps -> Kyber  decaps : same key = {Kyber768.decaps(sk_k, c_k) == key_k}")
print(f"ML-KEM encaps -> ML-KEM decaps : same key = {ML_KEM_768.decaps(dk_m, c_m) == key_m}")

# mixing them: Alice uses old Kyber code, Bob uses new ML-KEM code
key_x, c_x = Kyber768.encaps(ek_m)
print(f"Kyber  encaps -> ML-KEM decaps : same key = {ML_KEM_768.decaps(dk_m, c_x) == key_x}")
```

```powershell
# === Windows PowerShell ===
& $py kyber_vs_mlkem.py
```

```text
Kyber768   : public key 1184 B, secret key 2400 B
ML-KEM-768 : public key 1184 B, secret key 2400 B
ciphertext : Kyber 1088 B, ML-KEM 1088 B
Kyber  encaps -> Kyber  decaps : same key = True
ML-KEM encaps -> ML-KEM decaps : same key = True
Kyber  encaps -> ML-KEM decaps : same key = False
```

키와 암호문의 크기는 바이트 단위까지 똑같고, 각자 자기 자신과는 정상적으로 동작한다. 그러나 앨리스가 옛 Kyber 코드로 캡슐화하고 밥이 ML-KEM으로 역캡슐화하면 **서로 다른 키**를 얻는다(마지막 줄 `False`). 키는 실행할 때마다 새로 만들어지지만 이 세 줄의 `True`·`True`·`False`는 매번 같다. 이 경우 오류 메시지조차 나오지 않으므로, 실제 통신에서는 이후의 암호화 단계에서 원인을 알기 어려운 실패로 나타난다. 두 방식의 같은 점과 다른 점은 그림 04-10과 같다.

![Kyber(3라운드)에서 ML-KEM(FIPS 203)으로 바뀐 것. 같은 것은 파라미터 k=3과 q=3329, 공개키 1,184 B, 비밀키 2,400 B, 암호문 1,088 B, 공유 비밀 32 B이다. 바뀐 것은 공유 비밀의 유도 방식, 메시지 해시 단계와 영역 분리 바이트, 입력 키 검사 절차이다. 크기가 같아도 서로 호환되지 않으므로 제품을 고를 때 이름이 아니라 표준 문서 번호를 확인해야 한다.](/assets/img/posts/2026-12-18-pqc-04-kyber-mlkem.svg){: width="860" height="330" }
_그림 04-10. Kyber에서 ML-KEM으로 바뀐 것_

따라서 제품이나 라이브러리가 "Kyber를 지원한다"고 할 때는 그것이 **FIPS 203 ML-KEM**인지, 표준 이전의 초안 구현인지를 반드시 확인해야 한다.

## 4.3 [이론] 수학 계열 지도와 남은 후보

2026년 12월 현재의 상황을 수학 계열별로 정리하면 그림 04-11과 같다.

![양자내성암호의 수학 계열 지도(2026-12). 격자 계열은 ML-KEM과 ML-DSA가 표준, FN-DSA는 초안 전, HAWK는 철회. 해시 계열은 SLH-DSA가 표준이고 LMS와 XMSS가 상태형 표준. 부호 계열은 HQC가 선정되었으나 초안 전이며, Classic McEliece(ISO 표준)와 BIKE가 있다. 다변수 계열은 Rainbow가 붕괴하였고 UOV, MAYO, SNOVA, QR-UOV가 추가 공모에 남아 있다. 아이소제니 계열은 SIKE가 붕괴하였고 SQIsign이 추가 공모에 남아 있다.](/assets/img/posts/2026-12-18-pqc-04-families.svg){: width="860" height="440" }
_그림 04-11. 양자내성암호의 수학 계열 지도(2026년 12월)_

- **격자**: 키와 서명이 비교적 작고 빠르다. 현재의 주력이다(05~08편).
- **해시**: 가장 보수적이지만 서명이 크다. 무상태형 SLH-DSA와, 서명할 때마다 상태(사용한 키 번호)를 기록해야 하는 상태형 LMS·XMSS(NIST SP 800-208)가 있다(09편).
- **부호**: 오래 검증되었지만 공개키가 크다. Classic McEliece는 NIST에서는 선정되지 않았으나 국제표준 ISO/IEC 18033-2 추록 2(Amd 2:2026)에 포함되었다(10편).
- **다변수·아이소제니**: Rainbow의 바탕이었던 UOV(1999)와 그 변형 MAYO·SNOVA·QR-UOV, 그리고 아이소제니 서명 SQIsign이 추가 서명 공모에서 검증받고 있다. 이 밖에 영지식 증명 방식으로 서명을 만드는 FAEST(대칭키 AES 기반), MQOM(다변수), SDitH(부호)도 남아 있다.

## 4.4 [이론] 표준의 세 층과 한국의 표준화

알고리즘이 FIPS로 확정되었다고 바로 쓸 수 있는 것은 아니다. 실제로 쓰이려면 세 층의 표준과 구현이 모두 갖추어져야 한다(그림 04-12).

1. **알고리즘 표준**: NIST의 FIPS 203·204·205, 특별 간행물(Special Publication, SP)인 상태형 서명 SP 800-208, KEM 사용 권고 SP 800-227 등
2. **프로토콜 표준**: 국제 인터넷 표준화 기구(Internet Engineering Task Force, IETF)가 발행하는 표준 문서인 **RFC**(Request for Comments). TLS 하이브리드 키 설정(RFC 10024), SSH(RFC 10042), X.509 인증서(RFC 9881·9909·9935), 복합 서명(RFC 10073) 등
3. **제품·서비스**: OpenSSL 3.5, OpenSSH 10, 주요 브라우저, CDN 등

그 아래에는 언제까지 무엇을 바꿀지 정하는 **전환 일정과 정책**이 놓인다. NIST IR 8547(2026-10 최종)은 기존 공개키 암호를 2030년 이후 사용 비권고(deprecated), 2035년 이후 금지(disallowed)하는 일정을 제시하였다(15·16편).

![표준의 세 층. 아래부터 전환 일정·정책(NIST IR 8547, 국정원 기준 초안, 민간 가이드 초안), 알고리즘 표준(FIPS 203·204·205, SP 800-208, SP 800-227), 프로토콜 표준(TLS RFC 10024, SSH RFC 10042, X.509 RFC 9881·9909·9935, 복합 서명 RFC 10073), 제품·서비스(OpenSSL 3.5, OpenSSH 10, Chrome 131 이후, Firefox, Cloudflare)가 쌓여 있다.](/assets/img/posts/2026-12-18-pqc-04-stack.svg){: width="860" height="400" }
_그림 04-12. 알고리즘·프로토콜·제품의 세 층과 전환 정책_

한국도 독자적인 표준화를 진행해 왔다. 2021년 말 공고하여 2022년부터 평가한 **한국형 양자내성암호 공모**(Korean Post-Quantum Cryptography, KpqC)는 2025년 1월 서명 HAETAE·AIMer, KEM SMAUG-T·NTRU+의 4종을 최종 선정하였다. 또한 국가·공공기관에 납품하는 암호모듈을 검증하는 **암호모듈 검증제도**(Korea Cryptographic Module Validation Program, KCMVP)는 2026년 9월 PQC 검증 정책을 공개하였다. 국제 표준(ML-KEM·ML-DSA·SLH-DSA)과 KpqC 알고리즘을 함께 후보로 두고, KEM부터 2027년 1월 검증 대상 선정, 2028년 1월 검증 시행(하이브리드 구현 필수), 2029년 1월 암호모듈의 PQC KEM 탑재 의무화로 이어지는 일정이다(그림 04-13). 이 일정은 언론 보도와 국가정보원·국가보안기술연구소의 「PQC 전환 가이드북」 초안(2026년 11월)에 근거하며, 확정 문서가 나오면 다시 확인해야 한다.

![한국의 양자내성암호 표준화와 검증 제도. KpqC 공모(2021~2025-01)는 서명 HAETAE와 AIMer, KEM SMAUG-T와 NTRU+를 선정하였다. KCMVP PQC 검증 정책(2026-09)은 KEM 후보로 ML-KEM, NTRU+, SMAUG-T를, 서명 후보로 ML-DSA, SLH-DSA, HAETAE, AIMer를 둔다. KEM은 2027-01 검증대상 선정, 2028-01 검증 시행(하이브리드 필수), 2029-01 PQC KEM 탑재 의무로 이어진다.](/assets/img/posts/2026-12-18-pqc-04-korea.svg){: width="860" height="330" }
_그림 04-13. 한국의 양자내성암호 표준화와 검증 제도_

---

# 5. 내 OpenSSL은 어디까지 와 있나

## 5.1 [체험] `openssl list`로 PQC 알고리즘 확인 (Ubuntu 26.04 / 24.04)

같은 명령을 두 서버에서 실행하여, OpenSSL 버전에 따라 지원하는 알고리즘이 어떻게 다른지 비교한다.

```bash
# === Ubuntu 26.04 ===
openssl version
openssl list -kem-algorithms | grep -i -E "ml-kem|mlkem|kyber"
openssl list -signature-algorithms | grep -i -E "ml-dsa|slh-dsa"
openssl list -signature-algorithms | grep -c -i -E "ml-dsa|slh-dsa"
openssl list -tls-groups | tr ':' '\n' | grep -i -E "mlkem|kyber"
```

```text
OpenSSL 3.5.5 27 Jan 2026 (Library: OpenSSL 3.5.5 27 Jan 2026)
  { 2.16.840.1.101.3.4.4.1, id-alg-ml-kem-512, ML-KEM-512, MLKEM512 } @ default
  { 2.16.840.1.101.3.4.4.2, id-alg-ml-kem-768, ML-KEM-768, MLKEM768 } @ default
  { 2.16.840.1.101.3.4.4.3, id-alg-ml-kem-1024, ML-KEM-1024, MLKEM1024 } @ default
  X25519MLKEM768 @ default
  X448MLKEM1024 @ default
  SecP256r1MLKEM768 @ default
  SecP384r1MLKEM1024 @ default
  { 2.16.840.1.101.3.4.3.17, id-ml-dsa-44, ML-DSA-44, MLDSA44 } @ default
  { 2.16.840.1.101.3.4.3.18, id-ml-dsa-65, ML-DSA-65, MLDSA65 } @ default
  { 2.16.840.1.101.3.4.3.19, id-ml-dsa-87, ML-DSA-87, MLDSA87 } @ default
  { 2.16.840.1.101.3.4.3.20, id-slh-dsa-sha2-128s, SLH-DSA-SHA2-128s } @ default
  { 2.16.840.1.101.3.4.3.21, id-slh-dsa-sha2-128f, SLH-DSA-SHA2-128f } @ default
  { 2.16.840.1.101.3.4.3.22, id-slh-dsa-sha2-192s, SLH-DSA-SHA2-192s } @ default
  { 2.16.840.1.101.3.4.3.23, id-slh-dsa-sha2-192f, SLH-DSA-SHA2-192f } @ default
  { 2.16.840.1.101.3.4.3.24, id-slh-dsa-sha2-256s, SLH-DSA-SHA2-256s } @ default
  { 2.16.840.1.101.3.4.3.25, id-slh-dsa-sha2-256f, SLH-DSA-SHA2-256f } @ default
  { 2.16.840.1.101.3.4.3.26, id-slh-dsa-shake-128s, SLH-DSA-SHAKE-128s } @ default
  { 2.16.840.1.101.3.4.3.27, id-slh-dsa-shake-128f, SLH-DSA-SHAKE-128f } @ default
  { 2.16.840.1.101.3.4.3.28, id-slh-dsa-shake-192s, SLH-DSA-SHAKE-192s } @ default
  { 2.16.840.1.101.3.4.3.29, id-slh-dsa-shake-192f, SLH-DSA-SHAKE-192f } @ default
  { 2.16.840.1.101.3.4.3.30, id-slh-dsa-shake-256s, SLH-DSA-SHAKE-256s } @ default
  { 2.16.840.1.101.3.4.3.31, id-slh-dsa-shake-256f, SLH-DSA-SHAKE-256f } @ default
15
MLKEM512
MLKEM768
MLKEM1024
SecP256r1MLKEM768
X25519MLKEM768
SecP384r1MLKEM1024
```

OpenSSL 3.5는 FIPS 203의 ML-KEM 3종, FIPS 204의 ML-DSA 3종, FIPS 205의 SLH-DSA 12종을 기본 공급자(default provider), 즉 OpenSSL에 기본으로 들어 있는 알고리즘 구현 묶음에서 바로 제공한다. KEM 목록의 `X25519MLKEM768` 등은 기존 타원곡선과 ML-KEM을 결합한 **하이브리드**(hybrid) 방식이며, 마지막 목록은 TLS 키 설정에 쓸 수 있는 그룹이다(12편). `X448MLKEM1024`는 KEM으로는 있지만 TLS 그룹 번호가 정해지지 않아 마지막 목록에는 없다. FN-DSA와 HQC는 아직 표준 문서가 없으므로 목록에 없다.

각 줄의 `2.16.840.1.101.3.4…`는 **객체 식별자**(Object Identifier, OID)이다. 인증서나 키 파일 안에서 "이 키는 어떤 알고리즘인가"를 나타내는 전 세계 공통 번호로, 주소처럼 앞에서부터 기관과 분류를 좁혀 간다(그림 04-14).

![openssl list 출력의 객체 식별자 읽기. 2.16.840.1.101.3.4는 미국(840), 정부(101), NIST 알고리즘을 뜻한다. 그 아래 .4.4.1~.4.4.3은 KEM ML-KEM-512, 768, 1024이고, .4.3.17~.4.3.31은 서명 ML-DSA 3종(17~19)과 SLH-DSA 12종(20~31)이다. X25519MLKEM768 같은 하이브리드는 OID 없이 이름만 표시되며 TLS 그룹 번호(0x11EC)로 식별한다.](/assets/img/posts/2026-12-18-pqc-04-oid.svg){: width="860" height="330" }
_그림 04-14. 객체 식별자(OID) 읽기_

이제 레거시 서버에서 같은 내용을 확인한다.

```bash
# === Ubuntu 24.04 ===
openssl version
openssl list -kem-algorithms
openssl list -signature-algorithms | grep -c -i -E "ml-dsa|slh-dsa"
openssl list -tls-groups
```

```text
OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024)
  { 1.2.840.113549.1.1.1, 2.5.8.1.1, RSA, rsaEncryption } @ default
0
list: Unknown option: -tls-groups
list: Use -help for summary.
```

기본 상태의 OpenSSL 3.0.13에는 KEM으로 RSA 하나만 있고, PQC 서명은 0개이며, TLS 그룹 목록을 보는 옵션조차 없다. 같은 Ubuntu라도 **OpenSSL 버전**에 따라 PQC 지원 여부가 완전히 갈린다. 운영 중인 서버의 PQC 준비 상태를 점검할 때 가장 먼저 확인할 항목이 바로 이것이다(14편 암호자산 식별). OpenSSL 3.0에도 외부 공급자(oqs-provider 등)를 추가하면 PQC를 쓸 수 있지만, 표준 패키지 상태에서는 지원하지 않는다.

## 5.2 [체험] 옛 이름과 새 이름으로 TLS 접속해 보기 (Ubuntu 26.04)

2023~2024년의 브라우저는 표준 확정 전의 초안 Kyber를 이용한 하이브리드 그룹 `X25519Kyber768Draft00`(TLS 그룹 번호 0x6399)을 썼다. 표준 확정 뒤에는 `X25519MLKEM768`(0x11EC)로 바뀌었다(Chrome은 131부터). 인터넷에 연결된 상태에서 Cloudflare 웹 서버에 두 이름으로 접속해 본다.

```bash
# === Ubuntu 26.04 ===
echo | timeout 5 openssl s_client -connect www.cloudflare.com:443 -groups X25519Kyber768Draft00 -brief 2>&1 | head -3
echo | timeout 8 openssl s_client -connect www.cloudflare.com:443 -groups X25519MLKEM768 -brief 2>&1 | grep -E "group|Protocol"
```

```text
Call to SSL_CONF_cmd(-groups, X25519Kyber768Draft00) failed
Protocol version: TLSv1.3
Negotiated TLS1.3 group: X25519MLKEM768
```

옛 이름은 OpenSSL 3.5가 아예 알지 못하므로 설정 단계에서 실패하였고(그림 04-15), 새 이름으로는 TLS 1.3 접속이 성립하여 `X25519MLKEM768` 그룹으로 키를 설정하였다. 같은 새 이름을 레거시 서버에서 지정해 본다.

```bash
# === Ubuntu 24.04 ===
echo | timeout 5 openssl s_client -connect www.cloudflare.com:443 -groups X25519MLKEM768 -brief 2>&1 | head -2
```

```text
Call to SSL_CONF_cmd(-groups, X25519MLKEM768) failed
40D7580812740000:error:0A080106:SSL routines:gid_cb:passed invalid argument:../ssl/t1_lib.c:750:group 'X25519MLKEM768' cannot be set
```

OpenSSL 3.0.13은 이 그룹 이름을 모르므로 접속을 시작하기도 전에 실패한다. 오류 줄 앞의 16진수는 실행할 때마다 달라진다.

![같은 하이브리드 Kyber라도 표준 전후로 번호가 다르다. 왼쪽 X25519Kyber768Draft00은 TLS 그룹 번호 0x6399(25497), 표준 전 Kyber 초안 기반의 시험용으로 Chrome 124에서 기본이었다가 폐기되었다. 오른쪽 X25519MLKEM768은 0x11EC(4588), FIPS 203 ML-KEM 기반으로 RFC 10024에 정의되며 Chrome 131 이후와 OpenSSL 3.5의 기본이다.](/assets/img/posts/2026-12-18-pqc-04-codepoint.svg){: width="860" height="300" }
_그림 04-15. 표준 전후의 하이브리드 TLS 그룹 번호_

초안 기반 구현을 도입했던 시스템은 "우리는 이미 PQC를 쓰고 있다"고 착각하기 쉽다. 그러나 초안 Kyber는 표준 ML-KEM과 호환되지 않으므로(4.2절), 표준 기반 구현으로 **다시 전환**해야 한다.

## 5.3 [체험] 2023년 자료를 2026년 기준으로 고쳐 읽기

인터넷에는 표준 확정 이전에 쓰인 PQC 자료가 많다. 아래는 2023년 무렵 자료에서 흔히 볼 수 있는 문장이다. 첫 문장은 고쳐 쓴 예시이며, 나머지는 이 편에서 배운 내용으로 직접 고쳐 써 본다.

**예시.** "NIST는 CRYSTALS-Kyber를 표준 KEM으로 선정하였다."
→ "CRYSTALS-Kyber는 **ML-KEM**이라는 이름으로 **FIPS 203**(2024-08-13 최종)이 되었다. 표준 과정에서 세부 알고리즘이 바뀌어 옛 Kyber 구현과는 호환되지 않는다."

**표 04-3.** 고쳐 읽기 연습

| 번호 | 2023년 무렵의 문장 | 2026년 12월 기준으로 고쳐 쓰기 |
|---|---|---|
| 1 | SPHINCS+는 해시 기반 서명 표준 후보이다. | |
| 2 | Falcon 표준은 2024년에 발표될 예정이다. | |
| 3 | 4라운드 KEM 후보는 BIKE, Classic McEliece, HQC, SIKE이다. | |
| 4 | Chrome은 X25519Kyber768로 양자내성 키 설정을 지원한다. | |
| 5 | 추가 서명 공모 1라운드에 40종이 경쟁하고 있다. | |

<details markdown="1">
<summary>고쳐 쓴 예시 답안 보기</summary>

1. SPHINCS+는 **SLH-DSA**라는 이름으로 **FIPS 205**(2024-08-13 최종)가 되었다.
2. Falcon은 **FN-DSA**(FIPS 206 예정)라는 이름으로 표준화 중이지만, 2026년 12월 현재 초안도 공개되지 않았다.
3. SIKE는 2022년 7월 고전 컴퓨터 공격으로 깨져 탈락하였고, 2025년 3월 **HQC**가 예비 KEM으로 선정되었다. BIKE는 선정되지 않았고, Classic McEliece도 선정되지 않았다. NIST는 그 이유로 관심의 제한, 표준이 늘어나는 데 따른 복잡성, ISO 표준과 호환되지 않는 표준이 생길 위험을 들었으며, 이후 ISO 표준을 바탕으로 한 표준을 검토할 수 있다고 하였다(NIST IR 8545). Classic McEliece는 ISO/IEC 18033-2 추록 2(2026)에 포함되었다(10편).
4. Chrome은 131부터 표준 기반의 **X25519MLKEM768**(0x11EC)을 쓰며, 초안 기반 X25519Kyber768(0x6399)은 폐기되었다.
5. 2026년 5월 3라운드에 9종이 올랐고, 7월 HAWK가 철회되어 **8종**이 남았다.

</details>

---

# 6. 요약

- 현재의 공개키 암호(RSA·디피-헬만·ECC)는 같은 수학적 뿌리를 가져, 충분히 큰 양자컴퓨터가 나오면 쇼어 알고리즘에 한꺼번에 무너질 수 있다. 반면 양자내성암호의 뿌리(부호 1978, 해시 1979, 격자 1996·2005)는 수십 년 동안 분석되어 왔다.
- NIST는 2016년부터 공개 공모로 표준을 정하였다. 82개 제출에서 Kyber·Dilithium·Falcon·SPHINCS+(2022)와 HQC(2025)가 선정되었고, 2024년 8월 13일 FIPS 203·204·205가 확정되었다.
- 보안 범주는 대칭 암호 공격과 비교하여 강도를 정의한다. 생일 경계에 의해 $n$비트 해시의 충돌 탐색은 약 $2^{n/2}$번이 들며, 비트 수를 늘려 가며 실측한 시도 횟수도 이 규모로 커졌다(32비트에서 9만 번 남짓).
- Rainbow(2022-02)와 SIKE(2022-07)는 고전 컴퓨터로, HAWK(2026-07)는 AI가 찾은 구조적 약점으로 탈락하였다. 이런 위험 때문에 서로 다른 수학 계열(격자 + 부호, 격자 + 해시)의 표준을 함께 둔다.
- 옛 Kyber와 표준 ML-KEM은 크기가 같지만 호환되지 않는다. 제품을 고를 때는 이름이 아니라 **표준 문서 번호**를 확인한다.
- OpenSSL 3.5는 ML-KEM·ML-DSA·SLH-DSA와 하이브리드 TLS 그룹을 기본 제공하지만, OpenSSL 3.0은 기본 상태에서 PQC를 지원하지 않는다.
- 다음 05편에서는 주력 표준 ML-KEM·ML-DSA의 토대인 **격자와 LWE 문제**를 그림과 실습으로 이해한다.

---

# 확인 문제

> **문제 1.** NIST가 PQC 표준을 공개 공모로 정한 가장 중요한 이유는?  
> ① 알고리즘의 설계를 비밀로 유지하기 위해  
> ② 전 세계 연구자가 오랫동안 공격해 보게 하여 살아남은 것을 고르기 위해  
> ③ 미국 기업의 알고리즘만 선정하기 위해  
> ④ 양자컴퓨터 제조사의 의견을 반영하기 위해
{: .prompt-tip }

**정답:** **②** 공개 공모는 케르크호프스의 원리에 따라 설계를 공개하고 수년간의 공개 분석을 거쳐 표준을 정하는 방식이다. Rainbow와 SIKE의 약점도 이 과정에서 표준이 되기 전에 발견되었다(2.1절, 3.1절).

> **문제 2.** 공모 때의 이름과 표준 이름의 짝으로 **옳지 않은** 것은?  
> ① CRYSTALS-Kyber — ML-KEM  
> ② CRYSTALS-Dilithium — ML-DSA  
> ③ SPHINCS+ — SLH-DSA  
> ④ Falcon — HQC
{: .prompt-tip }

**정답:** **④** Falcon의 표준 이름은 FN-DSA(FIPS 206 예정)이다. HQC는 부호 기반 KEM으로, 2025년 3월 선정되었으며 이름이 그대로 유지된다(4.1절).

> **문제 3.** 보안 범주 4의 기준인 SHA-384 충돌 탐색에 드는 고전 컴퓨터의 계산량에 가장 가까운 것은?  
> ① 약 $2^{96}$번  
> ② 약 $2^{192}$번  
> ③ 약 $2^{384}$번  
> ④ 약 $2^{768}$번
{: .prompt-tip }

**정답:** **②** 생일 경계에 의해 출력이 384비트인 해시의 충돌 탐색에는 약 $2^{384/2} = 2^{192}$번이 든다. 이는 AES-192 키 탐색(범주 3)과 같은 급이며, $2^{384}$번은 특정 값을 찾는 역상 탐색에 필요한 양이다(2.2절, 2.3절).

> **문제 4.** NIST 보안 범주 2의 기준이 되는 공격은?  
> ① AES-128 키 전수 탐색  
> ② SHA-256 충돌 탐색  
> ③ AES-192 키 전수 탐색  
> ④ RSA-2048 인수분해
{: .prompt-tip }

**정답:** **②** 범주 1·3·5는 AES-128·192·256 키 탐색, 범주 2·4는 SHA-256·SHA-384 충돌 탐색을 기준으로 한다. ML-DSA-44가 범주 2에 해당한다(2.2절).

> **문제 5.** Rainbow와 SIKE의 탈락에 대한 설명으로 **옳은** 것은?  
> ① 두 알고리즘 모두 양자컴퓨터로 공격되었다  
> ② 두 알고리즘 모두 1라운드에서 탈락하였다  
> ③ 두 알고리즘 모두 고전 컴퓨터로 수행 가능한 새로운 수학적 공격으로 깨졌다  
> ④ 두 알고리즘 모두 격자 기반이다
{: .prompt-tip }

**정답:** **③** Rainbow(다변수, 3라운드 최종 후보)는 노트북으로 주말 동안, SIKE(아이소제니, 4라운드 후보)는 단일 코어로 약 1시간 만에 깨졌다. 양자내성암호는 고전 컴퓨터의 공격도 견뎌야 한다(3.1절).

> **문제 6.** 앨리스가 3라운드 Kyber768 코드로 캡슐화하고, 밥이 FIPS 203 ML-KEM-768 코드로 역캡슐화하면 어떻게 되는가?  
> ① 공개키 크기가 달라 캡슐화가 시작되지 않는다  
> ② 같은 공유 비밀을 얻는다  
> ③ 오류 없이 실행되지만 서로 다른 공유 비밀을 얻는다  
> ④ 밥의 컴퓨터에서 항상 예외가 발생한다
{: .prompt-tip }

**정답:** **③** 키와 암호문 크기는 같지만 공유 비밀의 유도 방식 등이 달라 서로 다른 키가 나온다. 오류 메시지가 없으므로 원인을 찾기 어렵다(4.2절).

> **문제 7.** Ubuntu 24.04의 기본 OpenSSL(3.0.13)에 대한 설명으로 **옳은** 것은?  
> ① ML-KEM과 ML-DSA를 기본 제공한다  
> ② `X25519MLKEM768` 그룹으로 TLS 접속을 할 수 있다  
> ③ PQC 서명 알고리즘을 제공하지 않으며, 하이브리드 그룹도 설정할 수 없다  
> ④ FN-DSA만 제공한다
{: .prompt-tip }

**정답:** **③** 실측 결과 PQC 서명은 0개였고, `X25519MLKEM768` 그룹은 설정 단계에서 오류가 났다. 기본 상태에서 PQC를 쓰려면 OpenSSL 3.5 이상이 필요하다(5.1절, 5.2절).

---

# 핵심 용어

| 용어 | 영문 | 뜻 |
|---|---|---|
| 공개 공모 | open competition | 설계를 공개한 후보를 여러 해 공개 분석하여 표준을 정하는 방식(정의 04.1) |
| 케르크호프스의 원리 | Kerckhoffs's principle | 키 외의 모든 것이 공개되어도 안전해야 한다는 원칙(정의 04.2) |
| 보안 범주 | security category | AES 키 탐색·해시 충돌 탐색을 기준으로 정한 NIST의 강도 단계 1~5(정의 04.3) |
| 생일 경계 | birthday bound | $n$비트 해시의 충돌이 약 $2^{n/2}$번의 계산으로 생긴다는 경계(01편 정리 01.2) |
| 충돌 탐색 | collision search | 해시값이 같은 서로 다른 두 입력을 찾는 일 |
| 역상 탐색 | preimage search | 주어진 해시값을 갖는 입력을 찾는 일 |
| 최종 후보·대체 후보 | finalist, alternate | NIST 3라운드에서 표준 후보로 우선 검토한 알고리즘과 예비로 검토한 알고리즘 |
| 추가 서명 공모 | on-ramp (additional signatures) | 격자가 아닌 계열의 짧은 서명을 찾기 위해 2022년 시작한 NIST 공모 |
| 다변수 암호 | multivariate cryptography | 다변수 2차 연립방정식을 푸는 어려움에 기반한 암호 |
| 아이소제니 기반 암호 | isogeny-based cryptography | 타원곡선 사이의 사상(아이소제니)을 찾는 어려움에 기반한 암호 |
| 자기동형 | automorphism | 구조(여기서는 격자)를 자기 자신으로 옮기는 대칭 |
| 알고리즘 다변화 | algorithm diversity | 서로 다른 수학 계열의 표준을 함께 두어 한 계열의 붕괴에 대비하는 전략(성질 04.1) |
| 연방 정보 처리 표준 | Federal Information Processing Standard, FIPS | NIST가 미국 연방 정보 시스템용으로 공포하는 표준(정의 04.4) |
| 영역 분리 | domain separation | 용도마다 다른 꼬리표를 입력에 붙여 해시 출력이 섞이지 않게 하는 기법(정의 04.5) |
| 상태형 서명 | stateful signature | 서명할 때마다 사용한 키 번호 등 상태를 기록해야 하는 서명(LMS·XMSS, 09편) |
| 암호모듈 검증제도 | Korea Cryptographic Module Validation Program, KCMVP | 국가·공공기관에 납품하는 암호모듈을 검증하는 한국의 제도 |

# 참고문헌

1. A. Kerckhoffs, "La cryptographie militaire," *Journal des sciences militaires*, 1883.
2. R. J. McEliece, "A Public-Key Cryptosystem Based on Algebraic Coding Theory," *DSN Progress Report* 42-44, 1978.
3. M. Ajtai, "Generating Hard Instances of Lattice Problems," *Proceedings of the 28th Annual ACM Symposium on Theory of Computing*, 1996.
4. O. Regev, "On Lattices, Learning with Errors, Random Linear Codes, and Cryptography," *Proceedings of the 37th Annual ACM Symposium on Theory of Computing*, 2005.
5. L. Chen 외, *NIST IR 8105: Report on Post-Quantum Cryptography*, NIST, 2016.
6. NIST, *Submission Requirements and Evaluation Criteria for the Post-Quantum Cryptography Standardization Process*, 2016.
7. W. Beullens, "Breaking Rainbow Takes a Weekend on a Laptop," *CRYPTO 2022*, 2022.
8. W. Castryck, T. Decru, "An Efficient Key Recovery Attack on SIDH," *EUROCRYPT 2023*, 2023.
9. NIST, *FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard*, 2024.
10. NIST, *FIPS 204: Module-Lattice-Based Digital Signature Standard*, 2024.
11. NIST, *FIPS 205: Stateless Hash-Based Digital Signature Standard*, 2024.
12. NIST, *SP 800-208: Recommendation for Stateful Hash-Based Signature Schemes*, 2020.
13. NIST, *SP 800-227: Recommendations for Key-Encapsulation Mechanisms*, 2025.
14. NIST, *IR 8547: Transition to Post-Quantum Cryptography Standards*, 2026.
15. NIST, *IR 8545: Status Report on the Fourth Round of the NIST Post-Quantum Cryptography Standardization Process*, 2025.
16. Anthropic, "Discovering cryptographic weaknesses with Claude," 2026 (관련 논문: IACR ePrint 2026/1593).
17. ISO/IEC, *ISO/IEC 18033-2:2006/Amd 2:2026, Information technology — Encryption algorithms — Part 2: Asymmetric ciphers, Amendment 2*, 2026.
18. IETF, *RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3*, 2026.
19. 국가정보원·국가보안기술연구소, 「PQC 전환 가이드북」(초안), 2026.
20. R. C. Merkle, *Secrecy, Authentication, and Public Key Systems*, Ph.D. thesis, Stanford University, 1979.
21. J. Hoffstein, J. Pipher, J. H. Silverman, "NTRU: A Ring-Based Public Key Cryptosystem," *ANTS-III*, LNCS 1423, 1998.
22. N. Koblitz, "Elliptic Curve Cryptosystems," *Mathematics of Computation* 48, 1987. / V. S. Miller, "Use of Elliptic Curves in Cryptography," *CRYPTO '85*, LNCS 218, 1986.
23. IETF, *RFC 10042: Post-Quantum/Traditional Hybrid Key Exchange with the Module-Lattice-Based Key-Encapsulation Mechanism for Use in SSH*, 2026.
24. IETF, *RFC 9881*(X.509의 ML-DSA 알고리즘 식별자, 2025), *RFC 9909*(SLH-DSA, 2025), *RFC 9935*(ML-KEM, 2026), *RFC 10073*(복합 ML-DSA, 2026).
25. 한국형 양자내성암호 연구단, KpqC 공모 최종 결과 발표, 2025년 1월. / 국가정보원, KCMVP 양자내성암호 검증 정책, 2026년 9월.
26. NIST, *NIST IR 8610*(추가 서명 공모 2라운드 현황 보고서, 3라운드 후보 9종 발표), 2026년 5월.
