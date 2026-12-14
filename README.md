# no-adlockdown

Windows 10/11의 실행 정책, 권한 상승 승인(EPM), NTFS 접근 권한을 중앙 관리하는 Rust 프로젝트입니다. 별도 커널 드라이버 없이 Windows 내장 정책 엔진을 사용하며, 관리자는 웹 콘솔에서 정책을 게시하고 승인 요청과 감사 이벤트를 확인합니다.

**v0.3.0 공개 코드 기준** · [저장소](#저장소) · [구성과 신뢰 경계](#구성과-신뢰-경계) · [정책 적용](#정책이-단말에-적용되기까지) · [상승 예시](#예시--일반-사용자의-일회성-상승-요청) · [이벤트](#이벤트가-콘솔에-보이기까지) · [코드 근거](#공개-코드와-검증-범위) · [시작하기](#소스에서-시작하기)

## 저장소

| 저장소 | 역할 |
|---|---|
| [no-adlockdown](https://github.com/no-adlockdown/no-adlockdown) | 아키텍처, 저장소 지도, 보안 검증 문서 |
| [nal-common](https://github.com/no-adlockdown/nal-common) | Protobuf 계약, 정책 컴파일러, 서명 검증 및 테스트 벡터 |
| [nal-winbase](https://github.com/no-adlockdown/nal-winbase) | Windows 토큰, NTFS ACL, 서비스와 명명된 파이프 라이브러리 |
| [nal-server](https://github.com/no-adlockdown/nal-server) | 정책 서버, 관리 웹 콘솔과 CLI |
| [nal-agent](https://github.com/no-adlockdown/nal-agent) | 정책 수신·적용, 권한 회수, 감사 이벤트 전송, 독립 복구기 |
| [nal-broker](https://github.com/no-adlockdown/nal-broker) | 승인된 실행 요청 검증, 권한 상승 브로커, 트레이와 사용자 CLI |

## 세 가지 권한의 차이

| 운영자가 묻는 질문 | 담당 구성 요소 | 적용 범위 |
|---|---|---|
| 이 파일을 실행해도 되는가? | Windows App Control for Business(WDAC)와 AppLocker | WDAC는 기기 단위로 코드를 통제하고 AppLocker는 사용자·그룹별 규칙을 적용합니다. 감사 모드에서는 차단될 실행을 기록하고, 강제 모드에서는 Windows가 차단합니다. |
| 이 사용자가 이 프로그램을 높은 권한으로 실행해도 되는가? | NalBroker의 권한 상승 관리(EPM) | 실행 정책이 허용하는 범위에서 새 프로세스에 상승 토큰을 부여합니다. 사용자의 기존 세션이나 로컬 관리자 그룹 구성은 그대로입니다. |
| 이 사용자가 이 폴더의 파일을 읽거나 써도 되는가? | NalAgent의 NTFS [접근 제어 목록](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control-lists)(ACL) 관리 | 등록한 루트 아래의 객체에 접근 권한을 부여하거나 회수합니다. 실행 토큰은 바뀌지 않습니다. |

예를 들어 보고서 도구를 실행할 수 있어도 보고서 폴더를 읽을 권한은 없을 수 있습니다. 이때는 해당 폴더에 대한 읽기 권한을 검토합니다. 로컬 Administrators 그룹 정비도 별도 정책으로 관리합니다.

## 구성과 신뢰 경계

```mermaid
flowchart TB
  subgraph Host["Windows 단말"]
    U["일반 사용자 · nal-run / 트레이"] -->|"사용자 파이프"| B["NalBroker · LocalSystem"]
    B <-->|"SYSTEM 전용 Internal.v2"| A["NalAgent · LocalSystem"]
    B -->|"검증 후 새 프로세스"| P["사용자 세션"]
    A -->|"정책 적용"| W["WDAC · AppLocker · NTFS"]
    E["Windows 이벤트 로그"] -->|"주기적 조회"| A
  end
  subgraph Server["Linux 서버"]
    G["정책 서버"] --> D[("SQLite")]
    C["관리 웹 콘솔"] <-->|"관리 API"| G
  end
  A <-->|"gRPC · mTLS"| G
```

- **사용자와 서비스** — 브로커가 파이프 상대의 Windows 신원과 세션을 확인하고 파일 증거를 직접 수집합니다. 사용자 요청과 에이전트의 정책 설치·결재 동기화는 별도 채널에서 처리합니다.
- **단말과 서버** — 등록한 단말의 인증서로 호스트를 식별합니다. 정책 번들·단기 실행 승인권(Grant)·복구 매니페스트에는 용도별 Ed25519 서명을 사용합니다. 단말은 신뢰 루트와 폐기 목록, 서명된 서버 시각을 이용해 유효성을 확인합니다.
- **관리자와 서버** — 관리 API가 역할과 담당 배포 그룹(링)을 확인합니다. 결재와 정책 발행은 분리되며 콘솔에서 결정을 내려도 단말에서 실행이 시작되지는 않습니다.

## 정책이 단말에 적용되기까지

1. **미리보기와 발행** — 관리자가 대상 호스트의 정책을 편집하면 공통 컴파일러가 빌드 프로필에 맞는 정책 산출물을 만듭니다. 다른 발행자가 변경과 영향을 검토한 뒤 발행하면 서버가 서명된 번들을 보관합니다.
2. **수신과 준비** — 에이전트가 `GetBundleV2`로 번들을 받아 서명·대상·만료·버전을 검증합니다. 이전 버전이나 같은 버전의 다른 내용은 거부합니다. 브로커도 원본을 검증하며 준비 상태에서는 OS 적용 확인까지 v2 실행 요청을 차단합니다.
3. **OS 적용** — 에이전트가 AppLocker 로컬 그룹 정책과 WDAC 바이너리 정책(`.cip`)을 적용하고 ACL을 조정합니다. 복구 매니페스트가 생략된 감사용 번들은 서명된 XML을 로컬에서 변환합니다. 강제 적용에는 대상 프로필의 서명된 복구 매니페스트와 정상·비상 파일을 미리 준비해야 합니다.
4. **활성화와 보고** — 에이전트가 관측 결과와 버전·봉투 해시를 브로커에 보내고 일치하는 적용 응답을 확인해야 `Applied`로 기록합니다. 서버에는 `Heartbeat`로 상태를 보고합니다. 발행 후 적용이 멈추면 호스트의 버전과 적용 오류를 확인합니다. 서명이나 전달 성공만으로 OS 적용을 판단할 수 없습니다.

ACL은 등록한 디렉터리 핸들을 고정하고 `NtCreateFile`로 하위 경로를 상대 순회합니다. 만료·회수 시 남은 권한을 다시 계산합니다. 새 핸들의 접근 거부, 이미 열린 핸들, 보호된 하위 객체와 복구하지 못한 충돌은 각각 별도 관측값입니다.

## 예시 — 일반 사용자의 일회성 상승 요청

사용자가 `Report.exe`에 `annual report`라는 인자 하나를 전달한다고 가정합니다. 아래는 **결재가 필요한 EXE**의 흐름입니다. 정책에서 직접 허용한 상승은 별도의 Grant 없이 규칙을 평가합니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant B as 브로커
    participant A as 에이전트
    participant S as 서버와 결재자
    U->>B: 파일과 인자, 사유 제출
    B->>A: 대기 요청 전달
    A->>S: RequestApproval
    A->>S: GetDecision 조회
    alt 결재자가 거부
        S-->>A: rejected
        A-->>B: 거부 상태 동기화
    else 단기 승인 요건 충족
        S-->>A: approved_grant 및 서명된 Grant
        A-->>B: Grant 설치
        U->>B: 승인된 항목 실행
        B->>B: 재검증 및 필요 시 동의
        B->>B: 사용 횟수 차감 후 실행 시도
        B-->>U: PID 또는 오류
        B-->>A: 사용 및 실패 영수증
        A->>S: Heartbeat
    end
```

1. **요청** — 탐색기 또는 `nal-run submit-approval`로 제출합니다. 브로커가 호출자와 최종 경로, 파일 ID, 해시, 인자 목록을 요청에 묶습니다. 서버는 인자 다이제스트를 재검산하고 요청을 `pending`으로 저장합니다.
2. **결재** — 서버가 자기 결재 여부와 역할·링, 미리보기와 요청 리비전을 확인합니다. 거부하면 Grant가 발급되지 않습니다. 단기 승인에는 최근 접속한 호스트의 유효한 `Applied` 영수증과 사용자·파일·템플릿에 맞는 활성 규칙이 필요합니다. 차단 가능성을 배제할 수 없거나 이 조건을 충족하지 못하면 `409 RequiresPolicyPublication`을 반환합니다. 영구 규칙 승격과 ACL 승인은 `AwaitingPublication`으로 넘어가 별도 정책 발행을 기다립니다.
3. **실행 직전** — 사용자가 트레이의 **승인된 항목 실행** 또는 `nal-run run-grant`를 선택합니다. 브로커는 서명과 시각, 호스트·사용자 SID·로그온 세션, 활성 정책 해시, 경로·볼륨·파일 ID, 전체 SHA-256과 인자를 다시 확인합니다. 같은 이름의 다른 파일이나 변경된 인자는 거부합니다. 상승용 복사본을 보호된 위치에서 다시 검증하고 필요한 경우 서명을 확인한 트레이의 High IL 창에서 동의를 받습니다. 이 창에는 Windows의 사용자 인터페이스 권한 격리(UIPI)가 적용됩니다. 동의 취소는 사용 횟수 차감 전에 처리됩니다.
4. **토큰과 프로세스** — 브로커가 정책과 만료를 재확인하고 실행 전 감사를 기록한 뒤 1회 사용을 원장에 반영합니다. [LsaLogonUser](https://learn.microsoft.com/en-us/windows/win32/api/ntsecapi/nf-ntsecapi-lsalogonuser)의 S4U 로그온으로 요청자 SID를 유지하면서 Administrators·상승 표식·로그온 SID가 활성화된 기본 토큰을 만듭니다. 불필요한 특권을 제거하고 요청자 세션과 높은 무결성 수준(High IL)을 설정합니다. [CreateProcessAsUserW](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessasuserw)로 일시 중단 상태에서 생성하고 이미지 ID가 일치해야 실행을 재개합니다.
5. **결과 확인** — `GrantInstalled`는 설치, `GrantConsumed`는 실행 전 차감입니다. 성공 시 차감 영수증에 PID를 넣고, 실행 실패 시 `GrantFailed`를 추가합니다. 차감 후 실패한 일회권은 재사용할 수 없습니다. PID는 프로세스 시작을 나타내며 보고서 작성의 성공 여부는 프로그램에서 확인해야 합니다.

## 이벤트가 콘솔에 보이기까지

| 발생원 | 에이전트가 수집하는 내용 |
|---|---|
| [CodeIntegrity/Operational](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/operations/event-id-explanations) | 3076은 감사 모드에서 차단 대상이었던 코드, 3077은 강제 모드에서 차단된 코드입니다. |
| [AppLocker](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/using-event-viewer-with-applocker) | EXE and DLL, MSI and Script 채널 모두 8002·8003·8004(허용·감사상 차단 대상·차단)로 필터링합니다. v0.3.0 필터는 MSI·스크립트 전용 8005~8007을 포함하지 않습니다. |
| [Security 4688](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) | Windows에서 프로세스 생성 감사가 켜져 있어야 새 프로세스 생성 기록을 볼 수 있습니다. |
| `NAL.Broker` | v2 실행 전 1004를 기록합니다. 요청 처리 결과는 거부 시 1001, 그 외에는 1002로 기록을 시도합니다. 검사 요청도 있으므로 1002만으로 실행 성공을 판단할 수 없습니다. |

1. **수집** — 에이전트는 `wevtutil qe`로 채널별 마지막 `EventRecordID` 이후 최대 64건을 조회합니다. XML을 공통 `Event`로 변환하고 SQLite 큐와 읽기 위치를 한 트랜잭션에서 갱신합니다. 채널 조회 명령이 실패하면 해당 위치를 유지하고 다른 채널을 처리한 뒤 오류를 보고합니다.
2. **브로커 인계** — 브로커는 로컬 감사 기록에서 이벤트 배치를 내줍니다. 에이전트는 배치 ID로 중복을 막고 큐 저장을 커밋한 뒤 브로커에 수신 확인을 보냅니다. 이 시점에는 서버 저장이 끝나지 않았을 수 있습니다.
3. **전송과 재시도** — 두 출처의 배치에 단말별 연속 순번과 이전 배치 해시를 붙여 `ReportEvents`로 전송합니다. 서버는 해시와 순번을 검사해 SQLite의 `audit_events`와 호스트별 수신 위치를 함께 저장합니다. 동일 배치 재전송은 중복 삽입하지 않고, 순번 누락과 충돌은 거부합니다. 에이전트는 마지막 순번과 해시가 일치하는 응답을 받아야 큐에서 삭제합니다. 통신 실패나 응답 불일치 시 배치가 남아 다음 동기화에서 재시도됩니다.

### 콘솔에서 기록을 대조하는 법

| 화면 | 저장 경로와 확인할 값 |
|---|---|
| 발견한 파일 | 승인 요청에 파일 증거가 있으면 `discovery`에 호스트·전체 해시·종류별 마지막 관측 시각을 갱신합니다. |
| 실행 이벤트 | `audit_events`에서 호스트·경로·시각·공급자·이벤트 ID를 확인합니다. 이벤트로 규칙 초안을 만들 수 있으며 발행 절차는 별도입니다. |
| 관리자 감사 체인 | 결재와 `Heartbeat`로 전달한 Grant 영수증 등을 `admin_audit_log`에서 조회합니다. 작업 ID로 설치·차감·실패와 PID를 대조하고 **체인 검증**으로 연결된 해시를 확인합니다. |

세 목록 모두 담당 링으로 범위를 제한합니다. Grant 영수증은 실행 이벤트와 별도 순번으로 확인합니다. 영수증 순번이 비면 서버가 배치를 롤백하고 마지막 확인 위치 다음부터 다시 전송합니다.

## 공개 코드와 검증 범위

아래 링크는 v0.3.0 커밋에 고정했습니다. 테스트 링크는 각 검사가 다루는 조건을 보여 줍니다.

| 확인할 동작 | 구현 | 관련 테스트 또는 후속 처리 |
|---|---|---|
| 정책 생성·서명 | [compile_v2](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/crates/policy-compiler/src/v2.rs#L130) · [publish_policy](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/publication.rs#L203) | [sign_next](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/publication.rs#L500) |
| 번들 검증·재시작 | [verify_bundle_v2](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/crates/common-crypto/src/m2.rs#L81) · [prepare](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/win-agent/src/domain.rs#L50) | [중복·동일 버전 충돌 테스트](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/win-agent/src/domain.rs#L95) |
| OS 적용·복구 | [브로커 준비 상태](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/windows/ledger.rs#L153) · [준비와 활성화](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/win-agent/src/sync_v2.rs#L478) | [독립 복구기](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/win-agent/src/recover.rs#L25) |
| ACL 범위·회수 | [open_beneath](https://github.com/no-adlockdown/nal-winbase/blob/d9331dd83c5b0d9da45a1824ab92c6b41cf0d187/crates/win-acl/src/ntfs.rs#L228) · [reconcile](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/win-agent/src/acl_windows.rs#L343) | [중첩·회수 충돌 테스트](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/win-agent/src/acl.rs#L302) |
| 요청·결정 동기화 | [submit](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/windows/service/m2_service.rs#L439) · [relay](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/win-agent/src/sync_v2.rs#L39) | [request_approval](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/gateway.rs#L397) · [get_decision](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/gateway.rs#L477) |
| 승인 한도·결재 | [facts](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/console.rs#L406) · [within_ceiling](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/console.rs#L444) · [decide](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/console.rs#L755) | [자기 결재·링 테스트](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/console.rs#L1554) · [동시 결재 테스트](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/console.rs#L1588) |
| Grant 서명·검증 | [sign_next](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/console.rs#L936) · [verify_grant](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/crates/common-crypto/src/m2.rs#L192) · [raw_grant](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/windows/ledger.rs#L356) | [모의 게이트웨이 테스트](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/m2.rs#L140) |
| 동의·차감 | [execute_m2](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/windows/service/m2_service.rs#L744) · [request](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/windows/consent.rs#L56) | [불일치·소진 테스트](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/m2.rs#L93) |
| 토큰과 실행 | [elevate](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/windows/token.rs#L170) · [start](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/windows/launch.rs#L245) · [execute](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/lib.rs#L662) | [이미지 확인·종료 테스트](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/tests/broker.rs#L364) |
| 실행 영수증 | [finish_launch](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/m2/receipts.rs#L78) · [Heartbeat](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/win-agent/src/sync_v2.rs#L326) · [감사 기록과 순번 검사](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/gateway.rs#L638) | [재전송 테스트](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/m2/receipts.rs#L149) |
| 이벤트 발생·수집 | [user_v2](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/windows/service/m2_service.rs#L314) · [record](https://github.com/no-adlockdown/nal-broker/blob/1308ff097743ef95788fe2f7802f4af3d1ebc906/crates/win-broker/src/windows/service.rs#L657) · [collect](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/win-telemetry/src/lib.rs#L127) | [ACK 재시도 테스트](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/win-telemetry/src/lib.rs#L197) |
| 전송·저장 | [ReportEvents](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/win-agent/src/main.rs#L472) · [ingest](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/lib.rs#L220) | [중복·충돌·재시작 테스트](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/tests/protocol.rs#L365) |
| 콘솔 조회 | [발견한 파일](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/gateway.rs#L469) · [list](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/console.rs#L242) · [화면 표시](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/nal-web/src/console.js#L726) | [audit_verify](https://github.com/no-adlockdown/nal-server/blob/f81435b43d65cb8670afef57e33f97ae5a1d784b/crates/policy-server/src/console.rs#L1144) |

- **설계** — [초기 아키텍처 설계서](https://github.com/no-adlockdown/no-adlockdown/blob/8819d46f105754ae66e42f5f6ba757bb3959a432/docs/architecture.md)는 구현 전 초안입니다. 예를 들어 AppLocker 배포는 초안에 CSP로 설명되어 있지만 공개 버전의 [적용 코드](https://github.com/no-adlockdown/nal-agent/blob/9796b436ba359f5b9d81fd3508b5bc39880ac836/crates/wdac-engine/src/windows.rs#L222)는 로컬 그룹 정책을 사용합니다.
- **환경별 확인 필요** — Windows 10/11 빌드와 도메인 설정별 S4U 성공 여부, 실제 토큰과 자식 프로세스 제한, 감사 채널 활성화, 강제 정책과 재부팅 후 복구는 대상 환경에서 확인해야 합니다. 두 서비스가 중지된 경우에도 사전에 준비한 복구 키트와 권한이 있으면 독립 실행 파일 `nal-recover.exe`로 서명된 비상 정책을 적용할 수 있습니다.

## 소스에서 시작하기

Linux에 Git, rustup, Protobuf 컴파일러(`protoc`), C 빌드 도구를 설치합니다. 각 저장소의 `rust-toolchain.toml`이 Rust 버전을 고정합니다. 다음 명령으로 공통 계약의 테스트를 실행할 수 있습니다.

```sh
git clone --branch v0.3.0 https://github.com/no-adlockdown/nal-common.git
cd nal-common
cargo test --locked
```

서버의 호스트 테스트와 릴리스 빌드는 Perl, Make, curl, Python 3도 사용합니다. Windows x64 교차 빌드는 MSVC 대상과 cargo-xwin, LLVM 도구가 필요합니다. 서비스 설치와 키 발급은 각 구성 요소 README에서 설명합니다. [서버](https://github.com/no-adlockdown/nal-server/tree/v0.3.0) · [에이전트](https://github.com/no-adlockdown/nal-agent/tree/v0.3.0) · [브로커](https://github.com/no-adlockdown/nal-broker/tree/v0.3.0)

## 보안 검증

2026-12-12 패치 후 정적 재검증에서 보안 항목 5건과 회귀 항목 2건이 해결됐으며, 잔여 Critical·High·Medium 항목은 각각 0건이었습니다. 검토 범위와 운영 참고 사항은 [보안 감사 요약](https://github.com/no-adlockdown/no-adlockdown/blob/8819d46f105754ae66e42f5f6ba757bb3959a432/docs/security/security-audit-summary.md)에 있습니다.

## 라이선스 및 비제휴 고지

프로젝트 코드는 `MIT OR Apache-2.0`으로 배포합니다. 사용자는 [MIT](LICENSE-MIT)와 [Apache License 2.0](LICENSE-APACHE) 중 하나를 선택할 수 있습니다. 제3자 자료에는 해당 자료에 표시된 라이선스가 적용됩니다.

no-adlockdown은 독립적인 클린룸 오픈소스 프로젝트입니다. IQPAD 또는 adLockDown과 제휴·후원·승인 관계가 없습니다.
