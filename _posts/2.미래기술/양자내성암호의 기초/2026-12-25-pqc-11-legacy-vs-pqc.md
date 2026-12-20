---
title: "[양자내성암호의 기초] 11. 레거시 암호와 PQC 실측 비교 — 크기·속도·네트워크·구현 위험"
date: 2026-12-25 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - 성능 비교
  - openssl speed
  - ML-KEM
  - ML-DSA
  - TLS 1.3
  - MTU
math: true
mermaid: false
---

> 05~10편에서 양자내성암호(PQC) 알고리즘의 원리를 하나씩 살펴보았다. 3부 '전환의 기술 체험'을 시작하는 이 편에서는 지금 쓰는 RSA·타원곡선 암호(레거시 암호)와 PQC를 **같은 컴퓨터, 같은 OpenSSL**에서 직접 재어 비교한다. 비교의 축은 크기, 속도, 구현 위험의 세 가지이며, 크기가 네트워크에 미치는 영향은 따로 계산한다. 측정 결과를 표와 그래프로 정리하면 'PQC로 바꾸는 부담이 실제로 어디에 있는가'라는 물음에 대한 답이 드러난다.
{: .prompt-info }

## 학습 목표

이 편을 마치면 다음을 할 수 있다.

1. PQC 전환이 TLS 1.3 핸드셰이크에 미치는 영향을 핸드셰이크에 실리는 네 가지 공개키 암호 값으로 설명할 수 있다.
2. OpenSSL로 레거시 암호와 PQC의 공개키·개인키·암호문·서명 크기를 측정하고 비교할 수 있다.
3. `openssl speed`로 연산 처리량을 측정하고, RSA 서명과 검증의 속도 차이를 제곱-곱셈의 곱셈 횟수로 설명할 수 있다.
4. MTU, MSS, 초기 혼잡 윈도의 개념으로 큰 키와 서명이 핸드셰이크의 패킷 수와 왕복 수에 미치는 영향을 계산할 수 있다.
5. PQC 구현의 위험 요인(부채널, 복호 실패, 미성숙한 코드, 호환성)을 열거하고 대응 방안을 제시할 수 있다.

---

## 0. 실습 환경

**표 11-1.** 실습 환경

| 장비 | 주소 | 이 편에서 하는 일 |
|---|---|---|
| Ubuntu 26.04 LTS | `192.168.0.31` | 키·암호문·서명 크기 측정, `openssl speed` 속도 측정 |
| Ubuntu 24.04 LTS | `192.168.0.30` | 레거시 서버에서 같은 측정, PQC 미지원 확인 |
| Windows 호스트 | — | TLS 핸드셰이크 바이트 계산, 측정값으로 그래프 그리기 |

Ubuntu 두 대에는 각각 `~/pqc/11` 폴더를, Windows에는 `$HOME\pqc\11` 폴더를 만들어 실습 파일을 저장한다.

> **스크립트 블록의 사용법.** 둘째 줄이 `# 이름.sh : 설명`인 bash 코드 블록은 파일로 저장하여 실행하는 스크립트이다. 해당 장비에서 `nano 이름.sh`로 편집기를 열고 블록 전체를 붙여 넣은 뒤 `Ctrl+O`, `Enter`, `Ctrl+X`로 저장하고 `bash 이름.sh`로 실행한다. 첫 줄이 `# 이름.py : 설명`인 Python 블록은 00편 2.3절과 같은 방법으로 메모장에 붙여 넣어 Windows의 실습 폴더에 저장한다. 새 터미널을 열었다면 먼저 `cd ~/pqc/11`(Windows는 `cd $HOME\pqc\11`)로 실습 폴더로 이동한다.
{: .prompt-info }

```bash
# === Ubuntu 26.04 ===
mkdir -p ~/pqc/11 && cd ~/pqc/11
```

```powershell
# === Windows PowerShell ===
$py = "$HOME\pqc-venv\Scripts\python.exe"
mkdir $HOME\pqc\11 -Force; cd $HOME\pqc\11
```

---

# 1. 무엇을 비교하는가

## 1.1 [이론] 비교의 세 축

새 암호 알고리즘이 수학적으로 안전하다고 해서 곧바로 쓸 수 있는 것은 아니다. 실제 시스템에 넣으려면 다음 물음에 답해야 한다.

- **크기**: 공개키, 암호문, 서명, 인증서가 몇 바이트인가. 이 값들은 네트워크로 오가고 저장 장치에 쌓인다.
- **속도**: 키 생성, 캡슐화·역캡슐화, 서명·검증을 1초에 몇 번 할 수 있는가. 서버 하나가 감당하는 연결 수가 여기서 정해진다.
- **구현 위험**: 새 코드에 부채널 누출이나 버그는 없는가. 오래된 네트워크 장비와 함께 동작하는가.

크기는 다시 네트워크를 거쳐 지연 시간(latency)으로 바뀐다. 따라서 이 편은 크기(2절), 속도(3절), 네트워크(4절), 구현 위험(5절) 순서로 비교하고, 6절에서 측정값을 그래프로 정리한다. 그림 11-1은 이 구성을 보여 준다.

![레거시 암호와 PQC를 비교하는 세 축. ① 크기는 공개키·암호문·서명·인증서처럼 네트워크로 오가는 바이트 수로 2절 sizes.sh에서 잰다. ② 속도는 초당 키 생성·캡슐화·서명·검증 횟수로 서버 CPU가 감당할 연결 수를 정하며 3절 speed.sh에서 잰다. ③ 구현 위험은 부채널·복호 실패·검증 안 된 새 코드, 중간 장비와의 호환성으로 5절에서 다룬다. 크기는 다시 네트워크(MTU·혼잡 윈도)를 통해 지연 시간으로 바뀌며 4절 handshake_bytes.py에서 계산한다.](/assets/img/posts/2026-12-25-pqc-11-axes.svg){: width="860" height="300" }
_그림 11-1. 레거시 암호와 PQC를 비교하는 축과 이 편의 구성_

## 1.2 [이론] TLS 1.3에서 공개키 암호가 쓰이는 곳

비교의 기준으로 가장 널리 쓰이는 TLS 1.3 핸드셰이크를 본다(01편 8절). 핸드셰이크에서 공개키 암호의 값이 실리는 곳은 네 군데이다.

1. **ClientHello의 key_share**: 클라이언트가 만든 KEM 공개키(X25519라면 32바이트).
2. **ServerHello의 key_share**: 서버가 돌려주는 KEM 암호문.
3. **Certificate**: 서버 인증서와 중간 CA 인증서. 인증서마다 공개키 1개와, 발급한 CA의 서명 1개가 들어 있다. 루트 인증서는 클라이언트에 이미 있으므로 보내지 않는다.
4. **CertificateVerify**: 서버가 자신의 개인키로 핸드셰이크 내용에 서명한 값.

이후의 데이터는 AES 같은 대칭키 암호로 보호되며, 대칭키 암호는 키 길이만 충분하면 양자컴퓨터에도 안전하므로(02편 3.3절) 바꿀 필요가 없다. 따라서 PQC 전환이 TLS에 미치는 영향은 이 네 값의 크기와 계산 시간으로 모두 설명된다(그림 11-2).

![TLS 1.3 핸드셰이크에서 오가는 공개키 암호 값. 클라이언트가 보내는 ClientHello에는 key_share로 KEM 공개키(X25519 32 B, ML-KEM 1,184 B 등)가, 서버가 보내는 ServerHello에는 KEM 암호문(32 B, 1,088 B 등)이 실린다. Certificate에는 인증서 2장, 즉 공개키 2개와 CA가 만든 서명 2개가 들어 있고, CertificateVerify에는 서버 개인키로 만든 서명 1개가 들어 있다. Finished는 대칭키(AES 등)로 보호되는 확인값으로 PQC와 무관하다.](/assets/img/posts/2026-12-25-pqc-11-travels.svg){: width="860" height="360" }
_그림 11-2. TLS 1.3 핸드셰이크에서 공개키 암호 값이 실리는 곳_

---

# 2. 크기

## 2.1 [이론] 무엇의 크기를 재는가

같은 알고리즘이라도 '키 크기'라는 말은 여러 뜻으로 쓰인다. 먼저 공개키의 두 가지 표현을 구별한다.

> **정의 11.1 (원시 공개키와 인코딩된 공개키)** **원시 공개키**(raw public key)는 알고리즘 명세가 정의하는 공개키 바이트열 자체이다. **인코딩된 공개키**(encoded public key)는 원시 공개키를 알고리즘 식별자(OID)와 함께 ASN.1 DER 형식의 `SubjectPublicKeyInfo` 구조로 감싼 것으로, 인증서와 공개키 파일에 저장되는 형태이다.

TLS의 `key_share`에는 원시 공개키가, 인증서에는 인코딩된 공개키가 실린다. 이 편에서는 다음 세 값을 잰다.

- **PUB**: 공개키 값 자체의 바이트 수. 공개키 파일(DER 형식)은 알고리즘 식별자 같은 형식 정보로 공개키 값을 감싸는데, 그 안쪽의 BIT STRING 길이를 잰다. DER은 ASN.1로 정한 구조를 바이트로 적는 규칙이고, BIT STRING은 그 안의 '비트열' 칸이다. BIT STRING의 맨 앞 1바이트는 '남는 비트 수'(여기서는 0)이므로 스크립트는 길이에서 1을 뺀다(`$1-1`). TLS에서 실제로 오가는 크기에 가깝다.
- **PRIV**: 개인키 파일(DER 형식) 전체의 바이트 수. 서버의 저장 공간과 하드웨어 보안 모듈(HSM)의 용량에 영향을 준다. ML-KEM·ML-DSA의 개인키 파일은 시드와 펼친 키를 함께 담는 형식이라 크며(06편 4.1절), 시드만 저장하면 64바이트(ML-DSA는 32바이트)이다.
- **OUT**: KEM이면 캡슐화한 **암호문**, 서명이면 짧은 메시지에 대한 **서명**의 바이트 수.

KEM 쪽 비교 대상으로는 X25519와 RSA-2048을 둔다. 01편 7.2절에서 써 본 것처럼 OpenSSL 3.5는 X25519(DHKEM)와 RSA(RSASVE)도 ML-KEM과 같은 `pkeyutl -encap` 명령으로 쓸 수 있다. 01편에서는 암호문만 비교했지만, 이 편에서는 공개키·개인키와 서명 알고리즘까지 한 번에 잰다.

## 2.2 [체험] 크기 측정 (Ubuntu 26.04)

KEM 5종과 서명 알고리즘 9종의 키를 만들고, 크기를 표로 출력하는 스크립트이다. `kem`과 `sig`라는 두 함수가 키 생성, 암호문 또는 서명 생성, 크기 측정을 한 번에 한다.

