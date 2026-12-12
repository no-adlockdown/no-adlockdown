# 중앙 정책 서버 (`policy-server`) 설계

- 상위 문서: [architecture.md](../architecture.md)
- 관련: [policy-model-and-protocol.md](policy-model-and-protocol.md) (모델·프로토콜·서명), [roadmap-and-lab.md](roadmap-and-lab.md)

## 1. 배포 형태

| 항목 | 1차 결정 | 비고 |
|---|---|---|
| OS | Linux (랩: Ubuntu Server 24.04, `policy-srv`) | 배포판 비의존. glibc 정적 의존 최소화 |
| 형태 | **단일 Rust 바이너리** `policy-server` + systemd 유닛 | 모듈은 크레이트로 나누되 프로세스는 하나 (운영 단순화) |
| DB | **PostgreSQL 16** (같은 VM) | 이벤트 테이블은 월 단위 파티션 |
| 실행 계정 | 전용 비특권 사용자 `nal`, systemd 샌드박스(`ProtectSystem=strict`, `NoNewPrivileges`, `PrivateTmp`, `CapabilityBoundingSet=` 비움, 포트는 1024 이상) | |
| 리스너 | 8443 에이전트 gRPC(mTLS), 9443 관리 REST(TLS), 9100 메트릭(로컬 전용) | 포트 분리로 방화벽 정책 단순화 |
| 규모 목표 (1차) | 에이전트 5,000대, 이벤트 초당 500건 지속 | 수평 확장(다중 인스턴스 + 공유 DB)은 M3 이후 |
| 컨테이너 | 선택 (Dockerfile 제공은 M3) | 랩은 systemd 직접 |

## 2. 모듈 구조

```mermaid
flowchart LR
    subgraph PS["policy-server 프로세스"]
        GW["agent_gateway (tonic)"]
        ADM["admin_api (axum + utoipa)"]
        AUTH["authn/authz (LDAPS 바인드, 세션 토큰, RBAC)"]
        DIR["directory_sync (ldap3)"]
        POL["policy_store (리비전, 린트)"]
        CMP["compiler (policy-compiler 크레이트)"]
        SGN["signer (common-crypto, 키 저장소)"]
        DST["distribution (번들 캐시, Watch 팬아웃)"]
        APR["approvals"]
        ING["ingest (이벤트 정규화, 중복 제거, 해시 체인 확인)"]
        DSC["discovery (인벤토리 집계, 규칙 제안)"]
        CA["agent_ca (rcgen, 등록·갱신)"]
        FWD["forwarder (syslog/CEF, M2)"]
        JOB["scheduler (동기화, 집계, 보존 정리, 만료 처리)"]
    end
    DB[("PostgreSQL")]
    ADM --> AUTH
    ADM --> POL --> CMP --> SGN --> DST --> GW
    ADM --> APR --> SGN
    GW --> ING --> DSC
    GW --> CA
    GW --> APR
    DIR --> DB
    POL --> DB
    ING --> DB
    DSC --> DB
    APR --> DB
    ING --> FWD
    JOB --> DIR
    JOB --> DSC
```

## 3. DB 스키마 개요

