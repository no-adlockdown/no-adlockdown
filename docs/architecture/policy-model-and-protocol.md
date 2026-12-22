# 정책 모델과 통신 프로토콜

[전체 구성](../architecture.md) · [서버와 역할](policy-server.md) · [Windows 에이전트](windows-agent.md) · [확인한 소스](rust-workspace.md#공개-소스-기준)

## 현재 v2 통신 흐름

서버가 제공하는 RPC는 [AgentGateway 정의](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/proto/agent_gateway.proto#L22)에 있고, 정책·승인서·영수증의 필드는 [v2 메시지](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/proto/m2.proto)에 있습니다. 아래는 등록된 단말이 실제로 사용하는 주요 경로입니다.

| 작업 | 호출과 결과 |
|---|---|
| 단말 상태와 적용 결과 | `Heartbeat`가 현재 정책 버전, 기능과 영수증을 전달하고 서버에서 서명한 시간 정보를 받습니다. |
| 정책 갱신 | 에이전트가 `GetBundleV2`로 새 정책 원본 또는 변경 없음 응답을 받습니다. |
| 신청과 결재 | `RequestApproval`로 접수하고 `GetDecision`으로 결정과 리비전을 확인합니다. 단기 실행 승인에는 서명된 `Grant`가 포함됩니다. |
| 실행 및 감사 이벤트 | `ReportEvents`가 단말별 이벤트 묶음을 전송하고 마지막 수신 순번과 해시를 확인합니다. |
| PC 내부 통신 | 사용자는 브로커에 요청합니다. 두 서비스는 [Internal.v2](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/proto/internal_v2.proto)로 정책 원본, 결정, 영수증을 교환합니다. |

브라우저는 별도 HTTPS 관리 API인 `/api/v2`를 사용합니다. 단말과 서버 간에는 등록 뒤 상호 TLS로 상대를 확인합니다. 정책 묶음, 실행 승인서와 복구 매니페스트는 용도별 Ed25519 서명으로 검증합니다.

## 같은 정책을 다시 받았을 때

| 단말이 수신한 정책 | 처리 |
|---|---|
| 검증을 통과한 새 버전 | 원본과 해시를 저장하고 적용을 준비합니다. |
| 같은 버전·같은 해시 | 중단됐던 적용을 이어가거나 이미 적용된 결과를 다시 확인합니다. |
| 더 낮은 버전 또는 같은 버전의 다른 해시 | 거부합니다. |

브로커는 Windows 적용 결과가 확인되기 전에는 준비 중인 정책으로 실행하지 않습니다. 단기 실행에는 현재 정책에 맞는 승인서와 유효한 시간 정보가 필요합니다. 초기 초안에서 검토한 오프라인 일회용 코드는 현재 단기 승인 경로에 포함되지 않습니다.

[정책 검증](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/crates/common-crypto/src/m2.rs#L81) · [승인서 검증](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/crates/common-crypto/src/m2.rs#L192) · [결재 동기화](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-agent/src/sync_v2.rs#L39) · [브로커 활성화](https://github.com/no-adlockdown/nal-broker/blob/e8ea78c642cd1feadf97a470c3a370edb012e39e/crates/win-broker/src/windows/ledger.rs#L153)

아래는 구현 전 제안입니다. 메시지 필드, API 경로와 역할 이름은 위 공개 소스를 기준으로 확인하세요.

<details>
<summary>초기 설계와 검토 항목 보기 · 2026년 12월 5일</summary>

- 상위 문서: [architecture.md](../architecture.md)
- 관련: [windows-compat.md §4](windows-compat.md#4-applocker와-wdac의-역할-분담과-충돌-방지) (WDAC·AppLocker 컴파일 대응표), [policy-server.md](policy-server.md), [windows-agent.md](windows-agent.md)

## 1. 핵심 도메인 모델

```mermaid
erDiagram
    POLICY ||--o{ POLICY_REVISION : "버전"
    POLICY_REVISION ||--o{ RULE : "포함"
    POLICY }o--o{ HOST_GROUP : "할당"
    RULE ||--|| FILE_MATCHER : "대상 파일"
    RULE ||--|| ACTION : "동작"
    RULE ||--o{ PRINCIPAL_SCOPE : "사용자·그룹"
    ACTION }o--o| ELEVATION_TEMPLATE : "Elevate/DropRights"
    HOST_GROUP ||--o{ HOST : "구성"
    HOST ||--o{ AGENT_CERT : "mTLS 인증서"
    HOST_GROUP ||--o{ BUNDLE : "컴파일 산출"
    BUNDLE }o--|| SIGNING_KEY : "서명"
    APPROVAL }o--|| HOST : "요청 기기"
    APPROVAL }o--o| GRANT : "결과"
    DIRECTORY_OBJECT ||--o{ PRINCIPAL_SCOPE : "SID 참조"
    EVENT }o--|| HOST : "발생"
```

### 1.1 규칙 (Rule)

```rust
// common-policy (개념 코드, 직렬화는 serde + protobuf 양쪽)
pub struct Rule {
    pub id: RuleId,                    // UUID, 컴파일 산출물에 그대로 남김 (추적성)
    pub name: String,
    pub priority: u32,                 // 같은 구체성일 때 작은 값 우선
    pub file_kind: FileKind,           // Exe | Dll | Msi | Script | Packaged
    pub matcher: FileMatcher,
    pub scope: PrincipalScope,
    pub action: Action,
    pub conditions: Conditions,        // 브로커만 집행 가능한 조건
    pub validity: Validity,            // not_before / not_after
    pub origin: RuleOrigin,            // Manual | Discovery(suggestion_id) | Approval(approval_id)
}

pub enum FileMatcher {
    Hash {
        authenticode_sha256: [u8; 32],         // WDAC·AppLocker가 쓰는 해시
        authenticode_sha1: Option<[u8; 20]>,   // WDAC 호환
        file_sha256: Option<[u8; 32]>,         // 표시·인벤토리용
        page_hashes: Option<PageHashes>,       // WDAC 페이지 해시 (선택)
    },
    Publisher {
        signer: SignerRef,                     // 발급 CA TBS 해시 + 리프 CN (WDAC 방식)
        product: Option<String>,               // ProductName
        original_filename: Option<String>,     // OriginalFilename (이름 바꾸기 내성)
        version: VersionRange,                 // min (WDAC), max (AppLocker·브로커)
    },
    Path {
        pattern: PathPattern,                  // %PROGRAMFILES%\Vendor\App\*.exe 등
        // 컴파일러와 에이전트가 "관리자만 쓸 수 있는 위치"인지 검증. 아니면 규칙 무효.
    },
    PackageFamily { pfn: String, min_version: Option<Version> },
}

pub enum PrincipalScope {
    Everyone,
    Principals { sids: Vec<Sid> },     // AD 사용자·그룹 SID (서버가 OU를 SID 목록으로 풀어서 넣음)
}

pub enum Action {
    Allow,
    Deny,
    Audit,                              // 허용 + 명시 기록 (규칙 단위 감사는 NAL이 이벤트 상관분석으로 처리)
    Elevate { template: TemplateId, flow: ElevationFlow, max_duration: Option<Duration>,
              staging: StagingMode },
    DropRights { template: TemplateId },
}

pub enum ElevationFlow { Auto, Consent, Justification, Approval }

pub struct Conditions {
    pub args: Option<ArgConstraint>,    // 없음 | 정확히 일치 | 접두 | 허용 목록
    pub motw_max_zone: Option<Zone>,    // 예: 인터넷 출처 파일은 상승 불가 (제한 조건으로만)
    pub require_online: bool,           // 오프라인 유예 중에는 비활성
    pub max_uses: Option<u32>,
}
```

| 대상 | 집행 주체 | 비고 |
|---|---|---|
| `Allow`/`Deny` + `matcher` + `scope` | WDAC, AppLocker (OS) | [windows-compat.md §4.2](windows-compat.md#42-규칙-컴파일-대응표) |
| `Elevate`/`DropRights`, `conditions` | 브로커 | OS는 이 조건을 모름 |
| `Audit` | 에이전트·서버 상관분석 | WDAC 감사는 정책 단위라서 |

### 1.2 그 밖의 엔티티

| 엔티티 | 핵심 필드 |
|---|---|
| `Policy` / `PolicyRevision` | 정책 ID, 이름, 리비전 번호(불변), 계층별 모드(`Discovery`, `Audit`, `Enforce`), 규칙 목록, 작성자, 게시자, 게시 시각. 게시된 리비전은 수정 불가, 새 리비전만 가능 |
| `HostGroup` | 구성 기준: AD OU DN, AD 컴퓨터 그룹 SID, 명시 목록. 오프라인 매개변수, 단계(1~4), 재부팅 창, 어댑터 재정의 |
| `Host` | `host_id`(UUID), AD 컴퓨터 objectGUID·SID, 호스트명, `OsCapabilities`, 인증서 지문, 상태(`Pending`, `Active`, `Quarantined`, `Retired`), 마지막 접속, 기대·실제 번들 버전 |
| `ElevationTemplate` | 그룹, 유지·삭제 특권, IL, 자식 정책, 완화 속성, 환경 정화 옵션 ([epm-broker.md §3.3](epm-broker.md#33-토큰-템플릿)) |
| `Approval` | 요청 ID, 호스트, 사용자 SID, 파일 사실(해시, 서명자, 경로, MOTW), 요청 템플릿, 사유, 상태(`Pending`, `Approved`, `Denied`, `Expired`, `Revoked`), 결정자, 결정 시각 |
| `Grant` | 승인 결과로 발급되는 서명 객체. 범위 `Once` / `Duration` / `Permanent`(→ 다음 리비전의 규칙으로 승격) |
| `DirectoryObject` | AD 동기화 사본: objectGUID, objectSid, DN, 종류, sAMAccountName, UPN, memberOf, uSNChanged |
| `Bundle` | 호스트 그룹 × 리비전 집합의 컴파일 결과. 단조 증가 버전 |

## 2. 규칙 평가 의미론

**OS 계층**은 자기 의미론을 따른다(둘 다 "명시적 거부 > 허용 > 기본 거부").

**브로커 판정** (상승·하강 요청 하나에 대해):

1. 유효기간·오프라인 상태로 규칙을 거른다.
2. 요청자 토큰의 SID(사용자 + 그룹)와 `scope`를 맞춘다.
3. 파일 사실과 `matcher`를 맞춘다.
4. 일치한 규칙 중 `Deny`가 하나라도 있으면 **거부**.
5. `Elevate`/`DropRights` 중 **가장 구체적인 규칙**을 고른다. 구체성: `Hash` > `Publisher(제품+파일명+버전)` > `Publisher(제품)` > `Publisher(서명자만)` > `Path`. 같으면 `priority`.
6. `conditions`(인자, MOTW, 사용 횟수)를 확인한다. 실패하면 다음 규칙으로 가지 않고 **거부**한다(조건 우회를 위한 규칙 쇼핑 방지).
7. 일치 규칙이 없으면 "신청 가능" 상태로 거부한다(트레이가 승인 요청 양식 제공).

**컴파일 시 검증(린트, 게시 차단 수준)**

| 검사 | 내용 |
|---|---|
| L-1 가려진 허용 | AppLocker 허용 ⊄ WDAC 허용 (I-1) |
| L-2 쓰기 가능 경로 | `Path` 규칙이 사용자 쓰기 가능 위치를 가리킴 (알려진 위치 목록 + 에이전트 보고 ACL) |
| L-3 넓은 게시자 | 서명자만 있는 `Publisher` 규칙에 `Elevate` (예: "Microsoft 서명이면 상승") |
| L-4 LOLBin 상승 | 권장 차단 목록 바이너리에 `Elevate` |
| L-5 버전 상한 | WDAC로 표현 불가(경고) |
| L-6 OU 확장 크기 | OU → SID 목록이 상한 초과 (AD 그룹 사용 권장) |
| L-7 관리자 기본 규칙 | `BUILTIN\Administrators` 전체 허용 규칙 존재 (I-3) |

## 3. 번들 컴파일

서버는 호스트 그룹마다 다음을 만든다.

| 산출물 | 형식 | 소비자 |
|---|---|---|
| `wdac.base.xml`, `wdac.supp.*.xml` | 정규화된 SiPolicy XML (규칙 ID 정렬, 고정 서식) | 에이전트 로컬 컴파일 (1차) |
| `wdac.*.cip` (M3) | `wdac-cip` 산출 바이너리 | 에이전트 직접 배포 |
| `applocker.xml` | AppLocker 정책 XML, 표식 SID 자리 `{{NAL_ELEVATED_SID}}` | 에이전트 CSP 적용 |
| `broker.rules` | `common-policy` 규칙 + 템플릿 (protobuf) | 브로커 |
| `settings` | 단계, 로컬 관리자 정책, UAC 설정, 감사 설정, 오프라인 매개변수, 수집 설정 | 에이전트 |

번들 버전은 호스트 그룹별 단조 증가 정수다. 같은 입력이면 같은 바이트가 나오도록(결정적 컴파일) 정렬과 직렬화 순서를 고정한다. 결정성은 차분 테스트와 감사에 쓴다.

## 4. 정책 서명과 검증 흐름

### 4.1 키 계층 [결정 A10]

```mermaid
flowchart TD
    R["루트 키 (Ed25519, 오프라인): nal-admin key ceremony, 오프라인 매체 또는 HSM 보관"]
    K1["번들 서명 키 (온라인, 서버): 용도 Bundle"]
    K2["승인 서명 키 (온라인, 서버): 용도 Grant, Command, TimeToken"]
    REV["키 폐기 목록 (루트 서명)"]
    A["에이전트: 루트 공개키 1~2개 고정 (설치 시)"]
    R -->|"KeyCert 서명 (유효기간 90일)"| K1
    R -->|"KeyCert 서명 (유효기간 30일)"| K2
    R --> REV
    K1 --> A
    K2 --> A
    REV --> A
```

- **루트 키**는 서버에 두지 않는다. `nal-admin key ceremony`로 생성하고 오프라인에 보관한다. 서명 키 인증서 발급과 폐기 목록 서명에만 쓴다.
- **온라인 서명 키**는 서버에 암호화된 파일로 둔다(1차: systemd-creds 또는 비밀번호 기반 암호화, M3: PKCS#11 HSM). 용도별로 키를 나눠, 승인 서명 키가 유출돼도 정책 전체를 위조할 수는 없게 한다.
- 에이전트는 루트 공개키를 **두 개까지** 고정할 수 있다(루트 교체용). 루트 교체는 기존 루트가 서명한 "새 루트 승인" 객체로 한다.

### 4.2 서명 봉투

```protobuf
// common-proto (개념)
message SignedEnvelope {
  string magic = 1;          // "NALENV1"
  PayloadType type = 2;      // BUNDLE | GRANT | COMMAND | TIME_TOKEN | KEY_REVOCATION | TRAVEL_TICKET | ROOT_ROLLOVER
  bytes payload = 3;         // protobuf 인코딩된 본문 (서명 대상 원본 바이트)
  bytes key_cert = 4;        // KeyCert{key_id, public_key, usages, not_before, not_after} + 루트 서명
  bytes signature = 5;       // Ed25519(msg)
}
// msg = "NAL/1/" || type(u16 BE) || 0x00 || payload
```

- **바이트에 서명한다.** 검증자는 `payload` 바이트를 검증한 뒤에만 역직렬화한다. 객체를 다시 직렬화해 검증하지 않는다.
- **도메인 분리**: 서명 메시지에 접두사와 유형을 넣어 Grant 서명을 Bundle로 재사용하는 공격을 막는다. 키 인증서의 `usages`도 확인한다.
- 본문에는 항상 대상(`host_id` 또는 `host_group_id`), 발급 시각, 만료가 들어간다.

### 4.3 에이전트 검증 순서

```mermaid
flowchart TD
    E["봉투 수신"] --> M{"magic·type 유효?"}
    M -->|아니오| X["거부 + 보안 이벤트"]
    M -->|예| KC{"KeyCert: 고정 루트 서명, 유효기간 내, 폐기 안 됨, 용도 일치?"}
    KC -->|아니오| X
    KC -->|예| S{"Ed25519 서명 유효?"}
    S -->|아니오| X
    S -->|예| P["payload 역직렬화"]
    P --> T{"대상 = 내 host_id / host_group?"}
    T -->|아니오| X
    T -->|예| V{"Bundle: 버전 > 저장된 최고 버전? Grant·Command: nonce 미사용?"}
    V -->|아니오| X
    V -->|예| TM{"not_before ≤ 신뢰 시각 ≤ 만료?"}
    TM -->|아니오| H["보류 (시간 문제) + 이벤트"]
    TM -->|예| OK["원본 바이트 저장 → 적용"]
```

## 5. 통신 프로토콜

### 5.1 전송 [결정 A11]

| 채널 | 프로토콜 | 인증 | 포트(예) |
|---|---|---|---|
| 에이전트 ↔ 서버 | gRPC (HTTP/2, `tonic`) over TLS 1.3 (`rustls`) | 상호 TLS. 서버 인증서는 NAL 사설 CA 발급, 에이전트는 이 CA만 신뢰(시스템 저장소 사용 안 함). 클라이언트 인증서는 등록 시 NAL 에이전트 CA가 발급 | 8443 |
| 관리자 ↔ 서버 | HTTPS REST (`axum`), OpenAPI | AD 자격 증명(LDAPS 바인드) → 짧은 수명 세션 토큰. 역할은 AD 그룹으로 매핑 | 9443 |
| 서버 → AD | LDAPS (`ldap3` + `rustls`) | 전용 읽기 전용 서비스 계정 | 636 |

### 5.2 등록과 인증서

```mermaid
sequenceDiagram
    participant I as MSI 설치 (SYSTEM)
    participant A as nal-agent
    participant S as policy-server
    participant L as AD (LDAPS)
    I->>A: 서버 주소, 사설 CA 지문, 루트 공개키, 등록 토큰
    A->>A: 키 쌍 생성 (TPM 우선), CSR 작성
    A->>S: Enroll{token, csr, hostname, 컴퓨터 objectSid/GUID, OsCapabilities} (서버 인증 TLS)
    S->>S: 토큰 검증 (수명, 범위, 사용 횟수)
    S->>L: 컴퓨터 객체 조회 (SID·GUID·DN 일치, 허용 OU)
    alt 정책상 관리자 승인 필요
        S-->>A: Pending (재시도 간격)
    end
    S-->>A: 클라이언트 인증서 (90일), host_id, 첫 번들
    A->>S: 이후 모든 호출은 mTLS
    Note over A,S: 수명의 2/3 시점에 RenewCert (기존 인증서로 인증)
```

- 인증서 주체: `CN=<host_id>`, SAN URI `urn:nal:host:<host_id>`, 확장에 컴퓨터 SID. 서버는 매 요청에서 인증서의 `host_id`로 호스트를 식별하고 요청 본문의 식별자는 대조용으로만 쓴다.
- 폐기: 서버 DB의 호스트 상태(`Quarantined`, `Retired`)로 즉시 거부(서버가 유일한 검증자이므로 CRL·OCSP 불필요).
- M3: TPM 키 증명(EK/AK 기반)으로 "이 키가 이 기기 TPM 안에 있다"를 확인하는 옵션.

### 5.3 gRPC 서비스

```protobuf
service AgentGateway {
  rpc Enroll(EnrollRequest) returns (EnrollResponse);              // 서버 인증 TLS만
  rpc RenewCert(RenewRequest) returns (RenewResponse);
  rpc GetBundle(GetBundleRequest) returns (GetBundleResponse);     // current_version → SignedEnvelope | NotModified
  rpc Watch(WatchRequest) returns (stream Notification);           // BundleAvailable, Grant, Command, ApprovalUpdate
  rpc ReportEvents(stream EventBatch) returns (EventAck);          // 시퀀스·해시 체인, 멱등
  rpc Heartbeat(HeartbeatRequest) returns (HeartbeatResponse);     // 상태 증명 ↔ 기대 상태, TimeToken, ack_hash
  rpc RequestApproval(ApprovalRequest) returns (ApprovalTicket);
  rpc UploadSample(stream SampleChunk) returns (SampleAck);        // (선택) 관리자가 요청한 파일 메타·바이너리
}
```

| 동작 | 설계 |
|---|---|
| 알림 | `Watch` 장기 스트림. 끊기면 지수 백오프 + 지터로 재연결. 스트림이 안 되는 네트워크는 5분 폴링으로 내려감 |
| 이벤트 | `EventBatch{first_seq, events, prev_hash, batch_hash}`. 서버는 `(host_id, seq)`로 중복 제거, 해시 체인 단절을 보안 이벤트로 기록 |
| 하트비트 | 5분. 요청에 에이전트 nonce, 응답에 서버가 서명한 `TimeToken{host_id, server_time, nonce}` |
| 승인 | `RequestApproval` → 티켓. 결정은 `Watch`의 서명된 `Grant`로 전달 |
| 명령 | 강제 동기화, 로컬 관리자 재부여·회수, 정책 원복·제거 등은 서명된 `Command` 봉투(대상 host_id, nonce, 만료)로만 |
| 크기·속도 제한 | 메시지 4 MiB, 호스트별 요청 속도 제한. 번들이 크면 청크 |

### 5.4 관리 API (요약)

`/api/v1/` 아래: `policies`, `policies/{id}/revisions`, `revisions/{id}/publish`(작성자 ≠ 게시자 옵션), `rules/lint`, `host-groups`, `hosts`, `hosts/{id}/commands`, `approvals`, `approvals/{id}/decision`, `discovery/inventory`, `discovery/suggestions`, `events`(질의), `directory/status`, `enrollment-tokens`, `keys/certs`(오프라인 루트가 서명한 KeyCert 업로드), `offline-codes`(M3). 역할: `SuperAdmin`, `PolicyAuthor`, `Publisher`, `Approver`, `Helpdesk`, `Auditor`. 상세는 [초기 서버 설계](https://github.com/no-adlockdown/no-adlockdown/blob/9f06d3ca2b84e5ffe38b89482ea923b62094b84e/docs/architecture/policy-server.md#6-관리-api와-rbac).

## 6. 오프라인 캐시와 시간 조작 대응

### 6.1 번들 유효성 매개변수 (호스트 그룹별 설정)

| 필드 | 예시 기본값 | 의미 |
|---|---|---|
| `refresh_after` | 1시간 | 이후 동기화 시도 |
| `expires_at` | 발급 + 7일 | 온라인 유효기간 |
| `offline_grace` | 14일 | 만료 후 유예 |
| `offline_max_boots` | 30회 | 마지막 서버 확인 이후 허용 부팅 수 (시간 앵커 보완) |

### 6.2 상태와 동작

```mermaid
stateDiagram-v2
    [*] --> Online
    Online --> Stale: refresh_after 경과 (동기화 실패)
    Stale --> Online: 동기화 성공
    Stale --> Grace: expires_at 경과
    Grace --> Online: 동기화 성공
    Grace --> Exhausted: offline_grace 또는 offline_max_boots 초과
    Exhausted --> Online: 동기화 성공
    Online --> Travel: 서명된 TravelTicket 적용
    Travel --> Online: 귀사 후 동기화
```

| 상태 | OS 차단(WDAC·AppLocker) | 브로커 |
|---|---|---|
| Online / Stale | 현재 번들 | 모든 규칙 |
| Grace | **그대로 유지** | `require_online` 규칙과 `Approval` 흐름 비활성 |
| Exhausted | **그대로 유지 (완화하지 않음)** | `Elevate` 전부 비활성. 오프라인 일회성 코드(M3)만 허용 |
| Travel | 반출 프로필(번들에 미리 포함) | 반출 프로필 규칙. 유예는 티켓의 `not_after`까지 (단, 도메인 사용자 상승은 Q1 결정에 따름) |

**원칙: 만료는 상승만 줄이고 OS 차단은 절대 풀지 않는다(fail-closed).** 반대로 만료 때문에 OS 차단을 더 조이지도 않는다(업무 중단 방지).

### 6.3 신뢰 시각 (시간 조작 대응)

- 에이전트는 서버가 서명한 `TimeToken`(에이전트 nonce 포함, 재전송 불가)을 받을 때마다 **시간 앵커** `{server_time, boot_id, unbiased_interrupt_time}`를 저장한다.
- 부팅 중 경과 시간은 `QueryUnbiasedInterruptTime`(절전 시간 제외 단조 시계)으로 재고, 1분마다 누적값을 저장한다.
- **신뢰 시각 = max(현재 벽시계, 앵커 시각 + 누적 경과)**. 벽시계가 이 값보다 5분 이상 뒤면 **시계 되돌리기 탐지** 이벤트를 남기고 신뢰 시각을 쓴다. 벽시계를 앞으로 돌리면 유효기간이 빨리 끝날 뿐이라(안전한 방향) 막지 않는다.
- 한계: 전원이 꺼진 기간은 단조 시계로 잴 수 없다. 공격자가 시계를 되돌린 채 오래 꺼 두면 신뢰 시각이 덜 흐른다. `offline_max_boots`와 보수적인 유예 기간으로 보완하고, 4616(시간 변경) 이벤트를 서버에 보고한다.

### 6.4 반출 모드

- 관리자가 콘솔에서 호스트에 `TravelTicket{host_id, profile_id, not_before, not_after}`를 발급한다(승인 서명 키). 반출 전 온라인 상태에서 받아 둔다.
- 반출 프로필은 번들에 미리 들어 있다(예: VPN 클라이언트·업무 앱만 허용, 설치 상승 금지).

### 6.5 오프라인 일회성 코드 (M3)

1. 사용자가 트레이에서 요청하면 에이전트가 **질문 코드**(호스트 ID, 사용자 SID, 파일 Authenticode 해시, 템플릿, nonce를 해시해 8~10자 base32)를 보여 준다.
2. 사용자가 헬프데스크에 전화로 불러 주고, 헬프데스크는 콘솔(`Helpdesk` 역할)에서 질문 코드와 요청 내용을 입력한다.
3. 서버는 등록 시 나눠 둔 **호스트 비밀**로 `HMAC-SHA256(host_secret, challenge || decision || expiry)`를 계산해 10자 응답 코드를 준다.
4. 에이전트는 같은 계산으로 검증하고 nonce를 소모한다(재사용 불가). 결과는 일회성 Grant로 브로커에 전달된다.
5. 모든 발급은 서버 감사 로그에 남는다. 호스트 비밀은 TPM 봉인 또는 SYSTEM DPAPI로 보호하고 주기적으로 교체한다.

## 7. 버전 관리

| 대상 | 방식 |
|---|---|
| protobuf 스키마 | 필드 추가만 허용, `schema_version` 필드. 에이전트는 모르는 상위 버전 번들을 거부하고 "업데이트 필요"를 보고 |
| 번들 | 호스트 그룹별 단조 증가 |
| 에이전트 ↔ 서버 호환 | 서버는 직전 2개 에이전트 마이너 버전을 지원 |
| 브로커 IPC | `NAL.Broker.v1` 파이프 이름에 주 버전 |

</details>
