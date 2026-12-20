---
title: "[양자내성암호의 기초] 13. 양자내성 인증서와 PKI — ML-DSA 인증서 체인의 구축과 크기"
date: 2026-12-27 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - ML-DSA
  - X.509
  - PKI
  - 인증서
  - nginx
  - 머클 트리 인증서
math: true
mermaid: false
---

> 12편에서 키 설정을 하이브리드로 바꾸었지만, 그 서버의 인증서는 여전히 ECDSA였다. 키 설정은 '지금 수집하고 나중에 해독하는' 공격에 대비하는 일이고, 인증서는 양자컴퓨터가 등장한 뒤 **실시간으로 서버를 사칭하는** 공격에 대비하는 일이다. 이 편에서는 공개키 인증서와 인증 경로의 원리를 정리하고, ML-DSA로 루트 CA부터 서버까지 인증서 체인을 직접 발급한다. 이어서 그 체인을 nginx에 적용하여 최신 클라이언트와 구형 클라이언트가 각각 어떻게 반응하는지 확인하고, 인증서의 크기가 핸드셰이크에 주는 부담을 계산과 실측으로 비교한다. 끝으로 복합 서명과 머클 트리 인증서 같은 다른 전환 방법을 살펴본다.
{: .prompt-info }

## 학습 목표

이 편을 마치면 다음을 할 수 있다.

1. X.509 인증서의 구성 요소와 인증 경로의 검증 과정을 설명하고, 인증 경로의 안전성이 각 단계 서명의 위조 불가능성으로 환원됨을 증명의 흐름에 따라 설명할 수 있다.
2. OpenSSL로 ML-DSA와 SLH-DSA를 쓰는 3단계 인증서 체인을 발급하고, 인증서 안에서 공개키와 서명이 차지하는 크기를 확인할 수 있다.
3. nginx에 ML-DSA 인증서를 적용하고, 구형 클라이언트와의 호환 문제를 이중 인증서로 해결할 수 있다.
4. TLS 1.3 핸드셰이크의 인증 데이터를 '공개키 2개 + 서명 3개'로 어림하고, 그 결과를 실측값과 초기 혼잡 윈도에 비추어 해석할 수 있다.
5. 순수 PQC 체인, 이중 인증서, 복합 서명, 머클 트리 인증서의 구조와 장단점을 비교할 수 있다.

---

## 0. 실습 환경

**표 13-1.** 실습 환경

| 장비 | 주소 | 이 편에서 하는 일 |
|---|---|---|
| Ubuntu 26.04 LTS | `192.168.0.31` | 인증 기관(CA) 역할, 인증서 발급, nginx 서버 |
| Ubuntu 24.04 LTS | `192.168.0.30` | 레거시 클라이언트(OpenSSL 3.0, ML-DSA 미지원) |
| Kali Linux | `192.168.0.10` | 최신 클라이언트(OpenSSL 3.6) |

12편에서 구축한 nginx 서버(443번 포트, 하이브리드 키 설정, ECDSA 인증서)를 그대로 이어서 쓴다(그림 13-1). 세 장비에 실습 폴더를 만든다.

```bash
# === Ubuntu 26.04 / Ubuntu 24.04 / Kali ===
mkdir -p ~/pqc/13 && cd ~/pqc/13
```

> **스크립트 블록의 사용법.** 둘째 줄이 `# 이름.sh : 설명`인 bash 코드 블록은 파일로 저장하여 실행하는 스크립트이다. 해당 장비의 `~/pqc/13`에서 `nano 이름.sh`로 편집기를 열고 블록 전체를 붙여 넣은 뒤 `Ctrl+O`, `Enter`, `Ctrl+X`로 저장하고 `bash 이름.sh`로 실행한다. 저장·실행 블록이 따로 없는 스크립트(`inspect.sh`, `deploy_mldsa.sh` 등)도 같은 방법으로 실행하며, 바로 뒤의 출력 블록이 그 실행 결과이다. 새 터미널을 열었다면 먼저 `cd ~/pqc/13`으로 이동한다.
{: .prompt-info }

![13편 실습 구성. Kali(192.168.0.10, OpenSSL 3.6)는 ML-DSA 서명을 검증할 수 있는 최신 클라이언트로 curl로 루트 인증서를 받는다. Ubuntu 24.04(192.168.0.30, OpenSSL 3.0)는 ML-DSA를 모르고 ECDSA와 RSA만 검증하는 레거시 클라이언트이다. Ubuntu 26.04(192.168.0.31, OpenSSL 3.5와 nginx)는 인증서 체인 6종을 발급하는 CA이자 443, 80, 4441~4446번 포트의 서버이다.](/assets/img/posts/2026-12-27-pqc-13-topology.svg){: width="860" height="300" }
_그림 13-1. 13편 실습 구성_

---

# 1. 인증서와 PKI의 원리

## 1.1 [이론] 공개키 인증서

공개키 암호에서 상대의 공개키를 안전하게 얻는 문제는 암호 자체만큼 중요하다. 공격자가 자기 공개키를 서버의 공개키인 것처럼 건넬 수 있다면, 아무리 강한 서명 방식도 소용이 없다. 이 문제를 푸는 장치가 인증서이다.

> **정의 13.1 (공개키 인증서)** **공개키 인증서**(public key certificate)는 주체(subject)의 이름과 공개키를 묶은 정보에 **인증 기관**(certification authority, CA)이 전자서명한 문서이다. 인터넷에서 쓰는 인증서의 형식은 X.509이며, 서명 대상인 **tbsCertificate**(버전, 일련번호, 서명 알고리즘, 발급자 이름, 유효기간, 주체 이름, 주체의 공개키 정보, 확장 필드), 발급자가 쓴 서명 방식(**signatureAlgorithm**), 그리고 서명 값(**signatureValue**)의 세 부분으로 이루어진다(RFC 5280).

인증서에는 서로 다른 두 개의 키가 관여한다는 점에 주의한다. tbsCertificate 안에 들어 있는 것은 **주체의** 공개키이고, 그 아래의 서명은 **발급자의** 개인키로 만든 것이다. 서버 인증서라면 주체는 서버, 발급자는 그 위의 CA이다.

ML-DSA를 X.509에서 쓰는 방법은 RFC 9881(2025년 10월)이 정하였다. 알고리즘은 객체 식별자(OID)로 표시되며, ML-DSA-44·65·87은 각각 `2.16.840.1.101.3.4.3.17`·`.18`·`.19`이다. 인증서의 서명에는 메시지를 미리 해시하지 않는 순수(pure) ML-DSA를 쓴다. SLH-DSA의 사용은 RFC 9909(2025년 12월)가 정하였다.

그림 13-2는 2.1절에서 발급하고 2.2절에서 들여다볼 ML-DSA-44 서버 인증서의 구조와 크기이다. 4,040바이트 가운데 발급자의 서명이 2,420바이트(60%), 주체의 공개키가 1,312바이트(32%)를 차지하고, 이름·유효기간·확장 같은 나머지 정보는 308바이트에 불과하다. ECDSA P-256 인증서(444바이트)에서는 공개키 65바이트와 서명 약 72바이트가 작은 부분이었지만, ML-DSA 인증서는 사실상 '공개키 하나와 서명 하나'의 크기로 결정된다.

![X.509 인증서의 구조와 ML-DSA-44 서버 인증서의 크기(DER 4,040 B). Certificate는 서명 대상인 tbsCertificate(version과 serialNumber, 서명 알고리즘 ML-DSA-44, issuer CN=PQC Lab Intermediate CA, 유효기간, subject CN=pqc.lab, 알고리즘 ML-DSA-44와 OID 2.16.840.1.101.3.4.3.17 및 공개키 1,312 B를 담은 subjectPublicKeyInfo, subjectAltName 등의 확장), signatureAlgorithm ML-DSA-44, 발급자(중간 CA)의 서명 2,420 B인 signatureValue로 이루어진다. 4,040 B 가운데 발급자 서명 2,420 B가 60%, 주체 공개키 1,312 B가 32%, 나머지 필드 308 B가 8%이다.](/assets/img/posts/2026-12-27-pqc-13-x509.svg){: width="860" height="380" }
_그림 13-2. X.509 인증서의 구조와 ML-DSA-44 서버 인증서의 크기_

## 1.2 [이론] 인증 경로와 그 안전성

브라우저나 운영체제가 모든 서버의 공개키를 미리 알 수는 없으므로, 인증서는 사슬 형태로 이어진다.

> **정의 13.2 (신뢰 앵커와 인증 경로)** **신뢰 앵커**(trust anchor)는 검증자가 다른 근거 없이 신뢰하기로 하고 미리 보관하는 공개키이며, 보통 **루트 CA**의 자체 서명 인증서 형태로 운영체제나 브라우저의 **루트 저장소**(root store)에 들어 있다. **인증 경로**(certification path)는 인증서의 열 $c_1, c_2, \ldots, c_n$으로서, $c_1$은 신뢰 앵커의 공개키에 대응하는 개인키로 서명되고 각 $c_k$($k \ge 2$)는 $c_{k-1}$에 담긴 공개키에 대응하는 개인키로 서명된 것이다. 마지막 인증서 $c_n$의 주체를 **최종 개체**(end entity)라 한다.

실무에서는 루트 CA의 개인키를 오프라인에 보관하고, 루트가 서명한 **중간 CA**(intermediate CA)가 서버 인증서를 발급하는 3단계 구조를 주로 쓴다. TLS 1.3에서 서버는 Certificate 메시지로 서버 인증서와 중간 CA 인증서를 보내고, CertificateVerify 메시지로 서버 개인키의 서명을 보낸다(12편 2.3절). 루트 인증서는 클라이언트가 이미 가지고 있으므로 보통 보내지 않는다(RFC 8446은 생략할 수 있다고 정한다, 그림 13-3).

![인증 경로. 루트 CA 인증서(자체 서명, 신뢰 앵커, 클라이언트가 미리 보관하며 전송하지 않음)의 키로 중간 CA 인증서에 서명하고, 중간 CA 키로 서버 인증서에 서명하며, 서버 키로 핸드셰이크 전사본에 서명한 것이 CertificateVerify이다. 검증은 신뢰 앵커의 공개키로 중간 CA 인증서를, 그 안의 공개키로 서버 인증서를, 서버 인증서의 공개키로 CertificateVerify를 차례로 확인한다. 네트워크로는 서명 3개와 공개키 2개가 전송되며, 루트 CA 인증서는 보내지 않으므로 루트의 공개키 크기는 핸드셰이크 크기에 영향을 주지 않는다.](/assets/img/posts/2026-12-27-pqc-13-chain.svg){: width="860" height="360" }
_그림 13-3. 인증 경로와 핸드셰이크에서 전송되는 것_

인증 경로가 안전하다는 것은, 정직한 CA가 발급하지 않은 인증서를 검증자가 받아들이지 않는다는 뜻이다. 이 성질은 각 단계 서명의 위조 불가능성으로 다음과 같이 환원된다.

> **[참고] 정리 13.1 (인증 경로의 안전성)** 신뢰 앵커를 포함한 정직한 CA의 개인키 $sk^{(1)}, \ldots, sk^{(m)}$이 있고, 각 CA는 자신이 발급하기로 한 tbsCertificate에만 서명하며, CA 인증서(basicConstraints의 CA:TRUE)는 정직한 CA에게만 발급하고, 개인키는 노출되지 않았다고 하자. 검증자는 RFC 5280의 경로 검증에 따라 각 서명을 확인하고, 마지막 인증서를 제외한 모든 인증서에 CA:TRUE가 있는지 확인한다. 각 키의 서명 방식이 EUF-CMA 안전하여(12편 2.3절) 효율적인 공격자가 $sk^{(j)}$에 대해 위조에 성공할 확률이 $\varepsilon_j$ 이하라 하자. 그러면 공격자가 정직한 CA들에게 원하는 인증서의 발급을 요청할 수 있더라도, 검증자가 받아들인 인증 경로 안에 정직한 CA가 발급하지 않은 인증서가 들어 있을 확률은 $\varepsilon_1 + \cdots + \varepsilon_m$ 이하이다.
>
> **증명.** 받아들여진 경로 $c_1, \ldots, c_n$ 안에 정직한 CA가 서명한 적이 없는 tbsCertificate를 가진 인증서가 있다고 하자. 그 가운데 가장 앞의 것을 $c_{k^{\ast}}$라 하고, 그 서명을 검증한 공개키를 $pk$라 한다($k^{\ast}=1$이면 신뢰 앵커, 아니면 $c_{k^{\ast}-1}$의 공개키).
>
> (가) $pk$는 정직한 CA의 공개키이다. $k^{\ast}=1$이면 신뢰 앵커이므로 그렇다. $k^{\ast} \ge 2$이면 $c_{k^{\ast}-1}$은 정직한 CA가 발급한 것이고, 경로가 받아들여졌으므로 CA:TRUE를 가진다. 정직한 CA는 CA 인증서를 정직한 CA에게만 발급하므로 $pk = pk^{(j)}$인 $j$가 있다.
>
> (나) $c_{k^{\ast}}$의 서명은 $pk^{(j)}$로 검증되지만 그 tbsCertificate에는 $sk^{(j)}$로 서명한 적이 없으므로, 이는 $pk^{(j)}$에 대한 위조이다. 이 사건을 $F_j$라 한다.
>
> (다) $\Pr[F_j] \le \varepsilon_j$이다. $pk^{(j)}$를 도전 공개키로 받은 공격자 $\mathcal{B}_j$가 나머지 CA의 키를 스스로 만들고, CA $j$의 발급은 자신의 서명 오라클로, 나머지 발급은 직접 처리하면 공격 환경을 그대로 흉내 낼 수 있기 때문이다. 공격자가 자기 도메인의 인증서 발급을 요청하는 것은 선택 메시지 질의이므로 EUF-CMA가 필요하다.
>
> (라) 위 사건은 $F_1 \cup \cdots \cup F_m$에 포함되므로, 합집합 한계(12편 정리 12.1의 증명 (다))에 의해 그 확률은 $\varepsilon_1 + \cdots + \varepsilon_m$ 이하이다. 이 편의 3단계 체인처럼 단계마다 정직한 CA 키가 하나씩이면, 이 값은 각 단계 서명 방식의 위조 확률의 합이다. $\blacksquare$
>
> (가)에서 CA:TRUE 검사가 빠지면, 공격자는 정직하게 발급받은 자기 서버 인증서의 키로 다른 인증서에 서명하여 경로를 만들 수 있다. basicConstraints 검사가 경로 검증의 필수 단계인 이유이다.
>
> 이 정리에서 중요한 것은 **모든** 단계가 가정을 만족해야 한다는 점이다. 경로의 어느 한 단계라도 서명이 위조될 수 있으면 그 아래의 모든 인증서를 공격자가 마음대로 만들 수 있다. 특히 신뢰 앵커인 루트 CA의 키가 양자컴퓨터로 깨지면, 서버 인증서를 아무리 ML-DSA로 바꾸어도 공격자는 가짜 중간 CA를 만들어 전체를 대신할 수 있다. 더구나 검증자는 루트 저장소의 어느 신뢰 앵커로 끝나는 경로든 받아들이므로, 내 체인을 모두 ML-DSA로 바꾸어도 루트 저장소에 고전 루트가 남아 있는 한 공격자는 그 루트로 경로를 위조할 수 있다. 또한 이 정리는 인증서의 진위만 다룬다. 핸드셰이크에서 서버가 실제로 그 개인키를 가지고 있음을 보이는 것은 CertificateVerify의 몫이며, 그 안전성은 12편 정리 12.2가 다루었다.
{: .prompt-info }

