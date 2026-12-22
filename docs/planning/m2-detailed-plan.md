# M2 구현 계획 · Windows 실행 통제, 단기 결재 및 파일 권한 관리

> [!NOTE]
> 이 문서는 M2 개발 당시의 계획과 인수 조건을 보존합니다. 공개 구현의 [기술 스택과 작동 원리](../architecture.md), [실제 통신 형식](../architecture/policy-model-and-protocol.md), [검증 결과](../architecture/operations-validation.md)를 함께 확인하세요.

표준 사용자가 관리자 그룹에 가입하지 않고 Win10·Win11 탐색기에서 업무 파일을 식별해 결재를 신청하고, 승인된 프로그램 또는 폴더에만 필요한 권한을 받게 한다. 기기 실행은 WDAC, 주체별 실행은 AppLocker, 명시적 상승·하강은 Rust 브로커, DACL 변경은 Rust 에이전트가 집행한다. 커널 드라이버 추가 없이 네 경계의 **실효 결과**까지 운영 콘솔에 표시한다. v0.1.1 통과 증거는 감사 모드·브로커의 기준선이다. 아래 강제 모드와 GUI 수치는 새 릴리스의 인수 조건이다. adLockDown V2 대체 범위에는 로컬 Administrators 그룹 정비도 포함한다. 호스트별 승인 SID 목록과 RID-500·검증한 복구 관리자 경로를 Audit에서 먼저 대조하고, 서명된 설정 적용 후 비인가 멤버만 제거한다. 현재 토큰과 재로그온 결과를 분리 보고한다. EPM 승인이 사용자 계정의 그룹 멤버십을 변경하는 일은 없다.

## 1. 배포 단위와 선후 관계

|독립 레포와 기준|구현 책임과 릴리스 산출물|
|---|---|
|nal-common v0.1.0|proto 원본·golden bytes, common-crypto 타입별 검증기, policy-compiler의 표현성 행렬·XML·미리보기|
|nal-winbase v0.1.1|win-ipc 엔드포인트별 전송, 토큰/핸들 검증, win-acl 단일 객체 기록, COM WMI·SCM 어댑터|
|nal-broker v0.1.1|win-broker 사실 수집·Grant 소비·제한 토큰 실행, 기존 nal-run CLI, win-tray 및 설치 verb|
|nal-agent v0.1.1|win-agent 수신·조정·결재 큐, wdac-engine 배포 및 검증, 객체 저널·회수, 독립 복구 실행파일 패키징|
|nal-server v0.1.0|nal-server/crates/nal-web, Axum과 실행 파일에 내장한 HTML·CSS·JavaScript, nal-admin 공통 권한 검사|
|nal-lab v0.1.0 이후|cargo-xwin x64 MSVC 빌드, 설치·업그레이드·복구 매체, 4노드 인수 증거와 릴리스 핀|

각 레포 Cargo.toml·rust-toolchain.toml·lockfile 계약 유지. 웹은 서버 바이너리에 포함하며 Node·WASM 도구 설치가 필요 없다. 공개 [repos.toml](../../repos.toml)은 Rust 저장소 다섯 개를 관리한다. 통합 랩은 별도로 관리한다. common → winbase → server/agent/broker 소비자 → lab 순으로 git tag와 lock을 갱신한다. scripts/meta bump의 common 전용 분기 및 dev-link의 patch 생성을 실제 의존성이 있는 winbase까지 확장한다. 개발용 미추적 .cargo/config.toml의 기존 사용자 설정을 덮지 않고 릴리스에서 dev-link --off 및 scripts/meta check를 검증한다. 정적 CRT는 Windows 타깃 빌드 환경변수 CARGO_TARGET_X86_64_PC_WINDOWS_MSVC_RUSTFLAGS에 -C target-feature=+crt-static을 설정하고 PE import를 검사한다. [메타 검사](../../scripts/meta)

M2-0에서 nal-lab 루트에 유효한 Cargo.toml(xtask workspace/member)과 공통 rust-toolchain.toml을 추가하고 6개 checkout에서 검사한다. .cargo/config.toml은 추적하지 않으며 리소스 링크 시 필요한 MSVC libcmt 설정은 해당 bin build.rs에 국한한다. 사용자 산출물·복구기 포함 PE import에서 동적 CRT 참조 0건을 확인한다.

## 2. wire 계약, 혼합 링, 실패 원자성

SignedEnvelope의 magic NALENV1과 필드 1~5, PayloadType 0~7, Bundle 1~8 및 Policy 1~3을 동결한다. 기존 타입을 확장해 권한을 바꾸지 않는다. `BUNDLE_V2=8`(별도 `BundleV2` 메시지와 usage 8 전용 온라인 키)과 `RECOVERY_MANIFEST=9`(`RecoveryManifest` 메시지와 usage 9 전용 키)를 도입하며, 단기 결재 승인은 `GRANT=2`(M2 단기 승인 페이로드 `nal.m2.Grant`, 이하 `ApprovalGrantV2`와 동일 의미) 전용 키와 인증서를 사용한다. v1 `BUNDLE(1)`·`GRANT(2)`·`TIME_TOKEN(4)`·`BUNDLE_V2(8)`·`RECOVERY_MANIFEST(9)` 키와 인증서를 각각 분리한다. Ed25519 서명 입력은 기존 `NAL/1/` 바이트 + `u16be(type)` + `0` 바이트 + 수신 payload 원문이다. 검증 순서는 크기 → magic/expected type → 고정 루트로 SignedKeyCert 원문 서명·usage·철회·유효기간 → 원문 서명 → 대상·시간·기능·버전이다. 재인코딩 서명을 허용하지 않는다. M2 이후 권한 의미 변경은 다시 새 타입으로 배포한다. [봉투와 현재 버전 검사](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/crates/common-crypto/src/lib.rs)

