---
title: "[양자내성암호의 기초] 00. 실습 환경 준비 — 이미 사용 중인 양자내성암호 확인하기"
date: 2026-12-14 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - ML-KEM
  - X25519MLKEM768
  - OpenSSL
  - 실습환경
math: false
mermaid: false
---

> 이 강의는 양자내성암호(Post-Quantum Cryptography, PQC)를 **직접 실행하고 결과를 눈으로 확인하면서** 익히는 18편의 과정이다. 00편에서는 실습 환경을 갖추고, 그 과정에서 우리가 이미 양자내성암호를 사용하고 있다는 사실을 확인한다.
{: .prompt-info }

---

## 0. 과정 구성과 실습 환경

### 0.1 과정 구성

| 부 | 편 | 주제 |
|---|---|---|
| 1부. 왜 양자내성암호인가 | 00~04 | 실습 환경, 암호 기초, 양자컴퓨터의 위협, PQC·QKD·QRNG 비교, 표준화의 역사 |
| 2부. 양자내성암호 알고리즘 | 05~10 | 격자와 LWE, ML-KEM, 슈노르 서명, ML-DSA, 해시 기반 서명, 코드 기반 암호 |
| 3부. 전환의 기술 체험 | 11~13 | 기존 암호와의 실측 비교, 하이브리드 TLS 1.3, PQC 인증서 |
| 4부. 전환의 이론과 실행 | 14~17 | 암호자산 식별, 전환 계획 수립, 국내외 정책, 종합 과제 |

각 편은 **[이론]** 절 바로 뒤에 그 내용을 확인하는 **[체험]** 절을 두는 방식으로 구성한다. 정리나 성질의 근거가 필요한 곳에는 증명 과정을 **[참고]** 상자로 따로 제시하므로, 처음 읽을 때에는 건너뛰어도 흐름을 따라가는 데 지장이 없다.

![과정 구성도: 1부 왜 양자내성암호인가(00~04), 2부 알고리즘(05~10), 3부 전환의 기술 체험(11~13), 4부 전환의 이론과 실행(14~17)](/assets/img/posts/2026-12-14-pqc-00-roadmap.svg){: width="860" height="360" }

### 0.2 실습 환경

| 구분 | 주소 | 역할 | 주요 소프트웨어 |
|---|---|---|---|
| Windows 호스트 | — | 알고리즘 원리 체험 | Python 가상환경(kyber-py, dilithium-py, slh-dsa, cryptography, pqcrypto) |
| Kali Linux | `192.168.0.10` | 클라이언트·분석 | OpenSSL 3.6, OpenSSH 10, Wireshark |
| Ubuntu 24.04 LTS | `192.168.0.30` | 전환 전(레거시) 서버 | OpenSSL 3.0.13, OpenSSH 9.6 |
| Ubuntu 26.04 LTS | `192.168.0.31` | 양자내성암호 서버 (신규 설치) | OpenSSL 3.5.5, OpenSSH 10.2 |

세 가상 머신(Virtual Machine, VM)은 VirtualBox의 NAT 네트워크 `LabNet`(`192.168.0.0/24`)에 연결한다. 이 환경을 그림으로 나타내면 다음과 같다.

![실습 구성도: Windows 호스트의 Python 가상환경과, LabNet에 연결된 Kali(.10)·Ubuntu 24.04(.30)·Ubuntu 26.04(.31). Kali가 24.04와는 X25519, 26.04와는 X25519MLKEM768로 키를 설정한다](/assets/img/posts/2026-12-14-pqc-00-lab-topology.svg){: width="860" height="520" }

Ubuntu를 두 버전으로 두는 이유는 **전환 전과 전환 후를 같은 조건에서 비교**하기 위해서이다. 동일한 명령을 두 서버에 실행하여 결과가 어떻게 달라지는지 관찰하는 것이 이 과정의 기본 체험 방식이다.

---

# 1. 첫 체험: 이미 사용 중인 양자내성암호

## 1.1 [이론] TLS 1.3의 키 설정과 그룹

웹 브라우저가 HTTPS 사이트에 접속하면 TLS(Transport Layer Security) 1.3 핸드셰이크가 수행된다. 핸드셰이크의 첫 단계에서 클라이언트와 서버는 **공유 비밀(shared secret)** 을 만들고, 이 값으로부터 실제 데이터를 암호화할 대칭키를 유도한다. 이 과정을 **키 설정(key establishment)** 이라 한다.

