# no-adlockdown 1차 아키텍처 설계서

- 작성일: 2026-12-05
- 상태: **초안 v0.1 (구현 착수 전 검토용)**
- 선행 문서: [adlockdown-research.md](adlockdown-research.md), [windows-exec-control-mechanisms.md](research/windows-exec-control-mechanisms.md), [sources.md](research/sources.md)
- 테스트 랩: 비공개 통합 랩 문서 (다른 작업자 소관이며 이 문서에서는 참조만 한다)

## 0. 문서 구성과 표기

| 문서 | 내용 |
|---|---|
| **이 문서** | 확정된 결정, 1차 범위, 전체 구조, 구성요소 경계, 신뢰 경계, 핵심 흐름, 주인 확인이 필요한 결정 |
| [architecture/policy-server.md](architecture/policy-server.md) | Linux 중앙 정책 서버(Rust): 모듈, DB, AD(LDAPS) 동기화, 서명·키 관리, 승인 워크플로, 관리 API |
| [architecture/windows-agent.md](architecture/windows-agent.md) | Windows 에이전트(SYSTEM 서비스): 정책 캐시, WDAC·AppLocker 오케스트레이션 엔진, 감사·디스커버리 수집, 자기보호 |
| [architecture/epm-broker.md](architecture/epm-broker.md) | 사용자 모드 EPM 브로커와 클라이언트 UX: 상승·하강 토큰 전략, TOCTOU 방지, IPC, 같은 세션 격리 |
| [architecture/windows-compat.md](architecture/windows-compat.md) | **Windows 10과 11 호환성 설계**: 배포 경로, `.cip` 생성, AppLocker와 WDAC 역할 분담, 에디션 제약 |
| [architecture/policy-model-and-protocol.md](architecture/policy-model-and-protocol.md) | 정책 도메인 모델, 컴파일 규칙, 통신 프로토콜, 서명 검증, 오프라인·시간 조작 대응 |
| [architecture/threat-model.md](architecture/threat-model.md) | 위협 모델, 우회 벡터별 대응 |
| [architecture/rust-workspace.md](architecture/rust-workspace.md) | 크레이트 경계, 기술 스택, Linux에서 Windows 타깃 빌드·테스트 전략 |
| [architecture/repo-structure.md](architecture/repo-structure.md) | **파트별 레포 분할**(메타 + 6개 레포), 버전·의존성 관리, 크로스 레포 계약 테스트, **M0~M1 초안 구현 순서** |
| [architecture/roadmap-and-lab.md](architecture/roadmap-and-lab.md) | M0~M3 로드맵, Proxmox 4노드 랩 E2E 검증 시나리오 |

