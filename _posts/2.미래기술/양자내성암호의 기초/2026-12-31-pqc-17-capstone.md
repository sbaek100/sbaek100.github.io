---
title: "[양자내성암호의 기초] 17. 종합 과제: 우리 기관의 양자내성암호 전환"
date: 2026-12-31 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - 전환
  - 종합 과제
  - 이중 인증서
  - ML-DSA
  - 하이브리드 TLS
math: true
mermaid: false
---

> 이 편은 강의의 마지막 편이다. 지금까지 배운 것을 하나의 시스템에 처음부터 끝까지 적용한다. 대상은 실습 기관이 새로 인수한 학사 포털 `portal.lab`이다. 네트워크에서 점검하고(14편), 인벤토리와 CBOM에 올리고(14편), 우선순위와 정책 판정을 내린 뒤(15·16편), 하이브리드 키 설정과 ML-DSA 인증서로 전환하고(12·13편), 검증·전환·롤백을 거쳐(15편), 결과를 다시 평가하고 보고서를 쓴다. 이론으로는 키 설정과 서명의 전환 기한이 왜 다른지, 그리고 이중 인증서의 인증 강도가 왜 서버가 아니라 클라이언트에서 정해지는지를 증명하고, 두 번째 성질은 '양자 컴퓨터가 고전 CA 키를 알아낸 날'을 흉내 낸 실험으로 확인한다.
{: .prompt-info }

## 학습 목표

이 편을 마치면 다음을 할 수 있다.

1. 하나의 시스템에 대해 점검 → 인벤토리·CBOM → 우선순위·정책 판정 → 설계·구축 → 검증·전환·롤백 → 재평가·보고의 여섯 단계를 수행하고 단계마다 산출물을 남길 수 있다.
2. 시스템의 전환 상태(미전환·부분 전환·전환 완료)를 정의에 따라 판정하고, 남은 작업의 종료 조건을 측정 가능한 형태로 쓸 수 있다.
3. 키 설정과 서명의 전환 기한이 다른 이유를 증명하고, 그 결과를 국가 정책의 일정과 연결하여 설명할 수 있다.
4. 이중 인증서 구성에서 인증의 안전성이 클라이언트의 신뢰 앵커와 수락 정책으로 정해진다는 것을 증명하고 실험으로 확인할 수 있다.
5. 전환 결과를 경영진 보고 7항목으로 정리하고, 같은 절차를 자신이 맡은 시스템에 적용하는 과제 계획을 세울 수 있다.

---

## 0. 실습 환경

이 편은 실습 가상 머신 세 대를 모두 쓴다. 역할은 표 17-1과 같다.

**표 17-1.** 종합 과제의 실습 구성

| 호스트 | 주소 | 이 편에서의 역할 |
|---|---|---|
| Kali Linux (OpenSSL 3.6) | `192.168.0.10` | 점검·분석·사용자 클라이언트, 공격 실험의 피해자 |
| Ubuntu 26.04 (OpenSSL 3.5, nginx 1.28) | `192.168.0.31` | 양자내성 프런트, 기관 인증 기관(CA), 공격 실험의 가짜 서버 |
| Ubuntu 24.04 (OpenSSL 3.0, nginx 1.24) | `192.168.0.30` | 과제 대상 `portal.lab`(레거시), 구형 클라이언트 |

세 장비에 이 편의 실습 폴더를 만든다. 이름이 붙은 스크립트(둘째 줄이 `# 이름.sh : 설명`인 블록)는 해당 장비의 `~/pqc/17`에서 `nano 이름.sh`로 저장한 뒤 `bash 이름.sh`로 실행하며, 바로 뒤의 출력 블록이 그 실행 결과이다. 새 터미널을 열었다면 먼저 `cd ~/pqc/17`로 이동한다.

```bash
# === Ubuntu 26.04 / Ubuntu 24.04 / Kali ===
mkdir -p ~/pqc/17 && cd ~/pqc/17
```

과제의 출발점을 만든다. Ubuntu 24.04에 학사 포털 `portal.lab`을 올린다. 14편에서 만든 `legacy.lab`과 같은 전형적인 레거시 구성(RSA-2048 자체 서명 인증서, OpenSSL 3.0의 기본 TLS 설정)이며, 같은 nginx에 이름 기반 가상 서버로 추가된다. 이 시스템에는 학생의 성적·학적·개인정보가 오가며, 보호 필요기간은 10년 이상이라고 가정한다.

```bash
# === Ubuntu 24.04 ===
# portal_setup.sh : the system to transition - a student portal on the legacy server (RSA-2048, OpenSSL 3.0)
sudo mkdir -p /etc/nginx/portal /var/www/portal
sudo openssl req -x509 -newkey rsa:2048 -noenc -days 365 -subj "/CN=portal.lab" \
  -addext "subjectAltName=DNS:portal.lab,IP:192.168.0.30" \
  -keyout /etc/nginx/portal/key.pem -out /etc/nginx/portal/cert.pem 2>/dev/null
echo "<h1>Student Portal</h1><p>grades, enrollment, personal data</p>" | sudo tee /var/www/portal/index.html > /dev/null
sudo tee /etc/nginx/sites-available/portal > /dev/null <<'CONF'
server {
    listen 443 ssl;
    server_name portal.lab;
    ssl_certificate     /etc/nginx/portal/cert.pem;
    ssl_certificate_key /etc/nginx/portal/key.pem;
    root /var/www/portal;
}
CONF
sudo ln -sf /etc/nginx/sites-available/portal /etc/nginx/sites-enabled/portal
sudo nginx -t 2>&1 | tail -1
sudo nginx -t -q && sudo systemctl reload-or-restart nginx
```

```text
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

과제를 진행하는 동안 Kali의 `~/pqc/17`에 모든 산출물을 모은다. 14~16편의 파일(`~/pqc/14`, `~/pqc/15`, `~/pqc/16`)을 그대로 가져다 쓰므로 지우지 않았어야 한다.

---

# 1. [이론] 전환 과정의 종합

## 1.1 여섯 단계와 산출물

15편에서 본 두 가이드의 6단계 절차를 한 시스템 단위로 다시 쓰면 그림 17-1과 같다. 각 단계는 다음 단계의 근거가 되는 산출물을 남긴다. 점검 기록이 없으면 인벤토리를 믿을 수 없고, 인벤토리가 없으면 우선순위를 매길 수 없으며, 검증 기록이 없으면 '전환하였다'는 보고를 믿을 수 없다. 마지막 재평가의 결과는 다음 반복의 입력이 된다.

![종합 과제의 여섯 단계와 각 단계를 받치는 강의. 1 점검(네트워크에서 보기, 14편), 2 인벤토리·CBOM(행 추가·노출 경로, 14편), 3 우선순위·정책(점수·매트릭스·판정, 15·16편), 4 설계·구축(프런트·이중 인증서, 12·13·15편), 5 검증·전환·롤백(실측·로그·리허설, 15편), 6 재평가·보고(인벤토리 갱신·7항목, 15·16편). 재평가 결과가 다음 반복의 입력이 된다(남은 행에서 다음 우선순위로). 각 단계의 산출물은 1 점검 기록(프로토콜·그룹·인증서·지문), 2 inventory.csv와 cbom.json과 노출 경로, 3 우선순위 표와 정책 판정 표, 4 기관 CA 두 체인(ML-DSA-65·ECDSA)과 프런트 설정, 5 검증 기록과 하이브리드 비율과 롤백 리허설 기록, 6 갱신된 인벤토리·CBOM과 남은 작업과 종료 조건과 경영진 보고 7항목이다. 산출물이 다음 단계의 근거가 되므로 어느 단계도 말로만 끝내지 않는다.](/assets/img/posts/2026-12-31-pqc-17-process.svg){: width="860" height="400" }
_그림 17-1. 종합 과제의 여섯 단계와 산출물_

## 1.2 전환 상태의 판정

과제의 끝에서 "이 시스템은 전환되었는가?"라는 질문에 답해야 한다. 15편은 조직 단위의 **전환 성숙도**(정의 15.5)를 다루었고, 16편은 정책 판정을 시스템이 아니라 **사용 지점(행) 단위**로 해야 한다고 하였다. 여기서는 한 시스템의 상태를 사용 지점 단위로 정의한다.

> **정의 17.1 (시스템의 전환 상태)** 어떤 시스템이 보호하는 데이터에서 출발하여, 그 데이터가 거치는 모든 통신 구간·저장 지점과 그 시스템을 인증하는 모든 신뢰 경로를 생각하자. 각 구간·저장 지점의 키 설정(저장 데이터의 경우 키 래핑. 협상될 수 있는 방식마다 하나씩이며 폴백을 포함한다)과 각 신뢰 경로의 서명을 그 시스템의 **사용 지점**이라 하며, 각 사용 지점은 양자내성(하이브리드-AND 포함)이거나 양자 취약하다. 양자내성 사용 지점이 하나도 없는 시스템은 **미전환**, 양자내성 사용 지점과 양자 취약 사용 지점이 함께 있는 시스템은 **부분 전환**, 양자 취약 사용 지점이 하나도 없는 시스템은 **전환 완료** 상태라 한다. 부분 전환 시스템의 각 양자 취약 사용 지점에는 그것을 없애도 되는 측정 가능한 **종료 조건**(예: 구형 클라이언트 비율이 1% 미만)과 정책상 시점을 함께 기록한다.

세 상태는 사용 지점이 하나 이상인 모든 시스템을 빠짐없이, 겹치지 않게 나눈다. 이 정의의 '전환 완료'는 한 시스템의 상태이며, 정의 15.5에서 조직의 성숙도 단계로 쓴 '전환 완료'(기존 시스템의 격리까지 포함하는 조직 전체의 단계)와는 구별해야 한다.

사용 지점을 셀 때 빠뜨리기 쉬운 것이 세 가지 있다. 첫째, 평소에 거의 쓰이지 않는 **폴백**도 사용 지점이다. 하이브리드를 지원하는 클라이언트는 CRQC 이전에는 폴백으로 끌어내릴 수 없지만(12편 정리 12.2), 구형 클라이언트는 실제로 폴백을 쓰므로 그 통신은 HNDL에 노출되고, CRQC 이후에는 서명 위조로 다운그레이드까지 가능해진다. 둘째, 프런트 뒤의 **내부 구간**과, 프런트를 거치지 않고 원래 서버에 닿는 **직접 경로**도 사용 지점이다. 셋째, 서명은 서버가 내놓는 인증서만이 아니라 **클라이언트가 신뢰하는 앵커**까지 포함한다. 그 이유는 5.3절의 성질 17.2에서 증명한다. 프런트를 둔 시스템의 주요 사용 지점을 표시하면 그림 17-2와 같다.

![시스템의 사용 지점과 세 가지 전환 상태. 새 클라이언트는 프런트에 하이브리드 키 설정으로(1), 구형 클라이언트는 고전 키 설정으로 폴백하여(2) 접속하고, 프런트는 내부 구간(3)으로 원래 서버에 닿는다. 프런트를 거치지 않고 원래 서버에 닿는 직접 경로(4), 서버가 내놓는 인증서의 서명(5), 각 클라이언트가 신뢰하는 앵커(6)도 사용 지점이며, 저장 데이터가 있으면 그 키 래핑도 사용 지점이다. 양자내성 사용 지점이 0개이면 미전환, 섞여 있으면 부분 전환(취약 지점마다 종료 조건과 시점 기록), 양자 취약 사용 지점이 0개이면 전환 완료이다.](/assets/img/posts/2026-12-31-pqc-17-usage-points.svg){: width="860" height="450" }
_그림 17-2. 시스템의 사용 지점과 세 가지 전환 상태(정의 17.1)_

---

# 2. [체험] 1단계 점검 (Kali)

14편의 방법으로 `portal.lab`을 네트워크에서 본다. 기본 클라이언트로 접속했을 때의 프로토콜·키 설정 그룹·서명, 하이브리드 그룹만 제시했을 때의 반응, TLS 1.2 클라이언트의 접속 가능 여부, 인증서의 공개키와 서명 알고리즘, 인증서 지문(fingerprint)과 첫 페이지의 해시를 기록한다. 지문은 4단계에서 프런트가 이 인증서를 신뢰 앵커로 받아 올 때 대조하는 데 쓰고, 페이지 해시는 전환 뒤에 같은 내용이 나오는지 확인하는 데 쓴다.

```bash
# === Kali ===
# inspect17.sh : step 1 - look at portal.lab from the network, the way lecture 14 did
P=192.168.0.30
mkdir -p ~/pqc/17 && cd ~/pqc/17
echo "### default client (OpenSSL $(openssl version | cut -d' ' -f2))"
echo | openssl s_client -connect $P:443 -servername portal.lab -brief 2>&1 |
  grep -E 'Protocol version|Peer certificate|Signature type|Negotiated TLS1.3 group|Peer Temp Key'
echo "### client offers the hybrid group only"
echo | openssl s_client -connect $P:443 -servername portal.lab -groups X25519MLKEM768 -brief 2>&1 |
  grep -oE 'Negotiated TLS1.3 group.*|alert handshake failure' | sort -u
echo "### client speaks TLS 1.2 only"
echo | openssl s_client -connect $P:443 -servername portal.lab -tls1_2 -brief 2>&1 |
  grep -E 'Protocol version|Peer Temp Key'
echo "### certificate"
echo | openssl s_client -connect $P:443 -servername portal.lab 2>/dev/null | openssl x509 -noout -subject -enddate -ext subjectAltName |
  sed 's/^ *//'
echo | openssl s_client -connect $P:443 -servername portal.lab 2>/dev/null | openssl x509 -noout -text |
  grep -E 'Public-Key|Signature Algorithm' | sed 's/^ *//' | sort -u
echo | openssl s_client -connect $P:443 -servername portal.lab 2>/dev/null | openssl x509 -noout -fingerprint -sha256
echo "page sha256: $(curl -sk --resolve portal.lab:443:$P https://portal.lab/ | sha256sum | cut -c1-16)"
```

```text
### default client (OpenSSL 3.6.2)
Protocol version: TLSv1.3
Peer certificate: CN=portal.lab
Signature type: rsa_pss_rsae_sha256
Peer Temp Key: X25519, 253 bits
### client offers the hybrid group only
alert handshake failure
### client speaks TLS 1.2 only
Protocol version: TLSv1.2
Peer Temp Key: X25519, 253 bits
### certificate
subject=CN=portal.lab
notAfter=Dec 13 13:33:41 2027 GMT
X509v3 Subject Alternative Name:
DNS:portal.lab, IP Address:192.168.0.30
Public-Key: (2048 bit)
Signature Algorithm: sha256WithRSAEncryption
sha256 Fingerprint=A6:D3:75:13:E6:E6:3D:FA:57:05:4E:A7:5A:70:A5:57:E2:20:E2:15:E8:9E:C8:1A:0E:3B:B4:6B:83:CC:49:61
page sha256: 476240adf3a21ab7
```

읽는 법은 다음과 같다. 키 설정은 X25519, 서버 인증은 RSA-2048 인증서의 RSA-PSS 서명이다. 하이브리드 그룹만 제시하면 `alert handshake failure`로 연결이 끊긴다. 서버의 OpenSSL 3.0이 ML-KEM을 모르기 때문이다(00편의 '지원' 층위에서 이미 탈락). TLS 1.2 클라이언트도 접속할 수 있으며 이때도 X25519로 키를 설정한다. 양자내성 사용 지점이 하나도 없으므로 이 시스템은 정의 17.1의 **미전환** 상태이다.

위의 지문은 네트워크로 받은 인증서에서 계산한 값이다. 점검하는 순간 누군가 중간에 끼어 있었다면 이 값도 믿을 수 없으므로, 대조의 기준으로 쓰려면 네트워크 밖의 경로로 한 번 확인해 두어야 한다. 실습에서는 서버 관리자가 서버에서 직접 읽은 값을 받는다.

```bash
# === Ubuntu 24.04 ===
# fp24.sh : the legacy certificate's fingerprint, read on the server itself (an out-of-band reference)
openssl x509 -in /etc/nginx/portal/cert.pem -noout -fingerprint -sha256
```

```text
sha256 Fingerprint=A6:D3:75:13:E6:E6:3D:FA:57:05:4E:A7:5A:70:A5:57:E2:20:E2:15:E8:9E:C8:1A:0E:3B:B4:6B:83:CC:49:61
```

두 값이 같으므로 이 지문을 4단계의 기준으로 쓴다.

---

# 3. [체험] 2단계 인벤토리와 CBOM (Kali)

점검 결과를 인벤토리 세 행(`U1`~`U3`)으로 기록하고, 포털이 다루는 데이터(`student-records`, 보호 필요기간 10년)를 데이터 목록에 올린다. 14편의 판정 스크립트, 의존 그래프, CBOM 생성기를 15편까지의 인벤토리(17행)와 함께 다시 실행한다. 6단계에서 CBOM을 비교할 수 있도록, CBOM의 구성 요소와 알고리즘을 세는 짧은 스크립트(`cbom_sum.py`)도 함께 만든다.

```bash
# === Kali ===
# inv17.sh : step 2 - add portal.lab to the inventory, rebuild the CBOM, find the exposure paths
cd ~/pqc/17
cp ~/pqc/15/inventory.csv ~/pqc/15/data.csv ~/pqc/15/classify.py ~/pqc/15/depgraph.py .
cp ~/pqc/14/make_cbom.py ~/pqc/14/check_cbom.py .
cat >> inventory.csv <<'CSV'
U1,portal,transport,TLS 1.3,X25519,key-establishment,scan
U2,portal,transport,TLS 1.2,X25519,key-establishment,scan
U3,portal,pki,X.509,RSA-2048,signature,scan
CSV
echo "student-records,10,portal" >> data.csv
. ~/pqc/14/venv/bin/activate
python3 classify.py | grep -E '^U|quantum-vulnerable:'
python3 depgraph.py | sed -n '/^student-records/,/^$/p'
cat > cbom_sum.py <<'PY'
import json
c = json.load(open("cbom.json"))["components"]
alg = [x for x in c if x.get("cryptoProperties", {}).get("assetType") == "algorithm"]
pq = sorted(x["name"] for x in alg if x["cryptoProperties"]["algorithmProperties"].get("nistQuantumSecurityLevel", 0) > 0)
print(f"CBOM: {len(c)} components, {len(alg)} algorithms; NIST PQ category >= 1: {', '.join(pq)}")
PY
python3 make_cbom.py > /dev/null && python3 check_cbom.py && python3 cbom_sum.py
```

```text
U1  portal      X25519                   quantum-vulnerable        HNDL (from today)
U2  portal      X25519                   quantum-vulnerable        HNDL (from today)
U3  portal      RSA-2048                 quantum-vulnerable        forgery after CRQC
quantum-vulnerable: 14 of 20 rows
student-records (protection 10y): 3 quantum-vulnerable dependencies
  HNDL    student-records -> portal -> U1:X25519
  HNDL    student-records -> portal -> U2:X25519
  forgery student-records -> portal -> U3:RSA-2048