TLS 1.3에서는 키 설정에 사용할 수학적 방식을 **그룹(group)** 이라는 이름으로 지정한다. 대표적인 그룹은 다음과 같다.

| 그룹 이름 | 구성 | 양자컴퓨터에 대한 안전성 |
|---|---|---|
| `X25519` | 타원곡선 디피-헬만(ECDH) | 취약 (쇼어 알고리즘으로 해독 가능) |
| `secp256r1` | NIST P-256 곡선 ECDH | 취약 |
| `X25519MLKEM768` | X25519 + ML-KEM-768 결합 | 안전 (ML-KEM-768이 안전한 한) |

`X25519MLKEM768`은 기존 방식인 X25519와 양자내성암호인 ML-KEM-768을 **함께** 수행하여 두 공유 비밀을 결합하는 **하이브리드(hybrid) 방식**이다. 이 그룹은 2026년 8월 IETF RFC 10024로 표준화되었으며, Chrome은 131 버전(2024년 11월)부터, Firefox는 132 버전부터 기본값으로 사용한다. 하이브리드 방식을 쓰는 이유와 결합 방법은 12편에서 자세히 다룬다.

![하이브리드 키 설정: key_share로부터 ML-KEM-768과 X25519가 각각 32바이트 공유 비밀을 만들고, 두 값을 이어 붙인 64바이트를 HKDF에 넣어 세션 키를 유도한다](/assets/img/posts/2026-12-14-pqc-00-hybrid-combine.svg){: width="860" height="300" }

두 공유 비밀을 결합하므로 하이브리드 방식의 `key_share`는 기존 방식보다 훨씬 크다. RFC 10024에 정해진 크기를 비교하면 다음과 같다.

![TLS 1.3 key_share 크기: X25519는 32바이트, X25519MLKEM768은 클라이언트 1,216바이트(ML-KEM-768 캡슐화 키 1,184 + X25519 32), 서버 1,120바이트(ML-KEM-768 암호문 1,088 + X25519 32)](/assets/img/posts/2026-12-14-pqc-00-keyshare-size.svg){: width="860" height="270" }

## 1.2 [체험] 브라우저의 키 설정 방식 확인 (Windows)

Cloudflare는 접속한 클라이언트의 연결 정보를 텍스트로 보여 주는 진단 페이지를 제공한다. Windows의 Chrome, Edge, Firefox 중 하나로 다음 주소를 연다.

```
https://www.cloudflare.com/cdn-cgi/trace
```

실행 결과는 다음과 같다. (`ip`, `ts`, `colo` 등의 값은 접속 환경에 따라 달라진다.)

```
fl=523f259
h=www.cloudflare.com
ip=xxx.xxx.xxx.xxx
ts=1796996140.000
visit_scheme=https
uag=Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Chrome/156.0.8078.129 Safari/537.36
colo=ICN
http=http/3
loc=KR
tls=TLSv1.3
sni=plaintext
kex=X25519MLKEM768
```

마지막 줄의 `kex`(key exchange)가 이 연결에 사용된 TLS 그룹이다. 값이 `X25519MLKEM768`이므로, 이 브라우저는 **별도의 설정 없이 이미 양자내성암호로 키를 설정하고 있다**.

> `kex=X25519`가 표시된다면 브라우저가 오래된 버전이거나, 회사 보안 장비(TLS 검사 프록시 등)가 연결을 중계하고 있을 가능성이 있다. 후자의 경우 브라우저가 아닌 **중계 장비가 전환의 병목**이 된다. 이 문제는 14편 암호자산 식별에서 다시 다룬다.
{: .prompt-tip }

이 결과가 의미하는 바는 다음과 같다.

- 양자내성암호는 미래의 기술이 아니라 **이미 대규모로 배포된 기술**이다. Cloudflare는 2026년 4월 기준 자사가 처리하는 사람의 트래픽 중 65% 이상이 양자내성 키 설정으로 보호된다고 발표하였다.
- 그러나 브라우저만 바뀐다고 전환이 끝나지는 않는다. **서버, 운영체제, 라이브러리, 중계 장비가 모두 지원해야** 하이브리드 그룹이 선택된다. 이 사실을 3절 이후의 체험에서 직접 확인한다.

---

