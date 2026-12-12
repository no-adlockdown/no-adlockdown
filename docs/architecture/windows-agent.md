# Windows 에이전트 (`nal-agent`) 설계

- 상위 문서: [architecture.md](../architecture.md)
- 관련: [windows-compat.md](windows-compat.md) (OS별 배포 어댑터), [epm-broker.md](epm-broker.md) (브로커), [policy-model-and-protocol.md](policy-model-and-protocol.md) (번들·프로토콜), [threat-model.md](threat-model.md)

## 1. 프로세스 구성

| 프로세스 | 서비스 이름 | 계정 | 시작 | 역할 |
|---|---|---|---|---|
| `nal-agent.exe` | `NalAgent` | LocalSystem | 자동 | 서버 통신, 번들 검증·캐시, OS 기능 탐지, WDAC·AppLocker·시스템 설정 오케스트레이션, 이벤트·ETW 수집, 하트비트, 변조 탐지, 브로커 감시 |
| `nal-broker.exe` | `NalBroker` | LocalSystem | 자동 | 사용자 IPC, 상승·하강 판정과 토큰 발급, 세션별 트레이 기동, 에이전트 감시 ([epm-broker.md](epm-broker.md)) |
| (조건부) `nal-tokend.exe` | `NalTokenSvc` | 가상 서비스 계정 | 수동(브로커 요청 시) | Q1에서 E2(`NtCreateToken`)를 채택할 때만. `SeCreateTokenPrivilege`만 가진 토큰 발급 전용 |

**두 서비스로 나누는 이유 [결정 A13].** 에이전트는 네트워크 입력과 XML·이벤트 파싱이라는 넓은 공격면을 가진다. 브로커는 사용자 세션 입력과 토큰 발급이라는 고위험 기능을 가진다. 둘을 나누면 한쪽 결함이 다른 쪽 기능으로 바로 이어지지 않고, 서로를 감시해 한쪽이 멈추면 다른 쪽이 서버에 알린다. 두 프로세스는 같은 신뢰 수준(SYSTEM)이므로 이것은 결함 격리이지 권한 분리는 아니다.

**파일 배치**

| 경로 | DACL (소유자 SYSTEM) | 내용 |
|---|---|---|
| `%ProgramFiles%\NAL\` | SYSTEM 모든 권한, Administrators·Users 읽기·실행 | 서명된 바이너리 |
| `%ProgramData%\NAL\state\` | SYSTEM만 | 현재·직전 번들(서명 봉투 원본), 버전 카운터, 시간 앵커, 에이전트 신원(인증서, 키 참조) |
| `%ProgramData%\NAL\spool\` | SYSTEM만 | 이벤트 전송 대기열(SQLite, 해시 체인) |
| `%ProgramData%\NAL\wdac\` | SYSTEM만 | XML 해시별 `.cip` 컴파일 캐시 |
| `%ProgramData%\NAL\Staging\`, `ElevTemp\` | SYSTEM·Administrators 쓰기, 요청 사용자 읽기·실행(하위 폴더 단위) | 브로커 스테이징 ([epm-broker.md §4](epm-broker.md#4-실행-시점-toctou-방지)) |

Administrators에 쓰기 권한을 주지 않는 이유: NAL 상승 토큰에는 Administrators가 들어 있다. 상승 템플릿은 `SeTakeOwnership`, `SeRestore`, `SeBackup`을 삭제하므로 상승된 앱이 이 폴더와 서비스 레지스트리 키의 DACL을 우회할 수 없다.

## 2. 내부 모듈

```mermaid
flowchart LR
    subgraph AGENT["nal-agent (tokio 런타임)"]
        SVC["서비스 수명주기 (windows-service)"]
        ENR["등록·신원 (CSR, TPM 키)"]
        TR["전송 (tonic gRPC, mTLS)"]
        BS["번들 저장소 (서명 검증, 롤백 방지, 시간 앵커)"]
        CAP["OS 기능 탐지 (OsCapabilities)"]
        ORC["오케스트레이터 (기대 상태 조정 루프)"]
        WD["WDAC 어댑터 (CiTool / CSP Bridge / FileDrop)"]
        ALK["AppLocker 어댑터 (CSP Bridge)"]
        SYSCFG["시스템 설정 (감사 정책, AppIDSvc, UAC, 로컬 관리자)"]
        TEL["수집기 (EvtSubscribe, ETW)"]
        SP["스풀 (SQLite)"]
        TP["변조 탐지·하트비트"]
        BL["브로커 링크 (SYSTEM 파이프)"]
        SVC --> ENR --> TR
        TR --> BS --> ORC
        CAP --> ORC
        ORC --> WD
        ORC --> ALK
        ORC --> SYSCFG
        BS --> BL
        TEL --> SP --> TR
        TP --> TR
        BL --> SP
    end