CycloneDX 1.6 schema: valid
CBOM: 33 components, 12 algorithms; NIST PQ category >= 1: AES-128-CBC, AES-256-GCM, X25519MLKEM768, mlkem768x25519-sha256
```

세 행이 모두 양자 취약으로 판정되었고, 인벤토리 전체에서는 20행 가운데 14행이 양자 취약이다. 의존 그래프는 `student-records`에서 출발하는 노출 경로 세 개를 찾았다. 두 개는 키 설정을 통한 HNDL 경로이고, 하나는 CRQC 이후의 인증서 위조 경로이다. CBOM은 CycloneDX 1.6 스키마 검증을 통과하였다. 요약 줄에 따르면 구성 요소는 33개, 알고리즘은 12개이며, NIST 양자 보안 범주가 매겨진 알고리즘은 대칭 암호 두 개와 하이브리드 키 설정 두 개(TLS의 `X25519MLKEM768`, SSH의 `mlkem768x25519-sha256`)뿐이다. 이 CBOM이 기관의 공식 산출물이 되며, 6단계에서 갱신된 CBOM과 비교한다.

---

# 4. [체험] 3단계 우선순위와 정책 판정 (Kali)

15편의 9개 기준 점수와 위험도×여건 매트릭스, 16편의 정책 판정을 함께 적용한다. 포털의 점수는 다음과 같이 매겼다. ① 데이터 중요도 3(대규모 개인정보), ② 보호 기간 3(10년 이상), ③ 외부 노출 3(인터넷 직접 연결), ④ 파급력 2, ⑤ 기관 간 연계 1(교육 당국과 일부 연계), ⑥ 공급업체 의존성 0(자체 운영), ⑦ 핵심 신뢰 인프라 0, ⑧ 교체 계획 2(3~7년), ⑨ 전환 난이도 1(수개월). 민간 매트릭스로는 위험도 높음(H), 여건 가능(Y)이다.

```bash
# === Kali ===
# prio17.sh : step 3 - where does portal stand? priority score (lecture 15) and policy status (lecture 16)
cd ~/pqc/17
cp ~/pqc/15/priority.py ~/pqc/16/policy.py .
cp ~/pqc/15/lab.csv .
echo "portal,3,3,3,2,1,0,0,2,1,H,Y" >> lab.csv
python3 priority.py lab.csv
echo
head -1 inventory.csv > portal.csv && grep '^U' inventory.csv >> portal.csv
python3 policy.py portal.csv
```

```text
system              c1 ... c9          total  public rank  private matrix
firmware            2 3 2 3 0 1 2 2 2     17  2 priority   keep high + mitigate
web-legacy          3 3 3 2 1 0 0 3 1     16  2 priority   transition first   * c1=c2=3 (HNDL): review
portal              3 3 3 2 1 0 0 2 1     15  2 priority   transition first   * c1=c2=3 (HNDL): review
backup              3 3 1 2 0 2 0 1 2     14  2 priority   keep high + mitigate   * c1=c2=3 (HNDL): review
hr-app              2 2 2 1 0 1 1 3 1     13  3 planned    stepwise
web-pqc             2 2 3 2 1 0 0 1 0     11  3 planned    stepwise
ssh-legacy          2 1 1 2 0 0 0 3 0      9  3 planned    mid/long-term

id  system       algorithm               | KR 2026-30 KR 2031      KR 2036      | US 2031    US 2036
U1  portal       X25519                  | allowed    temp-allowed banned       | deprecated disallowed  # not in KR tables: general rule (112+ bits)
U2  portal       X25519                  | allowed    temp-allowed banned       | deprecated disallowed  # not in KR tables: general rule (112+ bits)
U3  portal       RSA-2048                | allowed    temp-allowed banned       | deprecated disallowed

review by 2031 (KR not plainly allowed): 3 of 3 -> U1 U2 U3
must be gone by 2036 (KR banned/below-min): 3 of 3 -> U1 U2 U3
not acceptable even today: none
```

포털은 15점으로 공공 점수제의 **2순위**이고, 민간 매트릭스로는 **우선 전환**이다. 15편의 보정 규칙(① = ② = 3인데 1순위에 못 미치면 별도 검토, `*`)도 표시되었다. HNDL 위험이 큰 데이터를 다루므로 합산 점수만으로 뒤로 미루어서는 안 된다는 뜻이다(15편 성질 15.1). 정책 판정에서는 세 행 모두 2031년 1월에 한시적 허용이 되고 2036년 1월에 금지된다. 지금 기준을 어긴 행은 없다. 따라서 이 시스템의 전환은 '위반의 시정'이 아니라 '장기 보호 데이터에 대한 선제 조치'이며, 근거는 성질 16.2(정책 기한과 HNDL)이다.

---

# 5. [이론] 4단계 전환 설계

## 5.1 설계 결정

우선순위와 정책 판정을 근거로 표 17-2의 설계를 결정하였다. 결정마다 근거가 된 강의를 함께 적는다. 근거를 남기는 것은 나중에 결정을 다시 검토할 때(예: 표준이나 정책이 바뀌었을 때) 무엇을 다시 확인해야 하는지 알려 주기 때문이다.

**표 17-2.** 포털 전환의 설계 결정과 근거

| 항목 | 결정 | 근거 |
|---|---|---|
| 전환 방식 | 레거시 서버는 그대로 두고 앞에 양자내성 프런트를 세움(하드랩) | 서버 교체는 3~7년 뒤(⑧ = 2). 15편 성질 15.2 |
| 키 설정 | X25519MLKEM768(하이브리드-AND), 폴백 X25519 | 12편 정리 12.1, 16편 판정 '허용◈' |
| 서버 인증 | 기관 CA가 발급한 **ML-DSA-65** 인증서 + 구형 클라이언트와의 호환을 위한 **ECDSA P-256** 인증서(이중 인증서) | 16편 4.4절(ML-DSA-44는 2031년 이후에도 한시적 허용), 13편 정의 13.3. 복합 인증서는 OpenSSL 3.5·3.6 미지원(13편 표 13-4) |
| 개인키 | 레거시 서버의 개인키를 옮기지 않음. 프런트에는 기관 CA가 새로 발급한 서버 키만 둠 | 15편 실습에서는 기존 인증서를 쓰려고 개인키를 복사해야 했다 |
| 내부 구간 | 프런트가 레거시 서버의 인증서를 신뢰 앵커로 검증(`proxy_ssl_verify on`) | 15편 4.9절 |
| 프로토콜 | TLS 1.3만(TLS 1.2 클라이언트는 접속 불가) | 프런트는 기본 서버 `pqc.lab`의 정책을 따른다(15편 4.3절). 영국 NCSC의 권고, 미국 OMB의 요구(16편) |
| 직접 경로 | 레거시 서버의 443번 포트를 프런트에서만 허용(방화벽). 이 편에서는 검증과 롤백 리허설에 필요하므로 열어 두고 남은 작업으로 기록 | 15편 4.9절 |
| 롤백 | 이름(`portal.lab`)이 가리키는 주소를 되돌림 | 15편 4.8절. 롤백은 양자 취약 경로를 되살린다 |

설계한 구성을 그림으로 나타내면 그림 17-3과 같다. 사용자와 프런트 사이의 외부 구간은 하이브리드 키 설정과 이중 인증서로, 프런트와 레거시 서버 사이의 내부 구간은 레거시 서버가 지원하는 방식 그대로 남는다. 그림의 가짜 서버는 7.2절의 공격 실험에서만 쓴다.

![과제 대상 portal.lab의 전환 전후 구성. 전환 전에는 Kali(사용자, portal.lab → .30)가 Ubuntu 24.04 portal.lab(.30, OpenSSL 3.0, RSA-2048)에 TLS 1.3/1.2, X25519, RSA 서명으로 직접 접속한다. 전환 후에는 Kali(portal.lab → .31)가 Ubuntu 26.04 프런트(ML-DSA-65와 ECDSA 이중 인증서)에 X25519MLKEM768로 접속하고, 프런트는 Ubuntu 24.04 portal(.30, 변경 없음)에 X25519로 접속하며 레거시 인증서를 검증한다. Ubuntu 24.04의 구형 클라이언트(OpenSSL 3.0)는 프런트에 X25519와 ECDSA로 접속한다. 공격 실험용 가짜 서버는 26.04의 9443·9444번 포트에 ECDSA CA로 위조한 인증서로 둔다. 서버의 개인키를 옮기지 않고 기관 CA가 새 인증서를 발급하며, 내부 구간은 레거시 인증서 하나를 신뢰 앵커로 검증한다.](/assets/img/posts/2026-12-31-pqc-17-topology.svg){: width="860" height="400" }
_그림 17-3. 포털의 전환 전후 구성_


설계에서 가장 중요한 질문은 두 가지이다. 첫째, 키 설정과 서명 가운데 무엇을 먼저, 언제까지 바꾸어야 하는가? 둘째, 서버에 ML-DSA 인증서를 올리면 서명의 전환은 끝나는가? 두 질문에 차례로 답한다.

## 5.2 키 설정과 서명의 전환 기한

> **[참고] 성질 17.1 (키 설정과 서명의 전환 기한)** CRQC가 등장하는 시점을 $Q$라 하자. 공격자는 언제든 통신을 기록할 수 있고, $Q$ 이후에는 양자 취약한 키 설정을 풀고 양자 취약한 서명을 위조할 수 있으며, $Q$ 전에는 어느 쪽도 할 수 없다고 하자. 또 TLS 연결은 매번 인증서로 인증하는 전체 핸드셰이크이거나, 양자내성 키 설정을 쓴 핸드셰이크에서 만들어진 사전 공유 키(PSK)로 재개한 것이라고 하자.
>
> (가) 시점 $t$에 양자 취약한 키 설정으로 보호한 데이터가 보호 필요기간 $X$ 동안 안전할 필요충분조건은 $t < Q - X$이다. 따라서 키 설정은 $Q - X$ 전에 양자내성(하이브리드-AND 포함)으로 바꾸어야 한다. 한 시스템이 보호 필요기간이 서로 다른 데이터를 함께 다루면 기한은 $Q - \max X$이다.
>
> (나) 실시간 인증(핸드셰이크 중에 서명을 검증하고 그 순간에만 결과를 쓰는 인증)은, 검증 시점 $\tau$에 검증자가 양자 취약한 서명을 수락하고 $\tau \ge Q$이면 깨질 수 있고, $\tau < Q$이면 깨지지 않는다. 따라서 검증자가 양자 취약한 서명의 **수락**을 $Q$ 전에 중단하면 충분하며, 이 기한은 데이터의 보호 필요기간 $X$와 무관하다.
>
> (다) 서명된 객체(펌웨어, 문서, 인증서)가 $Q$ 이후의 시점에도 검증되어야 한다고 하자. 위조된 객체를 막으려면 ① 정당한 객체에 양자내성 서명을 붙이고 ② 검증자가 $Q$ 전에 양자 취약한 서명의 수락을 멈추어야 한다. 서명자가 객체의 진위를 그 객체의 고전 서명으로만 확인할 수 있다면 ①도 $Q$ 전에 끝내야 한다.
>
> **증명.** (가) 16편 성질 16.2 (가)에서 $Q > t + X$가 필요충분조건이었고, 이는 $t < Q - X$와 같다. 데이터가 여럿이면 모든 데이터에 대해 이 조건이 성립해야 하므로 $t < \min_i (Q - X_i) = Q - \max_i X_i$이다.
>
> (나) 실시간 인증을 깨려면 공격자는 검증 시점 $\tau$에 검증자가 수락할 서명을 내놓아야 한다. 서명 대상인 전사본은 매번 새로 생성되는 임시 값을 포함하므로(12편) 서명은 그 순간에 만들어져야 하고, $\tau < Q$이면 가정에 의해 만들 수 없다. 공격자는 자신의 서버 키에 대한 인증서 경로도 위조해야 하는데 이것 역시 $Q$ 전에는 불가능하며, $Q$ 이후 경로의 고전 서명을 받아들이는 것도 여기서 말하는 '수락'에 포함된다(성질 17.2의 $\mathcal{S}^{\mathrm{cert}}_C$). $\tau \ge Q$이고 검증자가 양자 취약한 서명을 수락하면 공격자는 그 서명을 위조할 수 있다. 가정에 의해 재개에 쓰이는 PSK는 양자내성 키 설정에서 나온 것이므로 공격자가 계산할 수 없고, 따라서 서명 없이 인증을 통과하는 길은 없다. 그러므로 공격자가 $\tau$ 이전에 기록해 둔 정보는 새로운 전사본의 서명을 만드는 데 도움이 되지 않는다. 따라서 위험은 오직 '$Q$ 이후의 수락'에서 생긴다.
>
> (다) $Q$ 이후 공격자는 원하는 객체를 만들고 양자 취약한 키로 서명을 위조할 수 있으므로, $Q$ 이후의 검증자가 고전 서명을 수락하면 위조된 객체를 받아들인다. 따라서 ②가 필요하다. ②만 하면 정당한 객체도 거부되므로 ①이 필요하다. 서명자가 객체의 진위를 고전 서명으로만 확인할 수 있다면 $Q$ 이후에는 그 확인 자체를 믿을 수 없으므로 ①을 $Q$ 전에 해야 한다. ①과 ②가 모두 이루어지면 검증자가 수락하는 서명은 양자내성 서명뿐이므로 공격자는 그것을 위조해야 한다. $\blacksquare$
>
> 증명에서 단순화한 것이 세 가지 있다. 첫째, 고전 키 설정으로 만든 재개용 PSK가 있으면, 공격자는 $Q$ 이후 기록해 둔 핸드셰이크에서 그 PSK를 계산하여 서명 없이 서버를 사칭할 수 있다. 이 경우 재개 티켓의 수명(TLS 1.3에서 티켓 하나당 최대 7일이며, 연쇄 재발급하면 더 길어질 수 있다)만큼 키 설정의 상태가 인증에도 영향을 준다. 둘째, 인증서 고정(pinning), 인증서 투명성(CT)의 서명, 폐지 정보(CRL·OCSP)도 고전 서명이면 같은 방식으로 위조될 수 있으므로 (나)의 '수락'에 포함하여 생각해야 한다. 셋째, 검증 키를 바꿀 수 없는 장치(예: 롬에 새긴 펌웨어 검증 키)는 ②를 할 수 없으므로 장치 자체를 $Q$ 전에 교체해야 한다. 미국 CNSA 2.0이 소프트웨어·펌웨어 서명의 양자내성 전용 시점을 가장 이른 시점(2030년까지)으로 정한 것도 같은 맥락으로 볼 수 있다.
{: .prompt-info }

![성질 17.1: 키 설정은 Q − X까지, 실시간 인증은 Q까지 바꾸어야 한다. 시간축에 오늘, Q − X, Q(CRQC)가 있다. 키 설정은 오늘부터 Q − X 사이에 하이브리드로 바꾸어야 하며, Q − X 이후에 보호한 통신은 보호 필요기간 안에 해독된다(HNDL). 실시간 인증(TLS 서명)은 Q 전까지 고전 서명 수락을 끝내면 된다. 키 설정(기밀성)은 지금 기록하고 나중에 해독하는 위협이므로 기한이 Q − X로 보호 필요기간만큼 앞당겨지며, EO 14412는 고가치 시스템의 키 설정을 2030-12-31까지, BSI는 고전 단독 키 설정을 2031년까지만으로 정한다. 서명(인증)은 위조가 CRQC가 생긴 뒤에야 가능하므로 기한이 Q이며 단 검증자 쪽 수락 중단까지 포함한다. EO 14412는 고가치 시스템의 서명을 2031-12-31까지, BSI는 기존 서명을 2035년까지로 정하고 장기 서명 객체는 재서명해야 한다.](/assets/img/posts/2026-12-31-pqc-17-deadlines.svg){: width="860" height="380" }
_그림 17-4. 키 설정과 서명의 전환 기한(성질 17.1)_

성질 17.1은 미국과 독일의 정책 일정이 왜 키 설정을 서명보다 앞에 두는지 설명한다(그림 17-4). 미국 행정명령 14412는 고가치 시스템의 키 설정을 2030년 말, 서명을 2031년 말까지 바꾸게 하고, 독일 BSI는 고전 키 설정의 단독 사용을 2031년까지만 권장하고 서명은 2036년 1월부터 양자내성으로 바꾸게 한다(16편). 한국 기준 초안은 둘 모두에 같은 시점(2031년 1월 한시적 허용, 2036년 1월 금지)을 쓴다. 다만 이것이 서명 전환을 늦게 **시작**해도 된다는 뜻은 아니다. (나)의 기한은 '모든 검증자가 고전 서명의 수락을 멈추는 시점'이고, 그러려면 그 전에 새 루트 인증서를 모든 클라이언트에 배포하고(13편), 인증서를 다시 발급하고, 장기 서명 객체를 다시 서명해야 한다. 서명은 **기한은 늦지만 준비는 길다.** 이 과제가 키 설정과 서명을 한꺼번에 바꾸는 이유이다. 또 포털처럼 보호 필요기간이 10년 이상인 데이터는, $Q$를 2035년 무렵으로만 잡아도 $Q - X$가 이미 지났을 수 있다. 그렇다면 지금의 전환은 앞으로 기록될 통신을 보호할 뿐, 이미 기록된 통신은 되돌릴 수 없다. 늦출수록 손실이 커진다는 뜻이다.

## 5.3 이중 인증서는 무엇을 보장하는가

이중 인증서(13편 정의 13.3)는 구형 클라이언트를 버리지 않고 ML-DSA 인증서를 쓸 수 있게 한다. 그러나 13편 표 13-4에서 보았듯이 이 방식은 연결마다 둘 중 하나를 쓰는 OR 구조이다. 공격자가 어떤 연결을 고를 수 있다면 무엇이 보장되는가?

> **[참고] 성질 17.2 (이중 인증서의 인증 강도)** 클라이언트 $C$가 신뢰하는 앵커의 집합을 $\mathcal{T}_C$, $C$가 경로 검증에서 인증서의 서명으로 실제로 수락하는 알고리즘의 집합을 $\mathcal{S}^{\mathrm{cert}}_C$, 핸드셰이크 서명(CertificateVerify)으로 수락하는 알고리즘의 집합을 $\mathcal{S}^{\mathrm{hs}}_C$라 하자. $C$는 RFC 5280의 경로 검증(서명, 유효기간, 기본 제약 CA:TRUE, 이름)만으로 인증서를 수락한다고 하자. 공격자는 서버와 $C$ 사이에 끼어들 수 있고, 알고리즘 집합 $\mathcal{F}$에 속하는 알고리즘의 서명을 위조할 수 있다고 하자($Q$ 이후라면 $\mathcal{F}$는 모든 고전 서명 알고리즘이다).
>
> (가) $\mathcal{T}_C$에 공개키 알고리즘이 $\mathcal{S}^{\mathrm{cert}}_C \cap \mathcal{F}$에 속하는 앵커가 하나라도 있고 $\mathcal{S}^{\mathrm{hs}}_C$가 비어 있지 않으면, 공격자는 $C$가 수락하는 위조 인증서 경로와 핸드셰이크를 만들 수 있다. 이것은 서버가 어떤 인증서를 갖고 있는지와 무관하다.
>
> (나) 다음 두 조건 가운데 하나가 성립하면, $C$가 수락하는 경로를 위조하는 공격자는 $\mathcal{F}$ 밖의 서명을 하나 이상 위조해야 한다.
> (i) $\mathcal{T}_C$의 모든 앵커와, 그 앵커 아래에서 정당하게 발급된 모든 CA 인증서의 공개키 알고리즘이 $\mathcal{F}$ 밖에 있다.
> (ii) $\mathcal{S}^{\mathrm{cert}}_C \cap \mathcal{F} = \emptyset$이다.
>
> **증명.** (가) 그 앵커의 알고리즘이 $\mathcal{F}$에 속하므로 공격자는 앵커의 서명을 위조할 수 있다. 공격자는 $\mathcal{S}^{\mathrm{hs}}_C$의 알고리즘으로 서버 키 쌍을 직접 만들고, 그 공개키와 대상 이름을 담은 서버 인증서를 만든 뒤 앵커의 서명을 위조하여 붙인다(필요하면 중간 CA 인증서도 같은 방법으로 만든다). 경로의 모든 서명은 앵커의 알고리즘, 즉 $\mathcal{S}^{\mathrm{cert}}_C$의 원소로 만들어지고 앵커가 $\mathcal{T}_C$에 있으므로 경로 검증은 성공한다. 핸드셰이크 서명은 공격자가 자신의 서버 키로 정당하게 만든다. 이 과정에서 정당한 서버의 인증서나 개인키는 전혀 쓰이지 않으므로, 서버가 ML-DSA 인증서를 함께 갖고 있다는 사실은 결과를 바꾸지 못한다.
>
> (나) $C$가 수락한 위조 경로를 앵커에서부터 따라가면, 정당하게 발급되지 않은 인증서가 처음 나타나는 곳이 반드시 있다(위조된 서버 인증서 자체가 정당하지 않으므로). 그 인증서의 서명은 바로 앞의 인증서, 즉 앵커이거나 정당하게 발급된 CA 인증서의 공개키로 검증된다. 공격자는 그 정당한 개인키를 갖고 있지 않으므로 이 서명을 위조해야 한다. (i)이면 그 키의 알고리즘이 $\mathcal{F}$ 밖에 있고, (ii)이면 $C$가 수락한 그 서명의 알고리즘이 $\mathcal{S}^{\mathrm{cert}}_C$에 속하므로 $\mathcal{F}$ 밖에 있다. $\blacksquare$
>
> 이 성질의 결론은 **서명의 전환은 서버가 아니라 클라이언트에서 완료된다**는 것이다. 서버가 ML-DSA 인증서를 내놓는 것은 필요조건일 뿐이다. 클라이언트가 고전 앵커를 신뢰 저장소에서 빼거나(조건 (i), 단 양자내성 앵커 아래에 고전 키를 쓰는 CA가 없어야 한다), 경로 검증에서 고전 서명을 실제로 거부해야(조건 (ii)) 비로소 CRQC 이후의 위조를 막을 수 있다. 핸드셰이크 서명($\mathcal{S}^{\mathrm{hs}}_C$)만 ML-DSA로 제한하는 것으로는 부족하다. 또 클라이언트가 서버에 알리는 서명 알고리즘 목록(`signature_algorithms`, `signature_algorithms_cert` 확장)은 서버의 인증서 선택에 대한 요청이므로, 그 목록을 줄였다고 해서 경로 검증이 고전 서명을 거부한다는 보장은 없다. 평소에 ML-DSA로 접속하던 클라이언트도 고전 앵커를 함께 신뢰하는 한, 공격자가 고른 연결에서는 위조 경로를 받아들인다. 12편 정리 12.2의 다운그레이드 방어(전사본 서명)는 서명 자체를 위조할 수 있는 공격자 앞에서는 도움이 되지 않는다. 고정, CT, 폐지 확인을 추가로 하는 클라이언트라도 그 정보가 고전 서명으로 보호되면 결론은 같다(성질 17.1 아래의 둘째 단순화).
{: .prompt-info }

성질 17.2의 두 경우를 나란히 놓으면 그림 17-5와 같다. 7.2절의 실험은 이 두 경우를 네 클라이언트로 직접 확인한다.

![이중 인증서의 인증 강도는 클라이언트의 신뢰 앵커가 정한다. (가) ECDSA 루트와 ML-DSA 루트를 함께 신뢰하는 클라이언트에 대해, CRQC를 가진 공격자는 ECDSA 루트의 서명을 위조하여 자기 키와 대상 이름을 담은 서버 인증서를 만들고, 경로 검증이 성공하여 클라이언트가 속는다. 서버의 ML-DSA 인증서는 이 공격에 쓰이지 않는다. (나) 신뢰 저장소에 ML-DSA 루트만 두고 그 아래 CA도 ML-DSA 키를 쓰거나(i) 경로 검증에서 고전 서명을 거부하면(ii), 정당한 발급 사슬에서 처음 위조해야 하는 서명이 ML-DSA이므로 CRQC만으로는 위조할 수 없다. 서명의 전환은 서버가 아니라 클라이언트에서 완료되며, signature_algorithms 목록을 줄이거나 핸드셰이크 서명만 ML-DSA로 제한하는 것으로는 부족하다.](/assets/img/posts/2026-12-31-pqc-17-dual-anchor.svg){: width="860" height="430" }
_그림 17-5. 이중 인증서와 클라이언트의 신뢰 앵커(성질 17.2)_

---

# 6. [체험] 4단계 구축 (Ubuntu 26.04)

## 6.1 기관 인증 기관과 두 체인

기관 CA로 `portal.lab`의 체인 두 개를 발급한다. 13편의 `chain.sh`를 호스트 이름과 주소를 받도록 고친 `chain17.sh`를 `~/pqc/17`에 저장한다. 체인마다 루트 CA → 발급 CA → 서버 인증서의 3단계이며, 성질 17.2를 시험할 수 있도록 ML-DSA-65 체인과 ECDSA P-256 체인이 서로 다른 루트를 갖게 한다.

```bash
# === Ubuntu 26.04 ===
# chain17.sh : issue a 3-level chain (root CA -> intermediate CA -> server) for one host and one algorithm
# usage: bash chain17.sh DIR HOST IP "KEYOPTS"
dir=$1; host=$2; ip=$3; mkdir -p $dir && cd $dir
for k in root int leaf; do openssl genpkey $4 -out $k.key 2>/dev/null; done
openssl req -x509 -new -key root.key -out root.crt -days 3650 -subj "/O=Univ Lab/CN=Univ Lab Root CA ($dir)" \
  -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign"
