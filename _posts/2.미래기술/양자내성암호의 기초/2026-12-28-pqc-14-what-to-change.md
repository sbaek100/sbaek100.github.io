---
title: "[양자내성암호의 기초] 14. 전환 이론 ①: 무엇을 바꾸는가 — 암호자산 인벤토리, CBOM, 의존성 분석"
date: 2026-12-28 09:00:00 +0900
categories:
  - 2.미래기술
  - 양자내성암호의 기초
tags:
  - PQC
  - 양자내성암호
  - 암호 전환
  - 암호자산 인벤토리
  - CBOM
  - CycloneDX
  - 암호 민첩성
  - testssl.sh
math: true
mermaid: false
---

> 11~13편에서는 키 설정과 인증서를 양자내성 방식으로 바꾸는 기술을 체험하였다. 그러나 실제 기관에서 전환이 어려운 이유는 기술보다 **어디에 무엇이 있는지 모른다**는 데 있다. 이 편에서는 과거의 암호 전환이 남긴 교훈에서 출발하여, 양자컴퓨터 때문에 바꾸어야 하는 것과 바꾸지 않아도 되는 것을 구분하고, 실습망 전체를 하나의 기관으로 보고 암호자산을 조사한다. 스캔과 설문으로 인벤토리를 만들고, 이를 국제 표준 형식의 암호자산 명세서(CBOM)로 바꾼 뒤, 의존 그래프로 '오래 지켜야 할 데이터가 어떤 취약한 알고리즘에 기대고 있는가'를 찾는다.
{: .prompt-info }

## 학습 목표

이 편을 마치면 다음을 할 수 있다.

1. 과거의 암호 전환(DES→AES, SHA-1, RSA-1024) 사례에서 전환에 걸리는 시간과 지연의 원인을 설명할 수 있다.
2. 양자컴퓨터에 대해 교체해야 하는 암호와 유지할 수 있는 암호를 구분하고, 허용·한시적 허용·금지와 deprecated·disallowed 같은 상태 용어를 설명할 수 있다.
3. 암호가 쓰이는 다섯 지점과 인벤토리의 조사 항목을 설명하고, 네트워크 스캔·호스트 점검·설문으로 실습망의 인벤토리를 만들 수 있다.
4. '지원', '설정', '협상(사용)'의 차이와 점검 도구의 한계를 실측 결과로 설명할 수 있다.
5. 인벤토리를 CycloneDX 1.6 형식의 CBOM으로 바꾸고 공식 스키마로 검증하며, 자동 도구로 CBOM을 보강하고 그 한계를 설명할 수 있다.
6. 키 사슬과 의존 그래프로 데이터의 노출 경로를 찾고, 그 근거를 증명의 흐름에 따라 설명할 수 있다.

---

## 0. 실습 환경

**표 14-1.** 실습 환경

| 장비 | 주소 | 이 편에서 맡는 역할 |
|---|---|---|
| Kali Linux | `192.168.0.10` | 점검자: testssl.sh 3.2, sslyze 6.3, OpenSSH 10.3 클라이언트, Python 분석 |
| Ubuntu 24.04 LTS | `192.168.0.30` | 레거시 시스템: `web-legacy`(nginx 1.24, OpenSSL 3.0, RSA-2048), `ssh-legacy`(OpenSSH 9.6) |
| Ubuntu 26.04 LTS | `192.168.0.31` | 전환된 시스템: `web-pqc`(12편의 하이브리드 TLS 서버), `ssh-pqc`(OpenSSH 10.2) |

이 편에서는 실습망 전체를 하나의 가상 기관으로 본다(그림 14-1). 이름이 붙은 스크립트(예: `scan_tls.sh`)는 해당 장비에서 `nano 이름`으로 저장한 뒤 `bash 이름`(Python은 `python3 이름`)으로 실행한다. 표 14-1의 버전은 실측 당시의 것이며, Kali 저장소는 계속 갱신된다. 서버 네 개는 스캔으로 조사하고, 스캔으로 보이지 않는 백업·펌웨어·인사 응용 시스템은 담당자에게 물어 얻은 설문 결과로 보충한다. Kali에 점검 도구를 설치하고 실습 폴더를 만든다.

```bash
# === Kali ===
sudo apt update && sudo apt install -y testssl.sh sslyze python3-venv
mkdir -p ~/pqc/14 && cd ~/pqc/14
```

두 Ubuntu 서버에도 실습 폴더를 만든다. 서버에서 실행하는 스크립트(`legacy_web.sh`, `collect_local.sh`)는 이 폴더에 저장한다.

```bash
# === Ubuntu 26.04 / Ubuntu 24.04 ===
mkdir -p ~/pqc/14 && cd ~/pqc/14
```

![14편 실습 구성. Kali(192.168.0.10)는 testssl.sh 3.2, sslyze 6.3, OpenSSH 10.3 클라이언트와 Python 분석 도구를 쓰는 점검자이다. Ubuntu 24.04(192.168.0.30)는 nginx 1.24와 OpenSSL 3.0, RSA-2048 인증서를 쓰는 web-legacy와 OpenSSH 9.6의 ssh-legacy를 둔 레거시 시스템이다. Ubuntu 26.04(192.168.0.31)는 nginx 1.28과 OpenSSL 3.5로 하이브리드 키 설정을 하는 web-pqc와 OpenSSH 10.2의 ssh-pqc를 둔 전환된 시스템이다. 스캔은 실습망 안에서, 사전 승인을 받은 대상에만 한다.](/assets/img/posts/2026-12-28-pqc-14-topology.svg){: width="860" height="300" }
_그림 14-1. 14편 실습 구성_

---

# 1. 암호 전환의 역사와 대상

## 1.1 [이론] 과거의 암호 전환

> **정의 14.1 (암호 전환)** **암호 전환**(cryptographic transition 또는 migration)은 정보시스템이 쓰는 암호 알고리즘이나 그 파라미터를 더 안전한 것으로 바꾸는 조직적 과정이다. 새 표준의 제정, 제품과 라이브러리의 지원, 시스템별 적용과 검증, 옛 방식의 사용 중지까지를 모두 포함한다.

양자내성암호로의 전환은 처음 겪는 일이 아니다. 그림 14-2와 표 14-2는 대표적인 과거의 전환을 정리한 것이다.

![과거의 암호 전환. DES는 1977년 FIPS 46으로 제정되었고 2001년 AES 표준이 나온 뒤 2005년 폐지되었다. 3중 DES는 AES 이후에도 22년 더 쓰이다가 2023년 말 암호화 사용이 금지되었다. MD5는 2004년 충돌이 발표되었고 2012년 Flame 악성코드가 MD5 충돌로 위조한 인증서를 썼다. SHA-1은 2005년 이론 공격, 2013년 서명 생성 금지, 2017년 실제 충돌을 거쳐 2030년 퇴출 예정이다. RSA-1024는 2011~2013년 사용 중단 권고 후 금지되었다. NIST IR 8547은 표준화에서 정보시스템에 완전히 통합되기까지 역사적으로 10~20년이 걸렸다고 기술한다.](/assets/img/posts/2026-12-28-pqc-14-history.svg){: width="860" height="360" }
_그림 14-2. 과거의 암호 전환_

**표 14-2.** 과거의 주요 암호 전환

| 대상 | 계기 | 대체 | 퇴출 | 걸린 시간(기산점) |
|---|---|---|---|---|
| DES(1977) | 56비트 키의 전수 조사 가능 | AES(FIPS 197, 2001-11) | FIPS 46-3 폐지(2005-05) | AES 공모(1997)부터 8년 |
| 3중 DES | 64비트 블록, 느린 속도 | AES | 암호화 금지(2023년 말) | AES 표준 이후 22년 |
| SHA-1 | 이론 공격(2005), 실제 충돌 SHAttered(2017) | SHA-2, SHA-3 | 서명 생성 금지(2013년 말), 전면 퇴출 목표(2030년 말) | 이론 공격 이후 25년 |
| RSA-1024 | 80비트 안전성의 부족 | RSA-2048 이상, ECC | 서명 생성 금지(2013년 말, SP 800-131A) | 사용 중단 권고 3년 |

이 사례들에서 세 가지 교훈을 얻을 수 있다.

1. **표준의 발표는 전환의 시작일 뿐이다.** AES가 2001년에 나왔지만 3중 DES는 2023년까지 쓰였다. NIST IR 8547은 알고리즘의 표준화에서 정보시스템에 완전히 통합되기까지 역사적으로 10~20년이 걸렸다고 기술한다.
2. **위험은 실제 공격이 발표되기 전부터 쌓인다.** SHA-1은 2005년에 이론적 공격이 나왔고, 실제 충돌은 12년 뒤인 2017년에 시연되었다. 그 사이 SHA-1을 계속 쓴 시스템은 공격자의 능력이 공개되지 않았을 뿐 이미 위험하였다. MD5는 충돌 발표 8년 뒤인 2012년, Flame 악성코드가 새로운 변형의 선택 접두(chosen-prefix) 충돌 공격으로 마이크로소프트 루트로 이어지는 코드 서명용 인증서를 위조하는 데 쓰였다.
3. **어디에 쓰는지 모르면 바꿀 수 없다.** 전환이 늦어지는 가장 흔한 원인은 알고리즘이 응용 코드, 장비 펌웨어, 데이터 형식 속에 흩어져 있어 그 위치를 파악하지 못하는 것이다. 이 편의 중심 주제인 인벤토리가 여기서 나온다.

양자컴퓨터에 대한 전환은 SHA-1의 경우와 구조가 비슷하다. 암호 해독 가능한 양자컴퓨터(CRQC, 02편 정의 02.2)가 아직 없다는 것은 공격 능력이 공개되지 않았다는 뜻일 뿐이며, 지금 기록된 암호문은 나중에 해독될 수 있다(HNDL, 02편 정의 02.6). 전환에 10~20년이 걸린다면 지금 시작해도 이르지 않다는 것이 02편 모스카 부등식(정리 02.5)이 말해 주는 바였다.

## 1.2 [이론] 무엇을 바꾸는가

양자컴퓨터가 위협하는 것은 모든 암호가 아니다. 그림 14-3과 같이 두 부류를 구분해야 한다.

- **공개키 암호는 교체 대상이다.** RSA, 유한체 디피-헬만(DH), 타원곡선 디피-헬만(ECDH, X25519 포함), ECDSA, EdDSA(Ed25519 포함)는 모두 인수분해나 이산로그 문제에 기대므로, 쇼어 알고리즘(02편)으로 다항 시간에 깨진다. 키 길이를 늘려도 해결되지 않으므로 ML-KEM, ML-DSA, SLH-DSA 같은 양자내성 방식으로 바꾸어야 한다.
- **대칭키 암호와 해시 함수는 유지하되 길이를 검토한다.** AES, ChaCha20, SHA-2, SHA-3, HMAC에 대한 알려진 범용 양자 공격은 그로버 알고리즘 계열의 많아야 제곱근 수준 가속뿐이며, 그마저 병렬화 효율이 나빠 실질적인 위협은 작다(02편 따름정리 02.4). 따라서 이들은 교체가 아니라 키 길이와 출력 길이의 정책 문제로 다룬다. 한국의 「암호 안전성 기준」 초안은 128비트 대칭키를 계속 허용하되 2031년부터 192비트 이상을 권장하고, 미국 CNSA 2.0은 AES-256과 SHA-384 이상을 요구한다.

![무엇을 바꾸는가. 공개키 암호는 교체 대상으로, 키 설정의 RSA 키 전송·DH·ECDH(X25519, P-256)와 전자서명의 RSA·ECDSA·EdDSA(Ed25519)가 쇼어 알고리즘으로 다항 시간에 깨지므로 ML-KEM, ML-DSA, SLH-DSA(하이브리드 포함)로 바꾼다. 대칭키 암호와 해시(AES-128·256, ChaCha20, SHA-256·384, HMAC)는 그로버 알고리즘의 제곱근 가속뿐이고 병렬화 효율이 나쁘므로 유지하되 키·출력 길이의 정책을 검토한다. 인벤토리의 양자 취약 판정은 공개키 항목에만 붙이며, 대칭키와 해시를 공개키와 같은 수준으로 취약하다고 분류하지 않는다.](/assets/img/posts/2026-12-28-pqc-14-whatchange.svg){: width="860" height="330" }
_그림 14-3. 교체 대상과 유지 대상_

민간 가이드 초안(과학기술정보통신부·한국인터넷진흥원, 2026년 12월)도 대칭키와 해시를 공개키와 같은 수준으로 취약하다고 분류하는 것은 적절하지 않다고 밝히고 있다. 인벤토리에서 AES를 RSA와 같은 '양자 취약' 칸에 넣으면 전환 대상이 부풀려지고 정작 급한 항목이 묻힌다.

## 1.3 [이론] 상태 용어

전환 정책은 알고리즘마다 시간에 따른 상태를 정한다.

> **정의 14.2 (알고리즘의 사용 상태)** 미국 NIST는 알고리즘의 사용 상태를 **허용**(acceptable), **사용 중단 권고**(deprecated: 쓸 수는 있으나 위험을 감수해야 하며 퇴출을 준비해야 함), **금지**(disallowed: 새로운 보호에 쓸 수 없음), **레거시 사용**(legacy use: 과거에 보호된 데이터의 복호나 서명 검증에만 쓸 수 있음)으로 구분한다(SP 800-131A). 한국의 「암호 안전성 기준」 초안(2026년 11월)은 **허용**, **한시적 허용**, **제한**(이미 보호된 데이터의 처리에만 사용), **금지**의 4단계를 쓴다.

두 체계를 양자 취약 공개키 방식에 적용하면 그림 14-4와 같다. NIST IR 8547 최종판(2026년 10월)은 112비트 이상의 안전성을 가진 양자 취약 서명·키 설정 방식을 모두 2030년 이후 사용 중단 권고, 2035년 이후 금지로 정하였다. 한국 초안은 112비트 이상의 기존 공개키 방식을 2030년 12월까지 허용, 2031년 1월부터 한시적 허용, 2036년 1월부터 단독 사용 금지로 둔다. 두 체계의 '레거시 사용'과 '제한'은 같은 생각, 즉 **새로 보호하는 데는 쓰지 않되 이미 보호된 데이터를 읽는 데는 쓸 수 있게 한다**는 생각을 표현한 것이다. 이 구분은 전환 계획에서 중요하다. 한국 초안에서 기존 공개키 방식은 '제한'을 거치지 않고 2036년 1월에 금지로 넘어가므로, 그 이전에 RSA로 서명된 문서를 검증하거나 RSA로 래핑된 기존 데이터를 읽는 기능을 언제까지 어떻게 유지할지(재서명·장기 서명 갱신·재암호화 등)는 기관이 전환 계획에서 따로 정해야 한다.

![상태 용어. 한국 초안(2026-11)은 기존 공개키 방식을 2030년 12월까지 허용, 2031년 1월부터 한시적 허용, 2036년 1월부터 금지로 둔다. NIST IR 8547(2026-10)은 2030년까지 허용, 2030년 이후 사용 중단 권고(deprecated), 2035년 이후 금지(disallowed)로 둔다. 한국 초안 4단계 중 제한(이미 보호된 데이터의 처리에만 사용)은 112비트 대칭 계열 등에 적용되는 단계로 NIST의 legacy use(과거 데이터의 복호·서명 검증만 허용)에 대응한다. 대상은 112비트 이상 기존 공개키 방식(RSA, ECDSA, DH, ECDH 등)의 단독 사용이며 NIST는 EdDSA도 포함한다.](/assets/img/posts/2026-12-28-pqc-14-status.svg){: width="860" height="340" }
_그림 14-4. 상태 용어와 일정_

---

# 2. 암호는 어디에 있는가

## 2.1 [이론] 암호자산과 다섯 사용 지점

> **정의 14.3 (암호자산)** **암호자산**(cryptographic asset)은 정보시스템 안에서 암호 기능을 제공하거나 그 기능에 쓰이는 구성 요소로서, 알고리즘, 키, 인증서, 프로토콜, 암호 라이브러리·모듈을 포함한다.