## 1.3 [이론] 인증서 전환은 언제 필요한가

키 설정과 인증서는 양자컴퓨터에 대한 위험의 시간 구조가 다르다.

- **키 설정**(key establishment): 공격자가 오늘 암호문을 저장해 두었다가 나중에 해독할 수 있으므로(HNDL, 02편 정의 02.6), 암호 해독 가능한 양자컴퓨터(CRQC, 02편 정의 02.2)가 등장하기 **전에** 이미 위험하다. 그래서 키 설정을 먼저 바꾸었다(11편, 12편).
- **인증**: 서명의 위조는 공격자가 **그 순간에** 해야 의미가 있다. 오늘 기록한 핸드셰이크의 ECDSA 서명을 나중에 위조해도 이미 끝난 연결을 사칭할 수는 없다. 따라서 인증서 전환은 CRQC가 등장하기 전까지만 끝내면 된다.

그러나 이것이 인증서 전환을 미루어도 된다는 뜻은 아니다. 첫째, 루트 CA 인증서는 흔히 15~25년 쓰이며, 루트 저장소에 새 루트를 넣고 그것이 충분히 보급되기까지 여러 해가 걸린다. 둘째, 펌웨어와 소프트웨어 서명, 장기간 효력을 가져야 하는 전자문서 서명은 오늘 만든 서명이 수십 년 뒤에도 검증되어야 한다. 셋째, 정리 13.1에 따라 경로의 가장 약한 단계가 전체의 안전성을 결정하므로, 루트부터 서버까지 모두 바꾸어야 끝난다. 정책도 서명의 전환을 늦추지 않는다. 미국 EO 14412는 서명의 전환 기한을 키 설정보다 1년 늦은 2031년 말로 두었지만, CNSA 2.0은 소프트웨어·펌웨어 서명을 네트워크 장비와 함께 가장 이른 2030년에 양자내성 방식으로만 쓰도록 요구한다(6절).

---

# 2. ML-DSA 인증서 체인 만들기

## 2.1 [체험] 3단계 체인 발급 (Ubuntu 26.04)

OpenSSL 3.5는 ML-DSA와 SLH-DSA 키 생성과 인증서 발급을 지원한다. 아래 `chain.sh`는 알고리즘 이름과 세 키(루트, 중간, 서버)의 생성 옵션을 받아 3단계 체인을 만든다. 루트는 자체 서명하고(`req -x509`), 중간 CA와 서버는 인증서 서명 요청(CSR)을 만든 뒤 위 단계의 키로 서명한다(`x509 -req`). 마지막으로 각 인증서의 DER 크기를 출력하고 `openssl verify`로 경로를 검증한다.

```bash
# === Ubuntu 26.04 ===
# chain.sh : build a 3-level certificate chain (root CA -> intermediate CA -> server) for one algorithm
# usage: bash chain.sh NAME "ROOT_KEYOPTS" "INT_KEYOPTS" "LEAF_KEYOPTS"
name=$1; mkdir -p $name && cd $name
key() { openssl genpkey $1 -out $2 2>/dev/null; }
key "$2" root.key; key "$3" int.key; key "$4" leaf.key
openssl req -x509 -new -key root.key -out root.crt -days 3650 -subj "/CN=PQC Lab Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign"
openssl req -new -key int.key -out int.csr -subj "/CN=PQC Lab Intermediate CA"
openssl x509 -req -in int.csr -CA root.crt -CAkey root.key -out int.crt -days 1825 \
  -extfile <(printf "basicConstraints=critical,CA:TRUE,pathlen:0\nkeyUsage=critical,keyCertSign,cRLSign") 2>/dev/null
openssl req -new -key leaf.key -out leaf.csr -subj "/CN=pqc.lab"
openssl x509 -req -in leaf.csr -CA int.crt -CAkey int.key -out leaf.crt -days 365 \
  -extfile <(printf "subjectAltName=DNS:pqc.lab,IP:192.168.0.31\nextendedKeyUsage=serverAuth\nkeyUsage=critical,digitalSignature") 2>/dev/null
cat leaf.crt int.crt > chain.crt
der() { openssl x509 -in $1 -outform DER | wc -c; }
printf "%-12s root %5s  intermediate %5s  server %5s  sent(server+int) %6s  " $name $(der root.crt) $(der int.crt) $(der leaf.crt) $(( $(der leaf.crt) + $(der int.crt) ))
openssl verify -CAfile root.crt -untrusted int.crt leaf.crt
```

확장 필드의 뜻은 다음과 같다. `basicConstraints=CA:TRUE`는 이 인증서의 키로 다른 인증서에 서명할 수 있다는 표시이고, 중간 CA의 `pathlen:0`은 그 아래에 또 다른 CA를 둘 수 없다는 제한이다. `keyUsage=keyCertSign`은 인증서 서명 용도, 서버 인증서의 `digitalSignature`와 `extendedKeyUsage=serverAuth`는 TLS 서버 인증 용도를 뜻한다. `subjectAltName`에는 서버의 이름과 주소를 넣는다.

이 스크립트로 여섯 가지 체인을 만든다. 마지막 `MIX-SLH`는 루트만 SLH-DSA-SHA2-128s로, 중간 CA는 ML-DSA-65로, 서버는 ML-DSA-44로 만드는 혼합 체인이다(4.3절).

```bash
# === Ubuntu 26.04 ===
# make_all.sh : build six certificate chains with chain.sh and compare their sizes
cd ~/pqc/13
bash chain.sh RSA-2048   "-algorithm RSA -pkeyopt rsa_keygen_bits:2048" "-algorithm RSA -pkeyopt rsa_keygen_bits:2048" "-algorithm RSA -pkeyopt rsa_keygen_bits:2048"
bash chain.sh ECDSA-P256 "-algorithm EC -pkeyopt ec_paramgen_curve:P-256" "-algorithm EC -pkeyopt ec_paramgen_curve:P-256" "-algorithm EC -pkeyopt ec_paramgen_curve:P-256"
bash chain.sh ML-DSA-44  "-algorithm ML-DSA-44" "-algorithm ML-DSA-44" "-algorithm ML-DSA-44"
bash chain.sh ML-DSA-65  "-algorithm ML-DSA-65" "-algorithm ML-DSA-65" "-algorithm ML-DSA-65"
bash chain.sh ML-DSA-87  "-algorithm ML-DSA-87" "-algorithm ML-DSA-87" "-algorithm ML-DSA-87"
bash chain.sh MIX-SLH    "-algorithm SLH-DSA-SHA2-128s" "-algorithm ML-DSA-65" "-algorithm ML-DSA-44"
```

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/13
nano chain.sh            # paste the first script
nano make_all.sh         # paste the second script
bash make_all.sh
```

```text
RSA-2048     root   809  intermediate   820  server   840  sent(server+int)   1660  leaf.crt: OK
ECDSA-P256   root   413  intermediate   424  server   444  sent(server+int)    868  leaf.crt: OK
ML-DSA-44    root  4009  intermediate  4020  server  4040  sent(server+int)   8060  leaf.crt: OK
ML-DSA-65    root  5538  intermediate  5549  server  5569  sent(server+int)  11118  leaf.crt: OK
ML-DSA-87    root  7496  intermediate  7507  server  7527  sent(server+int)  15034  leaf.crt: OK
MIX-SLH      root  8161  intermediate 10096  server  4929  sent(server+int)  15025  leaf.crt: OK
```

여섯 체인 모두 검증에 성공하였다(`leaf.crt: OK`). ECDSA 체인은 서명의 DER 길이가 실행마다 달라지므로 크기가 1~2바이트씩 다르게 나올 수 있다. ML-DSA·SLH-DSA·RSA 체인의 크기는 같게 나온다. 결과를 정리하면 표 13-2와 그림 13-4와 같다. `sent`는 TLS 핸드셰이크에서 서버가 실제로 보내는 서버 인증서와 중간 CA 인증서의 합이다.

**표 13-2.** 인증서 체인의 DER 크기 실측(바이트)

| 체인 | 루트 | 중간 CA | 서버 | 전송량(서버 + 중간) | ECDSA 대비 |
|---|---|---|---|---|---|
| RSA-2048 | 809 | 820 | 840 | 1,660 | 1.9배 |
| ECDSA P-256 | 413 | 424 | 444 | 868 | 1 |
| ML-DSA-44 | 4,009 | 4,020 | 4,040 | 8,060 | 9.3배 |
| ML-DSA-65 | 5,538 | 5,549 | 5,569 | 11,118 | 12.8배 |
| ML-DSA-87 | 7,496 | 7,507 | 7,527 | 15,034 | 17.3배 |
| 혼합(SLH 루트) | 8,161 | 10,096 | 4,929 | 15,025 | 17.3배 |

같은 알고리즘으로 만든 체인에서 세 인증서의 크기가 거의 같은 것은, 인증서의 크기가 주로 '주체의 공개키 + 발급자의 서명'으로 정해지고 세 인증서 모두 같은 알고리즘의 공개키와 서명을 하나씩 담기 때문이다. 혼합 체인에서는 이 관계가 깨진다. 중간 CA 인증서에는 루트의 SLH-DSA 서명(7,856바이트)이 들어가고, 서버 인증서에는 중간 CA의 ML-DSA-65 서명(3,309바이트)이 들어간다.

![실측한 인증서 체인의 전송 크기(DER, 서버 인증서와 중간 CA 인증서의 합). RSA-2048 1,660 B, ECDSA P-256 868 B, ML-DSA-44 8,060 B, ML-DSA-65 11,118 B, ML-DSA-87 15,034 B, 혼합 체인(SLH-DSA 루트, ML-DSA-65 중간, ML-DSA-44 서버) 15,025 B이다. 혼합 체인은 중간 CA 인증서가 서버 인증서보다 크다.](/assets/img/posts/2026-12-27-pqc-13-chainsize.svg){: width="860" height="360" }
_그림 13-4. 서버가 보내는 인증서 체인의 크기 실측_

## 2.2 [체험] 인증서 들여다보기 (Ubuntu 26.04)

ML-DSA-44 서버 인증서의 내용을 확인한다. `openssl x509 -text`는 인증서를 사람이 읽을 수 있게 풀어 주고, `openssl asn1parse`는 DER 부호화의 각 항목과 길이를 보여 준다.

```bash
# === Ubuntu 26.04 ===
# inspect.sh : look inside the ML-DSA-44 server certificate
cd ~/pqc/13/ML-DSA-44
openssl x509 -in leaf.crt -noout -text | grep -E "Issuer:|Subject:|Public Key Algorithm|DNS:" | sed "s/^ *//"
openssl asn1parse -in leaf.crt | grep -E "OBJECT +:(ML-DSA|id-ml-dsa)|BIT STRING" | sed 's/^ *//'
```

```text
Issuer: CN=PQC Lab Intermediate CA
Subject: CN=pqc.lab
Public Key Algorithm: ML-DSA-44
DNS:pqc.lab, IP Address:192.168.0.31
37:d=3  hl=2 l=   9 prim: OBJECT            :ML-DSA-44
142:d=4  hl=2 l=   9 prim: OBJECT            :ML-DSA-44
153:d=3  hl=4 l=1313 prim: BIT STRING
1604:d=2  hl=2 l=   9 prim: OBJECT            :ML-DSA-44
1615:d=1  hl=4 l=2421 prim: BIT STRING
```

`asn1parse`의 각 줄은 `위치:d=깊이 hl=머리부 길이 l=내용 길이`의 형식이다. ML-DSA-44의 OID가 세 번 나타난다. 첫째(위치 37)는 tbsCertificate 안의 서명 알고리즘 표시, 둘째(위치 142)는 주체 공개키의 알고리즘, 셋째(위치 1604)는 인증서 바깥의 signatureAlgorithm이다. 두 BIT STRING이 공개키와 서명이다. 길이 1,313과 2,421은 각각 ML-DSA-44의 공개키 1,312바이트와 서명 2,420바이트에, BIT STRING이 맨 앞에 두는 '남는 비트 수' 1바이트를 더한 값이다(11편 2.1절).

---

# 3. nginx에 ML-DSA 인증서 적용하기

## 3.1 [체험] ML-DSA 인증서로 바꾸기 (Ubuntu 26.04, Kali, Ubuntu 24.04)

12편의 nginx 사이트에서 인증서만 ML-DSA-44 체인으로 바꾼다. 설정 파일을 먼저 백업하고, 클라이언트가 내려받을 수 있도록 루트 인증서를 웹 서버의 80번 포트에 올려 둔다.

```bash
# === Ubuntu 26.04 ===
# deploy_mldsa.sh : serve the ML-DSA-44 chain on the lecture 12 site and publish the root certificates
cd ~/pqc/13
cp /etc/nginx/sites-available/pqc ~/pqc/13/pqc.conf.bak
sudo cp ML-DSA-44/chain.crt /etc/nginx/pqc/mldsa44-chain.crt
sudo cp ML-DSA-44/leaf.key  /etc/nginx/pqc/mldsa44.key
sudo sed -i -e 's#ssl_certificate .*#ssl_certificate     /etc/nginx/pqc/mldsa44-chain.crt;#' \
            -e 's#ssl_certificate_key .*#ssl_certificate_key /etc/nginx/pqc/mldsa44.key;#' /etc/nginx/sites-available/pqc