```bash
# === Ubuntu 26.04 ===
# sizes.sh : measure public key, private key and output sizes with OpenSSL
# PUB  = raw public key (the BIT STRING inside the DER public key)
# PRIV = whole private key file in DER form
# OUT  = ciphertext (KEM) or signature (SIG) for one short message
cd ~/pqc/11
echo "firmware v2.0" > m.txt
rawpub() { openssl pkey -in k.pem -pubout -outform DER | openssl asn1parse -inform DER \
           | grep "BIT STRING" | sed -E 's/.*l= *([0-9]+) .*/\1/' | awk '{print $1-1}'; }
row() { printf "%-14s %-4s %6s %6s %6s\n" "$@"; }
kem() {   # kem NAME KEMOP genpkey-options...
  name=$1; op=$2; shift 2
  openssl genpkey "$@" -out k.pem 2>/dev/null
  openssl pkey -in k.pem -pubout -out p.pem
  openssl pkeyutl -encap -pubin -inkey p.pem ${op:+-kemop $op} -out ct.bin -secret ss.bin
  row $name KEM $(rawpub) $(openssl pkey -in k.pem -outform DER | wc -c) $(wc -c < ct.bin)
}
sig() {   # sig NAME genpkey-options...
  name=$1; shift
  openssl genpkey "$@" -out k.pem 2>/dev/null
  case $name in
    RSA*|ECDSA*) openssl dgst -sha256 -sign k.pem -out s.bin m.txt ;;
    *)           openssl pkeyutl -sign -inkey k.pem -rawin -in m.txt -out s.bin ;;
  esac
  row $name SIG $(rawpub) $(openssl pkey -in k.pem -outform DER | wc -c) $(wc -c < s.bin)
}
row ALGORITHM TYPE PUB PRIV OUT
kem RSA-2048    RSASVE -algorithm RSA -pkeyopt rsa_keygen_bits:2048
kem X25519      DHKEM  -algorithm X25519
kem ML-KEM-512  ""     -algorithm ML-KEM-512
kem ML-KEM-768  ""     -algorithm ML-KEM-768
kem ML-KEM-1024 ""     -algorithm ML-KEM-1024
sig RSA-2048     -algorithm RSA -pkeyopt rsa_keygen_bits:2048
sig RSA-3072     -algorithm RSA -pkeyopt rsa_keygen_bits:3072
sig ECDSA-P256   -algorithm EC -pkeyopt ec_paramgen_curve:P-256
sig Ed25519      -algorithm ED25519
sig ML-DSA-44    -algorithm ML-DSA-44
sig ML-DSA-65    -algorithm ML-DSA-65
sig ML-DSA-87    -algorithm ML-DSA-87
sig SLH-DSA-128s -algorithm SLH-DSA-SHA2-128s
sig SLH-DSA-128f -algorithm SLH-DSA-SHA2-128f
```

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/11
nano sizes.sh        # paste the script above
bash sizes.sh
```

```text
ALGORITHM      TYPE    PUB   PRIV    OUT
RSA-2048       KEM     270   1189    256
X25519         KEM      32     48     32
ML-KEM-512     KEM     800   1730    768
ML-KEM-768     KEM    1184   2498   1088
ML-KEM-1024    KEM    1568   3266   1568
RSA-2048       SIG     270   1192    256
RSA-3072       SIG     398   1766    384
ECDSA-P256     SIG      65    121     71
Ed25519        SIG      32     48     64
ML-DSA-44      SIG    1312   2626   2420
ML-DSA-65      SIG    1952   4098   3309
ML-DSA-87      SIG    2592   4962   4627
SLH-DSA-128s   SIG      32     84   7856
SLH-DSA-128f   SIG      32     84  17088
```

KEM에서는 ML-KEM-768의 공개키(1,184바이트)가 X25519(32바이트)의 37배, 암호문(1,088바이트)이 34배(01편 7.2절)로, 합하면 약 35배이다. 그래도 둘을 합해 2.3 KB 정도로, 오늘날의 네트워크에서는 부담이 크지 않다. RSA-2048의 공개키가 270바이트인 것은 2,048비트(256바이트) 모듈러스 $n$과 공개 지수 $e$를 ASN.1 구조로 묶었기 때문이다(정의 11.1). 그림 11-3은 KEM의 크기를 막대로 비교한 것이다.

![KEM 크기 실측(sizes.sh, 바이트). X25519는 공개키 32, 암호문 32, RSA-2048은 270과 256, ML-KEM-512는 800과 768, ML-KEM-768은 1,184와 1,088, ML-KEM-1024는 1,568과 1,568이다. ML-KEM-768의 공개키+암호문은 2,272 B로 X25519(64 B)의 약 35배이지만 둘 다 수 KB 이하이다.](/assets/img/posts/2026-12-25-pqc-11-sizes-kem.svg){: width="860" height="330" }
_그림 11-3. KEM의 공개키와 암호문 크기(실측)_

서명에서는 차이가 더 크다. ML-DSA-44의 서명(2,420바이트)은 ECDSA P-256(71바이트)의 약 34배, RSA-2048(256바이트)의 약 9배이고, SLH-DSA는 공개키가 32바이트로 Ed25519와 함께 가장 작은 대신 서명이 7,856~17,088바이트로 가장 크다(09편, 그림 11-4). RSA의 개인키 크기와 ECDSA의 서명 크기는 DER 정수 인코딩 때문에 실행마다 몇 바이트씩 달라질 수 있다.

![서명 알고리즘 크기 실측(sizes.sh, 바이트, 로그 눈금으로 한 칸이 10배). 공개키와 서명은 ECDSA-P256 65와 71, Ed25519 32와 64, RSA-2048 270과 256, RSA-3072 398과 384, ML-DSA-44 1,312와 2,420, ML-DSA-65 1,952와 3,309, ML-DSA-87 2,592와 4,627, SLH-DSA-128s 32와 7,856, SLH-DSA-128f 32와 17,088이다. ML-DSA-44 서명은 ECDSA의 약 34배, RSA-2048의 약 9배이다.](/assets/img/posts/2026-12-25-pqc-11-sizes-sig.svg){: width="860" height="470" }
_그림 11-4. 서명 알고리즘의 공개키와 서명 크기(실측, 로그 눈금)_

---

# 3. 속도

## 3.1 [이론] 핸드셰이크 한 번에 필요한 계산

> **정의 11.2 (처리량)** 암호 연산의 **처리량**(throughput)은 한 프로세서 코어가 단위 시간에 수행하는 연산의 횟수이며, 이 편에서는 초당 연산 횟수(ops/s)로 나타낸다. 연산 한 번의 소요 시간(지연, latency)은 처리량의 역수이다.

속도를 비교하기 전에 TLS 핸드셰이크 한 번에 누가 어떤 연산을 하는지 세어 둔다. 인증서 2장(서버 인증서와 중간 CA 인증서)을 쓰는 일반적인 경우이다.

- **클라이언트**: KEM 키 생성 1번, 역캡슐화 1번, 서명 검증 3번(인증서 2장의 서명과 CertificateVerify).
- **서버**: KEM 캡슐화 1번, 서명 1번(CertificateVerify).
- **CA**: 인증서 속 서명은 인증서를 발급할 때 한 번만 만든다. 그래서 CA의 서명 속도는 핸드셰이크 속도에 영향이 없다. 다만 그 서명의 **크기**는 핸드셰이크마다 전송되므로 크기 부담은 남는다.

서버는 초당 수천 개의 연결을 받으므로 **서명 속도**와 **캡슐화 속도**가 중요하고, 클라이언트에서는 **검증 속도**가 중요하다(그림 11-5). 공개 웹에서는 서버 인증서에 인증서 투명성(Certificate Transparency, CT) 로그가 만든 서명(SCT)이 2개 이상 들어 있으므로, 클라이언트는 이 서명들도 검증한다(4.2절).

![핸드셰이크 한 번에 누가 무엇을 계산하는가(인증서 2장 기준). 클라이언트는 KEM 키 생성 1번, 역캡슐화 1번, 서명 검증 3번(인증서 2장과 CertificateVerify)을 하므로 검증 속도가 중요하다. 서버는 KEM 캡슐화 1번과 서명 1번(CertificateVerify)을 하고 인증서 속 서명은 CA가 미리 해 둔 것이므로, 초당 수천 연결을 받는 서버에는 서명 속도가 중요하다. CA의 서명은 인증서를 발급할 때 한 번만 하므로 느려도 핸드셰이크 속도에 영향이 없으며, 속도 면에서 SLH-DSA 루트 CA가 가능한 이유이다(루트가 중간 인증서에 한 서명은 매번 전송되므로 크기 부담은 남는다).](/assets/img/posts/2026-12-25-pqc-11-ops.svg){: width="860" height="320" }
_그림 11-5. TLS 핸드셰이크 한 번의 연산 분담(인증서 2장 기준)_

레거시 암호 가운데 RSA는 서명과 검증의 속도 차이가 매우 크다. 검증에 쓰는 공개 지수 $e$는 보통 $65537$로 작게 고르지만, 서명에 쓰는 개인 지수 $d$는 모듈러스만큼 큰 수이기 때문이다. 이 차이를 곱셈 횟수로 어림해 보면 다음과 같다.

> **[참고] 정리 11.1 (제곱-곱셈의 비용)** $x^{k} \bmod n$을 **제곱-곱셈 알고리즘**(square-and-multiply)으로 계산할 때, 지수 $k$가 $L$비트이고 그중 1인 비트가 $W$개이면 필요한 모듈러 곱셈(제곱 포함)의 횟수는 $L + W - 2$이다.
>
> 제곱-곱셈 알고리즘은 지수 $k$를 이진수로 쓰고, 가장 높은 자리의 다음 비트부터 한 자리씩 내려가며 매번 제곱하고, 그 비트가 1이면 $x$를 한 번 더 곱한다.
>
> **증명.** 제곱은 $L-1$번, 추가 곱셈은 $W-1$번이다. 맨 위 비트는 시작값 $x$ 자체이므로 계산이 필요 없고, 나머지 $L-1$개 자리마다 제곱이 한 번씩, 1인 자리(맨 위 비트 제외 $W-1$개)마다 곱셈이 한 번씩 더해지기 때문이다. 따라서 곱셈은 모두 $L + W - 2$번이다. $\blacksquare$
>
> **따름정리 11.2 (RSA 서명과 검증의 비용 비, 어림)** 모듈러스가 2,048비트이고 $e = 65537$일 때, CRT를 쓰는 RSA 서명의 비용은 검증의 약 45배로 어림된다.
>
> **어림 계산.** (가) **검증.** $e = 65537 = 2^{16} + 1$은 $L = 17$, $W = 2$이므로 곱셈은 $17 + 2 - 2 = 17$번이다.
>
> (나) **서명.** $d$는 약 2,048비트이고 무작위에 가까우므로 1인 비트가 약 절반이다. 곱셈은 약 $2{,}048 + 1{,}024 - 2 \approx 3{,}070$번이다. 실제 구현은 **중국인의 나머지 정리**(Chinese remainder theorem, CRT)를 써서(곧 $n = pq$이므로 $\bmod n$ 계산 대신 $\bmod p$와 $\bmod q$에서 따로 계산한 뒤 두 결과를 하나로 합칠 수 있다) $\bmod p$와 $\bmod q$(각 1,024비트)에서 지수 약 1,024비트로 두 번 계산한다. 수의 길이가 절반이면 곱셈 한 번의 비용은 약 4분의 1이므로(학교에서 배운 곱셈은 자릿수의 제곱에 비례한다), 비용은 2,048비트 곱셈 단위로 약 $2 \times (1{,}023 + 511) \times \tfrac{1}{4} \approx 767$이다.
>
> 따라서 서명과 검증의 비용 비는 약 $767 / 17 \approx 45$이다. (가)는 정확한 셈이고, (나)는 1인 비트 수와 곱셈 비용을 평균으로 어림한 값이다.
>
> 실제 구현에는 곱셈 외의 비용과 여러 최적화가 있으므로 이 값은 어림값이다. 3.2절의 실측값(약 39배)과 자릿수가 맞는다는 점이 중요하다.
{: .prompt-info }

![RSA는 왜 검증이 서명보다 수십 배 빠른가. 검증 c^e mod n은 e=65537=2¹⁶+1이므로 제곱 16번과 곱셈 1번, 모두 17번의 2048비트 곱셈이면 된다. 서명 m^d mod n은 d가 약 2048비트이므로 제곱 약 2,047번과 곱셈 약 1,023번, 약 3,070번이 필요하지만, 중국인의 나머지 정리(CRT)로 1024비트 지수로 두 번 계산하면 (1,023+511)×¼×2 ≈ 767 단위가 된다. 예측은 서명/검증 ≈ 767/17 ≈ 45배, 실측은 76,771/1,954 ≈ 39배로 자릿수가 맞는다.](/assets/img/posts/2026-12-25-pqc-11-rsa-asym.svg){: width="860" height="340" }
_그림 11-6. RSA 서명과 검증의 비용 비대칭(따름정리 11.2)_

## 3.2 [체험] 속도 측정 (Ubuntu 26.04)

`openssl speed`는 각 연산을 정해진 시간 동안 반복하여 초당 횟수를 잰다. 아래 스크립트는 연산마다 2초씩 재므로 끝나는 데 1분 남짓 걸린다. 그동안 다른 프로그램을 실행하지 않아야 값이 안정적이다.

```bash
# === Ubuntu 26.04 ===
# speed.sh : operations per second on this computer (2 seconds per operation)
echo "== KEM (key exchange) =="
openssl speed -seconds 2 X25519 ML-KEM-512 ML-KEM-768 ML-KEM-1024 2>/dev/null | awk '/keygens\/s/{p=1} p'
echo "== classic signatures (elliptic curve) =="
openssl speed -seconds 2 ecdsap256 ed25519 2>/dev/null | grep -E "ecdsa|EdDSA"
echo "== RSA and PQC signatures =="
openssl speed -seconds 2 rsa2048 rsa3072 ML-DSA-44 ML-DSA-65 ML-DSA-87 SLH-DSA-SHA2-128f 2>/dev/null \
  | awk '/signs/{p=1} p'
