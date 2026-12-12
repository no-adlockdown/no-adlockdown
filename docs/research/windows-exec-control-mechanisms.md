# 부록 A. Windows 프로세스 실행 제어·권한 상승 메커니즘 비교

- 상위 문서: [adlockdown-research.md](../adlockdown-research.md)
- 출처 ID(Sx, Mx)는 [sources.md](sources.md)를 참고한다.
- 목적: 대체 제품의 "개입 지점(어디서 실행을 가로채는가)"과 "상승 수단(어떻게 권한을 주는가)"을 고를 때 쓸 비교 자료
- 우회 벡터는 **대체 제품이 막아야 할 위협**으로만 기술했다(공격 절차는 기술하지 않음).

---

## 1. 개념 정리: 세 가지 축

| 축 | 질문 | 대표 수단 |
|---|---|---|
| **개입 지점 (Interception)** | 프로세스가 실제로 실행되기 전에 알림을 받고 결정할 수 있는가? | 커널 콜백, 미니필터, WDAC/AppLocker(OS가 직접 판정), WESP, 사용자 모드 후킹 |
| **판정 (Decision)** | 무엇을 근거로 허용·차단·상승을 정하는가? | 해시, Authenticode 서명과 게시자, 파일 속성(VERSIONINFO), 경로, 부모 프로세스, 명령줄, 사용자·그룹, 출처(MOTW) |
| **집행 (Enforcement)** | 결정을 어떻게 적용하는가? | 생성 거부(STATUS_ACCESS_DENIED), 이미지 매핑 거부, 토큰 교체·수정, 제한 토큰, 브로커를 통한 재실행 |

adLockDown은 이 세 축을 자체 에이전트와 드라이버로 모두 구현한 것으로 추정된다(본문 4장).

---

## 2. 개입 지점 메커니즘 상세

### 2.1 커널: 프로세스 생성 콜백 `PsSetCreateProcessNotifyRoutineEx` / `Ex2` **[M1, M2]**

- **동작**: 새 프로세스 객체가 만들어진 뒤, **첫 스레드가 실행되기 전**에 콜백이 불린다. `PS_CREATE_NOTIFY_INFO`로 `ImageFileName`, `CommandLine`, `FileObject`, `ParentProcessId`, `CreatingThreadId`를 받는다. `CreationStatus`에 실패 NTSTATUS를 넣으면 **생성이 거부**된다.
- **요구사항**: 커널 드라이버. 이미지에 `IMAGE_DLLCHARACTERISTICS_FORCE_INTEGRITY`(링커 `/INTEGRITYCHECK`)가 있어야 하고, 없으면 등록 시 `STATUS_ACCESS_DENIED`가 반환된다. 시스템 전체 등록 개수에 제한이 있다.
- **장점**: 모든 Win32 프로세스 생성 경로를 덮는다(직접 syscall 포함). 판정을 사용자 모드 서비스에 위임할 수 있다(동기 대기는 타임아웃과 데드락 설계에 주의).
- **한계**:
  - 콜백은 PASSIVE_LEVEL이지만 생성 스레드 문맥이다. 너무 오래 블록하면 시스템 응답성이 떨어진다.
  - **토큰 교체용 공식 API는 없다.** 1차 토큰은 프로세스 시작 전에만 바꿀 수 있다(`NtSetInformationProcess(ProcessAccessToken)`, 사용자 모드에서 `SeAssignPrimaryTokenPrivilege` 필요). 콜백 안에서 교체하려면 문서화되지 않은 방법이나 별도 설계(예: 생성을 거부하고 서비스가 대신 재실행)가 필요하다. **[추론-중상]**
  - 스크립트나 DLL은 직접 다루지 못한다(호스트 프로세스의 명령줄로 간접 판정).
- **adLockDown 사용 가능성**: 높음 (실행통제, 상승 판정의 개입 지점)

### 2.2 커널: 파일시스템 미니필터 **[M6]**