grep "ssl_certificate" /etc/nginx/sites-available/pqc
sudo mkdir -p /var/www/html/pqc13
for n in ECDSA-P256 ML-DSA-44; do sudo cp $n/root.crt /var/www/html/pqc13/$n-root.crt; done
sudo nginx -t && sudo systemctl reload nginx
```

```text
    ssl_certificate     /etc/nginx/pqc/mldsa44-chain.crt;
    ssl_certificate_key /etc/nginx/pqc/mldsa44.key;
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

`ssl_certificate`에는 서버 인증서와 중간 CA 인증서를 이어 붙인 파일(`chain.crt`)을 지정한다. 중간 CA 인증서를 빠뜨리면 클라이언트는 서버 인증서에서 신뢰 앵커까지 경로를 만들 수 없다.

루트 인증서를 HTTP로 내려받는 것은 실습의 편의를 위한 것이다. 실제로는 신뢰 앵커를 운영체제·브라우저의 루트 저장소나 관리 도구로 배포하고, 다른 경로로 지문(fingerprint)을 확인해야 한다. 신뢰 앵커를 공격자가 바꿔치기할 수 있다면 정리 13.1의 전제가 무너지기 때문이다.

Kali에서 루트 인증서를 받아 접속한다. `-CAfile`은 신뢰 앵커로 쓸 인증서이고, `-verify_return_error`는 경로 검증에 실패하면 연결을 끊게 한다.

```bash
# === Kali ===
# kali_cert.sh : fetch the lab root certificates and check which certificate the server presents
mkdir -p ~/pqc/13 && cd ~/pqc/13
S=192.168.0.31
curl -s -o mldsa-root.crt http://$S/pqc13/ML-DSA-44-root.crt
curl -s -o ecdsa-root.crt http://$S/pqc13/ECDSA-P256-root.crt
cat mldsa-root.crt ecdsa-root.crt > roots.crt
echo | openssl s_client -connect $S:443 -CAfile roots.crt -verify_return_error 2>&1 \
  | grep -E "^ *[01] s:|Peer signature type|Negotiated TLS1.3 group|handshake has read|Verify return code" | sed 's/^ *//'
```

```bash
# === Kali ===
cd ~/pqc/13
nano kali_cert.sh        # paste the script above
bash kali_cert.sh
```

```text
0 s:CN=pqc.lab
1 s:CN=PQC Lab Intermediate CA
Peer signature type: mldsa44
Negotiated TLS1.3 group: X25519MLKEM768
SSL handshake has read 11873 bytes and written 1738 bytes
Verify return code: 0 (ok)
```

서버는 서버 인증서(`0 s:`)와 중간 CA 인증서(`1 s:`)를 보냈고, CertificateVerify의 서명 방식은 `mldsa44`이며, 경로 검증에 성공하였다(`0 (ok)`). 키 설정(`X25519MLKEM768`)과 인증(`mldsa44`)이 모두 양자내성인 연결이다. 다만 받은 양이 12편의 자체 서명 ECDSA 인증서 1장일 때(1,840바이트)보다 약 10 KB 늘었다. 이 차이에는 인증서가 2장으로 늘어난 몫도 들어 있으므로, 같은 구조의 ECDSA 체인과의 비교는 4절에서 한다.

같은 서버에 Ubuntu 24.04의 OpenSSL 3.0으로 접속한다.

```bash
# === Ubuntu 24.04 ===
# old_cert.sh : connect with OpenSSL 3.0, which does not know ML-DSA
mkdir -p ~/pqc/13 && cd ~/pqc/13
S=192.168.0.31
curl -s -o ecdsa-root.crt http://$S/pqc13/ECDSA-P256-root.crt
echo | openssl s_client -connect $S:443 -CAfile ecdsa-root.crt -verify_return_error 2>&1 \
  | grep -E "^ *[01] s:|Peer signature type|handshake has read|Verify return code|alert" \
  | sed -E -e 's/^ *//' -e 's/^[0-9A-F]+:error:/error:/' | awk '!seen[$0]++'
```

```bash
# === Ubuntu 24.04 ===
cd ~/pqc/13
nano old_cert.sh         # paste the script above
bash old_cert.sh
```

```text
error:0A000410:SSL routines:ssl3_read_bytes:sslv3 alert handshake failure:../ssl/record/rec_layer_s3.c:1599:SSL alert number 40
SSL handshake has read 7 bytes and written 293 bytes
Verify return code: 0 (ok)
```

접속이 실패한다. 클라이언트는 ClientHello의 `signature_algorithms` 확장에 자신이 검증할 수 있는 서명 방식(ECDSA, RSA-PSS 등)을 나열하는데, 서버에는 ML-DSA 인증서밖에 없으므로 조건을 만족하는 인증서를 고를 수 없다. 서버는 `handshake_failure` 경보(번호 40)를 보내고 연결을 끊는다. 받은 7바이트는 12편 4.2절에서 본 것처럼 레코드 머리부 5바이트와 경보 2바이트이다. 마지막 줄의 `Verify return code: 0 (ok)`는 인증서를 하나도 받지 못해 검증할 것이 없었다는 뜻일 뿐이므로 성공으로 읽으면 안 된다.

**서버의 인증서를 ML-DSA로 바꾸는 순간, ML-DSA를 모르는 클라이언트는 모두 접속하지 못한다.** 키 설정은 클라이언트가 고전 그룹만 제안해도 서버가 맞추어 줄 수 있었지만(12편 3.3절), 인증서는 서버가 가진 것만 보낼 수 있기 때문이다.

## 3.2 [체험] 이중 인증서 (Ubuntu 26.04, Kali, Ubuntu 24.04)

> **정의 13.3 (이중 인증서)** **이중 인증서**(dual certificates) 방식은 하나의 서버가 양자내성 서명 인증서와 고전 서명 인증서를 함께 가지고, 클라이언트가 지원하는 서명 방식에 따라 둘 중 하나를 골라 보내는 방식이다.

nginx는 `ssl_certificate` 지시어를 여러 번 써서 종류가 다른 인증서를 함께 설정할 수 있다. ML-DSA-44 체인 아래에 ECDSA 체인을 추가한다.

```bash
# === Ubuntu 26.04 ===
# dual.sh : add an ECDSA chain next to the ML-DSA chain (nginx picks one for each client)
cd ~/pqc/13
sudo cp ECDSA-P256/chain.crt /etc/nginx/pqc/ecdsa-chain.crt
sudo cp ECDSA-P256/leaf.key  /etc/nginx/pqc/ecdsa.key
sudo sed -i '/mldsa44.key;/a\    ssl_certificate     /etc/nginx/pqc/ecdsa-chain.crt;\n    ssl_certificate_key /etc/nginx/pqc/ecdsa.key;' /etc/nginx/sites-available/pqc
grep "ssl_certificate" /etc/nginx/sites-available/pqc
sudo nginx -t && sudo systemctl reload nginx
```

```text
    ssl_certificate     /etc/nginx/pqc/mldsa44-chain.crt;
    ssl_certificate_key /etc/nginx/pqc/mldsa44.key;
    ssl_certificate     /etc/nginx/pqc/ecdsa-chain.crt;
    ssl_certificate_key /etc/nginx/pqc/ecdsa.key;
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Kali에서 `bash kali_cert.sh`를 다시 실행하면 결과는 3.1절과 같다(`Peer signature type: mldsa44`). Ubuntu 24.04에서 `old_cert.sh`를 다시 실행한다.

```bash
# === Ubuntu 24.04 ===
cd ~/pqc/13
bash old_cert.sh
```

```text
0 s:CN = pqc.lab
1 s:CN = PQC Lab Intermediate CA
Peer signature type: ECDSA
SSL handshake has read 1254 bytes and written 373 bytes
Verify return code: 0 (ok)
```

이번에는 24.04도 접속에 성공하였다. OpenSSL은 클라이언트의 `signature_algorithms`와 그 선호 순서를 보고 인증서를 고른다. ML-DSA를 목록 앞쪽에 두는 Kali(OpenSSL 3.6, `openssl s_client -trace` 출력의 `signature_algorithms`에서 확인할 수 있다)에는 ML-DSA-44 체인을, ML-DSA를 모르는 24.04에는 ECDSA 체인을 보낸다(그림 13-5). 두 클라이언트 모두 같은 서버 이름과 같은 포트로 접속하였으므로, 이중 인증서는 전환기에 신구 클라이언트를 함께 지원하는 실용적인 방법이다.

다만 이중 인증서는 12편의 Hybrid-OR(12편 정의 12.3)와 같은 구조이다. 각 연결의 인증은 실제로 선택된 인증서의 서명 방식만큼만 안전하며, 구형 클라이언트의 연결은 여전히 ECDSA에 의존한다. 또한 공격자가 서명을 실시간으로 위조할 수 있게 되면, 최신 클라이언트도 ECDSA 인증서를 받아들이는 한 그 인증서로 사칭될 수 있다. 12편에서 본 한국 초안의 판단 기준(Hybrid-OR는 단독 사용으로 간주)을 그대로 적용하면, ECDSA 체인으로 맺어진 연결은 고전 서명의 단독 사용에 해당한다. 따라서 이중 인증서는 구형 클라이언트가 사라질 때까지의 과도기 수단이며, 최종적으로는 클라이언트 쪽에서 고전 서명의 신뢰를 끊어야 한다.

![이중 인증서. nginx의 443번 포트에 ssl_certificate로 ML-DSA-44 체인과 ECDSA 체인을 함께 설정하였다. signature_algorithms에 mldsa44를 포함한 Kali(OpenSSL 3.6)에는 nginx가 ML-DSA-44 체인을 보내 read 11,873 B였고, ECDSA와 RSA만 제안한 Ubuntu 24.04(OpenSSL 3.0)에는 ECDSA 체인을 보내 read 1,254 B였다. ML-DSA 인증서 하나만 설정하면 24.04는 handshake_failure 경보(alert 40)로 접속에 실패한다. 이중 인증서는 두 세대를 동시에 지원하는 전환기의 방법이지만, 구형 클라이언트의 연결은 여전히 고전 서명에 의존하며 Hybrid-OR와 같은 구조이다.](/assets/img/posts/2026-12-27-pqc-13-dual.svg){: width="860" height="350" }
_그림 13-5. 이중 인증서: 클라이언트에 따라 체인을 고른다_

---

# 4. 인증서의 크기와 핸드셰이크

## 4.1 [이론] 인증 데이터의 크기 어림

그림 13-3에서 보았듯이 TLS 1.3 핸드셰이크에서 인증을 위해 전송되는 암호 데이터는 중간 CA와 서버의 공개키 2개, 그리고 루트→중간, 중간→서버, CertificateVerify의 서명 3개이다. 여기서 다음 어림이 나온다.

> **[참고] 성질 13.2 (핸드셰이크 인증 데이터의 크기, 어림)** 서명 방식 A, B의 공개키 길이를 $p_A, p_B$바이트, 서명 길이를 $s_A, s_B$바이트라 하자. 체인의 세 서명(루트→중간, 중간→서버, CertificateVerify)이 모두 같은 방식이고, 인증서의 이름·유효기간·확장 같은 나머지 필드와 TLS 메시지·레코드의 머리부가 서명 방식과 무관하게 거의 같다면, 서명 방식을 A에서 B로 바꿀 때 서버가 보내는 양의 변화는
>
> $$\Delta \approx 2\,(p_B - p_A) + 3\,(s_B - s_A)$$
>
> 바이트이다.
>
> **어림 계산.** 서버가 보내는 인증 데이터는 중간 CA 인증서(공개키 1 + 서명 1), 서버 인증서(공개키 1 + 서명 1), CertificateVerify(서명 1)이므로 공개키 2개와 서명 3개이다. 나머지 필드가 같다고 보면 차이는 이 다섯 항목의 길이 차이의 합이다. ECDSA P-256의 공개키는 65바이트로 고정이지만, 서명은 DER 부호화 때문에 대개 70~72바이트로 달라진다(서명 3개이면 최대 6바이트). 또 DER 길이 필드도 방식에 따라 1~2바이트씩 다르므로, 이 어림에는 몇 바이트의 오차가 있다.
{: .prompt-info }

ECDSA P-256의 인증 데이터는 $2 \times 65 + 3 \times 72 = 346$바이트이고, ML-DSA-44는 $2 \times 1{,}312 + 3 \times 2{,}420 = 9{,}884$바이트이다(그림 13-6). 따라서 ECDSA에서 ML-DSA-44로 바꾸면 서버가 보내는 양이 약 $9{,}884 - 346 = 9{,}538$바이트 늘어날 것으로 예측된다. 혼합 체인은 세 단계의 방식이 다르므로 각 항목을 따로 더한다. 공개키는 중간 CA의 ML-DSA-65(1,952바이트)와 서버의 ML-DSA-44(1,312바이트), 서명은 루트의 SLH-DSA(7,856바이트), 중간 CA의 ML-DSA-65(3,309바이트), 서버의 ML-DSA-44(2,420바이트)이므로 합은 16,849바이트이다.

![핸드셰이크 인증 데이터는 공개키 2개와 서명 3개이다(성질 13.2). ECDSA P-256(공개키 65, 서명 72)은 346 B, ML-DSA-44(공개키 1,312, 서명 2,420)는 9,884 B, ML-DSA-65(공개키 1,952, 서명 3,309)는 13,831 B, ML-DSA-87(공개키 2,592, 서명 4,627)은 19,065 B이며, 어느 경우에도 서명 3개가 공개키 2개보다 큰 비중을 차지한다.](/assets/img/posts/2026-12-27-pqc-13-authbytes.svg){: width="860" height="340" }
_그림 13-6. 핸드셰이크 인증 데이터의 크기_

## 4.2 [체험] 체인별 핸드셰이크 크기 실측 (Ubuntu 26.04, Kali)

여섯 체인을 각각 다른 포트(4441~4446)로 제공하여 한꺼번에 비교한다. 이 설정은 측정을 위한 것이며 443번 사이트는 건드리지 않는다.

```bash
# === Ubuntu 26.04 ===
# sizes_srv.sh : serve each of the six chains on its own port (4441-4446) for size measurement
cd ~/pqc/13
P=4441; : > pqc13.conf
for n in RSA-2048 ECDSA-P256 ML-DSA-44 ML-DSA-65 ML-DSA-87 MIX-SLH; do
  sudo cp $n/chain.crt /etc/nginx/pqc/$n-chain.crt
  sudo cp $n/leaf.key  /etc/nginx/pqc/$n.key
  sudo cp $n/root.crt  /var/www/html/pqc13/$n-root.crt
  echo "server { listen $P ssl; ssl_protocols TLSv1.3; ssl_certificate /etc/nginx/pqc/$n-chain.crt; ssl_certificate_key /etc/nginx/pqc/$n.key; }" >> pqc13.conf
  echo "$n -> port $P"; P=$((P+1))
