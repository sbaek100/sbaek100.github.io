---
title: "[양자내성암호의 기초] 12. 하이브리드 키 설정과 TLS 1.3 — 결합의 원리와 설정 검증"
date: 2026-12-26 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - 하이브리드 키 설정
  - TLS 1.3
  - X25519MLKEM768
  - nginx
  - OpenSSH
  - Wireshark
math: true
mermaid: false
---

> 11편의 실측은 키 설정이 서명보다 바꾸기 쉽고, 또 더 급하다는 결론에 이르렀다. 실제로 오늘날 웹과 SSH의 키 설정은 이미 상당 부분 양자내성 방식으로 바뀌었는데, 그 방식은 PQC 단독이 아니라 고전 암호와 PQC를 함께 쓰는 **하이브리드**(hybrid)이다. 이 편에서는 하이브리드가 왜 필요하고 두 비밀을 어떻게 결합하는지를 이론으로 정리한 뒤, Ubuntu 26.04에 하이브리드 TLS 1.3 웹 서버를 직접 구축한다. 이어서 설정 한 줄로 양자내성 보호가 **아무 경고 없이** 사라지는 현상을 재현하고, 패킷과 SSH에서 하이브리드가 실제로 쓰이는지 검증한다.
{: .prompt-info }

## 학습 목표

이 편을 마치면 다음을 할 수 있다.

1. 하이브리드 키 설정이 필요한 이유를 고전 암호와 PQC 각각의 불확실성으로 설명하고, Hybrid-AND와 Hybrid-OR를 구별할 수 있다.
2. 연결 결합기가 두 공유 비밀 중 하나만 안전해도 안전한 키를 만든다는 성질을 증명의 흐름에 따라 설명할 수 있다.
3. RFC 10024가 정한 TLS 1.3 하이브리드 그룹의 구성과 `key_share` 크기를 계산하고, 그룹 협상과 다운그레이드 방어의 원리를 설명할 수 있다.
4. nginx로 하이브리드 TLS 1.3 서버를 구축하고, 설정·연결·패킷의 세 수준에서 하이브리드 사용 여부를 검증할 수 있다.
5. SSH의 하이브리드 키 설정(`mlkem768x25519-sha256`, `sntrup761x25519-sha512`)을 구별하고, 고전 전용 설정의 위험을 재현할 수 있다.

---

## 0. 실습 환경

**표 12-1.** 실습 환경

| 장비 | 주소 | 이 편에서 하는 일 |
|---|---|---|
| Ubuntu 26.04 LTS | `192.168.0.31` | nginx 하이브리드 TLS 서버, OpenSSH 10.2 서버 |
| Ubuntu 24.04 LTS | `192.168.0.30` | 레거시 클라이언트(OpenSSL 3.0), OpenSSH 9.6 서버·클라이언트 |
| Kali Linux | `192.168.0.10` | 최신 클라이언트(OpenSSL 3.6, OpenSSH 10.3), 패킷 캡처·분석 |

장비 배치는 00편에서 구성한 그대로이다(그림 12-1). 26.04와 Kali에 실습 폴더를 만든다. Ubuntu 24.04의 폴더는 3.3절에서 만든다.

```bash
# === Ubuntu 26.04 ===
mkdir -p ~/pqc/12 && cd ~/pqc/12
```

```bash
# === Kali ===
mkdir -p ~/pqc/12 && cd ~/pqc/12
```

> **스크립트 블록의 사용법.** 둘째 줄이 `# 이름.sh : 설명`인 bash 코드 블록은 파일로 저장하여 실행하는 스크립트이다. 해당 장비에서 `nano 이름.sh`로 편집기를 열고 블록 전체를 붙여 넣은 뒤 `Ctrl+O`, `Enter`, `Ctrl+X`로 저장하고 `bash 이름.sh`로 실행한다. 새 터미널을 열었다면 먼저 `cd ~/pqc/12`로 실습 폴더로 이동한다.
{: .prompt-info }

![12편 실습 구성. Kali(192.168.0.10, OpenSSL 3.6과 OpenSSH 10.3, s_client·ssh·tshark), Ubuntu 24.04(192.168.0.30, OpenSSL 3.0과 OpenSSH 9.6, 구형 클라이언트와 sshd), Ubuntu 26.04(192.168.0.31, OpenSSL 3.5와 OpenSSH 10.2, nginx 443번 포트와 sshd 22번 포트)가 같은 네트워크 192.168.0.0/24에 연결되어 있다.](/assets/img/posts/2026-12-26-pqc-12-topology.svg){: width="860" height="300" }
_그림 12-1. 12편 실습 구성_

---

# 1. 하이브리드의 원리

## 1.1 [이론] 왜 하이브리드인가

키 설정을 바꿀 때 우리는 두 가지 불확실성 사이에 놓인다.

- **고전 암호의 불확실성**: X25519 같은 타원곡선 키 설정은 수십 년간 검증되었지만, 암호학적으로 의미 있는 양자컴퓨터(CRQC)가 등장하면 쇼어 알고리즘으로 깨진다(02편). 언제 등장할지는 알 수 없다.
- **PQC의 불확실성**: ML-KEM은 표준으로 확정되었지만 역사가 짧다. 4라운드 후보였던 SIKE가 2022년에 고전 컴퓨터로 깨진 것처럼(04편 3.1절), 새 수학 문제에 대한 공격이 나중에 발견될 수 있다. 구현 결함의 위험도 있다(11편 5절).

어느 쪽이 먼저 무너질지 모르므로, 두 방식을 함께 수행하여 **둘 중 하나만 안전해도** 안전한 키를 얻는 것이 합리적이다.

> **정의 12.1 (하이브리드 키 설정)** **하이브리드 키 설정**(hybrid key establishment)은 둘 이상의 키 설정 방식을 함께 수행하고, 각 방식이 만든 공유 비밀을 결합하여 하나의 세션 키를 얻는 방식이다. 구성 요소가 양자내성 방식과 고전(traditional) 방식이면 **PQ/T 하이브리드**, 모두 양자내성 방식이면 **PQ/PQ 하이브리드**라 한다.

정의 12.1은 00편의 정의 00.4를 PQ/PQ 하이브리드까지 넓힌 것이다. 그림 12-2는 미래에 일어날 수 있는 네 경우를 정리한 것이다. 고전 단독은 CRQC가 등장하면(②), PQC 단독은 새 공격이 발견되면(③) 무너지지만, 하이브리드는 두 경우 모두 안전하고 둘 다 깨지는 경우(④)에만 무너진다. 그 대가는 11편에서 잰 크기 증가와 약간의 계산이다.

![왜 하이브리드인가. 네 가지 미래에 대해 고전 단독(X25519), PQC 단독(ML-KEM-768), 하이브리드(X25519MLKEM768)의 안전 여부를 비교한다. ① 둘 다 안전한 오늘은 셋 다 안전하다. ② CRQC가 등장하면 고전 단독만 깨진다. ③ PQC에 새 공격이 발견되면(예: SIKE 2022, 구현 결함) PQC 단독만 깨진다. ④ 둘 다 깨지면 셋 다 깨진다. 하이브리드는 ②와 ③에서도 안전하다.](/assets/img/posts/2026-12-26-pqc-12-why.svg){: width="860" height="340" }
_그림 12-2. 네 가지 미래에서 세 가지 선택의 안전성_

한국의 「암호 안전성 기준」 초안(국가정보원·국가보안기술연구소, 2026년 11월)은 2035년까지는 PQ/T 하이브리드를 권장하고, 고전 공개키 암호의 단독 사용이 금지되는 2036년부터는 PQ/PQ 하이브리드를 권장하며 PQ/T는 한시적으로만 허용하는 일정을 제시한다. 정책 일정은 16편에서 자세히 다룬다.

## 1.2 [이론] Hybrid-AND와 Hybrid-OR

'두 방식을 함께 쓴다'는 말은 두 가지로 해석될 수 있으며, 안전성이 전혀 다르다.

> **정의 12.2 (Hybrid-AND)** **Hybrid-AND**는 구성 요소인 키 설정 방식을 **모두** 수행하고, 그 결과로 얻은 공유 비밀을 모두 결합기(정의 12.4)에 넣어 세션 키를 만드는 방식이다.

> **정의 12.3 (Hybrid-OR)** **Hybrid-OR**는 여러 키 설정 방식을 지원하되, 협상을 거쳐 그중 **하나만** 골라 세션 키를 만드는 방식이다.

Hybrid-OR에서 한 연결의 안전성은 실제로 선택된 방식의 안전성과 같다. 공격자나 잘못된 설정이 약한 쪽을 고르게 만들 수 있다면 Hybrid-OR는 사실상 약한 쪽 단독 사용과 다르지 않다. 그래서 한국의 「암호 안전성 기준」·「PQC 전환 가이드북」 초안은 Hybrid-AND만을 하이브리드로 인정하고, Hybrid-OR는 단독 사용으로 간주한다. TLS 1.3의 `X25519MLKEM768`과 SSH의 `mlkem768x25519-sha256`은 모두 Hybrid-AND이다(그림 12-3).

주의할 점은, TLS 클라이언트가 `X25519MLKEM768`과 `X25519`를 **함께 제안**하는 것 자체는 그룹 협상, 즉 OR의 구조라는 것이다. 협상 결과가 `X25519MLKEM768`이면 그 연결은 Hybrid-AND로 보호되지만, `X25519`로 끝나면 고전 단독이다. 4절에서 재현하는 설정 실수는 바로 이 지점에서 생긴다.

![Hybrid-AND와 Hybrid-OR. 왼쪽 Hybrid-AND는 X25519와 ML-KEM-768을 모두 수행하여 얻은 32바이트 공유 비밀 두 개를 결합기(KDF)에 넣어 세션 키를 만들며, 둘 중 하나만 안전해도 안전하다. 오른쪽 Hybrid-OR는 협상으로 둘 중 하나만 선택하여 세션 키를 만들며, 안전성은 실제로 선택된 쪽의 안전성과 같다. TLS 1.3의 X25519MLKEM768과 SSH의 mlkem768x25519-sha256은 Hybrid-AND이다.](/assets/img/posts/2026-12-26-pqc-12-and-or.svg){: width="860" height="330" }
_그림 12-3. Hybrid-AND와 Hybrid-OR_

## 1.3 [이론] 결합기와 그 안전성

> **정의 12.4 (결합기)** **결합기**(combiner)는 구성 요소 방식들이 만든 공유 비밀 $s_1, s_2, \ldots$(와 필요하면 공개된 문맥 정보)를 입력받아 하나의 키를 출력하는 함수이다. 가장 널리 쓰이는 형태는 공유 비밀들을 이어 붙인 뒤 키 유도 함수(KDF)에 넣는 **연결 결합기**(concatenation combiner) $K = \mathrm{KDF}(s_1 \parallel s_2 \parallel \mathit{ctx})$이다.

00편 그림 00-3에서 본 결합을 여기서는 TLS 1.3 키 스케줄 안에서 살펴본다. TLS 1.3의 `X25519MLKEM768`은 연결 결합기를 쓴다. ML-KEM-768의 공유 비밀 32바이트 뒤에 X25519의 공유 비밀 32바이트를 이어 붙인 64바이트가, TLS 1.3 키 스케줄(RFC 8446 7.1절)에서 원래 (EC)DHE(매 연결마다 새로 만든 임시 키로 수행하는 (타원곡선) 디피-헬만) 공유 비밀이 들어가던 자리에 그대로 들어간다. 키 스케줄은 이 값을 HKDF-Extract로 추출(extract)하여 핸드셰이크 비밀을 만들고, 다시 핸드셰이크 메시지 전체의 해시(**전사본 해시**, transcript hash)와 함께 트래픽 키를 유도한다(그림 12-4). 미국 NIST SP 800-227(2025)도 SP 800-56C의 KDF로 공유 비밀들을 결합하는 방식을 승인하며, 구성 요소 중 하나만 승인된 방식이어도 결합 결과를 승인된 키로 인정한다.