```

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/11
nano speed.sh        # paste the script above
bash speed.sh
```

```text
== KEM (key exchange) ==
                               keygen    encaps    decaps keygens/s  encaps/s  decaps/s
                     X25519 0.000022s 0.000050s 0.000027s   45735.2   20010.1   36960.5
                 ML-KEM-512 0.000019s 0.000014s 0.000021s   52218.6   73949.7   47221.2
                 ML-KEM-768 0.000030s 0.000019s 0.000028s   33794.6   53586.6   35273.0
                ML-KEM-1024 0.000045s 0.000026s 0.000038s   22113.4   38736.0   26087.0
== classic signatures (elliptic curve) ==
 256 bits ecdsa (nistp256)   0.0000s   0.0000s  60374.9  21184.3
 253 bits EdDSA (Ed25519)   0.0000s   0.0001s  43030.3  17432.0
== RSA and PQC signatures ==
                               keygen     signs    verify keygens/s    sign/s  verify/s
                    rsa2048 0.034576s 0.000512s 0.000013s      28.9    1953.5   76771.0
                    rsa3072 0.134000s 0.001430s 0.000028s       7.5     699.5   36148.5
                  ML-DSA-44 0.000066s 0.000371s 0.000073s   15154.5    2697.0   13781.0
                  ML-DSA-65 0.000119s 0.000601s 0.000113s    8390.0    1664.0    8875.0
                  ML-DSA-87 0.000162s 0.000698s 0.000175s    6166.8    1432.8    5715.6
          SLH-DSA-SHA2-128f 0.000409s 0.009663s 0.000589s    2442.7     103.5    1697.5
```

표의 앞쪽 세 열은 연산 한 번에 걸린 시간(초), 뒤쪽 세 열은 초당 횟수이다. 타원곡선 서명 두 줄은 `grep`으로 머리줄이 빠졌는데, 네 숫자는 차례로 서명 시간, 검증 시간, 초당 서명, 초당 검증이다. 측정값은 컴퓨터마다 다르지만 알고리즘 사이의 **비율**은 비슷하게 나온다. X25519를 KEM으로 쓸 때 캡슐화는 '임시 키 쌍 생성 + 키 합의'이고 역캡슐화는 '키 합의'이므로, 캡슐화가 역캡슐화보다 느리다.

결과에서 두 가지를 읽을 수 있다.

1. **KEM은 느리지 않다.** ML-KEM-768은 키 생성과 역캡슐화가 X25519와 같은 자릿수이고, 캡슐화는 오히려 약 2.7배 빠르다. 06편 4.3절의 NTT 덕분이기도 하고, X25519 쪽의 캡슐화(DHKEM)가 임시 키 쌍 생성과 키 합의를 함께 하여 스칼라 곱셈을 두 번 하기 때문이기도 하다. KEM을 바꾸는 대가는 속도가 아니라 크기이다.
2. **서명은 경우에 따라 다르다.** ML-DSA-44의 서명(초당 2,697번)은 ECDSA P-256(초당 60,375번)보다 약 22배 느리지만 RSA-2048(초당 1,954번)보다는 빠르다. 검증은 초당 13,781번으로 ECDSA와 비슷한 자릿수이다. RSA 서버를 ML-DSA-44로 바꾸면 서버의 서명 부담은 오히려 줄어든다(ML-DSA-65는 RSA-2048보다 약간 느리다).

![KEM 속도 실측(Ubuntu 26.04, OpenSSL 3.5.5, 초당 횟수). 키 생성·캡슐화·역캡슐화가 X25519는 46k·20k·37k, ML-KEM-512는 52k·74k·47k, ML-KEM-768은 34k·54k·35k, ML-KEM-1024는 22k·39k·26k이다. ML-KEM-768은 X25519와 같은 수준이고 캡슐화는 2배 이상 빠르다. KEM의 대가는 속도가 아니라 크기이다.](/assets/img/posts/2026-12-25-pqc-11-speed-kem.svg){: width="860" height="360" }
_그림 11-7. KEM의 처리량(실측)_

![서명 속도 실측(Ubuntu 26.04, 초당 횟수, 로그 눈금으로 한 칸이 10배). 서명과 검증이 ECDSA-P256 60,375와 21,184, Ed25519 43,030과 17,432, RSA-2048 1,954와 76,771, ML-DSA-44 2,697과 13,781, ML-DSA-65 1,664와 8,875, ML-DSA-87 1,433과 5,716, SLH-DSA-128f 104와 1,698이다. ML-DSA-44의 서명은 RSA-2048보다 빠르고 ECDSA보다 약 22배 느리며, 검증은 모두 초당 1,000번 이상이다.](/assets/img/posts/2026-12-25-pqc-11-speed-sig.svg){: width="860" height="420" }
_그림 11-8. 서명 알고리즘의 처리량(실측, 로그 눈금)_

RSA-2048의 검증(초당 76,771번)과 서명(초당 1,954번)의 비는 약 39배로, 따름정리 11.2의 어림값 45배와 자릿수가 같다.

2.2절과 3.2절의 측정값을 레거시 암호 대비 비율로 정리하면 표 11-2와 같다. 비율이 1보다 크면 PQC 쪽이 그만큼 크거나 빠르다는 뜻이다.

**표 11-2.** 레거시 암호 대비 PQC의 크기와 처리량 비율(실측값으로 계산)

| 비교 | 공개키 크기 | 암호문·서명 크기 | 캡슐화·서명 처리량 | 역캡슐화·검증 처리량 |
|---|---|---|---|---|
| ML-KEM-768 ÷ X25519 | 37배 | 34배 | 2.7배 (빠름) | 0.95배 (비슷함) |
| ML-DSA-44 ÷ ECDSA-P256 | 20배 | 34배 | 0.045배 (약 22배 느림) | 0.65배 |
| ML-DSA-44 ÷ RSA-2048 | 4.9배 | 9.5배 | 1.4배 (빠름) | 0.18배 (약 5.6배 느림) |

## 3.3 [체험] 레거시 서버에서 같은 측정 (Ubuntu 24.04)

전환 전 서버인 Ubuntu 24.04(OpenSSL 3.0.13)에서 고전 알고리즘을 같은 방법으로 재고, PQC를 쓸 수 있는지 확인한다.

```bash
# === Ubuntu 24.04 ===
# legacy.sh : the same measurement on the legacy server (Ubuntu 24.04)
openssl version
openssl speed -seconds 2 ecdhx25519 ecdsap256 ed25519 rsa2048 2>/dev/null | grep -E "ecdh|ecdsa|EdDSA|^rsa"
echo "== KEM algorithms known to this OpenSSL =="
openssl list -kem-algorithms
openssl genpkey -algorithm ML-KEM-768 -out k.pem 2>&1 | head -1
```

```bash
# === Ubuntu 24.04 ===
mkdir -p ~/pqc/11 && cd ~/pqc/11
nano legacy.sh       # paste the script above
bash legacy.sh
```

```text
OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024)
rsa 2048 bits 0.000444s 0.000013s   2252.0  79333.5
 256 bits ecdsa (nistp256)   0.0000s   0.0001s  59198.5  19707.5
 253 bits ecdh (X25519)   0.0000s  39241.5
 253 bits EdDSA (Ed25519)   0.0000s   0.0001s  46512.0  18205.0
== KEM algorithms known to this OpenSSL ==
  { 1.2.840.113549.1.1.1, 2.5.8.1.1, RSA, rsaEncryption } @ default
Error initializing ML-KEM-768 context
```

OpenSSL 3.0은 표를 출력하는 형식이 조금 다르다. `rsa 2048 bits` 줄의 네 숫자는 서명 시간, 검증 시간, 초당 서명 횟수, 초당 검증 횟수이다. 고전 알고리즘의 속도는 26.04와 비슷하다. 두 VM이 같은 호스트 PC에서 동작하기 때문이다(RSA 서명은 OpenSSL 3.0 쪽이 15% 정도 빠르게 나오기도 한다). 반면 KEM 목록에는 RSA 하나만 있고, ML-KEM 키를 만들려 하면 오류가 난다. **전환은 알고리즘이 빨라서가 아니라, 그 알고리즘을 아는 소프트웨어로 바꾸는 일**에서 시작한다. 이 서버를 단계적으로 전환하는 과정은 15편에서 다룬다.

---

# 4. 네트워크

## 4.1 [이론] MTU, 분할, 혼잡 윈도

크기가 문제가 되는 이유는 네트워크가 데이터를 일정한 크기로 잘라 보내기 때문이다. 먼저 필요한 용어를 정의한다.

> **정의 11.3 (MTU와 MSS)** **최대 전송 단위**(maximum transmission unit, MTU)는 한 링크가 단편화 없이 전달할 수 있는 IP 패킷의 최대 바이트 수이다. **최대 세그먼트 크기**(maximum segment size, MSS)는 TCP 세그먼트 하나에 실을 수 있는 데이터의 최대 바이트 수로, IPv4에서 선택 헤더가 없으면 MSS = MTU − 40이다.

> **정의 11.4 (혼잡 윈도와 느린 시작)** **혼잡 윈도**(congestion window)는 송신자가 상대의 확인 응답(ACK)을 받지 않고 보낼 수 있는 데이터의 상한이다. **느린 시작**(slow start)은 연결 초기에 혼잡 윈도를 **초기 혼잡 윈도**(initial window)에서 시작하여 왕복마다 두 배로 늘리는 TCP의 동작이다.

> **정의 11.5 (프로토콜 경직화)** **프로토콜 경직화**(protocol ossification)는 방화벽·부하 분산기 같은 **중간 장비**(middlebox)가 과거에 관찰된 트래픽의 형태만을 가정하여, 사양상 허용되는 새로운 형태(예: 여러 패킷에 걸친 ClientHello)를 처리하지 못하게 되는 현상이다.

각 개념이 실제로 어떤 수치로 나타나는지는 다음과 같다.