done
sudo cp pqc13.conf /etc/nginx/sites-available/pqc13
sudo ln -sf /etc/nginx/sites-available/pqc13 /etc/nginx/sites-enabled/pqc13
sudo nginx -t && sudo systemctl reload nginx
```

```text
RSA-2048 -> port 4441
ECDSA-P256 -> port 4442
ML-DSA-44 -> port 4443
ML-DSA-65 -> port 4444
ML-DSA-87 -> port 4445
MIX-SLH -> port 4446
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

```bash
# === Kali ===
# sizes_cli.sh : measure the bytes the client reads during the handshake for each chain
cd ~/pqc/13
S=192.168.0.31; P=4441
for n in RSA-2048 ECDSA-P256 ML-DSA-44 ML-DSA-65 ML-DSA-87 MIX-SLH; do
  curl -s -o $n-root.crt http://$S/pqc13/$n-root.crt
  out=$(echo | openssl s_client -connect $S:$P -CAfile $n-root.crt -verify_return_error 2>&1)
  printf "%-11s %-24s %-22s %s\n" $n "$(echo "$out" | grep -o 'Peer signature type: .*' | cut -d' ' -f4)" \
    "$(echo "$out" | grep -o 'Verify return code: [0-9]* ([a-z]*)')" "$(echo "$out" | grep -o 'read [0-9]* bytes')"
  P=$((P+1))
done
```

```bash
# === Kali ===
cd ~/pqc/13
nano sizes_cli.sh        # paste the script above
bash sizes_cli.sh
```

```text
RSA-2048    rsa_pss_rsae_sha256      Verify return code: 0 (ok) read 3309 bytes
ECDSA-P256  ecdsa_secp256r1_sha256   Verify return code: 0 (ok) read 2333 bytes
ML-DSA-44   mldsa44                  Verify return code: 0 (ok) read 11873 bytes
ML-DSA-65   mldsa65                  Verify return code: 0 (ok) read 15820 bytes
ML-DSA-87   mldsa87                  Verify return code: 0 (ok) read 21054 bytes
MIX-SLH     mldsa44                  Verify return code: 0 (ok) read 18838 bytes
```

ECDSA 실측값 2,333바이트에 성질 13.2의 증가량을 더한 예측값과 실측값을 비교하면 표 13-3과 같다.

**표 13-3.** 핸드셰이크 수신량의 예측과 실측(바이트)

| 체인 | 인증 데이터(공개키 2 + 서명 3) | ECDSA 대비 증가(예측) | 예측 수신량 | 실측 수신량 | 차이 |
|---|---|---|---|---|---|
| ECDSA P-256 | 346 | 0 | (기준) | 2,333 | - |
| ML-DSA-44 | 9,884 | 9,538 | 11,871 | 11,873 | +2 |
| ML-DSA-65 | 13,831 | 13,485 | 15,818 | 15,820 | +2 |
| ML-DSA-87 | 19,065 | 18,719 | 21,052 | 21,054 | +2 |
| 혼합(SLH 루트) | 16,849 | 16,503 | 18,836 | 18,838 | +2 |

네 경우 모두 예측과 실측의 차이가 2바이트이다. 차이가 모두 같은 것은 네 예측이 같은 ECDSA 실측값(2,333바이트)을 기준으로 하기 때문이며, 그 기준 측정의 ECDSA 서명 길이가 가정한 72바이트와 조금 달랐던 것과 DER 길이 필드의 차이로 설명된다. 즉 **양자내성 인증서가 핸드셰이크에 주는 부담은 공개키 2개와 서명 3개의 크기로 거의 완전히 설명된다.**

이 크기를 11편 4절의 초기 혼잡 윈도(10패킷 × 1,460바이트 = 14,600바이트)와 비교하면 그림 13-7과 같다. ML-DSA-44 체인(11,873바이트)은 윈도 안에 들어가므로 서버의 첫 응답을 한 번에 보낼 수 있지만, ML-DSA-65·87 체인과 혼합 체인은 윈도를 넘으므로 서버가 클라이언트의 확인 응답을 기다려야 하고 왕복이 한 번 더 든다. TLS 서버 인증서에 ML-DSA-44가 많이 거론되는 이유가 여기에 있다. 실제 공개 웹에서는 인증서 투명성(CT)의 서명된 인증서 타임스탬프(SCT)가 보통 2~3개 더 붙으므로(11편 4.2절), 여유는 이보다 더 작다. 11편에서 계산으로 추정한 ML-DSA-44 체인의 서버 응답 12,248바이트는 이 실측값(11,873바이트)보다 조금 크다. 11편의 모형이 인증서 1장의 고정 부분을 공개 웹 인증서 수준인 500바이트로 잡았지만, 이 실습 인증서의 고정 부분은 약 300바이트이기 때문이다. 또 `handshake has read`는 레코드 머리부와 EncryptedExtensions·Finished 등을 포함한 TLS 계층의 바이트 수로, TCP 첫 응답의 크기와 정확히 같지는 않다.

![실측한 클라이언트 수신 바이트와 초기 혼잡 윈도. RSA-2048 3,309 B, ECDSA P-256 2,333 B, ML-DSA-44 11,873 B(예측 11,871), ML-DSA-65 15,820 B(예측 15,818), ML-DSA-87 21,054 B(예측 21,052), 혼합 체인 18,838 B(예측 18,836)이다. 초기 혼잡 윈도 14,600 B(10패킷 × 1,460 B)를 넘는 ML-DSA-65, ML-DSA-87, 혼합 체인은 서버의 첫 응답에 왕복이 1번 더 든다. 예측값은 ECDSA 실측값에 공개키 2개와 서명 3개의 크기 차이를 더한 것이다.](/assets/img/posts/2026-12-27-pqc-13-handshake.svg){: width="860" height="370" }
_그림 13-7. 핸드셰이크 수신 바이트와 초기 혼잡 윈도_

## 4.3 [이론] 루트에 SLH-DSA를 쓰는 혼합 체인

루트 CA는 흔히 15~25년 쓰이고 바꾸기가 매우 어렵다. 그래서 루트에는 격자 문제가 아니라 해시 함수의 안전성만 가정하는 SLH-DSA(09편)를 쓰자는 제안이 있다. 혼합 체인의 실측은 그 비용을 정확히 보여 준다(그림 13-8).

- 루트 인증서 자체(8,161바이트)는 전송되지 않으므로 핸드셰이크에 영향이 없다.
- 그러나 루트가 서명한 중간 CA 인증서에는 SLH-DSA-SHA2-128s 서명 7,856바이트가 들어가므로, 중간 CA 인증서가 10,096바이트로 커진다.
- 결과적으로 핸드셰이크 수신량은 순수 ML-DSA-44 체인보다 약 7 KB 많은 18,838바이트이다.

SLH-DSA는 인증서 서명에만 쓰이고, 핸드셰이크마다 새로 만드는 CertificateVerify 서명은 서버의 ML-DSA-44 키가 담당한다. 서명이 느린 SLH-DSA(09편: SLH-DSA-128s 서명 초당 약 5회)를 인증서 발급처럼 드물게 일어나는 작업에만 쓰는 배치이다. 실제로 OpenSSL 3.5·3.6이 TLS 핸드셰이크 서명으로 지원하는 양자내성 서명은 ML-DSA뿐이고(`openssl list -tls-signature-algorithms`), SLH-DSA는 인증서 검증에서만 쓰였다.

![혼합 체인. 루트 CA는 SLH-DSA-SHA2-128s(8,161 B, 전송 안 함, 공개키 32 B와 서명 7,856 B), 중간 CA는 ML-DSA-65(10,096 B, 전송, 루트의 SLH 서명 7,856 B 포함), 서버는 ML-DSA-44(4,929 B, 전송, 중간 CA의 ML-DSA-65 서명 3,309 B 포함)이다. 루트는 흔히 15~25년 쓰이므로 해시 함수의 안전성만 가정하는 SLH-DSA가 보수적인 선택이지만, 그 대가로 루트가 서명한 중간 CA 인증서가 커져 핸드셰이크 실측은 18,838 B(순수 ML-DSA-44 체인은 11,873 B)이다. SLH-DSA는 인증서 서명에만 쓰이고 핸드셰이크 서명은 서버의 ML-DSA-44 키가 한다.](/assets/img/posts/2026-12-27-pqc-13-mixchain.svg){: width="860" height="320" }
_그림 13-8. SLH-DSA 루트를 쓰는 혼합 체인_

측정이 끝나면 nginx를 12편이 끝난 상태로 되돌린다.

```bash
# === Ubuntu 26.04 ===
# restore13.sh : return nginx to the state at the end of lecture 12
cd ~/pqc/13
sudo cp pqc.conf.bak /etc/nginx/sites-available/pqc
sudo rm -f /etc/nginx/sites-enabled/pqc13
grep "ssl_certificate" /etc/nginx/sites-available/pqc
sudo nginx -t && sudo systemctl reload nginx
```

