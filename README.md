# no-adlockdown

Windows 10/11의 실행 정책, 권한 상승 승인(EPM), NTFS 접근 권한을 중앙 관리하는 Rust 프로젝트입니다. 별도 커널 드라이버 없이 Windows 내장 정책 엔진을 사용하며, 관리자는 웹 콘솔에서 정책을 게시하고 승인 요청과 감사 이벤트를 확인합니다.

[기술 스택과 작동 원리](docs/architecture.md) · [한국어 사용 안내서](docs/manual/README.md) · [파일과 폴더 권한 신청](docs/manual/request.md) · [관리 콘솔 첫 점검](docs/manual/console.md)

## 어떻게 동작하나요?

관리자는 Linux 서버의 웹 콘솔에서 정책을 검토하고 발행합니다. Windows의 에이전트가 서명된 정책을 받아 적용하고, 브로커가 권한 상승 요청을 실행 직전에 다시 확인합니다.

| 사용자에게 필요한 작업 | 처리 방식 |
|---|---|
| 프로그램 실행 | WDAC가 PC 전체의 실행을 통제하고 AppLocker가 사용자·그룹별 규칙을 적용합니다. 감사 모드에서는 차단 대상을 기록하고 강제 모드에서는 차단합니다. |
| 한 번만 관리자 권한으로 실행 | 이미 적용된 규칙 안에서 단기 승인을 발급합니다. 사용자가 실행을 선택하면 브로커가 파일과 인자를 대조하고 해당 프로그램을 높은 권한으로 시작합니다. |
| 폴더 읽기 또는 수정 | 승인한 변경을 정책으로 발행하면 에이전트가 등록된 경로의 NTFS 접근 권한을 조정합니다. 만료되면 남은 권한을 다시 계산합니다. |

[구성도와 처리 과정](docs/architecture.md#시스템-구성) · [개발 환경과 의존성](docs/architecture/rust-workspace.md) · [시험 운영 범위](docs/architecture/operations-validation.md)

## 저장소

| 저장소 | 역할 |
|---|---|
| [no-adlockdown](https://github.com/no-adlockdown/no-adlockdown) | 아키텍처, 저장소 지도, 보안 검증 문서 |
| [nal-common](https://github.com/no-adlockdown/nal-common) | Protobuf 계약, 정책 컴파일러, 서명 검증 및 테스트 벡터 |
| [nal-winbase](https://github.com/no-adlockdown/nal-winbase) | Windows 토큰, NTFS ACL, 서비스와 명명된 파이프 라이브러리 |
| [nal-server](https://github.com/no-adlockdown/nal-server) | 정책 서버, 관리 웹 콘솔과 CLI |
| [nal-agent](https://github.com/no-adlockdown/nal-agent) | 정책 수신·적용, 권한 회수, 감사 이벤트 전송, 독립 복구기 |
| [nal-broker](https://github.com/no-adlockdown/nal-broker) | 승인된 실행 요청 검증, 권한 상승 브로커, 트레이와 사용자 CLI |

## 정책 배포와 복구

서버는 정책 번들과 실행 승인에 용도별 Ed25519 서명을 적용합니다. 에이전트는 서명 용도와 번들 버전을 검증한 뒤 WDAC 및 AppLocker 정책을 적용합니다. 브로커는 승인된 사용자·파일·인자를 확인하고, 동의가 필요한 작업에는 High-IL 창과 Windows UIPI를 사용합니다. NTFS 권한 처리는 고정한 디렉터리 핸들을 기준으로 `NtCreateFile` 상대 순회를 수행합니다. 두 서비스가 중지되더라도 독립 복구기 `nal-recover.exe`로 서명된 비상 정책을 적용할 수 있습니다. [아키텍처](docs/architecture.md)

## 소스에서 시작하기

Linux에 Git, rustup, Protobuf 컴파일러(`protoc`), C 빌드 도구를 설치합니다. 각 저장소의 `rust-toolchain.toml`이 Rust 버전을 고정합니다. 다음 명령으로 공통 계약의 테스트를 실행할 수 있습니다.

```sh
git clone --branch v0.3.0 https://github.com/no-adlockdown/nal-common.git
cd nal-common
cargo test --locked
```

서버의 호스트 테스트와 릴리스 빌드는 Perl, Make, curl, Python 3도 사용합니다. Windows x64 교차 빌드는 MSVC 대상과 cargo-xwin, LLVM 도구가 필요합니다. 서비스 설치와 키 발급은 각 구성 요소 README에서 설명합니다. [서버](https://github.com/no-adlockdown/nal-server/tree/v0.3.0) · [에이전트](https://github.com/no-adlockdown/nal-agent/tree/v0.3.0) · [브로커](https://github.com/no-adlockdown/nal-broker/tree/v0.3.0)

## 보안 검증

2026-12-12 패치 후 정적 재검증에서 보안 항목 5건과 회귀 항목 2건이 해결됐으며, 잔여 Critical·High·Medium 항목은 각각 0건이었습니다. 검토 범위와 운영 참고 사항은 [보안 감사 요약](docs/security/security-audit-summary.md)에 있습니다.

## 라이선스 및 비제휴 고지

프로젝트 코드는 `MIT OR Apache-2.0`으로 배포합니다. 사용자는 [MIT](LICENSE-MIT)와 [Apache License 2.0](LICENSE-APACHE) 중 하나를 선택할 수 있습니다. 제3자 자료에는 해당 자료에 표시된 라이선스가 적용됩니다.

no-adlockdown은 독립적인 클린룸 오픈소스 프로젝트입니다. IQPAD 또는 adLockDown과 제휴·후원·승인 관계가 없습니다.
