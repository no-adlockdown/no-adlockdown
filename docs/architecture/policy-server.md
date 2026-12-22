# 중앙 정책 서버와 관리 콘솔

[전체 구성](../architecture.md) · [소스 기준](rust-workspace.md#공개-소스-기준) · [관리 콘솔 안내](../manual/console.md)

Linux에서 `policy-server` 한 프로세스가 관리자용 HTTPS와 단말용 gRPC를 제공합니다. 웹 화면은 서버 실행 파일에 들어 있습니다. [서비스 정의](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/deploy/nal-server.service) · [시작 코드](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/main.rs#L43)

## 접속 경로

| 사용자 | 기본 경로 | 인증과 역할 |
|---|---|---|
| 브라우저 | HTTPS 9443의 `/`와 `/api/v2` | AD 로그인 후 세션 쿠키 사용. 관리 리스너의 기본 바인딩은 루프백입니다. |
| 관리 CLI | 같은 HTTPS 리스너의 기존 관리 API | 별도 토큰 인증으로 등록과 조회 등 관리 작업을 수행합니다. |
| 단말 | TLS 8443의 `AgentGateway` | 최초 등록에서 일회용 등록 정보와 인증서 서명 요청을 제출합니다. 이후 서버가 클라이언트 인증서 지문으로 등록된 단말을 확인합니다. |

브라우저에서 사용하는 주소는 서버의 허용 출처와 일치해야 하며 인증서에 해당 호스트 이름 또는 IP가 포함되어야 합니다. [콘솔 경로](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/console.rs#L331) · [기존 관리 API](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/admin.rs) · [단말 식별과 등록](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/gateway.rs#L67)

## 저장과 동기화

서버는 `rusqlite`로 SQLite를 사용합니다. 파일 DB를 열 때 WAL을 켜고 쓰기 연결 하나와 별도 읽기 연결을 구성합니다. 시작할 때 스키마 버전에 따라 내장 SQL을 적용합니다. [DB 초기화](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/lib.rs#L37) · [기본 스키마](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/migrations/001.sql) · [v2 스키마](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/migrations/002_m2.sql) · [영수증과 폐기 정보](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/migrations/003_security.sql)

| 확인할 정보 | 주요 테이블 |
|---|---|
| 단말별 버전과 보고 | `hosts`, `bundle_targets`, `apply_receipt` |
| AD 디렉터리와 관리 권한 | `ad_principals`, `group_edge`, `directory_state`, `role_binding` |
| 미리보기와 정책 발행 | `policy_preview`, `publish_job`, `recovery_manifests` |
| 요청, 결정, 실행과 회수 | `approvals`, `decision`, `jobs`, `signed_grant`, `grant_receipts`, `acl_grants`, `acl_status` |
| 실행 이벤트와 관리자 감사 | `audit_events`, `admin_audit_log` |

AD 연동을 설정하면 서버가 시작할 때 LDAPS로 디렉터리를 페이지 단위로 읽습니다. 동기화가 끝나면 15분 뒤 다시 전체 조회를 시작합니다. 서버는 그룹 소속과 주 그룹을 반영한 사본을 트랜잭션으로 교체합니다. 실패하면 이전 사본을 보존하되 동기화 상태를 실패로 표시합니다. [동기화 구현](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/directory.rs#L105)

## 관리 API와 역할

콘솔의 AD 로그인은 계정 이름(`sAMAccountName`)으로 사용자를 찾고, 활성·잠금 상태와 사용자 인증을 확인합니다. 서버는 최근 30분 이내 정상 동기화한 사본과 AD의 `tokenGroups`에 모두 있는 보안 그룹 SID를 사용합니다. 기본 링은 설정된 역할별 그룹 SID로, 추가 범위는 `role_binding`으로 연결합니다.

여러 그룹에 속하면 아래 순서에서 처음 일치하는 역할과 그 역할의 링을 사용합니다. 사용 가능한 작업은 담당 링으로 한정됩니다.

| 역할 | 주요 작업 |
|---|---|
| `Admin` | 동기화, 결재, 폴더 권한 관리, 정책 검토와 발행 |
| `PolicyPublisher` | 정책 미리보기와 발행, 영구 규칙 승격 심사 |
| `AclAdmin` | 파일·폴더 권한 부여 및 회수 심사 |
| `Approver` | 단기 실행 승인과 반려, 해시 기준 영구 승격 심사 |
| `Auditor` | 범위 내 조회와 감사 |

초기 관리용 `Bootstrap` 세션은 조회와 디렉터리 동기화에 사용합니다. 사용자 요청 결재에는 해당 역할을 가진 AD 계정이 필요합니다.

서버는 세션을 DB에 관리하며 유휴 15분과 절대 8시간의 제한을 적용합니다. 보호된 요청마다 AD 사용자의 역할과 링을 다시 확인하고, 쓰기 요청에는 같은 출처인지와 CSRF 토큰을 확인합니다. 로그인 단계에서 인증·그룹 확인·디렉터리 요청 실패가 같은 HTTP 401로 표시될 수 있습니다. [AD 신원 확인](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/directory.rs#L228) · [역할 및 세션 검증](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/console.rs#L58) · [로그인 처리](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/console.rs#L134)

## 결재와 정책 발행

- **정책 발행** — 미리보기를 작성한 사람과 발행자를 분리합니다. 서버가 대상 단말의 링과 인벤토리를 다시 대조합니다. 발행한 정책의 전달·적용 여부는 [단말별 영수증](windows-agent.md)으로 확인합니다.
- **단기 실행** — 최근 접속한 단말의 최신 정책과 `Applied` 영수증이 일치하고 사용자·파일·실행 조건을 확인할 수 있어야 합니다. 서버가 정책 범위를 확인할 수 없으면 `409 RequiresPolicyPublication`을 반환합니다. 현재 콘솔이 발급하는 승인서의 최대 사용 횟수는 1회입니다.
- **영구 규칙 승격 및 ACL 변경** — 승인하면 `AwaitingPublication` 작업이 생깁니다. 검토한 변경을 정책에 반영하고 발행해야 합니다.

[정책 발행](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/publication.rs#L220) · [승인 범위 검사](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/console.rs#L437) · [결재 처리](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/console.rs#L786) · [관리자 실무 절차](../manual/admin.md)

## 감사와 복원

서버는 단말별 이벤트 순번과 해시를 검증한 뒤 이벤트와 수신 위치를 함께 저장합니다. 이벤트 조회 기간을 제한해도 원장 데이터는 보존됩니다. 복원할 때는 데이터베이스의 무결성, 단말별 수신 위치, 최신 정책과 서명 폐기 기록까지 확인해야 합니다.

[이벤트 저장](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/lib.rs#L239) · [복구 절차](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/deploy/recovery.md) · [운영 검증 결과](operations-validation.md) · [초기 서버 설계 원문](https://github.com/no-adlockdown/no-adlockdown/blob/9f06d3ca2b84e5ffe38b89482ea923b62094b84e/docs/architecture/policy-server.md)