openssl req -new -key int.key -out int.csr -subj "/O=Univ Lab/CN=Univ Lab Issuing CA ($dir)"
openssl x509 -req -in int.csr -CA root.crt -CAkey root.key -out int.crt -days 1825 \
  -extfile <(printf "basicConstraints=critical,CA:TRUE,pathlen:0\nkeyUsage=critical,keyCertSign,cRLSign") 2>/dev/null
openssl req -new -key leaf.key -out leaf.csr -subj "/CN=$host"
openssl x509 -req -in leaf.csr -CA int.crt -CAkey int.key -out leaf.crt -days 365 \
  -extfile <(printf "subjectAltName=DNS:$host,IP:$ip\nextendedKeyUsage=serverAuth\nkeyUsage=critical,digitalSignature") 2>/dev/null
cat leaf.crt int.crt > chain.crt
printf "%-11s " $dir; openssl verify -CAfile root.crt -untrusted int.crt leaf.crt
```

```bash
# === Ubuntu 26.04 ===
# ca17.sh : step 4a - the institution's two chains for portal.lab: ML-DSA-65 (category 3) and ECDSA P-256
#           (lab shortcut: the CAs live on the front; in production the root is offline or in an HSM)
mkdir -p ~/pqc/17 && cd ~/pqc/17
bash chain17.sh mldsa65 portal.lab 192.168.0.31 "-algorithm ML-DSA-65"
bash chain17.sh ecdsa   portal.lab 192.168.0.31 "-algorithm EC -pkeyopt ec_paramgen_curve:P-256"
for n in mldsa65 ecdsa; do
  sudo install -D -m 644 $n/chain.crt /etc/nginx/portal/$n-chain.crt
  sudo install -D -m 600 $n/leaf.key  /etc/nginx/portal/$n.key
  shred -u $n/leaf.key                          # keep exactly one copy of each server key
done
sudo mkdir -p /var/www/html/pqc17
sudo cp mldsa65/root.crt /var/www/html/pqc17/mldsa65-root.crt
sudo cp ecdsa/root.crt   /var/www/html/pqc17/ecdsa-root.crt
for n in mldsa65 ecdsa; do echo "$n root $(openssl x509 -in $n/root.crt -noout -fingerprint -sha256 | cut -d= -f2)"; done
```

```text
mldsa65     leaf.crt: OK
ecdsa       leaf.crt: OK
mldsa65 root 76:DF:6A:4D:FA:85:E0:E1:E8:E9:56:D8:C4:34:87:F2:62:E4:A4:4C:7B:43:98:02:88:54:5C:DF:F3:35:21:27
ecdsa root 1A:47:16:7F:A8:18:2E:AA:29:68:E0:0A:D1:4B:AE:4E:67:E6:90:43:C5:E6:F9:C8:41:41:D3:6A:F1:F0:F1:07
```

두 체인 모두 경로 검증을 통과하였다. 서버 키는 nginx 디렉터리에 한 부만 남기고 작업 디렉터리의 사본은 `shred`로 지웠다. 마지막 두 줄은 두 루트 인증서의 지문으로, 클라이언트가 루트를 받은 뒤 대조할 기준이다. 루트 인증서는 클라이언트가 내려받을 수 있도록 웹 서버의 80번 포트(`/pqc17/`)에 올렸다. 13편에서 말했듯이 실제로는 신뢰 앵커를 관리 도구나 운영체제의 루트 저장소로 배포하고 지문을 다른 경로로 확인해야 한다.

실습에서는 편의를 위해 기관 CA를 프런트 호스트에 두었다. 그러나 인터넷에 노출된 프런트가 침해되면 CA의 개인키까지 넘어가며, 이것은 설계에서 피하려 한 레거시 서버 개인키의 유출보다 훨씬 심각하다. 실제 운영에서는 루트 CA의 개인키를 오프라인 장비나 하드웨어 보안 모듈(HSM)에 두고, 발급 CA는 프런트와 분리된 호스트에서 운영한다.

## 6.2 프런트 구성

프런트 설정에서는 `ssl_certificate`를 두 번 써서 이중 인증서를 구성한다. 내부 구간을 검증할 신뢰 앵커로는 레거시 서버의 인증서(공개 정보)만 네트워크에서 받아 온다. 받아 온 인증서의 지문이 2절에서 서버 자체로 확인한 지문과 같은지 확인하는 것이 중요하다. 같지 않다면 프런트와 레거시 서버 사이에 다른 누군가가 끼어 있다는 뜻이다. 스크립트는 기준 지문 전체를 적어 두고, 받아 온 인증서의 지문이 그와 같을 때에만 설치하며 다르면 멈춘다. 아래 `EXPECTED`의 값은 저자의 실측값이다. 인증서는 `portal_setup.sh`를 실행할 때마다 새로 만들어지므로, **반드시 자신의 `fp24.sh` 출력 값으로 바꾸어 넣어야 한다.** 그대로 두면 스크립트는 `fingerprint mismatch - stop`을 출력하고 멈춘다.

```bash
# === Ubuntu 26.04 ===
# front17.sh : step 4b - the PQ front for portal.lab: dual certificates, verified inner leg, no private key copied
cd ~/pqc/17
# fingerprint read on the legacy server itself (fp24.sh) - paste the full value
EXPECTED="A6:D3:75:13:E6:E6:3D:FA:57:05:4E:A7:5A:70:A5:57:E2:20:E2:15:E8:9E:C8:1A:0E:3B:B4:6B:83:CC:49:61"
echo | openssl s_client -connect 192.168.0.30:443 -servername portal.lab 2>/dev/null | openssl x509 > portal-legacy.crt
GOT=$(openssl x509 -in portal-legacy.crt -noout -fingerprint -sha256 | cut -d= -f2)
if [ "$GOT" != "$EXPECTED" ]; then echo "fingerprint mismatch - stop"; exit 1; fi
echo "fingerprint matches"
sudo install -m 644 portal-legacy.crt /etc/nginx/portal/legacy.crt
sudo tee /etc/nginx/sites-available/proxy-portal > /dev/null <<'CONF'
server {
    listen 443 ssl;
    server_name portal.lab;
    ssl_certificate     /etc/nginx/portal/mldsa65-chain.crt;
    ssl_certificate_key /etc/nginx/portal/mldsa65.key;
    ssl_certificate     /etc/nginx/portal/ecdsa-chain.crt;
    ssl_certificate_key /etc/nginx/portal/ecdsa.key;
    # protocols and groups come from the default server (pqc.lab): TLS 1.3, X25519MLKEM768:X25519
    access_log /var/log/nginx/portal-proxy.log pqtls;
    location / {
        proxy_pass https://192.168.0.30;
        proxy_set_header Host portal.lab;
        proxy_ssl_server_name on;
        proxy_ssl_name portal.lab;
        proxy_ssl_verify on;
        proxy_ssl_trusted_certificate /etc/nginx/portal/legacy.crt;
    }
}
CONF
sudo ln -sf /etc/nginx/sites-available/proxy-portal /etc/nginx/sites-enabled/
sudo nginx -t 2>&1 | tail -1
sudo nginx -t -q && sudo systemctl reload nginx
```

```text
fingerprint matches
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

