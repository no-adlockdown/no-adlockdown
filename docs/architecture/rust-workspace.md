# Rust 워크스페이스 구조와 기술 스택

- 상위 문서: [architecture.md](../architecture.md)
- 이 문서는 구조 **설계**다. 실제 스캐폴딩은 M0에서 한다.

> [!IMPORTANT]
> **레포 분할 반영 (2026-12-05).** 코드는 단일 모노레포가 아니라 파트별 독립 레포 6개로 나눌다([repo-structure.md](repo-structure.md)). 아래 §1의 트리는 **크레이트 목록과 역할**을 보여 주는 논리 배치로 읽는다. 크레이트가 어느 레포에 속하는지는 §1의 오른쪽 주석과 repo-structure.md §3을 따른다. §3(기술 스택)과 §4(빌드·테스트)는 모든 레포에 그대로 적용된다.

## 1. 크레이트 논리 배치 (소속 레포 표시)

```text
no-adlockdown/
├─ Cargo.toml                 # [workspace], resolver = "2", [workspace.dependencies]로 버전 일원화
├─ rust-toolchain.toml        # stable 고정, targets = x86_64-unknown-linux-gnu, x86_64-pc-windows-msvc
├─ .cargo/config.toml         # Windows 타깃 rustflags: +crt-static, control-flow-guard
├─ deny.toml                  # cargo-deny (라이선스, 보안 권고, 중복)
├─ proto/                     # *.proto (agent_gateway, envelope, bundle, events, broker_ipc)
├─ crates/
│  ├─ common-policy/          # [nal-common] 도메인 모델, 브로커 판정 엔진 (순수 로직, I/O 없음)
│  ├─ common-proto/           # [nal-common] prost/tonic 생성 코드
│  ├─ common-crypto/          # [nal-common] 서명 봉투, KeyCert, Ed25519, 해시 체인, TimeToken, OTP
│  ├─ pe-meta/                # [nal-common] PE 파싱: Authenticode 해시, 버전 리소스, 서명 블롭 추출 (Linux·Windows 공용)
│  ├─ policy-compiler/        # [nal-common] 규칙 → WDAC XML / AppLocker XML / 브로커 규칙, 린트
│  ├─ wdac-cip/               # [nal-common] (병행 트랙) 순수 Rust .cip 직렬화기·파서
│  ├─ policy-server/          # [nal-server] 서버 바이너리 (Linux)
│  ├─ nal-admin/              # [nal-server] 관리자 CLI (Linux·Windows)
│  ├─ win-common/             # [nal-winbase] Windows FFI 안전 래퍼 (토큰, SD/ACL, 파일 핸들, WinTrust, NCrypt, WMI, SCM)
│  ├─ wdac-engine/            # [nal-agent] WdacDeployer·AppLocker 어댑터, OsCapabilities (+ 테스트용 모의 구현)
│  ├─ win-telemetry/          # [nal-agent] EvtSubscribe 수집기, ETW(ferrisetw), 정규화
│  ├─ win-ipc/                # [nal-winbase] 브로커 IPC 메시지와 명명된 파이프 전송, 상대 검증
│  ├─ win-agent/              # [nal-agent] nal-agent.exe
│  ├─ win-broker/             # [nal-broker] nal-broker.exe
│  ├─ win-ui-cli/             # [nal-broker] nal-run.exe
│  ├─ win-tray/               # [nal-broker] nal-tray.exe (트레이, 토스트, 확인 UI)
│  └─ win-shellext/           # [nal-broker] (M3) IExplorerCommand COM DLL
├─ installer/wix/             # [nal-lab] MSI 정의
├─ xtask/                     # [nal-lab] 패키징·서명·랩 배포·랩 테스트 자동화 (각 레포는 자기 빌드용 xtask를 따로 가질 수 있음)
└─ tests/e2e/                 # [nal-lab] 랩 E2E 시나리오 하네스
```

## 2. 크레이트 의존 관계

```mermaid
flowchart BT
    CP["common-policy"]
    PR["common-proto"]
    CR["common-crypto"]
    PE["pe-meta"]
    PC["policy-compiler"]
    CIP["wdac-cip"]
    SRV["policy-server"]
    ADM["nal-admin"]
    WC["win-common"]
    WE["wdac-engine"]
    WT["win-telemetry"]
    IPC["win-ipc"]
    AG["win-agent"]
    BR["win-broker"]
    UI["win-ui-cli"]
    TR["win-tray"]
    PC --> CP
    CIP --> PC
    SRV --> PC
    SRV --> CR
    SRV --> PR
    SRV --> PE
    SRV -.->|"M3"| CIP
    ADM --> PR
    ADM --> CR
    WE --> WC
    WT --> WC
    IPC --> PR
    IPC --> WC
    AG --> WE
    AG --> WT
    AG --> IPC
    AG --> CR
    AG --> CP
    BR --> IPC
    BR --> CP
    BR --> CR
    BR --> PE
    BR --> WC
    UI --> IPC
    TR --> IPC
```