국가정보원·국가보안기술연구소의 「PQC 전환 가이드북」 초안(2026년 11월)은 암호가 쓰이는 곳을 **전송**, **PKI**, **응용**, **전용 기기**, **데이터**의 다섯 지점으로 나누어 점검하도록 한다(그림 14-5). 이 구분이 유용한 것은 지점마다 조사 방법이 다르기 때문이다. 전송 계층의 TLS·SSH는 네트워크에서 스캔할 수 있지만, 응용 코드 안의 JWT 서명, 장비 펌웨어의 서명 키, 백업 파일의 키 래핑은 밖에서 보이지 않는다. 특히 HSM, IoT, 산업 제어(OT) 장비 같은 전용 기기는 교체 주기가 길어(OT·ICS는 10~20년, 민간 가이드 초안) 지금 도입하는 제품이 CRQC 시대까지 쓰일 수 있으므로 조달 단계부터 고려해야 한다.

![암호가 쓰이는 다섯 지점(PQC 전환 가이드북 초안). 전송(TLS, SSH, VPN의 IKE; 웹, 원격 접속, 기관 간 연동), PKI(인증서, CA, 서명 키; 서버 인증서, 코드 서명과 전자서명), 응용(라이브러리, API, 토큰; JWT 서명, 앱 내부 암호화), 전용 기기(HSM, IoT, OT, 스마트카드; 펌웨어 서명, 교체 주기 10~20년), 데이터(저장 암호화, 백업, 키 래핑; DB·백업·아카이브의 키 보호). 실습망에서 전송(TLS 2곳, SSH 2곳)과 PKI(인증서 2개)는 스캔으로 찾고, 응용(JWT)·전용 기기(펌웨어)·데이터(백업)는 담당자 설문으로 채운다. 스캔만으로는 다섯 지점 중 둘밖에 보이지 않는다.](/assets/img/posts/2026-12-28-pqc-14-points.svg){: width="860" height="330" }
_그림 14-5. 암호가 쓰이는 다섯 지점_

## 2.2 [이론] 암호자산 인벤토리

> **정의 14.4 (암호자산 인벤토리)** **암호자산 인벤토리**(cryptographic inventory)는 조직이 쓰는 암호자산을 시스템별로 빠짐없이 기록하고 각 항목의 위치, 용도, 알고리즘, 담당자, 전환 상태를 관리하는 목록이다.

민간 가이드 초안은 인벤토리의 조사 항목으로 **정보시스템, 알고리즘, 모듈·라이브러리, 프로토콜, 인증서·키, 운영 환경**의 여섯 가지를 제시한다(그림 14-6). 이를 채우는 방법은 크게 네 가지이다.

- **네트워크 스캔**: 밖에서 실제로 제공되는 프로토콜과 알고리즘을 본다. 실제 동작의 증거이지만, 열려 있는 서비스만 보인다.
- **호스트 점검**: 서버 안에서 설정 파일과 소프트웨어 버전을 본다. 설정은 보이지만 실제 동작과 다를 수 있다(3.3절).
- **담당자 설문**: 백업, 펌웨어, 응용 내부처럼 스캔으로 보이지 않는 곳을 담당자에게 묻는다.
- **코드·바이너리 분석**: 소스 코드와 배포 이미지에서 암호 호출과 키를 찾는다(정적 분석, 소프트웨어 구성 분석).

조사 자체도 보안 원칙을 따라야 한다. 스캔은 사전 승인을 받은 대상에만 하고, 산업 제어 장비처럼 예기치 않은 패킷에 취약한 시스템에는 능동 스캔을 피하며, 비밀키의 값은 수집하지 않는다. 인벤토리에는 '어떤 키가 어디에 있는가'를 적을 뿐 키 자체를 적지 않는다.

![암호자산 인벤토리. 조사 항목 6가지(민간 가이드 표13)는 정보시스템(이름, 담당, 중요도), 알고리즘(RSA-2048, X25519 등), 모듈·라이브러리(OpenSSL 3.0 등), 프로토콜(TLS 1.3, SSH 등), 인증서·키(종류, 길이, 만료), 운영 환경(OS, 장비, 위치)이다. 수집 방법은 네트워크 스캔(밖에서 본 실제 제공, testssl과 ssh), 호스트 점검(설정과 버전, nginx -T와 sshd -T), 담당자 설문(백업, 펌웨어, 앱처럼 보이지 않는 곳), 코드·바이너리 분석(소스와 이미지 속 키와 호출, SAST와 SCA)이다. 비밀키 값은 수집하지 않고, 스캔 전 승인을 받으며, OT 장비는 능동 스캔을 피한다.](/assets/img/posts/2026-12-28-pqc-14-inventory.svg){: width="860" height="350" }
_그림 14-6. 인벤토리의 조사 항목과 수집 방법_

---

# 3. 실습망의 인벤토리 수집

## 3.1 [체험] 레거시 서버 준비 (Ubuntu 24.04)

조사 대상을 갖추기 위해 Ubuntu 24.04에 전형적인 레거시 HTTPS 서버를 만든다. 민간 가이드 초안의 인벤토리 예시에 나오는 'Nginx 1.24, OpenSSL 3.0, RSA 2048, TLS 1.3' 구성과 같다.

```bash
# === Ubuntu 24.04 ===
# legacy_web.sh : a typical legacy HTTPS server (nginx 1.24, OpenSSL 3.0, RSA-2048 certificate)
sudo apt install -y nginx > /dev/null
sudo mkdir -p /etc/nginx/legacy
sudo openssl req -x509 -newkey rsa:2048 -noenc -days 365 -subj "/CN=legacy.lab" \
  -addext "subjectAltName=DNS:legacy.lab,IP:192.168.0.30" \
  -keyout /etc/nginx/legacy/key.pem -out /etc/nginx/legacy/cert.pem 2>/dev/null
sudo tee /etc/nginx/sites-available/legacy > /dev/null <<'CONF'
server {
    listen 443 ssl;
    server_name legacy.lab;
    ssl_certificate     /etc/nginx/legacy/cert.pem;
    ssl_certificate_key /etc/nginx/legacy/key.pem;
    root /var/www/html;
}
CONF
sudo ln -sf /etc/nginx/sites-available/legacy /etc/nginx/sites-enabled/legacy
sudo nginx -t 2>&1 | tail -1
sudo nginx -t -q && sudo systemctl reload-or-restart nginx
```

```text
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

이 서버는 15편에서 단계적으로 전환할 대상이므로 실습이 끝나도 지우지 않는다.

## 3.2 [체험] 서버 안에서 보기: 호스트 점검 (Ubuntu 26.04, Ubuntu 24.04)

각 서버에서 운영체제, OpenSSL·nginx·OpenSSH의 버전, nginx의 TLS 설정, sshd의 키 설정 알고리즘 선호 순서(앞의 세 개)를 출력한다. `nginx -T`는 설정을 검사하면서 include된 모든 설정 파일의 내용을 차례로(상속이 해석되지 않은 원문 그대로), `sshd -T`는 기본값까지 반영한 유효 설정을 보여 준다.

```bash
# === Ubuntu 26.04 / Ubuntu 24.04 ===
# collect_local.sh : what the server itself says about its cryptography (run on each server)
. /etc/os-release; echo "os       : $PRETTY_NAME"
echo "openssl  : $(openssl version | cut -d' ' -f1-2)"
echo "nginx    : $(nginx -v 2>&1 | cut -d' ' -f3)"
sudo nginx -T 2>/dev/null | grep -E '^\s*ssl_(protocols|ecdh_curve|certificate) ' | sed 's/^\s*//; s/ *#.*//; s/  */ /g; s/^/nginx    : /' | sort -u
echo "openssh  : $(ssh -V 2>&1 | cut -d, -f1)"
sudo sshd -T 2>/dev/null | grep -E '^kexalgorithms ' | cut -d' ' -f2 | tr ',' '\n' | head -3 | sed 's/^/sshd kex: /'
```

Ubuntu 26.04의 결과는 다음과 같다.

```text
os       : Ubuntu 26.04.1 LTS
openssl  : OpenSSL 3.5.5
nginx    : nginx/1.28.3
nginx    : ssl_certificate /etc/nginx/pqc/cert.pem;
nginx    : ssl_ecdh_curve X25519MLKEM768:X25519;
nginx    : ssl_protocols TLSv1.2 TLSv1.3;
nginx    : ssl_protocols TLSv1.3;
openssh  : OpenSSH_10.2p1 Ubuntu-2ubuntu3.8
sshd kex: mlkem768x25519-sha256
sshd kex: sntrup761x25519-sha512
sshd kex: sntrup761x25519-sha512@openssh.com
```

Ubuntu 24.04의 결과는 다음과 같다.

```text
os       : Ubuntu 24.04.4 LTS
openssl  : OpenSSL 3.0.13
nginx    : nginx/1.24.0
nginx    : ssl_certificate /etc/nginx/legacy/cert.pem;
nginx    : ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;
openssh  : OpenSSH_9.6p1 Ubuntu-3ubuntu13.20
sshd kex: sntrup761x25519-sha512@openssh.com
sshd kex: curve25519-sha256
sshd kex: curve25519-sha256@libssh.org
```

26.04에서 `ssl_protocols`가 두 줄 나온 것은 `nginx.conf`의 http 블록 설정(TLSv1.2 TLSv1.3)과 12편 사이트의 server 블록 설정(TLSv1.3)이 모두 있기 때문이며, 해당 사이트에는 더 안쪽 블록인 server 블록의 설정이 적용된다. 24.04의 `nginx.conf`에는 TLS 1.0과 1.1까지 적혀 있다. sshd는 26.04가 `mlkem768x25519-sha256`을, 24.04가 `sntrup761x25519-sha512@openssh.com`을 가장 앞에 둔다. 두 sshd의 설정 파일에는 키 설정 알고리즘이 적혀 있지 않으며, 이 값들은 모두 기본값이다. 이처럼 설정 파일만 검색해서는 기본값으로 켜진 알고리즘을 놓친다.

## 3.3 [체험] 네트워크에서 보기: TLS 스캔 (Kali)

이제 점검자의 위치에서 두 웹 서버를 본다. testssl.sh로 제공되는 프로토콜 버전과 키 설정 그룹, 서명 알고리즘을 확인하고, `openssl s_client`로 받은 인증서의 공개키와 서명 알고리즘을 확인한다.

```bash
# === Kali ===
# scan_tls.sh : look at each TLS server from the network (protocols, key establishment, certificate)
mkdir -p ~/pqc/14 && cd ~/pqc/14
cat > tls_targets.txt <<'LIST'
web-pqc     192.168.0.31 443
web-legacy  192.168.0.30 443
LIST
while read name host port; do
  echo "### $name"
  testssl --quiet --color 0 --warnings off --nodns min -p -f $host:$port < /dev/null 2>&1 \
    | grep -E '^ (SSLv[23]|TLS 1(\.[123])?) |KEMs offered|Elliptic curves offered|TLS 1.3 sig_algs' | sed 's/   */  /g'
  echo | openssl s_client -connect $host:$port 2>/dev/null | openssl x509 -noout -text \
    | grep -E 'Public Key Algorithm|Public-Key|Signature Algorithm' | sed 's/^ *//' | sort -u
done < tls_targets.txt
```

```bash
# === Kali ===
cd ~/pqc/14
nano scan_tls.sh         # paste the script above
bash scan_tls.sh
```

```text
### web-pqc
 SSLv2  not offered (OK)
 SSLv3  not offered (OK)
 TLS 1  not offered
 TLS 1.1  not offered
 TLS 1.2  not offered
 TLS 1.3  offered (OK): final
 KEMs offered  X25519MLKEM768
 Elliptic curves offered:  X25519
 TLS 1.3 sig_algs offered:  ECDSA+SHA256
Public-Key: (256 bit)
Public Key Algorithm: id-ecPublicKey
Signature Algorithm: ecdsa-with-SHA256
### web-legacy
 SSLv2  not offered (OK)
 SSLv3  not offered (OK)
 TLS 1  not offered
 TLS 1.1  not offered
 TLS 1.2  offered (OK)
 TLS 1.3  offered (OK): final
 KEMs offered  None
 Elliptic curves offered:  prime256v1 secp384r1 secp521r1 X25519 X448
 TLS 1.2 sig_algs offered:  RSA-PSS-RSAE+SHA256 RSA-PSS-RSAE+SHA384
 TLS 1.3 sig_algs offered:  RSA-PSS-RSAE+SHA256 RSA-PSS-RSAE+SHA384
Public-Key: (2048 bit)
Public Key Algorithm: rsaEncryption
Signature Algorithm: sha256WithRSAEncryption
```

두 서버의 차이가 분명하다. `web-pqc`는 TLS 1.3만 제공하고 하이브리드 그룹 `X25519MLKEM768`을 제공한다(`KEMs offered`). `web-legacy`는 KEM이 없고(`None`) 고전 곡선만 제공하며, 인증서는 RSA-2048이다.

호스트 점검 결과와 비교하면 중요한 차이가 하나 보인다. 24.04의 `nginx.conf`에는 TLS 1.0·1.1이 적혀 있지만 스캔 결과는 `not offered`이다. OpenSSL 3.0은 SHA-1·MD5에 기대는 TLS 1.0·1.1을 보안 수준(security level) 1 이상에서 허용하지 않고, Ubuntu는 기본 보안 수준을 2로 높여 두었으므로, 설정에 적힌 버전이 실제로는 제공되지 않는다. 반대 방향의 경우도 있다. 3.2절에서 보았듯이 sshd는 설정 파일에 아무것도 적혀 있지 않아도 기본값으로 여러 알고리즘을 제공한다. **설정 파일만으로 만든 인벤토리는 양쪽 방향으로 틀릴 수 있다.**

## 3.4 [체험] SSH의 세 층: 지원, 설정, 협상 (Kali)

00편 정의 00.5(12편 4.1절)에서 지원·설정·사용의 세 층위를 구분하였다. SSH에서는 같은 '알고리즘 목록'이 이 세 층위로 나뉘며, 사용 층위는 실제 **협상** 결과로 확인한다. 민간 가이드 초안은 이를 `ssh -Q`(지원), `sshd -T`(유효 설정), `ssh -vvv`(실제 협상)의 세 층으로 구분하여 점검하도록 한다. 3.2절에서 서버의 유효 설정을 보았으므로, 여기서는 클라이언트의 지원 목록과 실제 협상 결과, 서버가 가진 호스트 키 종류를 본다. 서버에 로그인할 필요는 없으며, 협상이 끝난 뒤 인증 단계에서 실패해도 키 설정 결과는 이미 기록된다.

```bash
# === Kali ===
# scan_ssh.sh : three layers of SSH evidence - what the client supports, what is negotiated, which host keys exist
cd ~/pqc/14
cat > ssh_targets.txt <<'LIST'
ssh-pqc     192.168.0.31 22
ssh-legacy  192.168.0.30 22
LIST
echo "client supports : $(ssh -Q kex | grep -E 'mlkem|sntrup' | tr '\n' ' ')"
while read name host port; do
  echo "### $name"
  ssh -n -vvv -p $port -o ConnectTimeout=5 -o BatchMode=yes -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
      nobody@$host true 2>&1 | grep -E 'remote software version|kex: algorithm|kex: host key algorithm' \
      | sed 's/^debug1: //; s/Remote protocol version 2.0, remote software version /server          : /'
  ssh-keyscan -T 5 -p $port $host 2>/dev/null | grep -v '^#' | awk '{print "host key        : " $2}' | sort -u