`fingerprint matches`가 그 확인의 결과이다. 프로토콜과 키 설정 그룹을 적지 않은 것은 15편 4.3절에서 확인한 대로 같은 주소·포트의 가상 서버들이 기본 서버(`pqc.lab`)의 설정을 따르기 때문이다. 설정 파일의 주석에 그 사실을 적어 두었다. 접속 로그 형식 `pqtls`는 15편의 `proxy-legacy` 사이트 설정에서 정의한 것을 그대로 쓴다. 15편의 사이트를 지웠다면 이 형식도 함께 사라져 `nginx -t`가 실패하므로, 그때는 15편 4.2절의 `log_format pqtls …` 줄을 이 설정 파일 맨 앞에 넣는다.

---

# 7. [체험] 5단계 검증·전환·롤백

## 7.1 사용자를 옮기기 전의 검증 (Kali, Ubuntu 24.04)

이름을 옮기기 전에 프런트 주소(`192.168.0.31`)로 직접 접속하여 시험한다. 먼저 루트 인증서 두 개를 받아 지문을 확인한다. 루트를 평문 HTTP로 받으므로, 6.1절의 지문과 대조하지 않으면 중간자가 루트를 바꿔치기할 수 있다. 그런 다음 새 클라이언트, ML-DSA를 쓰지 못하는 클라이언트, TLS 1.2만 쓰는 클라이언트를 차례로 흉내 내고, 레거시 서버와 같은 페이지가 나오는지 확인한다. `-sigalgs`는 클라이언트가 서버에 알리는 서명 알고리즘의 목록이고, `-verify_hostname`은 인증서의 이름이 `portal.lab`과 맞는지도 확인하게 한다(실제 브라우저가 하는 검사이다).

```bash
# === Kali ===
# verify17.sh : step 5a - test the front before moving any client (which key establishment, which certificate?)
cd ~/pqc/17
for n in mldsa65 ecdsa; do
  curl -s -o $n-root.crt http://192.168.0.31/pqc17/$n-root.crt
  echo "$n root $(openssl x509 -in $n-root.crt -noout -fingerprint -sha256 | cut -d= -f2)"   # compare with ca17.sh
done
cat mldsa65-root.crt ecdsa-root.crt > both-roots.crt
F=192.168.0.31
try() {   # $1 label, $2 trusted roots, rest: extra s_client options
  local label=$1 ca=$2; shift 2
  echo "### $label"
  echo | openssl s_client -connect $F:443 -servername portal.lab -CAfile $ca -verify_hostname portal.lab \
         -verify_return_error "$@" 2>&1 | grep -E 'Negotiated TLS1.3 group|Peer signature type|Verification|verify error' | sort -u
}
try "new client, trusts both roots"                        both-roots.crt
try "client advertising ECDSA signatures only, both roots" both-roots.crt -sigalgs ecdsa_secp256r1_sha256
echo "### client speaks TLS 1.2 only"
echo | openssl s_client -connect $F:443 -servername portal.lab -tls1_2 2>&1 | grep -oE 'alert protocol version' | sort -u
echo "### same page as before?"
echo "direct : $(curl -sk --resolve portal.lab:443:192.168.0.30 https://portal.lab/ | sha256sum | cut -c1-16)"
echo "front  : $(curl -s --cacert both-roots.crt --resolve portal.lab:443:$F https://portal.lab/ | sha256sum | cut -c1-16)"
```

```text
mldsa65 root 76:DF:6A:4D:FA:85:E0:E1:E8:E9:56:D8:C4:34:87:F2:62:E4:A4:4C:7B:43:98:02:88:54:5C:DF:F3:35:21:27
ecdsa root 1A:47:16:7F:A8:18:2E:AA:29:68:E0:0A:D1:4B:AE:4E:67:E6:90:43:C5:E6:F9:C8:41:41:D3:6A:F1:F0:F1:07
### new client, trusts both roots
Negotiated TLS1.3 group: X25519MLKEM768
Peer signature type: mldsa65
Verification: OK
### client advertising ECDSA signatures only, both roots
Negotiated TLS1.3 group: X25519MLKEM768
Peer signature type: ecdsa_secp256r1_sha256
Verification: OK
### client speaks TLS 1.2 only
alert protocol version
### same page as before?
direct : 476240adf3a21ab7
front  : 476240adf3a21ab7
```

처음 두 줄의 지문은 6.1절의 출력과 같다. 새 클라이언트는 하이브리드 그룹과 ML-DSA-65 인증서로, ECDSA 서명만 알린 클라이언트는 하이브리드 그룹과 ECDSA 인증서로 접속하였다. nginx 안의 OpenSSL이 클라이언트가 알린 `signature_algorithms` 목록에서 자신이 가진 인증서와 맞는 알고리즘을 찾아 인증서를 고른 것이다. 두 번째 클라이언트는 키 설정으로는 하이브리드를 제시하고 서명 알고리즘 목록만 줄였으므로, ML-DSA를 모르는 클라이언트의 '서명 알고리즘 알림'만 흉내 낸 것이다. 진짜 구형 클라이언트는 아래에서 따로 시험한다. TLS 1.2 클라이언트는 설계대로 접속이 거부되었고, 프런트를 거친 페이지의 해시는 2절의 값과 같다. 이 해시가 같다는 것은 프런트가 내부 구간에서 레거시 서버의 인증서를 검증하는 데(`proxy_ssl_verify on`) 성공하였다는 증거이기도 하다. 검증에 실패하였다면 502 오류가 났을 것이다.

구형 클라이언트는 Ubuntu 24.04의 OpenSSL 3.0으로 시험한다. 이 클라이언트는 ML-KEM도 ML-DSA도 모른다.

```bash
# === Ubuntu 24.04 ===
# old17.sh : step 5b - an old client (OpenSSL 3.0 knows neither ML-KEM nor ML-DSA) through the front
curl -s -o /tmp/ecdsa-root.crt http://192.168.0.31/pqc17/ecdsa-root.crt
echo | openssl s_client -connect 192.168.0.31:443 -servername portal.lab -CAfile /tmp/ecdsa-root.crt -verify_hostname portal.lab -brief 2>&1 |
  grep -E 'Protocol version|Peer certificate|Signature type|Temp Key|Verification'
```

```text
Protocol version: TLSv1.3
Peer certificate: CN = portal.lab
Signature type: ECDSA
Verification: OK
Server Temp Key: X25519, 253 bits
```

구형 클라이언트는 X25519와 ECDSA 인증서로 접속하였다. 구형 클라이언트를 버리지 않았다는 것은, 그만큼의 양자 취약한 사용 지점(X25519 폴백, ECDSA 인증서)이 남았다는 뜻이기도 하다.

## 7.2 [실험] 고전 CA 키가 위조된 날 (Ubuntu 26.04, Kali)

성질 17.2를 실험으로 확인한다. CRQC가 등장하여 ECDSA 발급 CA의 개인키를 알아냈다고 **가정**한다. 실험에서는 양자 컴퓨터 대신 그 개인키를 직접 써서, 공격자가 만들었을 위조 인증서 두 장을 발급하고 가짜 서버에 올린다. 가짜 서버 1(9443번 포트)의 서버 키는 ECDSA이고, 가짜 서버 2(9444번 포트)의 서버 키는 ML-DSA-65이다. 둘 다 탈취한 ECDSA 발급 CA가 서명하였다. 별도의 공격자 서버 대신 Ubuntu 26.04의 두 포트를 가짜 서버로 쓴다. 가짜 서버는 정당한 프런트와 같은 이름(`portal.lab`)을 쓰지만, 정당한 서버의 개인키는 전혀 갖고 있지 않다. 이 실험은 기관의 실제 발급 CA 키로 위조 인증서를 만들므로, 실제 기관에서 훈련할 때에는 운영 CA가 아니라 시험용으로 만들고 버리는 CA를 써야 한다.

```bash
# === Ubuntu 26.04 ===
# rogue17.sh : step 5c (setup) - simulate the day a CRQC recovers the ECDSA issuing CA key: issue two rogue
#              portal.lab certificates with that key and serve them from fake servers (ports 9443, 9444 stand in
#              for the attacker's machine). A real exercise would use a throwaway test CA, not the institution's.
cd ~/pqc/17 && mkdir -p rogue && cd rogue
ext() { printf "subjectAltName=DNS:portal.lab\nextendedKeyUsage=serverAuth\nkeyUsage=critical,digitalSignature"; }
# rogue 1: an ECDSA server key; rogue 2: an ML-DSA-65 server key - both certified by the stolen ECDSA CA key
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out r1.key 2>/dev/null
openssl genpkey -algorithm ML-DSA-65 -out r2.key 2>/dev/null
for r in r1 r2; do
  openssl req -new -key $r.key -out $r.csr -subj "/CN=portal.lab"
  openssl x509 -req -in $r.csr -CA ../ecdsa/int.crt -CAkey ../ecdsa/int.key -out $r.crt -days 30 -extfile <(ext) 2>/dev/null
  cat $r.crt ../ecdsa/int.crt > $r-chain.crt
done
sudo tee /etc/nginx/sites-available/rogue17 > /dev/null <<CONF
server { listen 9443 ssl; server_name portal.lab; root /var/www/html;
         ssl_certificate $PWD/r1-chain.crt; ssl_certificate_key $PWD/r1.key; }
server { listen 9444 ssl; server_name portal.lab; root /var/www/html;
         ssl_certificate $PWD/r2-chain.crt; ssl_certificate_key $PWD/r2.key; }
CONF
sudo ln -sf /etc/nginx/sites-available/rogue17 /etc/nginx/sites-enabled/
sudo nginx -t -q && sudo systemctl reload nginx && echo "rogue servers up (9443: ECDSA leaf, 9444: ML-DSA-65 leaf)"
```

```text
rogue servers up (9443: ECDSA leaf, 9444: ML-DSA-65 leaf)
```

이제 Kali에서 네 종류의 클라이언트로 가짜 서버에 접속한다. A는 두 루트를 모두 신뢰하는 기본 클라이언트, B는 두 루트를 신뢰하고 ECDSA 서명만 알리는 클라이언트, D는 두 루트를 신뢰하고 ML-DSA 서명만 알리는 클라이언트, C는 ML-DSA 루트만 신뢰하는 클라이언트이다. C는 두 가짜 서버에 모두 접속해 본다.

```bash
# === Kali ===
# attack17.sh : step 5c - after the (simulated) ECDSA CA key compromise, which clients accept a rogue server?
cd ~/pqc/17
probe() {   # $1 client, $2 trusted roots, $3 rogue port, rest: extra s_client options
  local name=$1 ca=$2 port=$3; shift 3
  r=$(echo | openssl s_client -connect 192.168.0.31:$port -servername portal.lab -CAfile $ca \
        -verify_hostname portal.lab -verify_return_error "$@" 2>&1 |
      grep -oE 'Verification: OK|verify error:num=[0-9]+:[a-z ]+' | head -1)
  printf "%-2s roots=%-17s rogue=%s -> %s\n" "$name" "$ca" "$port" "${r:-handshake failed}"
}
probe A both-roots.crt    9443
probe B both-roots.crt    9443 -sigalgs ecdsa_secp256r1_sha256
probe C mldsa65-root.crt  9443
probe D both-roots.crt    9444 -sigalgs mldsa65
probe C mldsa65-root.crt  9444
```

```text
A  roots=both-roots.crt    rogue=9443 -> Verification: OK
B  roots=both-roots.crt    rogue=9443 -> Verification: OK
C  roots=mldsa65-root.crt  rogue=9443 -> verify error:num=20:unable to get local issuer certificate
D  roots=both-roots.crt    rogue=9444 -> Verification: OK
C  roots=mldsa65-root.crt  rogue=9444 -> verify error:num=20:unable to get local issuer certificate
```

![성질 17.2: 이중 인증서의 인증 강도는 클라이언트가 무엇을 신뢰하느냐로 정해진다(실측). CRQC가 ECDSA 발급 CA의 개인키를 알아냈다는 가정 아래, 가짜 서버 1(26.04:9443)은 그 키가 서명한 ECDSA 서버 인증서를, 가짜 서버 2(26.04:9444)는 그 키가 서명한 ML-DSA-65 서버 인증서를 내놓는다. 두 루트를 신뢰하고 기본 서명 목록을 쓰는 클라이언트 A, 두 루트를 신뢰하고 ECDSA만 알리는 클라이언트 B는 서버 1에 속고(OK), 두 루트를 신뢰하고 ML-DSA만 알리는 클라이언트 D는 서버 2에 속으며(OK), ML-DSA 루트만 신뢰하는 클라이언트 C는 두 서버를 모두 error 20으로 거부한다. 결론: 서버에 ML-DSA 인증서를 추가해도 ECDSA 루트를 신뢰하는 클라이언트는 CRQC 이후 위조 경로를 받아들인다. 핸드셰이크 서명을 ML-DSA로만 받겠다고 알려도 인증서 체인의 서명이 고전이면 막지 못한다. 고전 루트를 신뢰 저장소에서 뺀 클라이언트만 두 가짜 서버를 모두 거부하였다. 서명 전환은 서버가 새 인증서를 내놓는 것이 아니라 클라이언트가 고전 앵커를 버리는 것으로 완료된다.](/assets/img/posts/2026-12-31-pqc-17-dualcert.svg){: width="860" height="470" }
_그림 17-6. 위조 인증서에 대한 네 클라이언트의 반응(성질 17.2)_

결과는 성질 17.2와 일치한다(그림 17-6). 클라이언트 A는 7.1절에서 ML-DSA-65 인증서로 접속하던 바로 그 클라이언트인데도 가짜 서버 1의 위조 인증서를 받아들였다. A가 ECDSA 루트를 여전히 신뢰하고 ECDSA로 서명된 경로를 수락하기 때문이다(성질 17.2 (가). 실험은 앵커 대신 정당한 발급 CA의 서명을 위조한 경우이며, 같은 논증이 적용된다). D는 ML-DSA 서명만 알렸고 실제로 가짜 서버 2는 ML-DSA-65 서버 키로 핸드셰이크에 서명하였지만, 그 서버 키를 인증한 경로가 ECDSA였으므로 역시 속았다. 클라이언트가 알리는 목록은 서버의 선택에 대한 요청일 뿐이고, OpenSSL의 경로 검증은 그 목록을 경로의 서명에 강제하지 않기 때문이다. 오직 ML-DSA 루트만 신뢰하는 클라이언트 C만이 두 가짜 서버를 모두 거부하였다(`unable to get local issuer certificate`, 신뢰하는 앵커까지 경로를 만들 수 없음). C는 성질 17.2 (나)의 조건 (i)을 만족하는 경우이다. 즉 이 기관에서 서명의 전환이 끝나는 날은 프런트에 ML-DSA 인증서를 올린 날이 아니라, **사용자 단말에서 ECDSA 루트를 제거하는 날**이다.

가짜 서버들은 ECDSA 루트를 신뢰하는 모든 클라이언트가 받아들이는 인증서를 갖고 있으므로 실험이 끝나면 바로 지운다.

```bash
# === Ubuntu 26.04 ===
# cleanup17.sh : remove the rogue servers (their certificates are accepted by clients trusting the ECDSA root)
sudo rm -f /etc/nginx/sites-enabled/rogue17 /etc/nginx/sites-available/rogue17
rm -rf ~/pqc/17/rogue
sudo nginx -t -q && sudo systemctl reload nginx
ls /etc/nginx/sites-enabled/
```

```text
default
pqc
proxy-legacy
proxy-portal
```

## 7.3 전환과 모니터링 (Kali, Ubuntu 26.04)

검증을 마쳤으므로 이름 `portal.lab`을 프런트로 옮긴다. 실습에서는 Kali의 `/etc/hosts`를 고치고(먼저 백업한다), 실제 운영에서는 DNS 레코드를 바꾼다.

```bash
# === Kali ===
# cutover17.sh : step 5d - move the name portal.lab to the front (in production: the DNS record)
cd ~/pqc/17
sudo cp -n /etc/hosts /etc/hosts.bak17     # back up once; -n never overwrites
sudo sed -i '/ portal\.lab$/d' /etc/hosts
echo "192.168.0.31 portal.lab" | sudo tee -a /etc/hosts
echo | openssl s_client -connect portal.lab:443 -servername portal.lab -CAfile both-roots.crt -verify_hostname portal.lab 2>&1 |
  grep -E 'Negotiated TLS1.3 group|Peer signature type|Verification:' | sort -u
curl -s --cacert both-roots.crt -o /dev/null -w 'HTTP %{http_code}\n' https://portal.lab/
```

```text
192.168.0.31 portal.lab
Negotiated TLS1.3 group: X25519MLKEM768
Peer signature type: mldsa65
Verification: OK
HTTP 200
```