- **MTU**(maximum transmission unit): 링크 하나가 한 번에 보낼 수 있는 패킷의 최대 크기이다. 이더넷은 보통 1,500바이트이다. IPv4 헤더 20바이트와 TCP 헤더 20바이트를 빼면 TCP 패킷 하나에 실을 수 있는 데이터는 최대 1,460바이트이며, 이를 **MSS**(maximum segment size)라 한다. IPv6에서는 MSS가 1,440바이트이고, TCP 타임스탬프 옵션을 쓰면 세그먼트당 실제 데이터가 12바이트 줄어 1,448바이트(IPv4)가 된다.
- **분할**(segmentation): 메시지가 MSS보다 크면 TCP가 여러 패킷(세그먼트)으로 나눈다. 이는 IP 계층의 **단편화**(fragmentation)와는 다르며, UDP를 쓰는 QUIC·DTLS·IKEv2에서는 단편화가 따로 문제가 된다. TCP는 분할을 자동으로 처리하지만, 첫 패킷만 보고 판단하도록 만든 일부 중간 장비는 둘로 나뉜 ClientHello를 제대로 처리하지 못한다(정의 11.5). 2024년 Chrome 124가 하이브리드 키 설정(당시 X25519Kyber768)을 기본으로 켰을 때 이런 장비 때문에 접속이 끊기는 사례가 실제로 보고되었다(tldr.fail 정리 참고).
- **초기 혼잡 윈도**(initial congestion window): TCP는 상대의 확인(ACK)을 받기 전에 한꺼번에 보낼 수 있는 양을 제한하고, 확인(ACK)이 올 때마다 그 양을 패킷 하나씩 늘리므로, 결과적으로 왕복 한 번마다 두 배가 된다. 이를 **느린 시작**(slow start)이라 한다. 오늘날 대부분의 서버는 처음에 10개 패킷, 즉 $10 \times 1{,}460 = 14{,}600$바이트를 보낼 수 있다(RFC 6928).
- **UDP 기반 프로토콜**: QUIC(HTTP/3)는 주소가 확인되기 전까지 서버가 클라이언트에게서 받은 양의 3배까지만 보낼 수 있다(RFC 9000). 이는 위조된 주소로 큰 응답을 유도하는 증폭 공격을 막기 위해서이며, 서버의 첫 응답이 크면 왕복이 늘어난다. 어림해 보면, QUIC에서는 클라이언트의 첫 패킷을 최소 1,200바이트로 채우므로 1,720바이트 ClientHello는 데이터그램 2개(약 2,400바이트)가 되고, 서버는 주소 확인 전까지 약 7,200바이트만 보낼 수 있다. 따라서 TCP에서는 첫 왕복에 들어가는 12 KB 응답도 QUIC에서는 왕복이 하나 더 들 수 있다.

![MTU 1,500바이트 이더넷에서 ClientHello가 실리는 패킷 수. 패킷 하나 1,500 B는 IP 헤더 20, TCP 헤더 20, 데이터 최대 1,460 B(MSS)로 이루어진다. X25519만 쓰는 ClientHello는 약 536 B로 패킷 1개에 실리지만, X25519MLKEM768 ClientHello는 약 1,720 B(추정)로 1,460 B와 260 B의 패킷 2개로 나뉜다. ClientHello가 둘로 나뉘면 첫 패킷만 보고 판단하던 일부 중간 장비(방화벽 등)가 연결을 끊는 문제가 실제로 보고되었다.](/assets/img/posts/2026-12-25-pqc-11-mtu.svg){: width="860" height="330" }
_그림 11-9. MTU 1,500바이트 링크에서 ClientHello의 분할_

서버의 첫 응답(ServerHello부터 서버의 Finished까지)이 초기 혼잡 윈도를 넘으면 무슨 일이 생기는지는 다음과 같이 계산할 수 있다.

> **[참고] 정리 11.3 (느린 시작의 왕복 수)** 초기 혼잡 윈도가 $I$바이트이고, 패킷 손실이 없으며 ACK가 지연 없이 돌아오는 이상적인 경우에, 느린 시작으로 $B$바이트를 보내는 데 필요한 최소 왕복 수는 $k = \lceil \log_2 (B/I + 1) \rceil$이다.
>
> **증명.** 초기 혼잡 윈도를 $I$라 하자. 느린 시작에서 $j$번째 왕복에 보낼 수 있는 양은 $I \cdot 2^{j-1}$이다(매 왕복마다 두 배). 따라서 $k$번의 왕복 동안 보낼 수 있는 양은 등비수열의 합
>
> $$I + 2I + \cdots + 2^{k-1} I = I\,(2^{k} - 1)$$
>
> 이다. $B$바이트를 모두 보내려면 $I(2^{k} - 1) \ge B$, 즉 $2^{k} \ge B/I + 1$이어야 하므로, 필요한 왕복 수는
>
> $$k = \left\lceil \log_2 \left( \frac{B}{I} + 1 \right) \right\rceil$$
>
> 이다. $I = 14{,}600$이면 $B \le 14{,}600$일 때 $k = 1$, $14{,}600 < B \le 43{,}800$일 때 $k = 2$이다. $\blacksquare$
>
> 왕복 한 번은 같은 도시 안에서 수 ms, 대륙 사이에서는 100 ms를 넘기도 하므로, $k$가 1에서 2로 늘면 웹 페이지가 뜨기까지의 시간이 눈에 띄게 늘어난다.
{: .prompt-info }

![TCP 느린 시작. 첫 왕복에는 14,600 B(10패킷)까지만 보내고, 두 번째 왕복에 29,200 B를 더해 누적 43,800 B, 세 번째 왕복에 58,400 B를 더 보낸다. ML-DSA-44 인증서 체인을 쓴 서버 응답 12,248 B(CT 서명 제외)는 첫 왕복 안에 들어가지만, ML-DSA-65 체인 16,195 B와 SLH-DSA-128s 체인 25,996 B는 두 번째 왕복이 필요하다. 서버의 첫 응답이 14,600 B를 넘으면 클라이언트의 확인(ACK)을 기다리느라 왕복 한 번(수십 ms)이 더 든다.](/assets/img/posts/2026-12-25-pqc-11-slowstart.svg){: width="860" height="350" }
_그림 11-10. TCP 느린 시작과 서버 첫 응답의 왕복 수(정리 11.3)_

## 4.2 [체험] 핸드셰이크 바이트 계산 (Windows)

2절에서 잰 크기로 TLS 1.3 핸드셰이크의 크기를 어림한다. 인증서의 이름·유효기간·확장 같은 고정 부분은 실제 값과 다를 수 있는 **추정값**이다. `CERT_FIXED=500`은 이름·확장이 많은 공개 웹 인증서를 가정한 어림값이다. 13편에서 직접 만드는 실습 인증서는 고정 부분이 약 300바이트이므로 실측값이 이 추정보다 조금 작다. 인증서 투명성(CT)의 SCT 서명은 이 값에 넣지 않았고 아래에서 따로 더한다. 또 이 모형의 하이브리드 ClientHello는 하이브리드 `key_share` 하나만 보낸다고 가정한다. 실제 OpenSSL 3.5와 Chrome은 X25519 `key_share`(약 36바이트)를 함께 보낸다(12편 2.2절).

```python
# handshake_bytes.py : rough size of a TLS 1.3 handshake for different algorithm choices
# Key and signature sizes come from sizes.sh. The fixed parts (BASE values) are rough estimates.
from math import ceil, log2

MSS = 1460                  # data bytes in one TCP packet when MTU = 1500
IW = 10 * MSS               # TCP initial congestion window (RFC 6928) = 14,600 bytes
CH_BASE = 500               # ClientHello without key shares (browser-like)
SH_BASE = 90                # ServerHello without key share
OTHER = 150                 # EncryptedExtensions, Finished, record headers
CERT_FIXED = 500            # names, validity, extensions of one certificate

KEX = {"X25519": (32, 32), "X25519MLKEM768": (1216, 1120)}          # (client share, server share)
SIG = {"ECDSA-P256": (65, 71), "RSA-2048": (270, 256), "ML-DSA-44": (1312, 2420),
       "ML-DSA-65": (1952, 3309), "SLH-DSA-128s": (32, 7856)}        # (public key, signature)

def client_hello(kex):
    return CH_BASE + 4 + KEX[kex][0]

def server_flight(kex, sig):
    pk, s = SIG[sig]
    chain = 2 * (CERT_FIXED + pk + s)        # leaf + intermediate certificate (root is not sent)
    return SH_BASE + 4 + KEX[kex][1] + chain + s + OTHER   # last s = CertificateVerify

def round_trips(nbytes):                     # TCP slow start: IW, 2*IW, 4*IW, ... per round trip
    return ceil(log2(nbytes / IW + 1))

print(f"{'key exchange':15s} {'certificates':13s} {'ClientHello':>11s} {'pkts':>4s} {'server':>7s} {'pkts':>4s} {'RTTs':>4s}")
for kex, sig in [("X25519", "ECDSA-P256"), ("X25519", "RSA-2048"), ("X25519MLKEM768", "ECDSA-P256"),
                 ("X25519MLKEM768", "ML-DSA-44"), ("X25519MLKEM768", "ML-DSA-65"),
                 ("X25519MLKEM768", "SLH-DSA-128s")]:
    ch, sf = client_hello(kex), server_flight(kex, sig)
    print(f"{kex:15s} {sig:13s} {ch:>11,} {ceil(ch / MSS):>4} {sf:>7,} {ceil(sf / MSS):>4} {round_trips(sf):>4}")
print(f"\nTCP sends at most {IW:,} bytes in the first round trip; more bytes need another round trip.")
```

```powershell
# === Windows PowerShell ===
cd $HOME\pqc\11
& $py handshake_bytes.py
```

```text
key exchange    certificates  ClientHello pkts  server pkts RTTs
X25519          ECDSA-P256            536    1   1,619    2    1
X25519          RSA-2048              536    1   2,584    2    1
X25519MLKEM768  ECDSA-P256          1,720    2   2,707    2    1
X25519MLKEM768  ML-DSA-44           1,720    2  12,248    9    1
X25519MLKEM768  ML-DSA-65           1,720    2  16,195   12    2
X25519MLKEM768  SLH-DSA-128s        1,720    2  25,996   18    2

TCP sends at most 14,600 bytes in the first round trip; more bytes need another round trip.
```

`pkts`는 MSS 1,460바이트 패킷의 개수, `RTTs`는 정리 11.3의 식으로 구한 서버 응답의 왕복 수이다. `RTTs`가 1이면 핸드셰이크에 추가 왕복이 없고, 2이면 왕복이 하나 더 든다. 마지막 줄은 모든 서명을 SLH-DSA-128s로 바꾼 극단적인 경우로, 크기의 상한을 보기 위한 가정이다. 다음을 알 수 있다.

1. **ClientHello**: 하이브리드 키 설정(X25519MLKEM768)을 쓰면 ClientHello가 1,720바이트로 늘어 패킷 2개에 실린다. 4.1절에서 본 중간 장비 문제가 여기서 생긴다.
2. **KEM만 바꾸면** 서버 응답은 1,619바이트에서 2,707바이트로 늘 뿐이다. 이미 많은 브라우저와 서버가 하이브리드 키 설정을 기본으로 쓰는 이유이다(12편).
3. **인증서까지 ML-DSA-44로 바꾸면** 서버 응답이 12,248바이트로 늘어난다. 아직 첫 왕복 안에 들어가지만 여유가 거의 없다. ML-DSA-65나 SLH-DSA-128s를 쓰면 14,600바이트를 넘어 왕복이 하나 늘어난다.