![X25519MLKEM768의 결합. ML-KEM-768 공유 비밀 32바이트(역캡슐화 결과)와 X25519 공유 비밀 32바이트(ECDH 결과)를 ML-KEM이 앞에 오도록 이어 붙인 64바이트가 (EC)DHE 입력이 된다. 이 값은 HKDF-Extract를 거쳐 핸드셰이크 비밀이 되고(RFC 8446 7.1절), Derive-Secret에서 두 key_share를 포함한 ClientHello·ServerHello 전사본 해시와 함께 트래픽 키로 유도된다.](/assets/img/posts/2026-12-26-pqc-12-combiner.svg){: width="860" height="360" }
_그림 12-4. TLS 1.3 키 스케줄 안의 연결 결합기_

연결 결합기가 '둘 중 하나만 안전해도 안전하다'는 성질은 KDF를 이상적인 무작위 함수, 즉 **랜덤 오라클**(random oracle, 07편 2.1절)로 모델링하면 다음과 같이 증명된다.

> **[참고] 정리 12.1 (연결 결합기의 안전성)** KDF $H$를 출력 길이 $n$비트의 랜덤 오라클로 모델링하고, 두 공유 비밀 $s_1, s_2$의 길이는 고정되어 있다고 하자. 둘 가운데 하나를 $s_i$, 다른 하나를 $s_j$라 할 때, 공격자가 공개 정보(교환된 공개키·암호문 등)를 관찰만 하는 수동 공격자(인증은 정리 12.2에서 다룬다)이고 그 공개 정보와 $s_j$를 모두 알더라도 $s_i$를 한 번에 맞힐 확률이 $\varepsilon$ 이하라고 하자. 그러면 $H$에 최대 $q$번 질의하는 공격자 $\mathcal{A}$가 $K = H(s_1 \parallel s_2)$와 $n$비트 균등 난수 $R$을 구별하는 **우위**(advantage) $\lvert \Pr[\mathcal{A}(K)=1] - \Pr[\mathcal{A}(R)=1] \rvert$는 $q\varepsilon$ 이하이다.
>
> **증명.** 두 세계를 비교한다. 실제 세계에서 공격자는 $K = H(s_1 \parallel s_2)$를 받고, 이상 세계에서는 $H$와 무관한 균등 난수 $R$을 받는다. $x^{\ast} = s_1 \parallel s_2$라 하고, 공격자가 $H$에 $x^{\ast}$를 질의하는 사건을 $E$라 하자.
>
> (가) 랜덤 오라클에서 질의되지 않은 입력의 출력값은 다른 모든 출력값과 독립인 균등 난수이다. 따라서 $E$가 일어나기 전까지 실제 세계의 $K = H(x^{\ast})$는 이상 세계의 $R$과 같은 분포를 가지며, 두 세계는 $E$가 일어나기 전까지 똑같이 진행된다. 그러므로 우위는 $\Pr[E]$ 이하이고, $\Pr[E]$는 두 세계에서 같으므로 이상 세계에서 계산해도 된다.
>
> (나) 이상 세계에서 공격자가 받는 $R$과 $H$의 응답은 모두 $s_i$와 독립이다. 따라서 $k$번째 질의 $x_k$는 공개 정보와 $s_j$만으로 만든 값이다. 길이가 고정되어 있으므로 $x_k = x^{\ast}$이면 $x_k$의 정해진 위치의 부분 문자열이 $s_i$와 같아야 한다. 그 부분 문자열을 $s_i$의 추측으로 내놓으면 되므로 $\Pr[x_k = x^{\ast}] \le \varepsilon$이다.
>
> (다) **합집합 한계**(union bound, 여러 사건 가운데 하나라도 일어날 확률은 각 확률의 합 이하이다)에 의해 $\Pr[E] \le \sum_{k=1}^{q} \Pr[x_k = x^{\ast}] \le q\varepsilon$이다. $\blacksquare$
>
> 여기서 $\varepsilon$은 공격자와 비슷한 계산 시간을 쓰는 추측 알고리즘의 성공 확률로 읽는다. 예를 들어 CRQC가 X25519를 깨서 $s_2$가 완전히 알려지더라도, ML-KEM-768의 공유 비밀 $s_1$을 맞힐 확률이 $2^{-128}$ 이하라면 $q = 2^{64}$번 질의한 공격자의 우위는 $2^{64} \cdot 2^{-128} = 2^{-64}$ 이하로 무시할 만하다. 길이 고정 조건이 필요한 이유는, 길이가 변하면 서로 다른 $(s_1, s_2)$ 쌍이 같은 연결 문자열을 만들 수 있기 때문이다. 실제 HKDF는 랜덤 오라클이 아니므로, 표준 모형에서는 HMAC이 키 자리와 메시지 자리 중 어느 쪽 입력이 비밀이어도 **의사 난수 함수**(PRF, 키를 모르면 무작위 함수와 구별되지 않는 함수)로 동작한다는 가정(dual-PRF)을 쓴다. TLS 하이브리드 설계 문서는 공유 비밀의 길이가 고정된 경우 이 연결 방식이 Bindel 외(2019)의 dual-PRF 결합기에 해당한다고 설명한다. 또한 공유 비밀을 단순히 XOR하는 결합은 능동 공격(선택 암호문 공격)에 대한 안전성을 일반적으로 보존하지 못하므로, 암호문이나 전사본을 키 유도에 함께 넣어야 한다(Giacon 외, 2018). TLS 1.3은 두 key_share(캡슐화 키와 암호문)를 포함한 전사본 해시를 트래픽 키 유도에 넣고, key_share는 연결마다 새로 만드는 임시 값이므로 이 조건을 만족한다.
{: .prompt-info }

---

# 2. TLS 1.3의 하이브리드 그룹

## 2.1 [이론] RFC 10024의 세 그룹

TLS 1.3은 키 설정 방식을 **그룹**(named group)이라는 이름과 2바이트 번호로 지정한다(00편 1.1절). 2026년 8월에 발행된 RFC 10024는 ECDHE와 ML-KEM을 결합한 하이브리드 그룹 세 가지를 정하였다(표 12-2).

**표 12-2.** RFC 10024의 하이브리드 그룹과 `key_share` 크기(바이트)

| 그룹 | 번호 | 구성 | 클라이언트 key_share | 서버 key_share | 공유 비밀 |
|---|---|---|---|---|---|
| X25519MLKEM768 (권장) | `0x11EC` (4588) | ML-KEM-768 + X25519 | 1,184 + 32 = 1,216 | 1,088 + 32 = 1,120 | 32 + 32 = 64 |
| SecP256r1MLKEM768 | `0x11EB` (4587) | P-256 + ML-KEM-768 | 65 + 1,184 = 1,249 | 65 + 1,088 = 1,153 | 32 + 32 = 64 |
| SecP384r1MLKEM1024 | `0x11ED` (4589) | P-384 + ML-KEM-1024 | 97 + 1,568 = 1,665 | 97 + 1,568 = 1,665 | 48 + 32 = 80 |

클라이언트의 `key_share`에는 ML-KEM의 캡슐화 키와 ECDH 공개키가, 서버의 `key_share`에는 ML-KEM 암호문과 ECDH 공개키가 이어 붙어 있다. P-256과 P-384의 공개키는 압축하지 않은 점 형식(앞 1바이트 + 좌표 2개)이므로 각각 $1 + 2 \times 32 = 65$, $1 + 2 \times 48 = 97$바이트이다. 구성 요소의 순서는 그룹마다 RFC가 정하며, `X25519MLKEM768`은 ML-KEM 부분이 앞에 온다. 이는 FIPS 승인 방식의 비밀을 앞에 두는 SP 800-56C의 결합 형식에 맞추기 위한 것으로 설명된다. 이 순서는 5.2절에서 패킷을 분석하여 직접 확인한다(그림 12-5).

표준이 확정되기 전에는 Kyber 초안을 쓴 `X25519Kyber768Draft00`(번호 `0x6399`)이 쓰였다(04편 5.2절). Chrome 124(2024년 4월)가 처음 기본값으로 켠 것이 이 그룹이며, ML-KEM이 확정된 뒤 Chrome 131(2024년 11월)부터 `X25519MLKEM768`로 바뀌었다. 이전 그룹은 지금은 폐기되었다.

![key_share의 바이트 구성. ClientHello의 key_share 1,216바이트는 ML-KEM-768 캡슐화 키 1,184바이트 뒤에 X25519 공개키 32바이트가 붙은 것이고, ServerHello의 key_share 1,120바이트는 ML-KEM-768 암호문 1,088바이트 뒤에 X25519 32바이트가 붙은 것이다. X25519 단독은 32바이트이므로 하이브리드는 각각 약 38배와 35배이다. 순서는 tshark 실측으로 확인하였다.](/assets/img/posts/2026-12-26-pqc-12-layout.svg){: width="860" height="300" }
_그림 12-5. X25519MLKEM768 key_share의 바이트 구성_

## 2.2 [이론] 그룹 협상과 HelloRetryRequest

TLS 1.3에서 그룹은 다음 두 확장(extension)으로 협상된다.

> **정의 12.5 (supported_groups와 key_share)** ClientHello의 **supported_groups** 확장은 클라이언트가 지원하는 그룹을 선호 순서대로 나열한 목록이다. **key_share** 확장은 그 가운데 일부 그룹에 대해 클라이언트가 미리 만든 키 설정 값(공개키 또는 캡슐화 키)을 담는다. 서버는 자신의 설정에 따라 공통으로 지원하는 그룹 하나를 골라 ServerHello의 key_share에 응답 값을 담는다.

서버가 고른 그룹의 key_share를 클라이언트가 보내지 않았다면, 서버는 **HelloRetryRequest**를 보내 그 그룹으로 다시 시작하도록 요구한다(RFC 8446 4.1.4절). 이때 왕복이 한 번 늘어난다. 이를 피하기 위해 OpenSSL 3.5 이후의 기본 설정은 `X25519MLKEM768`과 `X25519`의 key_share를 **둘 다** 미리 보낸다(3.5와 3.6에서 실측으로 확인). 하이브리드를 모르는 서버도 X25519로 곧바로 응답할 수 있게 하기 위해서이다(그림 12-6). 5.1절의 패킷 분석에서 이 두 key_share를 직접 볼 수 있다.

![그룹 협상. 클라이언트는 ClientHello의 supported_groups에 X25519MLKEM768, X25519 등을 나열하고, key_share에 X25519MLKEM768과 X25519 두 개를 미리 보낸다. 서버는 자신의 설정 목록에서 공통으로 지원하는 그룹을 골라 ServerHello의 key_share로 응답한다. 클라이언트가 서버가 고른 그룹의 key_share를 보내지 않았다면 서버는 HelloRetryRequest를 보내고 클라이언트는 그 그룹으로 ClientHello를 다시 보내므로 왕복이 1번 더 든다.](/assets/img/posts/2026-12-26-pqc-12-negotiation.svg){: width="860" height="380" }
_그림 12-6. 그룹 협상과 HelloRetryRequest_

## 2.3 [이론] 다운그레이드 공격과 전사본 서명

> **정의 12.6 (다운그레이드 공격)** **다운그레이드 공격**(downgrade attack)은 공격자가 협상 메시지에 개입하여, 양쪽이 모두 지원하는 방식보다 약한 방식으로 연결이 성립하게 만드는 공격이다.

하이브리드에 대한 다운그레이드 공격은 예를 들어 중간자가 ClientHello의 supported_groups와 key_share에서 `X25519MLKEM768`을 지워 서버가 `X25519`를 고르게 만드는 것이다. TLS 1.3은 서버가 핸드셰이크 전사본에 서명하게 하여 이를 막는다. 서버는 CertificateVerify 메시지에 '지금까지 주고받은 모든 메시지의 해시'에 대한 서명을 담고(RFC 8446 4.4.3절), 클라이언트는 **자기가 보낸** ClientHello로 해시를 계산하여 그 서명을 검증한다(그림 12-7).