# 2. Windows Python 실습 환경

## 2.1 [이론] Python 구현을 사용하는 이유

2부(05~10편)에서는 알고리즘의 내부 동작을 코드로 확인한다. 이를 위해 다음 두 종류의 구현을 함께 사용한다.

![Python 패키지 구성: 교육용 kyber-py, dilithium-py, slh-dsa는 순수 Python으로 FIPS 의사코드와 대응하고, 실무용 cryptography는 OpenSSL을, pqcrypto는 PQClean C 구현을 호출한다](/assets/img/posts/2026-12-14-pqc-00-python-stack.svg){: width="860" height="300" }

| 구분 | 패키지 | 특징 |
|---|---|---|
| 교육용 순수 Python 구현 | `kyber-py`, `dilithium-py`, `slh-dsa` | 코드가 FIPS 표준 문서의 의사코드(pseudocode)와 거의 1:1로 대응하여 읽기 쉽다. 느리고 부채널 공격 방어가 없다. |
| 실무용 구현 | `cryptography`, `pqcrypto` | 내부적으로 C로 구현된 라이브러리(OpenSSL, PQClean)를 호출한다. 빠르지만 내부를 들여다보기 어렵다. |

> 교육용 순수 Python 구현은 **실제 서비스에 사용해서는 안 된다.** 연산 시간이 비밀값에 따라 달라지는 등 부채널(side-channel) 공격에 대한 대책이 없기 때문이다. 각 패키지의 설명서도 이 점을 명시하고 있다.
{: .prompt-warning }

## 2.2 [체험] 가상환경 만들기 (Windows)

Python 3.10 이상이 설치되어 있어야 한다. PowerShell을 열고 다음을 실행한다.

```powershell
# === Windows PowerShell ===
py -3 --version
py -3 -m venv $HOME\pqc-venv
$py = "$HOME\pqc-venv\Scripts\python.exe"
& $py -m pip install --upgrade pip
& $py -m pip install kyber-py dilithium-py slh-dsa cryptography pqcrypto
```

- `venv`는 이 과정 전용의 독립된 Python 환경을 만든다. 다른 프로젝트의 패키지와 충돌하지 않는다.
- 활성화 스크립트(`Activate.ps1`) 대신 가상환경의 `python.exe`를 직접 지정하였다. 이렇게 하면 PowerShell 실행 정책을 변경하지 않아도 된다. 이후 편에서도 `& $py 파일이름.py` 형식으로 실행한다. PowerShell 창을 새로 열었다면 `$py = ...` 줄을 다시 실행한다.
- 다섯 패키지 모두 미리 빌드된 배포 파일(wheel)을 제공하므로 C 컴파일러가 필요하지 않다.

## 2.3 [체험] 설치 확인 (Windows)

`$HOME\pqc` 폴더를 만들고, 메모장으로 다음 내용을 `check_env.py`로 저장한다.

```python
# check_env.py : verify the PQC lab environment
import sys, importlib.metadata as md

print("Python", sys.version.split()[0])
for p in ["kyber-py", "dilithium-py", "slh-dsa", "cryptography", "pqcrypto"]:
    print(f"{p:13s} {md.version(p)}")

from kyber_py.ml_kem import ML_KEM_768
ek, dk = ML_KEM_768.keygen()          # key generation
k1, ct = ML_KEM_768.encaps(ek)        # encapsulation (sender)
k2 = ML_KEM_768.decaps(dk, ct)        # decapsulation (receiver)
print("ML-KEM-768 :", len(ek), len(ct), k1 == k2)
```

```powershell
# === Windows PowerShell ===
cd $HOME\pqc
& $py check_env.py
```

실행 결과는 다음과 같다. (패키지 버전은 설치 시점에 따라 더 높을 수 있다.)

```
Python 3.10.11
kyber-py      1.2.0
dilithium-py  1.5.1
slh-dsa       0.2.5
cryptography  51.0.1
pqcrypto      1.0.0
ML-KEM-768 : 1184 1088 True
```

마지막 줄의 세 값은 각각 **캡슐화 키(공개키) 1,184바이트**, **암호문 1,088바이트**, **송신자와 수신자의 공유 비밀 일치 여부**이다. `True`가 출력되면 처음으로 ML-KEM을 실행한 것이다. 이 숫자들은 FIPS 203에 정해진 값과 일치하며, 그 의미는 06편에서 다룬다.