done < ssh_targets.txt
```

```text
client supports : sntrup761x25519-sha512 sntrup761x25519-sha512@openssh.com mlkem768x25519-sha256
### ssh-pqc
server          : OpenSSH_10.2p1 Ubuntu-2ubuntu3.8
kex: algorithm: mlkem768x25519-sha256
kex: host key algorithm: ssh-ed25519
host key        : ecdsa-sha2-nistp256
host key        : ssh-ed25519
host key        : ssh-rsa
### ssh-legacy
server          : OpenSSH_9.6p1 Ubuntu-3ubuntu13.20
kex: algorithm: sntrup761x25519-sha512@openssh.com
kex: host key algorithm: ssh-ed25519
host key        : ecdsa-sha2-nistp256
host key        : ssh-ed25519
host key        : ssh-rsa
```

두 서버 모두 양자내성 하이브리드 키 설정으로 협상되었지만 그 성격은 다르다. `ssh-pqc`는 NIST 표준 ML-KEM을 쓰는 `mlkem768x25519-sha256`이고, `ssh-legacy`는 OpenSSH 9.0부터 기본값이 된 `sntrup761x25519-sha512@openssh.com`으로, NIST 표준이 아닌 NTRU Prime 기반이다(4.1절의 인벤토리에는 접미사를 빼고 정규화한 이름으로 적는다). 인벤토리에는 '양자내성임'뿐 아니라 '표준인지'도 기록해야 한다. 한편 두 서버의 호스트 인증은 모두 `ssh-ed25519`이며, 서버는 RSA·ECDSA·Ed25519 호스트 키를 모두 가지고 있다. 키 설정은 이미 양자내성이지만 **인증은 여전히 양자 취약**하다는 점은 13편의 결론과 같다(그림 14-7). 4.1절의 인벤토리 예시에는 협상된 Ed25519만 적었지만, 서버가 가진 RSA·ECDSA 호스트 키도 다른 클라이언트와의 연결에 쓰일 수 있으므로 실제 인벤토리에는 함께 적어야 한다.

![지원과 사용은 다르다: 세 층의 증거(실측). ① 지원: ssh -Q kex로 본 Kali 클라이언트는 sntrup761과 mlkem768을 지원하지만, 목록에 있다는 것만으로는 실제로 쓰는지 알 수 없다. ② 설정: sshd -T로 본 서버 유효 설정은 26.04가 mlkem768x25519, 24.04가 sntrup761을 우선하며, 설정 파일에 없어도 기본값으로 켜져 있을 수 있다. ③ 협상: ssh -vvv의 kex: algorithm은 26.04가 mlkem768x25519-sha256, 24.04가 sntrup761x25519로, 이 연결에서 실제로 쓴 것이며 인벤토리의 근거가 된다. TLS도 같아서 24.04의 nginx.conf에는 ssl_protocols TLSv1 TLSv1.1이 적혀 있지만 스캔 결과 TLS 1.0과 1.1은 not offered이다. OpenSSL 3.0의 보안 수준이 막기 때문이며, 설정 파일만 보면 틀린 인벤토리가 된다.](/assets/img/posts/2026-12-28-pqc-14-layers.svg){: width="860" height="380" }
_그림 14-7. 지원, 설정, 협상의 세 층_

## 3.5 [체험] 도구가 보는 것과 보지 못하는 것 (Kali)

같은 서버를 세 도구로 점검하여 결과가 같은지 확인한다. `web-pqc`를 testssl.sh, sslyze, openssl로 차례로 점검한다.

```bash
# === Kali ===
cd ~/pqc/14
# tool_gap.sh : the same server seen through three tools - a tool that does not know ML-KEM cannot report it
S=192.168.0.31
testssl --quiet --color 0 --warnings off --nodns min -f $S:443 < /dev/null > testssl_out.txt 2>&1
echo "testssl 3.2 : $(grep 'KEMs offered' testssl_out.txt | sed 's/  */ /g')"
echo "sslyze 6.3  : $(sslyze --elliptic_curves $S:443 2>/dev/null | grep 'Supported curves' | sed 's/  */ /g')"
echo "openssl 3.6 : $(echo | openssl s_client -connect $S:443 2>/dev/null | grep 'Negotiated TLS1.3 group')"
```

```text
testssl 3.2 :  KEMs offered X25519MLKEM768
sslyze 6.3  :  Supported curves: X25519
openssl 3.6 : Negotiated TLS1.3 group: X25519MLKEM768
```

sslyze 6.3은 `X25519`만 지원한다고 보고한다. ML-KEM 하이브리드 그룹을 시험할 줄 모르기 때문에, 서버가 실제로 협상하는 `X25519MLKEM768`이 결과에서 빠진 것이다(그림 14-8). 이 결과를 그대로 인벤토리에 옮기면 이미 전환된 서버를 '고전 키 설정만 쓰는 서버'로 잘못 기록하게 된다. 마찬가지로, 도구의 시험 목록에 없는 고전 알고리즘(예: Brainpool 곡선)도 같은 방식으로 빠질 수 있다. 이 결과는 Kali 저장소의 sslyze 6.3 기준이며, 도구의 이후 판이 하이브리드 그룹 점검을 지원하면 같은 서버에 대해 다른 결과가 나올 수 있다. 이 차이 자체가 도구의 버전을 함께 기록해야 하는 이유이다. 따라서 인벤토리에는 결과와 함께 **어떤 도구의 어느 버전으로 점검했는지**를 기록하고, 도구의 결과가 엇갈리면 실제 핸드셰이크로 확인해야 한다.

![같은 서버, 다른 답(실측). X25519MLKEM768:X25519로 설정된 web-pqc(192.168.0.31:443)를 점검하면 testssl.sh 3.2는 KEMs offered X25519MLKEM768로 하이브리드 그룹을 보고하고, sslyze 6.3은 ML-KEM 그룹을 몰라 Supported curves X25519만 보고하며, openssl 3.6의 실제 협상 결과는 X25519MLKEM768이다. 도구의 버전과 지원 범위도 인벤토리 기록의 일부이며, 결과가 엇갈리면 openssl s_client로 실제 핸드셰이크를 확인한다.](/assets/img/posts/2026-12-28-pqc-14-toolgap.svg){: width="860" height="300" }
_그림 14-8. 점검 도구에 따른 결과의 차이_

---

# 4. 판정과 CBOM

## 4.1 [체험] 인벤토리 작성과 양자 취약성 판정 (Kali)

3절의 스캔 결과와 담당자 설문 결과를 하나의 표로 모은다. 아래 `inventory.csv`는 채워 넣은 예시이다. `T`와 `S`로 시작하는 행은 3절의 실측 결과를 옮긴 것이고(`source`가 `scan`. 단, `T3`의 암호 스위트는 위 출력에 없으며 `openssl s_client` 출력의 `Ciphersuite` 줄로 확인한 값이다. `T5`는 TLS 1.2에서 제공되는 곡선 가운데 P-256을 대표로 적었다), `B`, `F`, `A`로 시작하는 행은 가상 기관의 백업·펌웨어·인사 응용 담당자에게 물어 얻었다고 가정한 설문 결과이다(`source`가 `survey`). 특히 `B1`은 백업 파일의 데이터 암호화 키(DEK)를 RSA-1024로 래핑해 보관하는 경우로, 가이드북 초안이 HNDL의 대표 사례로 드는 구조이다. 인벤토리의 전송 구간 행에는 **기관의 표준 클라이언트(여기서는 Kali의 기본 설정)와 실제로 협상된 방식**을 적는다는 범위 규칙을 따른다. 그래서 `web-pqc`가 하이브리드와 함께 제공하는 고전 그룹(X25519)이나 두 SSH 서버가 함께 제공하는 `curve25519-sha256`은 행으로 적지 않았다. 이렇게 '제공은 되지만 표준 클라이언트와는 협상되지 않는' 고전 방식, 곧 **폴백**(fallback)은 구형 클라이언트가 접속할 때 HNDL 경로가 되므로 별도 점검 항목으로 남기며, 15편의 전환 계획에서 다시 다룬다. `data.csv`는 기관이 지켜야 할 데이터와 그 **보호 필요 기간**, 그 데이터가 지나가는 시스템을 적은 것이다.

```bash
# === Kali ===
# inventory.sh : write the inventory (scan results + survey answers) and the data list
cd ~/pqc/14
cat > inventory.csv <<'CSV'
id,system,point,protocol,algorithm,purpose,source
T1,web-pqc,transport,TLS 1.3,X25519MLKEM768,key-establishment,scan
T2,web-pqc,pki,X.509,ECDSA P-256,signature,scan
T3,web-pqc,transport,TLS 1.3,AES-256-GCM,encryption,scan
T4,web-legacy,transport,TLS 1.3,X25519,key-establishment,scan
T5,web-legacy,transport,TLS 1.2,ECDHE P-256,key-establishment,scan
T6,web-legacy,pki,X.509,RSA-2048,signature,scan
S1,ssh-pqc,transport,SSH,mlkem768x25519-sha256,key-establishment,scan
S2,ssh-pqc,transport,SSH,Ed25519,signature,scan
S3,ssh-legacy,transport,SSH,sntrup761x25519-sha512,key-establishment,scan
S4,ssh-legacy,transport,SSH,Ed25519,signature,scan
B1,backup,data,archive,RSA-1024,key-wrap,survey
B2,backup,data,archive,AES-128-CBC,encryption,survey
F1,firmware,device,image,RSA-2048,signature,survey
A1,hr-app,application,JWT,RS256,signature,survey
CSV
cat > data.csv <<'CSV'
data,protection_years,systems
customer-records,10,web-legacy;backup
member-login,3,web-pqc;hr-app
admin-access,1,ssh-pqc;ssh-legacy
device-firmware,15,firmware
CSV
wc -l inventory.csv data.csv
```

```text
  15 inventory.csv
   5 data.csv
  20 total
```

각 행을 판정하는 규칙은 1.2절을 그대로 코드로 옮긴 것이다. 표준 ML-KEM·ML-DSA·SLH-DSA를 포함하면 양자내성, sntrup761이면 비표준 양자내성, RSA·ECDSA·ECDH·X25519·Ed25519 같은 공개키면 양자 취약, 대칭키·해시면 유지로 본다. 공개키 알고리즘의 이름에는 `curve25519-sha256`, `ecdsa-with-SHA256`처럼 해시 이름이 함께 붙는 경우가 많으므로, 코드에서는 공개키 검사를 대칭키·해시 검사보다 먼저 한다. 검사 순서를 바꾸면 양자 취약 항목이 '유지'로 잘못 판정된다. 양자 취약한 항목은 다시 용도에 따라 위협을 나눈다. 키 설정·키 래핑·암호화에 쓰이면 오늘 기록된 데이터가 나중에 해독되는 **HNDL** 위협이고, 서명에 쓰이면 CRQC가 등장한 뒤의 **위조** 위협이다(13편 1.3절).

```python
# === Kali ===
# classify.py : judge each inventory row - is it quantum-vulnerable, and what is the threat?
import csv

def verdict(alg):
    a = alg.lower()
    if any(k in a for k in ("mlkem", "ml-kem", "ml-dsa", "slh-dsa")):
        return "pq-hybrid (standard)" if any(k in a for k in ("x25519", "p256", "p384")) else "pq (standard)"
    if "sntrup" in a:
        return "pq-hybrid (non-standard)"
    # public-key names often carry a hash name (curve25519-sha256, ecdsa-with-SHA256): test them first
    if any(k in a for k in ("rsa", "rs256", "ecdsa", "ecdh", "x25519", "curve25519", "ed25519",
                            "x448", "ed448", "nistp", "secp", "p-256", "p-384", "dsa", "dh", "diffie-hellman")):
        return "quantum-vulnerable"
    if any(k in a for k in ("aes", "chacha", "sha")):
        return "symmetric/hash: keep"
    return "unknown"

def threat(v, purpose):
    if v != "quantum-vulnerable":
        return "-"
    return "forgery after CRQC" if purpose == "signature" else "HNDL (from today)"

if __name__ == "__main__":
    rows = list(csv.DictReader(open("inventory.csv")))
    print(f"{'id':3} {'system':11} {'algorithm':24} {'verdict':25} threat")
    for r in rows:
        v = verdict(r["algorithm"])
        print(f"{r['id']:3} {r['system']:11} {r['algorithm']:24} {v:25} {threat(v, r['purpose'])}")
    n = sum(verdict(r["algorithm"]) == "quantum-vulnerable" for r in rows)
    print(f"quantum-vulnerable: {n} of {len(rows)} rows")
```

```bash
# === Kali ===
nano classify.py         # paste the script above
python3 classify.py
```

```text
id  system      algorithm                verdict                   threat
T1  web-pqc     X25519MLKEM768           pq-hybrid (standard)      -
T2  web-pqc     ECDSA P-256              quantum-vulnerable        forgery after CRQC
T3  web-pqc     AES-256-GCM              symmetric/hash: keep      -
T4  web-legacy  X25519                   quantum-vulnerable        HNDL (from today)
T5  web-legacy  ECDHE P-256              quantum-vulnerable        HNDL (from today)
T6  web-legacy  RSA-2048                 quantum-vulnerable        forgery after CRQC
S1  ssh-pqc     mlkem768x25519-sha256    pq-hybrid (standard)      -
S2  ssh-pqc     Ed25519                  quantum-vulnerable        forgery after CRQC
S3  ssh-legacy  sntrup761x25519-sha512   pq-hybrid (non-standard)  -
S4  ssh-legacy  Ed25519                  quantum-vulnerable        forgery after CRQC
B1  backup      RSA-1024                 quantum-vulnerable        HNDL (from today)
B2  backup      AES-128-CBC              symmetric/hash: keep      -
F1  firmware    RSA-2048                 quantum-vulnerable        forgery after CRQC
A1  hr-app      RS256                    quantum-vulnerable        forgery after CRQC
quantum-vulnerable: 9 of 14 rows
```

14개 항목 가운데 9개가 양자 취약으로 판정되었다(그림 14-9). 그중 `T4`, `T5`, `B1`의 세 항목은 키 설정·래핑에 쓰이므로 HNDL 위협이 **오늘부터** 진행 중이다. 나머지 여섯은 서명이므로 CRQC 전까지 바꾸면 된다(다만 5.3절의 펌웨어 서명처럼 교체가 어렵거나 오래 검증되어야 하는 서명은 일찍 계획해야 한다). `T1`과 `S1`은 표준 하이브리드, `S3`은 비표준 하이브리드, `T3`과 `B2`는 대칭키이다. 판정 규칙은 알고리즘 이름의 문자열에 기대므로 단순하지만, 이름이 표준화되지 않은 실제 인벤토리에서는 사람의 확인이 필요하다.

![판정 결과(classify.py 실측): 14개 항목 가운데 9개가 양자 취약이다. 양자 취약 중 키 설정·래핑에 쓰여 HNDL 위험이 오늘부터 진행 중인 항목은 T4 X25519, T5 ECDHE P-256, B1 RSA-1024의 3개이고, 서명에 쓰여 CRQC 이후 위조 위험이 있는 항목은 T2 ECDSA P-256, T6 RSA-2048, S2 Ed25519, S4 Ed25519, F1 RSA-2048, A1 RS256의 6개이다. 표준 PQ 하이브리드는 T1 X25519MLKEM768과 S1 mlkem768x25519의 2개, 비표준 PQ 하이브리드는 S3 sntrup761x25519의 1개, 대칭키로 유지하되 길이를 검토할 항목은 T3 AES-256-GCM과 B2 AES-128-CBC의 2개이다.](/assets/img/posts/2026-12-28-pqc-14-classify.svg){: width="860" height="340" }
_그림 14-9. 인벤토리 항목의 판정 결과_

## 4.2 [이론] CBOM

인벤토리는 조직마다 형식이 달라 도구 사이에 주고받거나 공급업체에 요구하기 어렵다. 이 문제를 푸는 것이 표준 형식의 명세서이다.

> **정의 14.5 (CBOM)** **암호자산 명세서**(Cryptography Bill of Materials, CBOM. '암호 자재 명세서'라고도 한다)는 소프트웨어나 시스템을 구성하는 암호자산과 그 사이의 의존 관계를 기계가 읽을 수 있는 형식으로 기술한 명세서이다. 소프트웨어 자재 명세서(SBOM) 표준인 CycloneDX가 1.6판(2024년 4월)에서 CBOM을 지원하기 시작하였고, 이 판은 2024년 6월 Ecma International의 표준 ECMA-424 제1판으로 제정되었다(제2판은 CycloneDX 1.7, 2025년 12월).

CycloneDX 1.6에서 암호자산은 `type`이 `cryptographic-asset`인 구성 요소(component)로 기술되며, `cryptoProperties.assetType`으로 알고리즘(`algorithm`), 인증서(`certificate`), 프로토콜(`protocol`), 관련 암호 자료(`related-crypto-material`, 키 등)를 구분한다. 알고리즘에는 기본 연산의 종류(`primitive`: `kem`, `key-agree`, `signature`, `ae` 등)와 **NIST 양자 안전성 범주**(`nistQuantumSecurityLevel`, 0~6)를 적는다. NIST가 정한 범주는 1~5이며, CycloneDX는 여기에 '어느 범주도 만족하지 못함'을 뜻하는 0을 더하고 스키마상 6까지 허용한다. 이 값이 0이면 NIST의 어느 양자 안전성 범주도 만족하지 못한다는 뜻이므로, CBOM만 읽고도 양자 취약 항목을 기계적으로 골라낼 수 있다. 프로토콜은 쓰는 알고리즘을 `cryptoRefArray`로, 인증서는 서명 알고리즘을 `signatureAlgorithmRef`로 가리킨다(그림 14-10).

민간 가이드 초안은 CBOM을 필수로 요구하지 않고 CycloneDX를 예시로만 든다. 그러나 CBOM은 인벤토리를 도구 사이에 주고받고, 공급업체에 제품의 암호 구성을 요구하며, 변경 관리와 함께 갱신하는 데 유용하다.

![CBOM의 구조(CycloneDX 1.6). application인 web-legacy는 dependencies로 protocol인 TLS 1.3 on web-legacy(type tls, version 1.3)와 certificate of web-legacy(certificateFormat X.509)에 연결되고, 프로토콜은 cryptoRefArray로 X25519(key-agree, level 0)를, 인증서는 signatureAlgorithmRef로 RSA-2048(signature, level 0)을 가리킨다. 설문으로 찾은 application인 backup은 RSA-1024(pke, level 0)와 AES-128-CBC(block-cipher, level 1)에 직접 연결된다. level은 nistQuantumSecurityLevel이며 0은 NIST PQ 범주를 만족하지 못함을 뜻한다.](/assets/img/posts/2026-12-28-pqc-14-cbom.svg){: width="860" height="360" }
_그림 14-10. CBOM의 구조_

## 4.3 [체험] CBOM 만들기와 스키마 검증 (Kali)

Python 가상 환경을 만들고, 그래프 분석용 NetworkX와 CycloneDX 공식 라이브러리를 설치한다.

```bash
# === Kali ===
# setup_py.sh : a Python virtual environment for the analysis scripts
cd ~/pqc/14
python3 -m venv venv && . venv/bin/activate
pip install -q networkx "cyclonedx-python-lib[json-validation]"
python3 -c "import networkx, cyclonedx; print('networkx', networkx.__version__)"
```

```text
networkx 3.7
```

가상 환경의 활성화(`. venv/bin/activate`)는 그 명령을 실행한 셸에서만 유지된다. `bash setup_py.sh`처럼 스크립트 안에서 활성화한 것은 스크립트가 끝나면 사라지므로, 이후의 실행 블록은 매번 `cd ~/pqc/14 && . venv/bin/activate`로 시작한다.

`make_cbom.py`는 `inventory.csv`를 읽어 알고리즘마다 하나의 구성 요소를 만들고, TLS·SSH는 프로토콜로, X.509는 인벤토리 행마다 하나의 인증서로, 설문으로 찾은 항목은 응용이 알고리즘을 직접 쓰는 것으로 기술한다. 알고리즘별 NIST 범주는 04편 정의 04.3과 06편의 값을 따른다(ML-KEM-768은 3, AES-256은 5, AES-128은 1, 고전 공개키는 0). sntrup761은 NIST 범주가 정해져 있지 않으므로 값을 적지 않는다.

```python
# === Kali ===
# make_cbom.py : turn inventory.csv into a CycloneDX 1.6 CBOM (cryptography bill of materials)
import csv, json, uuid
from datetime import datetime, timezone

