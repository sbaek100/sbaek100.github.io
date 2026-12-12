---
title: "[사무자동화산업기사] 23. 백업 / 권한"
date: 2026-12-12 09:23:00 +0900
categories:
  - 3.자격증
  - 사무자동화산업기사
  - 사무자동화시스템
tags:
  - 사무자동화산업기사
  - 사무자동화시스템
  - 백업
math: false
mermaid: false
---

이 글에서는 데이터베이스를 장애에서 지키는 백업 방식과 장애 유형별 복구 방법, 그리고 누가 어떤 데이터를 다룰 수 있는지 정하는 권한 관리(GRANT·REVOKE·역할)와, 특정 사건이 일어나면 자동으로 실행되는 트리거를 정리합니다.

| 포인트 | 핵심 질문 |
|---|---|
| 1. 데이터베이스 백업 | 전체·차등·증분 백업은 무엇이 다르고, 복구할 때 무엇이 필요한가 |
| 2. 장애 유형과 복구 | 트랜잭션·시스템·미디어 장애는 각각 어떻게 복구하는가 |
| 3. 권한 관리 | GRANT·REVOKE와 WITH GRANT OPTION·CASCADE는 어떻게 동작하는가 |
| 4. 역할(Role) | 권한을 묶어서 주면 무엇이 편해지는가 |
| 5. 트리거(Trigger) | 트리거는 무엇이고 장단점은 무엇인가 |

> <b style="color:#e03131">붉은 글씨</b>는 2026년 1·2회 필기 기출에 나온 키워드입니다. 시험 직전에는 붉은 글씨부터 외웁니다.
{: .prompt-danger }


# 1. 데이터베이스 백업

<b style="color:#e03131">백업(Backup)</b> 은 장애나 실수로 데이터를 잃을 때에 대비하여 데이터베이스를 <b style="color:#e03131">다른 저장 매체에 복사해 두는 것</b>입니다. 22번의 로그·회복 기법은 "최근 작업"을 되살리고, 백업은 디스크가 통째로 망가졌을 때 "출발점"을 되살립니다. 둘은 함께 씁니다.

## 1.1 전체·차등·증분 백업

| 구분 | 전체 백업(Full) | 차등 백업(Differential) | 증분 백업(Incremental) |
|---|---|---|---|
| 백업 대상 | 데이터 **전부** | **마지막 전체 백업 이후** 바뀐 것 전부 | **마지막 백업(종류 무관) 이후** 바뀐 것만 |
| 한 번 백업하는 양·시간 | 가장 큼 | 날이 갈수록 커짐 | 가장 작음 |
| 복구할 때 필요한 것 | 전체 백업 **1개** | 전체 백업 + **마지막 차등 백업 1개** | 전체 백업 + **그 뒤의 증분 백업 전부(순서대로)** |
| 복구 속도 | 가장 빠름 | 중간 | 가장 느림 |

**예제 1** — 일요일 밤에 전체 백업(100GB)을 하고, 월요일부터 매일 밤 백업합니다. 매일 새로 바뀌는 데이터는 10GB씩입니다.

| 요일 | 차등 백업의 양 | 증분 백업의 양 |
|---|---|---|
| 일 | 전체 100GB | 전체 100GB |
| 월 | 10GB(월) | 10GB(월) |
| 화 | 20GB(월+화) | 10GB(화) |
| 수 | 30GB(월+화+수) | 10GB(수) |

목요일 오후에 디스크가 고장 났다면(수요일 밤 백업까지 완료):

| 방식 | 복구에 필요한 백업 | 개수 |
|---|---|---|
| 차등 백업 | 일요일 전체 + **수요일 차등** | 2개 |
| 증분 백업 | 일요일 전체 + 월 + 화 + 수 증분 | 4개 |

**예제 2** — 월요일에 전체 백업(50GB), 화~금요일에 매일 5GB씩 바뀝니다. 토요일 아침(금요일 밤 백업 완료 후)에 장애가 났습니다.