> **[참고] 정리 12.2 (전사본 서명에 의한 그룹 다운그레이드 방지)** 서버의 서명 방식이 **EUF-CMA** 안전하고(공격자가 원하는 메시지들의 서명을 받아 본 뒤에도, 서명받지 않은 새 메시지의 유효한 서명을 만들 수 없다), 전사본 해시 함수 $H$가 충돌 저항성을 가지며, 클라이언트가 인증서 검증으로 서버의 올바른 공개키 $pk$를 얻었고, 서버의 개인키 $sk$가 노출되지 않았다고 하자. 클라이언트가 CertificateVerify 검증을 통과했다면, 무시할 만한 확률(현실적으로 일어나지 않는다고 보아도 되는 아주 작은 확률)을 제외하고 클라이언트가 본 전사본은 서버가 어떤 세션에서 실제로 서명한 전사본과 같다. 따라서 클라이언트가 받은 ServerHello(선택된 그룹 포함)는 서버가 클라이언트의 ClientHello를 변조 없이 받고 자신의 설정에 따라 보낸 것이다.
>
> **증명.** 클라이언트가 보낸 ClientHello를 $\mathit{CH}$, 클라이언트가 본 전사본(ClientHello부터 Certificate까지)을 $T_C$라 하자. 서버는 세션마다 자신이 본 전사본 $T$에 대해 $\sigma = \mathrm{Sign}(sk, H(T))$를 보내고, 클라이언트는 $\mathrm{Verify}(pk, H(T_C), \sigma)$가 참일 때만 계속 진행한다. 서버가 모든 세션에서 서명한 전사본의 집합을 $\mathcal{T}$라 하고, $T_C \notin \mathcal{T}$인데 검증에 성공했다고 하자.
>
> (가) 어떤 $T \in \mathcal{T}$에 대해 $H(T) = H(T_C)$인 경우: $T \ne T_C$이므로 해시 충돌을 찾은 것이다. 충돌 저항성에 의해 이 확률은 무시할 만하다.
>
> (나) 그렇지 않은 경우: $\sigma$는 서버가 한 번도 서명하지 않은 메시지 $H(T_C)$에 대한 유효한 서명이다. 공격자가 원하는 ClientHello를 서버에 보내 여러 전사본에 서명을 받아 볼 수 있다는 점은 선택 메시지 공격에 해당하므로, EUF-CMA에 의해 이 확률은 무시할 만하다.
>
> 따라서 $T_C \in \mathcal{T}$이다. $T_C$는 $\mathit{CH}$로 시작하므로 그 세션에서 서버가 받은 ClientHello는 $\mathit{CH}$이고, $T_C$ 안의 ServerHello는 서버가 $\mathit{CH}$를 보고 직접 만든 것이다. $\blacksquare$
>
> 공격자가 $\mathit{CH}$를 다른 세션에서 서버에 그대로 전달할 수는 있지만, 그 세션에서 서버는 진짜 제안 목록을 보고 그룹을 고르므로 다운그레이드가 일어나지 않는다. 또한 실제 TLS 1.3의 서명 대상은 고정 문자열(공백 64바이트와 문맥 문자열)과 전사본 해시를 이은 값이며, 여기서는 이를 $H(T)$로 줄여 썼다.
>
> 이 정리에는 네 가지 한계가 있다. 첫째, 서명 방식 자체가 실시간으로 깨지면(예: 핸드셰이크 도중 CRQC로 ECDSA 서명을 위조) 방어가 무너진다. 이것이 인증서도 결국 양자내성 서명으로 바꾸어야 하는 이유이며 13편의 주제이다. 둘째, 이 정리는 **공격자**의 개입만 막는다. 서버 설정이 처음부터 하이브리드 그룹을 빼고 있다면 공격자 없이도 고전 단독으로 연결된다(4절). 셋째, '지금 수집하고 나중에 해독하는'(HNDL, harvest now, decrypt later, 02편 정의 02.6) 공격자는 개입하지 않고 기록만 하므로, 이 공격자에 대해서는 실제로 협상된 그룹이 무엇인지가 전부이다. 넷째, 세션 재개(PSK) 핸드셰이크에는 CertificateVerify가 없으며 Finished 메시지의 MAC이 같은 역할을 한다. 한편 TLS 1.2 이하로의 **버전** 다운그레이드는 ServerHello.random의 마지막 8바이트에 정해진 값을 넣는 별도의 장치로 막는다(RFC 8446 4.1.3절).
{: .prompt-info }

![다운그레이드 시도와 전사본 서명. 클라이언트가 X25519MLKEM768과 X25519를 담은 ClientHello(CH)를 보내면 중간의 공격자가 X25519만 남긴 CH′으로 바꾸어 서버에 전달한다. 서버는 X25519를 고르고 CH′을 포함한 전사본의 해시에 서명하여 CertificateVerify로 보낸다. 클라이언트는 자기가 보낸 CH로 해시를 계산하므로 두 해시가 달라 서명 검증이 실패하고 연결을 중단한다. 공격자가 통과하려면 서버 서명을 위조해야 한다.](/assets/img/posts/2026-12-26-pqc-12-downgrade.svg){: width="860" height="360" }
_그림 12-7. 다운그레이드 시도와 전사본 서명_

---

# 3. 하이브리드 TLS 서버 구축

## 3.1 [체험] nginx 서버 구축 (Ubuntu 26.04)

Ubuntu 26.04의 nginx는 OpenSSL 3.5를 쓰므로 하이브리드 그룹을 지원한다. 아래 스크립트는 nginx를 설치하고, 시험용 자체 서명 인증서(ECDSA P-256)를 만든 뒤, TLS 1.3 전용 가상 호스트를 설정한다. 인증서를 양자내성 서명으로 바꾸는 일은 13편에서 다룬다.

```bash
# === Ubuntu 26.04 ===
# setup_nginx.sh : TLS 1.3 web server that offers hybrid key exchange
sudo apt update > /dev/null
sudo apt install -y nginx > /dev/null
sudo mkdir -p /etc/nginx/pqc && cd /etc/nginx/pqc
sudo openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc -days 365 \
  -keyout key.pem -out cert.pem -subj "/CN=pqc.lab" 2>/dev/null
sudo tee /etc/nginx/sites-available/pqc > /dev/null <<'CONF'
server {
    listen 443 ssl;
    server_name pqc.lab;
    ssl_certificate     /etc/nginx/pqc/cert.pem;
    ssl_certificate_key /etc/nginx/pqc/key.pem;
    ssl_protocols       TLSv1.3;
    ssl_ecdh_curve      X25519MLKEM768:X25519;
    root /var/www/html;
}
CONF
sudo ln -sf /etc/nginx/sites-available/pqc /etc/nginx/sites-enabled/pqc
sudo nginx -t
sudo systemctl reload nginx
```

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/12
nano setup_nginx.sh      # paste the script above
bash setup_nginx.sh
```

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

설정의 핵심은 두 줄이다.

- `ssl_protocols TLSv1.3;`: TLS 1.3만 허용한다. 하이브리드 그룹은 TLS 1.3에만 정의되어 있다.
- `ssl_ecdh_curve X25519MLKEM768:X25519;`: 서버가 받아들일 키 설정 그룹과 그 선호 순서를 정한다. 지시어 이름에는 '곡선(curve)'이 남아 있지만, OpenSSL 3에서는 그룹 목록 전체를 지정하는 데 쓰인다. 첫 번째가 하이브리드이고, 하이브리드를 모르는 클라이언트를 위해 `X25519`를 두 번째로 둔다.

## 3.2 [체험] 최신 클라이언트로 접속 (Kali)

Kali의 OpenSSL 3.6으로 세 번 접속한다. 기본 설정으로 한 번, 하이브리드만 제안하여 한 번, 고전 X25519만 제안하여 한 번이다.

```bash
# === Kali ===
# kali_tls.sh : connect three times with different group offers
S=192.168.0.31
echo "== client offers: default"
echo | openssl s_client -connect $S:443 2>/dev/null \
  | grep -E "Negotiated TLS1.3 group|Temp Key|handshake has read"
for g in X25519MLKEM768 X25519; do
  echo "== client offers: $g"
  echo | openssl s_client -connect $S:443 -groups $g 2>/dev/null \
    | grep -E "Negotiated TLS1.3 group|Temp Key|handshake has read"