---

# 3. 가상 머신 구성

## 3.1 [이론] 세 가상 머신의 역할

| VM | 역할 | 이 과정에서의 의미 |
|---|---|---|
| Ubuntu 24.04 | 전환 전 서버 | OpenSSL 3.0은 양자내성암호를 지원하지 않는다. 현재 운영 중인 다수의 서버를 대표한다. |
| Ubuntu 26.04 | 양자내성암호 서버 | OpenSSL 3.5(장기 지원판)는 ML-KEM, ML-DSA, SLH-DSA와 하이브리드 TLS 그룹을 기본 지원한다. |
| Kali Linux | 클라이언트·분석 | 두 서버에 접속하여 협상 결과를 비교하고, Wireshark로 패킷을 분석한다. |

Ubuntu는 장기 지원(Long Term Support, LTS) 판의 수명 동안 OpenSSL의 주 버전을 올리지 않는다. 따라서 Ubuntu 24.04에서는 패키지를 갱신해도 OpenSSL 3.0이 유지되며, 양자내성암호를 쓰려면 **운영체제 또는 암호 라이브러리 자체를 교체**해야 한다. 이처럼 암호 알고리즘의 교체가 소프트웨어 구성 전체의 교체로 이어진다는 점이 양자내성암호 전환을 어렵게 만드는 핵심 원인이며, 15편에서 이 전환을 직접 수행한다.

![Ubuntu LTS와 OpenSSL 버전: 22.04는 OpenSSL 3.0.2, 24.04는 3.0.13, 26.04는 3.5.5이며, PQC는 2025년 4월 OpenSSL 3.5부터 지원된다. LTS는 수명 동안 주 버전을 올리지 않는다](/assets/img/posts/2026-12-14-pqc-00-lts-openssl.svg){: width="860" height="290" }

## 3.2 [체험] NAT 네트워크 `LabNet` 확인

다른 과정에서 `LabNet`을 이미 만들었다면 이 절은 건너뛴다.

1. VirtualBox에서 **[파일] → [도구] → [네트워크 관리자]** 를 연다.
2. **[NAT 네트워크]** 탭에서 **[만들기]** 를 누르고 다음과 같이 지정한다.

| 항목 | 값 |
|---|---|
| 이름 | `LabNet` |
| IPv4 접두사 | `192.168.0.0/24` |
| DHCP 사용 | 해제 |

> 어댑터의 연결 방식을 **NAT** 로 두면 가상 머신끼리 통신할 수 없다. 반드시 **NAT 네트워크** 를 선택하고 모든 가상 머신에 같은 이름(`LabNet`)을 지정한다.
{: .prompt-warning }

## 3.3 [체험] Ubuntu 26.04 LTS 설치