```text
    ssl_certificate     /etc/nginx/pqc/cert.pem;
    ssl_certificate_key /etc/nginx/pqc/key.pem;
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

---

# 5. 다른 전환 방법

## 5.1 [이론] 복합 서명 인증서

이중 인증서가 Hybrid-OR라면, 인증서 하나에 두 서명을 모두 담아 둘 다 검증하게 하는 Hybrid-AND도 생각할 수 있다.

> **정의 13.4 (복합 서명)** **복합 서명**(composite signature)은 양자내성 서명 방식과 고전 서명 방식을 묶어 하나의 서명 방식처럼 쓰는 것이다. 공개키는 두 공개키를 이은 것이고, 서명은 같은 메시지 표현 $M^{\prime}$에 대한 두 서명을 이은 것이며, 검증은 두 서명이 **모두** 유효할 때만 성공한다. X.509에서의 복합 ML-DSA는 RFC 10073(2026년 11월)이 정하였다.

RFC 10073은 ML-DSA와 RSA(PSS, PKCS#1 v1.5), ECDSA, EdDSA(Ed25519, Ed448)의 조합 18가지마다 하나의 OID를 정하고, 메시지 표현으로 메시지 자체가 아니라 $M^{\prime} = \text{Prefix} \parallel \text{Label} \parallel \mathrm{len}(\mathit{ctx}) \parallel \mathit{ctx} \parallel \mathrm{PH}(M)$을 쓴다. Prefix는 고정 문자열 `CompositeAlgorithmSignatures2025`, Label은 조합별 레이블, len(ctx)는 문맥 문자열의 길이 1바이트, PH는 조합별 해시 함수이다. ML-DSA 쪽은 Label을 문맥 문자열로 하여 $M^{\prime}$에 서명하고, 고전 쪽은 $M^{\prime}$에 그대로 서명한다. RFC 10073은 구성 요소 키를 다른 곳에서 다시 쓰는 것을 금지한다(MUST NOT). 이처럼 고정 문자열과 레이블로 **도메인을 분리**하면 복합 서명에서 한쪽 서명만 떼어 내어 단독 서명으로 쓰는 공격을 막을 수 있다(그림 13-9).

![복합 서명 인증서(Composite ML-DSA)의 구조와 검증. 복합 인증서 하나의 공개키는 ML-DSA 공개키와 고전 공개키(예: ECDSA P-256)를 이은 것이며 OID 하나가 두 알고리즘의 조합을 가리킨다. 서명은 ML-DSA 서명과 고전 서명을 이은 것이며 두 서명 모두 같은 메시지 표현 M′에 대한 것이다. M′은 도메인 분리 문자열과 메시지 해시 등을 이은 값으로, 한쪽 서명만 떼어 다른 용도로 쓰지 못하게 한다. 검증은 ML-DSA 검증과 고전 서명 검증이 모두 성공해야 유효한 AND 구조이며, 정리 13.3에 따라 두 서명 방식 중 하나만 위조 불가능해도 복합 서명은 위조 불가능하다.](/assets/img/posts/2026-12-27-pqc-13-composite.svg){: width="860" height="350" }
_그림 13-9. 복합 서명 인증서의 구조와 검증_

복합 서명이 Hybrid-OR(12편 정의 12.3)와 달리 12편의 연결 결합기처럼 '둘 중 하나만 안전해도 안전하다'는 성질은 다음과 같이 증명된다.

> **[참고] 정리 13.3 (복합 서명의 안전성)** 복합 서명 방식이 메시지 $M$에 서명할 때 $M^{\prime} = f(M)$($f$는 고정된 문자열과 $H(M)$을 이어 붙이는 함수. 문맥 문자열 $ctx$가 있으면 $(ctx, M)$ 쌍을 메시지로 보며, 길이 접두가 붙으므로 $f$의 앞부분은 여전히 단사이고 증명은 같다)를 만들고(두 키 쌍은 독립적으로 생성한다. RFC 10073에서는 ML-DSA가 레이블을 ctx로 하여 서명하지만, ctx를 고정한 ML-DSA도 하나의 서명 방식이므로 증명은 같다), 구성 요소 방식 $\Sigma_1, \Sigma_2$로 각각 $M^{\prime}$에 서명한다고 하자. 해시 함수 $H$가 충돌 저항성을 가지고, 두 구성 요소의 개인키가 이 복합 방식 밖에서는 쓰이지 않는다고 하자. 그러면 $\Sigma_1$과 $\Sigma_2$ 가운데 **하나라도** EUF-CMA 안전하면 복합 서명 방식도 EUF-CMA 안전하다.
>
> **증명.** 일반성을 잃지 않고 $\Sigma_1$이 EUF-CMA 안전하다고 하자. 복합 서명을 위조하는 공격자 $\mathcal{A}$가 있다고 가정하고, 이를 이용해 $\Sigma_1$을 공격하는 $\mathcal{B}$를 만든다.
>
> (가) $\mathcal{B}$는 $\Sigma_1$의 공개키 $pk_1$을 받고, $\Sigma_2$의 키 쌍 $(pk_2, sk_2)$는 스스로 만든다. $\mathcal{A}$에게는 복합 공개키 $(pk_1, pk_2)$를 준다.
>
> (나) $\mathcal{A}$가 메시지 $M$의 서명을 요청하면, $\mathcal{B}$는 자신의 서명 오라클에 $f(M)$을 질의하여 $\sigma_1$을 받고, $\sigma_2$는 $sk_2$로 직접 만들어 $(\sigma_1, \sigma_2)$를 돌려준다. $\mathcal{A}$가 보는 것은 실제 복합 서명과 분포가 같다.
>
> (다) $\mathcal{A}$가 요청한 적 없는 $M^{\ast}$에 대해 유효한 $(\sigma_1^{\ast}, \sigma_2^{\ast})$를 내놓으면, 검증이 AND이므로 $\sigma_1^{\ast}$는 $f(M^{\ast})$에 대한 $\Sigma_1$의 유효한 서명이다. 만약 $f(M^{\ast})$가 $\mathcal{B}$가 질의한 어떤 $f(M)$과도 다르면, $\mathcal{B}$는 질의하지 않은 메시지의 서명을 얻었으므로 $\Sigma_1$을 위조한 것이다. 같다면, 즉 어떤 질의 $M_i$에 대해 $f(M^{\ast}) = f(M_i)$이면, $f$의 앞부분은 고정 문자열이므로 $H(M^{\ast}) = H(M_i)$이고 $M^{\ast} \ne M_i$이므로 해시 충돌이다. 이 경우를 위해, 두 키 쌍을 모두 스스로 만들어 $\mathcal{A}$를 실행하고 $(M^{\ast}, M_i)$를 출력하는 충돌 탐색자 $\mathcal{C}$를 따로 생각한다.
>
> 따라서
>
> $$\Pr[\mathcal{A}\text{ 성공}] \le \mathrm{Adv}^{\mathrm{EUF\text{-}CMA}}_{\Sigma_1}(\mathcal{B}) + \mathrm{Adv}^{\mathrm{CR}}_{H}(\mathcal{C})$$
>
> 이고, 둘 다 무시할 만하다. $\Sigma_2$가 안전한 경우도 같다. $\blacksquare$
>
> 개인키를 복합 방식 밖에서 쓰지 않는다는 가정이 필요한 이유는, 같은 ML-DSA 키가 다른 곳에서 단독으로 임의의 메시지에 서명한다면 (나)의 질의 외에도 $f(M^{\ast})$ 모양의 메시지에 대한 서명이 공격자에게 흘러갈 수 있기 때문이다. 도메인 분리 문자열은 이 위험을 줄이는 장치이다.
{: .prompt-info }

복합 서명은 크기가 두 방식의 합이고, 검증자도 두 알고리즘을 모두 지원해야 한다. 2026년 12월 현재 OpenSSL 3.5와 3.6의 서명 알고리즘 목록에는 복합 방식이 없으며(`openssl list -signature-algorithms`), 이 실습 환경에서는 복합 인증서를 만들 수 없다.

## 5.2 [이론] 머클 트리 인증서

4절에서 보았듯이 인증 데이터의 대부분은 서명 3개이다. 서명의 수 자체를 줄이는 접근이 **머클 트리 인증서**이다.

> **정의 13.5 (머클 트리 인증서)** **머클 트리 인증서**(Merkle Tree Certificates, MTC)는 CA가 많은 인증서를 모아 머클 트리(09편 정의 09.3)를 만들고 그 **트리 헤드**(tree head)에만 서명하며, 각 서버의 인증서로는 자기 항목이 그 트리에 포함되어 있다는 **포함 증명**(inclusion proof)을 쓰는 방식이다. 검증자는 서명된 트리 헤드를 미리 받아 두고, 핸드셰이크에서는 포함 증명의 해시만 확인한다. 서명된 트리 헤드를 아직 받지 못한 검증자를 위해, 트리에 대한 서명을 함께 담은 인증서 형태도 함께 정의되어 있다(draft-ietf-plants-merkle-tree-certs).

포함 증명의 크기는 09편의 인증 경로와 같다. $N$개의 인증서를 담은 트리에서 포함 증명은 $\lceil \log_2 N \rceil$개의 해시로 이루어지므로, $N = 2^{20}$(약 100만 개)이고 해시가 32바이트이면 $20 \times 32 = 640$바이트이다(그림 13-10). 이로써 중간 CA 인증서와 CA 서명 두 개(ML-DSA-44이면 4,840바이트), 그리고 SCT 서명이 해시 몇백 바이트로 바뀐다. 다만 서버의 공개키와 CertificateVerify 서명은 그대로 남으므로, ML-DSA-44 서버의 인증 데이터는 약 $1{,}312 + 2{,}420 + 640 \approx 4{,}400$바이트이다. 그 대가는, 트리 헤드가 서명되어 검증자에게 배포될 때까지 새 인증서를 쓸 수 없다는 지연과, 트리 헤드를 미리 배포하는 체계가 필요하다는 점이다.

![머클 트리 인증서의 원리. 인증서 1부터 8까지가 잎이고, 해시 노드를 거쳐 CA가 서명하는 트리 헤드로 모인다. 인증서 6의 포함 증명은 형제 노드 해시 3개(H(인증서 5), H(7·8), H(1~4))이다. N개의 인증서이면 증명은 log₂N개의 해시이며, N = 2²⁰(약 100만)일 때 20 × 32 B = 640 B로 09편의 인증 경로와 같은 원리이다. 브라우저는 서명된 트리 헤드를 미리 받아 두므로 핸드셰이크에서는 CA 서명 대신 해시 몇 개가 오가며, 서버 공개키와 CertificateVerify는 그대로 남는다.](/assets/img/posts/2026-12-27-pqc-13-mtc.svg){: width="860" height="380" }
_그림 13-10. 머클 트리 인증서의 원리_

Google은 2026년 2월 Chrome 보안 블로그에서, 공개 웹을 위한 양자내성 인증서로 MTC만을 지원하는 별도의 루트 저장소(Chrome Quantum-resistant Root Store)를 만들겠다고 발표하였다. MTC는 IETF PLANTS 작업반에서 표준화가 진행 중이며, 이 저장소에 CA를 받아들이는 단계는 2027년 3분기를 목표로 한다. 같은 글은 양자내성 서명을 담은 기존 형식의 X.509 인증서를 Chrome 루트 저장소에 넣을 당장의 계획은 없으며, Chrome은 그런 인증서를 루트 저장소 밖의 사설 PKI 용도로만 지원할 것이라고 밝혔다.

## 5.3 [이론] 네 방법의 비교

지금까지 본 네 방법을 비교하면 그림 13-11과 같다.

> **정의 13.6 (사설 PKI와 공개 PKI)** **공개 PKI**는 브라우저와 운영체제의 루트 저장소에 들어 있는 공인 CA가 불특정 다수의 클라이언트를 위해 인증서를 발급하는 체계이다(웹 PKI). **사설 PKI**(private PKI)는 기업·기관이 자체 루트 CA를 운영하고 자신이 관리하는 클라이언트에만 그 루트를 신뢰 앵커로 배포하는 체계이며, VPN, 내부 서비스 간 상호 인증(mTLS), IoT 장비 등에서 쓰인다.

사설 PKI는 루트 저장소와 클라이언트를 직접 관리하므로, 이 편의 실습처럼 순수 ML-DSA 체인이나 혼합 체인을 지금 바로 도입할 수 있다. 공개 PKI는 수많은 브라우저와 CA가 함께 움직여야 하므로, 위에서 본 것처럼 브라우저의 정책을 따라 전환이 진행된다.

![양자내성 인증서로 가는 네 가지 방법(2026년 12월). 순수 PQC 체인은 체인 전체가 ML-DSA이고 RFC 9881(2025)이 규정하며 인증 데이터가 약 10~19 KB이고 구형 클라이언트가 접속할 수 없으나 사설 PKI에 바로 적용할 수 있다. 이중 인증서는 ECDSA 체인과 ML-DSA 체인을 서버가 클라이언트별로 선택하여 하위 호환을 유지하지만 구형 연결은 고전 서명에 의존하는 OR 구조이며 nginx로 실측하였다. 복합 인증서는 키와 서명이 ML-DSA와 고전 방식으로 둘씩이며 RFC 10073(2026-11)이 규정하고 둘 다 검증하는 AND 구조로 크기는 두 방식의 합이며 OpenSSL 3.5와 3.6은 지원하지 않는다. 머클 트리 인증서는 CA가 트리 헤드에 한 번 서명하고 CA 서명이 수백 바이트의 포함 증명으로 바뀌며 IETF PLANTS 작업반에서 표준화 중이고 Chrome이 2027년을 목표로 한다.](/assets/img/posts/2026-12-27-pqc-13-strategies.svg){: width="860" height="400" }
_그림 13-11. 양자내성 인증서로 가는 네 가지 방법_

**표 13-4.** 네 방법의 비교

| 방법 | 안전성 구조 | 크기(인증 데이터) | 구형 클라이언트 | 2026년 12월 현황 |
|---|---|---|---|---|
| 순수 PQC 체인 | PQC 단독 | ML-DSA-44 약 9.9 KB | 접속 불가 | RFC 9881·9909, OpenSSL 3.5 지원 |
| 이중 인증서 | 연결마다 하나(OR) | 클라이언트에 따라 다름 | 지원(고전 체인) | nginx 등에서 바로 가능 |
| 복합 서명 | 둘 다 검증(AND) | 두 방식의 합 | 복합 방식을 알아야 함 | RFC 10073, OpenSSL 3.5·3.6 미지원 |
| 머클 트리 인증서 | 트리 헤드 서명 + 해시 | 서버 공개키 + CertificateVerify + 포함 증명(ML-DSA-44 약 4.4 KB) | 별도 체계 필요 | IETF 표준화 중, Chrome 2027년 목표 |


## 5.4 [이론] 폐지 정보와 국내 PKI

인증서는 유효기간 안에도 개인키 유출 등으로 무효가 될 수 있으므로, CA는 폐지 정보를 따로 발행한다.

> **정의 13.7 (CRL과 OCSP)** **인증서 폐지 목록**(certificate revocation list, CRL)은 CA가 폐지한 인증서의 일련번호를 모아 서명한 목록이다(RFC 5280). **온라인 인증서 상태 프로토콜**(Online Certificate Status Protocol, OCSP)은 인증서 하나의 상태를 질의하면 응답자(OCSP responder)가 서명한 상태 응답을 돌려주는 프로토콜이다(RFC 6960). 서버가 받아 둔 OCSP 응답을 핸드셰이크에 함께 실어 보내는 것을 **OCSP 스테이플링**(OCSP stapling)이라 한다.

CRL과 OCSP 응답도 서명된 문서이므로 서명 방식을 바꾸면 함께 커진다. CRL은 목록 하나에 서명이 하나이므로 목록이 길수록 증가의 비율은 작다. 반면 OCSP 응답은 인증서 하나마다 서명 하나가 붙으므로, ML-DSA-44로 서명하면 응답 하나가 서명만으로 약 2.4 KB가 되고, 응답자 인증서를 함께 넣는 경우에는 공개키 하나와 서명 하나가 더 붙는다. 스테이플링을 쓰면 이 크기가 그대로 핸드셰이크에 더해지므로, 성질 13.2의 '공개키 2개 + 서명 3개'는 스테이플링이 없을 때의 최솟값으로 보아야 한다.

국내에는 행정기관이 쓰는 행정전자서명 인증체계(GPKI)와 금융·민간 거래에 쓰이는 공동인증서 체계(NPKI)가 있다. 국가정보원·국가보안기술연구소의 「PQC 전환 가이드북」 초안(2026년 11월)은 PKI의 전환과 관련하여 GPKI와 NPKI 사이의 교차인증, 기존 PKI와 양자내성 PKI를 나란히 운영하는 병렬 PKI, 복합·이중 인증서, CRL·OCSP의 부하 대책을 다룬다. 같은 초안은 이미 만들어진 전자서명은 장기 검증 체계를 통해 대체로 다시 서명할 필요가 없지만, 인증서는 양자내성 방식으로 재발급해야 한다고 본다. 이 내용은 초안에 근거하므로 확정 문서가 나오면 다시 확인해야 한다(16편).

---

# 6. 전환 일정과 우선순위

서명과 인증서의 전환에 관한 주요 일정은 그림 13-12와 같다. 미국 NIST IR 8547은 양자 취약 공개키 방식을 2030년 이후 사용 중단 권고(deprecated), 2035년 이후 금지(disallowed)로 정하였고, 행정명령 EO 14412는 고가치·고영향 시스템의 서명 전환 기한을 2031년 12월 31일로 두었다. 미국 국가안보시스템용 CNSA 2.0은 소프트웨어·펌웨어 서명을 2030년까지 양자내성 방식만 쓰도록 요구한다. 한국에서는 KCMVP가 2026년 9월 양자내성암호 검증 정책을 공개하였으며, 서명 분야의 후보로 ML-DSA, SLH-DSA, HAETAE, AIMer를 두고 있다(16편).

![서명과 인증서 전환의 주요 일정. 2025-10 RFC 9881(X.509에서 ML-DSA 사용 규정), 2025-12 RFC 9909(X.509에서 SLH-DSA 사용 규정), 2026-11 RFC 10073(복합 ML-DSA 서명 규정), 2027년 3분기 Chrome 양자내성 루트 저장소(MTC 전용) CA 모집 목표, 2030 NIST IR 8547의 양자 취약 공개키 방식 사용 중단 권고와 CNSA 2.0 소프트웨어·펌웨어 서명 전용, 2031-12-31 미국 EO 14412의 고가치·고영향 시스템 서명 전환 기한, 2035 NIST IR 8547의 양자 취약 공개키 방식 금지.](/assets/img/posts/2026-12-27-pqc-13-timeline.svg){: width="860" height="330" }
_그림 13-12. 서명과 인증서 전환의 주요 일정_

이 편의 실습과 정리 13.1에서 다음과 같은 우선순위가 나온다.

1. **루트부터 준비한다.** 루트 CA는 수명이 길고 교체에 시간이 오래 걸리며, 루트가 깨지면 경로 전체가 무너진다(정리 13.1). 새 양자내성 루트를 미리 만들어 루트 저장소에 보급해 두어야 한다.
2. **사설 PKI는 지금 시작할 수 있다.** 클라이언트를 직접 관리하는 환경에서는 ML-DSA 체인을 바로 도입할 수 있으며, 구형 장비가 남아 있다면 이중 인증서로 과도기를 넘긴다.
3. **크기 예산을 계산한다.** 성질 13.2와 초기 혼잡 윈도로 체인의 크기가 왕복 수에 주는 영향을 미리 계산하고, 서버 인증서에는 ML-DSA-44처럼 작은 파라미터를, 루트에는 보수적인 선택을 검토한다.
4. **공개 웹은 브라우저의 정책을 따른다.** 공개 웹 인증서의 형식은 브라우저와 CA 사이의 합의로 정해지며, 현재 Chrome은 머클 트리 인증서를 목표로 하고 있다.

---

# 7. 요약

- **공개키 인증서**는 주체의 이름과 공개키에 발급자가 서명한 문서이며, ML-DSA 인증서의 크기는 사실상 '주체의 공개키 1개 + 발급자의 서명 1개'로 정해진다(ML-DSA-44 서버 인증서 4,040바이트 중 92%).
- **인증 경로**의 안전성은 각 단계 서명의 위조 확률의 합 이하로 억제되므로(basicConstraints 검사 전제), 루트를 포함한 모든 단계가 양자내성이어야 한다(정리 13.1).
- OpenSSL 3.5로 ML-DSA 체인과 SLH-DSA 루트 혼합 체인을 발급하였고, nginx에 적용하자 Kali는 `mldsa44`로 접속하였지만 OpenSSL 3.0 클라이언트는 `handshake_failure`로 실패하였다.
- **이중 인증서**는 클라이언트의 `signature_algorithms`에 따라 체인을 골라 신구 클라이언트를 함께 지원하지만, 구형 연결의 인증은 여전히 고전 서명에 의존한다(OR 구조).
- 핸드셰이크 인증 데이터는 **공개키 2개 + 서명 3개**로 어림되며(성질 13.2), 예측은 실측과 2바이트 이내로 일치하였다. ML-DSA-44 체인(11,873바이트)은 초기 혼잡 윈도 안에 들어가지만, ML-DSA-65·87과 SLH-DSA 루트 혼합 체인은 왕복이 하나 더 든다.
- **복합 서명**은 두 서명을 모두 검증하는 AND 구조로, 둘 중 하나만 위조 불가능해도 안전하다(정리 13.3, RFC 10073). **머클 트리 인증서**는 CA 서명 대신 포함 증명을 보내며, Chrome이 공개 웹의 양자내성 인증서로 추진하고 있다. CRL·OCSP 응답도 서명 문서이므로 함께 커진다.
- 다음 14편에서는 이러한 전환을 조직 차원에서 계획하기 위해, 시스템 안의 암호 사용을 찾아내는 암호 인벤토리를 다룬다.

---

# 확인 문제

> **문제 1.** TLS 1.3 핸드셰이크에서 서버가 보통 보내지 **않는** 것은?  
> ① 서버 인증서  
> ② 중간 CA 인증서  
> ③ 루트 CA 인증서  
> ④ CertificateVerify 서명
{: .prompt-tip }

**정답:** **③** 루트 CA 인증서는 클라이언트가 신뢰 앵커로 미리 보관하고 있으므로 보통 보내지 않는다(1.2절, 그림 13-3).

> **문제 2.** 실습에서 만든 ML-DSA-44 서버 인증서(4,040바이트)에서 가장 큰 부분은?  
> ① 주체의 공개키  
> ② 발급자의 서명  
> ③ 주체 이름과 발급자 이름  
> ④ subjectAltName 확장
{: .prompt-tip }

**정답:** **②** 발급자의 서명 2,420바이트(60%)이고, 주체의 공개키 1,312바이트(32%)가 그다음이다(그림 13-2).

> **문제 3.** 정리 13.1에 따르면, 서버 인증서와 중간 CA 인증서를 ML-DSA로 바꾸었지만 루트 CA는 RSA로 남겨 두었을 때 CRQC가 등장하면 어떻게 되는가?  
> ① 서버 인증서가 ML-DSA이므로 안전하다  
> ② 공격자가 루트의 서명을 위조하여 가짜 중간 CA를 만들고, 그 아래의 인증서를 마음대로 발급할 수 있다  
> ③ 루트는 전송되지 않으므로 영향이 없다  
> ④ CertificateVerify만 위험하다
{: .prompt-tip }

**정답:** **②** 경로의 어느 한 단계라도 위조되면 그 아래 전체가 무너진다. 루트가 전송되지 않는다는 것은 크기의 문제일 뿐 안전성과는 무관하다(정리 13.1). 같은 이유로 루트 저장소에 고전 루트가 남아 있으면 그 루트로도 경로를 위조할 수 있다.

> **문제 4.** ML-DSA 인증서만 설정한 nginx 서버에 OpenSSL 3.0 클라이언트가 접속하면 어떻게 되는가?  
> ① ECDSA 인증서가 자동으로 만들어진다  
> ② 서버가 handshake_failure 경보를 보내고 접속이 실패한다  
> ③ 인증서 검증 없이 접속된다  
> ④ 키 설정만 고전 방식으로 바뀌고 접속된다
{: .prompt-tip }

**정답:** **②** 클라이언트의 signature_algorithms에 맞는 인증서가 없기 때문이다(3.1절).

> **문제 5.** 성질 13.2로 계산할 때, 체인 전체를 ECDSA P-256(공개키 65, 서명 약 72바이트)에서 ML-DSA-65(공개키 1,952, 서명 3,309바이트)로 바꾸면 서버가 보내는 양은 약 얼마나 늘어나는가?  
> ① 약 3.2 KB  
> ② 약 5.2 KB  
> ③ 약 13.5 KB  
> ④ 약 19 KB
{: .prompt-tip }

**정답:** **③** $2 \times (1{,}952 - 65) + 3 \times (3{,}309 - 72) = 3{,}774 + 9{,}711 = 13{,}485$바이트이며, 실측 증가는 13,487바이트였다(표 13-3).

> **문제 6.** 복합 서명(정리 13.3)에 대한 설명으로 옳은 것은?  
> ① 두 서명 중 하나만 검증하면 된다  
> ② 두 서명 방식이 모두 안전해야만 안전하다  
> ③ 두 서명을 모두 검증하므로, 두 방식 중 하나만 위조 불가능해도 위조 불가능하다  
> ④ 서명의 크기가 두 방식 중 작은 쪽과 같다
{: .prompt-tip }

**정답:** **③** AND 구조이며, 크기는 두 방식의 합이다(5.1절).

> **문제 7.** 머클 트리 인증서에서 인증서 $2^{20}$개를 담은 트리의 포함 증명 크기는? (해시는 32바이트)  
> ① 32바이트  
> ② 640바이트  
> ③ 2,420바이트  
> ④ 32 MB
{: .prompt-tip }

**정답:** **②** 포함 증명은 $\log_2 2^{20} = 20$개의 해시이므로 $20 \times 32 = 640$바이트이다(5.2절).

---

# 연습 문제

이 절의 각 예제는 풀이 전체를 먼저 보여 주며, 뒤따르는 연습은 그 예제와 같은 방법으로 풀도록 구성한다. 기본 연습은 예제 13.1과 같은 크기 예산의 계산을, 실습 연습은 예제 13.2와 같은 체인 발급과 측정을 다루고, 응용 연습은 사설 PKI의 전환 설계를 다룬다.

## 예제

> **예제 13.1** 4.2절에서 ML-DSA-44 체인의 핸드셰이크 수신량은 11,873바이트로 실측되었다. 체인 전체를 ML-DSA-65로 바꾸었을 때의 수신량을 성질 13.2로 예측하고, 초기 혼잡 윈도(14,600바이트)와 비교하여 서버의 첫 응답에 필요한 왕복 수를 구하라.
{: .prompt-info }

**풀이.**

1. 성질 13.2에서 A = ML-DSA-44($p_A = 1{,}312$, $s_A = 2{,}420$), B = ML-DSA-65($p_B = 1{,}952$, $s_B = 3{,}309$)로 둔다(그림 13-6).
2. 공개키 2개의 증가는 $2 \times (1{,}952 - 1{,}312) = 2 \times 640 = 1{,}280$바이트이다.
3. 서명 3개의 증가는 $3 \times (3{,}309 - 2{,}420) = 3 \times 889 = 2{,}667$바이트이다.
4. 따라서 $\Delta \approx 1{,}280 + 2{,}667 = 3{,}947$바이트이고, 예측 수신량은 $11{,}873 + 3{,}947 = 15{,}820$바이트이다. 이는 표 13-3의 실측값 15,820바이트와 정확히 같다. 기준을 ECDSA 실측값이 아니라 같은 ML-DSA 계열의 실측값으로 잡았으므로, 표 13-3에서 본 2바이트의 차이(ECDSA 서명 길이의 변동)가 생기지 않는다.
5. 15,820바이트는 14,600바이트를 1,220바이트 넘는다. 11편 정리 11.3으로 계산하면 $k = \lceil \log_2 (15{,}820 / 14{,}600 + 1) \rceil = \lceil \log_2 2.08 \rceil = 2$이므로, 서버의 첫 응답을 보내는 데 왕복이 2번 든다. ML-DSA-44 체인은 $\lceil \log_2 (11{,}873 / 14{,}600 + 1) \rceil = \lceil \log_2 1.81 \rceil = 1$번이다. 다만 `handshake has read`는 TLS 계층의 바이트 수이므로, 4.2절에서 말한 대로 이 왕복 수는 어림이다.

> **예제 13.2** 2.1절의 `chain.sh`로 루트만 ML-DSA-65이고 중간 CA와 서버는 ML-DSA-44인 체인 `MIX-65-44`를 만들어라. 실행하기 전에 세 인증서의 DER 크기와 전송량을 표 13-2로부터 예측하고, 결과와 비교하라.
{: .prompt-info }

**풀이.** 먼저 예측한다. 인증서의 크기는 '주체의 공개키 + 발급자의 서명 + 나머지 필드'이다(1.1절). 표 13-2의 순수 ML-DSA 체인에서 나머지 필드의 크기를 구하면 단계마다 일정하다.

- 루트: $4{,}009 - 1{,}312 - 2{,}420 = 277$, $5{,}538 - 1{,}952 - 3{,}309 = 277$
- 중간 CA: $4{,}020 - 1{,}312 - 2{,}420 = 288$, $5{,}549 - 1{,}952 - 3{,}309 = 288$
- 서버: $4{,}040 - 1{,}312 - 2{,}420 = 308$, $5{,}569 - 1{,}952 - 3{,}309 = 308$

나머지 필드는 이름, 유효기간, 확장 등이므로 단계마다 다르지만, 같은 단계에서는 ML-DSA의 파라미터와 무관하다. 이를 쓰면 `MIX-65-44`의 크기는 다음과 같이 예측된다.

1. 루트(ML-DSA-65 공개키, 자기 자신의 ML-DSA-65 서명): $1{,}952 + 3{,}309 + 277 = 5{,}538$바이트. 순수 ML-DSA-65 체인의 루트와 같다.
2. 중간 CA(ML-DSA-44 공개키, 루트의 ML-DSA-65 서명): $1{,}312 + 3{,}309 + 288 = 4{,}909$바이트.
3. 서버(ML-DSA-44 공개키, 중간 CA의 ML-DSA-44 서명): $1{,}312 + 2{,}420 + 308 = 4{,}040$바이트. 순수 ML-DSA-44 체인의 서버와 같다.
4. 전송량은 $4{,}909 + 4{,}040 = 8{,}949$바이트이다.

이제 Ubuntu 26.04에서 실행한다. 2.1절에서 저장한 `chain.sh`를 그대로 쓰고 인자만 바꾼다.

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/13
bash chain.sh MIX-65-44 "-algorithm ML-DSA-65" "-algorithm ML-DSA-44" "-algorithm ML-DSA-44"
```