done
```

```bash
# === Kali ===
cd ~/pqc/12
nano kali_tls.sh         # paste the script above
bash kali_tls.sh
```

```text
== client offers: default
Negotiated TLS1.3 group: X25519MLKEM768
SSL handshake has read 1840 bytes and written 1738 bytes
== client offers: X25519MLKEM768
Negotiated TLS1.3 group: X25519MLKEM768
SSL handshake has read 1840 bytes and written 1682 bytes
== client offers: X25519
Peer Temp Key: X25519, 253 bits
SSL handshake has read 761 bytes and written 504 bytes
```

OpenSSL은 하이브리드 그룹이 협상되면 `Negotiated TLS1.3 group` 줄을, 고전 그룹이면 `Peer Temp Key` 줄을 출력한다. `read`와 `written`은 핸드셰이크 동안 받은 바이트와 보낸 바이트이며, `read`는 서버의 ECDSA 서명 길이가 DER 부호화 때문에 1~2바이트씩 달라지므로 실행마다 조금 달라질 수 있다. 같은 정보를 OpenSSL 3.0은 `Server Temp Key`, OpenSSL 3.6은 `Peer Temp Key`라는 이름으로 출력한다(3.3절). 결과에서 다음을 알 수 있다.

1. 기본 설정의 클라이언트는 하이브리드로 연결된다. 보낸 양(1,738바이트)이 하이브리드만 제안한 경우(1,682바이트)보다 56바이트 많다. 패킷으로 확인하면 그중 36바이트는 미리 함께 보낸 X25519 key_share 항목(그룹 번호 2 + 길이 2 + 값 32)이고(2.2절), 14바이트는 더 긴 지원 그룹 목록, 6바이트는 고전 타원곡선을 제안할 때만 붙는 `ec_point_formats` 확장이다(하이브리드만 제안한 접속을 5.1절의 방법으로 따로 캡처하여 확인한 값이다).
2. 하이브리드는 고전 X25519보다 보낸 양이 약 1.2 KB, 받은 양이 약 1.1 KB 많다. 보낸 양의 차이 1,234바이트는 하이브리드 key_share 항목 1,220바이트와 더 긴 지원 그룹 목록 14바이트의 합이다(5.1절). 받은 양의 차이 약 1,080바이트는 ML-KEM 암호문 1,088바이트에서, 서버가 자기 첫 선호가 아닌 X25519를 고를 때 EncryptedExtensions에 덧붙이는 supported_groups 확장 10바이트를 뺀 값과 같다.
3. 서버는 X25519만 제안한 클라이언트도 받아들인다. 하이브리드 서버는 구형 클라이언트와의 **하위 호환성**을 유지한다.

## 3.3 [체험] 레거시 클라이언트로 접속 (Ubuntu 24.04)

Ubuntu 24.04의 OpenSSL 3.0은 ML-KEM을 모른다. 이 클라이언트로 같은 서버에 접속한다.

```bash
# === Ubuntu 24.04 ===
# old_tls.sh : a legacy client (OpenSSL 3.0) connects to the hybrid server
S=192.168.0.31
openssl version
echo | openssl s_client -connect $S:443 2>/dev/null | grep -E "Temp Key|handshake has read"
echo | openssl s_client -connect $S:443 -groups X25519MLKEM768 2>&1 | grep -o "group .* cannot be set"
```

```bash
# === Ubuntu 24.04 ===
mkdir -p ~/pqc/12 && cd ~/pqc/12
nano old_tls.sh          # paste the script above
bash old_tls.sh
```

```text
OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024)
Server Temp Key: X25519, 253 bits
SSL handshake has read 763 bytes and written 373 bytes
group 'X25519MLKEM768' cannot be set
```

레거시 클라이언트는 X25519로 문제없이 연결되지만, 하이브리드 그룹을 지정하려 하면 그룹 이름 자체를 모른다는 오류가 난다. 즉 이 연결은 HNDL 공격에 노출된다. **서버만 바꾸어서는 연결이 양자내성이 되지 않으며, 클라이언트도 함께 바뀌어야 한다.** 그림 12-8은 세 경우의 바이트 수를 비교한 것이다.

![핸드셰이크 바이트 실측(openssl s_client의 read와 written). Kali 하이브리드는 보냄 1,738·받음 1,840바이트, Kali X25519만은 보냄 504·받음 761바이트, 24.04(OpenSSL 3.0)는 보냄 373·받음 763바이트이다. 하이브리드는 보낼 때 약 1.2 KB, 받을 때 약 1.1 KB가 늘어난다. X25519만 보내는 두 경우(504 B와 373 B)의 차이는 key_share가 아니라 ClientHello의 암호 스위트 목록과 다른 확장의 크기 차이이다.](/assets/img/posts/2026-12-26-pqc-12-bytes.svg){: width="860" height="330" }
_그림 12-8. 핸드셰이크 바이트 실측_

X25519만 보내는 두 클라이언트(Kali 504바이트, 24.04 373바이트)의 차이 131바이트는 key_share가 아니라 ClientHello의 다른 부분에서 생긴다. 대부분(120바이트)은 Kali의 OpenSSL 기본 설정(`kali_wide_compatibility`)이 구형 서버와의 호환을 위해 암호 스위트를 91개(24.04는 31개) 제안하기 때문이고, 나머지는 지원 버전·서명 알고리즘·인증서 압축 확장의 차이이다. 지원 그룹 목록은 오히려 24.04 쪽이 더 길다.

---

# 4. 설정 실수로 양자내성 보호가 사라지는 문제

## 4.1 [이론] 지원·설정·사용의 세 층위

00편 4.1절(정의 00.5)에서 양자내성암호의 적용을 **지원**(소프트웨어가 알고리즘을 아는가), **설정**(설정 파일이 그것을 쓰도록 되어 있는가), **사용**(실제 연결에서 협상되었는가)의 세 층위로 나누었다. 하이브리드 전환에서 가장 위험한 것은 지원과 설정은 되어 있다고 믿지만 실제 사용 단계에서 고전 방식으로 연결되는 경우이다. 이 강의에서는 이를 다음과 같이 부른다.

> **정의 12.7 (조용한 누락)** **조용한 누락**(silent omission)은 공격자의 개입 없이, 서버나 클라이언트의 설정이 양자내성 그룹을 제안 목록에서 빼는 바람에 연결이 고전 방식만으로 성립하고, 그 사실이 오류나 경고로 드러나지 않는 현상이다. (이 강의의 용어이다.)

조용한 누락은 정리 12.2의 다운그레이드 방어로 막을 수 없다. 양쪽이 정직하게 협상한 결과이기 때문이다. 생각할 수 있는 원인은 하이브리드 그룹이 생기기 전에 작성된 설정 예시를 그대로 옮겨 쓰는 것이다. 그런 예시에는 `X25519:prime256v1` 같은 고전 곡선만 나열되어 있다.

## 4.2 [체험] 고전 곡선만 지정하기 (Ubuntu 26.04, Kali)

먼저 설정 파일을 백업한 뒤, `ssl_ecdh_curve`를 고전 곡선 두 개로 바꾼다.

```bash
# === Ubuntu 26.04 ===
mkdir -p ~/pqc/12 && cd ~/pqc/12
cp /etc/nginx/sites-available/pqc pqc.conf.bak
sudo sed -i 's/ssl_ecdh_curve .*/ssl_ecdh_curve      X25519:prime256v1;/' /etc/nginx/sites-available/pqc
grep ssl_ecdh_curve /etc/nginx/sites-available/pqc
sudo nginx -t && sudo systemctl reload nginx
```

```text
    ssl_ecdh_curve      X25519:prime256v1;
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

`nginx -t`는 문법만 검사하므로 이 설정을 정상으로 판단한다. 이제 Kali에서 3.2절의 스크립트를 그대로 다시 실행한다.

```bash
# === Kali ===
cd ~/pqc/12
bash kali_tls.sh
```

```text
== client offers: default
Peer Temp Key: X25519, 253 bits
SSL handshake has read 751 bytes and written 1738 bytes
== client offers: X25519MLKEM768
Negotiated TLS1.3 group: <NULL>
SSL handshake has read 7 bytes and written 1602 bytes
== client offers: X25519
Peer Temp Key: X25519, 253 bits
SSL handshake has read 752 bytes and written 504 bytes
```

1. **기본 설정의 클라이언트**: 여전히 하이브리드 key_share를 포함한 1,738바이트를 보냈지만, 서버가 `X25519`를 골라 고전 단독으로 연결되었다. 접속은 정상이고 어떤 오류나 경고도 없다. 이것이 조용한 누락이다. 받은 양(751바이트)이 3.2절의 X25519 접속(761바이트)보다 10바이트 적은 것은, 이번에는 X25519가 서버의 첫 선호이므로 서버가 EncryptedExtensions에 supported_groups 확장을 붙이지 않기 때문이다.
2. **하이브리드만 제안한 클라이언트**: 공통 그룹이 없으므로 핸드셰이크가 실패한다. 받은 7바이트는 TLS 레코드 머리부 5바이트와 경보(alert) 메시지 2바이트이다. 이 경우는 실패가 눈에 띄므로 오히려 발견하기 쉽다.

## 4.3 [체험] 지시어를 지우면 (Ubuntu 26.04, Kali)

`ssl_ecdh_curve` 줄을 아예 지우면 어떻게 되는지도 확인한다.

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/12
sudo sed -i '/ssl_ecdh_curve/d' /etc/nginx/sites-available/pqc
grep -c ssl_ecdh_curve /etc/nginx/sites-available/pqc
sudo nginx -t && sudo systemctl reload nginx
```

```text
0
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Kali에서 다시 `bash kali_tls.sh`를 실행하면 결과는 3.2절과 같다(기본 설정 `Negotiated TLS1.3 group: X25519MLKEM768`). 지시어가 없으면 nginx는 기본값 `auto`에 따라 OpenSSL의 기본 그룹 목록을 쓰고, OpenSSL 3.5의 기본 목록에는 `X25519MLKEM768`이 맨 앞에 들어 있기 때문이다. 정리하면, **최신 OpenSSL에서는 아무것도 지정하지 않아도 하이브리드가 되고, 오래된 목록을 명시적으로 지정하면 오히려 하이브리드가 빠진다**(그림 12-9). 확인이 끝나면 원래 설정으로 되돌린다.

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/12
sudo cp pqc.conf.bak /etc/nginx/sites-available/pqc
grep ssl_ecdh_curve /etc/nginx/sites-available/pqc
sudo nginx -t && sudo systemctl reload nginx
```

```text
    ssl_ecdh_curve      X25519MLKEM768:X25519;
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

![nginx의 ssl_ecdh_curve 설정과 Kali 기본 클라이언트의 실제 협상 결과. X25519MLKEM768:X25519로 설정하면 nginx -t가 성공하고 하이브리드로 협상된다. X25519:prime256v1로 설정해도 nginx -t는 성공하고 경고가 없지만 X25519 고전 단독으로 협상되어 양자내성 보호가 조용히 빠진다. 지시어가 없으면 OpenSSL 3.5 기본값에 따라 하이브리드로 협상된다. 같은 잘못된 설정에서 클라이언트가 X25519MLKEM768만 제안하면 핸드셰이크가 실패하며(read 7 bytes는 레코드 머리부 5바이트와 경보 2바이트), 이 실패는 눈에 띄지만 조용한 누락은 눈에 띄지 않는다.](/assets/img/posts/2026-12-26-pqc-12-misconf.svg){: width="860" height="380" }
_그림 12-9. ssl_ecdh_curve 설정과 실제 협상 결과_

교훈은 분명하다. 설정 파일을 읽거나 `nginx -t`를 실행하는 것만으로는 하이브리드가 쓰이는지 알 수 없다. **실제로 접속하여 협상된 그룹을 확인하는 '사용' 층위의 검증**이 반드시 필요하다.

---

# 5. 패킷으로 확인하기

## 5.1 [체험] key_share 캡처 (Kali)

`openssl s_client`의 출력은 클라이언트 프로그램이 알려 주는 정보이다. 네트워크에 실제로 무엇이 오가는지는 패킷으로 확인한다. 아래 스크립트는 하이브리드 접속과 고전 접속을 한 번씩 캡처하고, `tshark`로 ClientHello(유형 1)와 ServerHello(유형 2)의 key_share를 출력한다.

```bash
# === Kali ===
# capture.sh : capture one hybrid and one classic handshake, then read the key_share sizes
S=192.168.0.31
cd ~/pqc/12
sudo -v
sudo tcpdump -i eth0 -Z $USER -U -w pq.pcap "host $S and tcp port 443" 2>/dev/null &
sleep 2
echo | openssl s_client -connect $S:443 > /dev/null 2>&1
echo | openssl s_client -connect $S:443 -groups X25519 > /dev/null 2>&1
sleep 2; sudo pkill tcpdump; sleep 1
tshark -r pq.pcap -Y "tls.handshake.type==1 || tls.handshake.type==2" -T fields \
  -e tcp.stream -e tls.handshake.type -e tls.handshake.length \
  -e tls.handshake.extensions_key_share_group -e tls.handshake.extensions_key_share_key_exchange_length
```

```bash
# === Kali ===
cd ~/pqc/12
nano capture.sh          # paste the script above
bash capture.sh
```

```text
0	1	1649	4588,29	1216,32
0	2	1206	4588	1120
1	1	415	29	32
1	2	118	29	32
```

열은 차례로 TCP 연결 번호, 메시지 유형(1 = ClientHello, 2 = ServerHello), 메시지 길이, key_share의 그룹 번호, key_share 값의 길이이다. 그룹 번호 4588은 `X25519MLKEM768`(`0x11EC`), 29는 `X25519`(`0x001D`)이다.

- **연결 0(하이브리드)**: ClientHello가 4588과 29의 key_share 두 개(1,216바이트와 32바이트)를 함께 보냈고, 서버는 4588을 골라 1,120바이트로 응답하였다. 2.2절에서 설명한 동작이 패킷에 그대로 나타난다(02편 4.2절에서도 같은 현상을 보았다).
- **연결 1(고전)**: key_share는 29 하나(32바이트)뿐이다.
- ClientHello의 길이 차이 $1{,}649 - 415 = 1{,}234$바이트 가운데 $2 + 2 + 1{,}216 = 1{,}220$바이트는 하이브리드 key_share 항목(그룹 번호 2바이트, 길이 2바이트, 값)이고, 나머지 14바이트는 지원 그룹 목록의 길이 차이이다. ServerHello의 차이 $1{,}206 - 118 = 1{,}088$바이트는 ML-KEM-768 암호문의 크기와 정확히 같다.

Wireshark에서 같은 파일(`pq.pcap`)을 열고 표시 필터에 `tls.handshake.type == 1`을 입력하면, ClientHello의 `Extension: key_share` 아래에서 같은 값을 눈으로 확인할 수 있다.

## 5.2 [체험] key_share의 구성 순서 확인 (Kali)

2.1절에서 `X25519MLKEM768`의 key_share는 ML-KEM 부분이 앞에 온다고 하였다. 이를 직접 확인한다. 06편에서 본 것처럼 ML-KEM-768의 캡슐화 키는 앞 1,152바이트가 다항식 계수들을 **12비트씩** 이어 붙인 값이고, 모든 계수는 $q = 3329$보다 작다(FIPS 203의 입력 검사, 06편 3.1절). 따라서 key_share의 앞 1,152바이트를 12비트씩 읽었을 때 모든 값이 3329보다 작으면 ML-KEM이 앞에 있는 것이다.