- **실행 차단 방법**: 섹션 생성 동기화 콜백(`IRP_MJ_ACQUIRE_FOR_SECTION_SYNCHRONIZATION`, `SyncType == SyncTypeCreateSection`, 실행 가능 페이지 보호)에서 실패를 반환하면 **EXE와 DLL의 이미지 매핑**을 막을 수 있다. 백신과 화이트리스트 제품에서 널리 쓰는 패턴이다. **[추론-상, 업계 관행]**
- **부가 용도**: 승인된 파일이 수정되면 해시 캐시를 무효화(TOCTOU 방지), 설치 폴더와 정책 캐시 보호, ACCESS_DENIED 관찰(디스커버리).
- **요구사항**: 커널 드라이버, altitude 할당(Microsoft 등록), 서명.
- **장점**: DLL 로드까지 통제 가능.
- **한계**: 성능과 다른 필터와의 상호작용(국내 DRM, 백신과 공존 테스트 필수).

### 2.3 커널: `PsSetLoadImageNotifyRoutine` **[M5]**

- 이미지(EXE, DLL, 드라이버) 매핑 **후** 알림을 준다. **직접 차단은 불가능**하므로 감사, 디스커버리, 주입 감지 용도다.

### 2.4 커널: `ObRegisterCallbacks` / `CmRegisterCallbackEx` **[M3, M4]**

- **Ob**: 프로세스·스레드 핸들 생성과 복제 시 접근 권한을 줄인다(예: 에이전트 프로세스에 대한 `PROCESS_TERMINATE`, `PROCESS_VM_WRITE` 제거). 자기보호와 **상승된 프로세스의 격리**(같은 세션 Medium 프로세스의 주입 차단)에 쓸 수 있다.
- **Cm**: 레지스트리 작업 사전·사후 콜백. 서비스, 정책 키, IFEO 키 보호와 디스커버리에 쓴다.
- adLockDown이 "세션 내 프로세스 간 자유로운 통신"을 내세운다는 점에서, 상승 프로세스 격리에는 쓰지 않았을 가능성이 있다. **[추론-중]**

### 2.5 OS 내장: App Control for Business (구 WDAC) **[M9, M12, M13]**

- **동작**: 커널 Code Integrity(CI)가 **사용자 모드 코드와 커널 드라이버** 로드를 정책(서명자, 해시, 경로, Managed Installer, ISG)으로 판정한다. 감사·강제 모드, 다중·보충(supplemental) 정책, 서명된 정책(변조 방지)을 지원한다.
- **배포**: MDM/Intune, GPO, 스크립트(`CiTool.exe`는 Windows 11 22H2 이상), Configuration Manager.
- **감사 이벤트**: CodeIntegrity Operational 로그(3076 감사, 3077 차단 등).
- **장점**: OS급 강제력, 관리자도 우회하기 어렵게 할 수 있음(서명 정책), DLL·스크립트 엔진 연계(PowerShell CLM 등), 커널 개발 불필요.
- **한계**:
  - **사용자·그룹별 정책을 쓸 수 없다**(기기 전체 적용).
  - **권한 상승 기능이 없다.**
  - 정책 작성 난이도가 높고 갱신에 시간이 걸린다. 차단 UX(사용자 알림, 신청)는 별도로 만들어야 한다.
  - Microsoft 권장 차단 규칙(LOLBin 목록)을 반영해야 한다.
- **대체 제품에서의 역할 후보**: 기본 차단선(baseline deny), 커널 드라이버를 쓰지 않는 구성의 차단 엔진

### 2.6 OS 내장: AppLocker **[M10, M11]**

- **동작**: AppID 서비스와 드라이버가 EXE, 스크립트, MSI, DLL, 패키지 앱 규칙(게시자, 경로, 해시)을 적용한다. **사용자·그룹 SID 단위로 규칙 지정 가능**.
- **에디션**: GPO로 배포한 정책은 Enterprise와 Server 에디션에서만 지원되고, **MDM으로 배포한 정책은 모든 에디션에서 지원**된다고 문서에 나와 있다. **[M11]**
- **한계**: Microsoft는 AppLocker를 보안 경계(security boundary)가 아닌 심층 방어용으로 본다. 관리자는 우회할 수 있고 상승 기능이 없다.
- adLockDown 비교표의 "GPO의 경우 속도저하"는 GPO 기반 경쟁 제품이나 AppLocker 방식을 겨냥한 것으로 보인다. **[추론-중]**