전환 뒤의 사용자를 흉내 내어 새 클라이언트 8개와 구형 클라이언트 2개(X25519만 제시)로 접속하고, 프런트의 접속 로그에서 마지막 10건의 협상 결과를 센다.

```bash
# === Kali ===
# traffic17.sh : simulated users after the cut-over: 8 new clients, 2 old clients (X25519 only)
cd ~/pqc/17
for i in $(seq 8); do curl -s --cacert both-roots.crt -o /dev/null https://portal.lab/; done
for i in 1 2; do curl -s --cacert both-roots.crt --curves X25519 -o /dev/null https://portal.lab/; done
echo "10 requests sent"
```

```text
10 requests sent
```

```bash
# === Ubuntu 26.04 ===
# monitor17.sh : step 5e - what did the last 10 clients negotiate? (protocol + group from the front's access log)
sudo tail -n 10 /var/log/nginx/portal-proxy.log | awk '{print $(NF-1), $NF}' | sort | uniq -c
sudo tail -n 10 /var/log/nginx/portal-proxy.log |
  awk '{n++; if ($NF ~ /MLKEM/) h++} END {printf "hybrid share: %d of %d (%.0f%%)\n", h, n, 100*h/n}'
```

```text
      2 TLSv1.3 X25519
      8 TLSv1.3 X25519MLKEM768
hybrid share: 8 of 10 (80%)
```

하이브리드 비율은 80%이다. 이 값은 스크립트로 만든 모의 트래픽에서 나온 것이므로 실제 성과로 보고해서는 안 되며, 운영에서는 일정 기간의 실제 접속 로그로 같은 계산을 한다. 그렇게 얻은 비율을 기관의 KPI(15편 표 15-7)로 보고하고, 폴백(X25519)을 끄는 종료 조건의 근거로 쓴다.

## 7.4 내부 구간과 롤백 리허설 (Ubuntu 26.04, Kali)

프런트 뒤의 내부 구간에서 무엇이 협상되는지 확인한다. nginx의 업스트림 연결을 직접 들여다보는 대신, 같은 OpenSSL을 쓰는 프런트 호스트의 `openssl s_client`로 근사한다(15편 4.9절).

```bash
# === Ubuntu 26.04 ===
# inner17.sh : step 5f - the leg behind the front: what does the front get from the legacy server?
echo | openssl s_client -connect 192.168.0.30:443 -servername portal.lab -brief 2>&1 |
  grep -E 'Protocol version|Signature type|Negotiated TLS1.3 group|Peer Temp Key'
```

```text
Protocol version: TLSv1.3
Signature type: rsa_pss_rsae_sha256
Peer Temp Key: X25519, 253 bits
```

내부 구간은 X25519와 RSA 서명이다. 프런트의 OpenSSL 3.5는 하이브리드를 제시하지만 레거시 서버가 받아들이지 못하기 때문이다. 이 구간을 지나는 통신을 기록할 수 있는 공격자에게는 여전히 HNDL 경로가 열려 있다(15편 성질 15.2).

마지막으로 롤백을 리허설한다. 이름을 레거시 서버로 되돌렸을 때 무엇이 바뀌는지 확인한 뒤 다시 프런트로 돌려놓는다.

```bash
# === Kali ===
# rollback17.sh : step 5g - rollback rehearsal (name back to the legacy server), then return to the front
cd ~/pqc/17
show() { echo "## portal.lab -> $1"; sudo sed -i '/ portal\.lab$/d' /etc/hosts; echo "$1 portal.lab" | sudo tee -a /etc/hosts > /dev/null
  echo | openssl s_client -connect portal.lab:443 -servername portal.lab -CAfile both-roots.crt -verify_hostname portal.lab 2>&1 |
    grep -E 'Negotiated TLS1.3 group|Peer Temp Key|Peer signature type|Verification' | sort -u
  curl -s --cacert both-roots.crt -o /dev/null -w 'HTTP %{http_code}\n' https://portal.lab/
  curl -sk -o /dev/null -w 'HTTP %{http_code} (certificate check off)\n' https://portal.lab/; }
show 192.168.0.30     # rollback: the quantum-vulnerable path is back - and users' trust store does not cover it
show 192.168.0.31     # return to the front
```

```text
## portal.lab -> 192.168.0.30
Peer signature type: rsa_pss_rsae_sha256
Peer Temp Key: X25519, 253 bits
Verification error: self-signed certificate
HTTP 000
HTTP 200 (certificate check off)
## portal.lab -> 192.168.0.31
Negotiated TLS1.3 group: X25519MLKEM768
Peer signature type: mldsa65
Verification: OK
HTTP 200
HTTP 200 (certificate check off)
```

롤백하면 키 설정은 X25519, 서명은 RSA로 돌아간다. 그런데 이 리허설은 예상하지 못한 문제를 하나 드러냈다. 사용자 단말이 기관 루트(`both-roots.crt`)로 인증서를 검증하면, 레거시 서버의 자체 서명 인증서를 신뢰할 수 없어 접속이 실패한다(`Verification error: self-signed certificate`, `HTTP 000`). 인증서 검사를 끈 경우에만 200이 나온다. 즉 지금 상태로는 롤백이 서비스를 지키지 못한다. 롤백을 쓸 수 있게 하려면 레거시 서버의 인증서도 기관의 ECDSA 발급 CA로 다시 발급해 두어야 하며, 이것을 남은 작업의 '롤백 전제'로 기록한다(그림 17-8). 재발급하면 프런트가 내부 구간에서 신뢰하는 앵커(`legacy.crt`)도 ECDSA 루트로 바꾸어야 한다. 또 레거시 서버의 OpenSSL 3.0은 ML-DSA 인증서를 쓸 수 없으므로, 이 롤백 경로는 단말에서 ECDSA 루트를 지우기(`U9`) 전까지만 유효하다. 그 전에 레거시 서버의 교체가 끝나야 한다. 리허설의 목적은 바로 이런 문제를 실제 장애 전에 찾는 것이다. 또 롤백은 서비스를 지키는 수단이면서 동시에 양자 취약 경로를 되살리는 조치이므로, 롤백을 실행하면 그 기간과 사유를 기록하고 재전환 계획을 함께 세워야 한다(15편).

---

# 8. [체험] 6단계 재평가 (Kali)

전환 뒤의 구성을 인벤토리에 반영한다. 포털의 세 행을 지우고 실측한 아홉 행을 넣는다. 외부 구간의 하이브리드(`U1`)와 폴백(`U2`), ML-DSA 인증서(`U3`)와 ECDSA 인증서(`U4`), 내부 구간의 키 설정(`U5`)과 인증서(`U6`), 프런트를 거치지 않고 레거시 서버에 닿는 직접 경로의 키 설정(`U7`)과 인증서(`U8`), 그리고 사용자 단말의 신뢰 저장소에 남은 ECDSA 루트(`U9`)이다. 성질 17.2에 따르면 서버에서 ECDSA 인증서(`U4`)를 내리더라도 단말이 ECDSA 루트를 신뢰하는 한 위조가 가능하므로, `U9`를 따로 기록해야 한다. 이 행은 서버의 설정이 아니라 단말의 상태이므로 스캔이 아니라 조사(`survey`)로 얻는다. 직접 경로는 TLS 1.3과 1.2를 모두 받지만 키 설정이 같은 X25519이므로 한 행(`U7`)으로 적고, 프런트가 거부하는 TLS 1.2 클라이언트가 실제로 쓰게 될 경로라는 뜻에서 TLS 1.2로 표기하였다. 내부 구간, 직접 경로, 단말은 각각 `portal-inner`, `portal-direct`, `clients`라는 별도 시스템으로 기록하여 데이터 목록에서 포털과 함께 연결한다. CBOM 생성기에는 ML-DSA-65의 정보를 한 줄 추가한다. 그런 다음 판정, 의존 그래프, CBOM, 정책 판정을 모두 다시 실행한다.

```bash
# === Kali ===
# reinv17.sh : step 6a - update the inventory to the new architecture and re-run every analysis
cd ~/pqc/17
sed -i '/^U[0-9],/d' inventory.csv
cat >> inventory.csv <<'CSV'
U1,portal,transport,TLS 1.3,X25519MLKEM768,key-establishment,scan
U2,portal,transport,TLS 1.3,X25519,key-establishment,scan
U3,portal,pki,X.509,ML-DSA-65,signature,scan
U4,portal,pki,X.509,ECDSA P-256,signature,scan
U5,portal-inner,transport,TLS 1.3,X25519,key-establishment,scan
U6,portal-inner,pki,X.509,RSA-2048,signature,scan
U7,portal-direct,transport,TLS 1.2,X25519,key-establishment,scan
U8,portal-direct,pki,X.509,RSA-2048,signature,scan
U9,clients,trust-store,root CA,ECDSA P-256,signature,survey
CSV
sed -i 's/^student-records,10,portal$/student-records,10,portal;portal-inner;portal-direct;clients/' data.csv
sed -i 's/^    "AES-256-GCM": /    "ML-DSA-65":              ("signature", 3, ["sign", "verify"]),\n&/' make_cbom.py
. ~/pqc/14/venv/bin/activate
python3 classify.py | grep -E '^U|quantum-vulnerable:'
python3 depgraph.py | sed -n '/^student-records/,/^$/p'
python3 make_cbom.py > /dev/null && python3 check_cbom.py && python3 cbom_sum.py
head -1 inventory.csv > portal.csv && grep '^U' inventory.csv >> portal.csv
python3 policy.py portal.csv
```

```text
U1  portal      X25519MLKEM768           pq-hybrid (standard)      -
U2  portal      X25519                   quantum-vulnerable        HNDL (from today)
U3  portal      ML-DSA-65                pq (standard)             -
U4  portal      ECDSA P-256              quantum-vulnerable        forgery after CRQC
U5  portal-inner X25519                   quantum-vulnerable        HNDL (from today)
U6  portal-inner RSA-2048                 quantum-vulnerable        forgery after CRQC
U7  portal-direct X25519                   quantum-vulnerable        HNDL (from today)
U8  portal-direct RSA-2048                 quantum-vulnerable        forgery after CRQC
U9  clients     ECDSA P-256              quantum-vulnerable        forgery after CRQC
quantum-vulnerable: 18 of 26 rows
student-records (protection 10y): 7 quantum-vulnerable dependencies
  HNDL    student-records -> portal -> U2:X25519
  forgery student-records -> portal -> U4:ECDSA P-256
  HNDL    student-records -> portal-inner -> U5:X25519
  forgery student-records -> portal-inner -> U6:RSA-2048
  HNDL    student-records -> portal-direct -> U7:X25519
  forgery student-records -> portal-direct -> U8:RSA-2048
  forgery student-records -> clients -> U9:ECDSA P-256

CycloneDX 1.6 schema: valid
CBOM: 41 components, 13 algorithms; NIST PQ category >= 1: AES-128-CBC, AES-256-GCM, ML-DSA-65, X25519MLKEM768, mlkem768x25519-sha256
id  system       algorithm               | KR 2026-30 KR 2031      KR 2036      | US 2031    US 2036
U1  portal       X25519MLKEM768          | allowed+   allowed+     temp-allowed | acceptable acceptable  # 128 bits + C3 is unequal: TLS 1.3 exception (our reading)
U2  portal       X25519                  | allowed    temp-allowed banned       | deprecated disallowed  # not in KR tables: general rule (112+ bits)
U3  portal       ML-DSA-65               | no-policy  allowed      allowed      | acceptable acceptable
U4  portal       ECDSA P-256             | allowed    temp-allowed banned       | deprecated disallowed
U5  portal-inner X25519                  | allowed    temp-allowed banned       | deprecated disallowed  # not in KR tables: general rule (112+ bits)
U6  portal-inner RSA-2048                | allowed    temp-allowed banned       | deprecated disallowed
U7  portal-direct X25519                  | allowed    temp-allowed banned       | deprecated disallowed  # not in KR tables: general rule (112+ bits)
U8  portal-direct RSA-2048                | allowed    temp-allowed banned       | deprecated disallowed
U9  clients      ECDSA P-256             | allowed    temp-allowed banned       | deprecated disallowed

review by 2031 (KR not plainly allowed): 7 of 9 -> U2 U4 U5 U6 U7 U8 U9
must be gone by 2036 (KR banned/below-min): 7 of 9 -> U2 U4 U5 U6 U7 U8 U9
not acceptable even today: none
```

![portal의 정책 판정과 노출 경로: 전환 전 3행에서 전환 후 9행으로(실측). 전환 전 U1 TLS 1.3 X25519, U2 TLS 1.2 X25519, U3 X.509 RSA-2048은 모두 한국 기준 2030년까지 허용, 2031년부터 한시적, 2036년부터 금지이며 노출 경로는 HNDL, HNDL, 위조이다. 전환 후 U1 TLS 1.3 X25519MLKEM768은 허용◈, 허용◈, 한시적이고 노출 경로 없음, U3 X.509 ML-DSA-65는 ※, 허용, 허용이고 노출 경로 없음이다. 나머지 U2 TLS 1.3 X25519(폴백, HNDL), U4 X.509 ECDSA P-256(폴백, 위조), U5 내부 TLS 1.3 X25519(HNDL), U6 내부 X.509 RSA-2048(위조), U7 직접 경로 TLS X25519(HNDL), U8 직접 경로 X.509 RSA-2048(위조), U9 단말 신뢰 저장소 ECDSA 루트(위조)는 모두 허용, 한시적, 금지이다. 새 클라이언트의 외부 연결은 하이브리드 키 설정과 ML-DSA-65 인증서로 바뀌었다(모의 트래픽 하이브리드 80%). 그러나 폴백, 내부 구간, 레거시 서버로의 직접 경로, 단말의 ECDSA 루트가 드러나 노출 경로는 3개에서 7개가 되었고 시스템 판정은 부분 전환(정의 17.1)이다. 남은 행이 다음 반복의 입력이 된다.](/assets/img/posts/2026-12-31-pqc-17-results.svg){: width="860" height="556" }
_그림 17-7. 전환 전후의 정책 판정과 노출 경로_

CBOM의 요약 줄을 3절과 비교하면 구성 요소는 33개에서 41개로(인증서 두 장이 각각 기록된다), 알고리즘은 12개에서 13개로 늘었고, 양자 보안 범주가 매겨진 알고리즘에 ML-DSA-65가 새로 들어왔다.

결과를 정리하면 그림 17-7과 같다. 새 클라이언트가 쓰는 외부 경로(`U1`, `U3`)는 양자 취약 판정에서 벗어났고, 정책 판정으로는 2031~2035년에 둘 다 '허용'이다. `U3`의 2030년까지 ※ 표시는 양자내성 서명의 단독 사용에 대한 별도 정책이 아직 없고 가능하면 다른 선택지(하이브리드)를 우선하라는 뜻이다(16편). 이중 인증서는 이 권고를 만족하지 않는다. 연결마다 둘 중 하나를 쓰는 OR 구조이기 때문이다(13편 표 13-4, 성질 17.2). 이 과제가 이중 인증서를 고른 것은 구형 클라이언트와의 호환 때문이며, ※가 가리키는 복합(AND) 인증서(RFC 10073)는 실습에 쓰는 OpenSSL 3.5·3.6이 아직 지원하지 않는다.

노출 경로는 3개에서 7개로 오히려 늘었다. 15편에서도 보았듯이 이것은 상황이 나빠진 것이 아니라, 폴백, 내부 구간, 직접 경로, 단말의 신뢰 앵커라는 사용 지점이 인벤토리에 **드러난** 것이다. 다만 직접 경로(`U7`·`U8`)는 전환 전과 똑같이 누구나 고를 수 있는 경로이므로 가장 먼저 닫아야 한다. 양자내성 사용 지점(`U1`, `U3`)과 양자 취약 사용 지점이 함께 있으므로, 정의 17.1에 따라 이 시스템은 **부분 전환** 상태이다.

남은 행에 대해 종료 조건과 정책상 시점을 정하면 그림 17-8과 같다. 정책상 시점은 한국 기준 초안(2031년 1월 한시적 허용, 2036년 1월 금지)을 따랐다. 종료 조건은 반드시 측정할 수 있어야 한다. 예를 들어 '구형 클라이언트가 충분히 줄면'이 아니라 '7.3절과 같은 계산에서 X25519 비율이 1% 미만으로 한 달 동안 유지되면'처럼 쓴다. `U4`·`U9`의 종료 조건은 ML-DSA를 지원하지 않는 단말의 비율로 정해진다. ECDSA 루트를 지우면 OpenSSL 3.0 같은 구형 클라이언트는 접속할 수 없으므로, 이 작업은 구형 클라이언트용 폴백(`U2`)의 종료와 함께 움직인다. 또 서명이므로 성질 17.1 (나)에 따라 늦어도 $Q$ 전에 끝내야 한다.