단, 이 계산은 인증서 투명성(CT)을 빼고 센 것이다. 공개 웹의 서버 인증서에는 CT 로그 2곳 이상이 만든 서명(SCT)이 함께 들어가므로, 실제 핸드셰이크에는 서명이 5개(인증서 2장의 서명, CertificateVerify, SCT 2개) 실린다. SCT까지 ML-DSA-44로 바뀌면 서버 응답은 $12{,}248 + 2 \times 2{,}420 = 17{,}088$바이트로 늘어 첫 왕복 한도를 넘는다(Cloudflare는 ML-DSA-44가 핸드셰이크를 약 14.7 KB 키운다고 분석하였다).

![서버 첫 응답의 바이트 구성(handshake_bytes.py 추정값). CT 서명을 뺀 추정값으로, 고정부 244 B에 KEM 암호문, 인증서 2장, CertificateVerify를 더한 값이 X25519+ECDSA 1,619, X25519+RSA-2048 2,584, 하이브리드+ECDSA 2,707, 하이브리드+ML-DSA-44 12,248, 하이브리드+ML-DSA-65 16,195, 하이브리드+SLH-DSA-128s 25,996 B이며, 뒤의 둘은 첫 왕복 한도 14,600 B를 넘는다. KEM을 바꾸는 데 드는 바이트(+1,088)보다 인증서 서명을 바꾸는 데 드는 바이트가 훨씬 크다.](/assets/img/posts/2026-12-25-pqc-11-budget.svg){: width="860" height="410" }
_그림 11-11. 서버 첫 응답의 바이트 구성(추정)_

이 결과 때문에 인증서 체인을 줄이는 연구가 활발하다. 중간 인증서를 미리 저장해 두고 보내지 않는 방법, 인증서 속 서명을 여러 개 묶어 줄이는 방법 등이 IETF에서 논의되고 있다. 13편에서 PQC 인증서를 다룰 때 다시 살펴본다.

---

# 5. 구현 위험

## 5.1 [이론] 크기와 속도 밖의 비용

> **정의 11.6 (상수 시간 구현)** **상수 시간 구현**(constant-time implementation)은 실행 시간, 메모리 접근 위치, 분기 경로가 비밀값에 의존하지 않도록 작성한 구현이다. 이런 구현에서는 시간 측정으로 비밀에 관한 정보를 얻을 수 없다.

새 알고리즘은 수학적 안전성과 별개로 **구현**에서 문제를 일으킬 수 있다. RSA와 타원곡선 암호의 라이브러리는 수십 년 동안 공격과 수정을 거쳤지만, PQC 구현은 이제 그 과정을 지나는 중이다.

- **부채널**(side channel): 계산 시간이나 전력 소모가 비밀값에 따라 달라지면 비밀이 새어 나간다. 2023년 말 발표된 **KyberSlash**는 Kyber(ML-KEM의 전신) 참조 구현과 여러 라이브러리가 나눗셈 명령을 써서, 나눗셈에 걸리는 시간 차이로 비밀키가 새어 나갈 수 있음을 보였다. 따라서 정의 11.6의 상수 시간 구현이 필수이다.
- **복호 실패**: 격자 기반 KEM과 HQC 같은 일부 부호 기반 KEM은 아주 드물게 복호에 실패하며(Classic McEliece는 복호 실패가 없다), 실패 여부가 비밀의 정보를 줄 수 있다(06편 2.3절, 10편 3.3절). 표준 파라미터는 이 확률을 $2^{-128}$ 수준 이하로 맞추지만, 구현이 파라미터를 잘못 쓰면 이 보장이 사라진다.
- **새 코드의 미성숙**: 표준 문서가 확정된 지 얼마 되지 않아, 구현마다 세부 동작이 어긋나거나(04편 4.2절의 Kyber와 ML-KEM) 검증 단계를 빠뜨리는 버그가 생길 수 있다.
- **호환성**: 4절에서 본 것처럼 큰 메시지는 오래된 중간 장비를 거치지 못할 수 있다. UDP를 쓰는 QUIC·DTLS, 그리고 VPN에 쓰는 IKEv2는 메시지 크기 제한이 더 엄격하다.

이런 위험에 대한 대응은 다음과 같다. 직접 구현하지 않고 검증된 라이브러리를 쓴다. 미국 NIST와 캐나다 CCCS가 함께 운영하는 **CMVP**(Cryptographic Module Validation Program)나 한국의 **KCMVP**(암호모듈 검증제도, PQC 검증은 2028년부터 예정, 16편)처럼 공인 기관의 검증을 받은 암호 모듈을 쓴다. 그리고 새 알고리즘에 문제가 생겨도 고전 암호가 안전성을 지켜 주도록 둘을 섞어 쓰는 **하이브리드** 방식을 쓴다. 하이브리드는 12편의 주제이다.

![크기와 속도 밖의 비용인 구현 위험 네 가지. 부채널(시간·전력): KyberSlash(2023~24)에서 나눗셈 시간 차이로 참조 구현의 비밀이 새어 나갔다. 복호 실패: 격자 KEM과 HQC는 아주 드물게 실패하며 실패 여부가 비밀을 드러낼 수 있다(06편). 새 코드의 미성숙: RSA·ECC 라이브러리는 수십 년 검증되었지만 PQC 구현은 이제 막 검증을 시작했다. 호환성: 큰 ClientHello를 못 받는 중간 장비와 QUIC·DTLS·IKEv2의 크기 제한이 있다. 대응은 검증된 라이브러리 사용, 상수 시간 구현, 암호 모듈 검증(CMVP·KCMVP), 그리고 고전 암호와 섞는 하이브리드(12편)이다.](/assets/img/posts/2026-12-25-pqc-11-risks.svg){: width="860" height="360" }
_그림 11-12. PQC 구현 위험과 대응_

---

# 6. 종합

## 6.1 [체험] 측정값으로 그래프 그리기 (Windows)

3.2절에서 잰 속도를 그래프로 그린다. 그래프 라이브러리 없이 SVG 파일을 직접 만드는 짧은 프로그램이다. 아래 코드의 숫자는 이 편의 측정값으로 채워 둔 예시이다. 먼저 그대로 실행해 결과를 확인한 뒤, `KEM`과 `SIG`의 숫자를 **자신의 `speed.sh` 출력값**으로 바꾸어 다시 실행한다.

```python
# chart.py : draw your own measurements as a bar chart (chart.svg) without any library
# Replace the numbers below with the values from your speed.sh output (operations per second).
from math import log10

KEM = {   # name: (keygens/s, encaps/s, decaps/s)
    "X25519":      (45735, 20010, 36961),
    "ML-KEM-512":  (52219, 73950, 47221),
    "ML-KEM-768":  (33795, 53587, 35273),
    "ML-KEM-1024": (22113, 38736, 26087),
}
SIG = {   # name: (sign/s, verify/s)
    "ECDSA-P256":   (60375, 21184),
    "Ed25519":      (43030, 17432),
    "RSA-2048":     (1954, 76771),
    "ML-DSA-44":    (2697, 13781),
    "ML-DSA-65":    (1664, 8875),
    "SLH-DSA-128f": (104, 1698),
}
COLORS = ["#2563eb", "#16a34a", "#d97706"]
X0, SCALE = 150, 70                          # 70 pixels per factor of 10 (log scale)

def bars(title, data, labels, y):
    out = [f'<text x="20" y="{y}" font-size="16" font-weight="700">{title}</text>']
    for k, lab in enumerate(labels):         # legend
        out.append(f'<rect x="{420 + k * 100}" y="{y - 12}" width="14" height="14" fill="{COLORS[k]}"/>'
                   f'<text x="{440 + k * 100}" y="{y}" font-size="13">{lab}</text>')
    y += 15
    top = y                                  # first bar row (grid lines start here)
    for name, values in data.items():
        out.append(f'<text x="{X0 - 8}" y="{y + 9 * len(values)}" font-size="13" text-anchor="end">{name}</text>')
        for k, v in enumerate(values):
            w = SCALE * log10(v)
            out.append(f'<rect x="{X0}" y="{y}" width="{w:.1f}" height="14" fill="{COLORS[k]}"/>'
                       f'<text x="{X0 + w + 5:.1f}" y="{y + 12}" font-size="11">{v:,}</text>')
            y += 16
        y += 10
    return out, top, y

parts, top1, end1 = bars("KEM operations per second (log scale)", KEM, ["keygen", "encaps", "decaps"], 30)
more, top2, y = bars("Signature operations per second (log scale)", SIG, ["sign", "verify"], end1 + 30)
parts += more
for p in range(6):                            # grid lines at 1, 10, 100, ... 100,000 (below each title)
    x = X0 + SCALE * p
    for a, b in [(top1, end1), (top2, y)]:
        parts.insert(0, f'<line x1="{x}" y1="{a}" x2="{x}" y2="{b}" stroke="#ccc" stroke-dasharray="3"/>')
    parts.append(f'<text x="{x}" y="{y + 15}" font-size="11" text-anchor="middle">{10 ** p:,}</text>')
svg = (f'<svg xmlns="http://www.w3.org/2000/svg" width="760" height="{y + 30}" viewBox="0 0 760 {y + 30}" font-family="sans-serif">'
       + "".join(parts) + "</svg>")
open("chart.svg", "w").write(svg)
print(f"chart.svg written: {len(KEM)} KEMs, {len(SIG)} signature algorithms, height {y + 30} px")
```

```powershell
# === Windows PowerShell ===
cd $HOME\pqc\11
& $py chart.py
start chart.svg      # opens chart.svg with the default SVG viewer
```

```text
chart.svg written: 4 KEMs, 6 signature algorithms, height 604 px
```

막대 길이는 로그 눈금이므로 눈금 한 칸이 10배이다. 예시 값으로 그린 결과는 다음과 같다. 자신의 값으로 그린 그래프와 비교해 보면, 절대값은 달라도 알고리즘 사이의 순서와 비율은 비슷할 것이다.

![chart.py가 만든 그래프(예시 값). 위쪽은 KEM 4종(X25519, ML-KEM-512, ML-KEM-768, ML-KEM-1024)의 초당 키 생성·캡슐화·역캡슐화 횟수, 아래쪽은 서명 알고리즘 6종(ECDSA-P256, Ed25519, RSA-2048, ML-DSA-44, ML-DSA-65, SLH-DSA-128f)의 초당 서명·검증 횟수를 로그 눈금 막대로 나타낸다.](/assets/img/posts/2026-12-25-pqc-11-chart.svg){: width="760" height="604" }
_그림 11-13. chart.py가 그린 처리량 그래프(예시 값)_

## 6.2 [이론] 실측이 알려 주는 것

지금까지의 측정을 한 표로 정리하면 PQC 전환의 부담이 어디에 있는지 분명해진다(표 11-3, 그림 11-14).

**표 11-3.** 실측 결과의 종합

| 구분 | 속도 | 크기 | 전환 부담 |
|---|---|---|---|
| KEM (ML-KEM-768) | X25519와 비슷하거나 빠름 | 핸드셰이크당 약 +2 KB | 작다. 이미 기본값이 되어 가는 중 (12편) |
| 서명 (ML-DSA-44) | 서명은 ECDSA의 약 22분의 1, RSA보다 빠름. 검증 충분 | 서버 응답 약 +10 KB (CT 포함 시 약 +14 KB) | 크다. 인증서·PKI 전체가 바뀌어야 함 (13편) |
| 서명 (SLH-DSA) | 서명이 매우 느림 | 서버 응답 약 +23 KB | 루트 CA·펌웨어 서명 같은 특수 용도 |