### 2.7 OS 내장(레거시): SRP (Software Restriction Policies, SAFER)

- 경로, 해시, 인증서, 영역 규칙. 판정 상당 부분이 사용자 모드(프로세스 생성 API 경로)에서 이뤄진다. Microsoft는 신규 사용을 권장하지 않는다. 우회 저항성이 낮다. **[추론-중상]**
- SAFER의 "기본 사용자" 수준 제한 토큰 개념은 **권한 하강** 구현 참고가 된다.

### 2.8 IFEO (Image File Execution Options) `Debugger` 값

- 특정 **이미지 파일 이름**을 실행하면 지정한 "디버거" 실행 파일이 대신 실행된다. 래퍼로 쓰면 판정 후 재실행도 가능하다.
- **한계**: 파일 이름 기반이라 이름만 바꿔도 무력화된다. 일부 생성 경로는 IFEO를 따르지 않는다. 악성코드의 지속성 기법으로도 쓰여 보안 제품 탐지 대상이다. 1차 메커니즘으로는 부적합하다.

### 2.9 사용자 모드 API 후킹 (DLL 주입)

- `CreateProcessW`, `ShellExecuteExW`, 공용 파일 대화상자 등을 후킹한다(AppInit_DLLs, 전역 훅, 드라이버 기반 주입 등).
- **한계**: 직접 syscall이나 후킹 해제로 우회된다. CFG, ACG, CIG(코드 무결성 가드)가 켜진 프로세스나 보호 프로세스와 충돌한다. 다른 보안 제품과 충돌하고 안정성 문제가 생긴다.
- **용도**: 보조 수단으로 한정한다(예: 상승된 프로세스의 "열기" 대화상자 같은 UI 수준 통제). adLockDown의 "Shell 명령어 통제"가 이 방식일 수 있다. **[추론-중]**

### 2.10 ETW / WMI 프로세스 이벤트

- `Microsoft-Windows-Kernel-Process` ETW, WMI `Win32_ProcessStartTrace`, 보안 이벤트 4688. **사후 알림**이므로 차단하려면 "시작 후 종료"밖에 할 수 없다(경쟁 조건).
- **용도**: 감사, 디스커버리, 커널 구성요소가 없는 구성의 모니터링

### 2.11 WESP (Windows endpoint security platform) **[S7]**

- 2026-11-16 Windows 11에서 GA. 보안 제품이 **사용자 모드 API**로 파일 시스템, 프로세스, 레지스트리, Object Manager 활동을 관찰하고 **차단**할 수 있다. 시작 시 문제가 생기면 Windows가 복구하는 메커니즘을 내장했다.
- 확인이 필요한 항목:
  1. 써드파티 사용 자격(MVI 등 파트너 프로그램 여부)
  2. 프로세스 생성 전 판정의 동기성과 지연 보장
  3. 토큰이나 상승 관련 기능 유무
  4. Windows 10과 Server 미지원 (블로그 댓글에서도 Server 부재 지적)
- 대체 제품의 Windows 11용 개입 지점 후보로 1순위 조사 대상이다.

---

## 3. 권한 상승(집행) 수단 비교