![남은 작업과 종료 조건: 부분 전환에서 전환 완료로. U7·U8 직접 경로는 레거시 서버 443을 프런트에서만 허용(방화벽)하여 외부 직접 접속 0건이 되면 닫히며 즉시 시행하고 롤백 시 다시 연다. U2 X25519 폴백은 로그의 X25519 비율이 1% 미만으로 한 달 유지되면 끄며 2031-01 검토, 2035-12 상한이다. U4·U9 ECDSA는 ML-DSA 미지원 단말 비율이 기준 미만이 되면 단말에서 ECDSA 루트를 제거하며 2031-01 검토, Q 전·2035-12 상한이다. U5·U6 내부 구간은 24.04 교체(OpenSSL 3.5, ML-DSA-65 인증서) 또는 내부 구간 격리로 해결하며 2031-01 검토, 2035-12 상한이다. 롤백 전제로 레거시 인증서를 기관 ECDSA CA로 재발급하여 롤백 시 검증 실패를 막으며 다음 롤백 리허설 전에 하고, 이 롤백 경로는 U9 전까지만 유효하다. 정책상 시점은 한국 기준이다.](/assets/img/posts/2026-12-31-pqc-17-remaining.svg){: width="860" height="440" }
_그림 17-8. 남은 작업과 종료 조건_


**실습 환경 정리(선택).** 이 편으로 강의의 실습이 모두 끝난다. 실습 환경을 다른 과정에 다시 쓰려면 이 편에서 바꾼 것을 되돌린다. 특히 기관 CA의 개인키(`root.key`, `int.key`)는 실습용이라도 남겨 두지 않는다. 각 장비에서 다음을 실행한다.

```bash
# === Kali ===
# restore17.sh : optional - undo this lecture's change on Kali (the name portal.lab)
sudo cp /etc/hosts.bak17 /etc/hosts
grep portal.lab /etc/hosts || echo "portal.lab removed"
```

```text
portal.lab removed
```

```bash
# === Ubuntu 26.04 ===
# restore17_front.sh : optional - remove the portal front, the published roots and the lab CA keys
sudo rm -f /etc/nginx/sites-enabled/proxy-portal /etc/nginx/sites-available/proxy-portal
sudo rm -rf /etc/nginx/portal /var/www/html/pqc17
shred -u ~/pqc/17/mldsa65/*.key ~/pqc/17/ecdsa/*.key
sudo nginx -t -q && sudo systemctl reload nginx
ls /etc/nginx/sites-enabled/
```

```text
default
pqc
proxy-legacy
```

```bash
# === Ubuntu 24.04 ===
# restore17_portal.sh : optional - remove the student portal from the legacy server
sudo rm -f /etc/nginx/sites-enabled/portal /etc/nginx/sites-available/portal
sudo rm -rf /etc/nginx/portal /var/www/portal
sudo nginx -t -q && sudo systemctl reload nginx
ls /etc/nginx/sites-enabled/
```

```text
default
legacy
```

12·14·15편의 구성(`pqc.lab`, `proxy-legacy`, `legacy.lab`)은 그대로 남는다. 강의의 실습 환경을 모두 처음 상태로 돌리려면 다음을 더 실행한다. Kali의 `/etc/hosts`는 15편에서 만든 백업(`/etc/hosts.bak`)으로 되돌린다.

```bash
# === Ubuntu 26.04 ===
sudo rm -f /etc/nginx/sites-enabled/pqc /etc/nginx/sites-enabled/proxy-legacy
sudo rm -rf /etc/nginx/pqc /etc/nginx/legacy
sudo nginx -t -q && sudo systemctl reload nginx
```

```bash
# === Ubuntu 24.04 ===
sudo rm -f /etc/nginx/sites-enabled/legacy
sudo rm -rf /etc/nginx/legacy
sudo nginx -t -q && sudo systemctl reload nginx
```

```bash
# === Kali ===
sudo cp /etc/hosts.bak /etc/hosts
```

---

# 9. [과제] 전환 보고서

## 9.1 채운 예시: 포털 전환 보고서

15편 표 15-8의 경영진 보고 7항목을 포털에 대해 채우면 표 17-3과 같다. 모든 내용은 이 편에서 실측하거나 계산한 결과에 근거한다.

**표 17-3.** 포털 전환 보고서(경영진 보고 7항목)

| 보고 항목 | 작성 내용 |
|---|---|
| 전환 필요성 | 학생 기록(보호 필요기간 10년 이상)이 X25519 키 설정으로 오가고 있어, 오늘 기록된 통신이 CRQC 이후 해독될 수 있음(HNDL). 정책상 2031년 1월 한시적 허용, 2036년 1월 금지 |
| 전환 대상 및 우선순위 | 공공 점수 15점(2순위)이나 ① = ② = 3으로 1순위 검토 대상, 민간 매트릭스 '우선 전환' |
| 추진 계획 | 양자내성 프런트 시범 전환 완료: 하이브리드 키 설정(모의 트래픽 80%, 실제 비율은 한 달 운영 후 보고), 신규 클라이언트는 ML-DSA-65 인증서. 즉시 레거시 서버 직접 접속 차단. 다음 단계는 ML-DSA 루트의 단말 배포, 그 뒤 ECDSA 루트 제거. 24.04 서버 교체는 다음 정보화사업에 반영 |
| 소요 자원 | 프런트 서버 1대(기존 26.04 재사용), 기관 CA 운영(루트 키 오프라인 보관, 발급 CA 별도 호스트), 단말 루트 배포 작업, 서버 교체 예산 |
| 주요 위험 및 대응 | TLS 1.2 클라이언트 접속 불가(공지 필요). ECDSA 루트를 신뢰하는 단말은 CRQC 이후 위조 인증서를 받아들임(실험으로 확인). 내부 구간은 아직 X25519. 롤백 시 기관 루트로 검증하는 단말이 접속 실패(리허설에서 발견, 레거시 인증서 재발급으로 대응) |
| 미추진·지연 시 위험 | 지연되는 동안 기록된 외부·내부 통신은 CRQC 이후 해독 가능. 루트 배포가 늦어지면 서명 전환 기한(성질 17.1 (나))을 넘길 수 있음 |
| 의사결정 사항 | 레거시 서버 직접 접속 차단 승인, ML-DSA 루트 단말 배포와 ECDSA 루트 제거 일정 승인, TLS 1.2 중단 공지 승인, 24.04 교체 예산 반영 |

## 9.2 종합 과제

> **[종합 과제]** 15편 2.4절 연습에서 채점한 학교 시스템 가운데 하나(또는 자신이 운영하거나 잘 아는 시스템 하나)를 골라, 이 편의 여섯 단계를 적용하라. 실제 시스템에 접속할 수 없다면 실습 환경에 그 시스템을 흉내 낸 가상 서버를 만들어 대신한다. 제출물은 다음 여섯 가지이다.
>
> 1. 점검 기록: 2절과 같은 형식(프로토콜, 키 설정 그룹, 서명, 인증서 공개키와 서명 알고리즘, 지문)
> 2. 인벤토리 행과 갱신된 `cbom.json`, 의존 그래프의 노출 경로
> 3. 9개 기준 점수와 매트릭스, `policy.py`의 정책 판정 결과
> 4. 표 17-2 형식의 설계 결정표(결정마다 근거 강의를 적을 것)
> 5. 검증·전환·롤백 기록(하이브리드 비율 포함)과 재평가 결과, 정의 17.1에 따른 전환 상태
> 6. 남은 작업의 종료 조건과 표 17-3 형식의 보고서
{: .prompt-tip }

평가 기준은 표 17-4와 같다. 가장 중요한 기준은 **주장마다 근거가 되는 측정이나 계산이 있는가**이다. "전환하였다"는 문장은 7.1절 같은 검증 기록이 있어야 의미를 갖는다.

**표 17-4.** 종합 과제의 평가 기준

| 기준 | 배점 | 우수 | 미흡 |
|---|---|---|---|
| 점검과 인벤토리의 정확성 | 20 | 모든 사용 지점(폴백·내부 구간 포함)이 실측과 함께 기록됨 | 기본 경로만 기록하거나 실측 없이 추정 |
| 우선순위와 정책 판정 | 15 | 점수의 근거와 정책 판정의 규칙(표에 없는 알고리즘 처리)이 명시됨 | 점수나 판정만 있고 근거 없음 |
| 설계의 타당성 | 20 | 결정마다 근거가 있고 키 설정·서명의 기한 차이(성질 17.1)를 반영함 | 근거 없는 알고리즘 선택 |
| 검증과 롤백 | 20 | 새·구형 클라이언트, 페이지 동일성, 로그 비율, 롤백 리허설이 모두 있음 | 접속 성공 한 번으로 검증을 대신함 |
| 재평가와 종료 조건 | 15 | 전환 상태를 정의 17.1로 판정하고 측정 가능한 종료 조건을 씀 | '전환 완료'를 근거 없이 선언함 |
| 보고서 | 10 | 7항목이 측정 결과와 연결되고 의사결정 사항이 구체적임 | 일반론에 그침 |

---

# 10. 강의를 마치며

이 강의는 세 개의 질문을 따라왔다. **왜 바꾸어야 하는가**에 대해서는 쇼어 알고리즘이 RSA와 타원곡선의 난제를 다항 시간에 풀고(02편), 지금 기록한 통신이 미래에 해독될 수 있다는 HNDL 위협과 모스카 부등식을 보았다. **무엇으로 바꾸는가**에 대해서는 격자 기반의 ML-KEM과 ML-DSA(05~08편), 해시 기반 서명(09편), 부호 기반 암호(10편)의 원리와 안전성 근거를 공부하고, 레거시 방식과 크기·속도를 실측으로 비교하였다(11편). **어떻게 바꾸는가**에 대해서는 하이브리드 키 설정과 TLS 1.3(12편), 양자내성 인증서와 PKI(13편), 인벤토리와 우선순위·단계적 전환(14·15편), 국내외 정책(16편)을 거쳐, 이 편에서 하나의 시스템을 실제로 전환하였다.

이 편의 두 성질은 강의 전체를 요약하는 교훈이기도 하다. 키 설정은 **지금** 바꾸어야 하고(성질 17.1), 서명의 전환은 서버가 아니라 **신뢰하는 쪽**에서 끝난다(성질 17.2). 그리고 과제의 결과가 보여 주듯, 전환은 한 번의 작업이 아니라 남은 사용 지점을 측정하고 줄여 가는 반복이다. 다음 표준과 다음 위협이 나타났을 때 같은 절차를 다시 돌릴 수 있는 능력, 즉 **암호 민첩성**(14편 정의 14.8)이 이 강의가 남기고자 한 가장 중요한 역량이다.

---

# 11. 요약

- 한 시스템의 전환은 점검 → 인벤토리·CBOM → 우선순위·정책 판정 → 설계·구축 → 검증·전환·롤백 → 재평가·보고의 여섯 단계로 진행하며, 각 단계는 다음 단계의 근거가 되는 산출물을 남긴다.
- 시스템의 전환 상태는 사용 지점 단위로 판정한다. 양자내성 사용 지점이 있어도 폴백, 내부 구간, 직접 경로, 고전 신뢰 앵커가 하나라도 남으면 **부분 전환**이다(정의 17.1).
- 키 설정은 $Q - \max X$ 전에 바꾸어야 하고, 실시간 인증은 검증자가 $Q$ 전에 고전 서명의 수락을 멈추면 된다. 장기 서명 객체는 양자내성 서명을 붙이고 검증자가 고전 서명을 거부하게 해야 한다(성질 17.1). 서명은 기한은 늦지만 준비가 길다.
- 이중 인증서에서 공격자는 서버와 무관하게 클라이언트가 신뢰하는 고전 앵커로 위조 경로를 만들 수 있다. 서명의 전환은 클라이언트가 고전 앵커를 버릴 때 완료된다(성질 17.2). 실험에서 두 루트를 신뢰하는 클라이언트는 ML-DSA 서명만 알리더라도 위조 인증서를 받아들였고, ML-DSA 루트만 신뢰하는 클라이언트는 거부하였다.
- 포털 전환 결과 새 클라이언트의 외부 경로는 하이브리드 키 설정과 ML-DSA-65 인증서로 바뀌었으나, 폴백, 내부 구간, 직접 경로, 단말의 ECDSA 루트가 남아 노출 경로는 3개에서 7개로 드러났고 시스템은 부분 전환 상태이다. 롤백 리허설에서는 레거시 인증서를 기관 CA로 재발급해야 한다는 전제가 발견되었다.
- 남은 작업에는 측정 가능한 종료 조건과 정책상 시점을 붙이고, 결과를 경영진 보고 7항목으로 정리한다.

---

# 확인 문제

> **문제 1.** 정의 17.1에 따를 때, 외부 구간은 X25519MLKEM768과 ML-DSA-65 인증서로 바뀌었으나 구형 클라이언트를 위한 X25519 폴백이 남은 시스템의 상태는?  
> ① 미전환  
> ② 부분 전환  
> ③ 전환 완료  
> ④ 폴백은 거의 쓰이지 않으므로 전환 완료로 본다
{: .prompt-tip }

**정답:** **②** 구형 클라이언트가 실제로 쓰는 폴백도 사용 지점이므로, 양자내성 사용 지점과 양자 취약 사용 지점이 함께 있는 이 시스템은 부분 전환이다(정의 17.1).

> **문제 2.** 성질 17.1에 따르면 보호 필요기간이 $X$인 데이터를 다루는 시스템에서 키 설정을 양자내성으로 바꾸어야 하는 기한은?  
> ① $Q$  
> ② $Q - X$  
> ③ $Q + X$  
> ④ 2036년 1월
{: .prompt-tip }

**정답:** **②** 시점 $t$에 보호한 데이터가 안전하려면 $t < Q - X$이어야 한다(성질 17.1 (가)).

> **문제 3.** 실시간 인증(TLS 핸드셰이크의 서명)의 전환 기한이 키 설정보다 늦어도 되는 이유로 옳은 것은?  
> ① 서명 알고리즘은 양자 컴퓨터로 깨지지 않기 때문이다  
> ② 서명은 검증하는 순간에 위조되어야 의미가 있으므로, 기록해 두었다가 나중에 깨는 공격이 성립하지 않기 때문이다  
> ③ 서명은 키 설정보다 크기가 작기 때문이다  
> ④ 정책이 서명을 규제하지 않기 때문이다
{: .prompt-tip }

**정답:** **②** 실시간 인증은 $Q$ 이후의 '수락'에서만 깨진다. 다만 장기 서명 객체는 $Q$ 이후에도 검증되므로 양자내성 서명을 붙이고 검증자가 $Q$ 전에 고전 서명의 수락을 멈추어야 한다(성질 17.1 (다)).

> **문제 4.** 7.2절의 실험에서 위조 인증서를 받아들인 클라이언트는?  
> ① ML-DSA 루트만 신뢰하는 클라이언트  
> ② 두 루트를 모두 신뢰하는 클라이언트  
> ③ 아무도 받아들이지 않았다  
> ④ 평소에 ML-DSA로 접속하던 클라이언트는 받아들이지 않았다
{: .prompt-tip }

**정답:** **②** 두 루트를 신뢰하는 클라이언트는 평소에 ML-DSA로 접속하더라도, 또 ML-DSA 서명만 알리더라도(클라이언트 D) ECDSA로 서명된 위조 경로를 받아들였다(성질 17.2 (가)). ④는 틀린 설명이다.

> **문제 5.** 성질 17.2에 따를 때, 이중 인증서를 쓰는 기관에서 서명의 전환이 완료되는 시점은?  
> ① 서버에 ML-DSA 인증서를 설치한 시점  
> ② ML-DSA 루트 인증서를 발급한 시점  
> ③ 클라이언트가 고전 신뢰 앵커를 제거하거나 경로 검증에서 고전 서명을 거부하게 된 시점  
> ④ ECDSA 인증서의 유효기간이 끝난 시점
{: .prompt-tip }

**정답:** **③** 공격자는 서버의 인증서와 무관하게 클라이언트가 신뢰하는 고전 앵커로 위조 경로를 만든다. ④의 경우에도 클라이언트가 ECDSA 루트를 신뢰하는 한 공격자는 새 위조 인증서를 만들 수 있다.

> **문제 6.** 프런트가 내부 구간을 검증할 신뢰 앵커로 레거시 서버의 인증서를 네트워크에서 받아 올 때 반드시 해야 할 일은?  
> ① 레거시 서버의 개인키를 함께 복사한다  
> ② 받아 온 인증서의 지문을 점검 단계에서 기록한 지문과 대조한다  
> ③ 인증서를 ML-DSA로 다시 서명한다  
> ④ 아무것도 하지 않아도 된다
{: .prompt-tip }

**정답:** **②** 신뢰 앵커를 네트워크에서 받으면 중간자가 바꿔치기할 수 있으므로, 네트워크 밖의 경로(서버 자체)로 확인한 지문과 대조하고 다르면 설치하지 않아야 한다(6.2절). 개인키는 옮길 필요가 없다.

> **문제 7.** 전환 뒤 의존 그래프의 노출 경로가 3개에서 7개로 늘어난 이유로 가장 알맞은 것은?  
> ① 프런트가 새로운 취약점을 만들었기 때문이다  
> ② 폴백, 내부 구간, 직접 경로, 단말의 신뢰 앵커라는 사용 지점이 인벤토리에 드러났기 때문이다  
> ③ ML-DSA-65가 양자 취약으로 판정되었기 때문이다  
> ④ 정책 판정 규칙이 바뀌었기 때문이다
{: .prompt-tip }