```bash
# === Kali ===
# order.sh : which part comes first in the hybrid key_share, ML-KEM or X25519?
# An ML-KEM-768 public key starts with 1,152 bytes of 12-bit numbers that are all below q = 3329.
cd ~/pqc/12
tshark -r pq.pcap -Y "tls.handshake.type==1" -T fields \
  -e tls.handshake.extensions_key_share_key_exchange | head -1 | cut -d, -f1 > ks.hex
python3 - <<'PY'
b = bytes.fromhex(open("ks.hex").read().strip().replace(":", ""))
def coeffs(buf):                      # unpack 12-bit numbers, two from every 3 bytes
    out = []
    for i in range(0, len(buf) - 2, 3):
        x = buf[i] | (buf[i + 1] << 8) | (buf[i + 2] << 16)
        out += [x & 0xFFF, x >> 12]
    return out
print("key_share length:", len(b))
for name, start in [("ML-KEM first", 0), ("X25519 first", 32)]:
    c = coeffs(b[start:start + 1152])
    print(f"{name:13s}: max value {max(c)}, values >= 3329: {sum(v >= 3329 for v in c)}")
PY
```

```bash
# === Kali ===
cd ~/pqc/12
nano order.sh            # paste the script above
bash order.sh
```

```text
key_share length: 1216
ML-KEM first : max value 3328, values >= 3329: 0
X25519 first : max value 4045, values >= 3329: 151
```

앞에서부터 읽으면 768개의 값이 모두 3329보다 작고(최댓값 3328), X25519가 앞에 있다고 가정하여 32바이트 뒤부터 읽으면 151개가 3329 이상이다. 이 판정이 우연일 가능성은 다음과 같이 무시할 수 있다.

> **[참고] 성질 12.3 (순서 판정의 신뢰도, 어림)** 12비트 균등 난수 768개가 모두 3329보다 작을 확률은 약 $2^{-230}$이다. 반대로 계수의 경계와 어긋난 위치에서 읽은 12비트 값들을 균등 난수로 보면, 768개 가운데 3329 이상인 값의 개수는 평균 약 144개이다.
>
> **어림 계산.** X25519가 앞에 있다면 앞 1,152바이트는 X25519 공개키 32바이트와 캡슐화 키의 앞 1,120바이트로 이루어진다. 32바이트는 256비트이고 256은 12의 배수가 아니므로, 캡슐화 키 부분을 12비트씩 읽은 값은 계수의 경계와 어긋난다. ML-KEM은 계수를 낮은 비트부터 채워 부호화하므로, 어긋나게 읽은 12비트 값의 위쪽 8비트는 어떤 계수의 아래쪽 8비트이고 아래쪽 4비트는 그 앞 계수의 위쪽 4비트이다. 이 값이 3329 이상인지는 거의 위쪽 8비트가 정하며, ML-KEM 공개키의 계수는 0~3328에 거의 균등하게 퍼져 있으므로 그 아래쪽 비트도 거의 균등하다. 그래서 어긋난 값이 3329 이상일 확률은 12비트 균등 난수의 경우인 $767/4096 \approx 0.187$과 거의 같다(모의실험으로도 0.187). 각 값을 서로 독립인 12비트 균등 난수로 모형화하면, 768개가 모두 3329보다 작을 확률은 $(3329/4096)^{768} = 2^{768 \log_2 0.8127} \approx 2^{-230}$이고, 3329 이상인 값의 기댓값은 $768 \times 767/4096 \approx 143.8$이다. 이는 엄밀한 증명이 아니라 위 모형에 따른 추정이다.
>
> 실측한 151개는 기댓값 144개에 가깝고, 0개라는 결과가 우연히 나올 확률은 사실상 0이다. 따라서 ML-KEM 부분이 앞에 온다.
{: .prompt-info }

---

# 6. SSH의 하이브리드 키 설정

## 6.1 [이론] SSH의 키 설정 방식

SSH도 접속할 때마다 키 설정으로 세션 키를 만든다(SSH 규격에서는 이 절차를 key exchange, 줄여서 kex라 부르며, 아래 출력의 `kex`도 같은 뜻이다). OpenSSH에서 쓰이는 대표적인 키 설정 방식은 표 12-3과 같다. 하이브리드 방식의 이름은 '양자내성 구성 요소 + 고전 구성 요소 + 해시 함수' 순서로 짓는다.

**표 12-3.** OpenSSH의 대표적인 키 설정 방식

| 이름 | 구성 | 성격 | 도입 |
|---|---|---|---|
| `mlkem768x25519-sha256` | ML-KEM-768 + X25519, SHA-256 | 표준 PQ/T 하이브리드 (RFC 10042) | OpenSSH 9.9에 추가, 10.0부터 기본값 |
| `sntrup761x25519-sha512` | Streamlined NTRU Prime 761 + X25519, SHA-512 | PQ/T 하이브리드, NIST 표준이 아님 | OpenSSH 9.0부터 기본값 |
| `curve25519-sha256` | X25519, SHA-256 | 고전 단독 | OpenSSH 6.5(2014)에 `curve25519-sha256@libssh.org`로 도입 |

`sntrup761`(Streamlined NTRU Prime)은 NIST 공모 3라운드의 대체 후보였던 격자 기반 KEM으로, OpenSSH는 NIST 표준이 확정되기 전인 2022년부터 이를 하이브리드로 써 왔다. 따라서 Ubuntu 24.04(OpenSSH 9.6)의 SSH도 이미 양자내성 하이브리드이다. 다만 NIST 표준 알고리즘이 아니고 KCMVP의 PQC 검증 대상 후보(ML-KEM·NTRU+·SMAUG-T)에도 들어 있지 않으므로, 표준 준수가 요구되는 환경에서는 `mlkem768x25519-sha256`으로 옮겨야 한다. 또한 OpenSSH 10.1부터 클라이언트는 고전 키 설정으로 접속할 때 경고를 출력한다.

## 6.2 [체험] 두 서버의 키 설정 확인 (Kali)

`ssh -v`는 접속 과정을 자세히 출력하며, 그중 `kex: algorithm:` 줄이 협상된 키 설정 방식이다. 키 설정은 로그인보다 먼저 일어나므로 계정이 없어도 확인할 수 있다. `BatchMode=yes`는 암호를 묻지 않고 바로 끝내게 한다. `StrictHostKeyChecking=no`와 `UserKnownHostsFile=/dev/null`은 실습을 위해 서버 키 확인을 건너뛰는 옵션이며, 실제 운영 환경에서는 쓰면 안 된다.

```bash
# === Kali ===
# ssh_kex.sh : which key exchange does each SSH server choose? (login is not needed)
for h in 192.168.0.31 192.168.0.30; do
  echo "== $h"
  ssh -v -o BatchMode=yes -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
      test@$h true 2>&1 | grep -E "kex: algorithm:|^\*\*"
done
```

```bash
# === Kali ===
cd ~/pqc/12
nano ssh_kex.sh          # paste the script above
bash ssh_kex.sh
```

```text
== 192.168.0.31
debug1: kex: algorithm: mlkem768x25519-sha256
== 192.168.0.30
debug1: kex: algorithm: sntrup761x25519-sha512@openssh.com
```

Ubuntu 26.04 서버와는 표준 하이브리드인 `mlkem768x25519-sha256`으로, Ubuntu 24.04 서버와는 `sntrup761x25519-sha512@openssh.com`으로 협상되었다. `@openssh.com`이 붙은 것은 같은 방식의 예전 이름이다. 26.04 서버가 지원하는 키 설정 목록은 다음과 같이 확인한다.

```bash
# === Ubuntu 26.04 ===
sudo sshd -T | grep -i "^kexalgorithms"
```

```text
kexalgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521
```

## 6.3 [체험] 고전 전용 서버와 경고 (Ubuntu 26.04, Kali, Ubuntu 24.04)

26.04 서버의 키 설정을 고전 방식 하나로 제한하는 설정 파일을 추가한다. `sshd_config` 맨 앞의 `Include`가 `sshd_config.d` 폴더를 먼저 읽고, sshd는 같은 항목에 대해 처음 읽은 값을 쓰므로 이 파일의 설정이 우선한다. 폴더 안의 파일은 이름순으로 읽으므로, 다른 설정 파일보다 먼저 읽히도록 이름을 `00-`으로 시작한다.

```bash
# === Ubuntu 26.04 ===
echo "KexAlgorithms curve25519-sha256" | sudo tee /etc/ssh/sshd_config.d/00-classic-kex.conf
sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -i "^kexalgorithms"
```

```text
KexAlgorithms curve25519-sha256
kexalgorithms curve25519-sha256
```

Kali에서 6.2절의 스크립트를 다시 실행한다.

```bash
# === Kali ===
cd ~/pqc/12
bash ssh_kex.sh
```

```text
== 192.168.0.31
debug1: kex: algorithm: curve25519-sha256
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html
== 192.168.0.30
debug1: kex: algorithm: sntrup761x25519-sha512@openssh.com
```

OpenSSH 10.3 클라이언트는 고전 키 설정으로 연결되자 이 세션이 '지금 저장하고 나중에 해독하는'(store now, decrypt later, HNDL과 같은 뜻) 공격에 취약할 수 있다고 경고한다. 같은 서버에 Ubuntu 24.04의 구형 클라이언트로 접속해 본다.

```bash
# === Ubuntu 24.04 ===
ssh -V
ssh -v -o BatchMode=yes -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
    test@192.168.0.31 true 2>&1 | grep -E "kex: algorithm:|^\*\*"
ssh -v -o BatchMode=yes -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
    test@192.168.0.30 true 2>&1 | grep -E "kex: algorithm:|^\*\*"
```

```text
OpenSSH_9.6p1 Ubuntu-3ubuntu13.20, OpenSSL 3.0.13 30 Jan 2024
debug1: kex: algorithm: curve25519-sha256
debug1: kex: algorithm: sntrup761x25519-sha512@openssh.com
```

구형 클라이언트는 고전 방식으로 연결되어도 아무 경고를 하지 않는다. 셋째 줄(두 번째 kex 줄)은 24.04 클라이언트가 자기 자신(24.04 서버)에 접속한 결과로, 두 OpenSSH 9.6이 공통으로 아는 하이브리드인 sntrup761x25519가 협상되었다. 고전 전용 설정을 추가하기 전, 즉 기본 상태의 26.04 서버에 24.04 클라이언트로 접속하면 `sntrup761x25519-sha512@openssh.com`이 협상된다. OpenSSH 9.6이 ML-KEM 방식을 모르기 때문이다. 그림 12-10은 이 결과를 정리한 것이다. 확인이 끝나면 설정 파일을 지우고 서버를 다시 시작한다.

```bash
# === Ubuntu 26.04 ===
sudo rm /etc/ssh/sshd_config.d/00-classic-kex.conf
sudo systemctl restart ssh
sudo sshd -T | grep -i "^kexalgorithms"
```

```text
kexalgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521
```

![SSH 키 설정 실측. Kali(OpenSSH 10.3) 클라이언트는 26.04 서버(기본)와 mlkem768x25519-sha256, 24.04 서버(기본)와 sntrup761x25519-sha512, 26.04 서버(고전 전용 설정)와 curve25519-sha256으로 협상하며 마지막 경우 경고를 출력한다. Ubuntu 24.04(OpenSSH 9.6) 클라이언트는 26.04 서버(기본)와 24.04 서버(기본) 모두 sntrup761x25519-sha512, 고전 전용 서버와는 curve25519-sha256으로 협상하며 경고하지 않는다.](/assets/img/posts/2026-12-26-pqc-12-ssh.svg){: width="860" height="330" }
_그림 12-10. SSH 키 설정 실측(클라이언트 × 서버)_

---

# 7. 하이브리드 전환의 점검

## 7.1 [이론] 세 층위의 점검 목록