| 수단 | 같은 사용자 SID | 같은 로그온 세션(LUID) | 표준 사용자에게 사용 가능 | 필요 권한, 조건 | 비고 |
|---|---|---|---|---|---|
| UAC linked token (consent.exe) | O | 연결된 별도 LUID | **X** (관리자 계정 전용) | 관리자 그룹 멤버 | 표준 사용자에게는 자격증명 프롬프트(Run-As)가 뜸 **[M-UAC]** |
| Run-As / `CreateProcessWithLogonW` | X (다른 계정) | X | O (자격증명 필요) | 관리자 계정 암호 | adLockDown이 "非 Run-As"로 배제한 방식 |
| `LogonUser` / S4U + `CreateProcessAsUser` | O (S4U) | **X (새 세션)** | O | SYSTEM 서비스, 그룹 추가는 LSA 로그온 시 지정 | 네트워크 드라이브, 자격 문맥 불일치 |
| **`NtCreateToken`으로 토큰 합성** + `CreateProcessAsUser` 또는 시작 전 `ProcessAccessToken` 교체 | O | **O (지정 가능)** | O | `SeCreateTokenPrivilege`(SYSTEM 문맥에서 획득), `SeAssignPrimaryTokenPrivilege`, 문서화되지 않은 NT API | EPM 제품군의 일반적 방식으로 추정. 할당 시 이벤트 4696 **[S9, M16]** |
| **커널에서 토큰 내용 직접 수정** | O | O | O | 커널 드라이버, **문서화되지 않은 구조체** | "실시간 상승/하강"을 실행 중에도 가능하게 함. 빌드 의존성, HVCI/PatchGuard 영향 검토 필요 **[추론]** |
| 가상 계정 (Intune EPM) | X (가상 계정) | X | O | MS 서비스 | 사용자 프로필, 드라이브 문맥이 분리됨 **[S12]** |
| 제한 토큰 (`CreateRestrictedToken`, SAFER) | O | O | — (하강 전용) | 없음 | 권한 하강 구현 수단 |
| Administrator protection (OS) | 시스템 관리 섀도 계정 | X | X (관리자 계정 전용) | Windows 11, 정책 활성화 | 대체 제품과의 상호작용 검증 대상 **[S8]** |

**상승 프로세스 보안 속성 체크리스트** (대체 제품 설계 시 결정할 항목)

- 무결성 수준(High 또는 Medium 유지), 프로세스와 토큰의 DACL(같은 세션 Medium 프로세스 접근 허용 여부), UIPI
- 부여할 그룹과 특권 템플릿(예: `SeDebugPrivilege`, `SeLoadDriverPrivilege` 제외 여부. BeyondTrust의 "Basic/Full admin" 구분 참고 **[S10]**)
- 자식 프로세스 상속 정책(상승 상속, 재판정, 차단)
- 환경 변수, 현재 디렉터리, DLL 검색 경로 정화(사용자 쓰기 가능 경로 배제)

---

## 4. 위협 모델: 메커니즘별 주요 우회 벡터 (방어 관점)

| 대상 | 위협 | 대체 제품의 대응 방향 |
|---|---|---|
| 경로 규칙 | 사용자 쓰기 가능 위치(예: 허용 경로 하위의 쓰기 가능 폴더), 대체 데이터 스트림, 단축 경로, 심볼릭 링크와 정션 | 쓰기 가능성 검사, 경로 정규화, 해시나 서명 규칙 우선 |
| 해시·서명 규칙 | 승인 후 파일 교체(TOCTOU), 서명은 맞지만 악용 가능한 바이너리(LOLBin), 너무 넓은 게시자 규칙 | 미니필터나 OS 수준 실시간 검증, MS 권장 차단 목록 반영, 게시자+제품+버전 조합 규칙(adLockDown의 "속성" 정책과 같은 발상) |
| 상승된 프로세스 | 자식 프로세스 상속, 파일 대화상자, 스크립트와 플러그인, MSI 커스텀 액션, DLL 검색 순서 하이재킹, COM 상승 객체 | 자식 재판정, 상승 프로세스 DLL 로드 통제, 쓰기 가능 경로 DLL 차단, 격리(Ob 콜백 등) |
| 같은 세션 통신 허용 | Medium 악성코드가 상승 프로세스에 주입하거나 UI를 자동화 | 기본은 격리하고, 호환성 예외만 정책으로 허용 |
| 명령줄 기반 스크립트 판정 | 파싱 불일치, 대체 호스트(다른 스크립트 엔진), 인용부호와 인코딩 트릭 | 호스트 바이너리 자체를 통제(허용 호스트 최소화), AMSI나 스크립트 엔진 정책(CLM) 연계 |
| 부모 프로세스 기반 규칙 | 부모 PID 스푸핑(`PROC_THREAD_ATTRIBUTE_PARENT_PROCESS`) | 생성자 스레드(CreatingThreadId) 기준 검증 |
| URL 기반 규칙 | 리다이렉트, 로컬 HTML, 탭과 프로세스 경계 불일치 | 출처 기반 규칙은 MOTW와 서명을 함께 쓰고, 브라우저 전체 상승은 금지 |
| 에이전트 자체 | 서비스 중지, 정책 캐시 변조, 안전 모드, 시간 조작, BYOVD(취약 드라이버로 보안 제품 종료) | 정책 서명, 부팅 시작 구성요소, MS 취약 드라이버 차단 목록 활성화 **[M14]**, 서버측 무결성 보고와 이상 탐지 |
| 사용자 모드 단독 집행 | 직접 syscall, 후킹 해제, ETW 사후 감지 경쟁 | 커널, WDAC, WESP 중 하나의 OS급 집행 경로 확보 |