# algorithm -> (primitive, NIST quantum security category, crypto functions)
ALG = {
    "X25519MLKEM768":         ("kem", 3, ["keygen", "encapsulate", "decapsulate"]),
    "mlkem768x25519-sha256":  ("kem", 3, ["keygen", "encapsulate", "decapsulate"]),
    "sntrup761x25519-sha512": ("kem", None, ["keygen", "encapsulate", "decapsulate"]),
    "X25519":                 ("key-agree", 0, ["keygen", "keyderive"]),
    "ECDHE P-256":            ("key-agree", 0, ["keygen", "keyderive"]),
    "ECDSA P-256":            ("signature", 0, ["sign", "verify"]),
    "RSA-2048":               ("signature", 0, ["sign", "verify"]),
    "Ed25519":                ("signature", 0, ["sign", "verify"]),
    "RS256":                  ("signature", 0, ["sign", "verify"]),
    "RSA-1024":               ("pke", 0, ["encrypt", "decrypt"]),
    "AES-256-GCM":            ("ae", 5, ["encrypt", "decrypt"]),
    "AES-128-CBC":            ("block-cipher", 1, ["encrypt", "decrypt"]),
}
ref = lambda s: "crypto/" + s.lower().replace(" ", "-")

rows = list(csv.DictReader(open("inventory.csv")))
components, deps = [], {}
for name in sorted({r["algorithm"] for r in rows}):
    prim, level, funcs = ALG[name]
    props = {"primitive": prim, "cryptoFunctions": funcs}
    if level is not None:
        props["nistQuantumSecurityLevel"] = level
    components.append({"type": "cryptographic-asset", "bom-ref": ref(name), "name": name,
                       "cryptoProperties": {"assetType": "algorithm", "algorithmProperties": props}})
for (system, proto) in sorted({(r["system"], r["protocol"]) for r in rows}):
    algs = sorted({ref(r["algorithm"]) for r in rows if r["system"] == system and r["protocol"] == proto})
    kind = proto.split()[0]
    if kind in ("TLS", "SSH"):                      # a protocol that uses several algorithms
        pref = f"protocol/{system}/{proto.lower().replace(' ', '-')}"
        pp = {"type": kind.lower(), "cryptoRefArray": algs}
        if kind == "TLS":
            pp["version"] = proto.split()[1]
        components.append({"type": "cryptographic-asset", "bom-ref": pref, "name": f"{proto} on {system}",
                           "cryptoProperties": {"assetType": "protocol", "protocolProperties": pp}})
        deps.setdefault(f"app/{system}", []).append(pref)
    elif kind == "X.509":                           # one component per certificate (one inventory row each)
        for r in rows:
            if r["system"] == system and r["protocol"] == proto:
                cref = f"cert/{system}/{r['id'].lower()}"
                components.append({"type": "cryptographic-asset", "bom-ref": cref,
                                   "name": f"certificate of {system} ({r['algorithm']})",
                                   "cryptoProperties": {"assetType": "certificate", "certificateProperties": {
                                       "certificateFormat": "X.509", "signatureAlgorithmRef": ref(r["algorithm"])}}})
                deps.setdefault(f"app/{system}", []).append(cref)
    else:                                           # survey rows: the application uses the algorithm directly
        deps.setdefault(f"app/{system}", []).extend(algs)
for system in sorted(deps):
    components.append({"type": "application", "bom-ref": system, "name": system.split("/")[1]})