| 방식 | 금요일 밤에 백업한 양 | 복구에 필요한 백업 |
|---|---|---|
| 차등 백업 | 화~금 변경분 20GB | 월요일 전체 + 금요일 차등 (2개) |
| 증분 백업 | 금요일 변경분 5GB | 월요일 전체 + 화·수·목·금 증분 (5개) |

> **차등은 "전체 이후 누적"**, **증분은 "직전 백업 이후만"** 입니다. 백업은 증분이 빠르고, 복구는 차등이 빠릅니다.
{: .prompt-tip }

## 1.2 백업 정책

백업은 "한 번 해 두는 것"이 아니라 규칙을 정해 꾸준히 해야 합니다.

| 항목 | 정할 내용 | 예 |
|---|---|---|
| **백업 주기·방식** | 언제 어떤 방식으로 할지 | 일요일 전체 + 평일 증분 |
| **보관 기간** | 백업본을 얼마나 오래 둘지 | 일일 백업 4주, 월말 백업 1년 |
| **보관 장소** | 원본과 **다른 장소**에 보관 | 다른 건물·클라우드(화재·지진 대비) |
| **온라인/오프라인** | 서비스를 멈추고 할지 | **핫 백업**(운영 중 백업), **콜드 백업**(DB를 멈추고 백업) |
| **로그 보관** | 백업 시점 이후 변경을 되살릴 로그 보관 | 아카이브 로그를 매시간 별도 저장 |
| **복구 시험** | 백업본으로 실제 복구가 되는지 주기적으로 시험 | 분기마다 시험 서버에 복구 |

**[참고] 3-2-1 규칙** — 데이터 사본을 **3개** 두고, **2가지** 서로 다른 매체에 저장하며, 그중 **1개**는 다른 장소(원격지)에 보관하라는 백업 원칙입니다.


# 2. 장애 유형과 복구

| 장애 유형 | 원인 예 | 영향 범위 | 복구 방법 |
|---|---|---|---|
| **트랜잭션 장애** | 입력 오류, 0으로 나누기, 무결성 위반, 교착 상태 | 그 트랜잭션 하나 | 로그로 그 트랜잭션을 **Undo**(Rollback) |
| **시스템 장애** | 정전, 운영체제 오류, DBMS 다운 | 주기억장치의 내용 손실(디스크는 무사) | 로그·검사점으로 commit된 것은 **Redo**, 안 된 것은 **Undo** |
| **미디어 장애** | 디스크 헤드 손상, 디스크 파손 | 디스크의 데이터 손실 | **백업본을 복원**한 뒤 보관한 로그로 **Redo** |
| **사용자 실수** | 중요한 테이블을 실수로 DROP | 해당 데이터 | 백업본에서 해당 시점까지 복원 |

**예제 — 미디어 장애의 복구 순서.** 매일 0시에 전체 백업을 하고 로그는 다른 디스크에 따로 보관합니다. 오후 3시에 데이터 디스크가 고장 났습니다.

| 순서 | 작업 | 결과 |
|---|---|---|
| 1 | 새 디스크에 **0시 전체 백업을 복원** | 0시 상태로 돌아감 |
| 2 | 보관한 로그에서 0시~오후 3시 사이 **commit된 트랜잭션을 Redo** | 오후 3시 직전의 완료된 작업까지 되살아남 |
| 3 | 오후 3시에 진행 중이던(commit 전) 트랜잭션은 **Undo** | 일관된 상태로 서비스 재개 |

> 로그를 데이터와 **같은 디스크**에 두면 미디어 장애 때 로그까지 잃습니다. 로그는 반드시 **다른 디스크**에 보관합니다.
{: .prompt-info }


# 3. 권한 관리

데이터베이스 관리자(DBA)는 **DCL의 GRANT와 REVOKE**로 사용자마다 어떤 객체(테이블·뷰)에 어떤 작업을 할 수 있는지 정합니다.

## 3.1 GRANT와 REVOKE

**GRANT** 는 데이터베이스 사용자에게 **사용 권한을 부여**하고, **REVOKE** 는 사용자로부터 **사용 권한을 취소**합니다.

```sql
GRANT  privilege_list ON object TO   user_list [WITH GRANT OPTION];
REVOKE [GRANT OPTION FOR] privilege_list ON object FROM user_list [CASCADE];
```

