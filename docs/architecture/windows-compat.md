# Windows 10·11 실행 정책 적용 경로

[에이전트 동작](windows-agent.md) · [배포 전 확인](../manual/admin.md#배포-전-확인) · [확인한 소스](rust-workspace.md#공개-소스-기준)

## v2 에이전트가 경로를 선택하는 방법

Windows 10과 11은 같은 정책 모델을 사용합니다. 실제 적용 수단은 단말이 제공하는 기능과 준비된 파일에 따라 결정됩니다.

| 대상 | 현재 처리 경로 | 확인 사항 |
|---|---|---|
| WDAC 파일 준비 | 복구 매니페스트가 없는 감사 정책은 단말에서 ConfigCI로 XML을 변환합니다. 복구 키트를 쓰는 정책은 대상 빌드의 정상·비상 파일을 검증합니다. | 정책 ID, 기본 정책 ID, 버전과 파일 해시 |
| WDAC 설치 | CiTool이 있으면 이를 사용합니다. 없으면 ApplicationControl WMI Bridge를 확인합니다. Bridge를 사용할 수 없을 때는 미리 준비한 RefreshPolicy와 정책 파일 배치 경로가 필요합니다. | 설치한 정책의 활성 상태와 버전, 적용 파일 |
| AppLocker | 에이전트가 로컬 그룹 정책을 통해 규칙 모음을 관리합니다. | 로컬 정책과 실효 정책의 일치, 기존 규칙 소유 범위, 적용 후 다시 읽은 결과 |
| 사용자 신청 | Windows 10은 탐색기 메뉴, Windows 11은 기본적으로 **추가 옵션 표시** 아래의 항목을 사용합니다. | [Windows 11 신청 화면](../manual/windows11.md) |

**WMI Bridge는 위 WDAC 설치 경로 중 하나입니다.** AppLocker의 v2 경로는 로컬 그룹 정책입니다. 기존 그룹 정책과 충돌하면 해당 단말의 적용 오류를 확인합니다.

[WDAC 설치](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/wdac-engine/src/windows.rs#L368) · [감사 정책 변환](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/wdac-engine/src/windows.rs#L485) · [AppLocker 규칙 대조](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/wdac-engine/src/windows.rs#L222) · [로컬 정책 적용](https://github.com/no-adlockdown/nal-winbase/blob/d9331dd83c5b0d9da45a1824ab92c6b41cf0d187/crates/win-common/src/win32/local_gpo.rs#L287)

아래 초안의 에디션 비교와 배포 후보에는 미검증 가정이 포함됩니다. 실제 지원 판정에는 [검증 범위](operations-validation.md)를 함께 확인하세요.

<details>
<summary>초기 설계와 검토 항목 보기 · 2026년 12월 5일</summary>

- 상위 문서: [architecture.md](../architecture.md)
- 관련: [windows-agent.md](windows-agent.md) (오케스트레이션 엔진), [policy-model-and-protocol.md](policy-model-and-protocol.md) (규칙 → WDAC/AppLocker 컴파일)

> [!IMPORTANT]
> 이 문서의 OS 동작 설명 중 **[랩 검증 필요]**가 붙은 항목은 M0 스파이크 S1~S6([roadmap-and-lab.md §2](roadmap-and-lab.md#2-m0-스파이크-목록))에서 Win10·Win11 VM으로 직접 확인한 뒤 확정한다. 설계는 그 결과가 달라도 **어댑터 하나만 바꾸면 되도록** 짰다.

---

## 1. 지원 대상 매트릭스

| 구분 | 지원 | 비고 |
|---|---|---|
| Windows 11 | **24H2 이상** (랩: Enterprise 평가판 26H2) | 23H2 이하는 Microsoft 서비스 종료 기준에 따라 최선 노력 |
| Windows 10 | **22H2 (19045), Enterprise LTSC 2021 (19044)** | 2025-10 일반 지원 종료. ESU를 받는 기기만 대상 (주인 확인 Q8) |
| Windows 10 LTSC 2019 (1809) 이하 | **미지원** | WDAC 다중 정책 형식이 1903부터라서 단일 정책(`SiPolicy.p7b`) 경로를 따로 유지해야 함 |
| 에디션 | **Pro, Enterprise, Education** | Home은 도메인 가입과 WDAC 관리 도구가 없어 제외. Pro는 랩 미검증(Q5) |
| 아키텍처 | x64 | ARM64는 1차 제외 |
| 필수 업데이트 | 2024-04 이후 누적 업데이트 | WDAC 활성 정책 32개 제한 해제가 이 업데이트에 들어갔다는 Microsoft 안내가 있다(Win11 21H2 제외). NAL은 정책 수를 8개 이하로 유지하므로 제한과 무관하게 동작해야 한다 **[랩 검증 필요]** |

## 2. WDAC 정책 배포·갱신 경로의 OS별 차이

### 2.1 NAL이 만드는 WDAC 정책 구성 (두 OS 공통)

다중 정책 형식(multiple policy format)만 쓴다. 정책 ID(GUID)는 테넌트 설치 시 고정 발급한다.

| 정책 | 종류 | 내용 | 변경 빈도 | 갱신 시 재부팅 |
|---|---|---|---|---|
| `NAL-Base` | 기본(base) | Windows 구성요소(DefaultWindows 템플릿 계열), NAL 서명자, 조직 공통 허용 규칙, **기기 전체 거부 규칙**, Microsoft 권장 차단 규칙(LOLBin) **[M13]** | 낮음 | 강화·추가는 불필요(옵션 16), 완화·제거는 필요 **[랩 검증 필요]** |
| `NAL-Supp-Apps` | 보충(supplemental) | 승인된 업무 앱 허용 규칙(게시자, 해시, 경로). AppLocker 사용자별 규칙의 "천장" | 높음 | 불필요 |
| `NAL-Supp-Grants` | 보충 | 시간 제한 승인으로 추가된 해시 허용 (짧은 수명) | 매우 높음 | 불필요 |
| `NAL-Base-Audit` (디스커버리 단계만) | 기본, 감사 모드 | 강제 기본 정책과 같은 내용을 감사 모드로 배포해 "강제로 바꾸면 무엇이 막히는지" 측정 | 단계 전환 시 | 제거 시 필요 |

> [!NOTE]
> **보충 정책은 허용만 넓힐 수 있다.** 거부 규칙은 기본 정책에만 넣는다. 그래서 기기 전체 거부가 바뀌면 `NAL-Base`를 갱신하고, 자주 바뀌는 허용은 보충 정책으로 보낸다. 기본 정책이 여러 개면 파일은 **모든 강제 기본 정책**을 통과해야 한다.

`NAL-Base` 정책 옵션 (1차):

| 옵션 | 설정 | 이유 |
|---|---|---|
| 0 `Enabled:UMCI` | 켬 | 사용자 모드 코드 통제 |
| 3 `Enabled:Audit Mode` | 디스커버리 단계만 켬 | 단계 전환 |
| 6 `Enabled:Unsigned System Integrity Policy` | M1~M2 켬, M3 서명 정책에서 끔 | 서명 정책은 잘못되면 복구가 어렵다 |
| 10 `Enabled:Boot Audit On Failure` | 켬 | 부팅 시작 드라이버가 막혀 부팅이 실패하면 감사 모드로 내려감 |
| 12 `Required:Enforce Store Applications` | 켬 | 패키지 앱도 통제 |
| 13 `Enabled:Managed Installer` | M3 | 상승 설치 템플릿과 연동 ([epm-broker.md §3.4](epm-broker.md#34-설치-템플릿과-managed-installer-m3)) |
| 16 `Enabled:Update Policy No Reboot` | 켬 | 재부팅 없는 갱신 |
| 17 `Enabled:Allow Supplemental Policies` | 켬 | 보충 정책 사용 |
| 18 `Disabled:Runtime FilePath Rule Protection` | **끔(기본 보호 유지)** | 경로 규칙은 관리자만 쓸 수 있는 경로에서만 유효해야 한다 |
| 11 `Disabled:Script Enforcement` | 끔(스크립트 강제 유지) | PowerShell CLM 연계. 단, NAL의 로컬 컴파일과 충돌 여부는 S4에서 확인 |

### 2.2 배포 어댑터 (`WdacDeployer`)

에이전트의 상위 로직은 "원하는 정책 집합(정책 ID → `.cip` 바이트와 해시)"만 다룬다. OS별 차이는 다음 어댑터가 흡수한다.

```rust
// wdac-engine 크레이트 (개념 코드)
pub trait WdacDeployer {
    fn name(&self) -> &'static str;
    /// 현재 OS에서 사용 가능한지 (OsCapabilities 기반)
    fn available(caps: &OsCapabilities) -> bool where Self: Sized;
    /// 추가 또는 같은 ID 교체. 재부팅 필요 여부를 결과로 돌려준다.
    fn upsert(&self, policy_id: Guid, cip: &[u8]) -> Result<ApplyOutcome>;
    /// 제거 (대부분 재부팅 후 효력)
    fn remove(&self, policy_id: Guid) -> Result<ApplyOutcome>;
    /// 실제로 활성인 정책 목록과 버전·해시
    fn list_active(&self) -> Result<Vec<ActivePolicy>>;
}
pub enum ApplyOutcome { Effective, PendingReboot, Failed(ApplyError) }
```

| 어댑터 | 대상 | 방법 | 상태 확인 | 비고 |
|---|---|---|---|---|
| `CiToolDeployer` | **Win11 22H2+** (Server 2025 포함) **[플랫폼 사실]** | `CiTool.exe --update-policy <path> --json`, `--remove-policy {GUID}`, `--list-policies --json`, `--refresh` | `--list-policies` JSON (IsEnforced, IsEffective, 버전) | Win11 1순위. 출력은 JSON으로 받아 파싱 |
| `CspBridgeDeployer` | **Win10 1903+**, Win11 | WMI `root\cimv2\mdm\dmmap`의 `MDM_ApplicationControl_Policies01_01` 인스턴스 생성·수정·삭제(`Policy` = base64 `.cip`). **SYSTEM 문맥 필수** | 같은 클래스의 상태 속성(IsDeployed, IsEffective, IsAuthorized 등) **[랩 검증 필요]** | Win10 1순위, Win11 2순위. ApplicationControl CSP는 재부팅 없는 배포를 지원한다고 알려짐 **[랩 검증 필요]** |
| `FileDropDeployer` | 최후 수단 (모든 대상) | `.cip`를 `%windir%\System32\CodeIntegrity\CiPolicies\Active\{GUID}.cip`로 원자적 교체 → 재부팅 예약 | 재부팅 후 CodeIntegrity 3099 이벤트와 정책 열거 | Microsoft의 `RefreshPolicy.exe`는 별도 다운로드 도구이므로 재배포하지 않는다. 레거시 WMI `PS_UpdateAndCompareCIPolicy`는 단일 정책 형식용 문서에 나오므로 다중 정책에서는 쓰지 않는다 |

선택 순서는 `OsCapabilities`로 정한다(§7). 첫 어댑터가 실패하면 다음 어댑터로 넘어가지 **않고** 실패를 서버에 보고한다. 자동 폴백은 "한 번 실패하면 영원히 다른 경로"가 되는 상태 꼬임을 만들기 때문이다. 폴백은 서버가 정책(`wdac.deployer_override`)으로 지정한다.

### 2.3 재부팅 요건 처리

두 OS 모두 **"강화와 추가는 즉시, 완화와 제거는 재부팅"**을 기본 가정으로 둔다 **[랩 검증 필요]**.

```mermaid
stateDiagram-v2
    [*] --> Desired: 서버 번들 수신
    Desired --> Applying: 차이 계산 (추가/교체/제거)
    Applying --> Effective: 어댑터 결과 Effective
    Applying --> PendingReboot: 결과 PendingReboot
    PendingReboot --> RebootScheduled: 서버 정책의 재부팅 창
    RebootScheduled --> Verifying: 재부팅 후 서비스 시작
    Verifying --> Effective: 활성 목록과 기대 해시 일치
    Verifying --> Drift: 불일치
    Effective --> Drift: 주기 검증 실패
    Drift --> Applying: 재적용 + 서버 경보
```

- 에이전트는 "기대 상태(정책 ID → 해시)"와 "실제 상태"를 따로 저장하고, 하트비트마다 둘 다 보고한다.
- 사용자에게 재부팅을 강요하지 않는다. 트레이가 안내하고, 서버 정책의 유지보수 창에서만 강제 재부팅한다.
- 모드 전환(감사 → 강제)은 같은 ID 기본 정책 교체로 하며 강화 방향이므로 즉시 적용을 기대한다. 반대 방향(강제 → 감사)은 재부팅이 필요하다고 가정한다.

## 3. `.cip` 생성·적용·서명 전략

### 3.1 문제

WDAC 정책의 작성 형식은 XML(SiPolicy 스키마)이지만 OS가 읽는 것은 바이너리 `.cip`다. Microsoft가 제공하는 변환기(`ConvertFrom-CIPolicy`, ConfigCI 모듈)는 Windows에서만 돌아가고, `.cip` 형식은 **공개 문서가 없다**(커뮤니티 파서: Matt Graeber의 `CIPolicyParser` 등). 정책 서버는 Linux다.

### 3.2 선택지 비교

| 안 | 방법 | 장점 | 단점 |
|---|---|---|---|
| **A. 에이전트 로컬 컴파일** | 서버는 서명된 XML을 배포하고 에이전트가 `powershell.exe -NoProfile -NonInteractive`로 `ConvertFrom-CIPolicy` 실행 | Microsoft 공식 변환기라 OS 파서와 항상 맞는다. 추가 인프라가 없다. ConfigCI는 Pro/Enterprise/Education에 포함된 것으로 알려짐 **[랩 검증 필요]** | PowerShell 의존. NAL 자신의 스크립트 강제(CLM) 아래 동작 여부 확인 필요. 엔드포인트마다 컴파일 비용(수 초). 서버에 `.cip`가 없으므로 서버측 WDAC 서명 불가 |
| B. Windows 컴파일 워커 | 서버가 XML을 Windows 워커(별도 VM, gRPC)로 보내 `.cip`를 받아 번들에 넣음 | 중앙에서 결정적인 산출물. 서버측 CMS 서명 가능 | Windows 인프라가 하나 더 필요. 워커 장애 = 정책 게시 중단. 랩 4노드 밖 |
| C. 순수 Rust 직렬화기 (`wdac-cip`) | 서버(Linux)가 직접 `.cip` 생성 | 결정적, Linux에서 테스트 가능, 서버측 서명 가능, 외부 의존 없음 | 비공개 형식 역공학. 형식 버전이 바뀌면 깨질 수 있고 잘못 직렬화하면 보안 구멍이나 부팅 문제가 생길 수 있다 |

### 3.3 1차 선택 [결정, 주인 확인 Q4]

1. **M1~M2: 안 A.** 서버는 `common-policy` 규칙을 `policy-compiler`로 **정규화된 XML**(정렬된 규칙 ID, 고정 서식)로 만들고 번들에 넣어 서명한다.
2. 에이전트는 XML 해시를 키로 컴파일 결과를 캐시하고, 생성한 `.cip`의 SHA-256을 하트비트로 보고한다. 서버는 **같은 XML에서 나온 `.cip` 해시가 OS 빌드별로 일치하는지** 대조해 이상(변조, 비결정성)을 탐지한다.
3. **병행 트랙: 안 C.** `wdac-cip` 크레이트를 만들고, 안 A의 결과를 정답(oracle)으로 쓰는 **차분 테스트**를 돌린다. 말뭉치는 랩 정책 + Microsoft 예제 정책 + 무작위 생성 정책(proptest).
4. **M3 전환 조건**: (a) 말뭉치 전체에서 Win10·Win11 컴파일 결과와 바이트 일치, (b) 랩에서 C 산출물을 배포해 E2E 통과, (c) 형식 버전 미지원 시 즉시 안 A로 돌아가는 기능 플래그. 조건을 만족하면 서버가 `.cip`를 직접 만들어 번들에 넣고 에이전트 로컬 컴파일은 검증용으로만 남긴다.
5. **안 B는 비상 대안**이다. S4 스파이크에서 CLM 아래 로컬 컴파일이 안 되고 정책 조정으로도 풀리지 않으면 랩의 Win11 VM에 워커를 임시로 띄운다.

### 3.4 서명된 WDAC 정책 (M3, 선택)

서명된 정책은 관리자 권한으로도 제거·교체하기 어렵게 만드는 강력한 변조 방지 수단이지만, 잘못 배포하면 복구가 어렵다.

- 서명 형식은 PKCS#7 SignedData이고 내용 유형 OID는 `1.3.6.1.4.1.311.79.1`이다(Microsoft 문서의 `signtool ... -p7co 1.3.6.1.4.1.311.79.1` 절차). Linux에서는 RustCrypto `cms` 크레이트 또는 OpenSSL CMS로 같은 구조를 만들 수 있다 **[랩 검증 필요]**.
- 안 C(서버측 `.cip`)가 있어야 서버가 서명할 수 있다. 그래서 서명 정책은 M3의 `wdac-cip` 전환 뒤로 둔다.
- 도입 시 `<UpdatePolicySigners>`에 NAL 정책 서명 인증서를 넣고 옵션 6을 끈다. 키 분실 대비 절차(복구 정책, 서명 인증서 2개)를 먼저 만든다.

### 3.5 해시 규칙의 해시 종류

WDAC와 AppLocker의 PE 해시 규칙은 파일 전체 SHA-256이 아니라 **Authenticode 해시**(서명·체크섬 영역 제외)를 쓴다. WDAC는 SHA-1/SHA-256 Authenticode 해시와 페이지 해시를 함께 쓸 수 있다. 그래서 규칙 저장소는 해시를 종류별로 따로 저장한다(`file_sha256`, `authenticode_sha256`, `authenticode_sha1`, 선택적으로 페이지 해시). 디스커버리 이벤트(3076/3077, 8003/8004)에는 OS가 실제로 쓰는 해시가 들어 있으므로 규칙 후보는 이벤트 값을 그대로 쓴다. 서버가 업로드된 바이너리에서 직접 계산할 때는 Rust PE 파서로 Authenticode 해시를 계산한다(후보: `authenticode`, `goblin` 기반 자체 구현).

## 4. AppLocker와 WDAC의 역할 분담과 충돌 방지

### 4.1 역할 분담 [결정]

| 관점 | WDAC (기기 천장) | AppLocker (사용자·그룹 축소) |
|---|---|---|
| 적용 단위 | 기기 전체 | 토큰의 사용자·그룹 SID |
| 집행 강도 | 커널 CI, 관리자도 우회 어려움(서명 정책 시 더 강함) | AppIDSvc 기반, Microsoft는 보안 경계로 보지 않음 **[M10]** |
| 통제 대상 | EXE, DLL, 드라이버, 스크립트 엔진 연계 | EXE, MSI, Script, Packaged App (DLL은 선택, 1차 제외) |
| NAL에서의 의미 | "이 PC에서 어떤 사용자에게든 허용될 수 있는 코드의 합집합" + 기기 전체 거부 | "이 사용자(그룹)에게 실제로 허용되는 부분집합" + 상승 표식 SID 대상 거부 |
| 안전 모드 | 계속 집행 | AppIDSvc가 돌지 않아 집행 안 됨 → WDAC가 마지막 선 |

**불변식 (컴파일러가 보장):**

1. **I-1 포함 관계**: 모든 AppLocker 허용 규칙은 WDAC 허용 규칙으로 덮여야 한다. 덮이지 않으면 사용자는 AppLocker로 허용됐는데 WDAC에서 막힌다. 컴파일러는 "가려진 규칙(shadowed rule)" 오류로 게시를 막는다.
2. **I-2 거부 위치**: 기기 전체 거부는 WDAC `NAL-Base`에, 그룹 한정 거부는 AppLocker 거부 규칙에 둔다. 같은 의미의 거부를 양쪽에 중복하지 않는다(진단 혼란 방지). 단, LOLBin 권장 차단은 WDAC에 둔다.
3. **I-3 관리자 기본 규칙 금지**: AppLocker 기본 규칙 "BUILTIN\Administrators는 모든 파일 허용"을 **넣지 않는다**. NAL 상승 토큰에는 Administrators가 들어가므로 이 규칙이 있으면 상승 컨텍스트가 AppLocker를 완전히 우회한다. 진짜 IT 관리자는 별도 도메인 그룹(예: `NAL-ITAdmins`) SID로 허용한다.
4. **I-4 쓰기 가능 경로**: AppLocker의 `%WINDIR%\*`, `%PROGRAMFILES%\*` 경로 허용에는 표준 사용자가 쓸 수 있는 하위 폴더(예: `%WINDIR%\Temp`, `%WINDIR%\Tasks`, `%WINDIR%\tracing` 등)를 예외로 넣는다. 예외 목록은 랩에서 두 OS의 ACL을 실제로 스캔해 만든다 **[랩 검증 필요]**. WDAC는 옵션 18을 유지해 런타임에 같은 보호를 한다.
5. **I-5 모드 짝**: 두 계층의 감사·강제 모드는 호스트 그룹 단위로 함께 바꾼다. 어긋난 조합(WDAC 강제 + AppLocker 감사 등)은 명시적 정책 플래그가 있을 때만 허용한다.

### 4.2 규칙 컴파일 대응표

| NAL 규칙 (대상, 동작) | WDAC | AppLocker |
|---|---|---|
| 전체 사용자, Allow | `NAL-Supp-Apps`에 허용 | Everyone 허용 |
| 그룹 G, Allow | `NAL-Supp-Apps`에 허용 (천장) | G 허용 |
| 전체, Deny | `NAL-Base`에 거부 | 없음 |
| 그룹 G, Deny | 없음 (다른 사용자는 허용될 수 있음) | G 거부 |
| 그룹 G, Elevate(템플릿) | 허용 (천장) | 상승 표식 SID 허용 + G는 일반 실행 불허 가능 (템플릿 옵션) |
| 상승 컨텍스트 공통 거부 | 없음 | 상승 표식 SID 거부 (셸, 스크립트 호스트, LOLBin, 서비스·작업 생성 도구) |
| Audit | 감사 이벤트 상관분석으로 처리 (WDAC 감사는 정책 단위라서 규칙 단위 감사 불가) | 동일 |

게시자 규칙 대응: NAL `Publisher{signer, product, original_filename, version_range}` → WDAC `FilePublisher`(서명자 + `OriginalFileName`/`ProductName` + `MinimumFileVersion`), AppLocker `FilePublisherRule`(Publisher, ProductName, BinaryName, BinaryVersionRange). WDAC는 버전 상한이 없고 AppLocker는 범위를 지원하므로, 상한이 있는 규칙은 WDAC에서 하한만 쓰고 상한은 AppLocker와 브로커가 집행한다(컴파일러 경고).

### 4.3 AppLocker 적용 경로 [결정]

- **MDM WMI Bridge의 AppLocker CSP**(`./Vendor/MSFT/AppLocker/ApplicationLaunchRestrictions/{Grouping}/{EXE|MSI|Script|StoreApps}/Policy`, WMI 클래스 예: `MDM_AppLocker_ApplicationLaunchRestrictions01_EXE03`)로 적용한다. Microsoft 문서상 MDM 정책은 모든 에디션에서 지원된다 **[M11]**. 그룹 이름은 `NAL`로 고정한다.
- GPO 경로(`Set-AppLockerPolicy`, 로컬 GPO)는 쓰지 않는다. 문서상 Enterprise/Education에서만 지원되고 **[M11]**, 도메인 GPO와 섞이면 실효 정책 추적이 어려워진다. 단, 에디션 검사 제거(KB5024351로 알려짐) 이후 Pro에서도 GPO 정책이 집행된다는 정보가 있어, 도메인에 기존 AppLocker GPO가 있는지 에이전트가 탐지해 서버에 경고한다.
- 에이전트는 **AppIDSvc(Application Identity)**를 자동 시작으로 설정하고 상태를 감시한다(AppLocker 집행의 전제).
- **실제 MDM(Intune 등) 등록 기기**는 같은 CSP 노드를 다른 관리 주체가 덮어쓸 수 있다. 에이전트는 MDM 등록(`HKLM\SOFTWARE\Microsoft\Enrollments`)을 탐지하면 AppLocker·WDAC CSP 관리를 중단하고 서버에 "공존 모드 필요"를 보고한다(1차는 비지원 구성으로 처리).

### 4.4 그 밖의 상호작용

- **PowerShell CLM**: WDAC 스크립트 강제와 AppLocker 스크립트 규칙은 모두 PowerShell을 제한 언어 모드로 만든다. 사용자 쪽 영향은 의도된 것이다. NAL 에이전트의 로컬 컴파일(§3)과 운영 스크립트는 S4 스파이크에서 확인한다.
- **Managed Installer(M3)**: WDAC 옵션 13은 AppLocker의 `ManagedInstaller` 규칙 모음으로 "설치 주체"를 지정한다. NAL은 상승 설치 템플릿 전용 호스트 실행 파일만 MI로 지정한다([epm-broker.md §3.4](epm-broker.md#34-설치-템플릿과-managed-installer-m3)).
- **AppLocker 규칙과 그룹 변경 시점**: AppLocker는 토큰의 SID로 판정하므로 AD 그룹 변경은 사용자가 다시 로그온해야 반영된다. 이것은 운영 특성으로 문서화하고, 즉시 회수가 필요하면 기기 단위 WDAC 거부나 세션 로그오프를 쓴다.

## 5. 에디션별 제약

| 기능 | Home | Pro | Enterprise / Education | NAL 영향 |
|---|---|---|---|---|
| 도메인 가입 | X | O | O | Home 미지원 |
| WDAC 집행 | 비대상 | O **[M12]** | O | — |
| `CiTool.exe` | — | Win11 22H2+ | Win11 22H2+ | Win10은 CSP Bridge |
| ApplicationControl CSP (WMI Bridge) | — | O (1903+) | O (1903+) | **[랩 검증 필요: Pro]** |
| ConfigCI (`ConvertFrom-CIPolicy`) | X | O로 알려짐 | O | **[랩 검증 필요: Pro]**. Pro에서 안 되면 Pro 기기만 안 B/C 사용 |
| AppLocker via MDM CSP | — | O **[M11]** | O | 1차 경로 |
| AppLocker via GPO | X | 문서상 X (에디션 검사 제거 정보 있음) | O | 사용 안 함 |
| Managed Installer | — | AppLocker 경로를 따름 | O | M3 |
| Windows LAPS | — | O | O | 연동만 |
| 보안 감사(4688, 명령줄 포함) | — | O | O | 감사 정책 설정 필요 |
| Smart App Control | Win11 | Win11 | Win11 (관리 기기는 보통 꺼짐) | 켜져 있으면 공존 경고 |
| Administrator protection | — | Win11 | Win11 | 관리자 계정에만 영향. 상호작용 확인 **[S8]** |
| WESP | Win11 | Win11 | Win11 | M3 조사 |

> [!WARNING]
> 랩의 두 클라이언트는 모두 **Enterprise 평가판**이다. 표의 Pro 열은 Microsoft 문서와 공개 정보 기반이며, Pro VM을 추가하기 전까지는 미검증이다(주인 확인 Q5).

## 6. 그 밖의 OS별 차이

| 항목 | Windows 10 | Windows 11 | NAL 처리 |
|---|---|---|---|
| 우클릭 메뉴 | 정적 shell verb(`HKCR\exefile\shell\NAL.Elevate`, `Msi.Package` 등)가 최상위에 보임 | 정적 verb는 "추가 옵션 표시"(고전 메뉴)에만 보임. 최상위는 `IExplorerCommand` + 희소 패키지(sparse package) ID 필요 | 1차는 정적 verb(두 OS 공통). M3에 Win11 최상위 메뉴 |
| 토스트 알림 | 미패키지 앱은 AUMID 바로가기 필요 | 동일 | 설치 시 시작 메뉴 바로가기에 AUMID 등록 |
| HVCI(메모리 무결성) | 선택 | 신규 설치 기본 켜짐 | 상태 보고, 권장 기준으로 점검 |
| 취약 드라이버 차단 목록 | Defender 설정으로 켜기 | 22H2+ 기본 켜짐 | 꺼져 있으면 경고 **[M14]** |
| Smart App Control | 없음 | 있음 (WDAC 기반) | 상태 탐지, 켜져 있으면 공존 테스트 전까지 강제 모드 보류 |
| Administrator protection | 없음 | 있음 | 표준 사용자 + NAL S4U 상승에는 영향이 없을 것으로 예상 **[랩 검증 필요]** |
| WESP | 없음 | 2026-11 GA **[S7]** | M3 조사(자동 상승 개입 지점 후보) |
| CodeIntegrity·AppLocker 이벤트 ID | 3076/3077/3089/3099, 8003/8004/8006/8007 | 동일 | 공통 수집기 |
| 활성 WDAC 정책 열거 | CSP Bridge 또는 이벤트·폴더 | `CiTool -lp --json` | `WdacDeployer::list_active` |

## 7. OS 기능 탐지 (`OsCapabilities`)

에이전트는 시작할 때와 매일 한 번 탐지하고 결과를 서버에 보고한다. 서버는 이 값으로 호스트를 분류하고 호환성 대시보드를 만든다.

```rust
pub struct OsCapabilities {
    pub build: u32, pub ubr: u32,               // 19045.xxxx / 26xxx.xxxx
    pub edition_id: String,                    // "Professional", "Enterprise", "EnterpriseS" ...
    pub is_win11: bool,
    pub multiple_policy_format: bool,          // build >= 18362
    pub citool: Option<PathBuf>,               // %windir%\System32\CiTool.exe 존재 + 서명 확인
    pub mdm_bridge: bool,                      // root\cimv2\mdm\dmmap 열림 (SYSTEM)
    pub mdm_enrolled: bool,                    // 외부 MDM 등록 여부
    pub configci: bool,                        // ConvertFrom-CIPolicy 사용 가능 (S4 결과 반영)
    pub applocker_gpo_present: bool,           // 도메인 GPO 기반 AppLocker 정책 존재
    pub appidsvc_state: ServiceState,
    pub smart_app_control: Option<SacState>,
    pub hvci: Option<bool>, pub secure_boot: Option<bool>, pub tpm: Option<TpmInfo>,
    pub vuln_driver_blocklist: Option<bool>,
    pub admin_protection: Option<bool>,
}
```

배포 어댑터 선택 규칙:

| 조건 | WDAC 어댑터 | 비고 |
|---|---|---|
| 서버 `deployer_override` 있음 | 지정값 | 운영 폴백 |
| `citool` 있음 | `CiToolDeployer` | Win11 |
| `multiple_policy_format && mdm_bridge && !mdm_enrolled` | `CspBridgeDeployer` | Win10 |
| 그 밖 | `FileDropDeployer` (재부팅 필요) | 서버 경고 |

## 8. 검증

Win10·Win11 각각에서 확인할 항목은 [roadmap-and-lab.md](roadmap-and-lab.md)의 스파이크 S1~S6과 E2E 시나리오 표에 OS 열로 정리했다.

</details>