[Ubuntu Server 다운로드 페이지](https://ubuntu.com/download/server)에서 **Ubuntu Server 26.04 LTS** ISO 파일을 내려받는다. 서버 역할만 하므로 데스크톱 판이 아닌 서버 판을 사용한다.

VirtualBox에서 새 가상 머신을 다음과 같이 만든다.

| 항목 | 값 |
|---|---|
| 이름 | `ubuntu2604-pqc` |
| 메모리 / CPU | 2,048 MB / 2개 |
| 디스크 | 25 GB |
| 네트워크 어댑터 1 | NAT 네트워크 → `LabNet` |

설치 과정에서 다음 항목만 지정하고 나머지는 기본값을 따른다.

| 설치 화면 | 지정 값 |
|---|---|
| Network configuration | 주소를 받지 못했다는 표시가 나와도 **Continue without network** 로 진행 (주소는 설치 후 지정) |
| Profile setup | 이름 `student`, 서버 이름 `pqc-server`, 사용자 이름 `student` |
| SSH configuration | **Install OpenSSH server** 선택 |

설치가 끝나고 재부팅되면 콘솔에서 `student`로 로그인하여 고정 주소 `192.168.0.31`을 지정한다.

```bash
# === Ubuntu 26.04 ===
IFACE=$(ip -br link | awk '$1 != "lo" {print $1; exit}')
echo "interface: $IFACE"

sudo tee /etc/netplan/99-labnet.yaml > /dev/null <<NETPLAN
network:
  version: 2
  ethernets:
    $IFACE:
      dhcp4: false
      addresses: [192.168.0.31/24]
      routes:
        - to: default
          via: 192.168.0.1
      nameservers:
        addresses: [8.8.8.8]
NETPLAN

sudo chmod 600 /etc/netplan/99-labnet.yaml
sudo netplan apply
ip -br addr | grep 192.168.0
```

마지막 줄에 `192.168.0.31/24`가 표시되면 주소 지정이 완료된 것이다. netplan은 설정 파일을 이름 순서로 읽고 뒤의 파일이 앞의 값을 덮어쓰므로, `99-`로 시작하는 파일 이름을 사용하면 설치 시 생성된 기존 파일을 지우지 않고도 이 설정이 적용된다.

## 3.4 [체험] Ubuntu 24.04와 Kali의 주소 확인

다른 과정에서 사용하던 Ubuntu 24.04(`192.168.0.30`)와 Kali(`192.168.0.10`)가 있다면 그대로 사용한다. 새로 구성해야 한다면 Ubuntu 24.04는 3.3절의 netplan 설정에서 주소만 `192.168.0.30/24`로 바꾸어 적용하고, Kali는 NetworkManager로 다음과 같이 지정한다.

```bash
# === Kali ===
sudo nmcli con add type ethernet ifname eth0 con-name labnet \
  ipv4.method manual ipv4.addresses 192.168.0.10/24 \
  ipv4.gateway 192.168.0.1 ipv4.dns 8.8.8.8 \
  connection.autoconnect-priority 100
sudo nmcli con up labnet
ip -br addr show eth0
```

## 3.5 [체험] 연결 확인

```bash
# === Kali ===
ping -c 2 192.168.0.30
ping -c 2 192.168.0.31
ssh student@192.168.0.31 'grep PRETTY /etc/os-release'
```

두 서버 모두 응답이 오고, 마지막 명령이 `PRETTY_NAME="Ubuntu 26.04.1 LTS"`(또는 그 이후 판)를 출력하면 실습 환경 구성이 끝난다.

---

# 4. 양자내성암호 지원 여부 확인

## 4.1 [이론] 지원, 설정, 사용의 구분

어떤 시스템이 양자내성암호를 "쓰고 있는가"를 판단할 때에는 다음 세 층위를 구분해야 한다.

| 층위 | 질문 | 확인 방법(예) |
|---|---|---|
| 지원 | 라이브러리가 알고리즘을 구현하고 있는가? | `openssl list`, `ssh -Q kex` |
| 설정 | 서비스 설정에서 그 알고리즘이 허용되어 있는가? | 서버 설정 파일, `sshd -T` |
| 사용 | 실제 연결에서 그 알고리즘이 협상되었는가? | `openssl s_client`, `ssh -v`, 패킷 분석 |

라이브러리가 지원하더라도 설정에서 제외되어 있으면 사용되지 않고, 설정에 명시하지 않았더라도 기본값에 의해 사용될 수 있다. 「민간 양자내성암호 전환 가이드」(과학기술정보통신부·한국인터넷진흥원, 2026년 12월 초안)도 이 구분을 강조한다. 이 절에서는 **지원** 여부를, 5절에서는 **사용** 여부를 확인한다.

![양자내성암호 적용의 세 층위: 지원(openssl list, ssh -Q kex), 설정(nginx ssl_ecdh_curve, sshd -T), 사용(s_client, ssh -v, Wireshark). 지원해도 사용되지 않거나, 설정에 없어도 기본값으로 사용될 수 있다](/assets/img/posts/2026-12-14-pqc-00-three-layers.svg){: width="860" height="300" }

## 4.2 [체험] OpenSSL의 양자내성암호 지원 확인

두 Ubuntu 서버에서 각각 다음 명령을 실행한다.

```bash
# === Ubuntu 26.04 / Ubuntu 24.04 ===
openssl version
openssl list -kem-algorithms | grep -i mlkem
openssl list -signature-algorithms | grep -c -i -E "ml-dsa|slh-dsa"
```

Ubuntu 26.04의 실행 결과는 다음과 같다. (버전 문자열 끝의 날짜와 패키지 개정 번호는 설치 시점에 따라 다를 수 있다.)

```
OpenSSL 3.5.5 27 Jan 2026 (Library: OpenSSL 3.5.5 27 Jan 2026)
  { 2.16.840.1.101.3.4.4.1, id-alg-ml-kem-512, ML-KEM-512, MLKEM512 } @ default
  { 2.16.840.1.101.3.4.4.2, id-alg-ml-kem-768, ML-KEM-768, MLKEM768 } @ default
  { 2.16.840.1.101.3.4.4.3, id-alg-ml-kem-1024, ML-KEM-1024, MLKEM1024 } @ default
  X25519MLKEM768 @ default
  X448MLKEM1024 @ default
  SecP256r1MLKEM768 @ default
  SecP384r1MLKEM1024 @ default
15
```

Ubuntu 24.04의 실행 결과는 다음과 같다.

```
OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024)
0
```

결과를 해석하면 다음과 같다.

- Ubuntu 26.04는 ML-KEM의 세 보안 수준(512, 768, 1024)과 네 가지 하이브리드 조합을 지원한다. `2.16.840.1.101.3.4.4.x`는 NIST가 ML-KEM에 부여한 객체 식별자(Object Identifier, OID)이다.
- 서명 알고리즘 15개는 ML-DSA 3종과 SLH-DSA 12종이다.
- Ubuntu 24.04에는 양자내성 키 캡슐화 알고리즘과 서명 알고리즘이 하나도 없다.

## 4.3 [체험] OpenSSH의 양자내성 키 설정 지원 확인

```bash
# === Ubuntu 26.04 / Ubuntu 24.04 ===
ssh -V
ssh -Q kex | grep -E "mlkem|sntrup"
```

Ubuntu 26.04의 실행 결과는 다음과 같다.

```
OpenSSH_10.2p1 Ubuntu-2ubuntu3.5, OpenSSL 3.5.5 27 Jan 2026
sntrup761x25519-sha512
sntrup761x25519-sha512@openssh.com
mlkem768x25519-sha256
```

Ubuntu 24.04의 실행 결과는 다음과 같다.

```
OpenSSH_9.6p1 Ubuntu-3ubuntu13.20, OpenSSL 3.0.13 30 Jan 2024
sntrup761x25519-sha512@openssh.com
```

TLS와 달리 SSH에서는 Ubuntu 24.04도 양자내성 키 설정 방식을 하나 지원한다.

- `sntrup761x25519-sha512`: 격자 기반 KEM인 Streamlined NTRU Prime(sntrup761)과 X25519의 하이브리드이다. OpenSSH 9.0(2022년)부터 기본값이었다. 양자내성 방식이지만 **NIST 표준 알고리즘은 아니다**.
- `mlkem768x25519-sha256`: NIST 표준인 ML-KEM-768과 X25519의 하이브리드이다. OpenSSH 10.0(2025년)부터 기본값이며, 2026년 8월 IETF RFC 10042로 표준화되었다.

따라서 "양자내성 방식을 쓰는가"와 "표준 알고리즘을 쓰는가"는 별개의 질문이다. 국가·공공기관의 전환 기준은 검증된 표준 알고리즘을 요구하므로, 두 질문을 모두 확인해야 한다.

---

# 5. 같은 명령, 다른 결과: 실제 협상 확인

## 5.1 [체험] 외부 서버와의 협상

1.2절에서 브라우저로 확인한 진단 페이지에 이번에는 두 Ubuntu 서버에서 `curl`로 접속한다.

```bash
# === Ubuntu 26.04 / Ubuntu 24.04 ===
curl -s https://www.cloudflare.com/cdn-cgi/trace | grep -E "^(tls|kex)="
```

| 서버 | 실행 결과 |
|---|---|
| Ubuntu 26.04 | `tls=TLSv1.3` / `kex=X25519MLKEM768` |
| Ubuntu 24.04 | `tls=TLSv1.3` / `kex=X25519` |

접속 대상과 명령이 같고 TLS 버전도 1.3으로 같지만, 키 설정 방식은 다르다. Cloudflare 서버는 두 방식을 모두 지원하므로, **클라이언트의 OpenSSL 버전이 결과를 결정**한다. Ubuntu 24.04에서 오늘 암호화하여 전송한 데이터는, 누군가 저장해 두었다가 미래에 양자컴퓨터로 해독할 수 있는 상태에 있다. 이 위협을 HNDL(Harvest Now, Decrypt Later)이라 하며, 02편에서 직접 재현한다.

![같은 명령, 다른 결과: 두 방식을 모두 지원하는 Cloudflare 서버에 Ubuntu 24.04(OpenSSL 3.0.13)는 X25519로, Ubuntu 26.04(OpenSSL 3.5.5)는 X25519MLKEM768로 접속한다](/assets/img/posts/2026-12-14-pqc-00-same-command.svg){: width="860" height="300" }

## 5.2 [체험] 로컬 TLS 서버로 기본 협상 확인

이번에는 각 Ubuntu 서버 안에서 시험용 TLS 서버를 띄우고 같은 서버의 클라이언트로 접속한다. 그룹을 지정하는 옵션(`-groups`)을 **사용하지 않는다**는 점에 주목한다. 즉 아래 결과는 각 OpenSSL의 **기본 설정**이 선택한 그룹이다.

```bash
# === Ubuntu 26.04 / Ubuntu 24.04 ===
mkdir -p ~/pqc00 && cd ~/pqc00
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc \
  -keyout key.pem -out cert.pem -days 1 -subj "/CN=localhost"
openssl s_server -accept 4433 -key key.pem -cert cert.pem -www > /dev/null 2>&1 &
sleep 1
echo | openssl s_client -connect 127.0.0.1:4433 2>/dev/null \
  | grep -E "Negotiated|Server Temp Key"
kill %1
```

- 첫 번째 `openssl` 명령은 시험용 자체 서명 인증서와 개인키를 만든다. 인증서의 서명은 기존 방식인 ECDSA(P-256)이다.
- `s_server`는 4433번 포트에서 시험용 TLS 서버를 백그라운드로 실행하고, `s_client`가 여기에 접속한다.
- `kill %1`은 백그라운드로 실행한 `s_server`를 종료한다.

| 서버 | 실행 결과 |
|---|---|
| Ubuntu 26.04 | `Negotiated TLS1.3 group: X25519MLKEM768` |
| Ubuntu 24.04 | `Server Temp Key: X25519, 253 bits` |

OpenSSL 3.5는 기본 그룹 목록의 첫 번째에 `X25519MLKEM768`을 둔다. 따라서 Ubuntu 26.04에서는 **아무 설정도 하지 않아도** 하이브리드 방식이 선택된다. 반면 OpenSSL 3.0에는 이 그룹이 없으므로 X25519가 선택된다. 두 버전은 출력 형식도 다르다(`Negotiated TLS1.3 group` / `Server Temp Key`).

> 26.04의 결과에서 **키 설정은 양자내성 방식이지만 인증서 서명은 여전히 ECDSA**라는 점에 주의한다. 키 설정이 양자내성 방식이라고 해서 서버 인증까지 양자내성 방식인 것은 아니다. 인증서를 ML-DSA로 바꾸는 작업은 13편에서 수행한다.
{: .prompt-warning }

## 5.3 정리

| 확인 항목 | Ubuntu 24.04 (전환 전) | Ubuntu 26.04 (전환 후) |
|---|---|---|
| OpenSSL | 3.0.13 | 3.5.5 |
| ML-KEM 지원 | 없음 | 512 / 768 / 1024 및 하이브리드 4종 |
| ML-DSA·SLH-DSA 지원 | 없음 | 15종 |
| TLS 기본 협상 | X25519 | X25519MLKEM768 |
| SSH 양자내성 키 설정 | sntrup761x25519 (비표준) | mlkem768x25519 (표준) |

---

# 6. 이 편의 정리

- 최신 브라우저와 OpenSSL 3.5 이상은 별도 설정 없이 TLS 1.3 하이브리드 그룹 `X25519MLKEM768`으로 키를 설정한다. 양자내성암호는 이미 배포된 기술이다.
- 같은 명령이라도 클라이언트와 서버의 소프트웨어 버전에 따라 키 설정 방식이 달라진다. 전환은 브라우저 한 곳이 아니라 **통신 경로 전체**의 문제이다.
- 양자내성암호의 적용 여부는 **지원 / 설정 / 사용**의 세 층위로 구분하여 확인한다.
- 키 설정이 양자내성 방식이어도 인증서 서명은 기존 방식일 수 있다.
- 다음 01편에서는 대칭키 암호, 공개키 암호, 해시, 전자서명, 키 캡슐화 메커니즘의 개념을 정리하고, 양자컴퓨터가 이 중 무엇을 위협하는지 판단하기 위한 기초를 마련한다.

---

# 확인 문제

> 1. Cloudflare 진단 페이지에서 `kex=X25519MLKEM768`이 출력되었다. 이에 대한 설명으로 **옳은** 것은?
>    ① 이 연결의 데이터는 ML-KEM-768로 직접 암호화된다
>    ② 이 연결의 서버 인증서는 ML-DSA로 서명되어 있다
>    ③ 이 연결의 공유 비밀은 X25519와 ML-KEM-768의 결과를 결합하여 만들어진다
>    ④ 이 연결은 TLS 1.2를 사용한다
{: .prompt-tip }

**정답:** **③** `X25519MLKEM768`은 두 방식의 공유 비밀을 결합하는 하이브리드 키 설정 그룹이다. 데이터는 이 공유 비밀에서 유도한 대칭키(AES 등)로 암호화되므로 ①은 틀리다. 키 설정 방식과 인증서 서명 방식은 별개이므로 ②도 틀리다(5.2절). `X25519MLKEM768` 그룹은 TLS 1.3에서만 정의되어 있으므로 ④도 틀리다(1.1절).

> 2. Ubuntu 24.04에서 `sudo apt update && sudo apt upgrade`를 실행한 뒤 5.2절의 실습을 다시 수행하였다. 예상되는 결과는?
>    ① OpenSSL이 3.5로 올라가 `X25519MLKEM768`이 협상된다
>    ② OpenSSL 3.0이 유지되어 여전히 `X25519`가 협상된다
>    ③ TLS 연결 자체가 실패한다
>    ④ `sntrup761x25519`가 협상된다
{: .prompt-tip }

**정답:** **②** Ubuntu LTS는 수명 동안 OpenSSL의 주 버전을 올리지 않으므로 패키지를 갱신해도 3.0이 유지된다(3.1절). `sntrup761x25519`는 TLS가 아니라 SSH의 키 설정 방식이다(4.3절).

> 3. 양자내성암호 적용 여부를 확인하는 방법과 그 층위의 연결이 **틀린** 것은?
>    ① `openssl list -kem-algorithms` – 지원
>    ② `ssh -Q kex` – 지원
>    ③ `openssl s_client`의 `Negotiated TLS1.3 group` 줄 – 사용
>    ④ `openssl version` – 사용
{: .prompt-tip }

**정답:** **④** `openssl version`은 라이브러리 버전만 보여 줄 뿐, 실제 연결에서 어떤 알고리즘이 협상되었는지는 알려 주지 않는다. 실제 사용 여부는 연결을 맺어 협상 결과를 확인해야 한다(4.1절).

> 4. Ubuntu 24.04의 OpenSSH 9.6에 대한 설명으로 **옳은** 것은?
>    ① 양자내성 키 설정 방식을 전혀 지원하지 않는다
>    ② NIST 표준인 `mlkem768x25519-sha256`을 지원한다
>    ③ 양자내성 방식인 `sntrup761x25519`를 지원하지만, 이는 NIST 표준 알고리즘이 아니다
>    ④ SSH는 TLS가 아니므로 양자컴퓨터의 위협과 무관하다
{: .prompt-tip }

**정답:** **③** OpenSSH는 9.0부터 sntrup761 기반 하이브리드를 기본값으로 사용하였다. 표준 ML-KEM 기반 방식은 10.0부터 기본값이다. SSH의 키 설정도 TLS와 마찬가지로 공개키 암호를 사용하므로 양자컴퓨터의 위협을 받는다(4.3절).

> 5. 5.2절에서 `-groups` 옵션을 사용하지 않은 이유로 가장 적절한 것은?
>    ① 이 옵션은 OpenSSL 3.5에서 제거되었다
>    ② 각 OpenSSL이 기본 설정으로 어떤 그룹을 선택하는지 관찰하기 위해서이다
>    ③ 옵션을 주면 TLS 1.2로 연결되기 때문이다
>    ④ 하이브리드 그룹은 옵션으로 지정할 수 없기 때문이다
{: .prompt-tip }

**정답:** **②** 실제 운영 환경의 대부분은 기본 설정을 사용하므로, 기본값이 무엇을 선택하는지가 전환 상태를 판단하는 출발점이 된다. `-groups X25519MLKEM768`처럼 그룹을 명시하는 방법은 12편에서 사용한다(5.2절).
