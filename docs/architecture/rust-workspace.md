# Rust 워크스페이스와 기술 스택

[전체 구성도](../architecture.md) · [저장소 관리](repo-structure.md) · [시험 절차](operations-validation.md#재현)

이 메타 저장소는 [repos.toml](../../repos.toml)로 다섯 개의 독립된 Cargo 워크스페이스를 관리합니다. 각 저장소의 루트에서 Cargo 명령을 실행합니다. [공통 툴체인](../../rust-toolchain.toml)은 Rust **1.100.1**입니다.

## 공개 소스 기준

2026년 12월 22일 확인한 커밋입니다. 패키지 버전은 모두 `0.3.0`입니다. 서버·에이전트·브로커에는 최초 릴리스 이후의 변경이 포함되어 있어 아래 커밋으로 소스를 구분합니다.

| 저장소와 확인한 Cargo.toml | 크레이트 | 주요 산출물 |
|---|---|---|
| [nal-common · d331370](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/Cargo.toml) | `common-proto`, `common-policy`, `common-crypto`, `policy-compiler` | 통신 형식, 정책 검증·변환, 서명 라이브러리 |
| [nal-winbase · d9331dd](https://github.com/no-adlockdown/nal-winbase/blob/d9331dd83c5b0d9da45a1824ab92c6b41cf0d187/Cargo.toml) | `win-common`, `win-ipc`, `win-acl`, `winbase-spike` | Windows 공통 라이브러리와 시험 도구 |
| [nal-server · e80f0f5](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/Cargo.toml) | `policy-server`, `nal-web`, `nal-admin` | Linux 정책 서버, 내장 웹 콘솔, 관리 CLI |
| [nal-agent · 4676f6c](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/Cargo.toml) | `win-agent`, `wdac-engine`, `win-telemetry` | `nal-agent.exe`, `nal-recover.exe` |
| [nal-broker · e8ea78c](https://github.com/no-adlockdown/nal-broker/blob/e8ea78c642cd1feadf97a470c3a370edb012e39e/Cargo.toml) | `win-broker`, `win-tray`, `win-ui-cli` | `nal-broker.exe`, `nal-tray.exe`, `nal-run.exe` |

서버는 `nal-common`을, 에이전트와 브로커는 `nal-common`과 `nal-winbase`를 사용합니다. `nal-winbase`도 공통 메시지 형식에 의존합니다. 저장소 사이의 Cargo 의존성은 공통 라이브러리의 `v0.3.0` 태그에 고정되어 있습니다.

## 개발에 쓰는 기술

| 영역 | 직접 사용한 기술 | 구현 근거 |
|---|---|---|
| 통신 형식 | Protobuf, Prost 0.13, Tonic 0.12, Serde | [Protobuf 빌드](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/crates/common-proto/build.rs) · [공통 의존성](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/crates/common-proto/Cargo.toml) |
| 정책 컴파일과 검증 | Rust, Ed25519, SHA-256, roxmltree | [컴파일러](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/crates/policy-compiler/src/v2.rs) · [서명 검증](https://github.com/no-adlockdown/nal-common/blob/d331370bc1150f72148b5812108aeb200f070523/crates/common-crypto/Cargo.toml) |
| 서버 | Tokio 1, Axum 0.7, axum-server와 OpenSSL, Tonic TLS, ldap3 0.11 | [서버 의존성](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/Cargo.toml) · [리스너 구성](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/main.rs) |
| 관리 화면 | HTML, CSS, JavaScript, WOFF2 | [서버에 포함되는 웹 자산](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/nal-web/src/lib.rs) |
| 저장소 | SQLite, rusqlite 0.32 | [서버 연결](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/src/lib.rs) · [이벤트 대기열](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-telemetry/src/lib.rs) · [실행 승인 원장](https://github.com/no-adlockdown/nal-broker/blob/e8ea78c642cd1feadf97a470c3a370edb012e39e/crates/win-broker/src/windows/ledger.rs) |
| Windows | windows, windows-sys, windows-service, Win32 Shell, 명명된 파이프 | [에이전트](https://github.com/no-adlockdown/nal-agent/blob/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c/crates/win-agent/Cargo.toml) · [브로커](https://github.com/no-adlockdown/nal-broker/blob/e8ea78c642cd1feadf97a470c3a370edb012e39e/crates/win-broker/Cargo.toml) · [트레이](https://github.com/no-adlockdown/nal-broker/blob/e8ea78c642cd1feadf97a470c3a370edb012e39e/crates/win-tray/Cargo.toml) |

표의 의존 버전은 매니페스트에 선언한 범위입니다. 실제 빌드에 쓰이는 버전은 각 저장소의 `Cargo.lock`에서 확인합니다.

## 빌드와 검증

Linux 호스트에 Rust 툴체인, C 빌드 도구와 `protoc`를 준비합니다. 서버 빌드에는 Perl과 Make도 필요합니다. 일반 호스트 테스트는 각 저장소에서 아래와 같이 실행합니다.

```sh
cargo test --workspace --locked
```

Windows x64 교차 빌드에는 LLVM과 `cargo-xwin`, MSVC 대상 및 Windows SDK가 필요합니다. `nal-agent`와 `nal-broker` 각각의 루트에서 실행합니다.

```sh
export CARGO_TARGET_X86_64_PC_WINDOWS_MSVC_RUSTFLAGS='-C target-feature=+crt-static'
cargo xwin build --workspace --release --locked --target x86_64-pc-windows-msvc
```

- 웹 콘솔은 [Playwright와 Chromium을 사용한 격리 시험](https://github.com/no-adlockdown/nal-server/blob/e80f0f5248c825119e727a32ac3d9369a0909dc8/crates/policy-server/tests/browser.md)으로 확인합니다. 운영 서버에 브라우저 시험 도구를 설치할 필요는 없습니다.
- Windows 교차 빌드는 실행 파일 생성을 확인합니다. 서비스 시작, 실제 정책 적용, 서명된 동의창, 재부팅 후 복구는 대상 OS에서 별도로 확인합니다.
- 초기 워크스페이스 후보와 시험 계획은 [설계 원문](https://github.com/no-adlockdown/no-adlockdown/blob/9f06d3ca2b84e5ffe38b89482ea923b62094b84e/docs/architecture/rust-workspace.md)에 남아 있습니다.