bom = {"bomFormat": "CycloneDX", "specVersion": "1.6", "serialNumber": f"urn:uuid:{uuid.uuid4()}", "version": 1,
       "metadata": {"timestamp": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")},
       "components": components,
       "dependencies": [{"ref": s, "dependsOn": d} for s, d in sorted(deps.items())]}
json.dump(bom, open("cbom.json", "w"), indent=2)

kinds = {}
for c in components:
    k = c.get("cryptoProperties", {}).get("assetType", c["type"])
    kinds[k] = kinds.get(k, 0) + 1
print("cbom.json:", len(components), "components", kinds)
print("level 0 (no NIST PQ category):",
      ", ".join(c["name"] for c in components
                if c.get("cryptoProperties", {}).get("algorithmProperties", {}).get("nistQuantumSecurityLevel") == 0))
```

```python
# === Kali ===
# check_cbom.py : validate a CBOM file (default cbom.json) against the official CycloneDX 1.6 JSON schema
import sys
from cyclonedx.schema import SchemaVersion
from cyclonedx.validation.json import JsonStrictValidator

path = sys.argv[1] if len(sys.argv) > 1 else "cbom.json"
errors = JsonStrictValidator(SchemaVersion.V1_6).validate_str(open(path).read())
print("CycloneDX 1.6 schema:", "valid" if errors is None else errors)
```

```bash
# === Kali ===
cd ~/pqc/14 && . venv/bin/activate
nano make_cbom.py        # paste the first script
nano check_cbom.py       # paste the second script
python3 make_cbom.py
python3 check_cbom.py
```

```text
cbom.json: 26 components {'algorithm': 12, 'protocol': 5, 'certificate': 2, 'application': 7}
level 0 (no NIST PQ category): ECDHE P-256, ECDSA P-256, Ed25519, RS256, RSA-1024, RSA-2048, X25519
```

```text
CycloneDX 1.6 schema: valid
```

CBOM에는 알고리즘 12개, 프로토콜 5개, 인증서 2개, 응용 7개의 구성 요소가 들어갔고, CycloneDX 1.6 공식 JSON 스키마로 검증하였다. `serialNumber`와 `timestamp`는 실행할 때마다 달라진다. NIST 범주가 0인 알고리즘 7개가 전환 대상이다(양자 취약 9행 가운데 RSA-2048과 Ed25519가 두 번씩 나오므로 서로 다른 알고리즘은 7개이다). CBOM의 실제 내용은 다음과 같이 확인한다.

```bash
# === Kali ===
# cbom_peek.sh : look at two entries of the CBOM - an algorithm and a protocol
cd ~/pqc/14 && . venv/bin/activate
python3 - <<'PY'
import json
bom = json.load(open("cbom.json"))
pick = {"crypto/x25519mlkem768", "protocol/web-legacy/tls-1.3"}
for c in bom["components"]:
    if c["bom-ref"] in pick:
        print(json.dumps(c, indent=2))
PY
```

```text
{
  "type": "cryptographic-asset",
  "bom-ref": "crypto/x25519mlkem768",
  "name": "X25519MLKEM768",
  "cryptoProperties": {
    "assetType": "algorithm",
    "algorithmProperties": {
      "primitive": "kem",
      "cryptoFunctions": [
        "keygen",
        "encapsulate",
        "decapsulate"
      ],
      "nistQuantumSecurityLevel": 3
    }
  }
}
{
  "type": "cryptographic-asset",
  "bom-ref": "protocol/web-legacy/tls-1.3",
  "name": "TLS 1.3 on web-legacy",
  "cryptoProperties": {
    "assetType": "protocol",
    "protocolProperties": {
      "type": "tls",
      "cryptoRefArray": [
        "crypto/x25519"
      ],
      "version": "1.3"
    }
  }
}
```


## 4.4 [체험] 도구로 CBOM 보강하기: cbomkit-theia (Kali)

4.3절의 CBOM은 사람이 인벤토리를 옮겨 적은 것이다. 실제 기관에서는 서버의 파일 시스템이나 컨테이너 이미지를 자동으로 훑어 암호자산을 찾는 도구로 이를 보강한다. **cbomkit-theia**는 IBM 연구소가 만들어 리눅스 재단 산하의 양자내성암호 연합(Post-Quantum Cryptography Alliance, PQCA)에 기증한 오픈소스 도구(Apache-2.0)로, 지정한 디렉터리나 컨테이너 이미지에서 인증서·개인키·OpenSSL 설정 파일·`java.security` 파일을 찾아 CycloneDX CBOM의 구성 요소로 기록한다. `--bom` 옵션으로 기존 CBOM을 주면 그 위에 찾은 내용을 덧붙인다. 도구는 컨테이너 이미지로 배포되므로 Kali에 Docker를 설치하여 실행한다.

```bash
# === Kali ===
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo docker pull ghcr.io/cbomkit/cbomkit-theia:latest
```

실제 점검에서는 서버의 인증서 폴더를 직접 훑지만, 여기서는 점검자가 네트워크에서 받은 인증서를 `certs` 폴더에 모아 같은 효과를 낸다. `openssl x509`는 `s_client` 출력에서 첫 번째 인증서(서버 인증서)만 PEM 형식으로 꺼낸다.

```bash
# === Kali ===
# fetch_certs.sh : save the certificate that each web server presents
cd ~/pqc/14
mkdir -p certs
echo | openssl s_client -connect 192.168.0.31:443 2>/dev/null | openssl x509 > certs/web-pqc.crt
echo | openssl s_client -connect 192.168.0.30:443 2>/dev/null | openssl x509 > certs/web-legacy.crt
openssl x509 -in certs/web-pqc.crt -noout -subject
openssl x509 -in certs/web-legacy.crt -noout -subject
```

```text
subject=CN=pqc.lab
subject=CN=legacy.lab
```

이제 `certs` 폴더를 훑게 하고, 4.3절의 `cbom.json`을 입력으로 주어 보강한 결과를 `cbom-theia.json`으로 받는다. `--mount`는 현재 폴더를 컨테이너 안의 `/work`에 읽기 전용으로 연결하고, `--bom`으로 입력을 주면 출력은 입력과 같은 규격 버전(여기서는 CycloneDX 1.6)을 따르지만, 입력 없이 실행할 때의 기본값은 1.7이므로 `--spec-version 1.6`을 함께 적어 버전을 명시해 둔다. 결과는 표준 출력으로, 진행 기록은 표준 오류로 나오므로 각각 파일에 저장한다.

```bash
# === Kali ===
# theia.sh : let cbomkit-theia scan the certs folder and enrich cbom.json
cd ~/pqc/14
sudo docker run --rm --mount "type=bind,source=$PWD,target=/work,readonly" \
  ghcr.io/cbomkit/cbomkit-theia:latest dir /work/certs \
  --bom /work/cbom.json --spec-version 1.6 > cbom-theia.json 2> theia.log
tail -n 3 theia.log
```

```text
... level=info msg="=> Running java.security Plugin"
... level=warning msg="Current version does not take dynamic changes of java javaSecurity properties (e.g. via System.setProperty) into account."
... level=warning msg="No java.security file found"
```

`certs` 폴더에는 인증서만 있으므로 `java.security` 파일(그리고 그 앞 줄들에서 OpenSSL 설정 파일)을 찾지 못했다는 기록이 남는다. 각 줄 앞의 `time=…` 부분은 실행 시각이므로 생략하였다. 보강한 CBOM이 스키마에 맞는지 확인하고, 새로 생긴 구성 요소를 출력한다.

```bash
# === Kali ===
cd ~/pqc/14 && . venv/bin/activate
python3 check_cbom.py cbom-theia.json
python3 - <<'PY'
import json
old = {c["bom-ref"] for c in json.load(open("cbom.json"))["components"]}
new = json.load(open("cbom-theia.json"))["components"]
print("components:", len(old), "->", len(new))
for c in new:
    if c["bom-ref"] not in old:
        cp = c["cryptoProperties"]
        level = cp.get("algorithmProperties", {}).get("nistQuantumSecurityLevel", "-")
        print(f'{cp["assetType"]:<24} {c["name"]:<22} level={level}')
PY
```

```text
CycloneDX 1.6 schema: valid
components: 26 -> 38
algorithm                RSA                    level=-
algorithm                SHA-256                level=-
algorithm                RSA-PKCS1-1.5-SHA-256  level=-
algorithm                RSA-2048               level=-
related-crypto-material  RSA-2048               level=-
certificate              legacy.lab             level=-
algorithm                ECDSA                  level=-
algorithm                SHA-256                level=-
algorithm                ECDSA-SHA-256          level=-
algorithm                ECDSA-secp256r1        level=-
related-crypto-material  ECDSA                  level=-
certificate              pqc.lab                level=-
```

결과를 읽으면 다음과 같다(그림 14-11).

- **도구가 더한 것.** 인증서 2장마다 인증서 자체(`certificate`: 주체·발급자·유효기간), 서명 알고리즘(`RSA-PKCS1-1.5-SHA-256`, `ECDSA-SHA-256`), 공개키(`related-crypto-material`), 그 기반 알고리즘(`RSA-2048`, `ECDSA-secp256r1`, `SHA-256`)이 구성 요소로 추가되어 26개가 38개로 늘었다. 사람이 만든 CBOM에는 `T2`, `T6`처럼 '서명 알고리즘 하나'로만 적혀 있던 항목이 인증서 단위의 세부로 채워진 것이다. 각 항목에는 발견 위치(`evidence.occurrences`, 예: `web-legacy.crt`)도 기록된다.
- **도구가 하지 않은 것.** 새 항목에는 NIST 양자 안전성 범주(`nistQuantumSecurityLevel`)가 없다(`level=-`). 양자 취약 여부의 판정은 여전히 4.1절의 규칙으로 사람이 해야 한다. 또 이 도구는 파일에 남은 자산만 보므로, 실제로 협상되는 TLS 그룹이나 SSH 키 설정(3.3·3.4절), 설문으로만 알 수 있는 백업·펌웨어 같은 시스템은 찾지 못한다.

따라서 자동 도구는 인벤토리를 **대신하는 것이 아니라 보강하는 것**이다. 3.5절에서 본 스캔 도구의 한계와 마찬가지로, 도구의 이름과 버전을 함께 기록하고 도구가 보지 못하는 영역을 사람의 점검으로 메워야 한다.

![사람이 만든 CBOM을 도구로 보강하기(실측). inventory.csv(스캔과 설문 결과)를 make_cbom.py로 바꾼 cbom.json(구성 요소 26개)과 두 웹 서버의 인증서를 모은 certs 폴더를 cbomkit-theia에 주면 cbom-theia.json(구성 요소 38개, 인증서 2, 알고리즘 8, 키 2 추가)이 나온다. 도구가 보지 못하는 것은 협상된 TLS 그룹과 SSH 키 설정, 설문으로만 알 수 있는 백업·펌웨어 시스템, 양자 안전성 범주의 판정이다.](/assets/img/posts/2026-12-28-pqc-14-theia.svg){: width="860" height="340" }
_그림 14-11. 도구로 CBOM 보강하기_

---

# 5. 의존성 분석

## 5.1 [이론] 키 사슬과 가장 약한 고리

인벤토리의 각 행을 따로 보면 `B2`의 AES-128-CBC는 '유지' 대상이다. 그러나 백업 데이터를 보호하는 것은 AES만이 아니다. AES 키(DEK)는 RSA-1024로 래핑되어 함께 보관된다. 데이터의 실제 보호 수준은 이처럼 여러 키가 이어진 구조 전체로 정해진다.

> **정의 14.6 (키 사슬)** 데이터 $D$의 **키 사슬**(key chain)은 키의 열 $K_0, K_1, \ldots, K_n$과 보호 메커니즘의 열 $M_1, \ldots, M_n$으로서, $D$는 $K_0$로 암호화되어 있고, 각 $j = 1, \ldots, n$에 대해 $K_{j-1}$은 $K_j$를 쓰는 메커니즘 $M_j$로 암호화·래핑되거나 키 설정(키 합의·캡슐화)으로 정해지는 것이다. 이때 $M_j$의 출력과 공개 정보, 그리고 $K_j$만 있으면 $K_{j-1}$을 계산할 수 있다고 가정한다($M_j$의 정확성). $M_j$가 공개키 방식이면 $K_j$는 복호나 키 합의에 쓰는 개인키를 뜻한다.

예를 들어 `B1`·`B2`의 백업은 $D$ = 고객 기록, $K_0$ = AES-128 DEK, $M_1$ = RSA-1024 키 래핑, $K_1$ = 백업 시스템의 RSA 개인키인 길이 1의 사슬이다. TLS 연결도 같은 구조이다. 레코드는 트래픽 키 $K_0$로 암호화되고, $K_0$는 키 설정 $M_1$(예: X25519)으로 합의된다. 백업의 예와, 공격자가 사슬을 따라 내려가는 순서는 그림 14-12와 같다.

![키 사슬과 가장 약한 고리. 일반형에서 데이터 D는 K0로 암호화되고 K0는 K1을 쓰는 M1로, K1은 K2를 쓰는 M2로 보호되어 Kn까지 이어진다. 백업의 예에서 고객 기록(보호 10년)은 AES-128 DEK(B2 AES-128-CBC, 유지)로 암호화되고, DEK는 백업 시스템의 RSA 개인키로 RSA-1024 래핑(B1, 양자 취약)된다. 공격자는 ① 지금 백업 암호문과 래핑된 키를 기록하고, ② CRQC로 래핑을 풀어 K0를 복원한 뒤, ③ K0로 D를 복호한다(HNDL). AES-256으로 바꾸어도 RSA-1024 래핑이 남으면 D는 노출되며, 서명은 비밀을 감추지 않으므로 사슬에 들어가지 않고 그 위협은 위조이다.](/assets/img/posts/2026-12-28-pqc-14-keychain.svg){: width="860" height="420" }
_그림 14-12. 키 사슬과 가장 약한 고리(정의 14.6, 정리 14.1)_

> **[참고] 정리 14.1 (키 사슬의 노출)** 데이터 $D$의 키 사슬 $K_0, \ldots, K_n$에서, 공격자가 $D$의 암호문과 모든 $M_j$의 출력(래핑된 키, 핸드셰이크 전사본)을 기록하였다고 하자. 어떤 $i$($1 \le i \le n$)에 대해 $M_i$가 양자 취약하여, CRQC를 가진 공격자가 기록된 정보와 공개 정보만으로 $K_{i-1}$을 복원할 수 있다면, 그 공격자는 $D$를 복원할 수 있다.
>
> **증명.** $j = i-1, i-2, \ldots, 0$의 순서로 '공격자는 $K_j$를 안다'를 귀납적으로 보인다.
>
> (가) $j = i-1$일 때는 가정에 의해 성립한다.
>
> (나) $1 \le j \le i-1$에 대해 공격자가 $K_j$를 안다고 하자. $K_{j-1}$은 $K_j$를 쓰는 $M_j$로 보호되어 있고 그 출력은 기록되어 있다. $M_j$의 출력과 공개 정보, $K_j$만으로 $K_{j-1}$을 계산할 수 있다는 것이 $M_j$의 정확성(정의 14.6)이므로, 기록된 출력과 $K_j$를 가진 공격자도 같은 계산으로 $K_{j-1}$을 얻는다.
>
> (다) 따라서 공격자는 $K_0$를 알고, $D$의 암호문을 $K_0$로 복호하여 $D$를 얻는다. $\blacksquare$
>
> 이 정리는 **사슬의 강도가 가장 약한 고리의 강도를 넘지 못한다**는 것을 보여 준다. `B2`의 AES를 AES-256으로 바꾸어도 `B1`의 RSA-1024 래핑이 남아 있는 한 백업은 노출된다. 또한 공격자가 필요한 것은 기록과 미래의 CRQC뿐이므로, $M_i$가 키 설정·래핑일 때 이 노출은 HNDL이다. 반대로 $M_i$가 서명이면 서명은 비밀을 감추지 않으므로 이 정리의 사슬에 들어가지 않으며, 그 위협은 위조이다. 정리의 역, 즉 '$D$가 노출되면 이 사슬의 어떤 고리가 양자 취약하다'는 일반적으로 성립하지 않는다. 같은 $K_0$가 다른 사슬로도 보호되는 경우(예: 복구용 에스크로 키로 한 번 더 래핑)에는 이 사슬의 모든 고리가 양자내성이어도 다른 사슬을 통해 $D$가 노출될 수 있고, 구현 결함이나 키 관리 실패도 사슬 밖의 노출 경로이다. 데이터 하나에 걸린 모든 사슬을 찾는 것이 5.2절 의존 그래프의 역할이다.
{: .prompt-info }

## 5.2 [이론] 의존 그래프

조직 전체에서는 데이터가 여러 시스템을 지나고, 시스템마다 여러 알고리즘을 쓴다. 이 관계를 그래프로 나타낸다.

> **정의 14.7 (의존 그래프)** **의존 그래프**(dependency graph)는 데이터, 시스템, 암호 알고리즘을 꼭짓점으로 하고, '데이터 $d$가 시스템 $s$를 지나거나 저장된다'와 '시스템 $s$가 알고리즘 $a$를 쓴다'를 방향 있는 변으로 하는 방향 그래프 $G = (V, E)$이다. 데이터 $d$에서 길이 1 이상의 방향 경로로 도달할 수 있는 꼭짓점의 집합을 $d$의 **의존 폐포** $R(d)$라 한다(NetworkX의 `descendants`와 같다).

$R(d)$ 안의 양자 취약 알고리즘이 $d$의 노출 후보이다. $R(d)$는 그래프 탐색으로 정확하게, 그리고 효율적으로 구할 수 있다. 실습 기관의 `customer-records`에 적용하면 그림 14-13과 같다.

![너비 우선 탐색으로 의존 폐포 구하기. 시작점 customer-records(깊이 0)에서 시스템 backup과 web-legacy(깊이 1)로, 다시 알고리즘 B1 RSA-1024(취약), B2 AES-128-CBC(유지), T4 X25519(취약), T5 ECDHE P-256(취약), T6 RSA-2048(서명, 위조 위험)(깊이 2)으로 간다. 깊이별로 보면 큐는 [d] → [backup, web-legacy] → [B1, B2, T4, T5, T6] → 빈 큐 순으로 바뀌며, 각 꼭짓점은 한 번, 각 변은 한 번만 다루어 꼭짓점 수와 변 수의 합에 비례하는 시간에 끝난다. hr-app은 도달 경로가 없어 R(d) 밖에 있다. 그래프에서 빠진 시스템은 찾을 수 없으므로 완전성은 인벤토리에 달려 있다.](/assets/img/posts/2026-12-28-pqc-14-bfs.svg){: width="860" height="420" }
_그림 14-13. 의존 폐포를 너비 우선 탐색으로 구하기(정리 14.2)_

> **[참고] 정리 14.2 (의존 폐포의 계산)** 방향 그래프 $G = (V, E)$와 시작점 $d$에 대해, $d$를 방문 표시하고 큐에 넣은 뒤 '큐에서 꼭짓점 $u$를 꺼내 $u$에서 나가는 모든 변 $(u, v)$를 살피고, $v$가 방문 표시되지 않았으면 표시하고 큐에 넣는다'를 큐가 빌 때까지 반복하는 너비 우선 탐색(BFS)은, 방문 표시된 꼭짓점의 집합이 정확히 $R(d) \cup \lbrace d \rbrace$가 되게 하며, $O(\lvert V \rvert + \lvert E \rvert)$ 시간에 끝난다.
>
> **증명.** (가) **건전성**: 표시된 꼭짓점은 모두 $d$에서 도달할 수 있다. 표시되는 순서에 대한 귀납법으로 보인다. $d$는 자명하다. $v$가 $u$를 꺼낼 때 표시되었다면 $u$는 그보다 먼저 표시되었으므로 귀납 가정에 의해 $d$에서 $u$로 가는 경로가 있고, 여기에 변 $(u, v)$를 붙이면 $v$로 가는 경로가 된다.
>
> (나) **완전성**: $d$에서 도달할 수 있는 꼭짓점은 모두 표시된다. (다)에서 보듯 알고리즘은 반드시 끝나며, 표시는 한번 붙으면 지워지지 않는다. 끝났을 때 표시되지 않은 도달 가능 꼭짓점 $v$가 있다고 하고, $d = v_0, v_1, \ldots, v_k = v$를 경로라 하자. $v_0$는 표시되고 $v_k$는 표시되지 않았으므로, $v_i$가 표시되지 않은 가장 작은 $i \ge 1$이 있고 $v_{i-1}$은 표시되어 있다. 표시된 꼭짓점은 표시될 때 큐에 들어가고 알고리즘은 큐가 빌 때 끝나므로, $v_{i-1}$은 끝나기 전에 꺼내져 변 $(v_{i-1}, v_i)$가 검사된다. 그 순간 $v_i$는 이미 표시되어 있거나 그때 표시되므로, 어느 경우든 끝난 뒤에도 표시되어 있다. 이는 가정에 모순이다.
>
> (다) **시간**: 그래프가 인접 리스트(꼭짓점마다 나가는 변의 목록)로 저장되어 있다고 하자. 표시를 초기화하는 데 $O(\lvert V \rvert)$가 든다. 각 꼭짓점은 처음 표시될 때 한 번만 큐에 들어가므로 한 번만 꺼내지고, 따라서 알고리즘은 반드시 끝난다. 각 변 $(u, v)$는 $u$를 꺼낼 때 한 번만 검사되며 검사 한 번은 상수 시간이다. 따라서 전체 작업량은 $O(\lvert V \rvert + \lvert E \rvert)$이다. $\blacksquare$
>
> 실습의 `nx.descendants`도 이와 같은 그래프 탐색으로 의존 폐포를 구한다. 정리 14.2는 그래프가 주어지면 그 안의 노출 후보를 **하나도 빠뜨리지 않고** 찾는다는 보장이다. 그러나 그래프 자체가 불완전하면, 즉 인벤토리에서 빠진 시스템이나 알고리즘이 있으면 그 경로는 찾을 수 없다. 의존 분석의 완전성은 결국 인벤토리의 완전성에 달려 있다.
{: .prompt-info }

이 모델은 노출을 **과대 근사**(over-approximation)한다는 점에도 주의한다. '데이터가 시스템을 지난다'와 '시스템이 알고리즘을 쓴다'를 이었다고 해서 그 알고리즘이 반드시 그 데이터를 보호하는 것은 아니다. 예를 들어 `web-legacy`의 TLS 1.2 경로(`T5`)는 TLS 1.3을 지원하는 클라이언트에게는 쓰이지 않는다. 따라서 의존 그래프가 찾은 경로는 '확정된 노출'이 아니라 '사람이 확인해야 할 후보'이다. 거짓 양성(실제로는 노출이 아닌 후보)은 있을 수 있지만, 인벤토리와 4.1절의 판정이 옳다면 그래프 안에서 거짓 음성(놓친 노출)은 없다(정리 14.2).

## 5.3 [체험] 의존 그래프로 노출 경로 찾기 (Kali)

`depgraph.py`는 `inventory.csv`와 `data.csv`로 의존 그래프를 만들고, 보호 필요 기간이 긴 데이터부터 그 의존 폐포 안의 양자 취약 알고리즘과 그곳까지의 최단 경로를 출력한다. 판정 함수는 4.1절의 `classify.py`를 그대로 가져다 쓴다.

```python
# === Kali ===
# depgraph.py : data -> system -> algorithm graph; find every path from long-lived data to a quantum-vulnerable algorithm
import csv
import networkx as nx
from classify import verdict

G = nx.DiGraph()
for r in csv.DictReader(open("inventory.csv")):
    node = f"{r['id']}:{r['algorithm']}"
    G.add_edge(r["system"], node)
    G.nodes[node].update(purpose=r["purpose"], vuln=verdict(r["algorithm"]) == "quantum-vulnerable")
data = list(csv.DictReader(open("data.csv")))
for d in data:
    G.add_node(d["data"], years=int(d["protection_years"]))
    for s in d["systems"].split(";"):
        G.add_edge(d["data"], s)
print("graph:", G.number_of_nodes(), "nodes,", G.number_of_edges(), "edges")

for d in sorted(data, key=lambda d: -int(d["protection_years"])):
    hits = [n for n in nx.descendants(G, d["data"]) if G.nodes[n].get("vuln")]
    print(f"\n{d['data']} (protection {d['protection_years']}y): {len(hits)} quantum-vulnerable dependencies")
    for n in sorted(hits):
        path = nx.shortest_path(G, d["data"], n)
        kind = "forgery" if G.nodes[n]["purpose"] == "signature" else "HNDL"
        print(f"  {kind:7} {' -> '.join(path)}")
```

```bash
# === Kali ===
cd ~/pqc/14 && . venv/bin/activate
nano depgraph.py         # paste the script above
python3 depgraph.py
```

```text
graph: 25 nodes, 21 edges

device-firmware (protection 15y): 1 quantum-vulnerable dependencies
  forgery device-firmware -> firmware -> F1:RSA-2048

customer-records (protection 10y): 4 quantum-vulnerable dependencies
  HNDL    customer-records -> backup -> B1:RSA-1024
  HNDL    customer-records -> web-legacy -> T4:X25519
  HNDL    customer-records -> web-legacy -> T5:ECDHE P-256
  forgery customer-records -> web-legacy -> T6:RSA-2048

member-login (protection 3y): 2 quantum-vulnerable dependencies
  forgery member-login -> hr-app -> A1:RS256
  forgery member-login -> web-pqc -> T2:ECDSA P-256

admin-access (protection 1y): 2 quantum-vulnerable dependencies
  forgery admin-access -> ssh-pqc -> S2:Ed25519
  forgery admin-access -> ssh-legacy -> S4:Ed25519
```

그래프는 꼭짓점 25개(데이터 4, 시스템 7, 알고리즘 항목 14)와 변 21개이다. 결과를 보호 필요 기간과 위협의 종류로 읽으면 전환의 우선순위가 드러난다(그림 14-14).

- **customer-records(10년)**: HNDL 경로가 셋이다. 그중 `backup → B1:RSA-1024`는 백업 파일이 오랫동안 보관되므로 가장 위험하다. 정리 14.1에 따라 AES 부분을 강화해도 소용이 없고, 새 백업부터 키 래핑을 ML-KEM으로 바꾸고, 장기 보관 중인 기존 백업은 새 DEK로 다시 암호화한 뒤 옛 RSA 래핑 사본을 폐기해야 한다. 같은 DEK를 다시 래핑하기만 하면 옛 래핑 사본을 가진 공격자에게는 효과가 없다. `web-legacy`의 X25519·ECDHE 경로는 12편처럼 하이브리드 키 설정으로 바꾸면 된다.
- **device-firmware(15년)**: 펌웨어 서명 `F1:RSA-2048`은 위조 위협이지만, 장비가 15년 쓰이고 펌웨어 검증 키는 장비 안에 고정되어 바꾸기 어렵다. 위협의 종류는 서명이지만 교체가 어려우므로 일찍 계획해야 한다. 민간 가이드 초안도 루트 CA와 펌웨어 서명 같은 장기 신뢰 기반은 다른 요소가 낮아도 위험도를 '높음'으로 두도록 한다.
- **member-login(3년)**, **admin-access(1년)**: 남은 경로는 모두 서명이다. `web-pqc`는 12편에서 하이브리드 키 설정으로 바꾸었고, 두 SSH 서버는 OpenSSH 기본값으로 이미 하이브리드 키 설정을 쓰므로, 4.1절의 범위 규칙(표준 클라이언트와의 협상)으로 그린 이 그래프에는 HNDL 경로가 없다. 다만 세 서버 모두 고전 방식도 함께 제공하므로 구형 클라이언트가 접속하면 폴백으로 HNDL 경로가 생긴다. 이 폴백을 언제 닫을지는 15편에서 다룬다. 다만 `ssh-legacy`의 sntrup761은 NIST 표준이 아니므로 표준 방식으로의 전환 대상으로는 남는다. 또 `hr-app`은 서명(JWT)만 조사되었고 전송 구간이 인벤토리에 없으므로, 그 HNDL 경로는 그래프에 나타나지 않을 뿐 없다고 단정할 수 없다(정리 14.2 뒤의 설명).

![의존 그래프(depgraph.py 실측). device-firmware(보호 15년)는 firmware를 거쳐 F1 RSA-2048에, customer-records(보호 10년)는 backup을 거쳐 B1 RSA-1024와 B2 AES-128-CBC에, web-legacy를 거쳐 T4 X25519, T5 ECDHE P-256, T6 RSA-2048에 연결된다. member-login(보호 3년)은 hr-app의 A1 RS256과 web-pqc의 T1 X25519MLKEM768, T2 ECDSA P-256에, admin-access(보호 1년)는 ssh-pqc의 S1 mlkem768, S2 Ed25519와 ssh-legacy의 S3 sntrup761, S4 Ed25519에 연결된다. 빨간 경로는 HNDL 경로 3개(backup→B1 RSA-1024, web-legacy→T4 X25519, web-legacy→T5 ECDHE P-256)이며, 그중 백업의 RSA-1024 키 래핑 경로는 오늘 기록된 백업이 CRQC 이후 해독될 수 있음을 보여 준다(정리 14.1).](/assets/img/posts/2026-12-28-pqc-14-depgraph.svg){: width="860" height="450" }
_그림 14-14. 의존 그래프와 노출 경로_

이 결과를 우선순위 점수로 바꾸는 방법, 즉 보호 필요 기간, 외부 노출, 교체 난이도 같은 기준을 어떻게 결합할지는 15편에서 다룬다.

> **[연습]** 여러분이 아는 정보시스템 하나(예: 학교의 학사 시스템)를 골라 `inventory.csv`에 행을 2개 이상 추가하고, 그 시스템을 지나는 데이터를 `data.csv`에 추가한 뒤 `classify.py`와 `depgraph.py`를 다시 실행하라. 위의 예시 행처럼 `source`에는 그 정보를 얻은 방법(`scan` 또는 `survey`)을 적는다.
{: .prompt-tip }

---

# 6. 암호 민첩성

인벤토리는 한 번 만들고 끝나는 문서가 아니다. 양자내성 알고리즘 자체도 앞으로 파라미터가 바뀌거나 새 공격으로 교체될 수 있으며, 그때 같은 조사를 처음부터 되풀이하지 않으려면 시스템이 처음부터 바꾸기 쉽게 만들어져 있어야 한다.

> **정의 14.8 (암호 민첩성)** **암호 민첩성**(crypto-agility)은 프로토콜, 응용, 소프트웨어, 하드웨어, 펌웨어, 기반 시설에서 암호 알고리즘을 보안과 운영을 해치지 않으면서 교체하고 적응시킬 수 있게 하는 능력의 총체이다(NIST CSWP 39). 01편 핵심 용어에서 소개한 개념을 조직 차원으로 확장한 것이다.

민첩한 구조와 그렇지 않은 구조는 그림 14-15와 같이 대비된다. 이 강의에서 이미 민첩성의 예를 여러 번 보았다. 12편에서 nginx의 키 설정 그룹은 `ssl_ecdh_curve` 한 줄로 바뀌었고, 13편에서 인증서는 파일 경로 두 줄로 바뀌었다. 응용 코드가 알고리즘을 직접 다루지 않고 OpenSSL 같은 암호 라이브러리에 맡겼기 때문이다. 반대로 응용 코드 안에 RSA-2048과 그 키 길이, OID(알고리즘을 가리키는 객체 식별자, 13편)가 고정되어 있으면 교체는 소스 수정, 빌드, 재배포를 거쳐야 하고, 장비 펌웨어라면 교체 자체가 불가능할 수 있다.

민첩성을 갖추기 위한 원칙은 다음과 같다.

1. **알고리즘을 설정으로 분리한다.** 응용은 암호 API를 호출하고, 어떤 알고리즘을 쓸지는 설정과 라이브러리가 정한다. OpenSSL 3의 프로바이더(provider)처럼 알고리즘 구현을 갈아 끼울 수 있는 구조가 이를 돕는다.
2. **협상과 다운그레이드 보호를 함께 둔다.** 여러 알고리즘을 지원하면 협상이 필요하고, 협상에는 다운그레이드 공격이 따른다(12편 2.3절). 협상 결과를 서명으로 보호하는 TLS 1.3과 같은 구조가 필요하다.
3. **인벤토리를 변경 관리와 묶는다.** 시스템을 바꿀 때마다 CBOM을 함께 갱신하면, 다음 전환은 조사부터 다시 시작하지 않아도 된다.
4. **조달 단계에서 요구한다.** 새로 도입하는 제품에는 양자내성 알고리즘 지원과 알고리즘 교체 가능성을 요구 사항으로 넣는다(15편).

![암호 민첩성. 민첩하지 않은 구조는 응용 코드 안에 RSA-2048이 고정되어 있고 키 길이와 OID를 직접 다루며, 교체하려면 소스 수정·빌드·재배포가 필요하고 어디에 쓰였는지 모르므로 전환에 수년이 걸리고 일부는 교체가 불가능하다. 민첩한 구조는 응용이 암호 API와 프로바이더를 거쳐 알고리즘을 쓰고, 알고리즘은 설정 한 줄(ssl_ecdh_curve, 12편)로 바뀌며, 협상과 다운그레이드 보호(12편 2.3절)를 갖추고, CBOM을 변경 관리와 함께 갱신하므로 다음 전환(예: 파라미터 상향)도 같은 길로 할 수 있다. NIST CSWP 39는 운영을 깨뜨리지 않고 알고리즘을 바꾸고 적응시키는 능력으로 정의하며, PQC 전환은 마지막 전환이 아니다.](/assets/img/posts/2026-12-28-pqc-14-agility.svg){: width="860" height="360" }
_그림 14-15. 암호 민첩성_

---

# 7. 요약

- 과거의 암호 전환은 새 표준이 나온 뒤에도 옛 방식이 오래 남아(3중 DES는 AES 이후 22년, SHA-1은 첫 이론 공격 이후 25년) 완전한 퇴출까지 10년 이상 걸리는 경우가 많았고, 위험은 실제 공격이 공개되기 전부터 쌓였다. 양자내성 전환도 같은 구조이다.
- 양자컴퓨터 때문에 **교체**해야 하는 것은 공개키 암호(RSA, DH, ECDH, ECDSA, EdDSA)이고, 대칭키와 해시는 **유지**하되 길이를 검토한다. 상태 용어는 NIST의 허용·deprecated·disallowed·legacy use와 한국 초안의 허용·한시적 허용·제한·금지가 있다.
- 암호는 전송, PKI, 응용, 전용 기기, 데이터의 다섯 지점에 있으며, 인벤토리는 네트워크 스캔, 호스트 점검, 설문, 코드 분석을 함께 써야 완전해진다.
- 실측에서 **설정, 지원, 협상은 서로 달랐다.** nginx 설정의 TLS 1.0·1.1은 실제로 제공되지 않았고, sshd는 설정 없이 기본값으로 양자내성 키 설정을 하였으며, sslyze 6.3은 제공 중인 `X25519MLKEM768`을 보지 못하였다.
- 실습망과 가상 기관의 14개 항목 중 9개가 양자 취약이었고, 그중 3개는 HNDL 위협이 오늘부터 진행 중인 키 설정·래핑이었다. 인벤토리를 CycloneDX 1.6 CBOM으로 바꾸어 공식 스키마로 검증하였다.
- 데이터의 보호 수준은 키 사슬의 가장 약한 고리로 정해지며(정리 14.1), 의존 그래프의 탐색은 그래프 안의 노출 후보를 빠짐없이 찾는다(정리 14.2). 실습에서 10년 보호 대상인 고객 기록이 백업의 RSA-1024 키 래핑을 통해 노출되는 경로를 찾았다.
- 전환을 한 번으로 끝내지 않으려면 **암호 민첩성**이 필요하다. 다음 15편에서는 이 인벤토리를 바탕으로 우선순위를 정하고 실제로 전환하는 방법을 다룬다.

---

# 확인 문제

> **문제 1.** 양자컴퓨터에 대한 전환에서 **교체** 대상이 아닌 것은?  
> ① ECDSA  
> ② Ed25519  
> ③ X25519  
> ④ AES-256
{: .prompt-tip }

**정답:** **④** AES-256은 대칭키 암호로, 그로버 알고리즘의 제곱근 가속만 받으므로 유지 대상이다. Ed25519와 X25519도 타원곡선 이산로그에 기대므로 양자 취약하다(1.2절).

> **문제 2.** NIST SP 800-131A의 상태 용어 가운데 '과거에 보호된 데이터의 복호나 서명 검증에만 쓸 수 있는 상태'는?  
> ① acceptable  
> ② deprecated  
> ③ disallowed  
> ④ legacy use
{: .prompt-tip }

**정답:** **④** 한국 초안의 '제한'에 대응하는 개념이다(정의 14.2).

> **문제 3.** `openssl list -kem-algorithms`의 출력에 ML-KEM이 있다는 사실로 알 수 있는 것은?  
> ① 그 서버의 웹 서비스가 ML-KEM으로 키를 설정하고 있다  
> ② 그 컴퓨터의 OpenSSL이 ML-KEM을 지원한다  
> ③ 그 서버의 인증서가 ML-DSA이다  
> ④ 그 서버가 TLS 1.0을 제공하지 않는다
{: .prompt-tip }

**정답:** **②** 지원 목록은 '쓸 수 있다'는 뜻일 뿐 '쓰고 있다'는 뜻이 아니다. 실제 사용은 서비스 설정과 협상 결과로 확인해야 한다(3.4절, 00편 정의 00.5).

> **문제 4.** 실습에서 24.04의 `nginx.conf`에는 `ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3`이 적혀 있었다. 스캔 결과에 대한 설명으로 옳은 것은?  
> ① TLS 1.0부터 1.3까지 모두 제공되었다  
> ② OpenSSL 3.0의 기본 보안 수준 때문에 TLS 1.0·1.1은 제공되지 않았다  
> ③ TLS 1.3만 제공되었다  
> ④ 설정 파일과 스캔 결과는 항상 같다
{: .prompt-tip }

**정답:** **②** 스캔 결과는 TLS 1.2와 1.3만 `offered`였다. OpenSSL 3.0은 보안 수준 1 이상에서 TLS 1.0·1.1을 허용하지 않으며, Ubuntu의 기본 보안 수준은 2이다. 설정 파일만 보고 만든 인벤토리는 틀릴 수 있다(3.3절).

> **문제 5.** 같은 서버를 점검했을 때 sslyze 6.3이 `X25519`만 보고하고 testssl.sh 3.2가 `X25519MLKEM768`을 보고하였다. 가장 적절한 조치는?  
> ① sslyze의 결과를 인벤토리에 그대로 적는다  
> ② 두 결과의 평균을 적는다  
> ③ 도구와 버전을 함께 기록하고 실제 핸드셰이크로 협상 결과를 확인한다  
> ④ 서버를 고전 키 설정만 쓰도록 바꾼다
{: .prompt-tip }

**정답:** **③** 도구가 모르는 알고리즘은 결과에서 빠진다. 실측에서 `openssl s_client`의 협상 결과는 `X25519MLKEM768`이었다(3.5절).

> **문제 6.** 백업 데이터가 AES-256으로 암호화되어 있고, 그 AES 키는 RSA-2048로 래핑되어 함께 보관된다. 정리 14.1에 따른 판단으로 옳은 것은?  
> ① AES-256이므로 양자컴퓨터에 안전하다  
> ② RSA 래핑이 깨지면 AES 키가 드러나므로, 지금 기록된 백업은 CRQC 이후 해독될 수 있다  
> ③ 서명 위협이므로 CRQC 이후에 바꾸면 된다  
> ④ AES-256을 AES-512로 바꾸면 해결된다
{: .prompt-tip }

**정답:** **②** 키 사슬은 가장 약한 고리만큼만 안전하며, 키 래핑의 노출은 HNDL 위협이다(정리 14.1).

> **문제 7.** CycloneDX 1.6 CBOM에서 어떤 알고리즘의 `nistQuantumSecurityLevel`이 0이라는 것의 뜻은?  
> ① 그 알고리즘을 쓰지 않는다  
> ② NIST의 어느 양자 안전성 범주도 만족하지 못한다  
> ③ 가장 강한 범주이다  
> ④ 값을 아직 조사하지 않았다
{: .prompt-tip }

**정답:** **②** 실습의 CBOM에서 X25519, RSA-2048, ECDSA P-256 등 7개가 0이었다. 값을 모르면 sntrup761처럼 필드를 비워 둔다(4.2절, 4.3절).

---

# 연습 문제

이 절의 각 예제는 풀이 전체를 먼저 보여 주며, 뒤따르는 연습은 그 예제와 같은 방법으로 풀도록 구성한다. 기본 연습은 예제 14.1과 같은 인벤토리 항목의 판정을, 실습 연습은 예제 14.2와 같은 인벤토리 수정과 재분석을 다루고, 응용 연습은 키 사슬과 의존 그래프를 이용한 전환 계획을 다룬다.

## 예제

> **예제 14.1** 담당자 설문으로 다음 다섯 행을 더 얻었다. 각 행이 양자 취약한지, 양자 취약하다면 위협이 HNDL인지 위조인지 1.2절의 기준으로 판정하라. 이어서 4.1절의 `classify.py`가 각 행을 어떻게 판정할지 코드의 검사 순서를 따라 예측하고, 사람의 판정과 다른 행이 있으면 그 이유를 설명하라. JWT의 `ES256`은 'P-256 곡선의 ECDSA와 SHA-256'을 뜻하는 이름이다.
{: .prompt-info }

```text
V1,vpn,transport,IKEv2,ECDH P-384,key-establishment,survey
M1,mail,pki,S/MIME,RSA-3072,signature,survey
D1,db,data,TDE,AES-256-XTS,encryption,survey
J1,api,application,JWT,ES256,signature,survey
K1,kms,data,KMIP,ML-KEM-768,key-wrap,survey
```

**풀이.** 먼저 사람이 1.2절의 기준으로 판정한다.

1. `V1` ECDH P-384: 타원곡선 이산로그에 기대므로 양자 취약하다. 용도가 키 설정이므로 위협은 HNDL이며 오늘부터 진행 중이다.
2. `M1` RSA-3072: 인수분해에 기대므로 양자 취약하다. 키 길이를 3072비트로 늘린 것은 쇼어 알고리즘 앞에서 해결책이 되지 못한다. 용도가 서명이므로 위협은 CRQC 이후의 위조이다.
3. `D1` AES-256-XTS: 대칭키 암호이므로 교체 대상이 아니다. 키 길이가 256비트이므로 길이 정책의 검토에서도 문제가 없다.
4. `J1` ES256: ECDSA P-256이므로 양자 취약하고, 서명이므로 위협은 위조이다.
5. `K1` ML-KEM-768 키 래핑: 표준 양자내성 방식이므로 전환 대상이 아니다.

다음으로 `classify.py`의 `verdict` 함수를 따라간다. 이 함수는 이름을 소문자로 바꾼 뒤 부분 문자열을 ① `mlkem`·`ml-kem`·`ml-dsa`·`slh-dsa`, ② `sntrup`, ③ 공개키 키워드(`rsa`, `ecdsa`, `ecdh`, `x25519`, `p-384` 등), ④ `aes`·`chacha`·`sha`의 순서로 검사하고, 어디에도 걸리지 않으면 `unknown`을 돌려준다.

- `ecdh p-384`: ③에서 `ecdh`(그리고 `p-384`)에 걸려 `quantum-vulnerable`이고, 용도가 `signature`가 아니므로 `HNDL (from today)`이다.
- `rsa-3072`: ③에서 `rsa`에 걸려 `quantum-vulnerable`, `forgery after CRQC`이다.
- `aes-256-xts`: ③의 어느 키워드도 들어 있지 않고(`dh`, `dsa` 같은 짧은 키워드도 없다) ④에서 `aes`에 걸려 `symmetric/hash: keep`이다.
- `es256`: ③의 목록에는 `rs256`은 있지만 `es256`은 없고, `ecdsa`라는 글자도 들어 있지 않다. ④에도 걸리지 않으므로 `unknown`이다.
- `ml-kem-768`: ①에서 `ml-kem`에 걸리고, 하이브리드를 가리키는 `x25519`·`p256`·`p384`가 없으므로 `pq (standard)`이다.

예측은 `verdict` 함수를 직접 불러 확인할 수 있다.

```bash
# === Kali ===
cd ~/pqc/14
python3 -c 'from classify import verdict
for a in ["ECDH P-384", "RSA-3072", "AES-256-XTS", "ES256", "ML-KEM-768"]: print(f"{a:12} {verdict(a)}")'
```

```text
ECDH P-384   quantum-vulnerable
RSA-3072     quantum-vulnerable
AES-256-XTS  symmetric/hash: keep
ES256        unknown
ML-KEM-768   pq (standard)
```

사람의 판정과 다른 행은 `J1`이다. 사람은 양자 취약(위조)으로 판정하지만 코드는 `unknown`을 낸다. 4.1절 끝에서 말한 대로 판정 규칙은 알고리즘 이름의 문자열에 기대므로, 규칙을 만들 때 예상하지 못한 이름은 판정하지 못한다. 따라서 `unknown`은 '안전함'이 아니라 '사람이 확인할 항목'으로 다루어야 하며, 규칙을 고친다면 `es256`, `es384` 같은 JWT 이름을 공개키 키워드에 추가한다.

> **예제 14.2** `web-legacy`의 TLS 1.3 키 설정을 하이브리드(`X25519MLKEM768`)로 바꾸고 TLS 1.2를 끈 상황을 인벤토리에서 모의하라. 즉 `T4`의 알고리즘을 `X25519MLKEM768`으로 바꾸고 `T5` 행을 지운 뒤, `classify.py`와 `depgraph.py`를 다시 실행하여 양자 취약 항목의 수와 `customer-records`의 노출 경로가 어떻게 바뀌는지 확인하라.
{: .prompt-info }

**풀이.** 실행하기 전에 예측한다.

1. `T4`의 새 이름 `X25519MLKEM768`은 `mlkem`과 `x25519`를 모두 포함하므로 `pq-hybrid (standard)`로 판정된다. `T5`는 지워진다. 원래 양자 취약 9행 가운데 `T4`와 `T5`가 빠지므로 13행 가운데 7행이 양자 취약이다.
2. 의존 그래프에서는 꼭짓점 `T5:ECDHE P-256` 하나와 변 `web-legacy → T5` 하나가 빠지므로 꼭짓점 24개, 변 20개가 된다. `T4`는 이름만 바뀌므로 개수에 영향이 없다.
3. `customer-records`의 HNDL 경로 셋 가운데 `web-legacy`를 지나는 둘이 사라지고 `backup → B1:RSA-1024` 하나만 남는다. 위조 경로 `T6:RSA-2048`은 인증서가 그대로이므로 남는다.

5.3절 끝의 연습으로 행을 추가했을 수 있으므로, 4.1절의 `inventory.sh`를 다시 실행하여 인벤토리를 원래 상태로 되돌린 뒤 시작한다.

```bash
# === Kali ===
cd ~/pqc/14 && . venv/bin/activate
bash inventory.sh > /dev/null
sed -i 's/^T4,web-legacy,transport,TLS 1.3,X25519,/T4,web-legacy,transport,TLS 1.3,X25519MLKEM768,/' inventory.csv
sed -i '/^T5,/d' inventory.csv
grep '^T' inventory.csv
python3 classify.py | tail -1
python3 depgraph.py
```

```text
T1,web-pqc,transport,TLS 1.3,X25519MLKEM768,key-establishment,scan
T2,web-pqc,pki,X.509,ECDSA P-256,signature,scan
T3,web-pqc,transport,TLS 1.3,AES-256-GCM,encryption,scan
T4,web-legacy,transport,TLS 1.3,X25519MLKEM768,key-establishment,scan
T6,web-legacy,pki,X.509,RSA-2048,signature,scan
quantum-vulnerable: 7 of 13 rows
graph: 24 nodes, 20 edges

device-firmware (protection 15y): 1 quantum-vulnerable dependencies
  forgery device-firmware -> firmware -> F1:RSA-2048

customer-records (protection 10y): 2 quantum-vulnerable dependencies
  HNDL    customer-records -> backup -> B1:RSA-1024
  forgery customer-records -> web-legacy -> T6:RSA-2048

member-login (protection 3y): 2 quantum-vulnerable dependencies
  forgery member-login -> hr-app -> A1:RS256
  forgery member-login -> web-pqc -> T2:ECDSA P-256

admin-access (protection 1y): 2 quantum-vulnerable dependencies
  forgery admin-access -> ssh-pqc -> S2:Ed25519
  forgery admin-access -> ssh-legacy -> S4:Ed25519
```

결과는 예측과 같다. 이 모의가 보여 주는 핵심은 두 가지이다. 첫째, 웹 서버의 키 설정을 바꾸어도 `customer-records`에는 백업의 RSA-1024 래핑이라는 HNDL 경로가 남는다. 정리 14.1에 따라 데이터의 보호 수준은 가장 약한 고리로 정해지므로, 이 데이터에 대해서는 전송 구간만 바꾼 전환은 끝난 것이 아니다. 둘째, 인벤토리를 고치는 것은 실제 전환의 **결과**를 기록하는 일이어야 한다. 실제 기관에서는 서버를 바꾼 뒤 3.3절의 `scan_tls.sh`로 `KEMs offered`와 TLS 1.2의 `not offered`를 확인하고 나서 이 행을 고친다. 확인이 끝나면 `bash inventory.sh > /dev/null`로 인벤토리를 되돌린다.

## 기본 연습

> **연습 14.1** 다음 알고리즘 이름을 `classify.py`가 어떻게 판정할지 예측하고, 1.2절과 12편의 내용에 비추어 그 판정이 옳은지 평가하라. `X25519Kyber768Draft00`(키 설정), `Kyber768`(키 설정), `SecP384r1MLKEM1024`(키 설정), `Ed448`(서명).
{: .prompt-tip }

**풀이:**

- `x25519kyber768draft00`: ①의 `mlkem`·`ml-kem`이 없고 ②의 `sntrup`도 없으며, ③에서 `x25519`에 걸려 `quantum-vulnerable`, `HNDL (from today)`로 판정된다. 그러나 이것은 12편 2.1절에서 본 표준 확정 전의 하이브리드 그룹(Kyber 초안과 X25519의 결합, 번호 `0x6399`)이므로 X25519 단독과 같은 '오늘부터 진행 중인 HNDL'로 분류하는 것은 옳지 않다. 바른 판정은 '비표준 양자내성 하이브리드'이다. 다만 표준이 아니고 지금은 폐기된 그룹이므로 `X25519MLKEM768`로의 전환 대상인 것은 맞다.
- `kyber768`: 어느 키워드에도 걸리지 않아 `unknown`으로 판정된다. Kyber는 ML-KEM의 표준 확정 전 형태이며 표준 ML-KEM과 호환되지 않으므로(04편), 사람이 '비표준 양자내성'으로 판정해야 한다.
- `secp384r1mlkem1024`: ①의 `mlkem`에 걸리고, 이름 안에 `p384`가 부분 문자열로 들어 있으므로 `pq-hybrid (standard)`로 판정된다. RFC 10024의 그룹이므로 옳다(표 12-2).
- `ed448`: ③의 `ed448`에 걸려 `quantum-vulnerable`이고, 서명이므로 `forgery after CRQC`이다. 옳다.

고치는 방법은 ② 단계의 조건을 `"sntrup" in a or "kyber" in a`처럼 넓혀, 공개키 검사보다 먼저 비표준 양자내성으로 판정하게 하는 것이다. 이때 검사 순서가 중요하다. `kyber` 검사를 공개키 검사 뒤에 두면 `X25519Kyber768Draft00`은 여전히 `x25519`에 먼저 걸린다. 이는 4.1절에서 공개키 검사를 대칭키·해시 검사보다 먼저 하는 이유와 같은 문제이다.

> **연습 14.2** `make_cbom.py`의 `ALG` 사전에 다음 알고리즘을 추가하려 한다. 각각의 `primitive`와 `nistQuantumSecurityLevel`을 정하라. `ML-KEM-1024`(키 래핑), `ML-DSA-44`(서명), `ECDH P-384`(키 설정), `AES-192-GCM`(암호화).
{: .prompt-tip }

**풀이:** 04편 정의 04.3의 보안 범주와 4.2절의 표기 규칙을 따른다.

- `ML-KEM-1024`: 키 캡슐화이므로 `kem`이고, 보안 범주 5이므로(06편) 5이다.
- `ML-DSA-44`: `signature`이고, 범주 2이므로(08편) 2이다. 범주 2는 AES-128이 아니라 SHA-256의 충돌 탐색을 기준으로 하므로, AES-128급이라는 이유로 1을 적으면 틀린다.
- `ECDH P-384`: 키 합의이므로 `key-agree`이고, 쇼어 알고리즘으로 깨지므로 어느 범주도 만족하지 못해 0이다. P-256보다 고전 컴퓨터에 대한 안전성이 높더라도 양자 범주는 0이라는 점이 핵심이다.
- `AES-192-GCM`: 인증 암호이므로 실습의 `AES-256-GCM`과 같이 `ae`이고, 범주 3의 기준이 바로 AES-192의 키 탐색이므로 3이다.

추가할 줄은 예를 들어 `"ML-DSA-44": ("signature", 2, ["sign", "verify"]),`와 같은 형태이다. 이 값들이 정확해야 4.3절처럼 CBOM에서 `nistQuantumSecurityLevel`이 0인 항목만 골라 전환 대상을 기계적으로 뽑을 수 있다.

> **연습 14.3** 원래의 14행 인벤토리에 예제 14.1의 다섯 행을 더하면 `classify.py`의 마지막 줄은 무엇이 되는가? 사람의 판정으로 센 양자 취약 행의 수, HNDL 위협과 위조 위협 행의 수와 비교하고, 그 차이가 인벤토리 보고서에 주는 영향을 설명하라.
{: .prompt-tip }

**풀이:** 원래 14행 가운데 양자 취약은 9행이다(4.1절). 더하는 다섯 행 가운데 코드가 양자 취약으로 판정하는 것은 `V1`과 `M1`의 두 행이므로 마지막 줄은 `quantum-vulnerable: 11 of 19 rows`이다. 사람의 판정으로는 `J1`(ES256)도 양자 취약이므로 12행이다. 위협별로 보면 HNDL은 원래 3행(`T4`, `T5`, `B1`)에 `V1`이 더해져 4행이며, 이는 코드와 사람이 같다. 차이는 위조 쪽에서 생긴다. 원래 6행에 `M1`이 더해져 코드는 7행, `J1`까지 더한 사람의 판정은 8행이다. 자동 집계만 보고서에 옮기면 양자 취약 항목이 실제보다 적게 보이므로, `unknown`으로 판정된 행의 수를 따로 보고하고 그 행들은 모두 사람이 확인하도록 해야 한다.

## 실습 연습

> **연습 14.4** 예제 14.2와 같은 방법으로 백업 시스템의 전환을 모의하라. `B1`의 알고리즘을 `ML-KEM-768`로, `B2`를 `AES-256-CBC`로 바꾼 뒤 `classify.py`, `depgraph.py`, `make_cbom.py`를 차례로 실행하라. `make_cbom.py`가 실패하면 그 원인을 찾아 고치고, CBOM의 결과를 4.3절과 비교하라.
{: .prompt-tip }

**풀이:** 인벤토리를 되돌린 뒤 두 행을 고치고 세 스크립트를 실행한다.

```bash
# === Kali ===
cd ~/pqc/14 && . venv/bin/activate
bash inventory.sh > /dev/null
sed -i -e 's/^B1,backup,data,archive,RSA-1024,/B1,backup,data,archive,ML-KEM-768,/' \
       -e 's/^B2,backup,data,archive,AES-128-CBC,/B2,backup,data,archive,AES-256-CBC,/' inventory.csv
grep '^B' inventory.csv
python3 classify.py | grep -E '^B|quantum-vulnerable:'
python3 depgraph.py | grep -A 4 '^customer-records'
python3 make_cbom.py 2>&1 | tail -1
```

```text
B1,backup,data,archive,ML-KEM-768,key-wrap,survey
B2,backup,data,archive,AES-256-CBC,encryption,survey
B1  backup      ML-KEM-768               pq (standard)             -
B2  backup      AES-256-CBC              symmetric/hash: keep      -
quantum-vulnerable: 8 of 14 rows
customer-records (protection 10y): 3 quantum-vulnerable dependencies
  HNDL    customer-records -> web-legacy -> T4:X25519
  HNDL    customer-records -> web-legacy -> T5:ECDHE P-256
  forgery customer-records -> web-legacy -> T6:RSA-2048

KeyError: 'AES-256-CBC'
```

`classify.py`와 `depgraph.py`는 이름의 문자열로 판정하므로 새 이름도 처리하지만, `make_cbom.py`는 알고리즘마다 `primitive`와 범주를 `ALG` 사전에서 찾으므로 사전에 없는 이름에서 `KeyError`로 멈춘다. 알고리즘 이름을 정렬한 순서로 처리하므로 먼저 걸린 것이 `AES-256-CBC`이고, `ML-KEM-768`도 사전에 없다. 연습 14.2의 방법으로 두 항목을 정하여(`ML-KEM-768`은 `kem`과 범주 3, `AES-256-CBC`는 `block-cipher`와 범주 5) `ALG = {` 바로 아래에 추가하고 다시 실행한다.

```bash
# === Kali ===
cd ~/pqc/14 && . venv/bin/activate
sed -i 's/^ALG = {$/ALG = {\n    "ML-KEM-768":             ("kem", 3, ["keygen", "encapsulate", "decapsulate"]),\n    "AES-256-CBC":            ("block-cipher", 5, ["encrypt", "decrypt"]),/' make_cbom.py
grep -A 2 '^ALG = {' make_cbom.py
python3 make_cbom.py
python3 check_cbom.py
```

```text
ALG = {
    "ML-KEM-768":             ("kem", 3, ["keygen", "encapsulate", "decapsulate"]),
    "AES-256-CBC":            ("block-cipher", 5, ["encrypt", "decrypt"]),
cbom.json: 26 components {'algorithm': 12, 'protocol': 5, 'certificate': 2, 'application': 7}
level 0 (no NIST PQ category): ECDHE P-256, ECDSA P-256, Ed25519, RS256, RSA-2048, X25519
```

구성 요소의 수는 4.3절과 같은 26개이지만(알고리즘 2개가 빠지고 2개가 들어왔다), 범주 0의 목록에서 `RSA-1024`가 사라져 6개가 되었다. 마지막 `check_cbom.py`는 구성 요소의 구조가 4.3절과 같으므로 `CycloneDX 1.6 schema: valid`를 출력해야 한다. `B2`를 AES-256으로 바꾼 것은 판정(유지)을 바꾸지 않지만 CBOM의 범주를 1에서 5로 올린다.

해석에서 주의할 점이 있다. 이 모의는 **새로 만드는 백업**의 상태를 적은 것이다. 정리 14.1에 따르면 RSA-1024로 래핑된 기존 백업은 여전히 노출되어 있으므로, 기존 백업을 새 DEK로 다시 암호화하고 옛 래핑 사본을 폐기할 때까지(5.3절) 인벤토리에는 기존 백업을 나타내는 행(예: `B0,backup-old,data,archive,RSA-1024,key-wrap,survey`)을 남겨 두어야 한다. 확인이 끝나면 `bash inventory.sh > /dev/null`로 인벤토리를 되돌린다. 고친 `make_cbom.py`는 그대로 두어도 원래 인벤토리의 결과에 영향을 주지 않는다.

> **연습 14.5** 4.1절의 인벤토리에는 `hr-app`의 전송 구간이 빠져 있었다(5.3절). 담당자에게 물어 `hr-app`이 TLS 1.2와 ECDHE P-256으로 접속을 받는다는 답을 얻었다고 하자. 이 행을 `A2`로 추가하고 `classify.py`, `depgraph.py`, `make_cbom.py`를 다시 실행하여 무엇이 달라지는지 확인하라.
{: .prompt-tip }

**풀이:** 인벤토리를 되돌린 뒤 한 행을 덧붙이고 세 스크립트를 실행한다.

```bash
# === Kali ===
cd ~/pqc/14 && . venv/bin/activate
bash inventory.sh > /dev/null
echo "A2,hr-app,transport,TLS 1.2,ECDHE P-256,key-establishment,survey" >> inventory.csv
python3 classify.py | tail -2
python3 depgraph.py | head -1
python3 depgraph.py | grep -A 3 '^member-login'
python3 make_cbom.py
```

```text
A2  hr-app      ECDHE P-256              quantum-vulnerable        HNDL (from today)
quantum-vulnerable: 10 of 15 rows
graph: 26 nodes, 22 edges
member-login (protection 3y): 3 quantum-vulnerable dependencies
  forgery member-login -> hr-app -> A1:RS256
  HNDL    member-login -> hr-app -> A2:ECDHE P-256
  forgery member-login -> web-pqc -> T2:ECDSA P-256
cbom.json: 27 components {'algorithm': 12, 'protocol': 6, 'certificate': 2, 'application': 7}
level 0 (no NIST PQ category): ECDHE P-256, ECDSA P-256, Ed25519, RS256, RSA-1024, RSA-2048, X25519
```

달라진 점은 세 가지이다.

1. 양자 취약 행이 9개에서 10개로, HNDL 위협 행이 3개에서 4개로 늘었다.
2. 의존 그래프에 꼭짓점 `A2:ECDHE P-256` 하나와 변 `hr-app → A2` 하나가 더해졌고(25개와 21개에서 26개와 22개로), `member-login`에 처음으로 HNDL 경로가 나타났다. 4.1절의 인벤토리로는 이 경로를 찾을 수 없었는데, 이는 탐색의 잘못이 아니라 그래프에 행이 없었기 때문이다. 정리 14.2 뒤의 설명대로 의존 분석의 완전성은 인벤토리의 완전성에 달려 있다.
3. CBOM에는 `TLS 1.2 on hr-app` 프로토콜이 더해져 프로토콜이 6개, 구성 요소가 27개가 되었다. 알고리즘은 이미 있던 `ECDHE P-256`을 가리키므로 12개 그대로이고, 범주 0의 목록도 변하지 않는다. 같은 알고리즘이 여러 시스템에서 쓰여도 CBOM에서는 알고리즘 하나를 여러 프로토콜이 가리키는 구조이기 때문이다.

`member-login`의 보호 필요 기간은 3년으로 짧지만, 이 경로는 오늘 기록된 로그인 정보가 나중에 해독될 수 있다는 뜻이므로 15편에서 우선순위를 정할 때 함께 고려해야 한다. 확인이 끝나면 `bash inventory.sh > /dev/null`로 인벤토리를 되돌린다.

## 응용 연습

> **연습 14.6** 추가 설문으로, 이 기관의 백업 시스템이 DEK를 두 번 래핑해 보관한다는 사실이 밝혀졌다. 하나는 `B1`의 RSA-1024 래핑이고, 다른 하나는 재해 복구를 위해 별도의 금고에 보관하는 에스크로 키(RSA-2048)로의 래핑이다. (1) 이 구조를 정의 14.6의 키 사슬로 나타내고, (2) 인벤토리에 어떻게 반영해야 `depgraph.py`가 두 노출 경로를 모두 찾는지 설명하며, (3) 연습 14.4처럼 `B1`만 ML-KEM으로 바꾸는 전환 계획의 문제점과 올바른 전환 순서를 제시하라.
{: .prompt-tip }

**풀이 방향:**

- **(1) 키 사슬.** 같은 DEK $K_0$를 보호하는 사슬이 두 개이다. 사슬 A는 $M_1$ = RSA-1024 래핑, $K_1$ = 백업 시스템의 RSA 개인키이고, 사슬 B는 $M_1^{\prime}$ = RSA-2048 래핑, $K_1^{\prime}$ = 에스크로 개인키이다. 두 사슬 모두 양자 취약한 고리를 가지므로 정리 14.1에 따라 각 사슬이 **단독으로** 데이터 $D$를 노출시킨다. 이는 정리 14.1 뒤에서 '정리의 역이 성립하지 않는' 예로 든 에스크로 상황이다.
- **(2) 인벤토리 반영.** 예를 들어 `B3,backup,data,archive,RSA-2048,key-wrap,survey` 행을 추가한다. 용도가 `key-wrap`이므로 `classify.py`가 HNDL 위협으로 판정하고, 그래프에 `backup → B3:RSA-2048` 변이 생겨 `customer-records`의 HNDL 경로로 나타난다. 에스크로 금고를 별도 시스템(예: `escrow`)으로 두고 `data.csv`의 `systems`에 추가하는 방법도 있으며, 이렇게 하면 담당자와 위치가 다른 자산을 따로 관리할 수 있다. 어느 쪽이든 그래프에 없는 경로는 찾을 수 없다(정리 14.2).
- **(3) 전환 계획.** `B1`만 바꾸면 사슬 B가 남아 데이터는 여전히 노출된다. 하나의 데이터에 걸린 사슬이 여럿이면, 가장 약한 사슬이 전체의 보호 수준을 정한다. 올바른 순서는 (가) 인벤토리와 설문으로 DEK의 모든 래핑 경로를 찾고, (나) 새 에스크로 키를 포함한 모든 래핑을 ML-KEM 기반으로 바꾸며, (다) 장기 보관 백업은 새 DEK로 다시 암호화하고 옛 RSA 래핑 사본(에스크로 금고의 사본 포함)을 폐기하고(5.3절), (라) 변경 내용을 인벤토리와 CBOM에 반영하는 것이다(6절의 원칙 3). 이미 외부로 나간 사본은 어떤 조치로도 안전해지지 않는다는 점(심화 문제 1)도 함께 지적한다.
- **평가 기준.** 두 사슬을 각각 독립된 노출 경로로 보았는가, 그래프에 반영하는 방법이 구체적인가, 재암호화와 옛 사본 폐기를 전환 절차에 넣었는가.

---

# 심화 문제

> **문제 1.** 어떤 기관의 문서 보관 시스템은 문서를 AES-256-GCM으로 암호화하고, 문서 키를 부서 키(AES-256 키 래핑)로 감싸며, 부서 키는 다시 RSA-3072로 래핑된 채 키 관리 서버에 보관된다. 이 구조를 정의 14.6의 키 사슬로 나타내고, 정리 14.1을 적용하여 어느 고리를 바꾸어야 하는지 답하라. 또 그 고리를 ML-KEM으로 바꾼 뒤에도 이미 보관된 데이터에 대해 해야 할 일은 무엇인지 설명하라.
{: .prompt-tip }

**풀이 방향:** $K_0$ = 문서 키, $M_1$ = AES 키 래핑, $K_1$ = 부서 키, $M_2$ = RSA-3072 래핑, $K_2$ = 키 관리 서버의 RSA 개인키인 길이 2의 사슬이다. $M_1$은 대칭키이므로 양자컴퓨터로 깨지지 않지만 $M_2$는 양자 취약하므로, 정리 14.1의 $i = 2$에 해당하여 $K_1$, 이어서 $K_0$와 문서가 노출된다. 바꿀 고리는 $M_2$이다. 그러나 래핑 방식만 ML-KEM으로 바꾸는 것으로는 부족하다. 공격자가 옛 RSA 래핑 사본(백업·복제본)을 확보했다면 CRQC 이후 옛 부서 키 $K_1$이 드러나고, 그 $K_1$로 감싼 문서 키 사본까지 확보했다면 옛 문서 키 $K_0$도 드러난다. 따라서 (1) 새 부서 키를 만들어 ML-KEM 기반으로 보호하고, (2) 장기 보호가 필요한 문서는 새 문서 키로 다시 암호화하며, (3) 옛 래핑 사본과 옛 암호문 사본을 찾아 폐기해야 한다. 이미 외부로 나간 사본은 어떤 조치로도 안전해지지 않는다는 점이 핵심이며, 이것이 HNDL에 대한 전환을 서둘러야 하는 이유이다.

> **문제 2.** 정리 14.2의 탐색은 그래프 안의 노출 후보를 빠짐없이 찾지만, 5.2절에서 보았듯이 거짓 양성이 있을 수 있다. 실습의 `customer-records → web-legacy → T5:ECDHE P-256` 경로가 실제 노출인지 판단하려면 어떤 추가 정보가 필요한지 설명하고, 그 정보를 얻기 위한 점검 방법을 제안하라.
{: .prompt-tip }

**풀이 방향:** `T5`는 TLS 1.2 경로이므로, 실제 노출 여부는 고객 기록을 다루는 클라이언트가 TLS 1.2로 접속하는지에 달려 있다. 필요한 정보는 실제 접속의 프로토콜 버전과 협상 그룹의 분포이다. 서버 접속 로그에 `$ssl_protocol`과 협상 그룹(nginx의 `$ssl_curve`)을 남기도록 설정하여 일정 기간 집계하거나, 연동 기관의 클라이언트 목록을 설문으로 확인하는 방법이 있다. TLS 1.2 접속이 없다면 서버에서 TLS 1.2를 끄는 것으로 경로를 없앨 수 있고, 있다면 그 클라이언트의 전환이 함께 필요하다.

---

# 핵심 용어

| 용어 | 영문 | 뜻 |
|---|---|---|
| 암호 전환 | cryptographic transition, migration | 시스템의 암호를 더 안전한 것으로 바꾸는 조직적 과정(정의 14.1) |
| 사용 중단 권고 | deprecated | 쓸 수는 있으나 위험을 감수하며 퇴출을 준비해야 하는 상태(정의 14.2) |
| 금지 | disallowed | 새로운 보호에 쓸 수 없는 상태 |
| 레거시 사용 | legacy use | 과거에 보호된 데이터의 복호·서명 검증에만 쓰는 상태 |
| 한시적 허용 / 제한 | - | 한국 초안의 상태 단계: 기한 내 허용 / 이미 보호된 데이터의 처리에만 사용 |
| 암호자산 | cryptographic asset | 알고리즘, 키, 인증서, 프로토콜, 암호 모듈 등 암호 기능의 구성 요소(정의 14.3) |
| 암호자산 인벤토리 | cryptographic inventory | 조직의 암호자산을 빠짐없이 기록·관리하는 목록(정의 14.4) |
| 보호 필요 기간 | protection period | 데이터가 기밀로 유지되어야 하는 기간(법정 보존 기간과는 다르다) |
| 호스트 점검 | host-based assessment | 서버 안에서 설정과 버전을 확인하는 조사 방법 |
| 암호자산 명세서 | Cryptography Bill of Materials, CBOM | 암호자산과 의존 관계를 기계가 읽는 형식으로 기술한 명세서(정의 14.5) |
| CycloneDX / ECMA-424 | CycloneDX / ECMA-424 | SBOM·CBOM 표준 형식과 그 Ecma 국제 표준 |
| NIST 양자 안전성 범주 | NIST quantum security category | 양자 공격에 대한 안전성 범주(1~5, CBOM의 nistQuantumSecurityLevel에서는 0 = 범주 미충족) |
| 키 사슬 | key chain | 데이터를 보호하는 키들이 래핑·전송으로 이어진 구조(정의 14.6, 정리 14.1) |
| 키 래핑 | key wrapping | 키를 다른 키로 암호화하여 보관·전송하는 것 |
| 의존 그래프 / 의존 폐포 | dependency graph / dependency closure | 데이터·시스템·알고리즘의 의존 관계 그래프 / 한 데이터에서 도달 가능한 꼭짓점 집합(정의 14.7, 정리 14.2) |
| 너비 우선 탐색 | breadth-first search, BFS | 큐를 써서 가까운 꼭짓점부터 방문하는 그래프 탐색 |
| 암호 민첩성 | crypto-agility | 운영을 해치지 않고 알고리즘을 교체·적응시키는 능력(정의 14.8) |
| cbomkit-theia | cbomkit-theia | 디렉터리·컨테이너 이미지에서 인증서·키·설정 파일을 찾아 CBOM을 만들거나 보강하는 오픈소스 도구(4.4절) |

# 참고문헌

1. NIST, *IR 8547: Transition to Post-Quantum Cryptography Standards*, 2026.
2. E. Barker, A. Roginsky, *SP 800-131A Rev. 2: Transitioning the Use of Cryptographic Algorithms and Key Lengths*, NIST, 2019.
3. NIST, *FIPS 46: Data Encryption Standard*, 1977. / *FIPS 197: Advanced Encryption Standard (AES)*, 2001.
4. X. Wang, Y. L. Yin, H. Yu, "Finding Collisions in the Full SHA-1," *CRYPTO 2005*, LNCS 3621, pp. 17–36, 2005.
5. M. Stevens, E. Bursztein, P. Karpman, A. Albertini, Y. Markov, "The First Collision for Full SHA-1," *CRYPTO 2017*, 2017.
6. NIST, "NIST Retires SHA-1 Cryptographic Algorithm," 2022-12-15.
7. NIST, *CSWP 39 (upd1): Considerations for Achieving Crypto Agility: Strategies and Practices*, 2026.
8. Ecma International, *ECMA-424: CycloneDX Bill of Materials Specification*, 1st ed., 2024.
9. OWASP CycloneDX, *CycloneDX v1.6 JSON Schema* (bom-1.6.schema.json), 2024.
10. 과학기술정보통신부·한국인터넷진흥원, 「민간 양자내성암호 전환 가이드」(Draft), 2026.
11. 국가정보원·국가보안기술연구소, 「암호 안전성 기준」·「PQC 전환 가이드북」(초안), 2026.
12. OpenSSL, *Migration guide: OpenSSL 3.0* (보안 수준과 TLS 1.0·1.1에 관한 변경 사항).
13. testssl.sh 3.2 문서, https://testssl.sh/
14. T. H. Cormen, C. E. Leiserson, R. L. Rivest, C. Stein, *Introduction to Algorithms*, 4th ed., MIT Press, 2022 (너비 우선 탐색).
15. PQCA(Post-Quantum Cryptography Alliance), *cbomkit-theia* (github.com/cbomkit/cbomkit-theia), Apache-2.0, 2026년 12월 판.
