# 운영 검증 결과

판정은 **제한된 시험 운영**이다. [검증 기준](operations.md)에 따라 정상 연결, 장애 시 원장 정합성, 권한 안전성 및 실제 사용성을 각각 판정한다. 이 기록은 보안 재검토와 실제 Windows 사용성 평가 전의 개발 측정이다.

## 검증 경계

서버는 [수집 작업 동시성 제한](https://github.com/no-adlockdown/nal-server/pull/10), 단말은 [ACK 후 상태 확인](https://github.com/no-adlockdown/nal-agent/pull/5), 브로커는 [탐색기 메뉴](https://github.com/no-adlockdown/nal-broker/pull/2)까지 포함한다. Linux 일반 테스트는 nal-common 27건, nal-winbase 16건, nal-server 22건, nal-agent 20건, nal-broker 19건을 통과했다. 기본 실행에서 제외된 부하 2종, 복구, 브라우저, 재연결 시험은 별도로 실행했다.

v0.3.0 패키지의 v1·v2 통신 형식을 유지한다. nal-common 및 nal-winbase는 공개 v0.3.0 태그를 유지한다.
새 서버와 기존 단말 조합에서 수집 상태는 미보고다. 새 단말의 선택적 nal-health-v1 메타데이터가 없거나 유효하지 않아도 서명과 인증, 영수증 검증은 그대로 진행한다.
서버의 새 API와 해당 웹 자산을 같이 빌드하고, 에이전트와 브로커를 각각 시험한다.
기존 v1과 v2의 신뢰 하한과 영수증 순번을 유지한다. 단말 상태 디렉터리를 초기화하지 않는다.

|항목|측정 결과|판정|
|---|---|---|
|저장소 단일 작성자|별도 부하와 동시 실행. 12,000건, 119.992초, 100.01건/s, 쓰기 p95 4.034ms, 예정 시각부터 키 조회 p95 4.535ms|저장 경로 한정 통과|
|1,000개 mTLS 연결, 초당 100건|별도 DB 및 빌드와 동시 실행. 12,000건 모두 저장·ACK·검색, 120.323초, 99.731건/s, ACK p95 10.148ms, 검색 p95 490.835ms, 최대 547.306ms, 미확인 ACK 표본 최대 3건, 종료 0건|입력과 검색 충족. 조회 대기 포함 평균은 100건/s 미만|
|1,000개 mTLS 연결, 초당 110건|13,200건 모두 저장·ACK·검색, 120.313초, 109.714건/s, ACK p95 10.664ms, 검색 p95 486.826ms, 최대 633.806ms, 미확인 ACK 표본 최대 4건, 종료 0건|여유 입력에서 전 구간 100건/s 이상|
|월간 가용성과 Windows 발생→검색|인증된 요청의 성공 및 소요 시간 기록. 실제 단말과 월간 외부 관측 없음|미판정|
|단절·재시작·저장 실패|서버 중단, 로컬 삭제 오류, 재전송 후 8002~8007 각 1건과 순번 6 유지. 다음 heartbeat 대기 1→0. 초기 65건 전송 및 재전송 후 65건 유지|합성 입력 범위 통과|
|승인·실행 권한|동시 결정 1건, 동일 서명 재사용, 만료·사용 소진·폐기 및 자기 승인 거부. 잘못된 링의 요청과 영수증 차단|등록·검증·원장 범위 통과. Windows 실행 횟수 미측정|
|격리 전환·복귀|사본 나이 59/59ms, 정상 재연결과 확인 838/733ms. 회수 전 정상 해시 사본 거부, 최신 상태 및 서명 폐기 원문 일치, 세션·등록 토큰 제거|작은 DB를 같은 장비에서 검증. 전체 장애 RPO·RTO 미판정|
|접근성·사용성|Chromium에서 로그인, 희소 검색, 경보, 규칙 초안 대상·해시, 요청 반려와 승인, 전송 중단 및 고대비 390px 화면 확인|자동화 한정 통과. 양 역할 초심자 0명으로 무도움 성공률 미산출|

부하 측정은 Linux 로컬 개발 빌드에서 120초간 예정한 전체 이벤트를 분모로 한다. 계정과 인증서 생성은 제외한다. 별도 인증서로 연결한 루프백 단말 1,000개에 입력을 분산했다. HTTPS 콘솔 검색에서 단말 ID와 순번이 처음 관측된 시각까지 주기적 조회 대기를 포함한다. 미확인 ACK 표본은 매 검색 시점의 예정 수에서 일치하는 ACK 수를 뺀 값이다. 프로세스 지연이나 동시 빌드의 영향이 있을 수 있다.

초기 시험에서 별도 DB 쓰기와 빌드가 겹치자 콘솔 요청이 실패했다. 별도 DB 부하를 제외한 재시험에서도 12,000개를 저장하고 ACK했지만, 첫 100건만 관측하는 시험에서 3개가 누락됐다. 이 두 시험은 실패로 집계했다. [부하 시험 개선](https://github.com/no-adlockdown/nal-server/pull/9) 후 100건/s 기본 시험에서 12,000건 전부를 확인했다. 총 120.372초, 평균 99.691건/s, 검색 p95 480.217ms였다. 110건/s 및 페이지 크기 25 조건에서 후속 페이지 430개를 조회해 13,200건 전부 확인했다. 총 120.362초, 평균 109.669건/s, 검색 p95 679.130ms였다. 이후 서버 변경과 분리해 측정했다.

- 부하 도구에서 새 행이 100개 이상 쌓이면 이전 관측 범위와 겹칠 때까지 다음 페이지를 가져온다. 최초 관측까지의 모든 대기 시간을 포함하고, 검색되지 않거나 응답이 누락되면 실패한다. 5초 요청 제한을 유지했다.
- 단일 DB 작성자를 기다리는 이벤트 저장 작업에 동시에 할당할 수 있는 블로킹 스레드를 4개로 제한했다. 대기 중인 요청은 비동기로 순서를 기다린다. 요청 취소 후에도 이미 시작한 DB 작업이 끝날 때까지 할당량을 유지한다. 느린 디스크의 처리율 자체는 보장하지 않는다.

동시 시험에서 콘솔 로그인과 필터 조회 총 260회가 HTTP 200으로 완료됐다. 서버 내부 최대 HTTP 처리 시간은 21.976ms였다. 첫 실패의 curl 종료 코드는 기록되지 않았고, 교차 빌드의 작업량과 디스크 상황이 달라 단일 원인과 개선 폭을 확정하지 않았다.

Windows의 수집 주기와 디스크, 실제 네트워크, AD 동시 부하 및 대규모 백업 시간을 별도로 검증해야 한다.

## 재현

각 저장소 루트에서 Rust 1.100.1과 protoc를 사용한다. Linux의 Python 3.11 이상과 curl, OpenSSL 명령 도구를 준비한다.
서버 저장소에서 아래를 실행한다. 기본 측정은 순차로 실행한다. 동시 부하를 비교할 때는 별도 셸에서 기본 transport_load를 시작한 23초 뒤 sustained_ingest와 두 Windows 프로젝트의 시험 빌드를 함께 시작한다. 실제 단말과 운영 도메인은 사용하지 않는다.

```sh
cargo fmt --all --check
cargo build --workspace --locked
cargo test --workspace --locked
cargo test --workspace --locked --lib sustained_ingest -- --ignored --nocapture
cargo test --workspace --locked --test protocol transport_load -- --ignored --nocapture
NAL_TEST_EPS=110 NAL_TEST_PAGE_SIZE=25 cargo test --workspace --locked --test protocol transport_load -- --ignored --nocapture
NAL_TEST_EPS=110 cargo test --workspace --locked --test protocol transport_load -- --ignored --nocapture
cargo test --workspace --locked --test protocol recovery_drill -- --ignored --nocapture
NAL_TEST_SERVER="$PWD/target/debug/policy-server" cargo test --workspace --locked --lib browser_workflow -- --ignored --nocapture
```

브라우저는 nal-server의 crates/policy-server/tests/browser.md에 따라 Playwright 및 Chromium을 준비한다.
nal-agent에서는 같은 상위 디렉터리에 빌드한 서버가 있을 때 다음을 실행한다.

```sh
NAL_TEST_SERVER="$PWD/../nal-server/target/debug/policy-server" cargo test --workspace --locked --test reconnect -- --ignored --nocapture
```

nal-agent 및 nal-broker 각 루트에서 Windows x64 교차 빌드를 확인한다. 생성물은 서명 전 검증용이다.

```sh
cargo fmt --all --check
cargo test --workspace --locked
export CARGO_TARGET_X86_64_PC_WINDOWS_MSVC_RUSTFLAGS='-C target-feature=+crt-static'
cargo xwin build --workspace --release --locked --target x86_64-pc-windows-msvc
cargo xwin test --workspace --release --locked --target x86_64-pc-windows-msvc --no-run
```

두 Windows 프로젝트의 release와 테스트 실행 파일을 모두 빌드했다. 정적 라이브러리의 디버그 정보가 없어 LNK4099 경고가 발생했다. 실행 파일의 서명 및 Windows 설치·실행은 별도 확인이 필요하다.

## 운영 전 남은 조건

- 독립 장애 영역, 최신 외부 체크포인트와 쓰기 차단 절차, 서명 키 보호 및 단일 작성자 강제 수단이 필요하다. 오래된 복원본으로 쓰기를 열면 이미 확인된 이벤트와 폐기 상태가 되돌아갈 수 있다. nal-server의 deploy/recovery.md에 따라 검증 실패 시 격리를 유지한다.
- LDAP 인증서·그룹·계정 상태를 다시 확인하지 못하면 접근을 차단한다. 정상 AD 장애 전환과 외부 분 단위 정상 요청 관측을 마련한다.
- 이벤트 열람 기간 설정은 물리 삭제와 별도다. 원장 분리, 보관 용량, 백업 폐기 및 접근 통제는 조직별로 검증한다. 단말 로그가 이미 덮어써진 경우 유실 건수나 원문 복구를 보장하지 않는다.
- Windows 10 및 11에서 실제 서명, 서비스, 정책 적용·복구, Explorer와 트레이의 키보드·포커스·고대비 및 동의 흐름을 재검증한다. 사람 평가는 양 역할 각각 5명 이상, 4과제 전부를 포함하고 위험 오조작 1건도 허용하지 않는다.