```

| 모듈 | 크레이트 | 비고 |
|---|---|---|
| 서비스 수명주기 | `win-agent` (`windows-service`) | 사전 종료 알림, 세션 변경 알림은 브로커가 처리 |
| 등록·신원 | `win-agent`, `win-common::crypto` | NCrypt "Microsoft Platform Crypto Provider"로 TPM 키 생성(내보내기 불가). TPM이 없으면 소프트웨어 키를 SYSTEM 사용자 범위 DPAPI로 보호 |
| 번들 저장소 | `common-crypto`, `common-policy` | 순수 Rust, Linux에서 테스트 |
| WDAC·AppLocker 어댑터 | `wdac-engine` | OS별 차이 흡수 ([windows-compat.md §2](windows-compat.md#2-wdac-정책-배포갱신-경로의-os별-차이)) |
| 수집기 | `win-telemetry` | `EvtSubscribe` + 북마크, `ferrisetw` |

## 3. 정책 수신·서명 검증·로컬 캐시

자세한 형식은 [policy-model-and-protocol.md §4, §6](policy-model-and-protocol.md#4-정책-서명과-검증-흐름)에 있다. 에이전트 쪽 요점만 정리한다.

1. **받은 바이트를 그대로 저장한다.** 서명 검증은 받은 봉투 바이트에 대해 하고, 저장도 같은 바이트로 한다. 재직렬화하지 않는다.
2. **검증 순서**: 봉투 형식 → 키 인증서(설치 시 고정된 루트 공개키로 서명, 용도·유효기간) → 번들 서명 → 대상 호스트·호스트 그룹 일치 → 버전 > 저장된 최고 버전 → `not_before` ≤ 신뢰 시각 → 스키마 버전 지원 여부.
3. **원자적 교체**: `bundle.new`에 쓰고 플러시한 뒤 `MoveFileExW(MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH)`로 `bundle.cur`를 교체한다. 직전 번들은 `bundle.prev`로 남겨 적용 실패 시 되돌린다.
4. **롤백 방지 카운터**: 최고 버전을 레지스트리(SYSTEM 전용 키)와 `state\` 파일 두 곳에 쓰고 큰 값을 쓴다. M3에 TPM NV 카운터를 검토한다.
5. **기밀성**: 번들에 비밀은 거의 없다(규칙과 해시). 무결성은 서명이 담당하고 기밀성은 SYSTEM 전용 ACL로 충분하다. 단, 오프라인 일회성 코드용 호스트 비밀(M3)은 SYSTEM 사용자 범위 DPAPI(머신 범위 플래그 사용 안 함) 또는 TPM 봉인으로 보호한다.

## 4. 오케스트레이션 엔진

### 4.1 기대 상태 조정 루프

```mermaid
flowchart TD
    T["트리거: 새 번들 / 60분 주기 / 레지스트리·폴더 변경 알림 / 부팅"] --> D["기대 상태 계산 (번들 + OsCapabilities + 호스트 단계)"]
    D --> O["실제 상태 관측 (WDAC 활성 목록, AppLocker 실효 정책, 서비스·감사 설정, 로컬 관리자)"]
    O --> C{"차이?"}
    C -->|없음| R["하트비트에 일치 보고"]
    C -->|있음| P["적용 계획 (순서·재부팅 필요 여부)"]
    P --> A["적용 (계층별 어댑터)"]
    A --> V["재관측·검증"]
    V -->|성공| R
    V -->|실패| F["직전 번들로 되돌리기 시도 + 서버 경보"]
