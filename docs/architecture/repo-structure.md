# 공개 저장소 구성과 의존 관계

[기술 스택과 작동 원리](../architecture.md) · [저장소별 크레이트와 커밋](rust-workspace.md#공개-소스-기준)

상위 메타 저장소에는 문서, [저장소 목록](../../repos.toml), [관리 도구](../../scripts/meta)가 있습니다. 목록에 있는 다섯 개의 Rust 저장소는 각각 자체 Git 이력과 Cargo 워크스페이스를 갖습니다. 상위 저장소의 `git status`에는 하위 저장소의 수정 내용이 나타나지 않습니다.

| 변경할 내용 | 담당 저장소 | 함께 확인할 부분 |
|---|---|---|
| Protobuf, 서명된 메시지, 정책 변환 | `nal-common` | 서버·에이전트·브로커 간 호환성과 테스트 벡터 |
| Windows 파일 및 토큰, ACL, 명명된 파이프 | `nal-winbase` | 두 Windows 서비스와 사용자 도구 |
| 관리 API와 웹 화면, AD 연동 | `nal-server` | 내장 웹 자산, SQLite 마이그레이션과 단말 RPC |
| 정책 적용, 이벤트 수집, 독립 복구 | `nal-agent` | 대상 Windows 빌드와 브로커 활성화 |
| 실행 검증과 승인, 트레이 | `nal-broker` | 사용자 세션, 실행 영수증과 에이전트 인계 |

## 개발 환경 확인

Python 3.11 이상에서 메타 저장소 루트를 기준으로 실행합니다. 먼저 `repos.toml`의 경로에 각 저장소가 있어야 합니다.

```sh
scripts/meta status
scripts/meta check
```

`status`로 브랜치와 작업 트리 상태, 태그를 확인합니다. `check`는 워크스페이스 의존성과 툴체인, 추적된 로컬 Cargo 설정을 점검합니다. 지원 명령과 인자는 체크아웃한 버전에서 `scripts/meta --help`로 확인할 수 있습니다. [일반 빌드와 테스트](rust-workspace.md#빌드와-검증) · [운영 검증 재현](operations-validation.md#재현)

아래 기록에는 최초에 계획한 랩 저장소, 빌드 자동화와 명령 후보가 포함됩니다. 현재 공개 저장소와 도구의 범위는 위 링크를 따릅니다.

<details>
<summary>초기 설계와 검토 항목 보기 · 2026년 12월 5일</summary>

- 상위 문서: [architecture.md](../architecture.md)
- 반영한 지시 (2026-12-05): "home 아래에 프로젝트 폴더를 두고 프로젝트의 각 파트별로 레포를 분할해서 진행"
- 이 문서는 [rust-workspace.md](rust-workspace.md)의 단일 워크스페이스 배치를 **파트별 독립 Git 레포**로 나누는 방법을 정한다. 크레이트 경계, 기술 스택, 빌드·테스트 계층은 그 문서를 그대로 따른다.

---

## 1. 결론 요약 [결정 A16]

| 항목 | 결정 |
|---|---|
| 위치 | `~/no-adlockdown/` 아래에 파트별 독립 Git 레포 6개를 두고, 프로젝트 폴더 자체는 **메타 레포**로 쓴다(기존 레포를 그대로 사용) |
| 레포 | `nal-common`, `nal-winbase`, `nal-server`, `nal-agent`, `nal-broker`, `nal-lab` (+ 메타) |
| 의존 방향 | `nal-common` ← `nal-winbase` ← `nal-agent`, `nal-broker` / `nal-common` ← `nal-server` / `nal-lab`은 모든 레포의 **산출물**만 소비. 순환 없음. 에이전트와 브로커는 크레이트로 서로 의존하지 않고 IPC 계약(proto)으로만 연결 |
| Rust 의존 방식 | 레포 간 의존은 **태그를 고정한 Cargo git 의존성**. 로컬 동시 개발은 커밋하지 않는 `[patch]` 설정으로 형제 폴더를 가리킴 |
| 계약 | proto(gRPC, 봉투, 번들, 이벤트, 브로커 IPC)와 **테스트 벡터**(서명 봉투, 번들, 컴파일 산출 XML)를 `nal-common`이 소유하고 버전을 매김 |
| 버전 | 레포마다 SemVer 태그 `vX.Y.Z`. 1.0 전에는 minor 증가가 호환성 깨짐을 뜻함 |
| 통합 | `nal-lab`의 `release-train.toml`이 컴포넌트 버전 조합을 고정하고, 그 조합으로 MSI를 만들고 4노드 랩 E2E를 돌린다 |
| 원격 저장소 | 소스 저장소의 GitHub HTTPS 주소는 `repos.toml`에서 관리한다. |

## 2. 폴더 배치

```text
~/no-adlockdown/      # 메타 레포 (기존 git 레포)
├─ README.md                            # 프로젝트 개요, 레포 지도, 시작 방법
├─ docs/                                # 조사·아키텍처·ADR (현재 문서들)
├─ repos.toml                           # 레포 목록: 이름, 경로, 원격, 기본 브랜치, 역할
├─ rust-toolchain.toml                  # 정본 툴체인 버전 (각 레포가 같은 값을 쓰는지 meta가 검사)
├─ scripts/meta                         # status / sync / dev-link / bump / check / test-all
├─ .gitignore                           # nal-*/ (하위 레포는 메타 레포가 추적하지 않음)
├─ infra/                               # (현재) Proxmox 랩 스크립트 → nal-lab으로 이관 예정
├─ nal-common/                          # git
├─ nal-winbase/                         # git
├─ nal-server/                          # git
├─ nal-agent/                           # git
├─ nal-broker/                          # git
└─ nal-lab/                             # git
```

**하위 레포를 서브모듈로 묶지 않는 이유.** 서브모듈은 메타 레포 커밋마다 하위 레포 커밋을 고정해야 해서, 여러 워커가 동시에 여러 레포를 바꾸는 상황에서 충돌과 "detached HEAD" 실수가 잦다. 버전 조합 고정은 `nal-lab/release-train.toml`이 맡고, 메타 레포는 문서와 레포 지도만 관리한다.

## 3. 레포별 경계

| 레포 | 크레이트·내용 | 산출물 | 소유 계약 | 빌드 대상 |
|---|---|---|---|---|
| **`nal-common`** | `proto/`, `common-proto`, `common-policy`, `common-crypto`, `pe-meta`, `policy-compiler`, `wdac-cip`(병행 트랙) | 라이브러리 크레이트(태그), `testvectors/` | **gRPC·봉투·번들·이벤트·브로커 IPC proto**, 서명 메시지 형식, 규칙 모델, 컴파일 결과 형식(정규화 XML), 테스트 벡터 | Linux + Windows 타깃 컴파일 검사 |
| **`nal-winbase`** | `win-common`(FFI 안전 래퍼: 토큰, SD/ACL, 파일 핸들, WinTrust, NCrypt, WMI, SCM, 서비스 골격), `win-ipc`(명명된 파이프 전송, 상대 검증) | 라이브러리 크레이트(태그) | 파이프 이름·DACL·상대 검증 절차(전송 계층) | Windows |
| **`nal-server`** | `policy-server`, `nal-admin`, DB 마이그레이션, systemd 유닛, 서버 구성 예시 | Linux 바이너리, `.deb`(M2) 또는 tar, 컨테이너(M3) | 관리 REST API(OpenAPI 문서) | Linux |
| **`nal-agent`** | `win-agent`, `wdac-engine`, `win-telemetry`, `spikes/`(S1, S2, S4, S5, S8, S9, S10) | `nal-agent.exe` | 하트비트 상태 증명 필드, `OsCapabilities` 형식(proto에 반영) | Windows |
| **`nal-broker`** | `win-broker`, `win-ui-cli`, `win-tray`, `win-shellext`(M3), `spikes/`(S3, S3b, S6, S7) | `nal-broker.exe`, `nal-run.exe`, `nal-tray.exe` | 브로커 판정 감사 이벤트 필드(proto에 반영) | Windows |
| **`nal-lab`** | `infra/proxmox`(현재 메타 레포의 `infra/` 이관), `installer/wix`, `release-train.toml`, `xtask`(lab-deploy, lab-test, lab-cip-diff, sign), `tests/e2e`, 랩 CA·서명 절차 | 서명된 MSI, 랩 배포 결과, E2E 보고서 | 랩 노드 정보(호스트명, 주소, 계정 이름) | Linux (Windows 산출물은 소비만) |

**경계 판단 기준**

- **변경 속도가 다른 것은 나눈다.** 계약(proto, 모델)은 느리게, Windows FFI 래퍼는 M0~M2 동안 빠르게 바뀐다. 그래서 `win-common`을 `nal-common`에 넣지 않고 `nal-winbase`로 뺐다. 계약 레포의 태그가 FFI 수정 때문에 자주 올라가지 않게 하기 위해서다.
- **신뢰 경계가 다른 것은 나눈다.** 에이전트(네트워크·파싱)와 브로커(토큰 발급)는 서로 다른 레포여서 리뷰와 보안 테스트 범위가 분명해진다([초기 설계 A13](https://github.com/no-adlockdown/no-adlockdown/blob/9f06d3ca2b84e5ffe38b89482ea923b62094b84e/docs/architecture.md#2-이-설계서의-핵심-결정-요약)).
- **통합 관심사는 한곳에.** MSI는 에이전트와 브로커 양쪽의 바이너리가 필요하므로 어느 한쪽이 아니라 `nal-lab`이 버전 조합을 고정해 만든다.

## 4. 의존성과 버전 관리

### 4.1 의존 그래프

```mermaid
flowchart BT
    COMMON["nal-common (계약, 순수 로직)"]
    WINBASE["nal-winbase (Windows FFI, 파이프)"]
    SERVER["nal-server"]
    AGENT["nal-agent"]
    BROKER["nal-broker"]
    LAB["nal-lab (통합, 랩, MSI, E2E)"]
    WINBASE -->|"Cargo git tag"| COMMON
    SERVER -->|"Cargo git tag"| COMMON
    AGENT -->|"Cargo git tag"| COMMON
    AGENT -->|"Cargo git tag"| WINBASE
    BROKER -->|"Cargo git tag"| COMMON
    BROKER -->|"Cargo git tag"| WINBASE
    LAB -.->|"산출물 (태그 빌드)"| SERVER
    LAB -.->|"산출물"| AGENT
    LAB -.->|"산출물"| BROKER
    AGENT <-.->|"IPC 계약만 (proto)"| BROKER
```

### 4.2 Cargo 의존성 표기

```toml
# nal-agent/Cargo.toml (예)
[workspace.dependencies]
common-policy = { git = "https://github.com/no-adlockdown/nal-common.git", tag = "v0.3.0" }
common-crypto = { git = "https://github.com/no-adlockdown/nal-common.git", tag = "v0.3.0" }
common-proto  = { git = "https://github.com/no-adlockdown/nal-common.git", tag = "v0.3.0" }
win-common    = { git = "https://github.com/no-adlockdown/nal-winbase.git", tag = "v0.3.0" }
win-ipc       = { git = "https://github.com/no-adlockdown/nal-winbase.git", tag = "v0.3.0" }
```

- **정본은 태그다.** CI와 `nal-lab` 통합 빌드는 항상 태그로 빌드한다. 각 의존성의 GitHub HTTPS 주소와 태그를 Cargo.toml에 기록한다.
- **로컬 동시 개발**: `scripts/meta dev-link nal-agent`가 `nal-agent/.cargo/config.toml`(gitignore 대상)에 다음을 써서 형제 폴더의 작업 트리를 직접 쓰게 한다. 커밋 전에 `meta check`가 이 파일이 추적되지 않는지 확인한다.

```toml
# nal-agent/.cargo/config.toml (커밋하지 않음)
[patch."https://github.com/no-adlockdown/nal-common.git"]
common-policy = { path = "../nal-common/crates/common-policy" }
common-crypto = { path = "../nal-common/crates/common-crypto" }
common-proto  = { path = "../nal-common/crates/common-proto" }
```

- 각 레포는 자기 `Cargo.lock`을 커밋한다(라이브러리 레포도 CI 재현성을 위해 커밋).
- 서드파티 크레이트 버전은 레포마다 `[workspace.dependencies]`로 관리하되, `tokio`, `prost`, `tonic`, `windows`, `rustls`처럼 **레포 경계를 넘는 타입이 걸린 크레이트**는 `nal-common`의 `deps-baseline.toml`에 기준 버전을 적고 `meta check`가 어긋남을 경고한다(두 버전이 섞이면 타입 불일치로 컴파일이 깨짐).
- 툴체인은 메타 레포의 `rust-toolchain.toml`이 정본이고 각 레포가 같은 값을 복사해 쓴다(`meta check`가 검사).

### 4.3 버전 규칙

| 레포 | 버전을 올리는 경우 |
|---|---|
| `nal-common` | proto에 필드 추가 → patch 또는 minor. **필드 삭제·번호 재사용·의미 변경 → minor(1.0 전) 그리고 금지 원칙**(아래 4.4). 규칙 모델·서명 형식 변경 → minor |
| `nal-winbase` | 공개 API 변경 → minor, 내부 수정 → patch |
| `nal-server` / `nal-agent` / `nal-broker` | 기능 → minor, 수정 → patch. 바이너리 버전은 하트비트로 보고됨 |
| `nal-lab` | 릴리스 트레인 이름 `train-YYYYMMDD-N` |

### 4.4 계약 변경 원칙

1. proto는 **추가만** 한다. 필드 번호 재사용·삭제·타입 변경 금지. 제거는 `reserved`로.
2. 서명 메시지 형식(`"NAL/1/" || type || 0x00 || payload`)과 봉투 구조를 바꾸려면 `magic`/접두사 버전을 올리고, 에이전트는 두 버전을 함께 검증할 수 있는 기간을 둔다.
3. `nal-common` CI는 직전 태그 대비 proto 호환성 검사(`buf breaking` 또는 동등 도구)를 돌린다.
4. 서버는 직전 2개 에이전트 마이너 버전과 호환([policy-model-and-protocol.md §7](policy-model-and-protocol.md#7-버전-관리)).

## 5. 크로스 레포 계약 테스트

| 계약 | 생산자 | 소비자 | 테스트 방법 |
|---|---|---|---|
| 서명 봉투·KeyCert | `nal-common` (`common-crypto`) | 서버(서명), 에이전트·브로커(검증) | `nal-common/testvectors/envelope/*.bin` + 기대 결과(유효, 서명 불일치, 용도 불일치, 만료, 롤백). 소비자 레포의 테스트가 고정 태그의 벡터를 **그대로** 통과해야 함 |
| 번들 | `nal-server` (컴파일·서명) | 에이전트 | 벡터: 입력 규칙 → 기대 번들 바이트(결정적 컴파일). 서버 테스트는 같은 바이트를 만들어야 하고, 에이전트 테스트는 그 바이트를 파싱·검증해야 함 |
| WDAC·AppLocker XML | `nal-common` (`policy-compiler`) | 에이전트(적용), 랩(차분) | `insta` 스냅샷이 계약. 랩에서 `ConvertFrom-CIPolicy`·CSP 적용 성공을 T2에서 확인 |
| gRPC `AgentGateway` | `nal-common` proto | 서버(구현), 에이전트(클라이언트) | `nal-common`이 제공하는 **모의 서버·모의 클라이언트 테스트 하네스**(`common-proto`의 `testing` 기능)로 양쪽이 같은 시나리오 스크립트를 돌림 |
| 브로커 IPC | `nal-common` proto + `nal-winbase` 전송 | 브로커(서버), `nal-run`·`nal-tray`(클라이언트), 에이전트(내부 채널) | 프레임 벡터(정상, 과대 프레임, 알 수 없는 버전) + Windows T3 테스트 |
| 이벤트 스키마 | `nal-common` proto | 에이전트·브로커(생산), 서버(수집) | 이벤트 샘플 벡터(원본 Windows 이벤트 XML → 정규화 결과). S5 스파이크의 원본 XML을 벡터로 승격 |
| 관리 REST | `nal-server` OpenAPI | `nal-admin`(같은 레포), 향후 웹 콘솔 | OpenAPI 스냅샷 |

**통합 검증 경로**

```mermaid
flowchart LR
    T1["레포별 CI: 단위·속성·계약 벡터 (T1)"] --> TAG["태그"]
    TAG --> BUMP["meta bump: 소비자 레포 의존 태그 갱신 + CI"]
    BUMP --> TRAIN["nal-lab release-train.toml 갱신"]
    TRAIN --> BUILD["통합 빌드: 서버 바이너리, 에이전트·브로커 바이너리, 랩 서명 MSI"]
    BUILD --> E2E["랩 배포 + E2E (T3·T4)"]
    E2E -->|"통과"| GOOD["트레인 확정 (태그)"]
    E2E -->|"실패"| ISSUE["원인 레포로 이슈"]
```

## 6. `scripts/meta` 명령 (메타 레포)

| 명령 | 동작 |
|---|---|
| `meta status` | 모든 하위 레포의 브랜치, 더러운 작업 트리, 최신 태그, 소비 중인 의존 태그를 표로 |
| `meta sync` | `repos.toml` 기준으로 없는 레포를 만들거나(초기화) 원격에서 가져옴 |
| `meta dev-link <repo> [--off]` | 형제 폴더 `[patch]` 설정을 켜고 끔 |
| `meta bump <dep-repo> <tag>` | 소비자 레포의 Cargo 의존 태그를 일괄 갱신하고 `cargo update -p` 실행 |
| `meta check` | 툴체인 일치, 기준 의존성 버전 일치, `dev-link` 파일 미추적, 순환 의존 없음 |
| `meta test-all` | 의존 순서대로 각 레포 T1 실행 (`nal-common` → `nal-winbase` → 나머지) |

## 7. M0~M1 초안 구현 순서

목표: **가장 빨리 Win11 VM에서 "등록 → 감사 모드 정책 적용 → 이벤트가 서버 인벤토리에 보임"을 끝까지 관통**시키고, 그 뒤에 폭을 넓힌다. Win10은 ISO가 확보되는 대로 같은 단계를 반복한다.

### 7.1 단계와 병렬 트랙

```mermaid
flowchart TD
    S0["0. 메타·레포 골격 (meta, repos.toml, 6개 레포 init, 툴체인, CI 골격)"]
    C1["1. nal-common v0.1: proto 최소셋, 봉투·KeyCert, 규칙 모델, 감사 모드 XML 컴파일, 테스트 벡터"]
    W1["2a. nal-winbase v0.1: 서비스 골격, WMI·CiTool 래퍼, EvtSubscribe 최소, 파일·SD 헬퍼"]
    SP["2b. 스파이크: agent/spikes S1 S2 S4 S5 S9, broker/spikes S3 S3b S6 S7"]
    L0["2c. nal-lab: infra 이관, 랩 준비 L-1~L-4, policy-srv 배포 스크립트, 랩 CA·서명"]
    SV1["3. nal-server v0.1: Enroll·mTLS·CA, 정책 CLI·게시·서명, GetBundle, Heartbeat, ReportEvents, LDAPS 동기화, 인벤토리"]
    AG1["4. nal-agent v0.1: 서비스, 등록, 번들 검증·캐시, OsCapabilities, WDAC·AppLocker 감사 배포, 수집, 스풀, 하트비트"]
    BR0["5. nal-broker v0.0: 서비스·파이프 골격 (비활성 설치)"]
    MSI["6. nal-lab: release-train v1, MSI, 랩 배포 자동화"]
    E2E["7. M1 E2E: ENR-01/02, DIR-01, DSC-01/02 (Win11 먼저, Win10 이어서)"]
    S0 --> C1
    S0 --> L0
    S0 --> SP
    C1 --> W1
    C1 --> SV1
    W1 --> AG1
    C1 --> AG1
    W1 --> BR0
    SP --> AG1
    SV1 --> MSI
    AG1 --> MSI
    BR0 --> MSI
    L0 --> MSI
    MSI --> E2E
```

### 7.2 단계별 상세

| 단계 | 레포 | 산출물 | 완료 기준 | 선행 |
|---|---|---|---|---|
| 0 | 메타 + 6개 | `repos.toml`, `scripts/meta`(status, dev-link, bump, check), 각 레포 `Cargo.toml` 워크스페이스·`rust-toolchain.toml`·`deny.toml`·CI 골격·README, `.gitignore` | `meta check` 통과, 각 레포 빈 빌드 성공(Windows 레포는 `cargo xwin build`) | — |
| 1 | `nal-common` | proto: `envelope`, `bundle`, `agent_gateway`(Enroll, GetBundle, Heartbeat, ReportEvents), `events`(3076/3077/8003/8004/4688 정규화). `common-crypto`: 봉투 서명·검증, KeyCert, 해시 체인. `common-policy`: Rule·Scope·Action 모델. `policy-compiler`: 감사 모드 WDAC 기본 정책 XML + AppLocker 감사 XML. `testvectors/` | 테스트 벡터 생성·검증, XML 스냅샷, Windows 타깃 컴파일 검사 → **태그 v0.1.0** | 0 |
| 2a | `nal-winbase` | `win-common`: 서비스 골격, WMI(조회 + `PutInstance`), 프로세스 실행(CiTool·PowerShell, 시간 제한), `EvtSubscribe`+북마크, SD·파일 핸들 헬퍼. `win-ipc`: 파이프 서버·클라이언트 골격 | Win11 VM에서 T3 통합 테스트 통과 → **v0.1.0** | 1 |
| 2b | `nal-agent/spikes`, `nal-broker/spikes` | S1·S2·S4·S5·S9(에이전트 쪽), S3·S3b·S6·S7(브로커 쪽) PoC와 결과 문서(`docs/architecture/spikes/Sx-*.md`, 메타 레포) | 스파이크 보고 → A3·A4·A6·A8·Q1 확정 또는 수정 | 0 (2a 일부 코드와 공유 가능) |
| 2c | `nal-lab` | `infra/proxmox` 이관(이력 보존), L-1(AD CS·LDAPS)·L-2(OU·그룹·계정)·L-3(OpenSSH·자동 로그온)·L-4(DNS·NTP), `policy-srv` 배포 스크립트(PostgreSQL 16, systemd), 랩 코드 서명 인증서, `xtask lab-test` | Linux 개발 머신에서 SSH로 두 VM 명령 실행, LDAPS 바인드 성공 | 0 |
| 3 | `nal-server` | 등록(토큰, CSR 서명, 에이전트 CA), mTLS 게이트웨이, `nal-admin`(키 의식, 정책 작성·게시, 등록 토큰), 번들 컴파일·서명, `GetBundle`·`Watch`(최소)·`Heartbeat`·`ReportEvents`, 이벤트 저장·인벤토리 집계, LDAPS 증분 동기화 | 모의 에이전트 하네스로 계약 테스트 통과, `policy-srv`에 배포 → **v0.1.0** | 1, 2c |
| 4 | `nal-agent` | 서비스, 등록·mTLS, 번들 검증·원자적 캐시·롤백 방지, `OsCapabilities`, `CiToolDeployer`·`CspBridgeDeployer`(감사 모드), AppLocker CSP(감사), 감사 정책 설정, 수집기(CodeIntegrity, AppLocker, Security 4688), 스풀·해시 체인, 하트비트 | 모의 서버 하네스 계약 테스트 + Win11 VM T3 → **v0.1.0** | 1, 2a, 2b(S1·S2·S4·S5) |
| 5 | `nal-broker` | 서비스·파이프 골격(판정 없음, 설치만 되고 상승 기능 비활성) | MSI 설치 시 서비스 등록·시작 | 2a |
| 6 | `nal-lab` | `release-train.toml` v1, WiX MSI(에이전트 + 브로커 골격, 등록 토큰 속성), 랩 서명, `xtask lab-deploy`(서버 배포 + 클라이언트 MSI 설치) | 한 명령으로 4노드 배포 | 3, 4, 5, 2c |
| 7 | `nal-lab/tests/e2e` | M1 시나리오 자동화: ENR-01·ENR-02·DIR-01·DSC-01·DSC-02 ([roadmap-and-lab.md §4](roadmap-and-lab.md#4-e2e-검증-시나리오)) | Win11 통과 → Win10 통과 → **M1 초안 완료**, E2E 보고서 | 6 |

### 7.3 병렬 작업 배치 (워커 배정 참고)

| 트랙 | 레포 | 시작 조건 | 비고 |
|---|---|---|---|
| A 계약 | `nal-common` | 단계 0 직후 | **임계 경로**. v0.1.0 태그가 B·C·D를 막으므로 가장 먼저, 범위를 최소로 |
| B 서버 | `nal-server` | `nal-common` v0.1.0 | 그전에는 DB 스키마·LDAPS 동기화(계약 무관 부분) 선행 가능 |
| C 에이전트 | `nal-winbase` → `nal-agent` | `nal-common` v0.1.0, S1·S2 결과 | 스파이크 결과가 늦으면 Win11 `CiToolDeployer`부터 |
| D 브로커 | `nal-broker` | 단계 0 직후 (스파이크) | M1에서는 스파이크와 골격만. 본 구현은 M2 |
| E 랩·통합 | `nal-lab` | 단계 0 직후 | 현재 진행 중인 Proxmox 작업을 이어받음 |

트랙 간 공유가 필요한 변경(proto 필드 추가 등)은 항상 `nal-common`에 먼저 반영하고 태그를 올린 뒤 `meta bump`로 전파한다. 급할 때는 `dev-link`로 먼저 개발하고, 머지 전에 태그로 바꾼다.

## 8. 기존 상태에서의 이행

| 현재 | 이행 |
|---|---|
| 메타 레포(`~/no-adlockdown`)에 커밋 없음, `docs/`와 `infra/` 존재 | 메타 레포 첫 커밋에 `docs/`를 넣는다. `infra/`는 랩 작업자가 정리를 마친 시점에 `nal-lab`으로 옮긴다(이 문서 작성자는 `infra/`를 건드리지 않음) |
| [rust-workspace.md](rust-workspace.md)의 단일 워크스페이스 배치 | 크레이트 목록·스택·테스트 계층은 유효. 디렉터리 배치만 이 문서 §3으로 대체 |
| `docs/architecture/spikes/` | 스파이크 결과 문서는 메타 레포 `docs/`에 둔다(레포 횡단 결정 근거이므로) |

</details>