```text
MIX-65-44    root  5538  intermediate  4909  server  4040  sent(server+int)   8949  leaf.crt: OK
```

예측이 바이트 단위까지 맞는다. ML-DSA 서명은 길이가 고정이므로 실행할 때마다 같은 값이 나온다. 순수 ML-DSA-44 체인(전송량 8,060바이트)과 비교하면 전송량이 $8{,}949 - 8{,}060 = 889$바이트 늘었는데, 이는 중간 CA 인증서 안의 루트 서명이 ML-DSA-44에서 ML-DSA-65로 커진 만큼($3{,}309 - 2{,}420$)이다. 루트의 공개키(1,952바이트)는 루트 인증서에만 들어 있고 루트 인증서는 전송되지 않으므로(그림 13-3) 핸드셰이크 크기에 영향을 주지 않는다. 마지막의 `leaf.crt: OK`는 서로 다른 ML-DSA 파라미터가 섞인 인증 경로도 정상적으로 검증됨을 보여 준다.

## 기본 연습

> **연습 13.1** 예제 13.1과 같은 방법으로, ML-DSA-44 체인의 실측값(11,873바이트)에서 출발하여 체인 전체를 ML-DSA-87(공개키 2,592바이트, 서명 4,627바이트)로 바꾸었을 때의 수신량과 서버의 첫 응답에 필요한 왕복 수를 구하라.
{: .prompt-tip }