**원칙**

| 원칙 | 내용 |
|---|---|
| 순수 코어 분리 | `common-*`, `pe-meta`, `policy-compiler`, `wdac-cip`는 OS 의존 없음 → Linux에서 전부 테스트. 판정·서명·컴파일 로직의 정확성은 여기서 확보 |
| `unsafe` 격리 | Windows FFI는 `win-common`에만. 각 `unsafe` 블록에 `// SAFETY:` 주석, `#![deny(unsafe_op_in_unsafe_fn)]`. 상위 크레이트는 `#![forbid(unsafe_code)]`를 목표로 함 |
| 비공개 API 격리 | `NtCreateToken` 같은 비공개 NT API는 `win-common::nt` 모듈에 직접 FFI로 선언하고 `synth-token` 기능 플래그 뒤에 둔다(Q1 결정 전에는 기본 빌드에 포함하지 않음) |
| 어댑터 경계 | OS별 차이는 트레이트(`WdacDeployer`, `AppLockerApplier`, `ElevationStrategy`, `EventSource`)로. 모의 구현으로 상위 로직을 Linux에서도 테스트 |
| 플랫폼 게이트 | `win-*` 크레이트는 `[target.'cfg(windows)'.dependencies]`와 크레이트 수준 `cfg(windows)`. 워크스페이스 `default-members`는 Linux 빌드 가능한 크레이트만 |

## 3. 기술 스택

### 3.1 공통·서버

| 영역 | 선택 | 비고 |
|---|---|---|
| 비동기 런타임 | `tokio` | 서버·에이전트 공통 |
| gRPC | `tonic`, `prost` | 에이전트 ↔ 서버 |
| REST | `axum`, `tower`, `utoipa` (OpenAPI) | 관리 API |
| TLS | `rustls` (`ring` 공급자) | 크로스 컴파일이 쉬운 `ring` 우선. FIPS 요구가 생기면 `aws-lc-rs` 검토 |
| X.509 | `rcgen`(발급), `x509-parser`(검증 보조) | 에이전트 CA |
| 서명·해시 | `ed25519-dalek`, `sha2`, `sha1`(WDAC 호환), `hmac` | |
| CMS (M3) | RustCrypto `cms` | 서명된 WDAC 정책 |
| DB | `sqlx` (PostgreSQL, 컴파일 시 질의 검증) | 마이그레이션 포함 |
| LDAP | `ldap3` (`tls-rustls`) | LDAPS |
| XML | `quick-xml` | WDAC·AppLocker XML 생성·파싱 |
| PE | `goblin` 또는 `pelite` + 자체 Authenticode 해시 | 후보 크레이트 `authenticode`도 평가 |
| 직렬화·구성 | `serde`, `figment`, `toml` | |
| CLI | `clap` | `nal-admin`, `xtask` |
| 관측성 | `tracing`, `tracing-subscriber`, `metrics` + Prometheus 내보내기 | |
| 테스트 | `cargo-nextest`, `proptest`, `insta`(XML 스냅샷), `testcontainers`(PostgreSQL) | |
| 공급망 | `cargo-deny`, `cargo-audit`, `Cargo.lock` 커밋 | |

### 3.2 Windows

| 영역 | 선택 | 비고 |
|---|---|---|
| Win32/WinRT 바인딩 | `windows` (Microsoft 공식) **[M17]** | 기능 플래그: `Win32_Security`, `Win32_Security_Authorization`, `Win32_Security_Authentication_Identity`(LsaLogonUser), `Win32_Security_WinTrust`, `Win32_Security_Cryptography`(NCrypt, Catalog), `Win32_System_Threading`, `Win32_System_JobObjects`, `Win32_System_Pipes`, `Win32_System_EventLog`, `Win32_System_Diagnostics_Etw`, `Win32_System_Wmi`, `Win32_System_Services`, `Win32_System_RemoteDesktop`(WTS), `Win32_NetworkManagement_NetManagement`, `Win32_Storage_FileSystem`, `Win32_System_Memory`, `Win32_UI_Shell`, `Win32_UI_Controls`(TaskDialog), `UI_Notifications`(토스트) |
| 서비스 | `windows-service` **[M18]** | |
| ETW | `ferrisetw` | Kernel-Process 실시간 세션 |
| WMI | `wmi` 크레이트(조회) + `windows`의 `IWbemServices` 직접 호출(`PutInstance`, `DeleteInstance`) | MDM Bridge CSP |
| 로컬 저장소 | `rusqlite` (`bundled`) | 이벤트 스풀 |
| MSI | WiX v4 (`cargo-wix` 또는 `xtask`에서 직접 호출) | |