지금까지의 실습을 점검 목록으로 정리하면 표 12-4와 같다. 전환 작업에서는 아래쪽 '사용' 층위까지 확인해야 완료된 것으로 본다.

**표 12-4.** 하이브리드 키 설정의 점검 목록

| 층위 | 확인할 것 | TLS (nginx) | SSH |
|---|---|---|---|
| 지원 | 소프트웨어가 알고리즘을 아는가 | `openssl list -tls-groups` | `ssh -Q kex` |
| 설정 | 설정이 하이브리드를 포함하는가 | `ssl_ecdh_curve` 확인 (없으면 OpenSSL 기본값) | `sudo sshd -T` |
| 사용 | 실제 연결에서 협상되었는가 | `s_client`의 `Negotiated TLS1.3 group`, 패킷의 key_share | `ssh -v`의 `kex: algorithm:` |

보급 과정을 돌아보면, 키 설정의 하이브리드 전환은 표준이 확정되기 전부터 빠르게 진행되었다(그림 12-11). OpenSSH는 2022년에, Chrome과 Firefox는 2024년에 하이브리드를 기본값으로 켰고, 2026년 8월 RFC 10024와 RFC 10042가 이를 표준으로 확정하였다. 오늘날 전환의 과제는 새 알고리즘의 개발보다 **오래된 클라이언트와 오래된 설정**을 찾아 바꾸는 일이며, 이것이 14편과 15편에서 다루는 인벤토리와 전환 절차의 출발점이다.

![하이브리드 키 설정의 보급 연표. 2022년 4월 OpenSSH 9.0이 sntrup761x25519 하이브리드를 기본 키 설정으로 채택하였다. 2024년 4월 Chrome 124가 X25519Kyber768을 기본으로 켰고, 2024년 8월 NIST FIPS 203으로 ML-KEM이 확정되었으며, 2024년 11월 Chrome 131이 X25519MLKEM768로 전환하였다. 2025년 4월 OpenSSH 10.0과 OpenSSL 3.5가 ML-KEM 하이브리드를 기본값으로 하였고, 2026년 4월 Ubuntu 26.04 LTS가 이를 탑재하였으며, 2026년 8월 RFC 10024와 RFC 10042가 TLS 1.3과 SSH의 ML-KEM 하이브리드를 표준으로 정하였다.](/assets/img/posts/2026-12-26-pqc-12-timeline.svg){: width="860" height="330" }
_그림 12-11. 하이브리드 키 설정의 보급 연표_

---

# 8. 요약

- **하이브리드 키 설정**은 고전 방식과 양자내성 방식을 함께 수행하여, CRQC의 등장과 PQC의 새 약점이라는 두 불확실성에 동시에 대비한다(정의 12.1).
- **Hybrid-AND**는 두 비밀을 모두 결합하여 하나만 안전해도 안전하고, **Hybrid-OR**는 협상으로 하나만 골라 그 쪽의 안전성을 따른다. TLS 1.3과 SSH의 하이브리드 방식은 Hybrid-AND이다.
- **연결 결합기**는 랜덤 오라클 모형에서 두 비밀 중 하나만 예측 불가능해도 구별 우위가 $q\varepsilon$ 이하인 키를 만든다(정리 12.1). TLS 1.3은 두 비밀을 이어 붙여 키 스케줄에 넣고, 전사본 해시를 함께 쓴다.
- RFC 10024의 `X25519MLKEM768`은 클라이언트 1,216바이트, 서버 1,120바이트의 key_share를 쓰며 ML-KEM 부분이 앞에 온다(실측 확인).
- 공격자에 의한 그룹 다운그레이드는 전사본 서명으로 막히지만(정리 12.2), 서버 설정이 하이브리드를 빼는 **조용한 누락**은 막을 수 없다. `ssl_ecdh_curve X25519:prime256v1`은 `nginx -t`를 통과하면서 양자내성 보호를 없앤다.
- SSH는 OpenSSH 10.0 이후 `mlkem768x25519-sha256`이 기본이고, 24.04의 OpenSSH 9.6은 비표준 `sntrup761x25519-sha512`를 쓴다. OpenSSH 10.1 이후 클라이언트는 고전 키 설정에 경고한다.
- 하이브리드 전환은 '사용' 층위, 즉 실제 연결과 패킷에서 확인해야 완료된다. 다음 13편에서는 남은 과제인 인증서를 ML-DSA로 바꾸어 이 서버에 적용한다.

---

# 확인 문제

> **문제 1.** Hybrid-AND 방식의 키 설정에 대한 설명으로 옳은 것은?  
> ① 두 방식 중 더 빠른 쪽만 수행한다  
> ② 두 방식을 모두 수행하고 공유 비밀을 결합하므로, 둘 중 하나만 안전해도 세션 키가 안전하다  
> ③ 두 방식이 모두 안전해야만 세션 키가 안전하다  
> ④ 협상으로 두 방식 중 하나를 고른다
{: .prompt-tip }

**정답:** **②** ④는 Hybrid-OR의 설명이다(1.2절, 정리 12.1).

> **문제 2.** RFC 10024의 `X25519MLKEM768`에서 클라이언트가 보내는 key_share의 크기는?  
> ① 32바이트  
> ② 1,120바이트  
> ③ 1,216바이트  
> ④ 1,249바이트
{: .prompt-tip }

**정답:** **③** ML-KEM-768 캡슐화 키 1,184바이트와 X25519 공개키 32바이트의 합이다. ②는 서버의 key_share, ④는 `SecP256r1MLKEM768`의 클라이언트 key_share이다(표 12-2).

> **문제 3.** TLS 1.3에서 `X25519MLKEM768`의 두 공유 비밀을 결합하는 방법으로 옳은 것은?  
> ① 두 비밀을 XOR한 32바이트를 그대로 AES 키로 쓴다  
> ② 두 비밀 중 더 긴 쪽만 쓴다  
> ③ 두 비밀을 이어 붙인 64바이트를 키 스케줄의 HKDF-Extract에 넣는다  
> ④ X25519의 비밀로 ML-KEM의 비밀을 암호화한다
{: .prompt-tip }

**정답:** **③** 연결 결합기이며, 이후 전사본 해시와 함께 트래픽 키를 유도한다(1.3절, 그림 12-4).

> **문제 4.** 중간자가 ClientHello에서 하이브리드 그룹을 지우는 다운그레이드 공격을 TLS 1.3이 막는 장치는?  
> ① 서버가 CertificateVerify에서 전사본 해시에 서명하고, 클라이언트가 자기가 보낸 ClientHello로 이를 검증한다  
> ② 클라이언트가 같은 ClientHello를 두 번 보낸다  
> ③ 서버가 항상 HelloRetryRequest를 보낸다  
> ④ AES-GCM이 ClientHello를 암호화한다
{: .prompt-tip }

**정답:** **①** 정리 12.2이다. ClientHello는 암호화되지 않으므로 ④는 틀리다(2.3절).

> **문제 5.** nginx에 `ssl_ecdh_curve X25519:prime256v1;`을 설정했을 때 일어나는 일로 옳은 것은?  
> ① `nginx -t`가 오류를 내고 서버가 시작되지 않는다  
> ② 최신 클라이언트도 경고 없이 X25519 고전 방식으로 연결된다  
> ③ 최신 클라이언트는 자동으로 HelloRetryRequest를 보내 하이브리드로 바꾼다  
> ④ 모든 클라이언트의 접속이 실패한다
{: .prompt-tip }

**정답:** **②** 조용한 누락이다. 하이브리드만 제안하는 클라이언트만 접속에 실패한다(4.2절).

> **문제 6.** Ubuntu 24.04의 OpenSSH 9.6 서버에 최신 클라이언트로 접속했을 때 협상된 `sntrup761x25519-sha512@openssh.com`에 대한 설명으로 옳은 것은?  
> ① 고전 단독 방식이므로 경고가 출력된다  
> ② 양자내성 하이브리드이지만 NIST 표준 알고리즘은 아니다  
> ③ RFC 10024가 정한 TLS 그룹이다  
> ④ ML-KEM-768을 쓴다
{: .prompt-tip }

**정답:** **②** Streamlined NTRU Prime과 X25519의 하이브리드이다(6.1절, 표 12-3).

> **문제 7.** 클라이언트가 supported_groups에는 `X25519MLKEM768`과 `X25519`를 모두 넣었지만 key_share는 `X25519`만 보냈다. 서버가 `X25519MLKEM768`만 받아들이도록 설정되어 있다면 서버의 응답은?  
> ① handshake_failure 경보를 보내고 연결을 끊는다  
> ② X25519로 연결한다  
> ③ HelloRetryRequest를 보내 `X25519MLKEM768`의 key_share를 다시 요구한다  
> ④ 인증서를 두 번 보낸다
{: .prompt-tip }

**정답:** **③** supported_groups에 있지만 key_share가 없는 그룹을 서버가 고르면 HelloRetryRequest가 쓰이고 왕복이 1번 늘어난다(2.2절). ①은 공통 그룹이 아예 없을 때의 동작이다(4.2절).

---

# 연습 문제

이 절의 각 예제는 풀이 전체를 먼저 보여 주며, 뒤따르는 연습은 그 예제와 같은 방법으로 풀도록 구성한다. 기본 연습은 예제 12.1과 같은 크기 계산과 판단을, 실습 연습은 예제 12.2와 같은 실습망에서의 확인을 다루고, 응용 연습은 하이브리드 전환의 실무 판단을 다룬다.

## 예제

> **예제 12.1** RFC 10024의 `SecP256r1MLKEM768` 그룹으로 협상된다고 하자. 표 12-2의 구성 요소 크기만으로 (1) 클라이언트와 서버가 보내는 key_share 값의 크기, (2) ClientHello 안에서 이 key_share 항목이 차지하는 크기, (3) 양방향 key_share 값의 합계와 그것이 P-256 ECDHE 단독보다 얼마나 큰지, (4) 결합기에 들어가는 공유 비밀의 길이를 구하라.
{: .prompt-info }

**풀이.**

1. 클라이언트의 key_share 값은 ECDH 공개키와 ML-KEM-768 캡슐화 키를 이어 붙인 것이다(2.1절). P-256 공개키는 압축하지 않은 점 형식이므로 $1 + 2 \times 32 = 65$바이트이고, ML-KEM-768 캡슐화 키는 1,184바이트이므로 클라이언트 값은 $65 + 1{,}184 = 1{,}249$바이트이다. 서버의 값은 ECDH 공개키와 ML-KEM-768 암호문(1,088바이트)이므로 $65 + 1{,}088 = 1{,}153$바이트이다.
2. key_share 확장의 항목 하나는 그룹 번호 2바이트, 값의 길이 2바이트, 값으로 이루어진다(3.2절, 5.1절). 따라서 ClientHello 안의 항목은 $2 + 2 + 1{,}249 = 1{,}253$바이트이다.
3. 양방향 합계는 $1{,}249 + 1{,}153 = 2{,}402$바이트이다. P-256 ECDHE 단독은 양쪽이 공개키 65바이트씩을 보내므로 $65 + 65 = 130$바이트이다. 차이는 $2{,}402 - 130 = 2{,}272$바이트이며, 이는 ML-KEM-768의 캡슐화 키와 암호문의 합 $1{,}184 + 1{,}088 = 2{,}272$와 정확히 같다. 즉 하이브리드가 더하는 크기는 고전 부분이 아니라 ML-KEM 부분이 전부 결정한다.
4. P-256 ECDH의 공유 비밀은 좌표 하나의 길이인 32바이트이고 ML-KEM-768의 공유 비밀은 32바이트이므로, 연결 결합기(정의 12.4)에는 $32 + 32 = 64$바이트가 들어간다(표 12-2).

> **예제 12.2** 3.1절의 서버(`ssl_ecdh_curve X25519MLKEM768:X25519`)에 Kali가 `SecP256r1MLKEM768` 하나만 제안하여 접속하면 어떻게 되는지 예측하고, 5.1절의 `capture.sh`를 고쳐 패킷으로 확인하라.
{: .prompt-info }

