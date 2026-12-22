# Windows 에이전트의 정책 적용과 이벤트 수집

[시스템 구성](../architecture.md#시스템-구성) · [설치와 등록](../manual/operator.md#설치와-등록) · [에이전트 소스 기준](rust-workspace.md#공개-소스-기준)

`NalAgent`는 LocalSystem으로 실행되는 Windows 서비스입니다. 정책 서버와 통신하고 Windows에 정책을 적용합니다. 사용자의 실행 요청과 프로세스 생성은 [별도 브로커](epm-broker.md)가 담당합니다.

## 정책 수신과 적용

| 단계 | 에이전트의 확인 사항 |
|---|---|
| 동기화 | 서비스 전용 파이프로 브로커의 단말 ID와 등록 세대, 지원 기능을 확인합니다. `Heartbeat`로 상태·영수증을 보고하고 `GetBundleV2`로 해당 단말의 정책을 조회합니다. |
| 준비 | 서명, 폐기 정보, 대상, 유효기간과 버전을 검증합니다. 원본과 해시, 수용한 최고 버전 및 단계를 저장합니다. 브로커도 같은 원본을 검증합니다. |
| 적용 | 빌드에 맞는 AppLocker와 WDAC 정책을 적용하고 로컬 관리자 구성과 관리 대상 ACL을 조정합니다. |
| 활성화 | 에이전트가 읽은 결과를 브로커에 전달합니다. 브로커가 같은 버전과 해시에 대해 적용 완료를 확인하면 에이전트가 활성 버전을 기록합니다. |

적용을 중단한 경우 저장된 단계와 같은 정책 원본을 기준으로 이어서 처리합니다. 수용한 최고 버전과 실제 활성 버전은 적용 도중 서로 다를 수 있습니다. [버전과 원본 보존](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-agent/src/domain.rs#L50) · [동기화 및 적용](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-agent/src/sync_v2.rs#L149) · [브로커 원장](https://github.com/no-adlockdown/nal-broker/blob/e8ea78c642cd1feadf97a470c3a370edb012e39e/crates/win-broker/src/windows/ledger.rs#L163)

### Windows 실행 정책

- **WDAC** — 복구 매니페스트를 생략한 감사 정책은 서명된 XML을 단말에서 ConfigCI로 변환합니다. 복구 키트를 쓰는 경로는 준비한 정상·비상 정책 파일과 대상 빌드를 검증합니다. `.cip` 적용에는 단말의 지원 기능에 따라 CiTool, WMI Bridge 또는 파일 배치와 RefreshPolicy를 사용합니다.
- **AppLocker** — v2 에이전트는 규칙 모음별로 로컬 그룹 정책과 실효 정책을 확인합니다. 두 정책이 다르거나 기존 규칙에 관리 범위 밖의 변경이 있으면 적용을 중지합니다. 적용 후에는 결과를 다시 확인합니다.

[Windows별 적용 조건](windows-compat.md) · [AppLocker 처리](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/wdac-engine/src/windows.rs#L222) · [WDAC 설치와 검증](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/wdac-engine/src/windows.rs#L368) · [감사 정책 변환](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/wdac-engine/src/windows.rs#L485)

### 파일 권한과 로컬 관리자 구성

폴더 권한은 등록한 NTFS 루트에서 관리합니다. 에이전트는 고정한 핸들과 파일 식별자로 대상을 대조하고 변경 전 권한과 적용할 권한을 기록합니다. 사용 기간이 끝나거나 정책에서 대상이 빠지면 남은 부여 내역을 반영해 접근 제어 목록을 다시 계산합니다. 하위 항목 중 제외된 대상이나 충돌, 이미 열린 핸들은 별도 확인이 필요합니다.

로컬 Administrators 그룹 정비에는 앞서 수집한 감사 목록과 유지할 복구 관리자가 필요합니다. 구성원 변경 후 결과를 다시 읽습니다. 이미 발급된 사용자 토큰과 다음 로그인 시 받을 권한은 구분해서 확인합니다.

[NTFS 처리](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-agent/src/acl_windows.rs#L343) · [권한 재계산](https://github.com/no-adlockdown/nal-winbase/blob/d9331dd83c5b0d9da45a1824ab92c6b41cf0d187/crates/win-acl/src/lib.rs#L269) · [로컬 관리자 관리](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-agent/src/admins.rs)

## 이벤트 수집과 감사

현재 공개 에이전트는 `wevtutil qe`로 아래 네 채널을 주기적으로 읽습니다. Windows에서 해당 로그를 생성하도록 구성해야 합니다.

| 채널 | 수집하는 이벤트 ID |
|---|---|
| CodeIntegrity / Operational | 3076, 3077 |
| AppLocker / EXE and DLL | 8002, 8003, 8004 |
| AppLocker / MSI and Script | 8005, 8006, 8007 |
| Security | 4688 |

1. 에이전트는 각 채널의 마지막 레코드를 다시 읽어 이전 위치와 비교합니다. 연결 관계를 확인할 수 없으면 `NAL.Telemetry` 이벤트로 공백 가능성을 알립니다. 이 기록만으로 유실 건수를 계산할 수는 없습니다.
2. Windows 이벤트 묶음과 채널별 읽기 위치를 같은 SQLite 트랜잭션에 저장합니다. 대기열 상한은 4,096묶음입니다. 브로커에서 받은 감사 기록은 묶음 ID를 확인한 뒤 대기열에 넣습니다.
3. 단말별 순번과 이전 묶음의 해시를 포함해 `ReportEvents`로 보냅니다. 마지막 순번과 해시가 일치하는 서버 응답을 받으면 대기열에서 제거합니다. 응답을 잃으면 같은 묶음을 재전송할 수 있습니다.
4. 승인서 설치·차감·실패 영수증은 별도 순번으로 `Heartbeat`에 실립니다. [관리자 화면에서 실행 결과를 대조](../manual/admin.md#실행-결과-대조)할 때 요청 ID와 실행 기록을 함께 봅니다.

[채널과 필터](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-telemetry/src/lib.rs#L151) · [채널별 조회](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-telemetry/src/lib.rs#L300) · [브로커 기록 인계](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-agent/src/sync_v2.rs#L39) · [서버 저장](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/lib.rs#L239)

## 장애와 복구

서비스 재시작과 정책 복구는 별개입니다. Windows 서비스 제어 관리자, 상대 서비스 점검과 `BootHealthGuard`가 중지된 서비스의 재기동을 지원합니다. 정책 오류에 대비해서는 사전에 단말에 맞는 복구 자료를 준비해야 합니다. 독립 실행 파일 `nal-recover.exe`는 두 서비스가 중지된 상태에서 서명된 복구 자료를 검증하고 비상 정책을 적용합니다.

[독립 복구기](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-agent/src/recover.rs) · [운영 절차](../manual/operator.md#백업과-복원) · [초기 에이전트 설계 원문](https://github.com/no-adlockdown/no-adlockdown/blob/9f06d3ca2b84e5ffe38b89482ea923b62094b84e/docs/architecture/windows-agent.md)