**정답:** **②** 새 클라이언트가 쓰는 외부 경로의 노출은 사라졌고, 원래부터 있거나 전환으로 생긴 나머지 사용 지점이 별도의 행으로 기록되었다(8절).

---

# 연습 문제

각 예제는 풀이 전체를 먼저 보여 주고, 뒤따르는 연습은 그 예제와 같은 방법으로 푼다. 기본 연습은 정의 17.1과 성질 17.1·17.2를 이용한 판정을, 실습 연습은 종합 과제의 단계를 대상·클라이언트·종료 조건만 바꾸어 다시 수행하는 것을, 응용 연습은 남은 작업의 순서 설계를 다룬다.

## 예제

> **예제 17.1** 성적 조회 시스템 `grades.lab`의 사용 지점이 다음과 같다. (a) 외부 구간의 X25519MLKEM768(새 클라이언트), (b) 외부 구간의 X25519 폴백(구형 클라이언트가 실제로 쓴다), (c) 서버의 ML-DSA-65 인증서, (d) 서버의 ECDSA P-256 인증서(이중 인증서), (e) 사용자 단말의 신뢰 저장소에 있는 ECDSA 루트와 ML-DSA 루트. 이 시스템은 성적(보호 필요기간 10년)과 공지(1년)를 다룬다. CRQC 등장 시점이 $Q$ = 2036년 1월이라는 시나리오에서 다음에 답하라.  
> (1) 정의 17.1에 따른 시스템의 전환 상태는?  
> (2) 폴백 (b)를 양자내성으로 바꾸어야 하는 기한은?  
> (3) (d)와 (e)에 대해 해야 할 일과 그 기한은?  
> (4) 서버에서 (d)를 내리면 서명의 전환이 끝나는가?
{: .prompt-info }

**풀이.**

1. **상태.** 양자내성 사용 지점은 (a)와 (c)이고, 양자 취약 사용 지점은 (b), (d), (e)이다. 두 종류가 함께 있으므로 **부분 전환**이다. 폴백은 거의 쓰이지 않더라도 구형 클라이언트가 실제로 쓰는 사용 지점이므로 빼고 셀 수 없다(1.2절).
2. **키 설정 기한.** 성질 17.1 (가)에 의해 보호 필요기간이 다른 데이터를 함께 다루면 기한은 $Q - \max X$이다. $\max X = 10$년이므로 기한은 2036년 1월 − 10년 = **2026년 1월**이며, 2026년 말 현재 이미 지났다. 이 시나리오에서는 2026년 1월 이후 폴백으로 오간 성적이 보호 필요기간 안에 해독될 수 있고, 이미 기록된 통신은 되돌릴 수 없다. 따라서 7.3절과 같은 계산으로 폴백 비율을 측정하고 측정 가능한 종료 조건을 정하여 가능한 한 빨리 닫는다. 공지만 다루는 시스템이었다면 기한은 2035년 1월이다.
3. **서명.** (d)와 (e)는 실시간 인증(TLS 서명)에 쓰이므로 성질 17.1 (나)에 의해 검증자, 즉 사용자 단말이 $Q$ 전에 고전 서명의 **수락**을 멈추면 된다. 이 기한(2036년 1월)은 데이터의 보호 필요기간과 무관하다. 해야 할 일은 ML-DSA 루트를 모든 단말에 배포하고, ML-DSA를 지원하지 않는 단말을 교체한 뒤, 단말에서 ECDSA 루트를 제거하는 것이다. 준비 기간이 길기 때문에 시작은 키 설정과 함께 해야 한다(5.2절).
4. **아니다.** 성질 17.2 (가)에 의해 단말이 ECDSA 루트를 신뢰하고 경로 검증에서 ECDSA 서명을 수락하는 한, CRQC를 가진 공격자는 서버가 무엇을 갖고 있든 위조 경로를 만들 수 있다. 7.2절의 클라이언트 A가 그 실측이다. 서명의 전환은 (e)에서 ECDSA 루트를 제거하여 조건 (i)을 만족하거나(이때 ML-DSA 루트 아래에 고전 키를 쓰는 CA가 없어야 한다), 경로 검증에서 고전 서명을 거부하여 조건 (ii)를 만족할 때 끝난다.

> **예제 17.2** 실습 기관이 두 번째 시스템으로 학습관리시스템 `lms`를 종합 과제의 3단계에서 평가하려 한다. 9개 기준 점수는 ①2(과제·학습 기록), ②2(3~10년 보관), ③3(인터넷), ④2, ⑤0, ⑥2(외부 서비스에 완전 의존), ⑦0, ⑧3(3년 이내 교체), ⑨1이고, 민간 매트릭스로는 위험도 보통(M)·여건 가능(Y)이다. 점검 결과 사용 지점은 외부 구간의 X25519MLKEM768과 X25519 폴백, RSA-2048 인증서, 로그인 토큰의 RS256 서명의 네 개였다. 4절의 스크립트로 우선순위와 정책 판정을 구하고, 정의 17.1에 따른 상태를 판정하라.
{: .prompt-info }

**풀이.** 4절의 `prio17.sh`와 같은 방법으로, `~/pqc/17`의 `lab.csv`에 `lms` 행을 더하고 사용 지점 네 행을 별도의 CSV로 만든다. `grep -q`로 먼저 확인하므로 다시 실행해도 행이 두 번 들어가지 않는다. 출력은 `grep`으로 필요한 줄만 고른다.

```bash
# === Kali ===
# prio_lms.sh : a second system (the learning management system, lms) scored and judged like portal
cd ~/pqc/17
grep -q '^lms,' lab.csv || echo "lms,2,2,3,2,0,2,0,3,1,M,Y" >> lab.csv
python3 priority.py lab.csv | grep -E '^system|^portal|^lms'
cat > lms.csv <<'CSV'
id,system,point,protocol,algorithm,purpose,source
L1,lms,transport,TLS 1.3,X25519MLKEM768,key-establishment,scan
L2,lms,transport,TLS 1.3,X25519,key-establishment,scan
L3,lms,pki,X.509,RSA-2048,signature,scan
L4,lms,application,JWT,RS256,signature,survey
CSV
python3 policy.py lms.csv | grep -E '^L|of 4|today'
```

```text
system              c1 ... c9          total  public rank  private matrix
portal              3 3 3 2 1 0 0 2 1     15  2 priority   transition first   * c1=c2=3 (HNDL): review
lms                 2 2 3 2 0 2 0 3 1     15  2 priority   stepwise
L1  lms          X25519MLKEM768          | allowed+   allowed+     temp-allowed | acceptable acceptable  # 128 bits + C3 is unequal: TLS 1.3 exception (our reading)
L2  lms          X25519                  | allowed    temp-allowed banned       | deprecated disallowed  # not in KR tables: general rule (112+ bits)
L3  lms          RSA-2048                | allowed    temp-allowed banned       | deprecated disallowed
L4  lms          RS256                   | allowed    temp-allowed banned       | deprecated disallowed  # JWT RS256 = RSA-2048 signature
review by 2031 (KR not plainly allowed): 3 of 4 -> L2 L3 L4
must be gone by 2036 (KR banned/below-min): 3 of 4 -> L2 L3 L4
not acceptable even today: none
```

결과는 다음 순서로 읽는다.

1. **우선순위.** `lms`는 $2+2+3+2+0+2+0+3+1 = 15$점으로 `portal`과 같은 2순위이다. `priority.py`는 총점으로만 정렬하므로, 총점이 같으면 CSV에 먼저 적힌 `portal`이 앞에 나온다. 이 순서에는 의미가 없으므로 다른 근거로 순서를 정해야 한다. 민간 매트릭스는 `portal`을 '우선 전환', `lms`를 '단계적'으로 판정하고, `portal`에만 별도 검토 표시가 붙는다. 따라서 `portal`을 먼저 전환한다는 결정은 그대로 유지된다. `lms`는 교체가 3년 안에 예정되어 있으므로(⑧3), 교체 사업의 요구사항에 양자내성 지원을 넣는 것이 가장 비용이 적은 방법이다(15편 5절).
2. **정책 판정.** `L1`은 2035년까지 허용◈이고, `L2`~`L4`는 2031년 1월에 한시적 허용, 2036년 1월에 금지이다. 지금 기준을 어긴 행은 없다.
3. **상태.** 양자내성 사용 지점(`L1`)과 양자 취약 사용 지점(`L2`~`L4`)이 함께 있으므로 **부분 전환**이다. 외부 서비스가 이미 하이브리드 키 설정을 제공한다는 점은 출발점이 `portal`(미전환)보다 앞선다는 뜻이다. 남은 작업은 폴백 `L2`의 종료 조건, 인증서 `L3`의 교체, 토큰 서명 `L4`의 ML-DSA-65 전환(16편 4.4절)이며, 외부 서비스에 완전히 의존하므로(⑥2) 공급업체 질의서로 일정을 확인하는 것이 첫 조치이다.

## 기본 연습

> **연습 17.1** 정의 17.1에 따라 다음 세 시스템의 전환 상태를 판정하고, (c)를 전환 완료로 만들려면 무엇이 더 필요한지 쓰라.  
> (a) `notice.lab`: TLS 1.3의 X25519 키 설정, RSA-2048 인증서, 단말은 RSA 루트만 신뢰한다.  
> (b) 14편의 `ssh-pqc`: 키 설정은 mlkem768x25519-sha256, 호스트 키는 Ed25519이다.  
> (c) `vault.lab`: 외부 구간은 X25519MLKEM768만 받고(폴백 없음), 인증서는 ML-DSA-65 한 장이며, 모든 단말은 ML-DSA 루트만 신뢰하고 그 아래에 고전 키를 쓰는 CA는 없다. 그러나 프런트와 원래 서버 사이의 내부 구간은 X25519와 RSA-2048 인증서이다.
{: .prompt-tip }

**풀이:** (a) 사용 지점은 X25519 키 설정, RSA-2048 서명, 단말의 RSA 루트이며 모두 양자 취약하다. 양자내성 사용 지점이 하나도 없으므로 **미전환**이다. 2절에서 점검한 `portal.lab`의 출발점과 같다. (b) 키 설정은 표준 하이브리드-AND이므로 양자내성이지만, 호스트 인증에 쓰는 Ed25519 서명은 양자 취약하다. 두 종류가 함께 있으므로 **부분 전환**이다. 16편 4.3절에서 `S2`가 2036년에 금지로 판정된 것과 같은 이유이다. (c) 외부 구간의 키 설정과 서명, 단말의 신뢰 앵커는 모두 양자내성이다. 그러나 정의 17.1은 데이터가 거치는 모든 구간을 사용 지점으로 세므로, 내부 구간의 X25519 키 설정과 프런트가 원래 서버를 인증할 때 쓰는 RSA-2048 서명도 사용 지점이다. 따라서 **부분 전환**이다. 전환 완료로 만들려면 원래 서버를 양자내성 방식을 지원하는 서버로 교체하거나 원래 서버와 같은 호스트에 양자내성 프록시를 두어, 내부 구간도 하이브리드 키 설정을 쓰고 프런트가 원래 서버를 양자내성 서명으로 인증하게 해야 한다. 내부 구간을 격리하는 것만으로는 성질 15.2의 보호 범위는 넓어지지만, 사용 지점 자체는 양자 취약하므로 판정은 바뀌지 않는다(심화 문제 2).

> **연습 17.2** CRQC 등장 시점이 $Q$ = 2033년 7월이라는 시나리오를 생각하자. 어떤 기관의 시스템이 출결 기록(보호 필요기간 2년)과 상담 기록(7년)을 다루고, 같은 기관의 장비는 2040년까지 쓰이며 부팅할 때마다 펌웨어 서명을 검증한다. (1) 이 시스템의 키 설정 전환 기한은? (2) 출결 기록만 다룬다면 기한은? (3) 이 시스템의 TLS 서버 인증에 대한 기한은? (4) 펌웨어에 대해 해야 할 일은? 장비의 검증 키가 롬에 새겨져 있다면 어떻게 되는가?
{: .prompt-tip }

**풀이:** (1) 성질 17.1 (가)에 의해 기한은 $Q - \max X$ = 2033년 7월 − 7년 = **2026년 7월**이며 이미 지났다. 이 시나리오에서는 2026년 7월 이후 양자 취약한 키 설정으로 오간 상담 기록이 보호 필요기간 안에 해독될 수 있으므로 즉시 전환해야 한다. (2) $Q - X$ = 2033년 7월 − 2년 = **2031년 7월**이다. 같은 시스템이라도 다루는 데이터의 보호 필요기간 가운데 가장 긴 것이 기한을 정한다. (3) 실시간 인증이므로 성질 17.1 (나)에 의해 검증자가 **2033년 7월** 전에 고전 서명의 수락을 멈추면 된다. 이 기한은 (1)과 달리 보호 필요기간과 무관하다. (4) 펌웨어는 $Q$ 이후에도(2040년까지) 검증되는 서명 객체이므로 성질 17.1 (다)가 적용된다. ① 정당한 펌웨어에 양자내성 서명을 붙이고 ② 장비가 2033년 7월 전에 고전 서명의 수락을 멈추어야 한다. 서명자가 펌웨어의 진위를 고전 서명으로만 확인할 수 있다면 ①도 $Q$ 전에 끝내야 한다. 검증 키가 롬에 새겨져 있으면 장비가 고전 서명의 수락을 멈출 수 없으므로(②가 불가능) 장비 자체를 $Q$ 전에 교체해야 한다(성질 17.1 아래의 셋째 단순화). 2040년까지 쓸 계획인 장비라면 교체 시점이 7년 가까이 앞당겨지는 셈이며, 지금 구매하는 장비부터 양자내성 서명 검증을 조달 요구사항에 넣어야 한다(15편 5절).

> **연습 17.3** CRQC가 등장하여 모든 고전 서명 알고리즘을 위조할 수 있게 되었다고 하자($\mathcal{F}$ = 고전 서명 알고리즘 전체). 다음 네 클라이언트 가운데 위조 인증서 경로를 받아들일 수 있는 것과 보호되는 것을 성질 17.2로 판정하라.  
> C1: ECDSA 루트와 ML-DSA 루트를 신뢰하고, 경로 검증에서 모든 서명 알고리즘을 수락한다.  
> C2: ML-DSA 루트만 신뢰하지만, 그 루트 아래에 구형 호환을 위해 ECDSA 키를 쓰는 발급 CA가 정당하게 발급되어 있고, 경로 검증에서 ECDSA 서명도 수락한다.  
> C3: 두 루트를 신뢰하지만, 경로 검증에서 고전 서명을 실제로 거부하도록 설정되어 있다.  
> C4: 두 루트를 신뢰하고, 서버에 알리는 서명 알고리즘 목록만 ML-DSA로 줄였다.
{: .prompt-tip }

**풀이:** C1은 ECDSA 루트의 알고리즘이 $\mathcal{S}^{\mathrm{cert}}_{C} \cap \mathcal{F}$에 속하므로 성질 17.2 (가)에 의해 **위조 경로를 받아들인다**(7.2절의 클라이언트 A). C2는 신뢰 앵커가 ML-DSA뿐이지만 그 아래에서 정당하게 발급된 CA가 ECDSA 키를 쓰므로 조건 (i)이 성립하지 않고, ECDSA 서명을 수락하므로 조건 (ii)도 성립하지 않는다. 공격자는 그 발급 CA의 ECDSA 서명을 위조하여 서버 인증서를 만들 수 있고, 경로는 정당한 발급 CA 인증서를 거쳐 ML-DSA 루트까지 이어지므로 **위조 경로를 받아들인다**. 7.2절의 실험이 앵커 대신 발급 CA의 서명을 위조한 경우였다는 점과 같은 논증이다. C3는 $\mathcal{S}^{\mathrm{cert}}_{C} \cap \mathcal{F} = \emptyset$이므로 조건 (ii)에 의해 **보호된다**. 다만 이 클라이언트는 정당한 ECDSA 체인도 거부하므로 ECDSA 루트를 신뢰 저장소에 둘 이유가 없다. C4는 서버의 인증서 선택에 대한 요청만 바꾸었을 뿐 경로 검증은 그대로이므로 **위조 경로를 받아들인다**(7.2절의 클라이언트 D). 정리하면, 보호 여부는 클라이언트가 신뢰하는 앵커와 그 아래 CA의 알고리즘, 그리고 경로 검증에서 실제로 수락하는 서명이 정하며, 서버가 가진 인증서나 클라이언트가 알리는 목록은 결과를 바꾸지 못한다.

## 실습 연습

> **연습 17.4** 7.2절의 공격 실험에 클라이언트 두 개를 더한다. E는 ECDSA 루트만 신뢰하고 가짜 서버 2(9444번 포트, ML-DSA-65 서버 키)에 접속한다. F는 ML-DSA 루트만 신뢰하고 ECDSA 서명만 알리며 **정당한 프런트**(443번 포트)에 접속한다. 결과를 먼저 예측한 뒤 실행하여 확인하고, 각 결과가 전환 계획에 주는 의미를 쓰라. 이 연습은 8절의 실습 환경 정리를 실행하기 전에 한다.
{: .prompt-tip }