**풀이.** 먼저 결과를 예측한다. 클라이언트의 supported_groups에는 `SecP256r1MLKEM768` 하나뿐이고 서버의 목록에는 이 그룹이 없으므로 공통 그룹이 없다. 따라서 4.2절에서 하이브리드만 제안했을 때처럼 서버는 handshake_failure 경보를 보내고 연결을 끊는다. 그래도 ClientHello는 이미 전송되었으므로 패킷에서 그 key_share를 볼 수 있으며, 그룹 번호는 `0x11EB` = 4587, 값의 길이는 예제 12.1에서 구한 1,249바이트여야 한다.

`capture.sh`에서 접속 두 줄을 하나로 줄이고, 그룹 이름과 캡처 파일 이름을 바꾼 스크립트는 다음과 같다.

```bash
# === Kali ===
# capture_p256.sh : capture a ClientHello that offers only SecP256r1MLKEM768
S=192.168.0.31
cd ~/pqc/12
sudo -v
sudo tcpdump -i eth0 -Z $USER -U -w p256.pcap "host $S and tcp port 443" 2>/dev/null &
sleep 2
echo | openssl s_client -connect $S:443 -groups SecP256r1MLKEM768 2>/dev/null \
  | grep -E "Negotiated TLS1.3 group|handshake has read"
sleep 2; sudo pkill tcpdump; sleep 1
tshark -r p256.pcap -Y "tls.handshake.type==1 || tls.handshake.type==2" -T fields \
  -e tcp.stream -e tls.handshake.type -e tls.handshake.length \
  -e tls.handshake.extensions_key_share_group -e tls.handshake.extensions_key_share_key_exchange_length
```

```bash
# === Kali ===
cd ~/pqc/12
nano capture_p256.sh     # paste the script above
bash capture_p256.sh
```

결과는 다음 세 가지로 읽는다.

1. `openssl s_client`는 4.2절의 실패한 접속과 같은 형태로 `Negotiated TLS1.3 group: <NULL>`과 `SSL handshake has read 7 bytes ...`를 출력한다. 받은 7바이트는 레코드 머리부 5바이트와 경보 2바이트이다.
2. `tshark`의 출력은 유형 1(ClientHello)인 줄 하나뿐이고, 그 줄의 마지막 두 열은 `4587`과 `1249`이다. 메시지 길이 열은 클라이언트의 다른 확장에 따라 달라지므로 여기서는 해석하지 않는다.
3. 유형 2(ServerHello)인 줄은 없다. 서버가 그룹을 고르지 못해 ServerHello를 보내지 않았기 때문이다.

이 예제가 보여 주는 것은, RFC 10024에 있고 클라이언트가 지원하는 그룹이라도 **서버의 목록에 들어 있지 않으면 쓰이지 않는다**는 점이다. 실제로 쓰이는 그룹은 양쪽 설정의 교집합 안에서 정해지며, 이를 확인하는 것이 4.1절의 '사용' 층위 검증이다.

## 기본 연습

> **연습 12.1** 예제 12.1과 같은 방법으로 `SecP384r1MLKEM1024` 그룹을 P-384 ECDHE 단독과 비교하라. 방향마다 key_share 값이 몇 바이트 늘어나는지, 양방향 합계는 몇 배가 되는지 구하고, 이 그룹에서 클라이언트와 서버의 key_share 크기가 같은 이유를 설명하라.
{: .prompt-tip }

**풀이:** P-384 공개키는 $1 + 2 \times 48 = 97$바이트이므로 P-384 ECDHE 단독은 클라이언트와 서버가 97바이트씩, 합계 194바이트를 보낸다. `SecP384r1MLKEM1024`의 클라이언트 값은 ECDH 공개키와 ML-KEM-1024 캡슐화 키를 합한 $97 + 1{,}568 = 1{,}665$바이트, 서버 값은 ECDH 공개키와 ML-KEM-1024 암호문을 합한 $97 + 1{,}568 = 1{,}665$바이트이다(표 12-2). 따라서 방향마다 1,568바이트씩 늘고, 양방향 합계는 $1{,}665 \times 2 = 3{,}330$바이트로 P-384 단독의 $3{,}330 / 194 \approx 17.2$배이다. 두 방향의 크기가 같은 것은 ML-KEM-1024의 캡슐화 키와 암호문이 모두 1,568바이트이기 때문이다. 06편의 크기 공식으로 확인하면 $k = 4$, $d_u = 11$, $d_v = 5$일 때 캡슐화 키는 $384k + 32 = 1{,}568$, 암호문은 $32(d_u k + d_v) = 32 \times 49 = 1{,}568$바이트이다. ML-KEM-768은 두 값이 1,184바이트와 1,088바이트로 다르므로, `SecP256r1MLKEM768`의 두 값(1,249바이트와 1,153바이트)도 다르다.

> **연습 12.2** 클라이언트가 supported_groups에는 `X25519MLKEM768`과 `X25519`를 넣었지만 key_share는 `X25519`만 보냈고, 서버는 `X25519MLKEM768`만 받아들이도록 설정되어 있다(확인 문제 7의 상황). 연결이 성립할 때까지 클라이언트가 보내는 key_share 항목(그룹 번호 2 + 길이 2 + 값)의 합계를 구하라. 이를 OpenSSL 3.5 이후의 기본 설정, 즉 두 그룹의 key_share를 처음부터 함께 보내는 경우와 바이트 수와 왕복 수로 비교하라.
{: .prompt-tip }

**풀이:**

1. 첫 ClientHello의 key_share 항목은 X25519 하나이므로 $2 + 2 + 32 = 36$바이트이다.
2. 서버가 고를 수 있는 그룹은 `X25519MLKEM768`뿐인데 그 key_share가 없으므로, 서버는 HelloRetryRequest를 보내 이 그룹의 key_share를 요구한다(2.2절).
3. 클라이언트는 두 번째 ClientHello에서 key_share를 요구받은 그룹의 항목 하나로 바꾸어 보낸다. 그 크기는 $2 + 2 + 1{,}216 = 1{,}220$바이트이다.
4. 합계는 $36 + 1{,}220 = 1{,}256$바이트이다.

기본 설정은 첫 ClientHello에 두 항목을 함께 넣으므로 key_share 항목의 합계도 $1{,}220 + 36 = 1{,}256$바이트로 같다. 그러나 HelloRetryRequest를 거치면 ClientHello의 나머지 부분(암호 스위트 목록과 다른 확장)을 한 번 더 보내야 하고, 무엇보다 왕복이 1번 늘어 연결이 늦어진다. 기본 설정이 두 key_share를 미리 보내는 것은 이 왕복을 아끼기 위한 선택이며, 그 대가는 하이브리드를 모르는 서버와 접속할 때 쓰이지 않는 1,220바이트이다.

> **연습 12.3** 4.2절의 잘못된 설정(`X25519:prime256v1`)에서 기본 설정의 Kali 클라이언트는 1,738바이트를 보내고 X25519로 연결되었다. 보낸 양 가운데 쓰이지 않은 하이브리드 key_share 항목의 크기와 그 비율을 구하라. 또 이 경우에 HelloRetryRequest가 일어나지 않는 이유와, 클라이언트가 이 상황을 오류로 알아차리지 못하는 이유를 설명하라.
{: .prompt-tip }

**풀이:** 하이브리드 key_share 항목은 $2 + 2 + 1{,}216 = 1{,}220$바이트이고(5.1절), 이는 보낸 양의 $1{,}220 / 1{,}738 \approx 0.70$, 즉 약 70%이다. 서버가 고른 `X25519`의 key_share를 클라이언트가 이미 함께 보냈으므로 서버는 그 값으로 곧바로 ServerHello를 만들 수 있고, HelloRetryRequest는 필요 없다. 받은 양(751바이트)이 X25519만 제안한 접속(752바이트)과 거의 같은 것도 이 때문이다. 클라이언트가 알아차리지 못하는 것은, 서버가 클라이언트의 제안 목록 안에서 정상적으로 그룹을 골랐기 때문이다. 공격자가 끼어든 다운그레이드가 아니므로 전사본 서명의 검증(정리 12.2)도 성공하며, 이것이 정의 12.7의 조용한 누락이다. 바이트로 보면 하이브리드의 비용은 치렀지만 양자내성 보호는 얻지 못한 셈이다.

## 실습 연습

> **연습 12.4** 예제 12.2와 같은 방법으로 Kali가 `SecP384r1MLKEM1024` 하나만 제안하는 접속을 캡처하라. 이어서 서버의 `ssl_ecdh_curve`를 `X25519MLKEM768:SecP384r1MLKEM1024:X25519`로 바꾸고 같은 접속을 다시 캡처한 뒤, 두 결과를 비교하라. 확인이 끝나면 서버 설정을 되돌린다.
{: .prompt-tip }

**풀이:** 먼저 예제 12.2의 스크립트에서 그룹 이름과 파일 이름만 바꾸어 새 스크립트를 만들고 실행한다.

```bash
# === Kali ===
cd ~/pqc/12
sed -e 's/SecP256r1MLKEM768/SecP384r1MLKEM1024/' -e 's/p256.pcap/p384.pcap/g' capture_p256.sh > capture_p384.sh
bash capture_p384.sh
```

첫 실행의 결과는 예제 12.2와 같은 형태이다. `Negotiated TLS1.3 group: <NULL>`과 `read 7 bytes`가 출력되고, `tshark`에는 ClientHello 한 줄만 보이며 그 key_share 열은 `4589`(`0x11ED`)와 `1665`이다(표 12-2). 서버의 목록에 이 그룹이 없기 때문이다.

이제 서버의 목록에 그룹을 추가한다. 4.2절에서 만든 백업 `pqc.conf.bak`이 남아 있으므로, 끝난 뒤에는 그것으로 되돌린다.

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/12
sudo sed -i 's/ssl_ecdh_curve .*/ssl_ecdh_curve      X25519MLKEM768:SecP384r1MLKEM1024:X25519;/' /etc/nginx/sites-available/pqc
grep ssl_ecdh_curve /etc/nginx/sites-available/pqc
sudo nginx -t && sudo systemctl reload nginx
```

Kali에서 `bash capture_p384.sh`를 다시 실행하면 이번에는 `Negotiated TLS1.3 group: SecP384r1MLKEM1024`가 출력되고, `tshark`에는 두 줄이 보인다. ClientHello 줄의 key_share는 `4589`와 `1665`, ServerHello 줄의 key_share도 `4589`와 `1665`이다. ServerHello의 메시지 길이는 다음과 같이 예측할 수 있다. 5.1절의 고전 ServerHello는 118바이트였고 그 key_share 값은 32바이트였으므로, 값만 1,665바이트로 바꾸면 $118 - 32 + 1{,}665 = 1{,}751$바이트이다. 같은 계산을 5.1절의 하이브리드 ServerHello에 적용하면 $118 - 32 + 1{,}120 = 1{,}206$바이트로 실측과 일치한다. TLS 1.3의 ServerHello에서 그룹에 따라 달라지는 부분은 key_share의 값뿐이기 때문이다.

확인이 끝나면 원래 설정으로 되돌린다.

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/12
sudo cp pqc.conf.bak /etc/nginx/sites-available/pqc
grep ssl_ecdh_curve /etc/nginx/sites-available/pqc
sudo nginx -t && sudo systemctl reload nginx
```

`grep`의 출력이 `ssl_ecdh_curve      X25519MLKEM768:X25519;`이면 되돌린 것이다. 이 연습은 서버 목록에 그룹을 더하는 것(설정 층위)만으로 새 그룹이 쓰이기 시작하며, 그 사실은 패킷의 ServerHello(사용 층위)로 확인된다는 것을 보여 준다.