정리하면, **키 설정은 바꾸기 쉽고 서명은 바꾸기 어렵다.** 키 설정은 크기가 조금 늘 뿐 속도 손해가 없고, 양쪽 소프트웨어만 바꾸면 된다. 서명은 크기가 크게 늘고, 인증서를 발급하는 CA부터 검증하는 모든 클라이언트까지 함께 바뀌어야 한다. 게다가 02편 4절에서 본 '지금 수집하고 나중에 해독하는'(harvest now, decrypt later, HNDL) 공격은 키 설정을 노리므로, 키 설정이 더 급하기도 하다. 그래서 세계는 2023년 무렵부터 키 설정을 먼저 바꾸고 있고, 인증서는 그다음 단계로 준비하고 있다.

![실측의 결론. KEM(ML-KEM-768)은 속도가 X25519와 비슷하거나 빠르고 크기는 +2 KB 정도라 전환 부담이 작아 이미 기본값이 되어 가고 있다(12편). 서명(ML-DSA-44)은 서명 속도가 ECDSA의 1/22이지만 검증은 충분하고, 서버 응답이 +10 KB(CT 포함 시 약 +14 KB) 늘어 인증서·PKI 전환 부담이 크다(13편). 서명(SLH-DSA)은 서명이 매우 느리고 서버 응답이 +23 KB 늘어 루트 CA·펌웨어 같은 특수 용도에 쓴다. 그래서 세계는 키 설정을 먼저 바꾸고(2023~) 인증서는 그다음에 바꾸고 있다.](/assets/img/posts/2026-12-25-pqc-11-verdict.svg){: width="860" height="300" }
_그림 11-14. 실측 결과의 결론_

---

# 7. 요약

- PQC 전환의 영향은 TLS 1.3 핸드셰이크의 네 값, 즉 KEM 공개키, KEM 암호문, 인증서(공개키·서명), CertificateVerify 서명으로 설명된다.
- **크기**: ML-KEM-768의 공개키·암호문은 X25519의 약 35배(합계 약 2.3 KB)이고, ML-DSA-44의 서명은 ECDSA P-256의 약 34배이다.
- **속도**: ML-KEM-768은 X25519와 비슷하거나 빠르다. ML-DSA-44의 서명은 ECDSA보다 약 22배 느리지만 RSA-2048보다 빠르다. RSA의 서명·검증 속도 차이(실측 약 39배)는 제곱-곱셈 횟수로 설명된다.
- **레거시 서버**(OpenSSL 3.0)에서는 고전 알고리즘의 속도는 같지만 ML-KEM을 아예 쓸 수 없다.
- **네트워크**: 하이브리드 ClientHello는 패킷 2개로 나뉘고, ML-DSA 인증서 체인은 서버 응답을 TCP 초기 혼잡 윈도(14,600바이트) 가까이 키우고, CT 서명(SCT)까지 바뀌면 한도를 넘어 왕복이 하나 늘어난다.
- **구현 위험**: 부채널(KyberSlash), 격자 KEM·HQC의 복호 실패, 미성숙한 새 코드, 중간 장비 호환성이 있으며, 검증된 모듈과 하이브리드로 대응한다.
- 키 설정은 바꾸기 쉽고 급하며, 서명은 바꾸기 어렵다. 다음 12편에서는 Ubuntu 26.04에 nginx를 설치하여 하이브리드 키 설정을 쓰는 TLS 1.3 서버를 직접 만든다.

---

# 확인 문제

> **문제 1.** TLS 1.3 핸드셰이크에서 PQC 전환의 영향을 받지 **않는** 것은?  
> ① ClientHello의 key_share  
> ② 서버 인증서의 서명  
> ③ CertificateVerify  
> ④ 핸드셰이크 이후 데이터를 보호하는 AES
{: .prompt-tip }

**정답:** **④** 대칭키 암호는 키 길이만 충분하면 양자컴퓨터에도 안전하므로 바꿀 필요가 없다. 나머지는 공개키 암호의 값이다(1.2절).

> **문제 2.** `sizes.sh` 측정에서 ML-KEM-768의 공개키와 암호문 크기로 옳은 것은?  
> ① 32바이트, 32바이트  
> ② 800바이트, 768바이트  
> ③ 1,184바이트, 1,088바이트  
> ④ 2,420바이트, 1,312바이트
{: .prompt-tip }

**정답:** **③** ①은 X25519, ②는 ML-KEM-512이며, ④의 수는 ML-DSA-44의 서명과 공개키이다(2.2절).

> **문제 3.** `speed.sh`의 결과에 대한 설명으로 옳은 것은?  
> ① ML-KEM-768은 X25519보다 10배 이상 느리다  
> ② ML-KEM-768은 X25519와 비슷하거나 빠르며, KEM 전환의 대가는 주로 크기이다  
> ③ ML-DSA-44의 서명은 ECDSA보다 빠르다  
> ④ RSA-2048은 서명이 검증보다 빠르다
{: .prompt-tip }

**정답:** **②** ML-KEM-768의 캡슐화는 X25519보다 약 2.7배 빠르다. ML-DSA-44의 서명은 ECDSA보다 약 22배 느리고, RSA는 검증이 서명보다 약 39배 빠르다(3.2절).

> **문제 4.** RSA에서 검증이 서명보다 훨씬 빠른 가장 큰 이유는?  
> ① 검증은 해시만 계산하기 때문에  
> ② 공개 지수 $e = 65537$은 작아서 제곱-곱셈이 17번이면 되지만, 개인 지수 $d$는 약 2,048비트이기 때문에  
> ③ 검증은 GPU에서 실행되기 때문에  
> ④ 서명에는 난수가 필요하기 때문에
{: .prompt-tip }

**정답:** **②** 곱셈 횟수는 지수의 비트 수와 1인 비트 수로 정해진다(정리 11.1, 따름정리 11.2).

> **문제 5.** 초기 혼잡 윈도가 14,600바이트일 때, 서버의 첫 응답이 16,195바이트이면 필요한 왕복 수는?  
> ① 1  
> ② 2  
> ③ 3  
> ④ 4
{: .prompt-tip }

**정답:** **②** $\lceil \log_2(16{,}195 / 14{,}600 + 1) \rceil = \lceil \log_2 2.11 \rceil = 2$이다(정리 11.3, 4.2절).

> **문제 6.** 하이브리드 키 설정(당시 X25519Kyber768, 지금의 X25519MLKEM768)을 켰을 때 일부 네트워크에서 접속 문제가 생긴 원인으로 가장 알맞은 것은?  
> ① ML-KEM의 계산이 너무 느려서  
> ② ClientHello가 커져 패킷 2개로 나뉘었고, 일부 중간 장비가 이를 처리하지 못해서  
> ③ 서버 인증서가 만료되어서  
> ④ AES 키가 짧아서
{: .prompt-tip }

**정답:** **②** ClientHello가 MSS(1,460바이트)를 넘어 둘로 나뉘면 첫 패킷만 보고 판단하는 장비가 오동작할 수 있다(4.1절, 4.2절).

> **문제 7.** 실측 결과에 비추어 볼 때 PQC 전환에 대한 설명으로 가장 알맞은 것은?  
> ① 서명이 키 설정보다 바꾸기 쉬우므로 먼저 바꾼다  
> ② 키 설정은 크기가 조금 늘 뿐 속도 손해가 없어 먼저 바꾸고 있고, 서명은 인증서 체인이 크게 늘어 더 어렵다  
> ③ PQC는 모든 면에서 레거시 암호보다 느리다  
> ④ PQC로 바꾸면 대칭키 암호도 함께 바꾸어야 한다
{: .prompt-tip }

**정답:** **②** 키 설정은 '지금 수집하고 나중에 해독하는' 공격 때문에 더 급하기도 하다(6.2절).

---

# 연습 문제

이 절의 각 예제는 풀이 전체를 먼저 보여 준다. 이어지는 연습은 바로 앞 예제와 같은 방법으로 풀도록 구성하였으므로, 막히면 예제의 풀이 단계를 그대로 따라가면 된다.

## 예제

> **예제 11.1** (가) 4.2절 `handshake_bytes.py`의 가정(CH_BASE 500, SH_BASE 90, OTHER 150, CERT_FIXED 500바이트, 인증서 2장, MSS 1,460바이트, 초기 혼잡 윈도 14,600바이트)으로, 하이브리드 키 설정 X25519MLKEM768과 ML-DSA-87 인증서를 쓰는 핸드셰이크의 ClientHello 크기와 패킷 수, 서버 첫 응답의 크기·패킷 수·왕복 수를 손으로 계산하라. ML-DSA-87의 공개키는 2,592바이트, 서명은 4,627바이트이다(2.2절). (나) 지수 $k = 45$일 때 제곱-곱셈 알고리즘의 계산 과정을 단계별로 적고, 곱셈 횟수가 정리 11.1의 $L + W - 2$와 같음을 확인하라.
{: .prompt-info }

**풀이.** (가) `handshake_bytes.py`의 두 함수를 그대로 따라 계산한다.

1. **ClientHello**: CH_BASE에 `key_share` 항목의 머리(그룹 번호와 길이) 4바이트와 클라이언트 몫을 더한다. X25519MLKEM768의 클라이언트 몫은 ML-KEM-768 공개키 1,184바이트와 X25519 공개키 32바이트를 합한 1,216바이트이므로 $500 + 4 + 1{,}216 = 1{,}720$바이트이다. 패킷 수는 $\lceil 1{,}720 / 1{,}460 \rceil = 2$개이다.
2. **인증서 한 장**: CERT_FIXED + 공개키 + 서명 $= 500 + 2{,}592 + 4{,}627 = 7{,}719$바이트이고, 루트를 뺀 2장이면 $15{,}438$바이트이다.
3. **서버 첫 응답**: SH_BASE + 머리 4바이트 + 서버 몫 + 인증서 2장 + CertificateVerify 서명 + OTHER이다. 서버 몫은 ML-KEM-768 암호문 1,088바이트와 X25519 32바이트를 합한 1,120바이트이므로 $90 + 4 + 1{,}120 + 15{,}438 + 4{,}627 + 150 = 21{,}429$바이트이다.
4. **패킷 수**: $1{,}460 \times 14 = 20{,}440 < 21{,}429 \le 21{,}900 = 1{,}460 \times 15$이므로 15개이다.
5. **왕복 수**: 정리 11.3에서 $I = 14{,}600$이므로 $\lceil \log_2(21{,}429 / 14{,}600 + 1) \rceil = \lceil \log_2 2.468 \rceil$이다. $2^1 = 2 < 2.468 \le 4 = 2^2$이므로 왕복 수는 2이다. 첫 왕복에 14,600바이트를 보내고 남은 $21{,}429 - 14{,}600 = 6{,}829$바이트를 두 번째 왕복에 보낸다.

(나) $45 = 32 + 8 + 4 + 1$이므로 이진수로 $101101_2$이고, $L = 6$, $W = 4$이다. 맨 위 비트는 시작값 $x$ 자체이고, 다음 비트부터 한 자리씩 내려가며 매번 제곱하고 그 비트가 1이면 $x$를 한 번 더 곱한다.

1. 시작: 맨 위 비트 1 → $x^{1}$ (곱셈 0번)
2. 비트 0: 제곱 → $x^{2}$ (누적 1번)
3. 비트 1: 제곱 → $x^{4}$, 곱셈 → $x^{5}$ (누적 3번)
4. 비트 1: 제곱 → $x^{10}$, 곱셈 → $x^{11}$ (누적 5번)
5. 비트 0: 제곱 → $x^{22}$ (누적 6번)
6. 비트 1: 제곱 → $x^{44}$, 곱셈 → $x^{45}$ (누적 8번)

제곱 5번과 곱셈 3번으로 모두 8번이며, $L + W - 2 = 6 + 4 - 2 = 8$과 같다.