| 테이블 | 핵심 컬럼 | 비고 |
|---|---|---|
| `directory_objects` | object_guid(PK), object_sid, kind(user/group/computer/ou), dn, sam, upn, display_name, usn_changed, deleted, synced_at | AD 사본 |
| `directory_memberships` | group_guid, member_guid | 직접 구성원. 중첩 확장은 질의 시 재귀 CTE |
| `policies`, `policy_revisions`, `rules` | revision은 불변(게시 후 UPDATE 금지 트리거) | |
| `elevation_templates` | | 버전 관리 |
| `host_groups`, `host_group_members` | 기준(OU/AD 그룹/명시), 오프라인 매개변수, 단계 | 동적 구성은 동기화 후 재계산 |
| `hosts` | host_id, computer_guid, computer_sid, hostname, caps(jsonb), state, cert_fingerprint, last_seen, expected/actual 상태(jsonb) | |
| `bundles` | host_group_id, version, revision_set, envelope(bytea), sha256, created_at | 원본 봉투 보관 |
| `approvals`, `grants` | 상태 머신, 결정자, 사유, 범위, 만료 | |
| `events` | host_id, seq, ts, kind, user_sid, payload(jsonb), chain_hash | **월 파티션**, 보존 기간 설정(기본 180일) |
| `inventory` | 파일 키(authenticode_sha256), 서명자, 제품, 버전, 원래 파일명, 처음·마지막 관측, 횟수, 상승 실행 여부 | 디스커버리 집계 |
| `inventory_observations` | 파일 키, host_id, user_sid, 결과(허용/감사/차단), 횟수 | |
| `audit_log` | 관리 작업 전부, `prev_hash`로 해시 체인 | 추가 전용(UPDATE·DELETE 권한 회수) |
| `signing_keys` | key_id, 용도, key_cert, 상태, 암호화된 비밀키 참조 | 비밀키 자체는 DB 밖 |
| `enrollment_tokens` | 해시만 저장, 범위, 만료, 남은 횟수 | |

마이그레이션은 `sqlx migrate`로 관리한다.

## 4. AD(LDAPS) 동기화

| 항목 | 설계 |
|---|---|
| 연결 | LDAPS 636, `ldap3` + `rustls`. DC 인증서는 AD CS 루트(또는 랩 CA) 지문을 설정에 고정. 평문 LDAP·StartTLS 미사용 |
| 인증 | 전용 읽기 전용 계정(예: `svc-nal-sync`)의 단순 바인드. 비밀번호는 systemd 자격 증명으로 주입. M3: Kerberos(GSSAPI) 또는 gMSA 대체 검토 |
| 범위 | 설정한 기준 DN 아래의 사용자, 그룹, 컴퓨터, OU. 속성: `objectGUID`, `objectSid`, `distinguishedName`, `sAMAccountName`, `userPrincipalName`, `displayName`, `member`, `memberOf`, `userAccountControl`, `uSNChanged`, `whenChanged` |
| 증분 | DC별 `highestCommittedUSN`을 기억하고 `(uSNChanged>=N)`으로 변경분만 가져온다(15분). 페이지 컨트롤(`1.2.840.113556.1.4.319`) 사용. DC가 바뀌면(invocationId 변경) 전체 동기화 |
| 삭제 | 매일 전체 GUID 목록과 대조(또는 Show Deleted 컨트롤)로 삭제 표시 |
| 중첩 그룹 | DB에서 재귀 확장(관리 UI 표시, OU→SID 확장용). **엔드포인트 판정에는 확장이 필요 없다**: 사용자 토큰에 중첩 그룹 SID가 이미 들어 있기 때문(AppLocker·브로커는 그룹 SID를 직접 매칭) |
| OU 대상 지정 | 사용자 OU → 서버가 SID 목록으로 풀어서 규칙에 넣음(상한 초과 시 린트 L-6 경고). 컴퓨터 OU → 호스트 그룹 구성에 사용 |
| 쓰기 | **하지 않음.** AD를 바꾸지 않는다 |