| 부여·취소할 수 있는 권한 | 뜻 |
|---|---|
| **SELECT** | 검색 |
| **INSERT** | 삽입 |
| **UPDATE** | 변경(열을 지정할 수도 있음: `UPDATE(score)`) |
| **DELETE** | 삭제 |
| ALL (PRIVILEGES) | 위 권한 전부 |

| 받는 사람 | 뜻 |
|---|---|
| 사용자 이름 | 지정한 사용자 |
| **PUBLIC** | **모든 사용자** |

**예제 1 — 부여와 취소.**

```sql
GRANT SELECT, INSERT ON department TO X1;
GRANT SELECT ON department TO PUBLIC;
REVOKE INSERT ON department FROM X1;
```

| 실행 후 | X1의 department 권한 | 다른 사용자의 department 권한 |
|---|---|---|
| 첫째 문장 | SELECT, INSERT | 없음 |
| 둘째 문장 | SELECT, INSERT | SELECT |
| 셋째 문장 | SELECT | SELECT |

**예제 2 — 열 단위 권한.** 조교 ta1에게 성적 테이블을 보고 점수 열만 고칠 수 있게 합니다.

```sql
GRANT SELECT, UPDATE(score) ON ENROLL TO ta1;
```

| ta1이 실행한 문장 | 결과 |
|---|---|
| `SELECT * FROM ENROLL;` | 성공 |
| `UPDATE ENROLL SET score = 90 WHERE sno = 101;` | 성공 |
| `UPDATE ENROLL SET cno = 'C99' WHERE sno = 101;` | **거부**(cno 변경 권한 없음) |
| `DELETE FROM ENROLL WHERE sno = 101;` | **거부**(DELETE 권한 없음) |

> 전치사를 꼭 구별합니다. **GRANT ... TO**(~에게 준다), **REVOKE ... FROM**(~로부터 빼앗는다). "사용자 X1에게 부여한 department 테이블의 검색 권한을 회수하라"의 답은 `REVOKE SELECT ON department FROM X1;` 입니다. `remove`, `delete` 같은 키워드나 `TO` 는 오답입니다.
{: .prompt-tip }

## 3.2 WITH GRANT OPTION과 CASCADE

| 옵션 | 쓰는 곳 | 뜻 |
|---|---|---|
| **WITH GRANT OPTION** | GRANT | 권한을 받은 사용자가 그 권한을 **다른 사용자에게 다시 부여할 수 있는 권한**까지 줌 |
| **GRANT OPTION FOR** | REVOKE | 권한 자체가 아니라 **다른 사용자에게 권한을 부여할 수 있는 권한만** 취소 |
| **CASCADE** | REVOKE | 권한을 취소당한 사용자가 **다른 사용자에게 부여했던 권한도 연쇄적으로 취소** |
| **RESTRICT** | REVOKE | 다른 사용자에게 넘겨준 권한이 있으면 **취소를 거부** |

**예제 — 권한의 연쇄.** DBA가 다음과 같이 권한을 넘겼습니다.

```sql
-- by DBA
GRANT SELECT ON STUDENT TO U1 WITH GRANT OPTION;
-- by U1
GRANT SELECT ON STUDENT TO U2 WITH GRANT OPTION;
-- by U2
GRANT SELECT ON STUDENT TO U3;
```

```text
DBA --(SELECT, grant option)--> U1 --(SELECT, grant option)--> U2 --(SELECT)--> U3
```

이 상태에서 DBA가 실행하는 REVOKE 문에 따라 결과가 달라집니다.

| DBA가 실행한 문장 | U1 | U2 | U3 |
|---|---|---|---|
| (처음) | SELECT + 부여 권한 | SELECT + 부여 권한 | SELECT |
| `REVOKE SELECT ON STUDENT FROM U1 CASCADE;` | 없음 | **없음** | **없음** |
| `REVOKE GRANT OPTION FOR SELECT ON STUDENT FROM U1 CASCADE;` | **SELECT는 남음**(부여 권한만 잃음) | 없음 | 없음 |
| `REVOKE SELECT ON STUDENT FROM U1 RESTRICT;` | **취소 거부**(U1이 U2에게 넘겨준 권한이 있음) | 그대로 | 그대로 |

