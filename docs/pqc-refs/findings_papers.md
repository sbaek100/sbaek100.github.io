# [R] Truong·Nguyen·Nguyen·Lee, IEEE Access 14 (2026) 14069-14097, DOI 10.1109/ACCESS.2026.3654142, CC BY 4.0 (그림 재작도 가능)
- ML-KEM 크기 FIPS 일치(ek 800/1184/1568, dk 1632/2400/3168, ct 768/1088/1568); K-PKE + FO + implicit rejection; 장난감(k=2,n=4,q=17) — 인쇄값 u,v 재현 안 됨 → 직접 계산값 사용
- ML-DSA: pk 1312/1952/2592, sk 2560/4032/4896, sig 2420/3309/4627, cat 2/3/5; Power2Round, HighBits w1, hint h, hedged/deterministic rnd, ctx
- FN-DSA: 레벨 I·V, pk 897/1793, sig 666/1280, 부동소수점은 서명 ffSampling; 논문 sk 7553/13953 오류(명세 1281/2305); 장난감 예제 검산 OK
- SLH-DSA 12세트, 크기 FIPS 일치, 서명 길이 공식 (1+k(1+a)+h+d·len)·n
- HQC: pk 2241/4514/7237, ct 4433/8978/14421, QCSD, LWE 유사 구조, FO(HHK), 명세 2025-08-22판
- 성능(OQS AVX2) ML-KEM-512 keygen ~2.5e4 cycles, SPHINCS+-128s sign ~4e8; GPU·pqm4·실칩; 부채널(Barrett·NTT CPA·Keccak fault·HQC RM/RS)과 대책
- 논문 오류: Falcon sk, 3라운드 2022-09(실제 07), 후보 82(접수)/69(1R)
# [F] Hasan 외, IEEE Access 12 (2024) 23427-23450, DOI 10.1109/ACCESS.2024.3360412, CC BY-NC-ND (그림 개작 불가)
- 6단계: Crypto Inventory→Data Inventory→Classification→Evaluation(의존성)→Remediation→Review/Maintain
- 기존 프레임워크(ETSI, CARAF, IBM Z, US, NNCSA) 의존성 분석 없음
- 의존성 그래프 규칙(A→B=A가 B에 의존), 고보안 노드에서 저보안으로 가는 경로 = 문제; NetworkX 사례 3개(SharePoint 문서, CRM DB, CSV 4+JSON)
- Gheorghiu-Mosca 2019 자원 추정 P-256 6.8e7 qubits/24h, RSA-3072 6.4e8/24h, AES-128 1e30/1y; ECC 먼저 교체 논거
- 낡음/오류: 433큐비트, 'HQC 양자취약', BitLocker CBC
# 현행 강의 오류(논문 기준)
- 2강: 크기표 범주 혼재, RSA 서명 '빠름' 오류, 출력 비실측
- 3강: 범주2='AES-128급' 오류, SLH-DSA 192f/256f 누락, '서명 8~30KB' 오류(최대 49856), Falcon FP는 서명, HQC 'McEliece 변형' 부정확
- 4-2강: 거부 '수 %' 오류(FIPS 204 기대 반복 4.25/5.1/3.85), 서명 (c̃,z,h)·H(μ||w1), nonce 설명
- 6강: Chrome 124=X25519Kyber768, 131=X25519MLKEM768