> [!IMPORTANT]
> **표기 규칙.** 선행 조사 문서의 태그 체계를 이어 쓴다.
> - **[결정]**: 이 설계서에서 정한 사항. 주인 확인이 필요한 결정은 9장에 따로 모았다.
> - **[플랫폼 사실 Mx/Sx]**: [sources.md](research/sources.md)의 출처로 확인된 사항.
> - **[랩 검증 필요]**: 공개 자료나 일반적으로 알려진 동작에 근거했지만 이 프로젝트의 Win10/Win11 VM에서 직접 확인하지 않은 사항. M0 스파이크 목록([roadmap-and-lab.md](architecture/roadmap-and-lab.md#2-m0-스파이크-목록))에 전부 올라가 있다.

약어: **NAL** = no-adlockdown(제품 내부 접두어), **WDAC** = App Control for Business, **EPM** = Endpoint Privilege Management, **MI** = Managed Installer, **CSP** = Configuration Service Provider.

---

## 1. 확정된 상위 결정

주인 지시(2026-12-05)와 이전 대화로 확정된 사항이다.

| # | 결정 | 근거 |
|---|---|---|
| P1 | **커널 드라이버를 만들지 않는다.** 실행 차단은 Windows 내장 기능(WDAC, AppLocker)에 맡기고, NAL은 그 정책을 만들고 배포하고 감시하는 **오케스트레이터**가 된다 | 주인 지시("자체 커널 드라이버는 과하다, 윈도우 기능을 잘 이용"). 서명·인증 비용, BSOD 위험, `windows-drivers-rs` 미성숙 **[S11]**, DQI 흐름 **[S7]** |
| P2 | **1차 기능 범위 = 실행 통제 + 감사·디스커버리 + 유저 모드 브로커 기반 권한 상승(EPM)** | 주인 선택 1-A |
| P3 | **지원 OS = Windows 10과 Windows 11 모두** (랩에 Win10 VM, Win11 VM 각각 구축) | 주인 선택 2-B |
| P4 | **중앙 정책 서버 = Linux** (Rust). AD는 별도 DC가 있고 서버는 LDAPS로 읽기만 한다 | 이전 대화 확정 |
| P5 | **설계 문서 작성과 Proxmox 랩 구축을 병행**한다. 랩은 4노드(AD DC, Linux 정책 서버, Win10 클라이언트, Win11 클라이언트) | 주인 선택 3-A. 실제 랩 구성: 비공개 통합 랩 문서 |
| P6 | 구현 언어는 서버·에이전트·브로커·UI 모두 **Rust** | 프로젝트 전제 |

## 2. 이 설계서의 핵심 결정 (요약)

자세한 근거는 각 하위 문서에 있다. ★ 표시는 주인 확인을 받고 싶은 결정이다(9장).

| ID | 결정 | 하위 문서 |
|---|---|---|
| A1 | **2계층 차단선.** WDAC = 기기 단위 "천장"(이 PC에서 누가 실행하든 허용될 수 있는 코드 전체, DLL·드라이버 포함). AppLocker = 그 안에서 **사용자·그룹 SID별로 좁히는** 계층. 파일은 두 계층을 모두 통과해야 실행된다 | [windows-compat.md §4](architecture/windows-compat.md#4-applocker와-wdac의-역할-분담과-충돌-방지) |
| A2 | **WDAC 배포 경로는 OS 기능 탐지로 고른다.** Win11(22H2+)은 `CiTool.exe`, Win10(1903+)은 MDM WMI Bridge의 ApplicationControl CSP, 최후 수단은 파일 배치 + 재부팅. 상위 로직은 하나이고 OS별 차이는 `WdacDeployer` 어댑터에 가둔다 | [windows-compat.md §2](architecture/windows-compat.md#2-wdac-정책-배포갱신-경로의-os별-차이) |
| A3 | ★ **`.cip` 생성: 1차는 "서버가 서명된 정책 XML 배포 → 에이전트가 로컬 `ConvertFrom-CIPolicy`로 컴파일"**. 순수 Rust `.cip` 직렬화기(`wdac-cip`)는 차분 테스트를 거쳐 M3에 서버측 생성으로 전환한다 | [windows-compat.md §3](architecture/windows-compat.md#3-cip-생성적용서명-전략) |
| A4 | **AppLocker는 MDM WMI Bridge의 AppLocker CSP로 적용**한다(문서상 전 에디션 지원 **[M11]**). GPO와 `Set-AppLockerPolicy`는 쓰지 않는다 | [windows-compat.md §4](architecture/windows-compat.md#4-applocker와-wdac의-역할-분담과-충돌-방지) |
| A5 | ★ **상승은 명시적 요청 방식**(우클릭 메뉴, `nal-run` 런처, 관리자가 배포한 바로가기, 트레이). 사용자 조작 없는 "투명 자동 상승"은 프로세스 생성 전 개입 지점이 필요하므로 1차에서 제외하고 M3에서 WESP(Win11) 등을 조사한다 | [epm-broker.md §2](architecture/epm-broker.md#2-상승-진입점-ux) |
| A6 | ★ **상승 토큰 기본 전략 = `LsaLogonUser`(S4U) + `LocalGroups`**(문서화된 API). 같은 사용자 SID에 Administrators, 상승 표식 SID, 대화형 로그온 SID를 더하고 `CreateRestrictedToken`으로 위험 특권을 삭제한다. 단, 도메인 사용자의 S4U는 DC 연결이 필요해 **오프라인 상승이 안 된다.** 같은 로그온 세션(LUID)을 유지하고 오프라인에서도 되는 `NtCreateToken` 방식(비공개 API)은 M0 스파이크로 검증한 뒤 주인 결정(Q1)을 받는다. 상승 전략은 트레이트로 추상화해 교체 가능하게 둔다 | [epm-broker.md §3](architecture/epm-broker.md#3-상승하강-토큰-전략) |
| A7 | ★ **상승 프로세스는 기본적으로 격리한다.** High IL을 유지해 MIC·UIPI가 같은 세션 Medium 프로세스의 주입과 UI 자동화를 막게 한다. adLockDown식 "SD 패치로 세션 내 자유 통신"은 하지 않는다 | [epm-broker.md §5](architecture/epm-broker.md#5-같은-세션-격리-자식-프로세스-dll-하이재킹) |
| A8 | **상승 표식 SID + AppLocker로 자식 프로세스를 통제한다.** 상승 토큰에 NAL 전용 로컬 그룹 SID를 넣고, 그 SID 대상 AppLocker 거부 규칙으로 상승 프로세스와 그 자손의 셸·LOLBin 실행을 막는다. 커널 콜백 없이 "상승된 앱의 열기 대화상자로 임의 실행" 문제를 OS가 집행하게 만드는 장치다 | [epm-broker.md §5](architecture/epm-broker.md#5-같은-세션-격리-자식-프로세스-dll-하이재킹) |
| A9 | **TOCTOU 방지 = 핸들 기반 검증.** 쓰기·삭제 공유를 거부한 핸들로 해시·Authenticode·MOTW를 검증하고 그 핸들을 쥔 채 실행한다. 사용자 쓰기 가능 위치의 파일은 SYSTEM 전용 스테이징 폴더로 복사한 뒤 사본을 검증·실행한다 | [epm-broker.md §4](architecture/epm-broker.md#4-실행-시점-toctou-방지) |
| A10 | **정책 무결성 = Ed25519 서명 봉투.** 오프라인 루트 키 → 온라인 서명 키(키 인증서) 2단 구조. 에이전트는 루트 공개키를 설치 시 고정한다. 단조 증가 버전으로 롤백을 거부한다 | [policy-model-and-protocol.md §4](architecture/policy-model-and-protocol.md#4-정책-서명과-검증-흐름) |
| A11 | **통신 = mTLS 위 gRPC**(에이전트↔서버), 관리 API는 HTTPS REST. 에이전트 인증서는 등록 토큰으로 발급받고 가능하면 TPM에 키를 둔다 | [policy-model-and-protocol.md §5](architecture/policy-model-and-protocol.md#5-통신-프로토콜) |
| A12 | **장애 시 닫힘(fail-closed).** WDAC·AppLocker 정책은 OS에 남으므로 에이전트가 죽거나 오프라인이어도 차단은 계속된다. 오프라인 유예가 끝나면 상승만 줄어든다(일회성 코드로만 가능. 오프라인 상승 자체는 Q1 결정에 달려 있음) | [policy-model-and-protocol.md §6](architecture/policy-model-and-protocol.md#6-오프라인-캐시와-시간-조작-대응) |
| A13 | **에이전트와 브로커는 별도 SYSTEM 서비스**로 나눈다. 네트워크·파싱 공격면(에이전트)과 토큰 발급 공격면(브로커)을 분리하고 서로를 감시한다 | [windows-agent.md §1](architecture/windows-agent.md#1-프로세스-구성) |
| A14 | 서버 스택 = tokio, axum(REST), tonic(gRPC), rustls, sqlx + **PostgreSQL**, ldap3(LDAPS). 1차 관리 UI는 CLI(`nal-admin`) + REST이고 웹 콘솔은 M3 | [policy-server.md](architecture/policy-server.md) |
| A15 | 빌드: 개발 루프는 Linux에서 `cargo-xwin`으로 `x86_64-pc-windows-msvc` 크로스 빌드, 순수 로직은 Linux에서 단위 테스트, Windows 의존 테스트는 랩 VM에서 원격 실행한다. 릴리스 빌드와 서명은 Windows 빌드 환경에서 한다 | [rust-workspace.md](architecture/rust-workspace.md) |
| A16 | **파트별 독립 레포.** 프로젝트 폴더는 메타 레포(문서, 레포 지도)이고, 그 아래에 `nal-common`(계약·순수 로직), `nal-winbase`(Windows FFI·파이프), `nal-server`, `nal-agent`, `nal-broker`, `nal-lab`(랩·MSI·E2E·릴리스 트레인)을 둔다. 레포 간 의존은 태그를 고정한 Cargo git 의존성이고, 계약은 `nal-common`의 proto와 테스트 벡터다 | [repo-structure.md](architecture/repo-structure.md) |

## 3. 1차 범위

| 포함 | 제외 (이유) |
|---|---|
| WDAC 기본 정책·보충 정책 생성, 배포, 감사↔강제 모드 전환 | 커널 드라이버, 미니필터 (P1) |
| AppLocker 사용자·그룹별 규칙(EXE, MSI, Script, Packaged App) 생성과 배포 | 사용자 조작 없는 투명 자동 상승 (A5, 개입 지점 없음) |
| 디스커버리(감사 모드 이벤트, 4688 상승 실행 탐지)와 규칙 제안 | URL 기반 상승 규칙 (IE 은퇴. 대신 MOTW 출처 조건을 규칙 조건으로 지원) |
| 명시적 권한 상승(템플릿), 권한 하강(제한 토큰) | 브라우저 확장 연동 |
| 승인 워크플로(신청, 승인, 시간 제한 부여, 회수) | HR·결재 시스템 연동 (API 훅만 남김) |
| 로컬 Administrators 회수·재부여 | 로컬 관리자 암호 관리 (Windows LAPS 사용 권장, 상태 보고만) |
| 오프라인 캐시, 반출 모드, 오프라인 일회성 승인 코드(M3) | Windows Server, VDI 다중 세션, ARM64, Windows Home |
| AD(LDAPS) 사용자·그룹·OU·컴퓨터 동기화 (읽기 전용) | AD 쓰기, Entra ID 전용 조인, Workgroup (구조는 막지 않음) |
| 자기보호·변조 탐지 (커널 없이 가능한 범위) | PPL 보호 프로세스 (ELAM 자격 필요 **[M15]**) |

## 4. 전체 시스템 아키텍처

```mermaid
flowchart TB
    subgraph AD["AD DC (Windows Server, lab: ad-dc)"]
        LDAP[("AD DS (LDAPS 636)")]
    end

    subgraph SRV["중앙 정책 서버 (Linux, Rust: policy-server, lab: policy-srv)"]
        API["관리 API (axum REST, RBAC)"]
        GW["에이전트 게이트웨이 (tonic gRPC, mTLS)"]
        DIR["디렉터리 동기화 (ldap3)"]
        POL["정책 저장소·버전 관리"]
        CMP["정책 컴파일러 (규칙 → WDAC XML, AppLocker XML, 브로커 규칙)"]
        SIG["서명기 (Ed25519 온라인 키)"]
        APR["승인 워크플로"]
        EVT["이벤트 수집·디스커버리 집계"]
        CA["에이전트 CA (mTLS 인증서)"]
        DB[("PostgreSQL")]
        API --> POL --> CMP --> SIG --> GW
        APR --> SIG
        DIR --> DB
        POL --> DB
        EVT --> DB
        GW --> EVT
        GW --> APR
        CA --> GW
    end

    subgraph EP["Windows 10 / 11 엔드포인트 (lab: win10-client, win11-client)"]
        subgraph SYS["SYSTEM 서비스"]
            AG["nal-agent (정책 동기화, 서명 검증, 캐시, 오케스트레이션, 수집, 자기보호)"]
            BR["nal-broker (상승·하강 판정과 토큰 발급)"]
        end
        subgraph OS["Windows 내장 집행 계층"]
            CI["WDAC (커널 CI)"]
            AL["AppLocker (AppIDSvc)"]
            EL["이벤트 로그 / ETW"]
        end
        subgraph USR["사용자 세션"]
            TRAY["nal-tray (알림, 신청, 승인 상태)"]
            RUN["nal-run / 우클릭 메뉴"]
            CON["확인 대화상자 (High IL)"]
        end
        AG -->|"CiTool / CSP Bridge"| CI
        AG -->|"AppLocker CSP"| AL
        EL -->|"3076/3077/8003/8004/4688/ETW"| AG
        AG <-->|"SYSTEM 전용 파이프"| BR
        RUN -->|"명명된 파이프"| BR
        TRAY <-->|"명명된 파이프"| BR
        BR --> CON
    end

    DIR -->|"LDAPS (읽기 전용)"| LDAP
    GW <-->|"gRPC over mTLS: 정책 번들, 이벤트, 하트비트, 승인"| AG
    EP -.->|"Kerberos 로그온, 그룹 SID (토큰)"| LDAP
```

**핵심 아이디어.** 사용자별 판정 근거(그룹 소속)는 AD가 로그온 때 토큰에 넣어 준다. AppLocker와 브로커는 토큰의 SID로 판정하므로 엔드포인트가 실행 시점에 서버나 LDAP을 조회할 필요가 없다. 서버는 "어떤 SID에 무엇을 허용하는가"를 컴파일해 서명된 번들로 내려보낸다.

## 5. 구성요소 경계와 책임

| 구성요소 | 실행 위치·권한 | 책임 | 책임이 **아닌** 것 |
|---|---|---|---|
| `policy-server` | Linux, 비특권 systemd 서비스 | 정책 저장·버전 관리, 컴파일, 서명, 배포, AD 동기화, 이벤트 수집, 승인, 관리 API, 에이전트 CA | 엔드포인트 집행, AD 쓰기 |
| `nal-admin` | 관리자 PC (Linux/Windows) | REST API CLI. 정책 작성, 게시, 승인, 키 의식(루트 키 생성·서명 키 인증) | 서버 우회 직접 DB 접근 |
| `nal-agent.exe` | Windows, LocalSystem 서비스 | 등록, mTLS 통신, 번들 서명 검증, 보호된 캐시, OS 기능 탐지, WDAC·AppLocker 배포와 상태 검증, 이벤트·ETW 수집과 업로드, 하트비트, 로컬 관리자 회수, 변조 탐지, 브로커 감시 | 토큰 발급, 사용자 IPC 수신 |
| `nal-broker.exe` | Windows, LocalSystem 서비스 | 사용자 IPC 수신, 요청자 식별(파이프 임퍼소네이션), 파일 핸들 기반 검증, 상승·하강 규칙 판정, 확인 UI 기동, 토큰 생성, 프로세스 생성·검증, 잡 객체 관리, 세션별 트레이 기동 | 네트워크 통신(승인 요청은 에이전트 경유), 정책 파일 파싱(에이전트가 검증한 규칙 세트만 받음) |
| `nal-run.exe` | 사용자 토큰 (Medium) | 우클릭 메뉴·바로가기의 진입점. 요청을 브로커로 전달하고 결과 표시 | 어떤 판정도 하지 않음 (신뢰하지 않는 클라이언트) |
| `nal-tray.exe` | 사용자 토큰 (Medium) | 차단·권한부족 알림, 상승 신청 양식, 승인 대기 상태, 재로그온 안내, 오프라인 코드 입력 | 판정 |
| 확인 대화상자 (`nal-tray.exe --consent`) | 브로커가 띄우는 사용자 파생 토큰 (High IL) | 상승 직전 대상 파일·게시자·템플릿을 보여 주고 사용자 확인·사유 입력 | 판정 (결과만 브로커로 반환) |
| WDAC / AppLocker / 이벤트 로그 / ETW | Windows | 실제 실행 차단과 기록 | — |

## 6. 신뢰 경계

```mermaid
flowchart LR
    subgraph T0["T0: 오프라인 루트 키 (보관소)"]
        RK["루트 Ed25519 키"]
    end
    subgraph T1["T1: 중앙 서버"]
        SK["온라인 서명 키"]
        S["policy-server"]
    end
    subgraph T2["T2: 엔드포인트 SYSTEM"]
        A["nal-agent"]
        B["nal-broker"]
    end
    subgraph T3["T3: 상승 컨텍스트 (High IL, 표식 SID)"]
        E["상승된 앱과 자손"]
    end
    subgraph T4["T4: 사용자 세션 (Medium, 신뢰 안 함)"]
        U["nal-run, nal-tray, 사용자 앱, 악성코드 가능"]
    end
    RK -->|"키 인증서 서명"| SK
    S -->|"mTLS + 서명 번들"| A
    A -->|"검증된 규칙 세트"| B
    U -->|"요청만 (판정 근거 아님)"| B
    B -->|"토큰 발급"| E
```

- **T4 → T2**: 사용자 세션에서 오는 모든 입력은 신뢰하지 않는다. 브로커는 요청자 신원을 메시지 내용이 아니라 **파이프 임퍼소네이션 토큰**에서 얻고, 대상 파일은 **자기가 연 핸들**로 다시 검증한다.
- **T3는 사실상 관리자와 같은 권한**이다. 특권 삭제와 표식 SID 규칙은 심층 방어이지 보안 경계가 아니다. 그래서 상승 규칙은 최소로 주고, 상승 컨텍스트에서 일어난 일은 전부 감사하며, 변조 시도는 서버에서 탐지한다([threat-model.md](architecture/threat-model.md)).
- **T1 → T2**: 에이전트는 서버를 신뢰하지만, 서버 DB가 오염돼도 **오프라인 루트 키로 인증된 서명 키**로 서명되지 않은 번들은 거부한다.

## 7. 핵심 흐름 요약

### 7.1 도입 4단계 (adLockDown 운영 모델 대응)

| 단계 | 사용자 권한 | NAL 동작 |
|---|---|---|
| 1. 배포 | 기존 관리자 유지 | MSI 설치, 등록 토큰으로 서버 등록, OS 기능 탐지 결과 보고 |
| 2. 디스커버리 | 기존 관리자 유지 | WDAC 감사 모드 기본 정책 + AppLocker 감사 모드 배포. 3076·8003·8006 이벤트와 4688(TokenElevationType=Full)을 모아 "실행되는 앱", "관리자 권한으로 실행된 앱" 인벤토리를 만든다. 서버가 규칙 후보를 제안 |
| 3. 권한 회수 | 표준 사용자로 전환 | 관리자가 규칙을 게시하고 강제 모드 전환. 에이전트가 로컬 Administrators에서 사용자·도메인 그룹을 제거. 트레이가 재로그온을 안내 |
| 4. 운영 | 표준 사용자 | 차단 알림, 상승 신청·승인, 이벤트 모니터링, 정책 갱신 |

### 7.2 권한 상승 (요약, 상세는 [epm-broker.md §6](architecture/epm-broker.md#6-상승-처리-순서))

```mermaid
sequenceDiagram
    participant U as 사용자 (탐색기 우클릭)
    participant R as nal-run (Medium)
    participant B as nal-broker (SYSTEM)
    participant C as 확인 UI (High IL)
    participant A as nal-agent
    participant S as policy-server
    U->>R: "NAL 관리자 권한으로 실행"
    R->>B: ElevateRequest(path, args) via 파이프
    B->>B: 임퍼소네이션으로 사용자 SID·세션·그룹 확보
    B->>B: 쓰기 거부 핸들로 열기, 해시·서명·MOTW 검증 (필요 시 스테이징 복사)
    B->>B: 규칙 판정 (Elevate 템플릿, 승인 필요 여부)
    alt 승인 필요
        B->>A: 승인 요청 전달
        A->>S: RequestApproval
        S-->>A: 서명된 Grant (Watch 스트림)
        A-->>B: Grant 전달 (서명 검증 후)
    end
    B->>C: 확인 대화상자 (대상, 게시자, 사유)
    C-->>B: 확인
    B->>B: S4U 토큰 + 표식 SID + 특권 삭제, 일시 중지 상태로 생성
    B->>B: 이미지 파일 동일성 검증 후 재개
    B->>A: 감사 이벤트
    A->>S: ReportEvents
```

### 7.3 정책 갱신

관리자 게시 → 서버가 호스트 그룹별 번들 컴파일 → Ed25519 서명 → `Watch` 스트림으로 "새 버전" 알림 → 에이전트가 번들 수신·검증·캐시 → WDAC XML 로컬 컴파일과 배포(OS별 경로), AppLocker CSP 적용, 브로커 규칙 교체 → 적용 결과와 활성 정책 해시를 하트비트로 보고 → 서버가 기대 상태와 비교해 불일치를 경보.

## 8. Windows 10 / 11 호환성 핵심 (요약)

상세: [windows-compat.md](architecture/windows-compat.md)

| 항목 | Windows 10 (22H2 / LTSC 2021) | Windows 11 (24H2+, 랩은 26H2) |
|---|---|---|
| WDAC 배포 1순위 | MDM WMI Bridge `MDM_ApplicationControl_Policies01_01` (ApplicationControl CSP) **[랩 검증 필요]** | `CiTool.exe --update-policy` |
| WDAC 2순위 | `.cip`를 `CiPolicies\Active`에 배치 후 재부팅 | CSP Bridge |
| 활성 정책 확인 | CSP Bridge 속성, CodeIntegrity 3099 이벤트, `Active` 폴더 | `CiTool --list-policies --json` |
| `.cip` 컴파일 (1차) | 로컬 `ConvertFrom-CIPolicy` (ConfigCI) | 동일 |
| AppLocker | AppLocker CSP via WMI Bridge | 동일 |
| 우클릭 메뉴 | 고전 정적 verb가 바로 보임 | 정적 verb는 "추가 옵션 표시" 아래. 최상위 노출은 M3 `IExplorerCommand` + 패키지 ID |
| Win11 전용 공존 대상 | — | Smart App Control, Administrator protection, WESP, 기본 HVCI |
| 지원 수명 | 2025-10 일반 지원 종료, ESU 기간만 | 정상 지원 |

정책 구조는 두 OS에서 같다(다중 정책 형식, 기본 정책 1~2개 + 보충 정책 소수). 차이는 배포 어댑터와 공존 기능 탐지에만 둔다.

## 9. 구현 착수 전 주인 확인이 필요한 결정

| # | 결정 | 권장안 | 대안과 맞교환 |
|---|---|---|---|
| Q1 | **상승 토큰 방식** (A6) | 온라인 기본 = S4U + LocalGroups (문서화된 API). M0에서 `NtCreateToken` 스파이크를 같이 돌려 결과를 보고 최종 결정 | S4U의 대가 두 가지: (1) 상승 프로세스에 네트워크 자격이 없다(스테이징 복사로 완화). (2) **도메인 사용자의 S4U는 DC 연결이 필요해 사외 반출·오프라인 상태에서는 상승할 수 없다.** `NtCreateToken`은 같은 로그온 세션(LUID)을 유지해 네트워크 자격·오프라인 문제를 모두 풀지만(adLockDown 방식) 비공개 API이고 `SeCreateTokenPrivilege` 확보와 EDR 반응을 검증해야 한다. 세 번째 안은 NAL 관리 로컬 섀도 관리자 계정(문서화, 오프라인 가능, 대신 사용자 프로필이 달라짐) |
| Q2 | **투명 자동 상승 1차 제외** (A5) | 제외. 명시적 상승만 | 포함하려면 프로세스 생성 전 개입 지점이 필요하다. Win11은 WESP(접근 자격 미확인), Win10은 드라이버 외 수단이 없다 |
| Q3 | **상승 프로세스 격리 기본값** (A7) | 격리 (High IL 유지, UIPI 유지) | adLockDown식 통신 허용: 탐색기에서 상승 앱으로 드래그앤드롭 등 호환성은 좋아지지만 같은 세션 악성코드의 권한 탈취 경로가 열린다 |
| Q4 | **`.cip` 생성 방식** (A3) | 1차 에이전트 로컬 컴파일, M3에 순수 Rust 서버측 생성 전환 | Windows 컴파일 워커(별도 VM)를 두는 중앙 컴파일 방식 |
| Q5 | **Pro 에디션 검증** | 랩 두 클라이언트가 Enterprise 평가판이므로 Pro는 검증되지 않는다. Pro 미디어·라이선스 확보 후 M2 전에 Pro VM 1대(또는 한쪽 재설치)를 추가 | Enterprise만 공식 지원으로 축소 |
| Q6 | **코드 서명 인증서** | 랩은 자체 CA(AD CS 또는 오프라인 CA). 운영용 OV/EV 인증서 또는 Azure Trusted Signing 확보 시점 결정 | — |
| Q7 | **관리 UI** | 1차 CLI + REST, 웹 콘솔은 M3 | 웹 콘솔을 M2로 앞당기기(일정 증가) |
| Q8 | **Windows 10 지원 종료 기준** | 상용 ESU 종료 시점까지 지원하고 이후 기능 동결 | — |
| Q9 | **UAC 표준 사용자 프롬프트 동작** | 권한 회수 후 `ConsentPromptBehaviorUser=0`(자동 거부)으로 바꾸고 NAL 신청으로 유도 | 기본값 유지(관리자 자격 증명 프롬프트가 계속 뜸, 헬프데스크 암호 노출 위험) |
| Q10 | **원격 Git 저장소** | GitHub 조직 `no-adlockdown`의 HTTPS 원격 주소 사용 | `repos.toml` 참고 |

## 10. 주요 위험과 미해결 항목

| 위험 | 영향 | 대응 |
|---|---|---|
| Win10에서 CSP Bridge로 WDAC 재부팅 없는 갱신이 기대대로 동작하지 않음 | 정책 갱신 지연 | M0 스파이크 S1. 실패 시 "강화는 즉시(가능 범위), 완화는 예약 재부팅" 운영 |
| AppLocker CSP를 MDM 미등록 기기에서 WMI Bridge로 쓰는 경로가 업데이트로 막힘 | 사용자별 통제 상실 | 대체 경로: Enterprise는 로컬 GPO. 감시 지표로 적용 실패 즉시 보고 |
| 실제 MDM(Intune)과 같은 CSP 노드 충돌 | 정책 덮어쓰기 | 에이전트가 MDM 등록을 탐지하면 해당 계층 관리를 거부하고 서버에 보고 |
| S4U 토큰의 로그온 권한·UAC 필터링·IL 동작이 예상과 다름 | 상승 기능 지연 | M0 스파이크 S3. 대안 로그온 유형(Batch/Network) 비교 |
| 상승 컨텍스트 = 관리자 동등 | 상승된 앱의 악용 시 전체 장악 | 최소 상승, 표식 SID 규칙, 자식 통제, 감사, 변조 탐지. 경계가 아니라는 점을 운영 문서에 명시 |
| `ConvertFrom-CIPolicy`가 NAL 자신의 WDAC 정책(스크립트 강제, CLM) 아래에서 실패 | 정책 컴파일 불가 | M0 스파이크 S4. 실패 시 Windows 컴파일 워커(Q4 대안)로 전환 |
| WDAC 정책 오류로 부팅·로그온 불가 | 장애 | 감사 모드 선행, `Enabled:Boot Audit On Failure`, 서명 정책은 M3 이후, 랩 백업 기준점 |