> WITH GRANT OPTION은 **"남에게 다시 줄 수 있는 권한"**, GRANT OPTION FOR는 **"그 다시 줄 수 있는 권한만 빼앗기"**, CASCADE는 **"넘겨준 것까지 줄줄이 회수"** 입니다.
{: .prompt-tip }


# 4. 역할(Role)

**역할(Role)** 은 여러 권한을 **하나의 이름으로 묶은 것**입니다. 사용자마다 권한을 하나하나 주는 대신, 역할에 권한을 모아 두고 사용자에게는 역할만 부여합니다. 24번에서 다룰 **역할 기반 접근 통제(RBAC)** 를 SQL로 구현하는 방법입니다.

```sql
CREATE ROLE clerk;
GRANT SELECT, INSERT, UPDATE ON ORDERS TO clerk;
GRANT SELECT ON PRODUCT TO clerk;

GRANT clerk TO kim;
GRANT clerk TO lee;
REVOKE clerk FROM lee;
DROP ROLE clerk;
```

| 단계 | 결과 |
|---|---|
| CREATE ROLE, GRANT ... TO clerk | clerk 역할에 ORDERS의 SELECT·INSERT·UPDATE와 PRODUCT의 SELECT가 묶임 |
| GRANT clerk TO kim, lee | kim과 lee가 위 권한 4개를 한꺼번에 받음 |
| REVOKE clerk FROM lee | lee만 권한 4개를 한꺼번에 잃음 |
| 나중에 clerk에 DELETE 권한을 추가하면 | clerk 역할을 가진 **모든 사용자에게 자동으로 적용** |

**예제 — 관리 작업량 비교.** 사원 30명에게 같은 권한 4개를 주려면:

| 방식 | 필요한 GRANT 수 |
|---|---|
| 사용자마다 개별 부여 | 30명 × 4개 = **120번** |
| 역할 사용 | 역할에 권한 4번 + 사용자에게 역할 30번 = **34번** |

**[참고] 기본 제공 역할** — DBMS는 자주 쓰는 역할을 미리 만들어 두기도 합니다. 예를 들어 Oracle에는 접속만 가능한 CONNECT, 객체를 만들 수 있는 RESOURCE, 모든 관리 권한을 가진 DBA 역할이 있습니다.


# 5. 트리거(Trigger)

**트리거(Trigger)** 는 "방아쇠"라는 뜻으로 **연쇄 반응**을 가리킵니다. 테이블에 **삽입·갱신·삭제 같은 이벤트가 발생할 때마다**, 미리 정해 둔 관련 작업이 **자동으로 수행되도록 하는 절차형 SQL**입니다. 사용자가 따로 호출하지 않아도 DBMS가 알아서 실행합니다.

| 장점 | 단점 |
|---|---|
| **데이터 무결성 강화**(참조 무결성 등) | **유지보수가 어려움**(어디서 무엇이 자동 실행되는지 파악하기 힘듦) |
| **업무 규칙(비즈니스 규칙) 설정** | **예상하지 못한 오류**가 생길 수 있음(트리거가 또 다른 트리거를 부르는 등) |
| **감사(Audit) 기능 확장**(누가 무엇을 바꿨는지 자동 기록) | |

**예제 1 — 주문하면 재고 자동 감소.** 주문(ORDERS)에 행이 삽입되면 상품(PRODUCT)의 재고를 자동으로 줄입니다. 문법은 DBMS마다 조금씩 다르며, 아래는 일반적인 형태입니다.

```sql
CREATE TRIGGER trg_stock
AFTER INSERT ON ORDERS
FOR EACH ROW
    UPDATE PRODUCT
    SET stock = stock - NEW.qty
    WHERE pid = NEW.pid;
```

`NEW` 는 방금 삽입된 행을 가리킵니다. `INSERT INTO ORDERS (oid, pid, qty) VALUES (1, 'P1', 3);` 을 실행하면:

| PRODUCT | 실행 전 stock | 실행 후 stock |
|---|---|---|
| P1 | 20 | **17**(트리거가 자동으로 3 감소) |
| P2 | 15 | 15 |

**예제 2 — 삭제 기록 남기기(감사).** 학생 행이 삭제될 때마다 누가 언제 지웠는지 로그 테이블에 자동으로 남깁니다.

```sql
CREATE TRIGGER trg_audit
AFTER DELETE ON STUDENT
FOR EACH ROW
    INSERT INTO DEL_LOG (sno, deleted_at)
    VALUES (OLD.sno, CURRENT_TIMESTAMP);
```

`OLD` 는 삭제되기 전의 행입니다. `DELETE FROM STUDENT WHERE sno = 104;` 를 실행하면 DEL_LOG에 (104, 삭제 시각) 행이 자동으로 추가됩니다.

> "데이터베이스에서 **삽입·갱신·삭제 등의 이벤트가 발생할 때마다 관련 작업이 자동으로 수행**되는 절차형 SQL"은 **트리거**입니다.
{: .prompt-tip }


# 6. 확인 문제

> **1.** 데이터베이스 테이블에 삽입·갱신·삭제 등의 이벤트가 발생할 때마다 관련 작업이 자동으로 수행되도록 정의한 절차형 SQL은? (단답형)
{: .prompt-tip }

**정답:** **트리거(Trigger)** 이벤트가 방아쇠가 되어 미리 정한 작업이 연쇄적으로 자동 실행된다(5절).

> **2.** 참조 무결성을 유지하기 위해, 부모 테이블의 항목을 삭제하면 그 값을 참조하는 자식 테이블의 레코드도 자동으로 삭제되게 하는 옵션은? (단답형)
{: .prompt-tip }

**정답:** **CASCADE** 연쇄적으로 함께 삭제한다. 참조 중이면 삭제를 거부하는 옵션은 RESTRICT이다. 외래키 옵션은 20번 2.4절, REVOKE의 CASCADE는 이 글 3.2절에서 다룬다.

> **3.** 사용자 U7에게 부여했던 employee 테이블의 검색 권한을 취소하는 SQL 문은?
>    ① `delete select on employee to U7;`
>    ② `revoke select on employee from U7;`
>    ③ `remove select on employee from U7;`
>    ④ `grant select on employee from U7;`
{: .prompt-tip }

**정답:** **②** 권한 취소는 `REVOKE 권한 ON 객체 FROM 사용자;` 형식이다. delete·remove는 권한 명령이 아니고, grant는 부여 명령이다(3.1절).

> **4.** GRANT 문에서 권한을 받은 사용자가 그 권한을 다른 사용자에게 다시 부여할 수 있도록 하는 옵션은?
>    ① WITH GRANT OPTION
>    ② GRANT OPTION FOR
>    ③ CASCADE
>    ④ PUBLIC
{: .prompt-tip }

**정답:** **①** WITH GRANT OPTION이다. GRANT OPTION FOR는 REVOKE에서 그 부여 권한만 취소할 때 쓰고, PUBLIC은 모든 사용자를 뜻한다(3.2절).

> **5.** DBA → U1 → U2 → U3 순서로 SELECT 권한이 WITH GRANT OPTION을 통해 넘겨졌다. DBA가 `REVOKE SELECT ON STUDENT FROM U1 CASCADE;` 를 실행하면 SELECT 권한을 잃는 사용자는?
>    ① U1
>    ② U1, U2
>    ③ U1, U2, U3
>    ④ 아무도 잃지 않는다.
{: .prompt-tip }

**정답:** **③** CASCADE는 U1이 넘겨준 권한과, 그 권한으로 U2가 넘겨준 권한까지 연쇄적으로 취소한다(3.2절).

> **6.** REVOKE 문의 GRANT OPTION FOR에 대한 설명으로 옳은 것은?
>    ① 모든 사용자에게서 권한을 취소한다.
>    ② 사용자의 권한은 그대로 두고, 다른 사용자에게 권한을 부여할 수 있는 권한만 취소한다.
>    ③ 권한을 취소하면서 테이블도 삭제한다.
>    ④ 권한을 부여할 때 사용하는 옵션이다.
{: .prompt-tip }