**풀이:** 공개키 2개의 증가는 $2 \times (2{,}592 - 1{,}312) = 2 \times 1{,}280 = 2{,}560$바이트, 서명 3개의 증가는 $3 \times (4{,}627 - 2{,}420) = 3 \times 2{,}207 = 6{,}621$바이트이다. $\Delta \approx 2{,}560 + 6{,}621 = 9{,}181$바이트이므로 예측 수신량은 $11{,}873 + 9{,}181 = 21{,}054$바이트이며, 표 13-3의 실측값과 같다. 정리 11.3으로 $k = \lceil \log_2 (21{,}054 / 14{,}600 + 1) \rceil = \lceil \log_2 2.44 \rceil = 2$이므로 왕복이 2번 든다. 증가분 9,181바이트 가운데 약 72%(6,621바이트)가 서명 3개에서 나온다. 따라서 인증 데이터를 줄이려면 서명의 크기나 개수를 줄여야 하며, 5.2절의 머클 트리 인증서가 서명의 개수를 줄이는 방법이다.

> **연습 13.2** 루트 CA만 ML-DSA-65이고 중간 CA와 서버는 ML-DSA-44인 체인(예제 13.2의 `MIX-65-44`)의 핸드셰이크 수신량을 성질 13.2의 방법으로 예측하라. ECDSA 실측값(2,333바이트)을 기준으로 한 값과 ML-DSA-44 실측값(11,873바이트)을 기준으로 한 값을 모두 구하고, 이 체인이 초기 혼잡 윈도 안에 들어가는지 판단하라.
{: .prompt-tip }

**풀이:** 전송되는 공개키는 중간 CA와 서버의 ML-DSA-44 두 개($2 \times 1{,}312 = 2{,}624$바이트)이고, 서명은 루트→중간의 ML-DSA-65(3,309바이트), 중간→서버의 ML-DSA-44(2,420바이트), CertificateVerify의 ML-DSA-44(2,420바이트)이다. 인증 데이터는 $2{,}624 + 3{,}309 + 2{,}420 + 2{,}420 = 10{,}773$바이트이다.

- ECDSA 기준: $2{,}333 + (10{,}773 - 346) = 12{,}760$바이트.
- ML-DSA-44 기준: 순수 ML-DSA-44 체인과 달라지는 것은 루트→중간 서명 하나뿐이므로 $11{,}873 + (3{,}309 - 2{,}420) = 12{,}762$바이트.

두 값의 차이 2바이트는 표 13-3에서 본 ECDSA 기준의 오차와 같다. 어느 값이든 14,600바이트보다 작으므로(여유 약 1.8 KB) 서버의 첫 응답은 왕복 1번에 전송된다. 심화 문제 1처럼 루트를 ML-DSA-87로, 중간 CA를 ML-DSA-65로 함께 바꾸면 15,607바이트로 윈도를 넘는 것과 비교하면, 루트를 강하게 하는 비용은 중간 CA 인증서에 들어가는 루트 서명 하나의 크기 차이로 정해진다는 것을 알 수 있다.

> **연습 13.3** ML-DSA-44 체인(수신량 11,873바이트)의 서버가 OCSP 스테이플링(정의 13.7)으로, 중간 CA가 ML-DSA-44로 직접 서명한 OCSP 응답을 핸드셰이크에 함께 보낸다고 하자. (1) 응답의 서명만 더한 수신량과 초기 혼잡 윈도까지의 여유를 구하고, (2) 응답자 인증서(ML-DSA-44 공개키와 중간 CA의 ML-DSA-44 서명을 담은 인증서)까지 함께 넣는 경우를 판단하라.
{: .prompt-tip }

**풀이:** (1) OCSP 응답에는 서명이 하나 붙으므로(5.4절) 최소 2,420바이트가 늘어 $11{,}873 + 2{,}420 = 14{,}293$바이트가 된다. 윈도까지의 여유는 $14{,}600 - 14{,}293 = 307$바이트뿐이다. 응답에는 서명 외에도 대상 인증서의 식별 정보, 상태, 시각 같은 필드가 들어가므로, 이 필드들이 307바이트를 넘으면 윈도를 넘어 왕복이 하나 더 든다. 즉 스테이플링이 없을 때 약 2.7 KB의 여유가 있던 ML-DSA-44 체인도 경계에 놓인다. (2) 응답자 인증서를 넣으면 공개키 1,312바이트와 서명 2,420바이트, 그리고 인증서의 나머지 필드(이 실습의 인증서에서 약 300바이트)가 더해지므로, 나머지 필드를 빼고 세어도 $14{,}293 + 1{,}312 + 2{,}420 = 18{,}025$바이트가 되어 분명히 윈도를 넘는다. 따라서 성질 13.2의 '공개키 2개 + 서명 3개'는 최솟값이며, 크기 예산을 세울 때는 스테이플링과 SCT(4.2절)처럼 함께 실리는 서명까지 세어야 한다.

## 실습 연습

> **연습 13.4** 예제 13.2와 같은 방법으로, 루트는 SLH-DSA-SHA2-128s이고 중간 CA와 서버는 ML-DSA-44인 체인 `MIX-SLH44`를 `chain.sh`로 만들어라. 실행하기 전에 세 인증서의 크기와 전송량을 예측하고, 2.1절의 `MIX-SLH`(중간 CA가 ML-DSA-65)와 전송량을 비교하라.
{: .prompt-tip }

**풀이:** 예측은 다음과 같다.

1. 루트: `MIX-SLH`의 루트와 알고리즘과 이름이 같으므로 8,161바이트이다(표 13-2). 예제 13.2의 방법대로 '공개키 32 + 서명 7,856 + 나머지 277'을 더하면 8,165바이트가 되어 4바이트 많다. SLH-DSA의 공개키는 32바이트로 매우 작아서, 공개키를 감싸는 두 DER 항목(공개키 정보 SEQUENCE와 BIT STRING)의 길이 필드가 각각 2바이트씩 짧아지기 때문이다(`openssl asn1parse`로 보면 두 항목의 `hl`이 4가 아니라 2이다).
2. 중간 CA(ML-DSA-44 공개키, 루트의 SLH-DSA 서명): $1{,}312 + 7{,}856 + 288 = 9{,}456$바이트.
3. 서버(ML-DSA-44 공개키, 중간 CA의 ML-DSA-44 서명): $1{,}312 + 2{,}420 + 308 = 4{,}040$바이트.
4. 전송량: $9{,}456 + 4{,}040 = 13{,}496$바이트.

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/13
bash chain.sh MIX-SLH44 "-algorithm SLH-DSA-SHA2-128s" "-algorithm ML-DSA-44" "-algorithm ML-DSA-44"
```

```text
MIX-SLH44    root  8161  intermediate  9456  server  4040  sent(server+int)  13496  leaf.crt: OK
```

`MIX-SLH`의 전송량 15,025바이트보다 $15{,}025 - 13{,}496 = 1{,}529$바이트 작다. 이 차이는 중간 CA 공개키의 차이(ML-DSA-65 1,952바이트와 ML-DSA-44 1,312바이트, 640바이트)와 중간 CA가 서버 인증서에 한 서명의 차이(3,309바이트와 2,420바이트, 889바이트)를 합한 $640 + 889 = 1{,}529$바이트와 같다. 루트를 SLH-DSA로 하는 비용, 즉 중간 CA 인증서 안의 7,856바이트 서명은 그대로 남고, 중간 CA를 가볍게 하면 그 아래 단계의 비용만 줄어든다.

> **연습 13.5** 예제 13.2와 연습 13.4에서 만든 두 체인을 nginx의 4447번과 4448번 포트로 제공하고, Kali에서 핸드셰이크 수신량을 재어라. 결과를 연습 13.2의 예측과 성질 13.2로 비교하고, 초기 혼잡 윈도에 비추어 해석하라. 측정이 끝나면 추가한 설정을 지운다.
{: .prompt-tip }

**풀이:** 4.2절의 `sizes_srv.sh`와 같은 방법으로 두 포트를 연다. 4.3절의 `restore13.sh`가 지운 것은 `pqc13` 사이트이므로, 이번에는 이름이 다른 `pqc13x` 사이트를 만든다.

```bash
# === Ubuntu 26.04 ===
# sizes_mix.sh : serve MIX-65-44 on port 4447 and MIX-SLH44 on port 4448
cd ~/pqc/13
P=4447; : > pqc13x.conf
for n in MIX-65-44 MIX-SLH44; do
  sudo cp $n/chain.crt /etc/nginx/pqc/$n-chain.crt
  sudo cp $n/leaf.key  /etc/nginx/pqc/$n.key
  sudo cp $n/root.crt  /var/www/html/pqc13/$n-root.crt
  echo "server { listen $P ssl; ssl_protocols TLSv1.3; ssl_certificate /etc/nginx/pqc/$n-chain.crt; ssl_certificate_key /etc/nginx/pqc/$n.key; }" >> pqc13x.conf
  echo "$n -> port $P"; P=$((P+1))
done
sudo cp pqc13x.conf /etc/nginx/sites-available/pqc13x
sudo ln -sf /etc/nginx/sites-available/pqc13x /etc/nginx/sites-enabled/pqc13x
sudo nginx -t && sudo systemctl reload nginx
```

Kali에서는 4.2절의 `sizes_cli.sh`에서 체인 이름과 시작 포트만 바꾼 스크립트를 만들어 실행한다.

```bash
# === Kali ===
cd ~/pqc/13
sed -e 's/P=4441/P=4447/' \
    -e 's/for n in RSA-2048 ECDSA-P256 ML-DSA-44 ML-DSA-65 ML-DSA-87 MIX-SLH; do/for n in MIX-65-44 MIX-SLH44; do/' \
    sizes_cli.sh > sizes_mix_cli.sh
