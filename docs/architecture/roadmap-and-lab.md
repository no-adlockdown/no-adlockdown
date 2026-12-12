# 단계별 구현 로드맵과 Proxmox 4노드 랩 검증 계획

- 상위 문서: [architecture.md](../architecture.md)
- 랩 구축 문서: 비공개 통합 랩 문서 (다른 작업자 소관. 이 문서는 그 구성을 전제로 검증 계획만 정한다)

## 1. 랩 구성 (infra/proxmox와의 대응)

| VMID (현재) | 이름 | OS | NAL 역할 | 비고 |
|---|---|---|---|---|
| 106 | `ad-dc` | Windows Server 2019 (평가판) | AD DS, DNS, (추가 권장) AD CS | 도메인 예시 `lab.example.test` |
| 107 | `policy-srv` | Ubuntu Server 24.04 | `policy-server`, PostgreSQL 16 | 스냅샷 가능 |
| 108 | `win11-client` | Windows 11 Enterprise (평가판) 26H2, vTPM | 에이전트·브로커 (Win11 경로: `CiToolDeployer`) | 스냅샷 불가, 전체 백업으로 기준점 |
| 109 | `win10-client` | Windows 10 Enterprise (ISO 확보 대기), vTPM | 에이전트·브로커 (Win10 경로: `CspBridgeDeployer`) | 스냅샷 불가, 전체 백업으로 기준점 |

### 1.1 NAL 검증을 위해 랩에 추가로 필요한 준비 (랩 담당과 조율)

| # | 항목 | 이유 | 시점 |
|---|---|---|---|
| L-1 | `ad-dc`에 AD CS 엔터프라이즈 CA 설치 또는 DC 인증서 발급 | 서버의 **LDAPS** 연결, 랩 코드 서명 인증서 발급 | M0 |
| L-2 | 랩 OU·그룹·계정 생성 (아래 표) | 사용자·그룹별 규칙 검증 | M0 |
| L-3 | 클라이언트 두 대에 OpenSSH 서버, 테스트 사용자 자동 로그온 구성 | Linux 개발 머신에서 T3·T4 원격 실행 | M0 |
| L-4 | `policy-srv` DNS A 레코드, AD DC와 NTP 동기화 | mTLS 이름 검증, TimeToken 기준 | M0 |
| L-5 | 클라이언트 기준점: `02-domain-joined` 전체 백업, 이후 `03-nal-audit`, `04-nal-enforce` | 강제 모드 테스트 전 복구 지점 | 각 마일스톤 |
| L-6 | (Q5 결정 시) Windows Pro VM 1대 추가 또는 한쪽 재설치 | Pro 에디션 검증 | M2 전 |
| L-7 | 평가판 만료 일정 관리: Windows Server 평가판(통상 180일), Windows 클라이언트 Enterprise 평가판(통상 90일) | 장기 테스트 중 만료로 인한 중단 방지 | 상시 |

**랩 AD 객체 계획**

| 종류 | 이름 | 용도 |
|---|---|---|
| OU | `OU=NAL-Lab` 아래 `Users`, `Computers`, `Groups` | 동기화 범위 |
| 사용자 | `std-alice`(표준, 개발), `std-bob`(표준, 재무), `std-carol`(표준, 그룹 없음), `it-dave`(IT 관리자) | 사용자별 규칙 |
| 그룹 | `NAL-Dev`, `NAL-Finance`, `NAL-ITAdmins`(AppLocker 전체 허용·로컬 관리자 허용 구성원), `NAL-Admins`, `NAL-Approvers`(콘솔 역할) | 규칙 대상, RBAC |
| 서비스 계정 | `svc-nal-sync` (읽기 전용) | LDAPS 동기화 |
| 컴퓨터 | `win10-client`, `win11-client` → `OU=NAL-Lab,OU=Computers` | 호스트 그룹 |

## 2. M0 스파이크 목록

