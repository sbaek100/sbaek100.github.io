# 실습 환경 실측 (2026-12-11, 이 PC)

| 환경 | 버전 | PQC |
|---|---|---|
| WSL Ubuntu 24.04.4 | OpenSSL 3.0.13, OpenSSH 9.6p1 | **없음** (ML-KEM/ML-DSA 미지원) |
| WSL Kali rolling | OpenSSL 3.6.2 (2026-04-07), OpenSSH 10.3p1 | **전부 동작** |
| Windows Python 3.10.11 venv | kyber-py 1.2.0, dilithium-py 1.5.1 (pip, 컴파일 불필요) | 동작 |

## Kali OpenSSL 3.6.2에서 확인한 명령
- `openssl list -kem-algorithms` → ML-KEM-512/768/1024, X25519MLKEM768, X448MLKEM1024, SecP256r1MLKEM768, SecP384r1MLKEM1024
- `openssl list -tls-groups` → MLKEM512/768/1024, SecP256r1MLKEM768, X25519MLKEM768, SecP384r1MLKEM1024
- `openssl genpkey -algorithm ML-KEM-768 -out kem.key` / `openssl pkey -in kem.key -pubout -out kem.pub`
- `openssl pkeyutl -encap -inkey kem.pub -pubin -out ct.bin -secret ss1.bin` → ct 1088 B, secret 32 B
- `openssl pkeyutl -decap -inkey kem.key -in ct.bin -secret ss2.bin` → `cmp` 일치. 공개키 PEM 1686 B, DER 1206 B(=1184+SPKI 헤더)
- `openssl genpkey -algorithm ML-DSA-65` / `openssl pkeyutl -sign -inkey sig.key -in msg.txt -rawin -out msg.sig` → 3309 B / `-verify ... -rawin -sigfile` → "Signature Verified Successfully"
- `openssl req -x509 -new -key sig.key -subj "/CN=pqc-ca"` → Signature Algorithm: ML-DSA-65, PEM 7509 B
- `openssl s_server -groups X25519MLKEM768` + `openssl s_client -groups X25519MLKEM768` → "Negotiated TLS1.3 group: X25519MLKEM768", "Peer signature type: mldsa65"
- `ssh -Q kex` → mlkem768x25519-sha256, sntrup761x25519-sha512
- `openssl speed -seconds 1 -kem-algorithms` → ML-KEM-768 keygen 29µs / encaps 18µs / decaps 27µs, X25519MLKEM768 55/70/61µs (이 PC)
- `-signature-algorithms` 전체는 SLH-DSA 때문에 5분 이상 → 실습에선 알고리즘을 지정해 측정

## Python (Windows)
```
from kyber_py.ml_kem import ML_KEM_768   # ek 1184, dk 2400, ct 1088
from dilithium_py.ml_dsa import ML_DSA_65 # pk 1952, sig 3309, 위변조 시 False
```

## 시사점
- Ubuntu 24.04 기본 패키지로는 PQC 실습 불가 → Ubuntu 26.04 LTS(버전 확인 중) 또는 Kali를 PQC 실습 장비로 사용

## openssl speed -signature-algorithms (Kali, 이 PC) 발췌 — 서명 1회 시간
- SLH-DSA-SHAKE-128s 서명 0.53 s, 128f 0.025 s / 검증 0.5~1.5 ms → "s(작은 서명)는 느리고 f(빠름)는 서명이 큼" 체감 소재
- SLH-DSA-SHAKE-192s 서명 0.915 s

## Ubuntu 26.04 (WSL Ubuntu-26.04, 2026-12-11 설치·실측)
- Ubuntu 26.04.1 LTS (Resolute Raccoon), OpenSSL 3.5.5 27 Jan 2026, OpenSSH_10.2p1 Ubuntu-2ubuntu3.5, Python 3.14.4
- `openssl list -tls-groups -tls1_3` 끝부분: MLKEM512:MLKEM768:MLKEM1024:SecP256r1MLKEM768:X25519MLKEM768:SecP384r1MLKEM1024
- SLH-DSA 12세트 모두 목록에 있음
- `ssh -Q kex` 마지막 줄 mlkem768x25519-sha256
- **기본 협상(-groups 없이 s_server/s_client)**: 26.04 → `Negotiated TLS1.3 group: X25519MLKEM768` / 24.04 → `Server Temp Key: X25519, 253 bits` (같은 명령, 다른 결과 → 00편 체험)
- 24.04: `openssl list -tls-groups` 옵션 자체가 없음(Unknown option), `-kem-algorithms`는 RSA만

## SSH 키 설정 실측 (2026-12-11, Kali OpenSSH 10.3p1 클라이언트 → 임시 sshd)
- → Ubuntu 24.04 sshd(OpenSSH 9.6p1, 기본 설정): `kex: algorithm: sntrup761x25519-sha512@openssh.com` — **이미 PQ 하이브리드(Streamlined NTRU Prime)라 경고 없음**. 단 NIST 표준 알고리즘은 아님
- → Ubuntu 26.04 sshd(OpenSSH 10.2p1): `kex: algorithm: mlkem768x25519-sha256`
- → 24.04 sshd + `KexAlgorithms=curve25519-sha256`(고전 전용 설정): 경고 3줄 출력
  `** WARNING: connection is not using a post-quantum key exchange algorithm.` / `** This session may be vulnerable to "store now, decrypt later" attacks.` / `** The server may need to be upgraded. See https://openssh.com/pq.html`
- 교훈: "24.04면 경고"는 틀림. 경고 재현은 **고전 전용 설정**으로 한다. 24.04 vs 26.04 대비는 "PQ 여부"가 아니라 "비표준 sntrup761 vs 표준 ML-KEM"

## Cloudflare cdn-cgi/trace (2026-12-11)
- 26.04 curl 8.18/OpenSSL 3.5.5 → `kex=X25519MLKEM768`, s_client `Negotiated TLS1.3 group: X25519MLKEM768`
- 24.04 curl 8.5/OpenSSL 3.0.13 → `kex=X25519`, s_client `Server Temp Key: X25519, 253 bits`
- Kali curl 8.21/OpenSSL 3.6.2 → `kex=X25519MLKEM768`
- 브라우저(Chromium 156) → `http=http/3`, `tls=TLSv1.3`, `kex=X25519MLKEM768`