```

**적용 순서** (실행 중단을 막기 위한 순서):

1. 감사 정책, AppIDSvc 시작 같은 **전제 조건**
2. **넓히는 변경 먼저**: WDAC 보충 정책 추가 → AppLocker 허용 추가
3. **좁히는 변경 나중**: AppLocker 거부·허용 제거 → WDAC 기본 정책 강화
4. 재부팅이 필요한 변경은 마지막에 예약
5. 브로커 규칙 세트 교체(브로커가 직접 서명 검증)

이 순서는 I-1 불변식(AppLocker 허용 ⊂ WDAC 허용, [windows-compat.md §4.1](windows-compat.md#41-역할-분담-결정))이 적용 중간에도 깨지지 않게 한다.

### 4.2 WDAC 처리

1. 번들의 정규화 XML 해시로 `wdac\` 캐시를 찾는다. 없으면 로컬 컴파일(1차 안 A): `powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "ConvertFrom-CIPolicy -XmlFilePath <x> -BinaryFilePath <y>"`를 SYSTEM으로 실행하고 시간 제한(60초)을 둔다. `powershell.exe`의 서명은 실행 전에 확인한다.
2. 번들에 서버가 만든 `.cip`(M3 안 C)가 있으면 그것을 쓰고, 로컬 컴파일 결과는 비교용으로만 쓴다.
3. `WdacDeployer::upsert`로 적용하고 `ApplyOutcome`을 기록한다.
4. 활성 목록을 다시 읽어 정책 ID별 버전·해시가 기대와 같은지 확인한다.
5. 컴파일한 `.cip`의 SHA-256과 OS 빌드를 하트비트로 보고한다(서버가 결정성·변조 대조).

### 4.3 AppLocker 처리

1. 번들의 AppLocker XML 템플릿에서 상승 표식 SID 자리(`{{NAL_ELEVATED_SID}}`)를 로컬 그룹 `NAL Elevated Context`의 SID로 치환한다. 치환 대상은 이 자리 하나뿐이며 나머지 바이트는 서명된 그대로다.
2. 규칙 모음별(EXE, MSI, Script, StoreApps)로 AppLocker CSP 노드(`.../ApplicationLaunchRestrictions/NAL/<모음>/Policy`)에 WMI Bridge로 쓴다.
3. 실효 정책을 다시 읽어 정규화 해시를 비교한다.
4. AppIDSvc가 실행 중인지 확인한다.

### 4.4 시스템 설정 관리

| 설정 | 방법 | 목적 |
|---|---|---|
| 프로세스 생성 감사 (4688) + 명령줄 포함 | `AuditSetSystemPolicy`(Process Creation 하위 범주), `ProcessCreationIncludeCmdLine_Enabled=1` | 디스커버리, 상관분석 |
| AppIDSvc | 시작 유형 자동, 상태 감시 | AppLocker 집행 전제 |
| `ConsentPromptBehaviorUser` | 단계 3 이후 정책값 적용 (Q9) | UAC 자격 증명 프롬프트 대신 NAL 신청 유도 |
| 로컬 Administrators 구성원 | `NetLocalGroupGetMembers` / `NetLocalGroupDelMembers` / `NetLocalGroupAddMembers`. 서버 정책의 허용 구성원(예: Domain Admins, `NAL-ITAdmins`, LAPS 관리 내장 관리자) 외 제거. 모드: 보고 / 강제. 4732·4733 이벤트로 즉시 재확인 | 권한 회수·재부여 |
| 시간 제한 관리자 재부여 | 구성원 추가 + 만료 시 제거 (다음 로그온부터 효력) | adLockDown "관리자 권한 재부여" 대응 |
| `NAL Elevated Context` 로컬 그룹 | 설치 시 생성, 구성원 없음 유지 | 상승 표식 SID |

도메인 GPO의 "제한된 그룹" 같은 정책이 로컬 Administrators를 덮어쓰면 서로 되돌리는 경합이 생긴다. 에이전트는 같은 변경이 반복되는 것을 감지하면 강제를 멈추고 서버에 충돌을 보고한다.

## 5. 감사·디스커버리 수집

### 5.1 수집원

| 출처 | 이벤트 | 용도 |
|---|---|---|
| `Microsoft-Windows-CodeIntegrity/Operational` | 3076(감사: 막혔을 것), 3077(차단), 3089(서명 정보), 3033/3034(서명 수준 미달), 3099(정책 활성화) | WDAC 디스커버리·차단 알림·정책 적용 확인 |
| `Microsoft-Windows-AppLocker/EXE and DLL` | 8002(허용), 8003(감사), 8004(차단) | 사용자별 디스커버리·차단 |
| `Microsoft-Windows-AppLocker/MSI and Script` | 8005, 8006, 8007 | 같음 |
| `Microsoft-Windows-AppLocker/Packaged app-Execution` | 8020, 8021, 8022 | 같음 |
| `Security` | 4688(프로세스 생성, **TokenElevationType**, 명령줄), 4689, 4624(로그온 유형, S4U 포함), 4696(1차 토큰 할당), 4732/4733(로컬 그룹 구성원), 4616(시간 변경), 4719(감사 정책 변경), 1102(로그 삭제) | 상승 실행 탐지, 상관분석, 변조 탐지 |
| `System` | 7045(서비스 설치), 7040(시작 유형 변경), 7036(상태 변경) | 변조 탐지 |
| ETW `Microsoft-Windows-Kernel-Process` | ProcessStart/Stop (이미지, 부모 PID, **이벤트 헤더의 생성자 PID**) | 실시간 프로세스 트리, 부모 PID 위조 탐지, consent.exe 기동 감지 |
| 브로커 | [epm-broker.md §9](epm-broker.md#9-감사-이벤트-브로커-발생) | EPM 감사 |

- 이벤트 로그는 `EvtSubscribe`와 **북마크**로 읽어 재시작해도 빠짐없이 이어 읽는다. 실시간성이 필요한 프로세스 트리만 ETW를 쓴다.
- **부모 PID 위조 탐지**: Kernel-Process ProcessStart 이벤트의 `ParentProcessID` 필드는 `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS`로 위조할 수 있지만, 이벤트 헤더의 프로세스 ID는 실제 생성 호출자다. 둘이 다르면 `ParentSpoofDetected`로 표시한다 **[랩 검증 필요]**. NAL은 부모 프로세스를 허용 판정 근거로 쓰지 않는다.

### 5.2 디스커버리 데이터 흐름

| 단계 | 근거 이벤트 | 서버 산출물 |
|---|---|---|
| 단계 2 (사용자가 아직 관리자) | 3076, 8003, 8006, 4688 | **실행 인벤토리**(파일 ↔ 사용자·기기·횟수, 해시·서명자·제품·버전), **관리자 권한으로 실행된 앱 목록**(4688 `TokenElevationType=%%1937`(Full) 또는 High 레이블), 규칙 후보(게시자 > 해시 > 경로 순 선호) |
| 단계 3~4 (표준 사용자) | 3077, 8004, 8007, consent.exe 기동 | 차단 통계, "권한 부족" 후보, 트레이 알림 |

규칙 후보는 이벤트에 들어 있는 OS 해시값(Authenticode)과 서명자 정보를 그대로 쓴다([windows-compat.md §3.5](windows-compat.md#35-해시-규칙의-해시-종류)).

### 5.3 스풀과 전송

- 이벤트는 정규화(공통 스키마) 후 SQLite 스풀에 넣는다. 레코드마다 단조 증가 시퀀스와 직전 레코드 해시를 넣어 **해시 체인**을 만든다. 서버는 받은 마지막 해시를 하트비트 응답으로 돌려주고, 에이전트는 그 지점까지만 지운다(로컬 삭제 공격 탐지).
- 같은 파일·사용자·결과의 디스커버리 이벤트는 시간 창(예: 10분) 안에서 합쳐 횟수로 보낸다. 서버 부하와 개인정보 노출을 줄인다.
- 스풀 크기 상한(예: 200 MB)을 넘으면 디스커버리부터 버리고 보안 이벤트(차단, 변조, 상승)는 끝까지 보존한다.
- 명령줄은 정책에 따라 마스킹 규칙(예: `-p`, `password=` 뒤 값)을 적용한다.

## 6. 자기보호와 변조 탐지 (커널 드라이버 없이)

> [!IMPORTANT]
> 커널 콜백(`ObRegisterCallbacks` 등)과 PPL이 없으므로 **진짜 관리자 권한을 가진 공격자를 막을 수는 없다.** 목표는 (1) 표준 사용자는 아무것도 못 바꾸게, (2) NAL 상승 컨텍스트는 바꾸기 어렵게, (3) 무엇이든 바뀌면 **서버가 반드시 알게** 하는 것이다.

| 층 | 장치 | 막는 대상 |
|---|---|---|
| L1 OS 집행 지속성 | WDAC·AppLocker 정책은 OS에 저장되므로 에이전트를 멈춰도 차단이 계속된다(fail-closed). WDAC는 안전 모드에서도 집행된다 | 에이전트 중지로 차단 해제 |
| L2 서비스·레지스트리 DACL | 서비스 객체 DACL: Administrators는 조회만(중지·구성 변경·삭제 불가). `HKLM\SYSTEM\CurrentControlSet\Services\Nal*` 키 소유자 SYSTEM, Administrators 읽기만 | 표준 사용자, 특권이 삭제된 상승 컨텍스트 |
| L3 파일 DACL + WDAC 서명 규칙 | 설치·상태 폴더는 SYSTEM 쓰기만. NAL 바이너리는 WDAC의 NAL 서명자 규칙으로만 허용되므로 바꿔치기한 바이너리는 실행되지 않는다 | 바이너리 교체 |
| L4 프로세스 완화 | 시작 직후 `SetProcessMitigationPolicy`: 동적 코드 금지(ACG), 확장 지점 비활성화, 원격·Low 레이블 이미지 금지, System32 우선, 엄격한 핸들 검사, **Microsoft 서명 DLL만 로드**(정적 링크 Rust 바이너리는 시스템 DLL만 쓰므로 가능 **[랩 검증 필요]**). 빌드 시 CFG(`-C control-flow-guard`) | DLL 주입, 메모리 조작 |
| L5 상호 감시 | 에이전트 ↔ 브로커 상호 감시(상대 서비스 재시작 + 서버 보고), SCM 실패 시 재시작 동작, SYSTEM 예약 작업 `NAL Health`(15분) | 서비스 중지 |
| L6 안전 모드 | `SafeBoot\Minimal`, `SafeBoot\Network`에 서비스 등록 → 안전 모드에서도 실행되어 부팅 사실과 상태를 보고 | 안전 모드 부팅으로 AppLocker 우회 |
| L7 변경 감시 | `RegNotifyChangeKeyValue`: NAL 서비스 키, NAL 바이너리의 IFEO 키(`Debugger`, `GlobalFlag`, `SilentProcessExit`), `SafeBoot`, `Control\CI`, AppLocker 정책 키. `ReadDirectoryChangesW`: `CiPolicies\Active`, `%ProgramData%\NAL`. 이벤트: 7045, 7040, 7036(NAL 중지), 4719, 1102, 4616, 4732 | 무단 설정 변경 |
| L8 상태 증명 하트비트 | 5분 주기. NAL 바이너리 해시, 서비스 구성 해시, WDAC 활성 목록, AppLocker 실효 정책 해시, 로컬 Administrators 구성원, 감사 정책, UAC 설정, 보안 기준 상태(Secure Boot, BitLocker, HVCI, 취약 드라이버 차단 목록, LSA 보호)를 보낸다. 서버는 기대 상태와 비교하고, **하트비트 누락**을 경보한다 | 은밀한 비활성화 |
| L9 보안 기준 권장 | Secure Boot, BitLocker(오프라인 디스크 변조 방지), HVCI, 취약 드라이버 차단 목록 **[M14]**, LSA 보호. NAL이 강제하지는 않고 준수 여부를 보고 | 물리 접근, BYOVD |
| L10 (M3) 서명된 WDAC 정책 | 관리자도 재부팅·서명 없이 정책을 제거하지 못함 | 관리자 권한으로 WDAC 제거 |

**남는 위험(인정하는 한계)**: 진짜 관리자, 상승 컨텍스트에서 악용된 앱(서비스 생성 API 직접 호출 등), 커널 취약점, BitLocker 없는 물리 접근. 이 경우 L7·L8로 **탐지**하는 것이 목표다. 상세는 [threat-model.md](threat-model.md).

## 7. 설치·업데이트

- **MSI**(WiX, `cargo-wix` 또는 WiX v4 직접): 서비스 등록, DACL 설정, `NAL Elevated Context` 그룹 생성, 우클릭 verb 등록, 루트 공개키·서버 주소·등록 토큰(속성) 기록. SCCM, Intune, GPO 소프트웨어 설치, 수동 설치 모두 지원.
- **등록 토큰**: 짧은 수명, 호스트 그룹 범위, 사용 횟수 제한. 설치 로그에 남지 않도록 MSI 속성을 숨김 처리.
- **업데이트**(M3): 서버 번들의 `agent_target {version, msi_sha256}` → 에이전트가 서버에서 MSI를 받아 Authenticode 서명자 = NAL 서명자, 해시 = 번들 값인지 확인 → SYSTEM으로 `msiexec` 실행. 새 버전이 10분 안에 건강 보고를 못 하면 예약 작업이 이전 MSI로 되돌린다.
- **제거**: 서버가 서명한 "해제 명령"이 있어야 정책(WDAC·AppLocker·로컬 관리자 강제)을 원복하고 제거한다. 그렇지 않은 제거(관리자 강제 삭제)는 L8 하트비트 누락으로 탐지한다.

## 8. 자원 예산 (목표)

| 항목 | 목표 |
|---|---|
| 상시 CPU | 평균 1% 미만 (이벤트 폭주 시 수집 샘플링) |
| 메모리 | 에이전트 60 MB, 브로커 30 MB, 트레이 20 MB 이하 |
| 네트워크 | 하트비트 5분, 이벤트 배치 30초 또는 500건 |
| 상승 처리 지연 | 확인 UI까지 1초 이내 (스테이징 복사 제외) |
| WDAC 로컬 컴파일 | 정책당 10초 이내 (캐시 적중 시 0) |