> **예제 11.2** 예제 11.1 (가)의 계산을 4.2절의 `handshake_bytes.py`로 확인하라. ML-DSA-87을 `SIG` 사전과 출력 목록에 추가한 사본 `handshake_ex.py`를 만들어 실행한다.
{: .prompt-info }

**풀이.** 원본에서 바꿀 곳은 두 군데이다. `SIG` 사전의 마지막 항목 `"SLH-DSA-128s": (32, 7856)}` 뒤에 ML-DSA-87의 (공개키, 서명) 크기를 넣고, 출력 목록의 마지막 쌍 `("X25519MLKEM768", "SLH-DSA-128s")` 뒤에 새 쌍을 넣는다. 아래 명령은 파일 내용을 읽어 이 두 문자열을 바꾼 뒤(`Replace`) 사본으로 저장하고 실행한다. 원본은 바뀌지 않는다. `$py`는 0절에서 정한 변수이다.

```powershell
# === Windows PowerShell ===
cd $HOME\pqc\11
$t = Get-Content handshake_bytes.py -Raw
$t = $t.Replace('"SLH-DSA-128s": (32, 7856)}', '"SLH-DSA-128s": (32, 7856), "ML-DSA-87": (2592, 4627)}')
$t = $t.Replace('("X25519MLKEM768", "SLH-DSA-128s")]', '("X25519MLKEM768", "SLH-DSA-128s"), ("X25519MLKEM768", "ML-DSA-87")]')
Set-Content handshake_ex.py $t
& $py handshake_ex.py
```

```text
key exchange    certificates  ClientHello pkts  server pkts RTTs
X25519          ECDSA-P256            536    1   1,619    2    1
X25519          RSA-2048              536    1   2,584    2    1
X25519MLKEM768  ECDSA-P256          1,720    2   2,707    2    1
X25519MLKEM768  ML-DSA-44           1,720    2  12,248    9    1
X25519MLKEM768  ML-DSA-65           1,720    2  16,195   12    2
X25519MLKEM768  SLH-DSA-128s        1,720    2  25,996   18    2
X25519MLKEM768  ML-DSA-87           1,720    2  21,429   15    2

TCP sends at most 14,600 bytes in the first round trip; more bytes need another round trip.
```

출력은 다음과 같이 해석한다.

1. 앞의 여섯 줄은 4.2절의 출력과 같다. 원본의 계산은 바뀌지 않았다는 뜻이다.
2. 새 마지막 줄의 ClientHello 1,720바이트(2패킷), 서버 응답 21,429바이트(15패킷), 왕복 2는 예제 11.1 (가)의 손 계산과 모두 같다.
3. ML-DSA-87 체인은 ML-DSA-65 체인(16,195바이트)보다 5,234바이트 크고, 서명을 모두 SLH-DSA-128s로 바꾼 극단적인 경우(25,996바이트)보다는 작다. 키 설정은 모든 줄에서 같으므로 차이는 모두 인증서 2장과 CertificateVerify의 서명·공개키에서 온다.
4. 이 프로그램은 측정이 아니라 고정된 수로 계산하므로 출력은 누가 실행해도 같다.

## 기본 연습

> **연습 11.1** 키 설정은 X25519 그대로 두고 인증서만 ML-DSA-44로 바꾼 핸드셰이크의 ClientHello 크기와 패킷 수, 서버 첫 응답의 크기·패킷 수·왕복 수를 예제 11.1 (가)의 방법으로 구하라. 하이브리드 키 설정과 ML-DSA-44를 함께 쓴 경우(12,248바이트)와 비교하여, 서버 응답 크기의 차이가 무엇에서 오는지 설명하라.
{: .prompt-tip }

**풀이:**

1. ClientHello는 $500 + 4 + 32 = 536$바이트로 패킷 1개이다.
2. ML-DSA-44 인증서 한 장은 $500 + 1{,}312 + 2{,}420 = 4{,}232$바이트, 2장은 $8{,}464$바이트이다.
3. 서버 첫 응답은 $90 + 4 + 32 + 8{,}464 + 2{,}420 + 150 = 11{,}160$바이트이다.
4. 패킷 수는 $1{,}460 \times 7 = 10{,}220 < 11{,}160 \le 11{,}680 = 1{,}460 \times 8$이므로 8개이다.
5. $11{,}160 \le 14{,}600$이므로 왕복 수는 1이다. 식으로도 $\lceil \log_2(11{,}160/14{,}600 + 1) \rceil = \lceil \log_2 1.764 \rceil = 1$이다.
6. 하이브리드의 경우와의 차이는 $12{,}248 - 11{,}160 = 1{,}088$바이트로, 서버 몫이 32바이트에서 1,120바이트로 늘어난 만큼, 곧 ML-KEM-768 암호문의 크기이다. 서버 응답에서 키 설정이 차지하는 몫은 이것뿐이고, 나머지 대부분은 인증서와 서명이 차지한다.

> **연습 11.2** 어느 회사의 VPN 터널은 MTU가 1,400바이트이다(IPv4, 선택 헤더 없음). 이 경로에서 MSS와 초기 혼잡 윈도(10패킷)를 구하고, X25519MLKEM768 + ML-DSA-44 핸드셰이크의 ClientHello 패킷 수, 서버 첫 응답(12,248바이트)의 패킷 수와 왕복 수를 구하라. CT 로그 서명(SCT) 2개까지 ML-DSA-44로 바뀌어 서버 응답이 17,088바이트가 되면 왕복 수는 얼마인가?
{: .prompt-tip }

**풀이:**

1. 정의 11.3에 따라 MSS $= 1{,}400 - 40 = 1{,}360$바이트이고, 초기 혼잡 윈도는 $10 \times 1{,}360 = 13{,}600$바이트이다.
2. ClientHello 1,720바이트는 $\lceil 1{,}720 / 1{,}360 \rceil = 2$개 패킷이다.
3. 서버 응답 12,248바이트는 $1{,}360 \times 9 = 12{,}240$보다 8바이트 크므로 $\lceil 12{,}248 / 1{,}360 \rceil = 10$개 패킷이다. MTU 1,500에서는 9개였다.
4. $12{,}248 \le 13{,}600$이므로 왕복 수는 1이다. 패킷이 10개로 초기 혼잡 윈도를 꽉 채우지만 넘지는 않는다.
5. SCT까지 바뀐 17,088바이트는 $13{,}600 < 17{,}088 \le 13{,}600 \times 3 = 40{,}800$이므로 왕복 수가 2이다. 식으로는 $\lceil \log_2(17{,}088 / 13{,}600 + 1) \rceil = \lceil \log_2 2.256 \rceil = 2$이다. MTU 1,500에서도 2였으므로(4.2절), 이 경우 MTU가 작아진 영향은 패킷 수에만 나타난다.

> **연습 11.3** 따름정리 11.2의 방법으로 RSA-3072($e = 65537$, CRT 사용)의 서명과 검증의 비용 비를 어림하고, 3.2절의 실측값(서명 초당 699.5번, 검증 초당 36,148.5번)과 비교하라. RSA-2048보다 비가 커지는 이유도 설명하라.
{: .prompt-tip }

**풀이:**

1. **검증**: $e = 65537$은 $L = 17$, $W = 2$이므로 곱셈은 $17 + 2 - 2 = 17$번이다. 모듈러스 길이와 상관없이 같다.
2. **서명**: CRT를 쓰면 $\bmod p$와 $\bmod q$(각 1,536비트)에서 지수 약 1,536비트로 두 번 계산한다. 1인 비트가 약 절반이므로 한 번에 곱셈은 약 $1{,}536 + 768 - 2 = 2{,}302$번이다.
3. 1,536비트 수의 곱셈 한 번은 3,072비트 곱셈의 약 4분의 1 비용이므로, 서명 비용은 3,072비트 곱셈 단위로 약 $2 \times 2{,}302 \times \tfrac{1}{4} = 1{,}151$이다.
4. 비용 비는 약 $1{,}151 / 17 \approx 68$이다. 실측 비는 $36{,}148.5 / 699.5 \approx 52$로 어림값과 자릿수가 같다.
5. RSA-2048의 어림값 45(실측 약 39)보다 커지는 이유는, 검증의 곱셈 횟수는 지수 $e$로 고정되어 17번 그대로인 반면 서명의 곱셈 횟수는 개인 지수의 비트 수에 비례해 늘기 때문이다. 키를 길게 할수록 RSA 서버의 서명 부담이 검증보다 빠르게 커진다.

## 실습 연습

> **연습 11.4** 예제 11.2의 `handshake_ex.py`에서 MSS만 1,360바이트로 바꾼 사본 `handshake_vpn.py`를 만들어 실행하고, 연습 11.2의 답과 비교하라.
{: .prompt-tip }

**풀이:** 원본의 `MSS = 1460` 뒤에는 공백과 주석이 이어지므로, 뒤의 공백까지 포함한 `'MSS = 1460 '`을 바꾸면 그 줄만 정확히 바뀐다. 초기 혼잡 윈도는 `IW = 10 * MSS`로 계산되므로 따로 고칠 필요가 없다. 주석의 `MTU = 1500`은 설명일 뿐이어서 결과에 영향을 주지 않는다.

```powershell
# === Windows PowerShell ===
cd $HOME\pqc\11
$t = Get-Content handshake_ex.py -Raw
$t = $t.Replace('MSS = 1460 ', 'MSS = 1360 ')
Set-Content handshake_vpn.py $t
& $py handshake_vpn.py
```

```text
key exchange    certificates  ClientHello pkts  server pkts RTTs
X25519          ECDSA-P256            536    1   1,619    2    1
X25519          RSA-2048              536    1   2,584    2    1
X25519MLKEM768  ECDSA-P256          1,720    2   2,707    2    1
X25519MLKEM768  ML-DSA-44           1,720    2  12,248   10    1
X25519MLKEM768  ML-DSA-65           1,720    2  16,195   12    2
X25519MLKEM768  SLH-DSA-128s        1,720    2  25,996   20    2
X25519MLKEM768  ML-DSA-87           1,720    2  21,429   16    2

TCP sends at most 13,600 bytes in the first round trip; more bytes need another round trip.
```

ML-DSA-44 줄의 서버 응답 10패킷, 왕복 1과 마지막 줄의 13,600바이트는 연습 11.2의 답과 같다. 바이트 수는 MSS와 무관하므로 그대로이고, 바뀐 것은 패킷 수뿐이다. ML-DSA-44(9 → 10), SLH-DSA-128s(18 → 20), ML-DSA-87(15 → 16)에서 패킷이 늘었지만 왕복 수는 어느 줄도 바뀌지 않았다. 이 표의 경우들은 MTU가 1,400바이트로 줄어도 왕복 수의 경계를 넘지 않는다는 뜻이다. 다만 ML-DSA-44 줄은 초기 혼잡 윈도를 패킷 10개로 꽉 채우므로, 서버 응답이 1,352바이트($13{,}600 - 12{,}248$)만 더 커져도 왕복이 하나 늘어난다.

> **연습 11.5** Ubuntu 26.04에서 2.2절의 `sizes.sh`에 SLH-DSA-SHA2-192s 줄을 추가해 실행하라. 실행 전에 PUB, PRIV, OUT 값을 예측하고, 그 값을 Windows의 `handshake_ex.py`에 넣어 모든 서명을 SLH-DSA-192s로 바꾼 핸드셰이크의 서버 응답 크기와 왕복 수를 구하라.
{: .prompt-tip }