**풀이:** 가짜 서버는 7.2절에서 지웠으므로 Ubuntu 26.04에서 `rogue17.sh`를 다시 실행한다. 그다음 Kali에서 `attack17.sh`의 `probe` 함수를 그대로 다시 정의하고 두 클라이언트를 시험한 뒤, 끝나면 26.04에서 `cleanup17.sh`로 가짜 서버를 지운다.

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/17 && bash rogue17.sh
```

```bash
# === Kali ===
# attack17b.sh : two more clients - E (ECDSA root only, rogue ML-DSA leaf) and F (ML-DSA root only, real front)
cd ~/pqc/17
probe() {   # $1 client, $2 trusted roots, $3 port, rest: extra s_client options
  local name=$1 ca=$2 port=$3; shift 3
  r=$(echo | openssl s_client -connect 192.168.0.31:$port -servername portal.lab -CAfile $ca \
        -verify_hostname portal.lab -verify_return_error "$@" 2>&1 |
      grep -oE 'Verification: OK|verify error:num=[0-9]+:[a-z ]+' | head -1)
  printf "%-2s roots=%-17s port=%s -> %s\n" "$name" "$ca" "$port" "${r:-handshake failed}"
}
probe E ecdsa-root.crt    9444
probe F mldsa65-root.crt  443 -sigalgs ecdsa_secp256r1_sha256
```

```bash
# === Ubuntu 26.04 ===
cd ~/pqc/17 && bash cleanup17.sh
```

예측은 7.1절과 7.2절의 실측에서 바로 나온다. E가 받는 경로는 7.2절의 클라이언트 D가 받은 것과 같은 경로(ML-DSA-65 서버 인증서 ← 탈취한 ECDSA 발급 CA ← ECDSA 루트)이다. D에게 `Verification: OK`가 나왔고, 이 경로의 검증에는 ML-DSA 루트가 전혀 쓰이지 않으므로 E에게도 `Verification: OK`가 나와야 한다. 즉 서버 키가 ML-DSA-65라는 사실은 위조를 막지 못한다(성질 17.2 (가)). F는 ECDSA 서명만 알렸으므로 7.1절의 두 번째 클라이언트처럼 프런트가 ECDSA 인증서를 고른다. F는 ECDSA 루트를 신뢰하지 않으므로 7.2절의 클라이언트 C와 같이 `verify error:num=20:unable to get local issuer certificate`로 접속에 실패해야 한다. 실행 결과가 이 예측과 다르면 신뢰 앵커 파일이나 포트를 잘못 지정한 것이 아닌지 먼저 확인한다. 두 결과의 의미는 서로 반대 방향이다. E는 고전 루트를 남겨 둔 단말이 위험하다는 것을, F는 ECDSA 루트를 지운 단말이 ML-DSA를 쓰지 못하면 정당한 서버에도 접속할 수 없다는 것을 보여 준다. 그래서 8절은 단말의 ECDSA 루트 제거(`U9`)를 ML-DSA를 지원하지 않는 단말의 비율로 정한 종료 조건과 묶고, 구형 클라이언트용 폴백(`U2`)의 종료와 함께 움직이도록 하였다.

> **연습 17.5** 8절은 폴백 `U2`의 종료 조건을 'X25519 비율이 1% 미만'으로 정하였다. 7.3절의 모의 트래픽을 새 클라이언트 99개, 구형 클라이언트 1개로 바꾸어 보내고, `monitor17.sh`의 집계에 종료 조건을 판정하는 줄을 더하여 조건이 충족되는지 확인하라. 이 연습은 8절의 선택 정리(`/etc/hosts` 복원과 프런트 제거)를 하기 전에 수행한다.
{: .prompt-tip }

**풀이:** Kali에서 `traffic17.sh`의 반복 횟수만 바꾸어 보낸다.

```bash
# === Kali ===
# traffic17b.sh : 99 new clients and 1 old client (X25519 only)
cd ~/pqc/17
for i in $(seq 99); do curl -s --cacert both-roots.crt -o /dev/null https://portal.lab/; done
curl -s --cacert both-roots.crt --curves X25519 -o /dev/null https://portal.lab/
echo "100 requests sent"
```

```text
100 requests sent
```

26.04에서는 `monitor17.sh`의 두 명령에서 `tail -n 10`을 `tail -n 100`으로 바꾸고, X25519 비율을 소수점 둘째 자리까지 구하여 종료 조건과 비교하는 줄을 더한다.

```bash
# === Ubuntu 26.04 ===
# exit17.sh : the last 100 connections - hybrid share and the exit condition for the X25519 fallback (U2)
LOG=/var/log/nginx/portal-proxy.log
sudo tail -n 100 $LOG | awk '{print $(NF-1), $NF}' | sort | uniq -c
sudo tail -n 100 $LOG | awk '{n++; if ($NF ~ /MLKEM/) h++} END {printf "hybrid share: %d of %d (%.0f%%)\n", h, n, 100*h/n}'
sudo tail -n 100 $LOG | awk '{n++; if ($NF == "X25519") c++}
  END {printf "classic share: %d of %d (%.2f%%) -> exit condition (< 1%%): %s\n", c, n, 100*c/n, (100*c/n < 1 ? "met" : "not met")}'
```

이 시간에 다른 접속이 없었다면 마지막 100건은 방금 보낸 요청이므로 출력은 다음과 같다.

```text
      1 TLSv1.3 X25519
     99 TLSv1.3 X25519MLKEM768
hybrid share: 99 of 100 (99%)
classic share: 1 of 100 (1.00%) -> exit condition (< 1%): not met
```

하이브리드 비율은 99%이지만 X25519 비율은 정확히 1.00%이므로 '1% 미만'이라는 조건은 충족되지 않는다. 종료 조건을 측정 가능한 형태로 쓴다는 것은 이처럼 경계값에서의 판정까지 정해 둔다는 뜻이다. 또 이 판정은 100건이라는 측정 창에 대한 것이다. 8절의 조건은 '한 달 동안 유지'이므로, 운영에서는 한 달치 실제 접속 로그 전체에 같은 계산을 하고, 매주 계산한 값이 모두 1% 미만인지를 확인해야 한다. 모의 트래픽의 결과는 스크립트가 맞게 동작하는지 확인하는 데에만 쓰고 성과로 보고하지 않는다(7.3절).

## 응용 연습

> **연습 17.6** 8절의 남은 작업은 직접 경로 차단(`U7`·`U8`), 롤백 전제인 레거시 인증서 재발급, ML-DSA 루트의 단말 배포, 폴백 종료(`U2`), ECDSA 인증서와 단말의 ECDSA 루트 제거(`U4`·`U9`), 레거시 서버 교체(`U5`·`U6`)이다. 이 작업들의 실행 순서를 정하라. 각 단계마다 종료 조건(측정 방법 포함), 그 단계 이후에도 롤백이 가능한지, 그리고 성질 17.1·17.2에 비추어 그 순서가 필요한 이유를 쓰라. 롤백 경로가 `U9` 제거 전까지만 유효하다는 7.4절의 발견을 반영해야 한다.
{: .prompt-tip }

**풀이 방향:** 한 가지 모범 순서는 다음과 같다. ① **직접 경로 차단**(`U7`·`U8`): 레거시 서버의 443번 포트를 프런트 주소에서만 허용한다. 종료 조건은 레거시 서버 접속 로그에서 프런트 외 주소의 접속이 0건인 것이다. 누구나 고를 수 있는 양자 취약 경로이므로 가장 먼저 닫는다(8절). 롤백 절차에는 '방화벽 규칙을 다시 연다'는 단계를 추가한다. ② **레거시 인증서 재발급**: 기관의 ECDSA 발급 CA로 레거시 서버의 인증서를 다시 발급하고, 프런트가 내부 구간에서 신뢰하는 앵커를 ECDSA 루트로 바꾼다. 종료 조건은 7.4절의 롤백 리허설을 다시 실행하여 기관 루트로 검증하는 단말이 HTTP 200을 받는 것이다. 이 단계가 끝나야 이후의 단계에서 롤백이 서비스를 지킬 수 있다. ③ **ML-DSA 루트 배포**: 관리 도구로 모든 단말에 배포하고 지문을 대조한다. 종료 조건은 단말 조사에서 ML-DSA 루트를 가진 단말의 비율이 정한 기준 이상인 것이다. ④ **폴백 종료**(`U2`): 연습 17.5의 계산으로 X25519 비율이 한 달 동안 1% 미만이면 끈다. 이 실습 구성에서 프런트의 그룹 설정은 기본 서버 `pqc.lab`을 따르므로(6.2절), 먼저 프런트를 전용 주소나 포트로 분리해야 한다(15편 4.4절의 (1), 15편 심화 문제 2). 키 설정은 성질 17.1 (가)의 기한($Q - \max X$)이 서명보다 이르므로 서명 관련 작업보다 앞에 둔다. ⑤ **레거시 서버 교체**(`U5`·`U6`): ML-DSA 인증서와 하이브리드 키 설정을 쓸 수 있는 서버로 교체하면 내부 구간이 해소되고, 롤백 대상도 ML-DSA 인증서를 가진 새 서버가 된다. 이 단계를 ⑥보다 앞에 두어야 ⑥ 이후에도 롤백이 가능하다. ⑥ **ECDSA 제거**(`U4`·`U9`): ML-DSA를 지원하지 않는 단말의 비율이 기준 미만이 되면 서버에서 ECDSA 인증서를 내리고 단말에서 ECDSA 루트를 지운다. 성질 17.2에 따라 서명의 전환은 `U9`를 지울 때 끝나며, 성질 17.1 (나)에 따라 늦어도 $Q$ 전에, 정책상으로는 2035년 12월 전에 끝내야 한다. 모든 단계가 끝나면 양자 취약 사용 지점이 남지 않으므로 정의 17.1의 **전환 완료**가 된다. 순서를 바꾸면 생기는 문제도 함께 적는다. 예를 들어 ⑤ 전에 ⑥을 하면 롤백 경로를 잃고, ③ 전에 ⑥을 하면 연습 17.4의 F처럼 정당한 서버에 접속하지 못하는 단말이 생긴다.

---

# 심화 문제

> **문제 1.** 성질 17.1 (나)는 "검증자가 $Q$ 전에 고전 서명의 수락을 멈추면 충분하다"고 한다. 그런데 TLS 1.3의 키 설정이 하이브리드이더라도 서버 인증이 고전 서명이면, $Q$ 이후의 능동 공격자는 중간자 공격으로 세션 키를 얻을 수 있다. 이 사실이 성질 17.1 (가)·(나)와 모순되지 않음을 설명하고, $Q$ 이후에 시작된 세션과 $Q$ 이전에 기록된 세션을 구별하여 논하라.
{: .prompt-tip }

**풀이 방향:** (가)는 수동 공격자의 HNDL에 관한 것으로, $Q$ 이전에 기록된 세션은 하이브리드 키 설정이면 안전하다(서명은 기록된 세션의 키를 알려 주지 않는다). $Q$ 이후에 시작된 세션에서 고전 서명을 수락하는 클라이언트는 (나)의 조건을 어긴 것이며, 이때 능동 공격자는 서버를 사칭하여 자신과 세션 키를 설정하므로 키 설정 방식과 무관하게 세션이 깨진다. 따라서 (나)의 기한을 넘기면 키 설정의 전환도 그 이후의 세션에 대해서는 의미를 잃는다. 두 기한은 서로 다른 공격자(수동·능동)와 서로 다른 세션 집합(기록된 과거·앞으로의 세션)에 대한 것이므로 모순이 없고, 둘 다 지켜야 전체가 안전하다.

> **문제 2.** 포털의 내부 구간(`U5`, `U6`)을 24.04 서버 교체 없이 줄이는 방법을 두 가지 이상 제시하고, 각각을 정의 17.1과 15편 성질 15.2의 관점에서 평가하라. 예를 들어 프런트와 레거시 서버를 같은 물리 호스트나 격리된 망으로 묶는 방법, 레거시 서버 앞에 두 번째 프록시를 두는 방법 등을 생각할 수 있다.
{: .prompt-tip }

**풀이 방향:** (1) 내부 구간을 공격자가 기록할 수 없는 격리된 망(전용 링크, 같은 호스트의 루프백)으로 옮기면 성질 15.2의 '공격자가 기록할 수 있는 가장 약한 구간'에서 빠지지만, 정의 17.1의 사용 지점은 여전히 양자 취약하므로 판정은 부분 전환이고 격리의 근거(망 구성도, 접근 통제)를 종료 조건으로 기록해야 한다. (2) 레거시 서버 바로 앞(같은 호스트)에 OpenSSL 3.5 프록시를 두어 내부 구간 전체를 하이브리드로 만들면 `U5`는 해소되지만, 레거시 서버와 그 프록시 사이의 루프백 구간이 새 사용 지점이 된다. (3) 내부 구간에 하이브리드 VPN(예: IKEv2 다중 키 교환, RFC 9370)을 씌우는 방법도 있다. 어느 방법이든 '줄였다'는 주장은 7.4절과 같은 측정으로 확인해야 한다.

---

# 핵심 용어

| 용어 | 영문 | 뜻 |
|---|---|---|
| 사용 지점 | point of use | 데이터가 거치는 각 통신 구간·저장 지점의 키 설정과 각 신뢰 경로의 서명(정의 17.1) |
| 미전환 / 부분 전환 / 전환 완료 | not transitioned / partially transitioned / transitioned | 사용 지점 단위로 판정한 시스템의 전환 상태(정의 17.1) |
| 종료 조건 | exit criterion | 남은 사용 지점을 없애도 되는 측정 가능한 조건(정의 17.1) |
| 실시간 인증 | live authentication | 핸드셰이크 중 서명을 검증하고 그 순간에만 결과를 쓰는 인증(성질 17.1) |
| 재서명 | re-signing | 장기간 검증되어야 할 객체에 양자내성 서명을 새로 붙이는 일(성질 17.1 (다)) |
| 이중 인증서 | dual certificates | 서버가 양자내성·고전 인증서를 함께 두고 클라이언트별로 고르는 방식(13편 정의 13.3, 성질 17.2) |
| 신뢰 앵커 제거 | trust anchor removal | 클라이언트의 신뢰 저장소에서 고전 루트를 빼는 일. 서명 전환의 완료 조건(성질 17.2) |
| 하이브리드 비율 | hybrid share | 접속 로그에서 하이브리드 그룹으로 협상된 연결의 비율(7.3절) |
| 세션 재개 PSK | resumption PSK | 이전 핸드셰이크에서 만든 사전 공유 키로 서명 없이 연결을 재개하는 것. 고전 키 설정에서 나온 PSK는 인증에도 영향을 준다(성질 17.1) |
| 직접 경로 | direct path | 프런트를 거치지 않고 원래 서버에 닿는 경로. 차단하지 않으면 사용 지점으로 남는다(8절) |
| 롤백 리허설 | rollback rehearsal | 되돌리기를 미리 실행하여 영향과 절차를 확인하는 일(7.4절) |
| 암호 민첩성 | crypto-agility | 암호 알고리즘을 시스템 중단 없이 교체할 수 있는 능력(14편 정의 14.8) |

# 참고문헌

1. 국가정보원·국가보안기술연구소, 「국가·공공기관 양자내성암호 전환 가이드북」(Draft), 2026.
2. 과학기술정보통신부·한국인터넷진흥원, 「민간 양자내성암호 전환 가이드」(초안), 2026.
3. 국가정보원·국가보안기술연구소, 「국가·공공기관 암호 안전성 기준」(Draft), 2026.
4. The White House, *Executive Order 14412: Securing the Nation Against Advanced Cryptographic Attacks*, 2026.
5. BSI, *TR-02102-1: Cryptographic Mechanisms: Recommendations and Key Lengths*, Version 2026-01.
6. NSA, Cybersecurity Advisory PP-26-4956, 2026.
7. NIST, *IR 8547: Transition to Post-Quantum Cryptography Standards*, 2026.
8. D. Cooper 외, *RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile*, IETF, 2008.
9. E. Rescorla, *RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3*, IETF, 2018.
10. J. Massimo, P. Kampanakis, S. Turner, B. E. Westerbaan, *RFC 9881: Internet X.509 Public Key Infrastructure -- Algorithm Identifiers for the Module-Lattice-Based Digital Signature Algorithm (ML-DSA)*, IETF, 2025.
11. M. Mosca, "Cybersecurity in an Era with Quantum Computers: Will We Be Ready?", *IEEE Security & Privacy*, 16(5), 2018.
12. OWASP·CycloneDX, *CycloneDX Bill of Materials Specification 1.6 (ECMA-424)*, 2024.
13. M. Ounsworth, J. Gray, M. Pala, J. Klaußner, S. Fluhrer, *RFC 10073: Composite Module-Lattice-Based Digital Signature Algorithm (ML-DSA) for Use in X.509 Public Key Infrastructure*, IETF, 2026.
14. NSA, *Commercial National Security Algorithm Suite 2.0 (CNSA 2.0)*, 2022.
15. C. Tjhai, M. Tomlinson, G. Bartlett, S. Fluhrer, D. Van Geest, O. Garcia-Morchon, V. Smyslov, *RFC 9370: Multiple Key Exchanges in the Internet Key Exchange Protocol Version 2 (IKEv2)*, IETF, 2023.
