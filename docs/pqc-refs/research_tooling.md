# 실습 도구 사실 확인 (2026-12-11) + 이 PC 실측
## OpenSSL
- ML-KEM/ML-DSA/SLH-DSA + X25519MLKEM768 등은 3.5.0(2025-04-08)부터. 지원 계열: 3.5 LTS(3.5.10, EOL 2030-04-08), 4.0(4.0.4), 4.1(4.1.1). 3.6은 지원 종료
- 3.5 기본 그룹 `?*X25519MLKEM768 / ?*X25519:?secp256r1 / ...` → 클라이언트가 X25519MLKEM768+X25519 두 key share 전송. TLS 서명 기본값에 ML-DSA가 맨 앞
- pkeyutl ML-DSA는 -rawin 불필요(써도 동작 확인), stdin 입력 불가. `openssl req -x509 -newkey ML-DSA-65 -noenc ...`
- speed 알고리즘명 대문자(ML-KEM-768). `-kem-algorithms`/`-signature-algorithms`로 전체
## Ubuntu / Kali
| 릴리스 | OpenSSL | OpenSSH | Wireshark |
|---|---|---|---|
| 24.04 | 3.0.13 (PQC 없음, 백포트 계획 없음) | 9.6p1 | 4.2.2 (그룹명 미표시) |
| **26.04 LTS** | **3.5.5** | **10.2p1** | 4.6.4 |
| Kali rolling(저장소) | 3.6.5 | 10.6p2 | 4.6.10 |
- 이 PC WSL Kali는 OpenSSL 3.6.2/OpenSSH 10.3(업데이트 전) — 동작 확인 완료
- → 실습 서버 Ubuntu 26.04, 24.04는 "비PQ 대조군"
## 서버·분석 도구
- nginx: OpenSSL 3.5+ 빌드면 `ssl_ecdh_curve` 비워 두기(기본 X25519MLKEM768). 고전 곡선만 명시하면 PQ가 조용히 빠짐(좋은 실습 소재). 명시 예 `?X25519MLKEM768/X25519:secp384r1:prime256v1`
- Apache: `SSLOpenSSLConfCmd Groups X25519MLKEM768:X25519`
- Wireshark 4.4.7+ 에서 group 4588 = X25519MLKEM768 표시
- testssl.sh 3.2+(최신 3.2.5) KEM·ML-DSA 점검; sslyze 7.0(2026-11-29) `--supported_groups`; nmap ssl-enum-ciphers는 TLS1.3 그룹 미나열 → 비권장
- OpenSSH 10.0 기본 mlkem768x25519-sha256; 10.1+ 비PQ 접속 시 "** WARNING: connection is not using a post-quantum key exchange algorithm." (WarnWeakCrypto); 10.6 서버 로그. → Kali(10.6)→Ubuntu 24.04(9.6) 접속 시 경고 재현, 26.04는 mlkem 협상
- CBOM: CycloneDX 1.6=ECMA-424 1판, 1.7=2판(2025-12). **cbomkit-theia**(docker 한 줄, 디렉터리·이미지의 인증서·키 스캔) 가장 쉬움; cdxgen(npm); CBOMkit(무거움)
- 점검 웹: Cloudflare Radar post-quantum(공인 서버만), https://www.cloudflare.com/cdn-cgi/trace (kex= 표시)
## Python (Windows 3.10, 이 PC 실측 완료)
| 패키지 | 결과 |
|---|---|
| kyber-py 1.2.0 (순수 Python) | ML-KEM-768 ek 1184/ct 1088 일치 ✔ — 원리 학습용(코드 읽기 쉬움), "실사용 금지" 경고 |
| dilithium-py 1.5.1 (순수 Python) | ML-DSA-65 sig 3309, 위변조 False ✔ |
| cryptography 51.0.1 (휠, OpenSSL 4.1.1 내장) | `mlkem.MLKEM768PrivateKey`, `mldsa.MLDSA65PrivateKey` 동작 ✔ — 실무 API |
| pqcrypto 1.0.0 (Rust 휠) | `from pqcrypto.kem.hqc_128 import keygen, encaps, decaps` HQC-128 pk 2241/ct 4433 ✔, Classic McEliece 348864 pk 261120 ✔ |
| SLH-DSA 0.2.5 (순수 Python, import명 `slhdsa`) | `KeyPair.gen(sha2_128s).sign_pure()` sig 7856 B 2.29 s, 128f 17088 B 0.11 s ✔ |
| quantcrypt | 저장소 archived → 제외 |
| liboqs-python | 첫 import 시 C 빌드 → 제외 |