**풀이:** 먼저 예측한다. SLH-DSA-192s($n = 24$)의 공개키는 $2n = 48$바이트, 서명은 FIPS 205가 정한 16,224바이트이다(09편 4.3절). 개인키는 $4n = 96$바이트이며, 2.2절에서 SLH-DSA-128s의 PRIV가 원시 개인키 64바이트에 형식 정보 20바이트를 더한 84바이트였으므로 같은 구조라면 $96 + 20 = 116$바이트가 된다. 따라서 새 줄은 PUB 48, PRIV 116, OUT 16224로 예상된다.

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/11
echo 'sig SLH-DSA-192s -algorithm SLH-DSA-SHA2-192s' >> sizes.sh
bash sizes.sh | grep -E "ALGORITHM|SLH"
```

출력에는 머리줄과 함께 2.2절과 같은 SLH-DSA-128s·128f 두 줄(32, 84, 7856과 32, 84, 17088)이 먼저 나오고, 마지막에 새 SLH-DSA-192s 줄이 나온다. PUB와 OUT은 표준이 정한 값이므로 48과 16224가 나와야 하고, PRIV가 116이면 예측대로이다. 이어 Windows에서 이 크기를 `handshake_ex.py`에 넣는다.

```powershell
# === Windows PowerShell ===
cd $HOME\pqc\11
$t = Get-Content handshake_ex.py -Raw
$t = $t.Replace('"ML-DSA-87": (2592, 4627)}', '"ML-DSA-87": (2592, 4627), "SLH-DSA-192s": (48, 16224)}')
$t = $t.Replace('("X25519MLKEM768", "ML-DSA-87")]', '("X25519MLKEM768", "ML-DSA-87"), ("X25519MLKEM768", "SLH-DSA-192s")]')
Set-Content handshake_slh.py $t
& $py handshake_slh.py
```

출력의 앞 일곱 줄은 예제 11.2와 같고, 마지막에 다음 줄이 추가된다.

```text
X25519MLKEM768  SLH-DSA-192s        1,720    2  51,132   36    3
```

이 값은 손으로도 확인할 수 있다. 인증서 2장이 $2 \times (500 + 48 + 16{,}224) = 33{,}544$바이트, CertificateVerify가 16,224바이트, 나머지가 $90 + 4 + 1{,}120 + 150 = 1{,}364$바이트이므로 합은 51,132바이트이다. $14{,}600 \times 3 = 43{,}800 < 51{,}132 \le 14{,}600 \times 7 = 102{,}200$이므로 왕복 수는 3이다. 서명을 모두 SLH-DSA-192s로 바꾸면 추가 왕복이 둘이나 생기므로, SLH-DSA는 서명 연산이 드문 루트 CA나 펌웨어에 알맞다는 6.2절의 결론을 다시 확인할 수 있다. 다만 루트가 중간 인증서에 한 서명은 핸드셰이크마다 전송되므로 크기 부담은 남는다.

## 응용 연습

> **연습 11.6** 한 은행이 지금 X25519 키 설정과 ECDSA-P256 인증서를 쓰는 인터넷 뱅킹 웹 서비스(공개 웹, 인증서 투명성 사용)를 PQC로 전환하려 한다. 이 편의 측정·계산만을 근거로 (1) 무엇을 먼저 바꿀지, (2) 인증서 서명 알고리즘으로 무엇을 고를지, (3) 서버 응답을 첫 왕복 안에 유지하는 방법, (4) 전환 전에 점검할 구현 위험을 담은 단계별 전환 계획을 작성하라.
{: .prompt-tip }

**풀이 방향:**

- **(1) 키 설정 먼저**: 하이브리드 X25519MLKEM768로 바꾸면 서버 응답은 1,088바이트만 늘고(연습 11.1), ML-KEM-768의 속도는 X25519와 비슷하거나 빠르다(3.2절). '지금 수집하고 나중에 해독하는' 공격이 노리는 것도 키 설정이므로 가장 급하다(6.2절). 다만 ClientHello가 1,720바이트로 패킷 2개가 되므로, 사내 방화벽·부하 분산기가 나뉜 ClientHello를 처리하는지 먼저 시험해야 한다(정의 11.5). 레거시 서버의 OpenSSL 3.0은 ML-KEM을 아예 모르므로 소프트웨어 교체가 출발점이다(3.3절).
- **(2) 인증서 서명**: 핸드셰이크 크기로 보면 ML-DSA-44 체인(12,248바이트)만 첫 왕복 안에 들어가고, ML-DSA-65(16,195), ML-DSA-87(21,429), SLH-DSA-128s(25,996)는 왕복이 하나 늘어난다(예제 11.2). 서버의 서명 처리량은 ML-DSA-44가 ECDSA-P256의 약 22분의 1이므로(3.2절) 초당 연결 수에 맞추어 CPU 용량을 다시 계산해야 한다. SLH-DSA는 발급할 때 한 번만 서명하는 루트 CA에 어울린다(그림 11-5).
- **(3) 첫 왕복 유지**: SCT 2개까지 ML-DSA-44가 되면 17,088바이트로 한도를 넘는다(4.2절). 중간 인증서를 클라이언트에 미리 두어 리프 인증서 1장만 보내면 ML-DSA-65 체인도 $16{,}195 - (500 + 1{,}952 + 3{,}309) = 10{,}434$바이트로 첫 왕복 안에 들어간다. 인증서 서명을 묶어 줄이는 IETF의 논의도 지켜볼 대상이다(4.2절). QUIC(HTTP/3)를 쓴다면 주소 확인 전 3배 제한 때문에 TCP보다 먼저 왕복이 늘 수 있다는 점(4.1절)도 계산에 넣는다.
- **(4) 구현 위험**: 부채널(KyberSlash)과 미성숙한 새 코드에 대비해 직접 구현하지 않고 상수 시간으로 구현된 검증 라이브러리, CMVP·KCMVP 검증 모듈을 쓴다. 새 알고리즘에 문제가 생겨도 고전 암호가 안전성을 지키도록 하이브리드 구성을 유지한다(5.1절).
- **단계 순서의 근거**: '키 설정은 바꾸기 쉽고 급하며, 서명은 바꾸기 어렵다'는 6.2절의 결론에 맞추어 1단계 하이브리드 키 설정, 2단계 시험 환경의 PQC 인증서와 크기·CPU 검증, 3단계 공개 웹 인증서 전환의 순서로 쓰고, 각 단계의 판단 근거로 이 편의 수치를 인용하면 된다.

---

# 심화 문제

> **문제 1.** 자신의 컴퓨터에서 얻은 `sizes.sh`와 `speed.sh` 결과로 표 11-2를 다시 계산하라. 처리량 비율이 이 편의 값과 크게 다른 알고리즘이 있다면, 그 원인을 CPU 명령어 확장(AVX2 등)과 측정 조건의 관점에서 설명하라.
{: .prompt-tip }

**풀이 방향:** 크기 비율은 알고리즘 명세로 정해지므로 같은 값이 나와야 한다. 처리량은 CPU에 따라 달라지지만, ML-KEM과 ML-DSA는 NTT를 벡터 명령으로 가속하는 구현이 많아 CPU 세대에 따라 비율이 달라질 수 있다.

> **문제 2.** 클라이언트가 중간 CA 인증서를 미리 가지고 있어 서버가 리프 인증서 1장만 보낸다고 하자. `handshake_bytes.py`의 가정으로 X25519MLKEM768 + ML-DSA-65와 X25519MLKEM768 + SLH-DSA-128s의 서버 첫 응답 크기와 왕복 수를 각각 구하라.
{: .prompt-tip }

**풀이 방향:** 인증서 1장의 크기는 `CERT_FIXED + 공개키 + 서명`이다. ML-DSA-65는 $16{,}195 - (500 + 1{,}952 + 3{,}309) = 10{,}434$바이트로 왕복 1번, SLH-DSA-128s는 $25{,}996 - (500 + 32 + 7{,}856) = 17{,}608$바이트로 여전히 왕복 2번이다(정리 11.3). 중간 인증서를 생략하는 방법만으로는 SLH-DSA 체인의 왕복 증가를 막을 수 없다.

---

# 핵심 용어

| 용어 | 영문 | 뜻 |
|---|---|---|
| 원시 공개키 | raw public key | 알고리즘 명세가 정의하는 공개키 바이트열 자체(정의 11.1) |
| 인코딩된 공개키 | encoded public key | 원시 공개키를 OID와 함께 DER로 감싼 구조(정의 11.1) |
| 처리량 | throughput | 단위 시간당 연산 횟수(정의 11.2) |
| 제곱-곱셈 알고리즘 | square-and-multiply | 지수의 비트를 따라 제곱과 곱셈으로 거듭제곱을 계산하는 방법(정리 11.1) |
| 중국인의 나머지 정리 | Chinese remainder theorem, CRT | 법 $n = pq$의 계산을 법 $p$와 법 $q$의 계산으로 나누는 정리 |
| 최대 전송 단위 | maximum transmission unit, MTU | 한 링크가 단편화 없이 전달하는 IP 패킷의 최대 크기(정의 11.3) |
| 최대 세그먼트 크기 | maximum segment size, MSS | TCP 세그먼트 하나에 실리는 데이터의 최대 크기(정의 11.3) |
| 분할 | segmentation | TCP가 MSS보다 큰 데이터를 여러 세그먼트로 나누는 것(IP 단편화와 구별) |
| 인증서 투명성 | Certificate Transparency, CT | 발급된 인증서를 공개 로그에 기록하고, 로그의 서명(SCT)을 인증서에 담는 체계 |
| 혼잡 윈도 | congestion window | ACK 없이 보낼 수 있는 데이터의 상한(정의 11.4) |
| 느린 시작 | slow start | 혼잡 윈도를 왕복마다 두 배로 늘리는 TCP 동작(정의 11.4) |
| 증폭 공격 | amplification attack | 위조한 출발지 주소로 작은 요청을 보내 큰 응답을 피해자에게 보내게 하는 공격 |
| 프로토콜 경직화 | protocol ossification | 중간 장비가 새로운 형태의 정상 트래픽을 처리하지 못하는 현상(정의 11.5) |
| 부채널 | side channel | 실행 시간·전력 등 계산의 물리적 부산물을 통한 정보 누출 경로 |
| 상수 시간 구현 | constant-time implementation | 실행 시간 등이 비밀값에 의존하지 않는 구현(정의 11.6) |
| 복호 실패 | decryption failure | 올바른 키로도 KEM 역캡슐화가 다른 값을 내는 사건 |

# 참고문헌

1. NIST, *FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard*, 2024.
2. NIST, *FIPS 204: Module-Lattice-Based Digital Signature Standard*, 2024.
3. NIST, *FIPS 205: Stateless Hash-Based Digital Signature Standard*, 2024.
4. E. Rescorla, *RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3*, IETF, 2018.
5. J. Chu, N. Dukkipati, Y. Cheng, M. Mathis, *RFC 6928: Increasing TCP's Initial Window*, IETF, 2013.
6. J. Iyengar, M. Thomson (Eds.), *RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport*, IETF, 2021.
7. B. Laurie, E. Messeri, R. Stradling, *RFC 9162: Certificate Transparency Version 2.0*, IETF, 2021.
8. IETF, *RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3*, 2026.
9. D. J. Bernstein 외, "KyberSlash: Exploiting secret-dependent division timings in Kyber implementations," 2024.
10. OpenSSL Project, *openssl-speed(1)*, OpenSSL 3.5 매뉴얼.
11. D. Benjamin 외, *tldr.fail* — TLS ClientHello 분할을 처리하지 못하는 중간 장비 사례 모음, 2024.
12. B. Westerbaan, "The state of the post-quantum Internet," *The Cloudflare Blog*, 2024 (인증서 체인 크기와 초기 혼잡 윈도 분석).