> **연습 12.5** 6.2절의 `ssh_kex.sh`를 고쳐, Kali 클라이언트가 키 설정 방식으로 `sntrup761x25519-sha512`(`@openssh.com`이 붙지 않은 새 이름) 하나만 제안하게 하라. 두 서버에서 각각 어떤 결과가 나올지 표 12-3과 6.2절·6.3절의 결과로 예측한 뒤 실행하여 확인하라.
{: .prompt-tip }

**풀이:** `-o KexAlgorithms=` 옵션으로 클라이언트의 제안 목록을 정하고, 협상에 실패했을 때의 메시지도 보이도록 `grep`의 조건에 `Unable to negotiate`를 더한다.

```bash
# === Kali ===
# ssh_kex_name.sh : offer only the new name of the sntrup761 hybrid and see which server accepts it
for h in 192.168.0.31 192.168.0.30; do
  echo "== $h"
  ssh -v -o BatchMode=yes -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
      -o KexAlgorithms=sntrup761x25519-sha512 test@$h true 2>&1 \
      | grep -E "kex: algorithm:|^\*\*|Unable to negotiate"
done
```

```bash
# === Kali ===
cd ~/pqc/12
nano ssh_kex_name.sh     # paste the script above
bash ssh_kex_name.sh
```

예측과 결과는 다음과 같다.

- **192.168.0.31(OpenSSH 10.2)**: 6.2절의 `sshd -T` 목록에 `sntrup761x25519-sha512`가 들어 있으므로 `debug1: kex: algorithm: sntrup761x25519-sha512`로 협상된다. 양자내성 하이브리드이므로 6.3절의 경고(`**`로 시작하는 줄)는 나오지 않는다.
- **192.168.0.30(OpenSSH 9.6)**: 6.2절과 6.3절에서 이 서버는 같은 방식을 예전 이름 `sntrup761x25519-sha512@openssh.com`으로만 협상하였다. SSH는 방식을 이름으로 비교하므로, 수학적으로 같은 방식이라도 이름이 다르면 공통 방식이 없는 것으로 본다. 따라서 협상 결과가 없음을 뜻하는 `debug1: kex: algorithm: (no match)` 줄에 이어 `Unable to negotiate with 192.168.0.30 port 22: no matching key exchange method found.`로 시작하는 줄이 출력되고 접속이 끝난다. 그 줄의 `Their offer:` 뒤에는 서버가 제안한 목록이 나오며, 그 안에서 sntrup761은 `@openssh.com`이 붙은 예전 이름으로만 들어 있다.

이 연습은 인벤토리와 설정 점검에서 알고리즘의 **이름**도 확인 대상이라는 것을 보여 준다. 클라이언트 설정을 새 이름으로만 정리하면 구형 서버와의 접속이 끊기고, 반대로 예전 이름만 남기면 표준 이름을 쓰는 새 장비와 맞지 않을 수 있다.

## 응용 연습

> **연습 12.6** 어느 기관에 nginx 웹 서버 30대가 있고, 모두 몇 해 전에 만든 공통 설정 파일에서 `ssl_ecdh_curve X25519:prime256v1;`을 물려받았다. 서버는 모두 OpenSSL 3.5 이상으로 올렸지만, 업무용 단말 일부는 아직 OpenSSL 3.0 기반이다. 이 기관의 하이브리드 전환 담당자로서 (1) 설정을 어떻게 바꿀지, (2) 무엇을 근거로 전환 완료를 판정할지, (3) 조용한 누락이 다시 생기지 않게 하려면 무엇을 상시 점검할지를 표 12-4의 세 층위에 맞추어 계획하라.
{: .prompt-tip }

**풀이 방향:**

- **(1) 설정.** 공통 설정 파일을 `ssl_ecdh_curve X25519MLKEM768:X25519;`로 바꾸거나 지시어를 지워 OpenSSL 기본값을 따르게 한다(4.3절). 첫 그룹을 하이브리드로 두어 최신 클라이언트가 하이브리드로 연결되게 하고, `X25519`를 남겨 OpenSSL 3.0 단말의 접속을 유지한다(3.3절). 고전 그룹을 지금 빼면 구형 단말이 접속하지 못하고, 남겨 두면 그 단말의 연결은 HNDL에 노출되므로, 이 결정은 구형 단말의 교체 일정과 함께 내려야 한다.
- **(2) 완료 판정.** `nginx -t`는 문법만 검사하므로 근거가 될 수 없다(4.2절). 서버마다 지원(`openssl list -tls-groups`), 설정(`sudo nginx -T`에서 `ssl_ecdh_curve` 확인), 사용(최신 클라이언트로 접속했을 때 `Negotiated TLS1.3 group: X25519MLKEM768`, 필요하면 패킷의 key_share 1,216바이트와 1,120바이트)을 확인하고, 30대 모두의 '사용' 층위 결과를 기록했을 때 완료로 판정한다.
- **(3) 상시 점검.** 조용한 누락은 경고가 없으므로(정의 12.7), '사용' 층위를 주기적으로 재는 장치가 필요하다. 예를 들어 정해진 클라이언트로 모든 서버에 접속하여 협상된 그룹을 기록하는 점검(3.2절 `kali_tls.sh`의 방식)을 정기적으로 실행하고, 하이브리드가 아닌 결과가 나오면 알린다. 또 서버의 접속 기록에 협상된 그룹을 남기면 고전 그룹으로 연결되는 클라이언트의 비율을 추적하여 남은 구형 단말을 찾을 수 있다. 설정 변경 절차에 '사용 층위 검증'을 필수 단계로 넣는 것도 방법이다.
- **평가 기준.** 세 층위를 구분하였는가, `nginx -t`나 설정 파일만으로 완료를 판정하지 않았는가, 하위 호환과 HNDL 노출 사이의 균형을 설명하였는가.

---

# 심화 문제

> **문제 1.** `SecP384r1MLKEM1024` 그룹으로 협상할 때 클라이언트와 서버가 주고받는 key_share의 합계는 `X25519` 단독의 몇 배인가? 또한 이 그룹의 공유 비밀이 80바이트인 이유를 설명하라.
{: .prompt-tip }

**풀이 방향:** 표 12-2에서 클라이언트와 서버가 각각 1,665바이트이므로 합계 3,330바이트이고, `X25519` 단독(32 + 32 = 64바이트)의 약 52배이다. 공유 비밀은 P-384 ECDH의 결과 48바이트(좌표 하나의 길이)와 ML-KEM-1024의 공유 비밀 32바이트를 이어 붙인 것이다.

> **문제 2.** 정리 12.1에서 공격자가 $H$에 $2^{80}$번 질의할 수 있고, X25519는 완전히 깨졌으며, ML-KEM-768의 공유 비밀을 한 번에 맞힐 확률이 $2^{-128}$ 이하라고 하자. 공격자의 구별 우위의 상한을 구하고, 이 상한이 X25519의 안전성과 무관한 이유를 설명하라.
{: .prompt-tip }

**풀이 방향:** 상한은 $2^{80} \times 2^{-128} = 2^{-48}$이다. 증명의 (나)에서 질의가 $x^{\ast}$와 같으려면 안전한 쪽 비밀 $s_i$를 반드시 맞혀야 한다(필요조건). 다른 쪽 비밀이 공개되어 있으면 그 부분은 쉽게 채울 수 있지만, 그래도 질의 하나가 성공할 확률은 $s_i$를 맞힐 확률 $\varepsilon$ 이하로 남는다.

---

# 핵심 용어

| 용어 | 영문 | 뜻 |
|---|---|---|
| 하이브리드 키 설정 | hybrid key establishment | 여러 키 설정 방식을 함께 수행하고 공유 비밀을 결합하는 방식(정의 12.1) |
| PQ/T 하이브리드 | PQ/T hybrid | 양자내성 방식과 고전 방식을 결합한 하이브리드(정의 12.1) |
| PQ/PQ 하이브리드 | PQ/PQ hybrid | 양자내성 방식끼리 결합한 하이브리드(정의 12.1) |
| Hybrid-AND | Hybrid-AND | 모든 구성 요소를 수행하여 결합하는 방식(정의 12.2) |
| Hybrid-OR | Hybrid-OR | 협상으로 하나만 골라 쓰는 방식(정의 12.3) |
| 결합기 | combiner | 여러 공유 비밀로부터 하나의 키를 만드는 함수(정의 12.4) |
| 연결 결합기 | concatenation combiner | 공유 비밀을 이어 붙여 KDF에 넣는 결합기(정의 12.4, 정리 12.1) |
| 랜덤 오라클 | random oracle | 질의마다 독립인 균등 난수를 돌려주는 이상화된 해시 함수 모형(07편 2.1절) |
| 합집합 한계 | union bound | 여러 사건 가운데 하나라도 일어날 확률은 각 확률의 합 이하라는 부등식(정리 12.1) |
| 의사 난수 함수 / dual-PRF | pseudorandom function / dual-PRF | 키를 모르면 무작위 함수와 구별되지 않는 함수 / 두 입력 중 어느 쪽이 비밀이어도 PRF인 함수 |
| 전사본 해시 | transcript hash | 핸드셰이크에서 주고받은 메시지 전체의 해시 |
| 그룹 | named group | TLS 1.3에서 키 설정 방식을 가리키는 이름과 번호 |
| supported_groups / key_share | supported_groups / key_share | 지원 그룹 목록과 미리 보내는 키 설정 값을 담는 확장(정의 12.5) |
| EUF-CMA | existential unforgeability under chosen-message attack | 서명을 받아 본 뒤에도 새 메시지의 서명을 위조할 수 없는 안전성(정리 12.2) |
| CertificateVerify | CertificateVerify | 서버가 핸드셰이크 전사본 해시에 서명하여 보내는 TLS 1.3 메시지(정리 12.2) |
| HelloRetryRequest | HelloRetryRequest | 서버가 다른 그룹의 key_share를 다시 요구하는 메시지 |
| 다운그레이드 공격 | downgrade attack | 협상에 개입하여 더 약한 방식을 쓰게 만드는 공격(정의 12.6, 정리 12.2) |
| 조용한 누락 | silent omission | 설정 때문에 양자내성 그룹이 빠져도 오류·경고가 없는 현상(정의 12.7, 이 강의의 용어) |
| Streamlined NTRU Prime | Streamlined NTRU Prime (sntrup761) | OpenSSH가 2022년부터 쓴 NIST 비표준 격자 기반 KEM |

# 참고문헌

1. E. Rescorla, *RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3*, IETF, 2018.
2. IETF, *RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3*, 2026.
3. IETF, *RFC 10042: Post-Quantum/Traditional Hybrid Key Exchange with the Module-Lattice-Based Key-Encapsulation Mechanism for Use in SSH*, 2026.
4. H. Krawczyk, P. Eronen, *RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)*, IETF, 2010.
5. NIST, *SP 800-227: Recommendations for Key-Encapsulation Mechanisms*, 2025.
6. NIST, *FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard*, 2024.
7. F. Giacon, F. Heuer, B. Poettering, "KEM Combiners," *PKC 2018*, LNCS 10769, 2018.
8. N. Bindel, J. Brendel, M. Fischlin, B. Goncalves, D. Stebila, "Hybrid Key Encapsulation Mechanisms and Authenticated Key Exchange," *PQCrypto 2019*, LNCS 11505, 2019.
9. D. Stebila, S. Fluhrer, S. Gueron, *Hybrid key exchange in TLS 1.3*, IETF Internet-Draft (draft-ietf-tls-hybrid-design).
10. NIST, *SP 800-56C Rev. 2: Recommendation for Key-Derivation Methods in Key-Establishment Schemes*, 2020.
11. 국가정보원·국가보안기술연구소, 「암호 안전성 기준」·「PQC 전환 가이드북」(초안), 2026.
12. nginx, *Module ngx_http_ssl_module* (`ssl_ecdh_curve` 지시어) 문서.
13. OpenSSH, *Release Notes* 9.0(2022), 9.9(2024), 10.0(2025), 10.1(2025).