---

## 5. 권한·배포 요구사항 요약

| 요소 | 요구사항 |
|---|---|
| 커널 드라이버 로드 | 64비트 Windows의 커널 모드 코드 서명 정책. Windows 10 1607 이상에서 Secure Boot가 켜진 신규 드라이버는 **Microsoft 서명**(Hardware Dev Center attestation 또는 HLK/WHQL) 필요. 제출에는 EV 코드서명 인증서 필요 **[M7, M8]** |
| 미니필터 | 위 서명 요건과 altitude 할당 |
| 프로세스 콜백 | `/INTEGRITYCHECK` **[M1]** |
| PPL로 서비스 보호 | ELAM 드라이버와 Microsoft 안티멀웨어 파트너 자격 필요. 일반 벤더는 사용하기 어려움 **[M15]** |
| WDAC 정책 배포 | 관리자 권한(에이전트 SYSTEM). 서명 정책을 쓰면 서명 키 관리 필요 **[M9]** |
| 토큰 합성 | SYSTEM 서비스. `SeCreateTokenPrivilege`는 기본적으로 LSASS 등에만 있으므로 획득 방식 설계 필요(문서화되지 않은 영역) |
| WESP | 자격과 절차 미확인 **[S7]** |

---

## 6. Rust 생태계 매핑 (참고)

| 영역 | 후보 | 상태, 비고 |
|---|---|---|
| Win32/NT API 바인딩 | `windows`, `windows-sys` **[M17]** | Microsoft 공식, 성숙. 일부 NT·WDK API는 `Wdk` 네임스페이스 기능으로 제공. 그 밖의 문서화되지 않은 API는 직접 FFI 선언 필요 |
| 서비스 | `windows-service` **[M18]** | 서비스 등록과 SCM 제어 이벤트 처리 |
| 커널 드라이버 | `wdk`, `wdk-sys`, `wdk-build`, `wdk-alloc`, `wdk-panic`, `cargo-wdk` **[S11]** | **초기 단계, 프로덕션 비권장**. crates.io 버전은 KMDF 1.33만 지원. 미니필터나 콜백 같은 WDM 경로는 `unsafe` FFI가 많음. C/C++ 드라이버와 Rust 사용자 모드를 조합하는 방안도 검토 대상 |
| 서명 검증 | `WinVerifyTrust`, `CryptCATAdmin*` FFI | 카탈로그 서명 처리 필수 |
| 패키징 | WiX 기반 MSI(`cargo-wix` 등) | SCCM, Intune, GPO 배포 호환 |
| 빌드 환경 | MSVC 툴체인, WDK/EWDK, Windows 빌드 에이전트 | 현재 Linux 워크스페이스에서는 크로스 빌드 일부만 가능. 드라이버 빌드, 서명, HLK에는 Windows 필요 |
