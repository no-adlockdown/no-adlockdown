# Windows 실행 브로커와 사용자 도구

[전체 구성](../architecture.md) · [신청 절차](../manual/request.md) · [승인 후 실행](../manual/run.md) · [확인한 소스](rust-workspace.md#공개-소스-기준)

`nal-tray.exe`가 신청과 결재 현황을 표시하고 `nal-run.exe`가 명령줄에서 요청을 보냅니다. LocalSystem 서비스 `NalBroker`는 사용자용 명명된 파이프에서 실제 요청자와 세션을 확인합니다. 정책과 결재 결과는 `NalAgent`와 연결한 서비스 전용 파이프로 받습니다.

## 일회성 실행 승인을 받은 경우

1. 사용자가 탐색기에서 프로그램과 인자를 지정합니다. 브로커는 파일과 사용자 정보를 수집하고, 에이전트는 서버에 신청한 뒤 결재 결과를 조회합니다.
2. 브로커가 서명된 승인서를 설치하면 트레이에서 해당 요청을 선택해 실행할 수 있습니다. 사용자가 실행을 요청할 때 브로커는 활성 정책의 해시, 단말·사용자·세션, 최종 경로, 볼륨과 파일 ID, 전체 SHA-256과 인자를 다시 대조합니다.
3. 동의가 필요하면 서명을 확인한 트레이가 높은 무결성 수준(High IL)의 확인 창을 표시합니다. 동의 취소는 사용 횟수 차감 전에 처리됩니다.
4. 브로커가 정책과 만료 여부를 다시 확인하고 사용 횟수를 원장에 기록합니다. 상승 실행에는 같은 사용자 SID를 유지하는 Windows S4U 토큰을 사용합니다. 프로세스를 일시 중단 상태로 생성하고 이미지 식별자를 확인한 뒤 실행을 재개합니다.
5. 브로커는 프로세스 ID 또는 실패 결과를 기록합니다. 차감 이후 실행이 실패하면 일회권은 이미 소진된 상태입니다. [설치·차감·실패 구분](../architecture.md#단기-실행)을 참고하세요.

직접 허용된 실행은 해당 규칙을 따릅니다. 단기 승인서가 필요한 규칙은 서버의 유효한 서명 시각과 남은 횟수 등 실행 조건도 충족해야 합니다. 연결이 끊겼을 때 트레이에 남은 목록은 조회용입니다.

[요청과 실행 검증](https://github.com/no-adlockdown/nal-broker/blob/e8ea78c642cd1feadf97a470c3a370edb012e39e/crates/win-broker/src/windows/service/m2_service.rs#L749) · [토큰 구성](https://github.com/no-adlockdown/nal-broker/blob/e8ea78c642cd1feadf97a470c3a370edb012e39e/crates/win-broker/src/windows/token.rs#L170) · [프로세스 실행](https://github.com/no-adlockdown/nal-broker/blob/e8ea78c642cd1feadf97a470c3a370edb012e39e/crates/win-broker/src/windows/launch.rs#L245) · [실행 영수증](https://github.com/no-adlockdown/nal-broker/blob/e8ea78c642cd1feadf97a470c3a370edb012e39e/crates/win-broker/src/m2/receipts.rs#L78)

아래 기록은 구현 전 검토한 토큰 대안, UI와 통신 설계입니다. 현재 지원 범위는 위 절차와 [브로커 배포 안내](https://github.com/no-adlockdown/nal-broker/blob/e8ea78c642cd1feadf97a470c3a370edb012e39e/README.md)를 기준으로 확인하세요.

<details>
<summary>초기 설계와 검토 항목 보기 · 2026년 12월 5일</summary>

- 상위 문서: [architecture.md](../architecture.md)
- 관련: [threat-model.md](threat-model.md), [windows-compat.md](windows-compat.md), [policy-model-and-protocol.md](policy-model-and-protocol.md)

## 1. 목표와 제약

| 목표 | 제약 |
|---|---|
| 로컬 관리자 권한이 회수된 표준 사용자가 **정책이 허용한 프로그램만** 관리자 권한으로 실행 | 커널 드라이버 없음(P1). 프로세스 생성 전 개입 지점이 없다 |
| 관리자 사용자나 IT 관리자의 위험 앱을 **권한 하강**으로 실행 | 같은 세션의 Medium 프로세스는 신뢰할 수 없다 |
| 승인 워크플로와 감사 | Win10과 Win11에서 같은 코드 경로 |
| 상승된 프로세스가 2차 실행·주입·하이재킹의 발판이 되지 않게 | 상승 컨텍스트는 사실상 관리자 동등(심층 방어만 가능) |

## 2. 상승 진입점 (UX)

개입 지점이 없으므로 사용자가 **명시적으로 요청**하는 방식이다 [결정 A5, 주인 확인 Q2].

| 진입점 | 형태 | 1차 | 비고 |
|---|---|---|---|
| 탐색기 우클릭 "NAL: 관리자 권한으로 실행" | `HKLM\SOFTWARE\Classes\{exefile,Msi.Package,mscfile}\shell\NAL.Elevate\command` = `nal-run.exe --elevate "%1" %*` | M2 | Win11은 "추가 옵션 표시" 아래. M3에 `IExplorerCommand` 셸 확장 + 희소 패키지로 최상위 노출 |
| "NAL: 제한된 권한으로 실행" | 같은 방식, `--drop` | M2 | 하강 |
| 관리자가 배포한 바로가기 | `nal-run.exe --rule <rule-id>` (대상 경로는 규칙에 고정) | M2 | 사용자가 경로를 고를 수 없는 가장 안전한 형태 |
| 트레이 앱 | 최근 차단·권한부족 항목에서 "권한 요청" | M2 | 차단 이벤트(3077/8004)와 UAC 프롬프트(consent.exe 기동) 감지로 힌트 표시 |
| 명령줄 | `nal-run.exe --elevate <path> -- <args...>` | M2 | 개발자·헬프데스크용 |
| 투명 자동 상승 | — | **제외** | M3에서 WESP(Win11) 조사 |

`nal-run`은 신뢰하지 않는 클라이언트다. 요청을 브로커로 넘기고 결과(성공, 승인 대기, 거부 사유)를 보여 줄 뿐이다.

**UAC 프롬프트 처리 (주인 확인 Q9).** 표준 사용자가 `requireAdministrator` 앱을 실행하면 Windows는 관리자 자격 증명 프롬프트를 띄운다. 권한 회수 단계 이후에는 `ConsentPromptBehaviorUser=0`(자동 거부)으로 바꾸는 것을 권장한다. 그러면 사용자는 프롬프트 대신 "권한이 필요합니다" 오류를 보고, 트레이가 NAL 신청으로 안내한다. 헬프데스크가 관리자 암호를 직접 입력하는 관행(자격 증명 노출)도 끊는다.

## 3. 상승·하강 토큰 전략

### 3.1 선택지

| 전략 | 같은 사용자 SID | 같은 로그온 세션(LUID) | 오프라인(DC 불가) | API 지위 | 판단 |
|---|---|---|---|---|---|
| **E1. `LsaLogonUser` S4U + `LocalGroups`** | O | X (새 LUID) | **X (도메인 사용자는 S4U2Self에 KDC 필요)** **[랩 검증 필요]** | 문서화 | **1차 기본 (온라인)** |
| E2. `NtCreateToken` 합성 (사용자 LUID 재사용) | O | **O** | O | 비공개 ntdll API, `SeCreateTokenPrivilege` 필요 | M0 스파이크 S3b, 주인 결정 Q1 |
| E3. NAL 관리 로컬 섀도 관리자 계정 + `LogonUser` | X (별도 계정) | X | O | 문서화 | 대안. Administrator protection과 같은 발상. HKCU·프로필이 달라 사용자별 설치가 깨짐 |
| E4. 가상 계정 (Intune EPM 방식 **[S12]**) | X | X | O | 일부 비공개 | 비채택 |
| E5. 커널에서 토큰 수정 (adLockDown 추정 방식) | O | O | O | 드라이버 | P1로 배제 |
| D1. `CreateRestrictedToken` (하강) | O | O | O | 문서화 | **하강 기본** |

> [!WARNING]
> **E1의 대가 두 가지.** (1) 새 로그온 세션이라 상승된 프로세스에는 사용자의 네트워크 자격(Kerberos 티켓, 매핑 드라이브)이 없다. 파일 공유의 설치 파일은 브로커가 사용자 임퍼소네이션으로 읽어 스테이징 폴더에 복사한 뒤 실행해 완화한다(§4). (2) 도메인 사용자의 S4U 로그온은 DC에 연결돼야 하므로 **사외 반출 상태에서는 상승할 수 없다.** 반출 모드에서 상승이 필요하면 E2 또는 E3가 있어야 한다. 그래서 Q1을 주인 결정으로 올렸다.

### 3.2 E1 토큰 구성 절차 (M2 기본)

1. 파이프 임퍼소네이션 토큰에서 사용자 SID, UPN(도메인) 또는 계정명(로컬), 세션 ID, **대화형 로그온 SID**(`SE_GROUP_LOGON_ID`)를 얻는다.
2. `LsaLogonUser`를 호출한다. 도메인 사용자는 `KERB_S4U_LOGON`, 로컬 사용자는 `MSV1_0_S4U_LOGON`. 로그온 유형은 S3 스파이크에서 `Batch`와 `Network` 중 고른다(로그온 권한 검사, UAC 필터링 여부, 결과 IL을 비교). `LocalGroups`에 다음을 넣는다(`SeTcbPrivilege` 필요, SYSTEM 보유):
   - `BUILTIN\Administrators` (S-1-5-32-544)
   - **상승 표식 SID**: 에이전트가 설치 시 만드는 로컬 그룹 `NAL Elevated Context`의 SID. 구성원은 없다. 기기마다 SID가 다르므로 AppLocker XML의 표식 SID 자리는 에이전트가 적용 직전에 치환한다(치환 규칙은 서명된 번들에 포함)
   - 사용자의 **대화형 로그온 SID**: 기존 `WinSta0\Default` 데스크톱 DACL을 그대로 쓰기 위해서다(데스크톱 ACL을 고치지 않음)
   - 템플릿 식별 SID(선택): 감사·AppLocker 세분화용
3. `CreateRestrictedToken(DELETE_PRIVILEGES)`로 템플릿에 없는 특권을 **삭제**한다(삭제된 특권은 그 토큰에서 다시 켤 수 없다).
4. `SetTokenInformation`으로 `TokenSessionId` = 사용자 세션, `TokenIntegrityLevel` = High, `TokenDefaultDacl` = SYSTEM·Administrators·표식 SID(사용자 SID 제외, `isolate_objects` 옵션 기본값)로 설정한다.
5. `CreateEnvironmentBlock` 후 환경을 정화한다(§5.3).

### 3.3 토큰 템플릿

| 템플릿 | 그룹 | 유지 특권 | 삭제 특권 (예) | 자식 정책 | 용도 |
|---|---|---|---|---|---|
| `elev.app` | Admins, 표식, 로그온 SID | `SeChangeNotify`, `SeIncreaseWorkingSet`, `SeTimeZone`, `SeShutdown`, `SeUndock`, `SeSystemtime`(템플릿 옵션), `SeCreateSymbolicLink`(옵션) | `SeDebug`, `SeTcb`, `SeTakeOwnership`, `SeLoadDriver`, `SeBackup`, `SeRestore`, `SeSecurity`, `SeImpersonate`, `SeCreateGlobal`(옵션), `SeAssignPrimaryToken`, `SeRelabel`, `SeManageVolume`, `SeSystemEnvironment`, `SeCreateToken`, `SeTrustedCredManAccess` | 표식 SID AppLocker 규칙 적용 | 설정 도구, 업무용 관리 앱 |
| `elev.app.nochild` | 위와 같음 | 위와 같음 | 위와 같음 | `PROC_THREAD_ATTRIBUTE_CHILD_PROCESS_POLICY`로 자식 생성 금지 | 자식이 필요 없는 앱 (가장 안전) |
| `elev.installer` | 위 + 설치 템플릿 SID | 위 + 설치에 필요한 최소 | 위와 같음 | 표식 SID 규칙 + 설치 임시 폴더 허용 | MSI/EXE 설치 |
| `drop.standard` | Admins를 deny-only로 | 없음 (`DISABLE_MAX_PRIVILEGE`) | 전부 | 상속 | 관리자 사용자의 브라우저 등 |
| `drop.low` | `drop.standard` + Low IL | 없음 | 전부 | 상속 | 위험 문서 열기 |

> [!CAUTION]
> 특권 삭제는 보안 경계가 아니다. Administrators 그룹이 있는 토큰은 서비스 설치, 예약 작업 생성, 시스템 파일 교체 등으로 SYSTEM 권한에 도달할 수 있다. 특권 삭제와 표식 SID 규칙은 **악용 난도를 높이고 흔적을 남기는 심층 방어**다. 이 한계는 [threat-model.md](threat-model.md)에 그대로 적고, 상승 규칙을 최소로 부여하는 운영 원칙으로 보완한다.

### 3.4 설치 템플릿과 Managed Installer (M3)

WDAC 옵션 13(Managed Installer)을 켜면 "관리형 설치 주체"가 쓴 파일은 WDAC가 자동으로 신뢰한다. 브로커 전체를 MI로 지정하면 모든 상승 프로세스가 MI가 되므로 위험하다. 그래서 **설치 템플릿 전용 호스트 실행 파일**(`nal-mi-host.exe`, NAL 서명)만 AppLocker `ManagedInstaller` 규칙으로 지정하고, `elev.installer` 템플릿일 때만 그 호스트를 거쳐 설치 프로그램을 실행한다. 설치된 앱은 WDAC 천장에 자동 포함되지만 AppLocker 사용자 규칙은 별도로 필요하다(의도된 2단 승인).

### 3.5 하강 (DropRights)

- 대상 사용자의 토큰(임퍼소네이션 토큰을 1차 토큰으로 복제)에 `CreateRestrictedToken(DISABLE_MAX_PRIVILEGE, SidsToDisable=[Administrators])`를 적용하고 IL을 Medium 또는 Low로 낮춘다. 같은 LUID와 네트워크 자격이 유지되고 오프라인에서도 동작한다.
- 1차 진입점은 명시적 실행(`--drop`)뿐이다. 관리자 사용자가 브라우저를 늘 하강 실행하게 하려면 관리자가 배포하는 바로가기를 쓴다. 자동 하강은 개입 지점이 없어 1차에서 제외한다.

## 4. 실행 시점 TOCTOU 방지

### 4.1 원칙

1. **검증한 것 = 실행하는 것.** 검증은 경로가 아니라 브로커가 연 **핸들**로 하고, 그 핸들을 프로세스 생성과 사후 검증이 끝날 때까지 쥐고 있는다.
2. **사용자 권한으로 연다.** 대상 파일은 `ImpersonateNamedPipeClient` 상태에서 연다. 사용자가 읽을 수 없는 파일을 브로커에게 대신 읽게 하는 혼동된 대리인(confused deputy) 공격을 막고, 파일 공유도 사용자 자격으로 읽는다.
3. **사용자가 바꿀 수 있는 위치에서는 실행하지 않는다.** 사용자 쓰기 가능 위치의 파일은 SYSTEM 전용 스테이징 폴더로 복사하고 사본을 실행한다.

### 4.2 절차

| 단계 | 동작 | 사용 API (예) |
|---|---|---|
| 1 | 임퍼소네이션 상태로 `CreateFileW(path, GENERIC_READ, FILE_SHARE_READ, ..., FILE_FLAG_OPEN_REPARSE_POINT 없이)` — **쓰기·삭제 공유 거부**. 이미 쓰기 핸들이 있으면 공유 위반으로 실패하므로 "사용 중인 파일" 거부 | `CreateFileW` |
| 2 | `RevertToSelf`. 핸들 정보 확보: 최종 경로, 볼륨 일련번호 + 파일 ID, 하드링크 수 | `GetFinalPathNameByHandleW`, `GetFileInformationByHandleEx(FileIdInfo, FileStandardInfo)` |
| 3 | 쓰기 가능성 검사: 사용자 토큰으로 파일과 상위 디렉터리 체인에 대해 쓰기·삭제·DACL 변경·소유권 권한이 있는지 확인. 사용자가 소유자여도 쓰기 가능으로 본다 | `AccessCheck` (사용자 토큰, 각 객체 SD) |
| 4 | 쓰기 가능 또는 UNC면 **스테이징**: `%ProgramData%\NAL\Staging\<request-id>\` (DACL: SYSTEM·Administrators 모든 권한, 요청 사용자 읽기·실행)에 **원본 핸들에서 읽어** 복사하면서 해시를 동시에 계산. 사본을 다시 쓰기 거부로 열어 해시 재확인. 형제 파일이 필요한 설치 프로그램은 템플릿 옵션으로 디렉터리 단위 복사(크기 상한) | `ReadFile`/`WriteFile`, `CreateFileW` |
| 5 | 해시: 파일 SHA-256, Authenticode SHA-256/SHA-1 (핸들로 매핑한 뷰를 Rust PE 파서로 처리) | `CreateFileMappingW` + `MapViewOfFile` |
| 6 | 서명: 내장 서명은 `WinVerifyTrust`(`WINTRUST_FILE_INFO.hFile` = 핸들), 카탈로그 서명은 `CryptCATAdminCalcHashFromFileHandle2` → `CryptCATAdminEnumCatalogFromHash` → `WINTRUST_CATALOG_INFO.hMemberFile`. 체인에서 리프 주체, 발급자, 중간 CA TBS 해시를 뽑아 게시자 규칙과 비교 | WinTrust, CryptCATAdmin |
| 7 | 버전 리소스(OriginalFilename, ProductName, FileVersion)는 경로 기반 `GetFileVersionInfo` 대신 같은 매핑 뷰에서 파싱 | Rust PE 파서 |
| 8 | MOTW: `Zone.Identifier` 스트림을 읽어 출처(ZoneId, HostUrl)를 얻는다. **MOTW는 제한 조건으로만 쓰고 신뢰 근거로 쓰지 않는다**(사용자가 지울 수 있음) | 스트림 열기 |
| 9 | 규칙 판정 → (승인) → 확인 UI → 토큰 생성 | §3, §6 |
| 10 | 최종 경로(스테이징이면 사본 경로)로 `CreateProcessAsUserW(..., CREATE_SUSPENDED | CREATE_UNICODE_ENVIRONMENT | EXTENDED_STARTUPINFO_PRESENT)`. 명령줄은 브로커가 argv 배열에서 직접 조립(따옴표 규칙 준수) | `CreateProcessAsUserW`, `UpdateProcThreadAttribute` |
| 11 | **사후 동일성 검증**: 생성된 프로세스의 이미지 경로를 얻어 열고 볼륨 일련번호 + 파일 ID가 2단계 값과 같은지 비교. 다르면 `TerminateProcess` 후 보안 이벤트 | `QueryFullProcessImageNameW`, `GetFileInformationByHandleEx` |
| 12 | 잡 객체에 넣고 재개, 감사 이벤트 기록. 원본 핸들은 프로세스 종료 또는 템플릿 지정 시간까지 유지 | `AssignProcessToJobObject`, `ResumeThread` |

쓰기·삭제 공유를 거부한 핸들이 열려 있는 동안 그 파일은 내용 변경, 이름 바꾸기, 삭제가 불가능하고 상위 폴더 이름 바꾸기도 막힌다. 최종 경로는 재분석 지점이 풀린 경로이므로 정션 교체도 효과가 없다. 남는 위험(다른 볼륨 마운트 조작 등)은 11단계 사후 검증이 잡는다. 섹션 핸들로 직접 프로세스를 만드는 방식(`NtCreateProcessEx`)은 프로세스 위장 기법과 같은 모양이라 EDR 오탐을 부르므로 쓰지 않는다.

## 5. 같은 세션 격리, 자식 프로세스, DLL 하이재킹

### 5.1 같은 세션 격리 [결정 A7, 주인 확인 Q3]

| 장치 | 효과 |
|---|---|
| High IL 토큰 | 프로세스·스레드 객체에 High 레이블. 같은 사용자의 Medium 프로세스는 MIC의 no-write-up/no-read-up 때문에 `PROCESS_VM_WRITE`, `CREATE_THREAD` 등으로 열 수 없다 |
| UIPI 유지 | Medium 프로세스가 상승된 창에 메시지 전송, `SendInput` 주입, 훅 설치를 할 수 없다 |
| 기본 DACL에서 사용자 SID 제외 | 상승 프로세스가 만든 커널 객체(섹션, 이벤트, 파이프 등)를 Medium 프로세스가 열 수 없다 |
| 별도 LUID (E1) | 사용자 세션의 DosDevices(드라이브 문자 매핑) 조작이 상승 프로세스에 영향을 주지 않는다 |
| SD 패치 안 함 | adLockDown식 "세션 내 자유 통신"은 하지 않는다. 호환성 예외(예: 특정 앱의 드래그앤드롭)는 정책 플래그로 앱별 허용을 M3에 검토 |

UAC로 상승한 앱과 같은 동작이므로 사용자 경험은 익숙한 수준이다.

### 5.2 자식 프로세스 통제 [결정 A8]

자식 프로세스는 상승 토큰을 상속한다. 커널 콜백 없이 이를 통제하는 장치는 다음과 같다.

1. **상승 표식 SID + AppLocker 규칙** (기본): 표식 SID 대상 AppLocker 규칙으로 상승 컨텍스트 전체(자손 포함)에 다음을 적용한다.
   - 거부: `cmd.exe`, `powershell.exe`, `pwsh.exe`, `powershell_ise.exe`, `wscript.exe`, `cscript.exe`, `mshta.exe`, `regsvr32.exe`, `rundll32.exe`(템플릿 예외 가능), `msbuild.exe`, `installutil.exe`, `certutil.exe`, `bitsadmin.exe`, `schtasks.exe`, `sc.exe`, `reg.exe`, `regedit.exe`, `net.exe`, `net1.exe`, `wmic.exe`, `bcdedit.exe`, `vssadmin.exe`, `explorer.exe`(상승 탐색기 방지) 등. 목록은 Microsoft 권장 차단 규칙 **[M13]**을 기준으로 관리
   - 허용: 규칙이 명시한 앱과 그 보조 실행 파일, 설치 템플릿의 임시 폴더
   - 이로써 상승된 앱의 "열기" 대화상자에서 실행 파일을 고르거나 우클릭으로 셸을 띄워도 AppLocker가 막는다. adLockDown이 DLL 주입으로 했을 것으로 추정되는 "상승된 IE 열기 메뉴 차단"을 OS 집행으로 대체한다.
2. **자식 생성 금지 속성**: `elev.app.nochild` 템플릿은 `PROC_THREAD_ATTRIBUTE_CHILD_PROCESS_POLICY = PROCESS_CREATION_CHILD_PROCESS_RESTRICTED`로 자식 생성을 아예 막는다.
3. **잡 객체**: 모든 상승 프로세스를 잡에 넣고 탈출(breakaway)을 허용하지 않는다. 완료 포트의 `JOB_OBJECT_MSG_NEW_PROCESS`로 **모든 자손 PID를 부모 PID 위조와 무관하게** 기록한다. 시간 제한 상승은 만료 시 경고 후 잡 전체를 종료한다(`KILL_ON_JOB_CLOSE`).
4. **WDAC 천장**: 자식이 무엇이든 WDAC 허용 목록 밖의 코드는 실행되지 않는다.

### 5.3 DLL 하이재킹·환경 정화

| 위협 | 대응 |
|---|---|
| 앱 폴더 DLL 심기 (다운로드 폴더 설치 프로그램 옆 `version.dll` 등) | 스테이징 복사로 앱 폴더 자체를 관리자 전용으로 만든다. WDAC가 기기 전체 DLL을 통제한다 |
| 원격·Low 레이블 이미지 로드 | `PROCESS_CREATION_MITIGATION_POLICY_IMAGE_LOAD_NO_REMOTE_ALWAYS_ON`, `..._NO_LOW_LABEL_ALWAYS_ON` |
| 검색 순서 | `..._IMAGE_LOAD_PREFER_SYSTEM32_ALWAYS_ON` (템플릿 옵션, 호환성 확인 필요) |
| 확장 지점 (AppInit DLL, 레거시 IME 등) | `..._EXTENSION_POINT_DISABLE_ALWAYS_ON` (템플릿 옵션) |
| `PATH`의 사용자 쓰기 가능 폴더 | 환경 블록의 `PATH`에서 사용자 쓰기 가능 항목 제거. 시스템 `PATH` + 템플릿 지정 항목만 |
| `TEMP`/`TMP` 심기 | 상승별 임시 폴더 `%ProgramData%\NAL\ElevTemp\<id>` (SYSTEM·Administrators만 쓰기). 설치 프로그램이 풀어 놓은 파일을 Medium 악성코드가 바꿔치기할 수 없다 |
| 현재 디렉터리 | 스테이징 폴더 또는 `%SystemRoot%\System32` |
| HKCU 설정·플러그인 경로 (사용자가 쓸 수 있음) | 근본 해결 불가(E1·E2 모두 같은 사용자 하이브). M2 옵션: 표식 SID 대상 AppLocker DLL 규칙으로 `%OSDRIVE%\Users\*` DLL 로드 거부. DLL 규칙 모음은 성능 비용이 있어 랩 측정 후 결정 |
| MSI 커스텀 액션 | Windows Installer 서비스가 SYSTEM으로 실행하는 커스텀 액션은 NAL이 통제할 수 없다. MSI 상승은 해시·게시자 규칙으로만 허용하고 경로 규칙은 금지 |

## 6. 상승 처리 순서

```mermaid
sequenceDiagram
    autonumber
    participant R as nal-run (Medium)
    participant B as nal-broker (SYSTEM)
    participant A as nal-agent (SYSTEM)
    participant C as 확인 UI (High IL)
    participant P as 상승 프로세스
    R->>B: 연결 (SQOS=Impersonation), 서버 PID 검증 후 ElevateRequest{argv, cwd, rule_hint}
    B->>B: 클라이언트 토큰 확보, 세션·속도 제한 확인
    B->>B: 임퍼소네이션으로 파일 열기 (쓰기·삭제 공유 거부), §4 검증, 필요 시 스테이징
    B->>B: 규칙 판정 (사용자·그룹 SID, 파일 속성, 인자 제약, MOTW 조건, 유효기간, 오프라인 상태)
    alt Deny
        B-->>R: 거부 + 사유 + 신청 가능 여부
    else 승인 필요
        B->>A: ApprovalRequest (사유 포함)
        A-->>B: 대기 토큰
        B-->>R: "승인 대기" (트레이가 상태 추적)
        A-->>B: 서명된 Grant (서버 발급, 브로커가 직접 서명 검증)
    end
    B->>C: 확인 UI 기동 (사용자 토큰, High IL), 요청 nonce 전달
    C-->>B: 확인 + 사유 (브로커가 만든 PID인지 검증)
    B->>B: 토큰 생성 (§3), 환경 정화, 완화 속성
    B->>P: CreateProcessAsUser (일시 중지)
    B->>B: 이미지 동일성 검증, 잡 할당
    B->>P: 재개
    B->>A: ElevationLaunched 이벤트 (해시 체인)
    P-->>B: 자손 생성·종료 (잡 알림)
    B->>A: ChildProcess / Exited 이벤트
```

판정 결과 종류: `Allow`(확인 없이 즉시, 관리자가 배포한 바로가기 등), `AllowWithConsent`(확인 UI), `AllowWithJustification`(사유 입력 필수), `RequireApproval`(서버 승인), `Deny`. 오프라인이면 `RequireApproval`은 오프라인 일회성 코드 입력(M3)으로 바뀐다.

## 7. IPC 설계

### 7.1 채널

| 채널 | 이름 | DACL·옵션 | 상대 검증 |
|---|---|---|---|
| 사용자 → 브로커 | `\\.\pipe\NAL.Broker.v1` | SYSTEM 모든 권한, Interactive Users 읽기·쓰기(인스턴스 생성 권한 없음), 네트워크 거부, 기본 Medium 레이블(Low IL·AppContainer 차단), `PIPE_REJECT_REMOTE_CLIENTS`, 첫 인스턴스는 `FILE_FLAG_FIRST_PIPE_INSTANCE` | 서버: `GetNamedPipeClientProcessId` + `ImpersonateNamedPipeClient` → `OpenThreadToken`으로 사용자·세션·그룹. 클라이언트: 첫 쓰기 전에 `GetNamedPipeServerProcessId` == SCM이 보고한 `NalBroker` 서비스 PID 확인 |
| 브로커 → 확인 UI | 같은 파이프, 요청별 nonce | 위와 같음 | 클라이언트 PID가 브로커가 만든 프로세스(핸들 보유, 생성 시각 일치)인지 확인 |
| 에이전트 ↔ 브로커 | `\\.\pipe\NAL.Internal.v1` | SYSTEM만 | 양쪽 모두 상대 PID == SCM 서비스 PID, 이미지 경로 == 설치 경로 |

### 7.2 메시지

- 길이 접두 프레임 + protobuf(`prost`). 최대 프레임 64 KiB, 버전 필드, 요청 ID.
- 요청자 신원, 세션, 그룹은 **메시지에 넣지 않는다**(넣어도 무시). 항상 파이프 토큰에서 얻는다.
- 사용자·세션별 속도 제한(예: 분당 10건)과 동시 대기 승인 수 제한으로 승인 요청 폭주와 브로커 자원 고갈을 막는다.
- 브로커는 에이전트에게서 받은 규칙 세트도 **서명된 봉투 그대로** 받아 직접 서명을 검증한다. 에이전트가 오염돼도 서명 없는 규칙을 주입할 수 없다.

### 7.3 스푸핑 대응 요약

| 공격 | 대응 |
|---|---|
| 파이프 선점(squatting) | 서비스가 부팅 초기에 첫 인스턴스 생성. 사용자에게 인스턴스 생성 권한 없음. 클라이언트가 서버 PID를 SCM 정보와 대조 |
| 가짜 서버의 사용자 임퍼소네이션 | 클라이언트가 첫 쓰기 전에 서버 검증(임퍼소네이션은 서버가 데이터를 읽은 뒤에만 가능). 표준 사용자는 `SeImpersonatePrivilege`가 없어 가짜 서버를 세워도 얻는 것이 적음 |
| 클라이언트 신원 위조 | 메시지 필드 무시, 토큰 기반 식별 |
| 확인 UI 위조·자동 클릭 | 확인 결과는 브로커가 만든 High IL 프로세스에서 온 것만 인정. UIPI가 Medium의 입력 주입을 막음 |
| 재전송 | 요청 ID·nonce 일회성, Grant에 만료·대상 해시·호스트 ID 바인딩 |

## 8. 클라이언트 구성요소

| 구성요소 | 기술 | 기능 |
|---|---|---|
| `nal-run.exe` | Rust 콘솔/GUI 하위 시스템 전환 바이너리 | 우클릭 메뉴·바로가기 진입점, 결과 대화상자(`TaskDialogIndirect`) |
| `nal-tray.exe` | Win32 `Shell_NotifyIconW`, WinRT 토스트(`windows` 크레이트) | 차단 알림(에이전트가 사용자 세션별로 상관분석한 3077/8004), 권한 요청 양식, 승인 대기 목록, 권한 회수 후 재로그온 안내, 오프라인 코드 입력(M3) |
| 확인 UI (`nal-tray.exe --consent`) | `TaskDialogIndirect` (네이티브, 단순) | 대상 파일, 게시자, 해시 앞자리, 템플릿, 만료, 사유 입력 |
| 셸 확장 (M3) | `IExplorerCommand` COM DLL + 희소 패키지 | Win11 최상위 우클릭 메뉴 |

- 브로커는 `SERVICE_CONTROL_SESSIONCHANGE`로 로그온을 감지해 각 세션에 트레이를 `WTSQueryUserToken` 토큰으로 띄우고, 종료되면 다시 띄운다.
- UI 언어는 한국어 기본, 영어 리소스 동봉.

## 9. 감사 이벤트 (브로커 발생)

| 이벤트 | 주요 필드 |
|---|---|
| `ElevationRequested` | 요청 ID, 사용자 SID, 세션, 원본·최종 경로, 해시들, 서명자, MOTW, 진입점 |
| `ElevationDecided` | 판정, 적용 규칙 ID·번들 버전, 승인 ID, 오프라인 여부 |
| `ElevationLaunched` | PID, 템플릿, 토큰 LUID, 스테이징 여부, 만료 |
| `ElevatedChildProcess` | 잡 내 자손 PID, 이미지, 명령줄(정책에 따라 마스킹) |
| `ElevationEnded` | 종료 코드, 사유(정상, 만료, 회수) |
| `BrokerSecurityAlert` | 사후 동일성 불일치, 파이프 검증 실패, 속도 제한 초과 등 |

Windows 보안 로그의 4696(1차 토큰 할당), 4624(S4U 로그온, 로그온 유형)와 함께 서버에서 상관분석한다 **[M16]**.

## 10. 미결 항목

| 항목 | 해결 시점 |
|---|---|
| E1 로그온 유형(Batch/Network)과 로그온 권한, 결과 IL·UAC 필터링 | M0 S3 |
| E2 `SeCreateTokenPrivilege` 확보 방식: 해당 사용자 권한을 부여한 전용 가상 서비스 계정(`NT SERVICE\NalTokenSvc`)으로 토큰 발급만 맡기는 방식을 1순위로 검증(LSASS 토큰 복제는 자격 증명 탈취와 같은 모양이라 배제). Defender·EDR 반응 확인 | M0 S3b, 주인 결정 Q1 |
| 반출 모드 상승 수단 (E2 또는 E3) | Q1 결정 후 |
| 확인 UI를 보안 데스크톱에 띄울지 | M3 |
| 스크립트(.ps1/.bat) 상승: 스테이징 후 고정 호스트 실행 | M3 |

</details>