bash sizes_mix_cli.sh
```

두 체인 모두 ML-DSA와 SLH-DSA 서명만 쓰므로 길이가 고정되어 있고, 결과는 다음과 같아야 한다.

```text
MIX-65-44   mldsa44                  Verify return code: 0 (ok) read 12762 bytes
MIX-SLH44   mldsa44                  Verify return code: 0 (ok) read 17309 bytes
```

- **MIX-65-44**: 12,762바이트는 연습 13.2에서 ML-DSA-44 실측값을 기준으로 한 예측과 같다. 윈도(14,600바이트) 안이므로 왕복 1번이다.
- **MIX-SLH44**: 순수 ML-DSA-44 체인과 달라지는 것은 루트→중간 서명 하나이므로 예측값은 $11{,}873 + (7{,}856 - 2{,}420) = 17{,}309$바이트이다. `MIX-SLH`의 실측값에서 연습 13.4의 차이를 빼도 $18{,}838 - 1{,}529 = 17{,}309$바이트로 같다. 윈도를 넘으므로 정리 11.3으로 $\lceil \log_2 (17{,}309 / 14{,}600 + 1) \rceil = \lceil \log_2 2.19 \rceil = 2$번의 왕복이 든다.

두 결과에서 `Peer signature type`은 모두 `mldsa44`이다. 루트의 방식과 관계없이 핸드셰이크 서명(CertificateVerify)은 서버 키가 하기 때문이다(4.3절). 중간 CA를 ML-DSA-44로 가볍게 해도, SLH-DSA-128s 루트의 서명 7,856바이트만으로 윈도의 여유가 모두 사라진다는 것을 알 수 있다. 측정이 끝나면 추가한 사이트를 지운다.

```bash
# === Ubuntu 26.04 ===
sudo rm -f /etc/nginx/sites-enabled/pqc13x
sudo nginx -t && sudo systemctl reload nginx
```

## 응용 연습

> **연습 13.6** 어느 기업이 사내 서비스 사이의 상호 인증(mTLS)을 위해 사설 PKI(정의 13.6)를 운영한다. 서버 인증서는 약 2,000장이고 1년마다 갱신하며, 새 루트 CA는 20년 동안 쓸 계획이다. 클라이언트는 대부분 OpenSSL 3.5 이상이지만, 2029년까지 교체할 수 없는 OpenSSL 3.0 기반 장비가 일부 남아 있다. 루트, 중간 CA, 서버 인증서의 서명 알고리즘과 배치 방식(순수 체인, 이중 인증서 등)을 정하고, 그 근거를 정리 13.1, 성질 13.2, 초기 혼잡 윈도로 설명하라. 또 구형 장비가 모두 사라진 뒤에 해야 할 일을 제시하라.
{: .prompt-tip }

**풀이 방향:**

- **루트.** 수명이 20년으로 길고, 루트가 깨지면 그 아래 경로 전체가 무너지므로(정리 13.1) 보수적으로 고른다. 해시 함수의 안전성만 가정하는 SLH-DSA(4.3절)나 범주 5의 ML-DSA-87이 후보이다. 루트의 서명은 중간 CA 인증서에 들어가 핸드셰이크마다 전송되므로 크기 비용을 함께 따진다(SLH-DSA-128s 7,856바이트, ML-DSA-87 4,627바이트).
- **중간 CA와 서버.** 핸드셰이크마다 전송되고 CertificateVerify에도 쓰이므로 ML-DSA-44처럼 작은 파라미터를 쓴다. 예를 들어 루트 ML-DSA-87, 중간 CA와 서버 ML-DSA-44이면 인증 데이터는 $2 \times 1{,}312 + 4{,}627 + 2 \times 2{,}420 = 12{,}091$바이트이고, 예측 수신량은 $11{,}873 + (4{,}627 - 2{,}420) = 14{,}080$바이트로 윈도 안에 든다. 루트를 SLH-DSA-128s로 하면 연습 13.5처럼 17,309바이트로 윈도를 넘는다. 어느 쪽을 고를지는 '루트의 보수성'과 '왕복 하나'의 교환으로 설명한다. mTLS에서는 클라이언트도 인증서 체인과 CertificateVerify를 보내므로 같은 계산을 클라이언트 방향에도 적용한다.
- **배치.** OpenSSL 3.0 장비 때문에 2029년까지는 이중 인증서(정의 13.3)로 ECDSA 체인을 함께 둔다. 이는 OR 구조이므로 구형 장비와의 연결은 고전 서명에 의존한다는 위험을 인벤토리에 기록하고, 그 장비들을 별도 구역에 두는 등의 보완책을 둔다.
- **구형 장비가 사라진 뒤.** ECDSA 체인을 서버에서 지우는 것만으로는 부족하다. 모든 클라이언트의 신뢰 저장소에서 고전 루트를 지워야 하고(정리 13.1 뒤의 설명: 고전 루트가 남아 있으면 그 루트로 경로를 위조할 수 있다), 남은 ECDSA 인증서는 폐지하여 CRL·OCSP에 반영한다. OCSP를 쓴다면 연습 13.3처럼 응답의 크기도 예산에 넣는다.
- **평가 기준.** 루트(긴 수명, 보수성)와 말단(전송 크기)의 요구를 구분하였는가, 크기 판단을 계산으로 뒷받침하였는가, 이중 인증서의 OR 한계와 고전 루트의 제거를 언급하였는가.

---

# 심화 문제

> **문제 1.** 루트 CA는 ML-DSA-87, 중간 CA는 ML-DSA-65, 서버는 ML-DSA-44인 체인을 생각하자. 성질 13.2의 방법으로 핸드셰이크 인증 데이터의 크기를 구하고, ECDSA 실측값(2,333바이트)을 기준으로 클라이언트의 수신량을 예측하라. 이 체인은 초기 혼잡 윈도(14,600바이트) 안에 들어가는가?
{: .prompt-tip }

**풀이 방향:** 전송되는 공개키는 중간 CA의 ML-DSA-65(1,952바이트)와 서버의 ML-DSA-44(1,312바이트)이고, 서명은 루트→중간의 ML-DSA-87(4,627바이트), 중간→서버의 ML-DSA-65(3,309바이트), CertificateVerify의 ML-DSA-44(2,420바이트)이다. 합은 $1{,}952 + 1{,}312 + 4{,}627 + 3{,}309 + 2{,}420 = 13{,}620$바이트이다. 예측 수신량은 $2{,}333 + (13{,}620 - 346) = 15{,}607$바이트로 윈도를 넘으므로 왕복이 1번 더 든다. 루트를 강하게 할수록 중간 CA 인증서에 들어가는 루트의 서명이 커진다는 점에 주목한다.

> **문제 2.** 정리 13.3의 증명에서 '두 구성 요소의 개인키가 복합 방식 밖에서는 쓰이지 않는다'는 가정이 없다면 증명의 어느 단계가 성립하지 않는지 설명하라.
{: .prompt-tip }

**풀이 방향:** (나)에서 $\mathcal{B}$는 $\mathcal{A}$가 볼 수 있는 모든 $\Sigma_1$ 서명을 자신의 오라클로 만들어 주어야 한다. 같은 개인키가 다른 곳에서 단독 서명에도 쓰인다면, $\mathcal{A}$는 그 경로로 $f(M^{\ast})$와 같은 모양의 메시지에 대한 $\Sigma_1$ 서명을 얻을 수 있다. 그러면 (다)에서 $\sigma_1^{\ast}$가 '질의하지 않은 메시지의 서명'이라는 결론이 성립하지 않는다. 도메인 분리 문자열은 단독 서명의 메시지가 $f(M)$의 모양이 되기 어렵게 하여 이 위험을 줄인다.

---

# 핵심 용어

| 용어 | 영문 | 뜻 |
|---|---|---|
| 공개키 인증서 | public key certificate | 주체의 이름과 공개키에 인증 기관이 서명한 문서(정의 13.1) |
| 인증 기관 | certification authority, CA | 인증서를 발급하고 서명하는 주체 |
| tbsCertificate | to-be-signed certificate | 인증서에서 발급자의 서명 대상이 되는 부분 |
| 객체 식별자 | object identifier, OID | 알고리즘 등을 가리키는 점으로 구분된 숫자열 |
| 신뢰 앵커 | trust anchor | 검증자가 다른 근거 없이 신뢰하기로 하고 미리 보관하는 공개키(정의 13.2) |
| 루트 저장소 | root store | 운영체제나 브라우저가 보관하는 신뢰 앵커의 목록 |
| 인증 경로 | certification path | 신뢰 앵커에서 최종 개체까지 서명으로 이어진 인증서의 열(정의 13.2, 정리 13.1) |
| 중간 CA | intermediate CA | 루트가 서명하고 서버 인증서를 발급하는 CA |
| 최종 개체 | end entity | 인증 경로의 마지막 인증서의 주체(예: 웹 서버) |
| 인증서 서명 요청 | certificate signing request, CSR | 주체가 자기 공개키와 이름을 담아 CA에 발급을 요청하는 문서 |
| basicConstraints | basic constraints | 인증서가 CA 인증서인지(CA:TRUE)와 경로 길이 제한을 나타내는 확장 |
| CertificateVerify | CertificateVerify | 서버가 개인키로 핸드셰이크 전사본에 서명하여 보내는 TLS 1.3 메시지 |
| signature_algorithms | signature_algorithms | 클라이언트가 검증할 수 있는 서명 방식을 알리는 TLS 확장 |
| 이중 인증서 | dual certificates | 양자내성 인증서와 고전 인증서를 함께 두고 클라이언트별로 고르는 방식(정의 13.3) |
| 복합 서명 | composite signature | 두 서명 방식을 묶어 둘 다 검증하는 방식(정의 13.4, 정리 13.3) |
| 도메인 분리 | domain separation | 용도마다 다른 고정 문자열을 붙여 서명이 다른 용도로 쓰이지 못하게 하는 기법 |
| 머클 트리 인증서 | Merkle Tree Certificates, MTC | 트리 헤드에만 서명하고 인증서로 포함 증명을 쓰는 방식(정의 13.5) |
| 트리 헤드 | tree head | 머클 트리의 루트 해시로, MTC에서 CA가 서명하는 대상 |
| 포함 증명 | inclusion proof | 어떤 항목이 머클 트리에 들어 있음을 보이는 형제 노드 해시의 열 |
| 인증서 투명성 / SCT | Certificate Transparency / signed certificate timestamp | 발급된 인증서를 공개 로그에 기록하는 체계 / 로그가 기록을 약속하며 서명한 타임스탬프 |
| CRL / OCSP | certificate revocation list / Online Certificate Status Protocol | 폐지된 인증서 목록 / 인증서 하나의 상태를 묻는 프로토콜(정의 13.7) |
| 사설 PKI / 공개 PKI | private PKI / public PKI | 자체 루트를 쓰는 PKI / 브라우저·운영체제의 공인 루트를 쓰는 PKI(정의 13.6) |

# 참고문헌

1. D. Cooper 외, *RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile*, IETF, 2008.
2. J. Massimo, P. Kampanakis, S. Turner, B. E. Westerbaan, *RFC 9881: Internet X.509 Public Key Infrastructure -- Algorithm Identifiers for the Module-Lattice-Based Digital Signature Algorithm (ML-DSA)*, IETF, 2025.
3. K. Bashiri, S. Fluhrer, S. Gazdag, D. Van Geest, S. Kousidis, *RFC 9909: Internet X.509 Public Key Infrastructure -- Algorithm Identifiers for the Stateless Hash-Based Digital Signature Algorithm (SLH-DSA)*, IETF, 2025.
4. M. Ounsworth, J. Gray, M. Pala, J. Klaußner, S. Fluhrer, *RFC 10073: Composite Module-Lattice-Based Digital Signature Algorithm (ML-DSA) for Use in X.509 Public Key Infrastructure*, IETF, 2026.
5. E. Rescorla, *RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3*, IETF, 2018.
6. NIST, *FIPS 204: Module-Lattice-Based Digital Signature Standard*, 2024.
7. NIST, *FIPS 205: Stateless Hash-Based Digital Signature Standard*, 2024.
8. NIST, *IR 8547: Transition to Post-Quantum Cryptography Standards*, 2026.
9. Chrome Secure Web Networking Team, "Cultivating a robust and efficient quantum-safe HTTPS," *Google Security Blog*, 2026-02-27.
10. NSA, *Commercial National Security Algorithm Suite 2.0 (CNSA 2.0)*, 2022.
11. 국가정보원·국가보안기술연구소, 「암호 안전성 기준」·「PQC 전환 가이드북」(초안), 2026.
12. nginx, *Module ngx_http_ssl_module* (`ssl_certificate` 지시어) 문서.
13. OpenSSL, *OpenSSL 3.5 Manual* (`openssl-req`, `openssl-x509`, `openssl-s_client`).
14. IETF PLANTS WG, *draft-ietf-plants-merkle-tree-certs-09: Merkle Tree Certificates*, Internet-Draft, 2026.
15. The White House, *Executive Order 14412*, 2026-06-22.
16. J. Chu, N. Dukkipati, Y. Cheng, M. Mathis, *RFC 6928: Increasing TCP's Initial Window*, IETF, 2013.
17. S. Santesson 외, *RFC 6960: X.509 Internet Public Key Infrastructure Online Certificate Status Protocol - OCSP*, IETF, 2013.