**정답:** **②** GRANT OPTION FOR는 권한 자체가 아니라 "다시 부여할 수 있는 권한"만 취소한다(3.2절).

> **7.** 일요일에 전체 백업을 하고 월~수요일에 매일 증분 백업을 했다. 목요일에 디스크 장애가 났을 때 복구에 필요한 백업은?
>    ① 일요일 전체 백업만
>    ② 일요일 전체 백업 + 수요일 증분 백업
>    ③ 일요일 전체 백업 + 월·화·수요일 증분 백업
>    ④ 수요일 증분 백업만
{: .prompt-tip }

**정답:** **③** 증분 백업은 직전 백업 이후의 변경만 담으므로 전체 백업 뒤의 증분 백업을 모두 순서대로 복원해야 한다. ②는 차등 백업일 때의 답이다(1.1절).

> **8.** 백업 방식에 대한 설명으로 옳지 **않은** 것은?
>    ① 차등 백업은 마지막 전체 백업 이후 바뀐 데이터를 모두 백업한다.
>    ② 증분 백업은 마지막 백업 이후 바뀐 데이터만 백업한다.
>    ③ 차등 백업은 증분 백업보다 복구 시 필요한 백업본의 수가 적다.
>    ④ 증분 백업은 차등 백업보다 복구 속도가 빠르다.
{: .prompt-tip }

**정답:** **④** 증분 백업은 백업은 빠르지만 복구할 때 여러 백업본을 차례로 적용해야 하므로 복구는 차등 백업보다 느리다(1.1절).

> **9.** 디스크 헤드가 손상되어 데이터 디스크의 내용을 잃은 경우의 장애 유형과 복구 방법으로 옳은 것은?
>    ① 트랜잭션 장애 — 해당 트랜잭션만 Rollback
>    ② 시스템 장애 — 검사점 이후 로그만 Undo
>    ③ 미디어 장애 — 백업본을 복원한 뒤 보관한 로그로 Redo
>    ④ 미디어 장애 — 그림자 페이지 테이블로 복귀
{: .prompt-tip }

**정답:** **③** 디스크 자체가 손상된 미디어 장애는 백업본을 먼저 복원하고, 그 뒤의 commit된 작업을 로그로 Redo한다(2절).

> **10.** 사원 20명에게 똑같은 권한 5개를 주려고 한다. 역할(Role)을 하나 만들어 권한을 묶은 뒤 사원에게 역할을 부여하면 필요한 GRANT 문의 수는? (CREATE ROLE 문은 세지 않는다.)
>    ① 20
>    ② 25
>    ③ 100
>    ④ 105
{: .prompt-tip }

**정답:** **②** 역할에 권한 5번 + 사원에게 역할 20번 = 25번이다. 개별 부여라면 20 × 5 = 100번이 필요하다(4절).

> **11.** 트리거(Trigger)의 단점으로 옳은 것은?
>    ① 데이터 무결성이 약해진다.
>    ② 업무 규칙을 설정할 수 없다.
>    ③ 유지보수가 어렵고 예상하지 못한 오류가 생길 수 있다.
>    ④ 감사 기능을 사용할 수 없다.
{: .prompt-tip }

**정답:** **③** 트리거는 무결성 강화·업무 규칙 설정·감사 기능 확장이 장점이고, 유지보수의 어려움과 예상하지 못한 오류가 단점이다(5절).

> **12.** 사용자 kim에게 STUDENT 테이블의 변경 권한을 부여하는 SQL 문으로 옳은 것은?
>    ① `GRANT UPDATE ON STUDENT TO kim;`
>    ② `GRANT UPDATE ON STUDENT FROM kim;`
>    ③ `REVOKE UPDATE ON STUDENT TO kim;`
>    ④ `GRANT kim TO UPDATE ON STUDENT;`
{: .prompt-tip }

**정답:** **①** 부여는 `GRANT 권한 ON 객체 TO 사용자;` 이다. FROM은 REVOKE에서 쓴다(3.1절).