> [!NOTE]
> 랩의 `ad-dc`(Windows Server 2019)는 기본 상태에서 LDAPS 인증서가 없다. LDAPS를 쓰려면 AD CS 엔터프라이즈 CA를 설치하거나 DC 인증서를 수동 발급해야 한다. 이 CA는 랩의 코드 서명 테스트 인증서 발급에도 쓸 수 있다([roadmap-and-lab.md §1](roadmap-and-lab.md#1-랩-구성-infraproxmox와의-대응)).

## 5. 정책 버전 관리, 컴파일, 서명, 배포

```mermaid
stateDiagram-v2
    [*] --> Draft: 작성 (PolicyAuthor)
    Draft --> Draft: 편집, 린트
    Draft --> Review: 검토 요청 (린트 통과 필수)
    Review --> Draft: 반려
    Review --> Published: 게시 (Publisher, 작성자와 다른 사람 옵션)
    Published --> Superseded: 새 리비전 게시
    Published --> [*]
```

1. **게시** 시 해당 리비전이 할당된 모든 호스트 그룹의 번들을 다시 컴파일한다(결정적 컴파일).
2. **단계적 롤아웃**: 호스트 그룹에 `ring`(0 = 카나리, 1, 2…)을 두고, 게시한 번들을 링 순서로 배포한다. 다음 링으로 넘어가기 전에 이전 링의 적용 성공률과 차단 이벤트 급증 여부를 확인한다(1차는 수동 승격, M3 자동).
3. **서명**: 번들 서명 키로 봉투를 만들고 `bundles`에 원본을 저장한다.
4. **배포**: `distribution`이 연결된 에이전트의 `Watch` 스트림에 `BundleAvailable(version)`을 보낸다. 에이전트가 `GetBundle`로 가져간다.
5. **되돌리기**: 과거 리비전을 복사한 **새 리비전**을 게시한다(번들 버전은 계속 증가하므로 롤백 방지 규칙과 충돌하지 않는다).
6. **상태 대조**: 하트비트의 실제 상태(번들 버전, WDAC 활성 정책 해시, AppLocker 해시, 로컬 관리자 구성원)를 기대 상태와 비교해 불일치 호스트 목록과 경보를 만든다.

## 6. 관리 API와 RBAC

| 역할 | 권한 |
|---|---|
| `SuperAdmin` | 전부, 키 인증서 업로드, 역할 매핑 |
| `PolicyAuthor` | 정책·규칙·템플릿 초안 작성, 린트, 검토 요청 |
| `Publisher` | 리비전 게시, 링 승격 |
| `Approver` | 상승 승인·거부, 시간 제한 관리자 재부여 |
| `Helpdesk` | 호스트·사용자 조회, 오프라인 일회성 코드 발급(M3), 반출 티켓 발급 |
| `Auditor` | 읽기 전용(이벤트, 감사 로그, 인벤토리) |

- **인증**: 관리자는 AD 자격 증명으로 로그인한다. 서버가 LDAPS로 사용자 DN 바인드를 시도해 검증하고(비밀번호는 저장하지 않음), AD 그룹(예: `NAL-Admins`, `NAL-Approvers`)을 역할에 매핑한다. 세션 토큰은 15분 수명의 EdDSA 서명 토큰 + 갱신 토큰.
- **감사**: 모든 변경 요청은 `audit_log`에 행위자, 원격 주소, 요청 요약, 결과와 함께 해시 체인으로 남는다.
- **API 문서**: `utoipa`로 OpenAPI를 생성한다. 1차 UI는 `nal-admin` CLI이고, 웹 콘솔은 M3에 이 API 위에 만든다(Q7).

## 7. 승인 워크플로

```mermaid
stateDiagram-v2
    [*] --> Pending: 에이전트 RequestApproval
    Pending --> AutoApproved: 자동 승인 규칙 일치
    Pending --> Approved: Approver 승인
    Pending --> Denied: Approver 거부
    Pending --> Expired: 대기 시간 초과 (기본 24시간)
    AutoApproved --> Granted
    Approved --> Granted: 서명된 Grant 발급
    Granted --> Used: 브로커 사용 보고
    Granted --> Revoked: 관리자 회수
    Granted --> Lapsed: 만료
    Approved --> RulePromoted: 범위 Permanent → 다음 리비전 규칙
```

- **Grant**는 `{grant_id, host_id, user_sid, authenticode_sha256, template, not_before, expires_at, max_uses, request_id}`를 승인 서명 키로 서명한 봉투다. 특정 기기·사용자·파일·템플릿에 묶인다.
- **범위**: `Once`(1회), `Duration`(예: 8시간 안에 여러 번), `Permanent`(승인자가 규칙으로 승격, 다음 리비전에 들어가고 게시 절차를 거침).
- **자동 승인 규칙**(선택): 예) 특정 그룹 사용자의 특정 게시자 설치 프로그램은 사유만 받고 자동 승인. 자동 승인도 Grant와 감사 기록을 남긴다.
- **회수**: `Command(RevokeGrant)`를 보내면 브로커가 해당 Grant로 만든 잡을 종료한다.
- **연동 훅**: 상태 변경 시 웹훅(서명된 JSON)을 보낸다. HR·결재 연동은 이 훅과 승인 API로 외부에서 구현한다(1차 범위 밖).

## 8. 이벤트 수집과 디스커버리 집계

| 단계 | 처리 |
|---|---|
| 수신 | `ReportEvents` 스트림 → 시퀀스 중복 제거, 해시 체인 검증(단절 시 `ChainBreak` 보안 이벤트) |
| 정규화 | 공통 스키마(`kind`, `ts`, `host_id`, `user_sid`, `file`, `result`, `rule_id`, `raw`) |
| 저장 | `events` 월 파티션, 보존 기간이 지난 파티션은 통째로 삭제 |
| 집계 | 1분 주기 배치로 `inventory`·`inventory_observations` 갱신. 4688 상승 실행은 "관리자 권한 필요 앱" 표시 |
| 제안 | 인벤토리 항목별 규칙 후보: 서명된 파일은 게시자+제품+원래 파일명+최소 버전, 서명 없는 파일은 해시. 관측된 사용자들의 공통 그룹을 대상 후보로 제시 |
| 경보 | 변조 이벤트(7045, 1102, 4719, 하트비트 누락, 상태 불일치, 부모 PID 위조, 브로커 보안 경보) → 경보 테이블 + 웹훅 |
| 전달 | syslog(RFC 5424, TLS) 또는 CEF로 SIEM 전달 (M2) |

## 9. 키와 인증서 관리

| 자산 | 보관 | 교체 |
|---|---|---|
| 루트 Ed25519 키 | 서버 밖 오프라인 매체(M3 HSM) | 수년. 교체는 `ROOT_ROLLOVER` 봉투 |
| 번들·승인 서명 키 | 서버 디스크, 암호화(systemd-creds 또는 암호 기반) | 30~90일. 새 KeyCert를 오프라인에서 서명해 업로드 → 서버가 겹치는 기간 동안 두 키 유지 |
| 에이전트 CA 키 | 서버 디스크, 암호화 | 연 단위. 중간 CA 구조로 교체 |
| 서버 TLS 인증서 | NAL 사설 CA 발급 | 90일 |
| LDAPS 바인드 비밀번호 | systemd 자격 증명 | 정책에 따름 |

서버가 탈취되면 공격자는 온라인 서명 키로 번들을 위조할 수 있다. 피해 범위를 줄이기 위해 (1) 키 인증서 유효기간을 짧게 두고, (2) 루트가 서명한 폐기 목록을 즉시 배포할 수 있게 하며, (3) 번들 게시를 감사 로그와 대조하는 외부 감시(M3)를 검토한다.

## 10. 운영

| 항목 | 설계 |
|---|---|
| 구성 | TOML 파일 + 환경 변수(`figment`), 비밀은 systemd 자격 증명 |
| 관측성 | `tracing` 구조화 로그(JSON), Prometheus 메트릭(연결 에이전트 수, 번들 배포 지연, 이벤트 처리량, 동기화 지연, 승인 대기 수) |
| 백업 | `pg_dump` 일일 + WAL 아카이브(선택), 키 파일은 별도 백업 절차 |
| 가용성 | 1차 단일 인스턴스. 서버가 멈춰도 엔드포인트 차단은 계속되고(fail-closed), 상승은 유예 기간 동안 캐시로 동작 |
| 시간 | AD DC와 NTP 동기화(서버 시각은 TimeToken의 기준) |