## 4. Linux에서 Windows 타깃 빌드·테스트 전략

### 4.1 빌드

| 용도 | 방법 | 비고 |
|---|---|---|
| 일상 개발 (Linux) | `cargo xwin build --target x86_64-pc-windows-msvc -p win-agent ...` | `cargo-xwin`이 MSVC CRT와 Windows SDK를 받아 `clang-cl`/`lld-link`로 링크한다. **Microsoft SDK 라이선스 동의가 필요**하다. 개발 머신에 LLVM(clang, lld) 설치 필요 |
| 빠른 타입 검사 | `cargo check --target x86_64-pc-windows-msvc` (링크 불필요) | |
| GNU 타깃 | `x86_64-pc-windows-gnu`(mingw-w64)는 **쓰지 않는다** | 배포물과 ABI·CRT·CFG가 달라 테스트 결과를 신뢰하기 어려움 |
| 릴리스 빌드 | Windows 빌드 환경(Windows CI 러너 또는 랩의 빌드용 VM)에서 MSVC 네이티브 빌드 | 재현성 확인용으로 Linux `cargo-xwin` 산출물과 비교 |
| 링크 옵션 | `-C target-feature=+crt-static`(VC++ 재배포 패키지 불필요), `-C control-flow-guard` | |

### 4.2 코드 서명

| 환경 | 방법 |
|---|---|
| 랩 | 랩 CA(AD CS 또는 오프라인 CA)가 발급한 코드 서명 인증서로 Linux에서 `osslsigncode` 서명. 랩 WDAC 정책에 랩 서명자 규칙 포함 |
| 운영 | OV/EV 인증서(HSM) 또는 Azure Trusted Signing. Windows 릴리스 파이프라인에서 `signtool` (Q6) |

NAL 바이너리는 WDAC NAL 서명자 규칙으로만 허용되므로(자기보호 L3) 서명은 개발 초기부터 필수다.

### 4.3 테스트 계층

| 계층 | 대상 | 실행 위치 | 도구 |
|---|---|---|---|
| T1 단위·속성 | `common-*`, `pe-meta`, `policy-compiler`, `wdac-cip`, 서버 로직 | Linux (CI·개발 머신) | `nextest`, `proptest`, `insta`, `testcontainers` |
| T2 차분 | `wdac-cip` 산출물 ↔ `ConvertFrom-CIPolicy` 산출물 | 랩 Win10·Win11 (말뭉치 일괄) | `xtask lab-cip-diff` |
| T3 Windows 통합 | `win-common`, `wdac-engine`, `win-telemetry`, `win-ipc`, 브로커 토큰 생성 | 랩 VM, **SYSTEM 권한 필요 테스트 포함** | `cargo xwin test --no-run`으로 테스트 바이너리 생성 → OpenSSH로 복사 → SYSTEM 예약 작업으로 실행 → 결과 회수 (`xtask lab-test`) |
| T4 E2E | 4노드 전체 시나리오 | 랩 | `tests/e2e` 하네스 ([roadmap-and-lab.md §4](roadmap-and-lab.md#4-e2e-검증-시나리오)) |

T3·T4 주의점:

- 랩 클라이언트(vTPM 사용)는 Proxmox 스냅샷이 안 되고 전체 백업으로만 되돌릴 수 있다(비공개 통합 랩 문서). 그래서 **자동 테스트는 기본적으로 감사 모드 정책을 쓰고, 테스트가 끝나면 스스로 정책을 원복**한다. 강제 모드 테스트는 백업 기준점을 남긴 뒤 수동 승인으로 실행한다.
- 표준 사용자 세션이 필요한 UI·상승 시나리오는 테스트 사용자 자동 로그온 + 로그온 시 실행되는 시나리오 에이전트로 사용자 세션 안에서 돌린다.
- 랩 Windows 클라이언트에는 OpenSSH 서버를 설치해 Linux 개발 머신에서 원격 실행한다(M0 랩 준비 항목).

### 4.4 CI (저장소 호스팅 결정 후)

| 작업 | 러너 | 내용 |
|---|---|---|
| `lint` | Linux | `fmt`, `clippy`(Linux·Windows 타깃 모두), `cargo-deny` |
| `test-core` | Linux | T1 |
| `build-windows-xwin` | Linux | `cargo-xwin` 빌드 (링크까지) |
| `build-windows-native` | Windows | MSVC 빌드, 권한이 필요 없는 Windows 단위 테스트 |
| `lab` | 랩 자체 호스팅 러너 (M2 이후) | T2·T3·T4 |
