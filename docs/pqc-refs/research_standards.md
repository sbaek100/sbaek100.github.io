# 표준 사실 확인 (2026-12-11, 웹 1차 출처)
## NIST
- FIPS 206(FN-DSA): **초안(IPD)도 미공개**. 2026-09-28 pqc-forum "New plan for FN-DSA"(고정소수점 64.64 서명/32.32 키생성) → 지연. 크기 FN-DSA-512 pk 897/sig 666, 1024 pk 1793/sig 1280. https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/7z-y5qp-W2Y/m/a11CmUsuBQAJ
- HQC: FIPS 207(예정 번호, NIST 2025-09 발표 제목) **초안 미발표**(draft-preussmattsson-tls-hqckem-03, 2026-10-20). 2025-03 계획 "1년 뒤 초안, 2027 최종" 지연. ek 2241/4514/7237, ct 4433/8978/14421
- SP 800-227 최종 2025-09-18. §4.6 PQ/T 하이브리드: SP 800-56C KDF 결합기 또는 SP 800-133 키결합, 하나라도 승인 원천이면 승인. X-Wing 예시. https://csrc.nist.gov/pubs/sp/800/227/final
- IR 8547 최종 2026-10-27. 모든 양자취약 공개키(112/128 구분 없이) deprecated after 2030 / disallowed after 2035. 고가치·고영향: 키설정 2030-12-31, 서명 2031-12-31. 112bit 대칭 2030 disallow. https://csrc.nist.gov/pubs/ir/8547/final
- SP 800-131A Rev.3: 여전히 IPD(2024-10-21)
- 추가 서명 3라운드(2026-05-14, IR 8610): FAEST, HAWK, MAYO, MQOM, QR-UOV, SDitH, SNOVA, SQIsign, UOV → **HAWK 2026-07-29 철회** → 8개
- **HAWK 사례 실재**: Anthropic 2026-07-28 "Discovering cryptographic weaknesses with Claude" — Claude Mythos Preview가 HAWK 격자 비자명 자기동형 발견, 실효 키 강도 약 절반(HAWK-512 2^150→2^108, 1024 2^288→2^182, HAWK-256은 서버 1대 몇 시간 키 복구), ~60시간·~$100k. ePrint 2026/1593. Falcon 무관. https://www.anthropic.com/research/discovering-cryptographic-weaknesses
- FIPS 204 Table 1 기대 반복 4.25/5.1/3.85 확인
- FIPS 203 §8: "NIST recommends using ML-KEM-768 as the default parameter set"
## IETF
- RFC 10024 (2026-08) PQ/T Hybrid KA for TLS 1.3: X25519MLKEM768 0x11EC(4588) Rec=Y, client 1216/server 1120 B; SecP256r1MLKEM768 0x11EB; SecP384r1MLKEM1024 0x11ED. Kyber768Draft00(25497) 폐기
- 순수 ML-KEM TLS draft-ietf-tls-mlkem-11 RFC Editor 대기(0x0200-0202, Rec=N)
- RFC 9955 (2026-07) Hybrid Signature Spectrums
- LAMPS: RFC 9881 ML-DSA X.509(2025-10), RFC 9909 SLH-DSA X.509(2025-12), RFC 9935 ML-KEM X.509(2026-03), **RFC 10073 Composite ML-DSA(2026-11)**, composite KEM draft-24 RFC Editor 대기
- X-Wing draft-11, hybrid-kems draft-12 (RFC 아님)
- SSH RFC 10042 (2026-08) mlkem768x25519-sha256 등. OpenSSH 10.0(2025-04-09) 기본, 10.1 WarnWeakCrypto 경고, 10.6(2026-10-06) sshd 경고 로그 기본, 최신 10.6p2
- IKEv2 ML-KEM draft-09 RFC Editor 대기 (RFC 9370과 결합)
## 배포
- Chrome 124 X25519Kyber768 기본 → **131에서 X25519MLKEM768(0x11EC)**
- Firefox 데스크톱 132+, Android 145+ 기본; Safari/iOS 26+ 시스템 기본
- Windows 11: KB5089573 등으로 하이브리드 ML-KEM 추가됐으나 **기본 꺼짐**
- Cloudflare: 2026-04 "사람 트래픽 65% 이상", 2026-06 "브라우저 트래픽 2/3 이상"
- 실습 페이지: https://pq.cloudflareresearch.com/ , **https://www.cloudflare.com/cdn-cgi/trace** (kex=X25519MLKEM768 텍스트 표시)