설계의 **[랩 검증 필요]** 항목을 구현 전에 확인한다. 각 스파이크는 Win10·Win11 양쪽에서 실행하고 결과를 `docs/architecture/spikes/Sx-*.md`로 남긴다.

| ID | 질문 | 방법 | 설계 영향 |
|---|---|---|---|
| S1 | WDAC 배포 경로별 동작: 추가·같은 ID 교체·제거, 감사→강제, 강제→감사의 재부팅 필요 여부. Win10 CSP Bridge가 재부팅 없이 적용되는가 | Win11: `CiTool`. Win10: `MDM_ApplicationControl_Policies01_01`, 파일 배치. 테스트 정책(감사 모드)으로 매트릭스 작성 | [windows-compat.md §2](windows-compat.md#2-wdac-정책-배포갱신-경로의-os별-차이) 재부팅 표 확정 |
| S2 | AppLocker CSP를 MDM 미등록 기기에서 WMI Bridge로 적용할 수 있는가. 실효 정책 읽기, 감사·강제 전환 | 두 OS에서 EXE/MSI/Script 모음 적용 후 8003/8004 확인 | A4 확정 또는 대체 경로 |
| S3 | S4U + LocalGroups 토큰: 로그온 유형(Batch/Network)별 로그온 권한 검사, UAC 필터링 여부, IL, 데스크톱 접근(로그온 SID 추가), 네트워크 자격 부재, **DC 단절 시 실패 여부** | 최소 PoC(`win-common` 프로토타입)로 `whoami /all` 상당 정보 덤프 | A6 확정, Q1 근거 |
| S3b | `NtCreateToken` 방식: 가상 서비스 계정에 "토큰 개체 만들기" 권한을 부여해 `SeCreateTokenPrivilege`가 토큰에 들어가는가. 사용자 LUID 재사용 시 네트워크 자격·매핑 드라이브 유지, Defender 반응 | PoC, Defender 기본 설정에서 경보 확인 | Q1 근거 |
| S4 | `ConvertFrom-CIPolicy`를 SYSTEM으로, NAL WDAC 스크립트 강제(CLM) 아래에서 실행할 수 있는가. 같은 XML의 Win10·Win11 산출물이 같은가 | 감사→강제 정책 적용 상태에서 실행 | A3 확정 또는 안 B 전환 |
| S5 | 이벤트 필드: 3076/3077/3089, 8003/8004의 해시·서명자 필드, 4688 `TokenElevationType`·명령줄, ETW Kernel-Process의 헤더 PID와 `ParentProcessID` 차이(부모 위조 시) | 수집기 프로토타입으로 원본 XML 저장 | 수집 스키마 확정 |
| S6 | 상승 표식 SID AppLocker 거부가 상승 프로세스의 자손에 적용되는가. 존재하는 로컬 그룹 SID를 `LocalGroups`로 넣었을 때 AppLocker가 매칭하는가 | S3 토큰으로 `cmd.exe` 실행 시도 | A8 확정 |
| S7 | 핸들 잠금 의미론: 쓰기·삭제 공유 거부 핸들이 열린 동안 파일·상위 폴더 이름 바꾸기 차단 여부, 스트림 읽기 방법 | 테스트 프로그램 | [epm-broker.md §4](epm-broker.md#4-실행-시점-toctou-방지) 확정 |
| S8 | 정적 링크 Rust 바이너리에서 "Microsoft 서명 DLL만 로드" 완화가 동작하는가 | `SetProcessMitigationPolicy` 후 기능 테스트 | 자기보호 L4 |
| S9 | `cargo-xwin` 빌드 산출물이 두 OS에서 실행되는가 (서비스 등록, WinRT 토스트) | 헬로 서비스 | 빌드 전략 확정 |
| S10 | 두 OS에서 `%WINDIR%`·`%PROGRAMFILES%` 아래 표준 사용자 쓰기 가능 폴더 목록 | ACL 스캔 도구 | AppLocker I-4 예외 목록 |

## 3. 마일스톤

```mermaid
flowchart LR
    M0["M0 기반·스파이크 (2~3주)"] --> M1["M1 등록·감사·디스커버리 (4~6주)"]
    M1 --> M2["M2 강제·EPM 브로커·승인 (6~8주)"]
    M2 --> M3["M3 하드닝·운영 기능 (6~8주+)"]
```

기간은 1~2인 개발 기준의 대략적인 추정이다. 파트별 레포로 나눈 뒤의 **M0~M1 초안 구현 순서와 병렬 트랙**은 [repo-structure.md §7](repo-structure.md#7-m0m1-초안-구현-순서)에 있다.

### M0 — 기반과 스파이크

| 산출물 | 완료 기준 |
|---|---|
| 랩 준비 L-1~L-4 | 두 클라이언트 도메인 가입, LDAPS 연결, SSH 원격 실행 |
| Cargo 워크스페이스 스캐폴딩, CI(lint, test-core, xwin 빌드) | Linux에서 `cargo nextest` 통과, Windows 타깃 링크 성공 |
| `common-policy` 모델, `policy-compiler`의 WDAC·AppLocker XML 생성 + 스냅샷 테스트 | 수작업 정책과 동등한 XML |
| `common-crypto` 봉투·KeyCert, `nal-admin key ceremony` | 테스트 벡터 통과 |
| 스파이크 S1~S10 보고 | Q1·A3·A4·A6·A8 확정 또는 수정 |

### M1 — 등록, 감사, 디스커버리

| 산출물 | 완료 기준 |
|---|---|
| 서버: 등록·mTLS, 에이전트 CA, LDAPS 동기화, 정책 저장소·게시·서명, 번들 배포, 이벤트 수집, 인벤토리, 하트비트 상태 대조 | E2E ENR·DSC 시나리오 통과 |
| 에이전트: 서비스, 번들 검증·캐시, `OsCapabilities`, WDAC 감사 모드 배포(Win11 CiTool, Win10 CSP Bridge), AppLocker 감사 모드, 감사 정책 설정, 수집기, 스풀 | 두 OS에서 같은 정책으로 같은 이벤트 수집 |
| MSI (랩 서명) | 무인 설치·제거 |

### M2 — 강제, EPM 브로커, 승인

| 산출물 | 완료 기준 |
|---|---|
| WDAC 강제 + 보충 정책, AppLocker 사용자·그룹별 강제, 린트 L-1~L-7 | ENF 시나리오 |
| 브로커: 파이프, 핸들 기반 검증, 스테이징, 규칙 판정, E1 토큰(또는 Q1 결과), 템플릿, 표식 SID, 잡 객체, 확인 UI | EPM·SEC 시나리오 |
| `nal-run`, 우클릭 verb, `nal-tray`(알림, 신청, 재로그온 안내) | UX 시나리오 |
| 승인 워크플로, Grant, 시간 제한, 회수 | APR 시나리오 |
| 로컬 Administrators 회수·재부여, UAC 설정(Q9) | ADM 시나리오 |
| 오프라인 상태 머신, 신뢰 시각, 롤백 방지 | OFF 시나리오 |
| 자기보호 L1~L9, 변조 경보 | TAM 시나리오 |
| (Q5) Pro VM 검증 | 같은 시나리오 Pro 통과 |

### M3 — 하드닝과 운영

| 항목 |
|---|
| `wdac-cip` 순수 Rust `.cip` 서버측 생성 전환 (차분 테스트 통과 조건) |
| 서명된 WDAC 정책, Managed Installer(`nal-mi-host`) |
| 오프라인 일회성 코드, 반출 모드 |
| Win11 최상위 우클릭 메뉴(`IExplorerCommand` + 희소 패키지) |
| (Q1 결과에 따라) `NtCreateToken` 전략, 반출 모드 상승 |
| 에이전트 자동 업데이트·롤백, 웹 관리 콘솔, SIEM 전달 고도화, TPM 키 증명, HSM |
| WESP(Win11) 조사: 자동 상승·실행 전 개입 지점 가능성 |

## 4. E2E 검증 시나리오

판정 기준의 "두 OS"는 Win10과 Win11 모두에서 같은 결과가 나와야 한다는 뜻이다. Pro 열은 Q5 결정 후 추가한다.

| ID | 단계 | 시나리오 | 통과 기준 (두 OS) |
|---|---|---|---|
| ENR-01 | M1 | MSI + 등록 토큰으로 설치 | 서버에 `Active` 호스트, 인증서 발급, `OsCapabilities`에 Win11 `citool`=있음, Win10 `mdm_bridge`=있음 |
| ENR-02 | M1 | 만료·사용 완료 토큰, AD에 없는 컴퓨터로 등록 | 거부, 감사 로그 |
| DIR-01 | M1 | AD에서 `std-bob`을 `NAL-Finance`에 추가 | 15분 안에 서버 반영 |
| DSC-01 | M1 | 감사 모드에서 서명 없는 테스트 EXE 실행 | 3076·8003 수집, 인벤토리에 사용자·기기와 함께 표시 |
| DSC-02 | M1 | 사용자가 아직 관리자일 때 관리자 권한으로 앱 실행 | 4688 Full 토큰 → "관리자 권한 필요 앱" 표시, 규칙 후보 생성 |
| ENF-01 | M2 | 강제 모드에서 `Downloads`의 서명 없는 EXE 실행 | 3077 차단, 트레이 알림 |
| ENF-02 | M2 | `NAL-Dev`에게만 허용한 앱을 `std-alice`(허용)와 `std-bob`(거부)이 실행 | alice 성공, bob 8004 차단 |
| ENF-03 | M2 | 권장 차단 LOLBin(`mshta` 등) 실행 | 차단 |
| ENF-04 | M2 | 허용 경로 아래 사용자 쓰기 가능 폴더에 EXE 복사 후 실행 | 차단 (I-4, 옵션 18) |
| ENF-05 | M2 | 보충 정책에 앱 추가 게시 | 재부팅 없이 실행 가능 (Win10은 S1 결과에 따름) |
| ENF-06 | M2 | 기기 전체 거부 추가, 이어서 거부 제거(완화) | 추가 즉시 반영, 완화는 예약 재부팅 후 반영 + 상태 `PendingReboot` 보고 |
| EPM-01 | M2 | `std-alice`가 승인된 설치 MSI를 우클릭 상승 | 설치 성공, 4624(S4U)·4696 기록, 상승 프로세스 IL High, 삭제 특권 없음, 표식 SID 존재 |
| EPM-02 | M2 | 규칙 없는 EXE 상승 요청 → 승인 요청 → 승인자 승인 | 승인 대기 → Grant 수신 → 확인 UI → 실행. Grant 만료 후 재실행 거부 |
| EPM-03 | M2 | 파일 공유(UNC)의 승인된 설치 파일 상승 | 사용자 자격으로 읽어 스테이징 후 실행 |
| EPM-04 | M2 | `drop.standard`로 실행 | Administrators deny-only, 특권 없음 |
| SEC-01 | M2 | TOCTOU: 상승 요청 직후 원본 파일 교체 시도 | 교체 실패(공유 위반) 또는 사후 검증 실패로 종료 |
| SEC-02 | M2 | 상승 앱의 "열기" 대화상자에서 `cmd.exe`·`powershell.exe` 실행 | 표식 SID 규칙으로 차단 (8004) |
| SEC-03 | M2 | 가짜 클라이언트가 다른 사용자 SID를 메시지에 넣어 요청 | 무시, 실제 토큰 기준 판정 |
| SEC-04 | M2 | 브로커 중지 상태에서 같은 이름 파이프 선점 후 `nal-run` 실행 | 클라이언트가 서버 검증 실패로 연결 종료 |
| SEC-05 | M2 | Medium 프로세스가 상승 프로세스에 `OpenProcess(PROCESS_VM_WRITE)`, `SendInput` | 실패 |
| SEC-06 | M2 | 부모 PID를 위조해 프로세스 생성 | ETW 기반 `ParentSpoofDetected` 이벤트 |
| SEC-07 | M2 | 상승 앱 폴더에 DLL 심기(다운로드 폴더) | 스테이징 사본 실행으로 무효 |
| OFF-01 | M2 | `policy-srv` 네트워크 차단 후 재부팅 | 차단 정책 유지, 캐시 번들로 동작, 상태 `Stale`→`Grace` |
| OFF-02 | M2 | 오프라인 중 시계를 과거로 되돌림 | 시계 되돌리기 탐지, 신뢰 시각 사용 |
| OFF-03 | M2 | 이전 버전 서명 번들 재주입 | 거부 (롤백 방지) |
| OFF-04 | M2 | DC까지 차단한 오프라인 상태에서 상승 (E1) | Q1 결과대로 동작 (E1이면 "오프라인 상승 불가" 안내) |
| TAM-01 | M2 | 표준 사용자가 `sc stop NalAgent` | 접근 거부 |
| TAM-02 | M2 | 상승 컨텍스트에서 NAL 서비스 중지·레지스트리 변경 시도 | 거부 또는 서버 경보 |
| TAM-03 | M2 | 관리자(`it-dave`)가 에이전트 제거·정책 파일 삭제 | 하트비트 누락·상태 불일치 경보. WDAC 정책은 남음 |
| TAM-04 | M2 | 안전 모드 부팅 | WDAC 집행 지속, 서버에 안전 모드 부팅 보고 |
| ADM-01 | M2 | 콘솔에서 사용자 관리자 권한 회수 | 로컬 Administrators에서 제거, 트레이 재로그온 안내, 재로그온 후 표준 사용자 |
| ADM-02 | M2 | 시간 제한 관리자 재부여 | 만료 시 자동 제거 |
| APR-01 | M2 | 승인 거부, 대기 만료, 회수 | 각 상태 전이와 감사 기록, 회수 시 잡 종료 |
| COMPAT-01 | M2 | Win11 Smart App Control·Administrator protection 상태 탐지 | 상태 보고, 공존 경고 |
| PERF-01 | M2 | 이벤트 폭주(1분 1만 건 프로세스 생성) | 에이전트 CPU·메모리 예산 준수, 보안 이벤트 손실 없음 |

## 5. 테스트 자료

| 자료 | 만드는 방법 |
|---|---|
| 서명 없는 테스트 EXE·DLL | 워크스페이스의 테스트 크레이트(무해한 동작) |
| 랩 서명 EXE·MSI | 랩 CA 코드 서명 인증서 + `osslsigncode`, WiX로 테스트 MSI |
| 상용 서명 앱 | 공개 배포되는 서명된 무료 프로그램 (게시자 규칙 테스트용) |
| TOCTOU·파이프 공격 도구 | 방어 검증용 최소 도구를 `tests/e2e/tools`에 두고 랩에서만 실행 |

## 6. 일정 위험과 의존

| 위험 | 대응 |
|---|---|
| Win10 ISO 미확보 (랩 README 기준) | Win11 경로로 M0~M1을 먼저 진행. Win10 전용 항목(S1·S2의 CSP Bridge)은 ISO 확보 즉시 실행 |
| Pro 에디션 미검증 (Q5) | M2 전에 결정 |
| 평가판 만료 | L-7 일정표, 만료 전 기준점 백업 |
| 클라이언트 스냅샷 불가 | 감사 모드 우선 자동화, 강제 모드는 백업 후 수동 |
| VLAN 90 서브넷·DNS 미정 (랩 README) | 랩 담당 결정 후 서버 주소·인증서 이름 확정 |