|새 메시지 또는 기존 메시지 추가분|필드 번호와 계약|
|---|---|
|BundleV2|1 schema_major(u32=2), 2 group_id, 3 host_ids[], 4 version(u64), 5 issued, 6 expires(UTC 초), 7 required_features[], 8 artifacts[], 9 rules[], 10 acl[], 11 recovery_manifest_digest(32B), 12 collection_modes[], 13 target_generation, 14 `roots[]` ([ManagedRoot](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/proto/m2.proto#L21)), 15 retained_admin_sids[], 16 enforce_local_admins. 빈 대상·미지 enum·미지원 required feature 거부|
|Artifact / RecoveryManifest|`Artifact`: 1 kind, 2 policy_guid, 3 base_guid, 4 version_ex(4×u16), 5/8 source oneof(5 inline_xml, 8 blob_ref), 6 sha256(**전달된 정규 XML 원문 바이트의 SHA-256 고정**, 32B), 7 build_profile. Windows `ConvertFrom-CIPolicy` 산출 정상(`V`)·비상(`V+1`) `.cip` 바이너리의 SHA-256·PolicyID·VersionEx는 `RecoveryManifest` 내 `CipBinding` 필드에 분리 기록해 XML 해시와 `.cip` 해시를 혼동하지 않는다. 정규 WDAC XML 바이트·AppLocker 컬렉션별 XML과 서명된 모드를 교차 검사|
|RuleV2|1 id, 2 kind, 3 scope(SID 집합 또는 everyone), 4 action(1 Allow, 2 Deny, 3 Elevate, 4 DropRights, 5 Audit), 5..8 selector oneof(5 hash, 6 signer_and_attrs, 7 device_deny_attrs, 8 managed_path), 9 conditions, 10/13 execution oneof(10 drop_template_id[action=4 전용], 13 `ElevationSpec` elevation[action=3 전용 필수: 1 template_id, 2 `ElevationFlowV2` flow(1 AUTO, 2 CONSENT, 3 JUSTIFICATION, 4 APPROVAL; **0 UNSPECIFIED 및 미지 값 즉시 거부**), 3 max_duration_seconds(Some(0) 거부), 4 require_staging(Elevate에서 true 필수)]), 11 start, 12 end. 빈 selector, `action=3`에서 `elevation` 누락·암묵적 `0(UNSPECIFIED)`·`require_staging=false`, `AUTO`와 대화형/온라인 전용 조건의 모순 조합 거부|
|Evidence|1 full_sha256, 2 ci_hashes[], 3 applocker_hash, 4 size, 5 kind, 6 trust_status, 7 chain_der_hashes[], 8 ca_tbs, 9 publisher_dn, 10 attribs(product/company/original/internal/description/min·max), 11 motw_zone, 12 volume_file_id, 13 verified_at, 14 final_path, 15 leaf_cn, 16 user_writable, 17 collection_error, 18 msi_has_custom_actions, 19 file_version, 20 msi_custom_action_summary[]. 수집 실패 사유 보존|
|Grant (`ApprovalGrantV2`)|1 grant_id, 2 request_id, 3 host, 4 user_sid, 5 full_sha256(32B), 6 argv_digest(32B, UTF-16LE 길이 구분, 무인자 `argc=0` 포함 항상 32B), 7 template_id, 8 policy_digest(32B, 승인 시점 활성 `BundleV2` 원문 digest), 9 nbf, 10 exp, 11 max_uses(≥1), 12 action(3 Elevate, 4 DropRights), 13 `ElevationFlowV2` flow(Elevate 시 기본 `CONSENT(2)` 또는 명시된 `AUTO(1)`/`JUSTIFICATION(3)`; `0(UNSPECIFIED)`·`4(APPROVAL)` 거부), 14 max_duration_seconds(Some(0) 거부), 15 require_staging(Elevate 시 true 필수), 16 target_path(정규화된 `final_path`), 17 target_volume_file_id(로컬 객체 `volume+file_id` 결속). 승인 요청당 불변 봉투 하나|
|AclRule|1 rule_id, 2 revision, 3 host, 4 trustee_sid, 5 root_id, 6 relative_components[], 7 target_volume_file_id, 8 kind, 9 scope(Self/Tree), 10 mask, 11 nbf, 12 exp, 13 coverage(strict/managed_only)|
|AgentGateway|기존 `ApprovalRequest` 1~5 보존, 6 action, 7 `Evidence`, 8 `AclRule` 요청, 9 session_correlation, 10 client_nonce, **11 `args[]`(호스트 브로커 검증 원문 인자 배열), 12 `argv_digest`(32B 정규 인자 해시), 13 `requested_duration_seconds`, 14 `revision`**. 서버는 수신 시 `args`로부터 `argv_digest`를 재계산해 불일치·비왕복 인자를 즉시 거부한다. `HeartbeatRequest` 5 capabilities_v2(양 서비스), 6 receipt[], 7 clock_state. `GetDecision(request_id,known_revision)` → `revision,state,raw_result(서명 Grant 봉투 원문),error_code,decision_note`, `Watch`는 힌트. mTLS 호스트와 서비스가 검증한 SID 기준|

내부 새 서비스 전용 Internal.v2를 병행 개설한다. 기존 외부 Broker.v1 및 Internal.v1은 길이 u32 LE(헤더 제외), body = version u8 + codec u8 + payload, body 최대 65,536B 그대로다. Internal.v2는 같은 프레이밍, version=2, codec=1(prost), body 최대 4,194,304+1,024B, 그 안의 **직렬화된 봉투 전체** 최대 4,194,304B. op oneof `Hello`/`Install`(envelope bytes: `BUNDLE_V2` 또는 `GRANT`)/`Receipt`(version,digest,state,error)/`Poll`/`ack_batch_id`/`disable_reason`/`Batch`/`SubmitApproval`(브로커가 검증·수집한 `ApprovalRequest` 전달)/`DecisionSync`(결재 상태·반려 사유·서명 `Grant` 봉투 전달)로 분리하고 대형 이벤트도 페이지화한다. gRPC 송수신 제한은 wrapper를 포함할 여유를 주되 내부 봉투 제한은 같다. 동기·비동기 양쪽에서 prefix를 먼저 검사한 뒤 할당하고 짧은 읽기·시간초과·길이 0·상한+1은 연결을 닫는다. SYSTEM ACL·로컬 전용·SCM/PID/이미지 검증 후 handshake한다. 중단·초과·비정상 응답은 오류 ACK, 마지막 검증 정책과 만료 보존, 새 권한 보류. 현행 hex 과대 시 빈 policy를 보내는 분기는 삭제한다. [기존 전송 방식](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-agent/src/broker.rs) · [v2 전송 방식](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-agent/src/sync_v2.rs)

외부 v1 요청/응답의 기존 태그는 아래와 같이 유지한다. Unknown 및 지원하지 않는 operation은 거부한다. 승인 제출의 evidence·argv digest는 사용자 확인 대조용이고 실제 파일 증거와 정규 인자 결속은 브로커 서비스가 다시 수집·검증한다.

```protobuf
// === broker_ipc.proto (Medium/High IL <-> NalBroker, 64KiB 상한) ===
syntax = "proto3";
package nal.ipc.v1;

enum RequestOperation {
  UNKNOWN = 0; CHECK = 1; ELEVATE = 2; DROP = 3; // 기존 wire.rs 1..3 완벽 호환
  INSPECT = 4; SUBMIT_APPROVAL = 5; QUERY_USER_STATE = 6; CONSENT_REPLY = 7; RUN_GRANT = 8;
}

enum ApprovalKind {
  APPROVAL_ELEVATE = 0; APPROVAL_ALLOW_EXEC = 1; APPROVAL_ACL_GRANT = 2; APPROVAL_DROP_RIGHTS = 3;
}

message BrokerRequest {
  uint32 version = 1;                       // 기존 호환 (1)
  bytes request_id = 2;                     // 16B UUID v4
  RequestOperation operation = 3;
  string path = 4;
  repeated string args = 5;
  optional ApprovalSubmission approval = 6;
  optional ConsentSubmission consent = 7;
  optional string grant_id = 8;
}

message ApprovalSubmission {
  ApprovalKind kind = 1;
  string reason = 2;                        // 최대 500자 UTF-8 (제어문자 필터링)
  string template_or_preset = 3;            // "elev.app.nochild" 또는 "modify" / "read" 등
  uint64 requested_duration_seconds = 4;    // 0=1회성(상승 전용), 28800=8시간, 604800=7일 등
  bool acl_recursive = 5;                   // 폴더 신청 시 false=이 폴더만, true=하위 전체 재귀
  optional bytes expected_identity_digest = 6; // 직전 INSPECT에서 사용자가 확인한 증거 요약 해시(변경 시 재확인 요구)
  string coverage = 7;                      // ACL 전용: "strict" | "managed_only"
  string trustee_sid = 8;                   // ACL 대상 SID(비우면 호출자 본인 SID, 서비스가 범위 검증)
  uint32 selected_rights = 9;               // ACL 정규 마스크 또는 커스텀 검사 대상
  optional bytes expected_argv_digest = 10; // 직전 확인한 정규 인자 해시(BrokerRequest.args 재산출 값과 불일치 시 거부)
}

message ConsentSubmission { bytes nonce = 1; bool approved = 2; string justification = 3; }

message FileEvidence {
  string final_path = 1; uint64 file_size = 2; bool is_directory = 3; bool is_pe = 4;
  uint64 volume_serial = 5; bytes file_id_128 = 6; uint32 hard_link_count = 7;
  bytes file_sha256 = 8; bytes authenticode_sha256 = 9; optional bytes authenticode_sha1 = 10;
  bool signature_trusted = 11; int32 wintrust_status = 12;
  string signature_source = 13;             // "Embedded" | "Catalog" | "Unsigned" | "Untrusted"
  string signer_cn = 14; string publisher_dn = 15;
  bytes ca_tbs_sha256 = 16; bytes root_tbs_sha256 = 17; bytes leaf_cert_sha256 = 18;
  string company_name = 19; string product_name = 20; string original_filename = 21;
  string internal_name = 22; string file_description = 23; string file_version = 24;
  optional uint32 motw_zone = 25; bool user_writable = 26;
  optional string matched_managed_root_id = 27; optional string relative_to_root = 28;
  optional bytes applocker_hash = 29; repeated bytes ci_page_hashes = 30;
  bool is_msi = 31; bool msi_has_custom_actions = 32; repeated string msi_custom_action_summary = 33;
}

message BrokerResponse {
  uint32 version = 1; bytes request_id = 2; int32 action = 3; // 기존 1..6 완벽 호환
  optional string rule_id = 4; optional uint32 pid = 5; string reason = 6;
  optional FileEvidence evidence = 7;
  optional string approval_ticket_id = 8;
  optional UserTrayState tray_state = 9;
}

message UserTrayState {
  bool server_online = 1; uint64 applied_bundle_version = 2; bool enforce_mode = 3;
  int64 last_sync_unix = 4;
  repeated UserApprovalSummary my_approvals = 5; // 호출자 본인 SID + 세션 항목만 반환!
  repeated UserBlockNotice recent_blocks = 6;
}
message UserApprovalSummary {
  string request_id = 1; ApprovalKind kind = 2; string target_path = 3;
  string state = 4; // "queued_offline" | "pending" | "approved_grant" | "published" | "rejected" | "expired"
  string decision_note = 5; optional string grant_id = 6; optional int64 expires_at = 7; uint32 remaining_uses = 8;
  repeated string approved_args = 9; optional bytes argv_digest = 10; optional string template_id = 11;
}
message UserBlockNotice { int64 timestamp = 1; uint32 event_id = 2; string path = 3; bytes authenticode_sha256 = 4; }
```

구/구는 변경 없는 기존 작은 감사 번들, 신/구는 기존 프레임에 **완전히 들어가는** 호환 정책만, 구/신은 브로커의 v1 호환 엔드포인트만, 신/신의 기능 교집합이 확인된 호스트만 v2 링으로 이동한다. 서버는 레거시 링 정책의 JSON+hex 실측 길이를 발행 전에 제한한다. 새 의미를 v1로 축약하지 않는다. v2 시작 전 두 서비스의 SYSTEM 보호 DB에 전환 장벽을 기록하고 신규 실행 보류 → 각각 검증·준비 → OS 적용·관측 → 브로커 활성 → ACK. 한쪽만 갱신되면 pending 격리다. 첫 v2 수락 이후 durable min_domain=2. 구 실행파일로 다운그레이드하는 설치도 차단한다. DB 유실은 초기 상태로 취급하지 않고 서버 등록 세대/최고값 대조 후 복구한다.

호스트와 브로커 각각 (target_generation,min_domain,highest_seen,active_version,phase,raw_envelope_digest) 기록. 현재 verify_bundle의 <= 검사는 v1 신규 수신에 유지한다. 새 수신 V>highest는 서명 검증 후 원문·Prepared·최고값을 한 내구 트랜잭션으로 저장한다. 같은 V의 재개는 보호 저장소 Prepared/Applying과 **같은 원문 digest**에 대해서만 재인증 후 미완 단계부터 진행한다. 완료 중복은 ACK 재송신만 한다. 낮은 V·다른 digest는 거부한다. 만료·재부팅 후 신뢰 시간 부재는 신규 Grant·쓰기 중지, 기간부 ACL 회수 대상으로 표시한다. 서명 TimeToken nonce와 단조 경과시간을 사용한다.

## 3. 집행 의미와 정책 발행

컴파일 결과에 규칙별 (기기, SID, 파일 종류, 직접 실행, 브로커 실행, 상승 절차 `ElevationFlowV2`, 계층별 조건, 확대 범위)를 반환한다. 실제 허용 집합은 WDAC와 AppLocker의 교집합이다. 명시 Deny 우선, EPM은 여기에 추가 검사한다. 강제할 수 없는 조건(예: 일반 OS `Allow` 규칙에 명령줄 인자 제약을 요구하는 요청)을 삭제하거나 감사 경고로 대체하면 발행 실패(422)다.

|요청|발행 계약|
|---|---|
|해시|브로커는 원본 전체 SHA-256, WDAC는 형식별 CI 이미지 해시, AppLocker는 OS 산출 파일 해시 사용. 일반 실행에 원본 모든 바이트 일치를 요구하면 422|
|게시자+속성|WinVerifyTrust(embedded/catalog), 체인·타임스탬프·폐기 상태 검증 후 CA TBS+leaf CN, 실측 DN·제품·원본 이름·4부 버전 폐구간을 대상 엔진에 매핑한다. DN 단독으로 CA pin을 보장할 수 없는 SID 정책 등은 실효 교집합으로 동등함을 입증해야 한다. WDAC의 단일 FileAttrib에 들어가는 서명자 조건도 복수 문자열 AND가 손실되면 L-LOSS-MULTI-ATTRIB로 거부한다. 미지원 leaf/root pin·CompanyName은 브로커 전용 또는 개별 해시 재결재|
|V-1|서명 없는 VERSIONINFO만으로 Allow/Elevate/DropRights 금지. 미확인/폐기 조회 실패도 게시자 허용 불가. 문자열 제조사와 인증서 게시자를 UI에서 구분|
|서명 무관 기기 차단|Everyone + Deny에만 WDAC base FileRules/Deny 및 해당 user-mode scenario 참조를 생성한다. M2는 ProductName, FileName(OriginalFilename), InternalName, FileDescription 중 정확 문자열 하나 + 선택 MinimumFileVersion/MaximumFileVersion만 지원한다. 무서명 PE도 차단 시험. 문자열 두 개 이상은 L-LOSS-MULTI-ATTRIB(422). 검증된 서명 또는 해시에 결속한 브로커 전용 규칙만 복수 속성 AND를 검사한다. 빈 값·별표·버전만·CompanyName 포함은 422. 최대 버전 미지원 기존 컴파일러 분기를 스키마·실제 양 OS 시험으로 교체한다. 속성이 변경된 파일에는 이 차단 근거가 사라짐을 표시|
|SID별 차단|AppLocker는 SID+Hash/관리 Path/검증 게시자 DN+지원 속성만. PublisherName="*"은 모든 **서명 게시자**를 뜻한다. 무서명 또는 누락된 조건의 대체로 생성 금지. 제품/파일명 미지정은 사용자가 승인한 범위에서만 wildcard. unsigned FileAttrib+SID는 422|
|상승·경로·하강|검증한 고정 관리 경로만 일반 허용. 경로 단독 상승 금지. 상승(`action=3`)은 `ElevationSpec`(`template_id`, `ElevationFlowV2`, `max_duration_seconds`, `require_staging=true`)을 서명 입력으로 강제하며 `flow=0(UNSPECIFIED)` 및 암묵적 `AUTO`를 거부한다. `AUTO`는 서명된 인자 제약이 없을 때 비어 있지 않은 런타임 `args`를 거부하고, `CONSENT`/`JUSTIFICATION`은 High IL 대화형 동의 후 실행하며, `APPROVAL`은 일반 `elevate`를 거부하고 서명 `Grant`(`run-grant`)로만 실행한다. 하강(`action=4`)은 `drop_template_id`·제한 토큰·Low IL·허용 인자·자식 정책을 검사한다. 직접 실행까지 하강으로 한정하려면 OS 직접 실행 거부를 별도 입증한다|

base.xml.in에 동적 `{ci}` 자리를 두고, 생성된 사용자 모드 Signer ID(Wellknown 루트 외 커스텀 UMCI `AllowedSigner` 및 UMCI `DeniedSigner` 각각의 `ConfigCI` 요구 규칙 포함)가 UMCI SigningScenario와 필요한 `<CiSigners>` 양쪽에 정확히 존재하는지 참조 무결성을 검사한다. `M2-1`/`M2-2`에서 `108`·`109` 실기기 `ConvertFrom-CIPolicy`로 UMCI `AllowedSigner`와 `DeniedSigner`의 `<CiSigner>` 포함 규칙을 교차 검증하며, 중복 또는 고아 ID가 있으면 컴파일 실패다.

일반 정책의 만료는 OS가 시간/횟수를 직접 집행하지 않는다. 콘솔에는 일반 정책의 제거 예정·실효 회수 ACK를 구분한다. 오프라인에서도 정확한 시간·횟수 제한을 요구하는 일반 허용은 422. 기간 지정 정책 제거는 새 버전으로 발행한다. [AppLocker 게시자 조건](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/understanding-the-publisher-rule-condition-in-applocker)

## 4. Audit → Enforce와 서비스 독립 복구

1. build/UBR/edition·CiTool·MDM bridge 클래스/실제 write-readback·외부 GPO·AppIDSvc 소유 상태를 등록한다. OS 이름만으로 기능을 추정하지 않는다. base.xml.in의 Windows/WHQL/ELAM 등 EKU 제한 서명자는 일반 Microsoft 코드서명 DLL 전체에 적용되지 않는다. 각각 KMCI/UMCI 시나리오 참조를 유지하고 vcruntime*, msvcp*, concrt*, vccorlib*, OpenSSH, VirtIO/QGA, NAL·복구 실행파일, 사용자 업무 앱·설치/갱신기의 실제 import와 런타임 로드를 수집한다. 빠진 파일은 검증 해시 또는 게시자+파일·버전 제한으로 추가한다. DLL 이름만 허용하지 않는다. [현재 base 템플릿](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/crates/policy-compiler/src/base.xml.in)
2. AppLocker 기본 컬렉션에 S-1-1-0의 %WINDIR% 및 %PROGRAMFILES% 보호 경로(특히 userinit·explorer·NAL UI), 서비스 SID·SYSTEM/LocalService/NetworkService에 필요한 최소 항목을 둔다. Temp, Tasks, Tracing, System32 spool/drivers/color 및 Tasks, 실측 사용자 쓰기 가능 하위·스테이징/상승 전용 위치는 해당 path allow에서 예외 처리한다. EXE/DLL/MSI/Script/Appx별로 적용 가능한 조건만 생성하고 패키지는 검증된 게시자 규칙을 쓴다. BA 전체 허용 금지, WDAC 옵션 18 미설정. 업데이트 후 예외와 실효 기본 규칙까지 재검사한다. [WDAC 옵션](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/select-types-of-rules-to-create)
3. `wdac-engine`은 서명된 규칙 모음별 모드를 적용하고 기존 정책과의 충돌을 검사한다. WDAC는 단말에서 지원하는 CiTool 또는 WMI Bridge 등을 사용한다. AppLocker는 관리 대상 로컬 그룹 정책에 규칙 변경을 저장하고 실효 정책을 다시 읽는다. 로컬 정책과 실효 정책이 다르거나 소유하지 않은 규칙이 있으면 적용을 중단한다. 복구 시에도 로컬 그룹 정책을 통해 감사 모드를 적용한다. 두 OS에서 컴파일 단계를 제외한 기동·적용·복구를 검증한다. [공개 구현의 적용 경로](../architecture/windows-compat.md) · [AppLocker와 GPO](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/import-an-applocker-policy-into-a-gpo)
4. 107 Linux는 버전 쌍을 원자 예약하고 정규 base/supplemental 및 더 높은 버전 비상 Audit XML을 생성한다. 컴파일 입력 digest·빌드 프로필·대상·job ID는 호스트 mTLS 채널에서 인증한다. 이 준비 작업에는 OS 배포 권한이 없다. Windows 측 결과를 받아 `RecoveryManifest`(타입 `RECOVERY_MANIFEST=9`)를 먼저 확정·서명하고 그 직렬화 바이트의 SHA-256(`recovery_manifest_digest`) 및 정규 XML(`Artifact`)을 포함한 최종 타입 8(`BUNDLE_V2`) 봉투를 한 번만 서명한다. 등록된 각 Windows 빌드는 보호된 작업 폴더에서 서명·고정 해시를 확인한 compile-cip.ps1과 시스템 ConfigCI ConvertFrom-CIPolicy로 XML을 .cip로 변환한다. 전환 전 현행 정책과 다음 정책 모두 고정 스크립트·ConfigCI 모듈 의존성을 허용해야 한다. 서명만으로 CLM 호환을 추정하지 않고 강제 상태에서 다음 웹 발행분의 실제 변환을 시험한다. 고정 입력/출력 파일만 사용하고 자유 명령·모듈 검색 경로·외부 XML 엔터티를 허용하지 않는다. **`Artifact.sha256`은 항상 전달된 정규 XML 원문 바이트의 SHA-256으로 고정**하고, 변환된 정상(`V`)·비상(`V+1`) `.cip` 바이너리의 SHA-256(`normal_cip_sha256`, `recovery_cip_sha256`)·`PolicyID`·`BasePolicyID`·`VersionEx`와 대응 XML SHA-256은 서명된 `RecoveryManifest.cip_bindings`에 분리 기록해 검증한 뒤 활성화한다. signed CI 정책이면 같은 PolicyID/BasePolicyID와 승인된 UpdatePolicySigners로 보호된 Windows 서명 단계에서 Windows 서명까지 완료한다(운영 키는 단말에 두지 않고 승인 입력 및 재현된 산출물만 서명한다). Ed25519는 배포 계약을 보호한다. 서버는 V와 비상 V+1을 예약하고 정책별 W와 더 높은 W+1, base/supplemental 교체·제거 목록, AppLocker Audit XML(`applocker_audit_xml_sha256` 포함), 허용된 복구 주체·유효기간·빌드별 `.cip` SHA-256·대상 호스트를 `RecoveryManifest`로 묶어 서명한다. VersionEx overflow 거부. 보호 저장소와 운영자 오프라인 매체에 복구 세트·신뢰 루트를 둔다. 대형 artifact는 content-addressed 다운로드 후 검증하며, 4MiB 초과 시 §2 Artifact.inline_xml 대신 필드 8 blob_ref를 oneof로 사용한다(이때도 `Artifact.sha256`은 해당 전체 XML 원문 SHA-256이다). 모든 참조가 검증·fsync되기 전 준비 ACK 금지.
5. Audit에서 원인 미해결 차단 후보 0, 콘솔·RDP·SSH·게스트 관리·표준 사용자 로그온·트레이·서비스 재시작·업데이트 및 재부팅을 확인한다. 108·109는 raw vTPM 때문에 스냅샷에 의존할 수 없다. 정상 종료 후 EFI·vTPM 포함 vzdump 전체 백업 및 격리 복원 부팅을 확인한다. 한 호스트씩 좁히는 AppLocker → WDAC 전환, 전환 중 권한 부여 중지. 각 ACK는 실제 CI 정책 ID·버전·해시·모드, AppLocker 실효 컬렉션·소유 상태·시험 프로세스 결과를 포함한다.
6. agent/broker와 별도로 설치·허용한 Rust 복구 실행파일을 보호된 SYSTEM 부팅 작업과 콘솔에서 실행 가능하게 한다. 전환 nonce에 결속한 일회성 복구를 arm하고 60초 로컬 점검(서비스·관리 경로·실효 정책), 재부팅 후 재점검한다. 서명된 로컬 실패 조건이나 콘솔 관리자의 승인에서만 V+1/W+1을 적용한다. 연결 단절만이면 현재 정책 유지·확산 중단. 두 서비스가 모두 정지해도 네이티브 CiTool 또는 WMI COM으로 저장된 .cip를 적용하고, 같은 로컬 GPO 어댑터로 AppLocker Audit를 적용·재부팅·관측하고 회복 영수증을 남긴다. 정상 부팅 자체가 불가하면 콘솔에서 검증된 전체 백업 복원 후 격리·서버 최고 버전과 재조정한다. 정상 경로로 복귀할 때 V+1보다 큰 버전을 사용하고 복구 키트는 전환마다 갱신한다.

## 5. 탐색기·트레이·승인 후 실행

- Medium IL 세션별 Win32 트레이(Shell_NotifyIconW)와 GUI 진입점, 기존 nal-run 콘솔 출력을 분리한다. 고정 설치 경로의 정적 verb를 파일(*), 선택 폴더(Directory), 배경(Directory/Background)에 등록한다. Win10 기본 메뉴와 Win11 '추가 옵션 표시'가 필수다. 최상위 IExplorerCommand는 서명·패키지 등록·제거 시험을 거친 별도 개선이다. 파일은 "%1", 폴더 선택은 "%1.", 배경은 "%V."를 nal-tray.exe --gui-request-acl에 전달한다. Win32 정규화 전 strip_suffix('.')로 마지막 점 정확히 하나를 제거하며 누락 시 거절한다. 실제 드라이브 루트·공백·한글·다중 선택/긴 경로로 argv 왕복 검사. shell 문자열 재실행 금지.
- 정보 창은 전체 SHA-256·CI 해시·서명자·인증서·제조사·버전·MOTW와 신뢰 상태를 분리해 복사/JSON 제공. 비PE도 해시와 가능한 서명을 제공하고 VERSIONINFO 없음으로 표시한다. INSPECT와 실행 형식 검증은 별도다. MSI는 승인된 설치물·외부 의존성까지 고정할 수 있을 때만 잠긴 스테이징 사본과 System32/msiexec.exe의 고정 /i 인자로 실행하며 임의 옵션/변환 파일(`TRANSFORMS=` 등)은 거부한다. **단, 스테이징된 `.msi`를 `System32\msiexec.exe /i`로 기동하더라도 패키지 내부에서 `%WINDIR%\Installer\MSI*.tmp`로 추출·실행되는 무서명 Custom Action DLL/EXE·스크립트는 WDAC UMCI 강제 모드에서 차단되므로, 읽기 전용 MSI 테이블 검사(`CustomAction`·`Binary`)를 통해 `INSPECT` 화면과 관리자 콘솔 승격/Grant `preview` 화면 양쪽에 내장 Custom Action 존재 여부 및 외부/내장 바이너리 서명·허용 필요성을 사전 안내한다.** MSC·스크립트 등 지원하지 않는 호스트 실행은 정보/신청까지만 제공하고 범용 인터프리터 상승을 생성하지 않는다.
- GUI는 경로·목적·인자(선택)·사유·기간을 요청한다. 브로커가 파이프 호출자를 impersonate해 읽을 수 있는 파일만 고정 핸들로 열고 즉시 revert한다. 증거와 정규 인자(`args` 및 32B `argv_digest`)를 재산출한 뒤 요청 revision과 결속하며 파일이나 인자가 바뀌면 재확인한다. 폴더 신청은 등록 루트·상대 구성요소·파일 ID·SID·Self/Tree·마스크·기간·제외 허용을 보여준다. 결정 뒤 ID 변경은 재신청이다. 트레이는 사용자별 차단 토스트, 미전송·대기·반려 사유·승인된 인자/템플릿·배포 중·실효 완료·만료를 표시한다. 재연결 조회, 접근성/키보드·DPI·Explorer 재시작, 다중 RDP 세션을 지원한다.
- 사용자 파이프 첫 쓰기 전 SCM 상대 PID/이미지 확인, 로컬·첫 인스턴스·대화형 SID·세션·IL 및 impersonation 수준 검사, 요청별 시간/쿼터. High IL 동의창은 브로커가 검증한 **기존 대화형 사용자 토큰**을 DuplicateTokenEx로 복제한다. **Tokio 멀티스레드 워커 간 프로세스 토큰 경합을 막기 위해 전용 블로킹 워커 스레드(`spawn_blocking`)에서 먼저 `ImpersonateSelf(SecurityImpersonation)`로 스레드 전용 토큰을 생성하고 `OpenThreadToken`으로 연 뒤, 해당 스레드 토큰에만 `AdjustTokenPrivileges(SeTcbPrivilege)`를 호출해 `GetLastError() != ERROR_NOT_ALL_ASSIGNED`를 확인하고 `SetTokenInformation(TokenIntegrityLevel, High)` 및 `CreateProcessAsUserW`를 수행한 직후 RAII 가드로 즉시 `RevertToSelf()` 및 스레드 토큰 핸들 닫기를 수행한다(비동기 `.await` 경계를 넘어 스레드 가장 상태를 유지하지 않는다).** 복제된 사용자 토큰에 대해 INTERACTIVE SID, 원래 logon SID·SessionId·그룹, BA 비활성/부재와 `SeTcbPrivilege` 등 위험 특권 부재를 재검증한다. S4U Network 토큰은 업무 앱 실행 전용이다. 고정 서명 UI, 보호된 프로세스/스레드 DACL과 상속 제한 핸들, 사용자 쓰기 가능한 DLL/설정 배제. 브로커가 보관한 프로세스 핸들·PID·생성시각·세션·SID·32B nonce·요청 digest(경로·파일 해시·`argv_digest` 포함)·만료로 한 번만 응답 수락한다. Medium IL 메시지 주입·동일 SID 다른 PID/세션은 거부한다. 동의는 정책 검증 후에만 유효하고 취소·로그오프·시간 초과는 거부다.
- **요청 인자·대상 결속(End-to-End Binding)과 단기 `Grant` 소비.**
  1. **접수·검증(Broker → Agent → Server)**: 브로커는 `SUBMIT_APPROVAL` 수신 시 `args` 개수(`≤128`), NUL/제어문자 부재, 전체 명령줄 길이(`<30,000` UTF-16 코드 유닛), 서명 대상 사용자 인자 배열 `user_args`와 브로커가 실제 기동할 `(exec_image, exec_argv)`를 분리 정의해 검증한다: EXE는 `exec_image = target_image_path`, `exec_argv = user_args`이고, 지원하는 고정 MSI 설치 템플릿은 `user_args.is_empty()`임을 먼저 확인한 뒤 `exec_image = C:\Windows\System32\msiexec.exe`, `exec_argv = ["/i", staged_msi_path]`(접수 단계는 검증 대상 `msi_path` 기준)로 구성한다. 전체 명령줄 `full_cmdline = build_command_line(exec_image, exec_argv)`에 대해 `let parsed = CommandLineToArgvW(full_cmdline)` 기준 `parsed.len() == 1 + exec_argv.len() && parsed[0] == exec_image && parsed[1..] == exec_argv` 왕복 일치(EXE 무인자 `user_args=[]`와 빈 문자열 1개 `user_args=[""]` 정확 구별, MSI 고정 `/i` + 스테이징 경로 일치)를 먼저 검증하고 32B `argv_digest`(`argc=0` 무인자일 때도 `SHA-256(u32le(0))` 32B 고정)를 산출한다. 검증된 `ApprovalRequest`(`request_id`, `user_sid`, `file_sha256`, `template_id`, `reason`, `action`, `evidence`[`final_path`, `volume_file_id`, `full_sha256` 포함], `args[]`, `argv_digest`, `requested_duration_seconds`, `revision`)는 `Internal.v2`(`SubmitApproval`)를 거쳐 mTLS `AgentGateway.RequestApproval`로 전송된다. 서버는 수신 즉시 `args`로부터 `argv_digest`를 독립 재계산해 불일치 시 거부하고, `approval_facts`에 원문 `args_json`·`argv_digest`·`target_path`·`evidence`를 불변 revision으로 저장한다.
  2. **미리보기·서명(Server Preview → Decision → `Grant`)**: 관리자 `preview`와 `decision.input_digest`는 `(approval_id, rev, host, requester_sid, action, full_sha256, target_volume_file_id, target_path, argv_digest, template_id, flow, max_duration_seconds, require_staging, max_uses, exp, policy_digest)` 전체를 결속한다. 단기 `Grant` 승인 시 관리자가 요청 인자를 임의로 개조할 수 없으며(다른 인자가 필요하면 반려 후 재신청), 서명 워커는 커밋된 불변 입력으로 `nal.m2.Grant`(`PayloadType::GRANT=2`)를 단 한 번 서명한다.
  3. **단말 등록·집행(Agent → Broker `RUN_GRANT`)**: 단기 상승은 **이미 해당 템플릿 토큰으로 OS 실행이 가능한 파일에만** `GRANT`를 발행한다. 브로커는 서명 검증 및 로컬 대기 요청(`request_id`, `user_sid`, `full_sha256`, `argv_digest`, `template_id`) 대조 후 `grants.sqlite`에 최초 1회 등록한다. 사용자가 재클릭/`run-grant`를 호출하면 번들·WDAC·AppLocker 편집 없이 (a) `grant.host == local_host_id` 및 `caller.sid == grant.user_sid`, (b) 호출자 권한으로 연 원본 핸들의 정규 경로 `== grant.target_path` 및 `target_volume_file_id` 일치(결정 후 파일 ID 교체 시 거부), (c) 잠긴 스테이징 사본(`ACL-EXEC-3`)의 재산출 `full_sha256 == grant.full_sha256`, (d) 실행 요청 `args`의 왕복 일치 및 재산출 `runtime_argv_digest == grant.argv_digest`(인자 1개라도 다르거나 추가·누락되면 차감 전 즉시 거부), (e) `nbf <= now < exp`, 활성 `BundleV2`의 `raw_envelope_digest == grant.policy_digest` 및 명시 `Deny` 부재, (f) `grant.flow`에 따른 High IL 대화형 동의(`CONSENT`/`JUSTIFICATION`) 통과를 모두 확인한 뒤, 보호 DB에서 사용 횟수를 `BEGIN IMMEDIATE`로 원자 차감·FULL 내구 커밋하고 실행(`max_duration_seconds` 상한은 Job Object/타이머로 강제)한다. 차감 커밋 이후의 프로세스 시작 실패/중단은 사용 1회를 소비한다. 한 ID의 동시 요청 중 허용 수 초과 금지. 사용자 재클릭 전 자동 실행 금지. OS 천장 확대가 필요하면 별도 diff와 PolicyPublisher 결재를 거쳐 새 버전을 적용한 후 Grant를 발급한다. 상승 전용 추가 허용은 AppLocker의 검증된 NAL_ELEVATED_SID만 대상으로 삼고, 다른 경로/해시/Everyone 기본 허용과 겹쳐 직접 실행이 열리면 확대 발행을 거부한다.
- 실행 정책 승격은 정확 해시 또는 서명자+지원 속성, 대상 SID·링·영구/만료, 브로커 상승 시 `ElevationSpec`(`flow`, `template_id`, `max_duration_seconds`, `require_staging=true`) 및 서명 인자 조건을 명시한다. 한 클릭은 화면에 표시된 불변 preview digest와 동일한 결정만 승인한다. 범위를 바꾸면 diff와 자격 검사를 다시 수행한다. 승인용 task queue에서 OS 배포 호출 횟수 0을 검사한다.

|상승 전용 fixture|신청 전|유효 1회 Grant|소진/만료|
|---|---|---|---|
|요청 SID 직접 실행 / 다른 SID 직접 실행|차단 / 차단|차단 / 차단|차단 / 차단|
|요청 SID 브로커(일치 인자 / 변조 인자) / 다른 SID 브로커|거부 / 거부|동의(`grant.flow`) 후 일치 인자만 1회 허용, 변조 인자 거부 / 거부|거부 / 거부|
|기존 일반 허용 파일 직접 실행|기존 허용|기존 허용|기존 허용|

## 6. NTFS 권한과 회수 계약

**대상과 권리.** 고정 로컬 NTFS 볼륨·128비트 파일 ID·생성 식별자에 결속한 업무 루트만 등록한다. 보호 경로에는 볼륨 루트·Windows·Program Files·ProgramData/NAL·부팅/복구·서비스·스테이징·실행파일 로드 경로 및 재귀 조상을 포함한다. UNC·ADS·장치 경로·타 볼륨·상대 탈출·별칭으로 접근한 동일 보호 ID도 거부한다. Self는 단일 파일/폴더에 OI=CI=0인 ACE를 기록한다. Tree는 검증된 기존 객체마다 한 번씩 기록하고 새 일반 자식은 생성 시점에 OI|CI를 상속한다. 기존 자식 변경과 신규 자식 상속을 별도로 검증한다. 보호 자식은 소유자와 무관하게 전체 서브트리를 건너뛴다.

Read=0x00120089, ReadExecute=0x001200A9, Write=0x0012019F, Modify=0x001301BF, 폴더 전용 AppendCreate=0x00100006으로 파일/디렉터리별 정규화한다. 대상 폴더 자체의 Modify에서는 DELETE(0x10000)를 제거한 `0x001201BF`만 허용한다. **특히 `Tree + Modify` 적용 시 대상 루트 폴더에 `(flags=OI|CI)`와 `(flags=OI|CI|IO, DELETE)` 두 개의 상속 ACE를 동시에 두면 신규 생성 자식 파일에서 둘 다 `flags=INHERITED_ACE(0x10)`로 풀려 동일 SID 중복 ACE 생성 및 원장 `contribution` PK 충돌을 일으키므로, 대상 루트 폴더에는 반드시 자체 적용용 `(flags=0x00, mask=0x001201BF [DELETE 제외])`와 하위 상속 전용 `(flags=OI|CI|IO [0x0B], mask=0x001301BF [전체 Modify])` 쌍으로 분리 기록한다(기존 방문 하위 폴더에는 `(flags=OI|CI [0x03], mask=0x001301BF)`, 기존 방문 하위 파일에는 `(flags=0x00, mask=0x001301BF)` 단일 ACE 기록). 이로써 모든 신규 상속 자식에는 단일 상속 ACE만 생성되며, 원장 재합성 시 동일 `(k, sid, flags)`에 걸친 복수 기여분은 `mask` 비트 합집합(OR)으로 정규화한다.** 모든 사용자 프리셋에서 DELETE_CHILD, WRITE_DAC, WRITE_OWNER, SACL, Full Control은 제외하고 custom의 미지 비트는 422로 거부한다. 부모의 기존 DELETE_CHILD 등 별도 권리도 미리 계산한다. Self에서 생성 핸들로 쓴 파일은 닫은 뒤 자식에 별도 권리가 없으면 수정 재열기가 거부된다.

**같은 핸들로 읽기·쓰기.** 이름 기반 SetNamedSecurityInfoW뿐 아니라 핸들 기반 SetSecurityInfo도 상속 ACE가 있으면 기존 자식에 자동 전파할 수 있다. 둘 다 관리 DACL 쓰기에 사용하지 않는다. 부모 핸들을 RootDirectory로 한 NtCreateFile에서 한 구성요소씩 FILE_OPEN_REPARSE_POINT(Win32 FILE_FLAG_OPEN_REPARSE_POINT 대응)로 열고 태그·device/volume·ID·링크 수를 읽는다. 정션/심볼릭 링크/마운트/기타 reparse 및 다중 하드링크 파일은 건너뛰고 보고한다. 이름 열거는 표시용으로만 사용한다. 검사·변경이 끝날 때까지 조상과 대상 핸들의 FILE_SHARE_DELETE는 제외하고 정상 업무 read/write 공유는 허용한다. dwShareMode=0 독점 잠금에 전파 억제를 의존하지 않는다. 호환되지 않는 기존 핸들은 bounded retry 후 Busy로 표시한다. 경로 재열기로 우회하지 않는다. 현재와 변경 직전·후 신원/링크 수를 확인한다. 확인 사이의 경합을 링크 수 두 번 조회만으로 배제할 수 없다. 별칭 생성·교체·트리 밖 이동을 통제할 수 없으면 그 객체에 대한 DACL 쓰기를 생략하고 managed_only는 Conflict, strict는 사전 거부로 처리한다. read/write 공유를 유지한 채 100/250/500ms 후에도 공유 위반이면 Busy를 원장에 남긴다. [Windows의 ACE 전파 조건](https://learn.microsoft.com/en-us/windows/win32/api/aclapi/nf-aclapi-setsecurityinfo)

검증 핸들로 NtQuerySecurityObject한 뒤 관리 ACE만 canonical 위치에 삽입한 self-relative SD를 NtSetSecurityObject(DACL_SECURITY_INFORMATION)로 단일 객체에 기록하고 재조회한다. 기존 ACE·상속 플래그·SE_DACL_AUTO_INHERITED·SE_DACL_PROTECTED·소유자 보존. 보호 자식은 subtree 경계로 제외한다. NULL DACL·지원하지 않는 ACE·비정규 DACL은 자동 변환하지 않는다. 이 경로가 양 OS에서 미방문 자식의 기존 SD를 건드리지 않는지 §8의 선행 실험으로 확인한다.

**회수 범위 선택.** 루트 등록 시 관리자가 소유·보안 작성자를 고정하고 영구 기준 DACL에 SYSTEM 관리 권한 및 상속 가능한 OWNER RIGHTS(S-1-3-4, RC|SYNCHRONIZE=0x00120000)를 넣는다. 일반 생성 시 자식 소유자의 암묵적 WRITE_DAC를 억제하며, CREATOR OWNER·별도 그룹 ACE나 특권에 의한 명시 권한은 별도로 계산한다. 이 기준 ACE를 마지막 Grant 회수 때 제거하면 소유자 권한이 되살아나므로 유지한다. 등록 전 기존 SD는 별도로 보존하고 루트 해제는 별도 관리자 작업으로 처리한다. [Windows OWNER RIGHTS 의미](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers)

|요청 범위|신규 자식과 부여 조건|회수 판정|
|---|---|---|
|strict|관리 소유의 고정 객체, 배타적 보안 작성자, 경계 밖 이동·링크·임의 보호 SD 생성을 막는 환경만 허용한다. 사용자가 자유롭게 NTFS 자식을 생성할 수 있는 일반 폴더는 이 전제를 만족하지 않는다.|기존 권리는 보존하고 모든 대상에서 해당 기여 제거를 확인해야 완료. 전제를 만족하지 않으면 적용 전 422 BlockedUnmanagedAclWriter.|
|managed_only|사용자가 제외를 명시 수락한 업무 트리에서 Tree+Modify를 지원한다. 일반 상속 자식은 즉시 팀 접근이 가능하다. 통지와 전체 재스캔에서 부모 기준과 객체 신원·출처를 확인하여 원장에 등록한다.|상속된 OW와 정상 생성 이력이 확인된 자식에서만 회수한다. 명시적 보호 SD, 불명 소유·이동·링크·누락 이력은 Conflict/Excluded. 보호 자식 인수는 금지한다.|

상속 가능한 Grant는 이동 가능한 파일에 잔존할 수 있다. 부분 모드도 외부 객체에 대한 직접 변경은 금지하며, 외부 이동 등으로 증명할 수 없는 잔여분은 미회수로 표시한다. 신규 자식의 최초 SD에 이미 들어 있는 상속 Grant를 base_sd에 복사하지 않는다. 부모의 grant 없는 기준 ACL과 생성 시점 활성 기여, 상속 플래그를 재현해 최초 SD와 일치할 때만 원본/기여를 분리한다. 불일치하면 기존 권리를 추측해 삭제하지 않는다. 회수는 먼저 부모에서 해당 상속 원천을 닫고 자식·생성 통지 큐를 재검사한다. 열린 핸들이나 다른 Grant로 계속 생성될 수 있으면 재검사 경계를 기록하고 완전 회수를 보류한다.

**저널.** 보호된 SQLite에 object(volume,id,birth,base_sd,owner,control), contribution(object,grant_id,revision,sid,mask,flags), mutation(id,object,old_digest,desired_sd,new_digest,phase,scan_cursor)를 저장한다. 객체당 직렬화하고 원래 ACE와 활성 grant 집합의 `(sid, flags)`별 비트 합집합(OR)으로 다음 DACL을 계산한다. (1) Prepared 및 전후 이미지·활성집합 변경을 FULL 동기 커밋 (2) old 재확인 후 같은 핸들로 쓰기 (3) 재조회와 권리 확인 후 Applied. 재시작에서 old면 재시도, new면 완료, 기타는 Conflict. DB 공간/기록 실패면 다음 쓰기 중지. 외부 보안 작성자와 NTFS CAS가 불가능하므로 관리자가 외부 편집을 시작할 때 조정기를 보류한다.

만료·취소·범위 축소는 새 부여 중단 → 해당 grant만 제외한 재합성 → 잔여 스캔 → 새 핸들의 AccessCheck와 실제 I/O 결과 확인 순이다. 겹치는 grant와 기존 그룹 권리를 보존한다. 외부 편집은 유일하게 식별 가능한 관리 기여분만 제거하고 같은 ACE에 섞였거나 ID 재사용/이동/owner 변경이면 Conflict로 남긴다. 백업 DACL 일괄 복원 금지. 온라인·오프라인 타이머와 서비스 시작 시 연체 회수, heartbeat 및 `acl_status.counts` 구조화 보고에 **(1) 기여 제거 및 새 핸들 실제 I/O 거부가 확인된 건수, (2) 회수 전부터 계속 열린 기존 핸들 고지 건수, (3) `SE_DACL_PROTECTED` 등 보호 자식 제외 건수, (4) 중첩된 타 Grant·기존 보안 그룹 권리로 유지되는 접근 건수, (5) 충돌·미회수 건수** 및 다음 재시도 시각을 분리 기록한다.

**실행 통제 연계.** ACL-EXEC-1은 쓰기/삭제권과 사용자 정의 Path Allow의 동일·조상·자손 교집합을 422 처리한다. ACL-EXEC-2는 생성된 기본 OS 경로의 쓰기 예외와 WDAC 옵션 18 미설정을 강제한다. 실효 예외 배포 확인 → ACL 쓰기 순, 제거는 쓰기 회수 확인 후 경로 허용 순이다. ACL-EXEC-3은 호출자 토큰으로 조상까지 쓰기/교체 가능성을 검사하고 Elevate/Drop 시 보호 사본에 잠금 핸들에서 복사·해시/서명 재검증한다. ACL-EXEC-4는 보호된 작업 디렉터리·정화한 환경·System32 선호·UMCI DLL 및 템플릿 자식 제한을 적용한다. 이동식 데이터 경로의 DLL/플러그인 로드를 제한할 수 없는 업무 앱은 상승 승격을 보류한다.

## 7. 관리 웹·저장소·인증 계약

107의 관리 TLS :9443을 관리망 주소에 명시 바인딩하고 동일 출처로 UI/API를 제공한다. :8443 단말 mTLS와 분리한다. 106 DC에 대해 CA·호스트명 검증 LDAPS, ldap3::ldap_escape로 필터 값을 escape한 사용자 검색 → DN으로 비어 있지 않은 암호 일회 bind → SID 조회. userAccountControl의 ACCOUNTDISABLE과 계산된 잠금 상태 확인, 암호 zeroize·로그 제외, IP/계정 rate limit. directory.rs에서 memberOf 전이 폐쇄(방문 집합·순환/한도), primaryGroupID로 도메인 SID+RID 구성 후 그 그룹의 조상 포함, 보안 그룹 SID를 매핑한다. 세대별 전체 동기 성공 후 atomic swap, 삭제/비활성 계정·역할 제거 즉시 세션 폐기, 오래된 동기·불완전 탐색에서는 특권 요청 거부. OIDC 없는 4노드로 운영한다.

서버 보관 난수 세션의 해시만 DB에 저장, 로그인·권한변경 시 회전, idle 15분/절대 8시간, logout 폐기. __Host-nal_session Secure HttpOnly SameSite=Strict Path=/, CSRF token+정확 Origin·Sec-Fetch-Site 확인. 템플릿 escape·CSP self·바인드 SQL·이벤트 구독마다 행/링 인가. Viewer/Auditor 읽기, Approver 범위 내 단기/단일 해시, AclAdmin 관리 업무 루트, PolicyPublisher 광역 게시자·Enforce diff 승인. ACL 민감 변경에는 AclAdmin+Publisher, 운영 환경 Enforce에는 요청자 외 별도 발행자. 승인 API/CLI/재시도/승격 모두 정규 SID actor != requester 검사, 호스트·링 범위 또한 재검사한다. 이전 로컬 운영 자격으로 웹 세션을 우회하여 사용자 결재를 승인할 수 없다.

002_m2.sql은 온라인 백업을 만든 후 foreign_keys ON, 단일 migration 트랜잭션으로 기존 001의 approvals/policies/audit_events를 보존한다. 기존 approval에 v2 evidence가 없으면 조회만 허용하고 재신청한다. 버전 allocator의 상한은 SQLite signed INTEGER에 맞추고 정상·복구 쌍을 예약할 수 없으면 발행을 거부한다. 다음은 결정·서명 발행의 핵심 DDL이다.

```sql
CREATE TABLE decision (
 approval_id TEXT PRIMARY KEY REFERENCES approvals(id), requester_sid TEXT NOT NULL,
 actor_sid TEXT NOT NULL CHECK(actor_sid<>requester_sid), revision INTEGER NOT NULL,
 scope_json TEXT NOT NULL, input_digest BLOB NOT NULL, decided_at INTEGER NOT NULL);
CREATE TABLE operation (
 actor TEXT NOT NULL, idem TEXT NOT NULL, body_hash BLOB NOT NULL, result_id TEXT NOT NULL,
 PRIMARY KEY(actor,idem));
CREATE TABLE publish_job (
 version INTEGER PRIMARY KEY, approval_id TEXT REFERENCES decision(approval_id),
 input_hash BLOB NOT NULL, immutable_input BLOB NOT NULL, state TEXT NOT NULL, envelope BLOB);
CREATE TABLE signed_grant (
 id TEXT PRIMARY KEY, approval_id TEXT UNIQUE NOT NULL REFERENCES decision(approval_id),
 host TEXT NOT NULL REFERENCES hosts(id), immutable_input BLOB NOT NULL, envelope BLOB, state TEXT NOT NULL);
CREATE TABLE apply_receipt (
 host TEXT NOT NULL REFERENCES hosts(id), version INTEGER NOT NULL, layer TEXT NOT NULL,
 observed BLOB NOT NULL, state TEXT NOT NULL, PRIMARY KEY(host,version,layer));
CREATE INDEX approval_queue ON approvals(state,id);
CREATE TABLE admin_audit_log (
 seq INTEGER PRIMARY KEY, event BLOB NOT NULL, prev_hash BLOB NOT NULL, hash BLOB NOT NULL);
```

함께 추가할 관계는 `approval_facts(approval_id PK, rev, action, target_path, args_json, argv_digest, template_id, evidence, scope, created, exp)`, `role_binding(group_sid,role,ring 복합 PK)`, `group_edge(generation,member_sid,group_sid 복합 PK)`, `admin_session(token_hash PK,sid,csrf_hash,idle_exp,exp)`, `discovery(host,full_hash,kind,last_seen 복합 조회 인덱스)`, `acl_status(host,rule_id,revision,counts,conflict_cursor)`다. WAL, 단일 writer 큐 + 최대 8 read-only reader, busy_timeout·제한된 페이지·체크포인트 지연 감시. 서명·컴파일을 DB 잠금 밖의 재시도 작업으로 분리한다.

|REST /api/v2|요청 → 응답 및 권한|
|---|---|
|POST auth/login, auth/logout; GET me|계정·암호 → 쿠키/CSRF 및 역할·링; logout 폐기|
|GET approvals, hosts, discovery, events, principals, acl-status|cursor/limit≤100/허용 링 필터 → items(결재 행은 `target_path`, `args[]`, `argv_digest`, `template_id`, `msi_has_custom_actions` 포함),next_cursor,as_of; SSE stream은 revision 힌트와 재조회 지원|
|POST approvals/{id}/preview|action=grant/promote/acl/reject, selector=hash/signer_attrs, SID·기간·scope·`flow`(`ElevationFlowV2`)·`max_duration_seconds` → `preview_digest`(원본 `evidence`·`target_path`·`target_volume_file_id`·`argv_digest`·`template_id`·`flow`·활성 `policy_digest` 결속),impact,layer_diff,warnings[](`.msi` Custom Action UMCI 안내 포함),unsupported[]|
|POST approvals/{id}/decision|preview_digest,decision,reason + If-Match revision, Idempotency-Key → 202 {id,state,revision,job_id}; 기존 동일 요청은 같은 결과|
|POST policies/preview, policies/publish, acl-grants/revoke, rings/{id}/enforce|불변 input/대상 세대 → diff, 발행/회수 job 또는 오류; publish에도 동일 revision·멱등키·분리 승인|
|GET jobs/{id}, admin-audit|상태·버전·호스트별 실효 ACK·충돌 목록, 감사자는 추적 ID로 연결|

인증 실패 401, 자기 승인·범위/CSRF 403, 멱등키 내용 충돌/중복 결정 409, 오래된 If-Match 412, 표현 불가/위험 ACL/암묵적 `ElevationFlowV2(0)`/단기 Grant 인자 개조 시도 422. 동일 트랜잭션에서 Pending revision CAS, decision·감사·idempotency·예약 버전 또는 `signed_grant.immutable_input`(`nal.m2.Grant` 직렬화 원문)을 기록한다. publish 버전 allocator는 기존 policies와 예약 복구 버전까지 고려한다. worker는 불변 입력으로 서명한 **최초 커밋 bytes**만 전송하고 재시작 시 같은 job을 재개한다. Signed → Delivered → Applied/Partial/Failed, Reject/Expired는 terminal. 호스트 ACK 전 승인 화면에 적용 성공을 표시하지 않는다. 감사 체인은 actor SID·요청/범위·`argv_digest`·diff digest·버전·실효 결과를 연결하고 별도 보호 저장소에 주기적으로 head를 고정한다.

콘솔은 호스트 상태, 결재함, 실행 규칙/계층 diff, ACL 편집/회수, 디스커버리·감사 이벤트, AD 동기·역할 화면을 제공한다. 결재함에서 기본 1회(요청된 정확 인자 `args`·`argv_digest` 및 대상 파일 ID 결속)와 향후 버전까지 허용하는 승격을 명확히 구별한다. SQLite 시험은 107(2GiB), 100만 이벤트, 20 동시 열람자, 목록 100행·동시 서명/heartbeat, cold/warm 각각 10분. 목록 p95 ≤250ms, heartbeat 누락 0, 정상 LAN 단기 승인→서명 p95 ≤2초를 합격 기준으로 측정한다. p50/p95/p99·RSS·WAL 크기·쿼리 계획과 단말 트레이 idle/peak working set을 기록한다.

## 8. 병렬 구현과 인수 기록

|단계|선행·작업 단위|완료 판정|
|---|---|---|
|M2-0 기준선|여섯 태그/commit·빌드·DB 백업, 106 LDAPS·107 Linux·108 Win11·109 Win10 capability 기록|기존 감사·CLI·S4U/Low IL 회귀, lab에서만 사용하는 테스트 ID 준비|
|M2-1 계약/실험|0 → common wire(`ElevationSpec`·`ApprovalRequest.args`·`RecoveryManifest` 포함)·SQL·예제, winbase NTFS 전파와 토큰·로컬 GPO 실험|T01~04·T10~12·T23 및 양 게스트 GPO 쓰기/삭제/Audit 복구·`Tree+Modify` 루트 2-ACE 분리 선행 fixture 양 OS 통과, 지원 표현·소유권 범위 표와 계약 태그 고정|
|M2-2 실행|1 → compiler, agent WDAC/AppLocker, 복구 도구|T04~06·T24 및 복구 dry run, 정상/복구 산출물(`Artifact.sha256` vs `.cip` 해시 분리·`<CiSigners>` 검증) 재현|
|M2-3 사용자|1 → winbase IPC, broker·UI·MSI|T07~09·T16, 모의 gateway로 인자 결속 결재·동의창 스레드 토큰 격리·MSI Custom Action 안내 전 구간|
|M2-4 파일 권한|1 → win-acl/agent 저널|T10~15, 동일 핸들·루트/하위 ACE 분리·중단 복구·외부 기준 객체 보존|
|M2-5 중앙|1 → gateway/SQL·웹 병렬, 공통 권한 서비스|T17~21, 이전 DB·인자 결속 서명·서명 중단 회귀|
|M2-6 감사 통합|2+3+4+5 → 고정 태그 재빌드·실제 RDP|모든 감사 가능 사례 증거, 정상 종료 vzdump 복원 및 비상 키트 사전 검증|
|M2-7 강제 카나리|6 → 108 한 대 검증/복구 후 109 반복|T01~26 기대 결과와 양 OS 독립 복구·새 로그온·재부팅 결과 일치 시에만 링 확대|

각 사례에서 UTC·OS 빌드/에디션·6개 커밋·사용자 SID·request ID·번들 버전·산출물 digest·기대/실제·재현 단계·판정을 보존한다. GUI는 예약 작업 결과로 대체하지 않고 두 RDP 세션 각각의 실제 화면을 남긴다. 단말의 policy readback·CI/AppLocker 이벤트·중앙 ACK가 불일치하면 완료 처리하지 않는다.

|ID|조작과 판정 증거|
|---|---|
|T01|구/신 agent×broker 네 조합. v1 유지, 우회 v2 미수락, usage/대상/시간 오류 거부, 첫 v2 뒤 v1 거부|
|T02|Prepared에서 재시작, 동일 bytes만 재개. 낮은 버전·동버전 다른 digest 거부. Applied 재수신은 side effect 0|
|T03|외부 64KiB와 내부 body 4MiB+1KiB와 직렬화 봉투 4MiB를 독립 fixture로 각각 상한−1/상한/상한+1, 큰 봉투·잘린 prefix·timeout. 이전 정책 digest 유지, 이벤트 배치 ACK 재개|
|T04|서명/무서명 동일 제품명, 다른 발행자·다른 리프·폐기 불명·버전 경계. V-1 및 SID별 unsigned 422, 기기 속성 Deny만 무서명 테스트 PE 차단|
|T05|기본 Everyone으로 testuser1 RDP 로그온·Explorer·트레이 시작, 쓰기 예외 적용. SSH/QGA/RDP·업무 런타임 DLL·업데이트·재부팅 생존|
|T06|CLM 상태에 서비스 재시작, 서명된 고정 컴파일 단계와 네이티브 적용을 거쳐 새 정책 배포. CI 3076/3077, AppLocker EXE 8003/8004에서 audit/block과 정책 버전 확인. 각 OS에서 두 서비스 정지 상태 복구 연습 후 실효 정책 readback과 새 대화형 로그온 결과를 함께 기록|
|T07|Win10 기본/Win11 추가 옵션, 서명 EXE·내장 Custom Action 포함/미포함 MSI(UMCI 사전 안내 표시 확인)·MSC·비PE·한글 경로·폴더/드라이브 배경의 정보 복사/신청. 원본 교체는 새 확인|
|T08|실제 두 RDP 사용자에서 토스트→신청→반려/사유→재신청. 다른 세션 열람 0, Watch 단절 뒤 본인 결정 복원, CLI stdout·종료값 동일|
|T09|**동일 파일·동일 `template_id`에 서로 다른 `ElevationFlowV2`(`AUTO`, `CONSENT`, `JUSTIFICATION`, `APPROVAL`)를 서명한 `BundleV2` 봉투들과 `flow=0(UNSPECIFIED)` 누락 봉투(즉시 거부)를 대조해 일반 `elevate`와 `run-grant` 각각의 허용/거부 조건 및 양 OS 무인자(`args=[]`) `AUTO` 정상 상승과 `args=[""]` 구별을 검증.** 두 세션 동시 동의창 요청에서 스레드 토큰 격리(`ImpersonateSelf`→`SeTcbPrivilege`→`RevertToSelf`) 무경합, 동의창 취소·만료·다른 PID/세션 거부, 브로커 로그와 4689 기준 0x13003/0x21000 및 토큰 그룹·IL로 상승/하강 확인|
|T10|Self에서 열린 업무 파일과 폴더 DACL만 변경. 공유 가능 기존 핸들은 정상 처리, 충돌만 Busy, 미방문 자식 SD 동일|
|T11|Tree에서 대상 루트 2-ACE 분리(`flags=0, 0x001201BF` + `flags=0x0B, 0x001301BF`) 및 기존 깊은 자식·신규 생성 자식의 단일 상속 ACE 반영(`contribution` PK 충돌 0건). OW가 적용된 정상 상속과 불명 소유·보호 subtree 제외를 대조, 해당 객체까지 strict 회수 요청 422, 새 핸들로 실효 권리 검사|
|T12|별칭·정션·심볼릭 링크·하드링크·이동 가능 및 교체된 ID 거부, 외부 sentinel·보호 자식 owner/DACL byte 동일. **회수 완료 증거에 (1) 새 핸들의 실제 읽기/쓰기 I/O 거부, (2) 계속 열린 기존 핸들 상태, (3) 보호 자식 제외 건수, (4) 겹치는 다른 권한 유지를 각각 별도 결과 필드로 기록**|
|T13|같은 SID 같은 비트의 두 기여분과 기존 그룹 Allow. `(k, sid, flags)` 비트 OR 정규화, 한 grant 만료 후 다른 근거 유지, 마지막 만료 후 관리 기여만 제거|
|T14|Prepared 쓰기 전/후 강제 종료, 외부 합법 ACE 추가, 오프라인 만료·재부팅. 재개/Conflict와 남은 열린 핸들 구분|
|T15|보호 경로와 path allow 교집합 양측 422. 쓰기 폴더의 미승인 EXE 차단, 승인 파일은 스테이징에서만 실행하고 동반 DLL 미로드|
|T16|동일 사용자 다른 프로세스·가짜 서비스·메타데이터 조작·rate limit, 대화형 nonce 재전송·Medium IL UI 조작 거부|
|T17|빈 암호·잠긴/비활성 계정·필터 특수문자·인증서 이름 불일치 거부. 106 LDAPS 중첩/primary 그룹의 상위 역할 그룹 사용자 107 로그인·그룹 제거·동기 실패, 직접 API/CLI 자기승인과 타 링 열람, CSRF·Auditor 발행 거부|
|T18|**양 OS(`108`·`109`)에서 인자가 있는 상승 요청 접수 → `ApprovalRequest.args`/`argv_digest` → 서버 `approval_facts`·웹 `preview` → 서명 `Grant`까지 인자 보존 검증: 인자 1개만 변조한 `run-grant`는 차감 전 즉시 거부(`argv_digest` 불일치), 승인된 정확 인자 `run-grant`는 1회 정상 실행, 이후 재실행은 소진 거부(추가 사용 0); 추가로 양 OS에서 무인자(`user_args=[]`) EXE `Grant` 정상 1회 실행 및 무인자 `Grant`에 빈 문자열 1개(`user_args=[""]`)를 넣은 `run-grant`의 차감 전 거부(`argv_digest` 불일치), 그리고 승인된 MSI 무인자(`user_args=[]`, `exec_argv=["/i", staged_msi_path]`) 설치 성공과 MSI 요청에 임의 사용자 옵션을 추가한 경우의 차감 전 거부를 확인한다.** 일회 승인에 OS digest 불변, §5 직접/다른 SID/횟수 행렬, 동시 두 요청 및 차감 후 종료에도 추가 사용 0. Everyone 경로 또는 게시자 허용과 겹치는 상승 전용 신규 해시 diff는 422|
|T19|해시 vs 게시자+속성, 영구 vs 만료, Self vs Tree, 내장 Custom Action 포함 `.msi`의 `preview` UMCI 안내 표시, 결정·호스트 실효까지 연결. 승인 후 파일 ID(`target_volume_file_id`) 교체 거부|
|T20|동시 승인과 서명 작업 중 서버 종료. 결정/작업/발행 버전 하나, 불변 `immutable_input` 재개, SSE 재조회. 감사 사본 변조 시 최초 불일치 seq 검출|
|T21|§7 고정 부하·캐시 조건에서 목록 p95·승인 지연·heartbeat·RSS 실측. 목표 미달은 쿼리/풀 조정 후 같은 조건 재측정|
|T22|네트워크만 끊으면 정책 유지. **108과 109 각각에서 `NalAgent`·`NalBroker` 두 서비스를 모두 정지한 상태로 독립 복구(`nal-recover.exe`, PowerShell 프로세스 0개)를 실행해 더 높은 Audit `.cip` 및 AppLocker Audit 적용 → 재부팅 → 복구 후 실효 CI/AppLocker 정책 readback·회복 영수증 확인 → 표준 사용자(`testuser1`) 새 대화형 RDP 로그온·업무 실행·감사 로그·복구 소요 시간을 각 OS별 성공 증거로 기록**|
|T23|M2-1에서 같은 부모 아래 감시용 미방문 일반·보호 자식의 전후 SD를 바이트 비교한다. `Tree+Modify` 루트 2-ACE 분리 하에 정상 생성 `mkdir a\b`와 즉시 팀 저장(단일 상속 ACE), 새 핸들 WRITE_DAC 거부, 보호 SD 지정 생성과 이동·링크 경합에서 strict 사전 거부/부분 모드 미회수 표시를 구별하고, **회수 후 (1) 새 핸들 실제 I/O 거부, (2) 계속 열린 기존 핸들, (3) 보호 자식 제외, (4) 중첩된 타 권한을 각각 분리된 판정 결과로 남긴다**|
|T24|Linux 웹에서 새 게시자 규칙을 발행한다. **`Artifact.sha256`(정규 XML 바이트)과 `RecoveryManifest.cip_bindings`(정상 `V`·비상 `V+1` `.cip` 바이너리 SHA-256·PolicyID·VersionEx) 분리 결속을 검증하고, 두 빌드(`108`·`109`)에서 실제 `ConvertFrom-CIPolicy`로 UMCI `AllowedSigner`·`DeniedSigner` 각각의 생성 Signer ID와 `<CiSigners>` 포함 규칙을 교차 검증한다.** 동일 setup.exe 이름·다른 제품 fixture로 복수 속성 422, 단일 속성과 버전 상·하한을 확인한다|
|T25|관리자 그룹 중첩과 직접 멤버를 분리해 인벤토리를 저장한다. Domain·로컬 승인 운영자와 복구 경로를 유지하면서 지정된 비인가 로컬 멤버를 제거한다. 재로그온 후 표준 사용자 토큰과 EPM 종료 후 그룹 불변을 검사한다.|
|T26|구 DB 복제본에서 마이그레이션·재시작 후 기존 CLI의 출력·종료값, 이전 정책 digest와 미결 결재 조회를 대조한다. 6개 독립 checkout에서 dev-link on/off, tag 빌드, MSI 설치·업그레이드·제거 후 verb와 작업 등록을 확인한다.|

## 9. 구현자가 공유할 세부 계약

**권한과 상태.** 단기 승인 처리 중 현재 OS 정책 밖이면 409 `RequiresPolicyPublication`과 별도 승격 preview 링크를 반환한다. 결재가 자동으로 정책 발행 작업을 만들지 않는다. 영구 승격한 범위는 후속 Grant 만료와 독립적으로 유효하다. 요청자가 승인 전에 확인한 preview에는 해당 사실, 직접 실행 범위, 사용자·그룹·링, 상승 절차(`ElevationFlowV2`), 요청 인자(`args`·`argv_digest`), `.msi` 내장 Custom Action 경고(해당 시), 실효 시점이 들어간다. M2에서는 `NAL-Supp-Grants`를 만들지 않는다. 이전 실험 링에 임시 해시가 남았다면 출처·만료를 인벤토리로 읽고, 만료된 기여만 다음 **별도 승인된 정책 정리 버전**에서 제거한다. 같은 해시의 영구 규칙은 남긴다. 초기 출처가 불명인 해시는 검토 전 자동 승격·삭제하지 않는다.

**CLI와 설치.** 기존 `nal-run check/elevate/drop`의 인자·stdout·stderr·종료 코드는 v0.1.1 golden과 비교한다. 추가 명령은 아래 계약을 따른다. GUI는 windows 서브시스템의 별도 실행 파일이며, WiX 설치기가 머신 verb·세션별 트레이 시작·AUMID와 SYSTEM 작업 `\NAL\BootHealthGuard`를 등록한다.

|명령|결과|
|---|---|
|`nal-run inspect <path> --json`|호출자 권한으로 수집한 FileEvidence(`.msi` 내장 Custom Action 요약 포함), 성공 0|
|`nal-run request <path> --kind elevate\|drop --template <id> --reason <text> [--ttl <seconds>] [-- args...]`|검증된 `args`와 32B `argv_digest`를 결속한 접수 ID 및 pending/offline 반환, 성공 0. ACL 요청은 `--kind acl --scope self\|tree --rights <preset> --ttl <seconds> --coverage strict\|managed_only` 필수(인자 전달 금지)|
|`nal-run run-grant <id> <path> -- [args...]`|사용자가 다시 실행할 때 현재 증거·대상 파일 ID·정확 인자(`argv_digest`)·템플릿·정책 digest·동의 절차(`grant.flow`)·사용 가능 횟수 재검사, 성공 PID/0, 인자/대상/정책 거부 2|
|`nal-tray --inspect "%1"`, `--gui-request-acl "%V."`, `--consent`|탐색기 파일 정보, 배경 폴더 신청, 브로커가 스레드 토큰 격리로 시작한 일회성 High IL 동의 UI|
|`nal-admin approvals decide <id> --action grant\|promote\|acl\|reject --revision <n> --preview <digest> --idem <uuid>`|AD 인증한 동일 사용자로 §7 결정 서비스 호출, 같은 HTTP 상태·사유를 출력. 레거시 운영자 경로로 결정 불가|

**전송 규격.** Internal.v1의 JSON+hex 왕복과 Broker.v1의 기존 protobuf를 유지한다. Internal.v2는 `\\.\pipe\NAL.Internal.v2`에만 연결한다. feature 번호 1=내부 v2, 2=Grant 선차감, 3=계층별 모드, 4=ACL 원장, 5=검증된 Tree 상속, 6=로컬 GPO 복구, 7=동적 CIP이다. 대상별 적용에 필요한 기능이 양 서비스의 역할별 보고에서 빠지면 발행하지 않는다. 설치 프레임 하나에 봉투 하나만 넣는다. mTLS `GetBundleV2` 및 `GetDecision`은 서명 봉투의 원문 바이트(`raw_envelope` / `raw_result`)를 그대로 반환하여 중간 protobuf 디코드·재인코딩으로 동일 봉투 digest가 변하지 않게 한다. gRPC 메시지 한도는 5 MiB, 개별 봉투는 4 MiB이다. 봉투 유형별 기대 사용처(`BUNDLE_V2=8`, `RECOVERY_MANIFEST=9`, `GRANT=2`, `TIME_TOKEN=4`)를 검증한 뒤에만 install/실행한다.

```protobuf
syntax = "proto3";
package nal.internal.v2;
message Hello { string host_id=1; uint64 generation=2; repeated uint32 features=3; }
message Install { bytes raw_envelope=1; } // SignedEnvelope(BUNDLE_V2=8 또는 GRANT=2) 원문 바이트
message Receipt { uint64 version=1; bytes raw_sha256=2; string phase=3; string error=4; bytes observed=5; }
message Poll { bytes cursor=1; uint32 limit=2; }
message Batch { bytes batch_id=1; repeated bytes records=2; bytes next_cursor=3; }
message SubmitApproval { bytes raw_approval_request=1; } // 브로커가 검증·수집한 nal.v1.ApprovalRequest
message DecisionSync {
  string request_id=1; uint64 revision=2; string state=3; string decision_note=4;
  optional bytes raw_grant_envelope=5; // state=="approved_grant" 시 불변 SignedEnvelope(GRANT=2)
  string error_code=6;
}
message InternalFrame {
  bytes correlation_id=1;
  oneof op {
    Hello hello=2; Install install=3; Receipt receipt=4; Poll poll=5;
    bytes ack_batch_id=6; string disable_reason=7; Batch batch=8;
    SubmitApproval submit_approval=9; DecisionSync decision_sync=10;
  }
}
```

아래는 `m2.proto`의 정책·증거·복구 매니페스트·Grant 서명 입력과 `agent_gateway.proto` 확장이다. 기존 `nal.v1` 정의는 import하며, 새로운 제약은 `BUNDLE_V2(8)`·`GRANT(2)`·`RECOVERY_MANIFEST(9)`에서 해석한다. `action` 값은 `1 Allow, 2 Deny, 3 Elevate, 4 DropRights, 5 Audit`(`ApprovalRequest.action`에서는 `6 AclGrant` 추가)이다. `scope`·`coverage`·`kind`·`ElevationFlowV2`의 `0`이나 미지 값은 허용된 목록에 없는 경우 즉시 거부한다. `VersionEx`는 네 개의 16비트 구성요소를 상위부터 쌓은 `uint64`이다.

```protobuf
syntax = "proto3";
package nal.m2;
import "policy.proto";

enum ElevationFlowV2 {
  ELEVATION_FLOW_UNSPECIFIED = 0;   // 누락(암묵적 0) 및 미지 값 즉시 거부
  ELEVATION_FLOW_AUTO = 1;          // 서명된 인자 제약 충족 시 무프롬프트 브로커 상승
  ELEVATION_FLOW_CONSENT = 2;       // High IL 대화형 일회 동의창 확인 후 브로커 상승
  ELEVATION_FLOW_JUSTIFICATION = 3; // High IL 동의창 + 비어 있지 않은 사유 입력 후 상승
  ELEVATION_FLOW_APPROVAL = 4;      // 일반 ELEVATE 거부, 서명된 Grant(RUN_GRANT)로만 실행
}

message ElevationSpec {
  string template_id = 1;                   // "elev.app" | "elev.installer" | "elev.app.nochild"
  ElevationFlowV2 flow = 2;                 // 1..4 필수, 0(UNSPECIFIED) 거부 (암묵적 AUTO 금지)
  optional uint64 max_duration_seconds = 3; // Some(0) 거부
  bool require_staging = 4;                 // action=3(Elevate)에서 반드시 true(false 거부)
}

message ObjectId { uint64 volume=1; bytes file_id=2; }
message ManagedRoot { string root_id=1; string host=2; string path=3; uint64 volume=4; bytes file_id=5; }
message Attributes {
  optional string product=1; optional string original_filename=2;
  optional string internal_name=3; optional string description=4;
  optional string min_version=5; optional string max_version=6; optional string company=7;
}
message Signer { nal.v1.Publisher publisher=1; Attributes attrs=2; optional bytes leaf_pin=3; optional bytes root_pin=4; }

message RuleV2 {
  string id=1; nal.v1.FileKind kind=2; nal.v1.Scope scope=3; uint32 action=4;
  oneof selector { nal.v1.Hash hash=5; Signer signer_and_attrs=6; Attributes device_deny_attrs=7; string managed_path=8; }
  nal.v1.Conditions conditions=9;
  oneof execution {
    string drop_template_id=10; // action=4(DropRights) 전용 필수 ("drop.standard" | "drop.low")
    ElevationSpec elevation=13; // action=3(Elevate) 전용 필수
  }
  optional int64 start=11; optional int64 end=12;
}

message Evidence {
  bytes full_sha256=1; repeated bytes ci_hashes=2; optional bytes applocker_hash=3;
  uint64 size=4; nal.v1.FileKind kind=5; int32 trust_status=6;
  repeated bytes chain_der_hashes=7; bytes ca_tbs=8; string publisher_dn=9;
  Attributes attribs=10; optional uint32 motw_zone=11; ObjectId volume_file_id=12;
  int64 verified_at=13; string final_path=14; string leaf_cn=15; bool user_writable=16;
  optional string collection_error=17; bool msi_has_custom_actions=18;
  string file_version=19; repeated string msi_custom_action_summary=20;
}

message Artifact {
  string kind=1; string policy_guid=2; string base_guid=3; uint64 version_ex=4;
  oneof source { bytes inline_xml=5; bytes blob_ref=8; }
  bytes sha256=6; // 항상 전달된 정규 XML 원문 바이트의 SHA-256 (32B)
  string build_profile=7;
}

message CipBinding {
  string build_profile=1; string policy_guid=2; string base_guid=3;
  uint64 normal_version_ex=4; bytes normal_cip_sha256=5;     // 정상 V .cip 바이너리 SHA-256
  uint64 recovery_version_ex=6; bytes recovery_cip_sha256=7; // 비상 Audit V+1 .cip 바이너리 SHA-256
  bytes normal_xml_sha256=8; bytes recovery_xml_sha256=9;
}

message RecoveryManifest { // PayloadType::RECOVERY_MANIFEST=9 서명 대상
  uint64 normal_bundle_version=1; uint64 recovery_bundle_version=2;
  repeated string host_ids=3; int64 issued=4; int64 expires=5;
  repeated CipBinding cip_bindings=6; repeated string remove_policy_guids=7;
  bytes applocker_audit_xml=8; bytes applocker_audit_xml_sha256=9;
  repeated string allowed_recovery_sids=10;
}

message Mode { string collection=1; string mode=2; }

message Grant { // PayloadType::GRANT=2 서명 대상 (ApprovalGrantV2)
  string grant_id=1; string request_id=2; string host=3; string user_sid=4; bytes full_sha256=5;
  bytes argv_digest=6; string template_id=7; bytes policy_digest=8; int64 nbf=9; int64 exp=10;
  uint32 max_uses=11; uint32 action=12;
  ElevationFlowV2 flow=13;                  // Elevate 시 1(AUTO)|2(CONSENT, 기본)|3(JUSTIFICATION); 0·4 거부
  optional uint64 max_duration_seconds=14;  // Some(0) 거부
  bool require_staging=15;                  // Elevate 시 true 필수
  string target_path=16;                    // 승인 당시 정규화된 final_path
  optional ObjectId target_volume_file_id=17; // 로컬 파일 객체 신원 결속(교체 시 거부)
}

message AclRule {
  string rule_id=1; uint64 revision=2; string host=3; string trustee_sid=4; string root_id=5;
  repeated string relative_components=6; ObjectId target_volume_file_id=7; string kind=8; string scope=9;
  uint32 mask=10; int64 nbf=11; int64 exp=12; string coverage=13;
}

message BundleV2 { // PayloadType::BUNDLE_V2=8 서명 대상
  uint32 schema_major=1; string group_id=2; repeated string host_ids=3; uint64 version=4;
  int64 issued=5; int64 expires=6; repeated uint32 required_features=7;
  repeated Artifact artifacts=8; repeated RuleV2 rules=9; repeated AclRule acl=10;
  bytes recovery_manifest_digest=11; repeated Mode collection_modes=12; uint64 target_generation=13;
  repeated ManagedRoot roots=14; repeated string retained_admin_sids=15; bool enforce_local_admins=16;
}
```

```protobuf
// === agent_gateway.proto (nal.v1 기존 태그·RPC 동결 보존 + M2 확장분) ===
// service AgentGateway 추가 RPC:
//   rpc GetDecision(GetDecisionRequest) returns (GetDecisionResponse);
//   rpc GetBundleV2(GetBundleV2Request) returns (GetBundleV2Response);
// HeartbeatRequest 추가 태그: 5 uint64 capabilities_v2, 6 repeated nal.internal.v2.Receipt receipts, 7 int64 clock_state
message ApprovalRequest {
  string request_id=1; string user_sid=2; bytes file_sha256=3; string template_id=4; string reason=5;
  uint32 action=6;                           // 1 AllowExec, 3 Elevate, 4 DropRights, 6 AclGrant
  optional nal.m2.Evidence evidence=7;       // 실행/상승/하강 신청 시 필수
  optional nal.m2.AclRule acl_request=8;     // AclGrant 신청 시 필수
  bytes session_correlation=9; bytes client_nonce=10;
  repeated string args=11;                   // 브로커가 검증한 정규 인자 배열 (ACL 신청 시 빈 배열 강제)
  bytes argv_digest=12;                      // 32B UTF-16LE 길이 구분 SHA-256 (서버가 args로부터 재검증)
  uint64 requested_duration_seconds=13;
  uint64 revision=14;
}
message GetDecisionRequest { string request_id=1; uint64 known_revision=2; }
message GetDecisionResponse {
  uint64 revision=1; string state=2; bytes raw_result=3; string error_code=4; string decision_note=5;
}
message GetBundleV2Request { uint64 current_version=1; uint64 generation=2; }
message GetBundleV2Response { oneof result { bytes raw_envelope=1; bool not_modified=2; } }
```

RuleV2 해시 규칙에는 필수 CI 해시와 전체 해시 외에 실제 AppLocker 수집 해시를 별도 전달한다(`nal.v1.Hash` 신규 `optional bytes applocker_hash=5`, v2 전용). SID별 규칙을 AppLocker로 만들 수 없는 형식은 preview에서 거부한다.

§2의 SID는 정규 SDDL string, ID는 UUID string, 시각은 int64 UTC 초, 버전·세대는 uint64, digest는 `bytes[32]` 검사, NTFS 객체 키는 `volume(uint64)+file_id(bytes[16])`이다. **`argv_digest` 입력은 `argc(u32le)`와 각 Windows 인자의 바이트 길이(`u32le`, UTF-16LE 바이트 수) 및 UTF-16LE 원문 바이트를 순서대로 이어 붙인 뒤 계산한 SHA-256(`bytes[32]`)이며, 무인자(`argc=0`)일 때도 `SHA-256(0x00000000)` 32바이트로 고정한다. 신청(`SUBMIT_APPROVAL`·`RequestApproval`)과 집행(`ELEVATE`·`DROP`·`RUN_GRANT`) 양쪽 모두 서명용 사용자 인자 배열(`user_args`)과 브로커 실제 기동 배열(`exec_image`, `exec_argv`)을 분리 정의한다: EXE는 `(exec_image, exec_argv) = (staged_exe_path, user_args)`, 지원하는 고정 MSI 설치 템플릿은 `user_args.is_empty()` 강제 확인 후 `(exec_image, exec_argv) = ("C:\\Windows\\System32\\msiexec.exe", ["/i", staged_msi_path])`로 구성한다. 전체 명령줄 `full_cmdline = build_command_line(exec_image, exec_argv)`(빈 `exec_argv` 시 `"<exec_image>"`, 비어 있지 않으면 `"<exec_image>" <render_args(exec_argv)>`)을 `CommandLineToArgvW(full_cmdline)`로 파싱해 `parsed.len() == 1 + exec_argv.len() && parsed[0] == exec_image && parsed[1..] == exec_argv`로 왕복되지 않는 명령줄을 거부하며(EXE 무인자 `user_args=[]`는 `parsed==[exec_image]`로 통과, 빈 문자열 1개 `user_args=[""]`는 `"<exec_image>" ""`로 구별, MSI는 `["/i", staged_msi_path]`로 왕복 통과; 서명 `argv_digest`는 항상 `user_args` 배열만 대상으로 산출하여 `argc=0`과 `user_args=[""]` 해시가 다르고 Grant의 패키지 파일 ID·해시 검증을 그대로 유지), 서버는 `ApprovalRequest.args`로 재계산한 해시가 `ApprovalRequest.argv_digest`와 다르면 즉시 거부한다.** GUID·SID·마스크·미지원 필드 조합(`action=1|2|5`에 `execution` 설정 등)은 컴파일러와 양 단말 서비스가 모두 검증한다.

**서버 및 단말 저장소.** §7 DDL과 아래 서버 테이블을 같은 002 migration에 적용한다. foreign_keys를 트랜잭션 전에 켜고 마지막에 user_version=2를 기록한다. SQLite 백업 복원 시험 후 릴리스한다.

```sql
CREATE TABLE approval_facts(
 approval_id TEXT PRIMARY KEY REFERENCES approvals(id),
 rev INTEGER NOT NULL, action INTEGER NOT NULL, target_path TEXT NOT NULL,
 args_json TEXT NOT NULL, argv_digest BLOB NOT NULL, template_id TEXT NOT NULL,
 evidence BLOB NOT NULL, scope TEXT NOT NULL, created INTEGER NOT NULL, exp INTEGER NOT NULL);
CREATE TABLE role_binding(group_sid TEXT, role TEXT, ring TEXT, PRIMARY KEY(group_sid,role,ring));
CREATE TABLE group_edge(generation INTEGER, member_sid TEXT, group_sid TEXT, PRIMARY KEY(generation,member_sid,group_sid));
CREATE TABLE admin_session(token_hash BLOB PRIMARY KEY,sid TEXT NOT NULL,csrf_hash BLOB NOT NULL,
 idle_exp INTEGER NOT NULL, exp INTEGER NOT NULL);
CREATE TABLE discovery(host TEXT REFERENCES hosts(id), full_hash BLOB, kind INTEGER,
 last_seen INTEGER NOT NULL, PRIMARY KEY(host,full_hash,kind));
CREATE TABLE acl_status(host TEXT REFERENCES hosts(id), rule_id TEXT, revision INTEGER,
 counts TEXT NOT NULL, conflict_cursor BLOB, PRIMARY KEY(host,rule_id,revision));
CREATE INDEX discovery_page ON discovery(host,last_seen DESC,full_hash);
```

단말 SYSTEM 보호 DB에는 아래 키를 사용한다. 브로커는 정책 수신과 Grant의 독립 검증(서명·대상 호스트·로컬 대기 `request_id`의 `user_sid`/`full_sha256`/`argv_digest`/`template_id` 일치)을 마친 뒤 원장에 최초 한 번만 등록한다. 같은 id·다른 digest나 원장 유실은 격리한다.

```sql
CREATE TABLE grant_use(id TEXT PRIMARY KEY, envelope_hash BLOB NOT NULL, raw_envelope BLOB NOT NULL,
 exp INTEGER NOT NULL, remaining INTEGER NOT NULL CHECK(remaining>=0), revoked INTEGER NOT NULL DEFAULT 0);
CREATE TABLE acl_object(k BLOB PRIMARY KEY, birth BLOB NOT NULL, base_sd BLOB NOT NULL,
 owner BLOB NOT NULL, control INTEGER NOT NULL, last_sd_hash BLOB NOT NULL);
CREATE TABLE contribution(k BLOB REFERENCES acl_object(k), grant_id TEXT, revision INTEGER,
 sid TEXT NOT NULL, mask INTEGER NOT NULL, flags INTEGER NOT NULL, PRIMARY KEY(k,grant_id,sid,flags));
CREATE TABLE mutation(seq INTEGER PRIMARY KEY,k BLOB NOT NULL,old_hash BLOB NOT NULL,
 new_hash BLOB NOT NULL,old_sd BLOB NOT NULL,new_sd BLOB NOT NULL,
 active_set BLOB NOT NULL,phase TEXT NOT NULL, scan_cursor BLOB);
```

`grants.sqlite`에서 BEGIN IMMEDIATE 후 서명·호스트·호출자 SID·정규 경로·`target_volume_file_id`·스테이징 해시·`argv_digest`·활성 `policy_digest`·동의(`grant.flow`) 검증이 모두 끝난 id에 대해 `UPDATE grant_use SET remaining=remaining-1 WHERE id=? AND revoked=0 AND exp>? AND remaining>0` 한 행 변경과 FULL 내구 커밋을 확인하고 기동한다. `acl_ledger.sqlite`에서 k는 volume+file_id이며 재사용은 birth/owner 대조로 거부한다. `Tree + Modify` 대상 루트는 `(flags=0x00, mask=0x001201BF)`와 `(flags=0x0B, mask=0x001301BF)` 두 행으로 기록되어 하위 단일 상속 ACE 및 `PRIMARY KEY(k,grant_id,sid,flags)` 정합성을 유지하며, 재합성 시 동일 `(k, sid, flags)`의 활성 행들은 `mask` 비트 OR로 합산한다. `acl_status.counts`에는 새 핸들 I/O 거부 확인 건수, 계속 열린 기존 핸들 건수, 보호 자식 제외 건수, 타 권한 유지 건수, 충돌·미회수 건수를 분리한다.

**REST 예시.** 관리 TLS에서 목록 응답에 ETag를 포함한다. 미리보기는 원본 `evidence`, `target_path`, `target_volume_file_id`, 정규 `argv_digest`(`args`), `template_id`, `ElevationFlowV2`, 현행 정책(`policy_digest`)·대상 세대, 선택한 범위와 행위를 모두 `preview_digest`에 결속한다. 아래 결정은 목록 행의 단기 승인 버튼 한 번에 대응한다. 권한·인자·대상·상승 절차 중 하나라도 바뀌면 새 preview가 필요하다.

```http
POST /api/v2/approvals/r1/decision
If-Match: "7"
Idempotency-Key: 4229e765-c829-4d25-86a5-533ae467925f
X-NAL-CSRF: <session-token>
Content-Type: application/json

{"decision":"grant","preview_digest":"<sha256-hex>","reason":"승인된 템플릿·인자로 한 번 실행"}
```

202 응답 예시는 `{"id":"r1","state":"Queued","revision":8,"job_id":"g1"}`이다. 오류 형태는 `{"code":"L-LOSS-MULTI-ATTRIB","field":"selector","request_id":"r1"}`이다. 412는 revision이 변경된 경우, 409는 결정·멱등키 충돌, 422는 의미 손실·암묵적 flow·인자 변조다. 세션의 CSRF·범위·역할을 재검사한 뒤 동일 멱등키/본문이면 기존 결과를 반환하고, 새 요청에 대해서만 revision을 비교한다.

## 10. 설계 요구사항과 인수 증거

|항목|확정한 처리|인수 증거|
|---|---|---|
|파이프 호환|§2·9 두 v1 코덱/상한 유지, 별도 v2|T01·03 구/신 네 방향 왕복|
|서명·재개|usage 8 전용, 두 서비스 floor, 진행 중 원문만 재개|T01·02 완료 중복 ACK|
|단일 객체 원복|§6 단일 핸들, 보호 경계, 원장 재합성|T10~14|
|CLM·복구|§4 실제 GPO readback, 독립 부팅 작업·고버전 감사|T06·22|
|Everyone·게시자|§3·4 기본 허용 예외와 V-1|T04·05|
|인증|§7 AD 직접 bind·중첩·주 그룹 조상|T17|
|레포·계약|§1·2·7·9 여섯 태그와 고정 wire/SQL|T26|
|EPM|§5 실행 경로별 전후 행렬|T18|
|보호 자식/링크|§6 출처 불명 제외, 소유권 인수 금지, 사용자 이동 가능 strict 거부|T12·23 외부 객체 SD 불변|
|실측 게스트의 복구|§4 양 OS SrpV2 쓰기·삭제·Save·갱신·실효 확인|T22 두 서비스 정지·재부팅|
|신규 해시|§5·9 별도 Publisher 결정 및 실효 ACK 후 Grant|T18 직접 실행 불변|
|lab manifest|§1 Cargo workspace/toolchain 초기화|T26 meta check|
|base 서명자 참조|§3·4 UMCI 시나리오와 CiSigners의 생성 ID 대조|T24 실제 변환·업무 앱 실행|
|프레임/봉투와 중첩 허용|독립 경계 및 기존 Everyone 허용 중첩 거부|T03·18|
|IPC 절벽|§2·9 내부 raw bytes, 오류 시 마지막 정책 유지|T01·03|
|도메인|§2 래칫, 기능 협상, 최초 서명본 내구 보존|T01·02·20|
|ACL 전파·공유|§6 직접 쓰기, read/write 공유, OI/CI·OW 선행 실험|T10~14·23|
|CLM·vzdump|§4 Windows 동적 컴파일·사전 복구 키트와 전체 백업|T06·22·24|
|AppLocker/단기 실행|§3~5 계층별 표현성 및 상승 전용 SID|T04·05·18|
|LDAPS/High IL|§5·7 사용자 토큰과 역할별 결정|T09·16·17|
|6레포/웹/CLI|§1·7·9 내장 maud/ES, 정적 CRT 및 CLI 회귀|T08·21·26|
|Linux CIP 공백|§4 Linux XML → Windows 고정 ConfigCI → manifest → 배포|T24 강제 중 웹 재발행|
|재귀 쓰기|§6 일반 자식은 즉시 OI/CI·OW 상속, 회수 보장은 확인한 경계에 한정|T23 중첩 폴더 팀 저장/만료|
|로컬 GPO|§4 두 게스트의 동일한 네이티브 적용·복구 어댑터|T06·22|
|FileAttrib|§3 정확 문자열 하나와 버전 폐구간만 발행|T04·24|
|계정 상태·검색|§7 escape·빈 암호·잠금·주 그룹 조상 및 권한 회수|T17|
|DELETE·공유|§6 대상 폴더 DELETE 제거, Self 재열기, 변경 핸들 delete 공유 제외·링크 수 재검사|T10·12·23|
|탐색기 sentinel|§5 정규화 전 마지막 점 한 글자 제거|T07 루트·한글·공백·긴 경로|
|High IL 특권|§5 스레드 토큰 격리 기반 SeTcbPrivilege 활성 확인·원복|T09·16|
|재시도/만료 해시|§7 최초 봉투 불변, §9 신규 임시 해시 0개·이전 기여만 별도 정리|T18·20|

## 11. 구현 계약별 인수 증거

|항목|지적 요지|본 문서 해소 위치 및 확정 계약|인수 증거|
|---|---|---|---|
|`RuleV2` 상승 절차 표현 부재|`RuleV2`에 `action`·`template_id`만 있고 상승 절차(`flow`)가 빠져 동의 필요 규칙과 관리자 결재 전용 규칙을 구분할 서명 입력이 없으며 암묵적 `AUTO` 차단도 proto에 없음|`§2`(RuleV2 표), `§3`(상승·경로·하강), `§8`(T09), `§9`(`m2.proto`): `ElevationFlowV2`(`0=UNSPECIFIED` 즉시 거부, `1=AUTO`, `2=CONSENT`, `3=JUSTIFICATION`, `4=APPROVAL`)와 `ElevationSpec`(`template_id`, `flow`, `max_duration_seconds`, `require_staging=true`)을 `RuleV2.execution`(`tag=13`)에 명시. `action=3`에서 누락·`0`·`require_staging=false`·모순 조건을 거부하고 `elevate` vs `run-grant` 허용 경로를 확정|T09 (동일 `template_id`에 서로 다른 `ElevationFlowV2`를 서명한 두 봉투 및 `flow=0` 누락 봉투 대조 시험)|
|요청 인자 `args` end-to-end 결속 공백|외부 `BrokerRequest.args`와 `Grant.argv_digest` 사이에 `ApprovalRequest`·서버 DB·웹 `preview`로 이어지는 인자 전달·검증 필드가 빠져 승인할 인자열을 복원·결속할 수 없음|`§2`(`AgentGateway`·`Grant`·`broker_ipc.proto`), `§5`(요청 인자·대상 결속 3단계), `§7`(`approval_facts`·`signed_grant.immutable_input`·`preview_digest`), `§8`(T18·T19), `§9`(`Internal.v2` `SubmitApproval`/`DecisionSync`, `agent_gateway.proto` `ApprovalRequest.args=11`/`argv_digest=12`, `Grant` `target_path=16`/`target_volume_file_id=17`, `argc=0` 32B 고정 SHA-256 및 전체 명령줄 `CommandLineToArgvW(build_command_line(program_path, args))` 왕복 검증): 브로커 수집 → RPC 재검증 → DB 불변 저장 → 관리자 `preview` 결속 → `Grant` 서명 → `RUN_GRANT` 차감 전 일치 검증까지 전 구간 결속|T18·T19 (양 OS에서 인자 포함 승인 정상 1회 실행, 인자 1개 변조 재실행 차감 전 거부, 파일 ID 교체 거부)|
|`T12`·`T23` 회수 결과 분리 기록|회수 완료의 실제 의미를 운영자가 오인하지 않도록 새 핸들 I/O, 열린 핸들, 보호 자식 제외, 중첩 권한을 분리 기록해야 함|`§6`(저널 및 `acl_status.counts` 5종 분리 보고), `§8`(`T12`, `T23`), `§9`(`acl_ledger.sqlite` 운영 보고): (1) 새 핸들 실제 읽기/쓰기 I/O 거부, (2) 계속 열린 기존 핸들, (3) `SE_DACL_PROTECTED` 보호 자식 제외, (4) 중첩된 타 Grant·그룹 권리 유지, (5) 충돌·미회수를 각각 독립 필드로 보고·보존|T12·T23 (4개 회수 판정 필드를 분리한 시험 결과표 및 콘솔/heartbeat 대조)|
|`T06`·`T22` 서비스 정지 복구 후 실효 정책·새 로그온 증거|양 OS에서 서비스 정지 상태의 독립 복구 후 실효 정책과 새 로그온 결과를 성공 증거로 남겨야 함|`§8`(`T06`, `T22`, `M2-7`): `108`(Win11)·`109`(Win10) 각각에서 `NalAgent`·`NalBroker` 모두 정지 후 `nal-recover.exe`(PowerShell 0개) 실행·재부팅 뒤 실효 CI/AppLocker 정책 readback, 회복 영수증, 표준 사용자(`testuser1`) 새 대화형 RDP 로그온 및 업무 앱 실행 결과를 필수 증거로 고정|T06·T22 (`108`·`109` 각 게스트의 서비스 정지 복구 readback·새 로그온·소요 시간 기록)|
|`Tree + Modify` 루트/하위 ACE 분리와 `contribution` PK 정합성|루트 폴더에 `(OI\|CI, DELETE 제외)`와 `(OI\|CI\|IO, DELETE)`를 함께 두면 신규 자식 파일에서 둘 다 `INHERITED_ACE(0x10)`가 되어 중복 ACE 및 `contribution` PK 충돌이 발생할 수 있음|`§6`(대상과 권리·저널), `§8`(`M2-1`, `T11`, `T13`, `T23`), `§9`(`acl_ledger.sqlite` 재합성 규약): 대상 루트 폴더에 자체용 `(flags=0x00, mask=0x001201BF [DELETE 제외])` + 하위 상속 전용 `(flags=OI\|CI\|IO [0x0B], mask=0x001301BF [전체 Modify])` 쌍을 기록해 모든 자식에 단일 상속 ACE만 생성되게 하고, 동일 `(k, sid, flags)` 기여분은 `mask` 비트 OR로 정규화|T11·T13·T23 (루트 2-ACE·하위 단일 상속 ACE 바이트 검증 및 `contribution` PK 충돌 0건 확인)|
|`m2.proto`의 `RuleV2`·`Grant`에 `ElevationFlow`·`max_duration_seconds` 명시|템플릿 ID 문자열 규칙에 암묵 의존하지 않도록 `RuleV2`와 `Grant` 양쪽에 동의 방식과 실행 시간 상한을 타입 수준으로 명시해야 함|`§2`(RuleV2·Grant 표), `§5`(단기 Grant 소비), `§9`(`m2.proto` `ElevationFlowV2`·`ElevationSpec`·`RuleV2`·`Grant`): `RuleV2.elevation`과 `Grant`(`flow=13`, `max_duration_seconds=14`, `require_staging=15`) 양쪽에 명시 필드를 추가하고 `Some(0)` 지속시간과 `0(UNSPECIFIED)` 절차를 거부|T09·T18 (`AUTO` 회귀, High IL `CONSENT`/`JUSTIFICATION`, `Grant.flow` 및 최대 실행 시간 상한 검증)|
|`NalBroker` 비동기 워커의 `SeTcbPrivilege` 스레드 격리|멀티스레드 Tokio 워커에서 프로세스 토큰의 `SeTcbPrivilege`를 토글하면 동시 동의창 요청 간 경합이 발생할 수 있음|`§5`(High IL 동의창 토큰 생성 계약), `§8`(`M2-3`, `T09`): 전용 `spawn_blocking` 스레드에서 `ImpersonateSelf(SecurityImpersonation)` → `OpenThreadToken` → `AdjustTokenPrivileges(SeTcbPrivilege)` + `ERROR_NOT_ALL_ASSIGNED` 검사 → High IL 복제·`CreateProcessAsUserW` → RAII 즉시 `RevertToSelf()` 순으로 스레드 토큰에 격리하고 자식 토큰 특권 부재를 재검증|T09·T16 (다중 RDP 세션 동시 동의창 호출 시 특권 경합 0건 및 자식 토큰 특권 부재 확인)|
|`Artifact.sha256`과 `.cip` 매니페스트 해시 분리 및 `<CiSigners>` 규칙 검증|`Artifact`가 XML을 전달하고 Windows가 `.cip`를 만들므로 두 해시의 대상 바이트를 분리하고 UMCI `AllowedSigner`·`DeniedSigner`의 `<CiSigner>` 규칙을 실기기로 검증해야 함|`§2`(Artifact/RecoveryManifest 표), `§3`(`base.xml.in` `{ci}` 참조 무결성), `§4.4`(동적 컴파일 매니페스트), `§8`(`M2-2`, `T24`), `§9`(`m2.proto` `Artifact.sha256`·`CipBinding`·`RecoveryManifest`, `RECOVERY_MANIFEST=9`): `Artifact.sha256`은 정규 XML 바이트 SHA-256으로 고정하고 정상 `V`·비상 `V+1` `.cip` SHA-256·PolicyID·VersionEx는 `RecoveryManifest.cip_bindings`에 분리 기록. 양 OS `ConvertFrom-CIPolicy`로 `<CiSigners>` 교차 검증|T24 (XML 해시 vs 정상/비상 `.cip` 해시 결속 검증 및 `108`·`109` UMCI `AllowedSigner`/`DeniedSigner` 변환 확인)|
|승인된 `.msi` 내부 Custom Action 바이너리의 UMCI 사전 안내|`msiexec.exe /i`로 기동해도 패키지 내부에서 `%WINDIR%\Installer\MSI*.tmp`로 추출되는 무서명 Custom Action DLL/EXE는 WDAC UMCI에서 차단됨|`§2`(`FileEvidence` 필드 31~33, `Evidence` 필드 18·20), `§5`(MSI 검사·안내 계약), `§7`(`approvals/{id}/preview` `warnings[]`), `§8`(`T07`, `T19`), `§9`(CLI `inspect`): 읽기 전용 MSI 테이블(`CustomAction`·`Binary`) 검사로 내장 Custom Action 유무·요약을 추출해 탐색기 `INSPECT`와 관리자 콘솔 `preview` 양쪽에 UMCI 서명/허용 필요성을 사전 표시|T07·T19 (내장 Custom Action 포함 `.msi`의 `INSPECT` 및 관리자 `preview` 경고 표시 검증)|
|무인자 요청의 `CommandLineToArgvW` 왕복 검사 오류|`CommandLineToArgvW(render_args([]))`가 빈 문자열 입력 시 현재 실행 파일 경로 1개를 반환해 정상 무인자(`args=[]`) `AUTO`·`Grant` 요청까지 항상 거부하는 버그|`§5`, `§8`(T09·T18), `§9`: 규범식을 실제 브로커 실행 명령줄과 동일한 전체 명령줄 `full_cmdline = build_command_line(program_path, args)` 기준으로 통일해 `parsed[0] == program_path && parsed[1..] == args`를 검증(서명 `argv_digest`는 사용자 `args` 배열만 대상으로 유지하여 `args=[]`와 `args=[""]` 해시 분리)|T09·T18 (양 OS 무인자 `AUTO`·`Grant` 정상 실행 및 무인자 `Grant`를 `args=[""]`로 변조 시 차감 전 거부)|
|MSI 고정 실행 인자와 전체 명령줄 왕복 규칙 충돌|MSI 무인자 승인 시 `user_args=[]`이나 실제 기동 명령줄은 `msiexec.exe /i <staged_msi_path>`로 `parsed[1..]`가 2개 항목이 되어 `parsed[1..] == args`가 실패|`§5`, `§8`(T18), `§9`: 서명 대상 `user_args`와 브로커 실제 실행 `(exec_image, exec_argv)`를 분리 정의(EXE는 `exec_argv=user_args`, MSI 고정 설치 템플릿은 `user_args.is_empty()` 검증 후 `exec_image=msiexec.exe`, `exec_argv=["/i", staged_msi_path]`). `CommandLineToArgvW` 왕복은 `(exec_image, exec_argv)`와 대조하고 `Grant.argv_digest`는 `user_args` 기준으로 유지|T18 (양 OS 승인 MSI 무인자 설치 성공 및 사용자 옵션 추가 시 차감 전 거부)|
