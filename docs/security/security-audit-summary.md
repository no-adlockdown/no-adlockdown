# PASS (Critical/High/Medium 0건)

- 최종 재검증일: 2026-12-12 (UTC)
- 대상 checkout: `nal-common v0.2.2`, `nal-winbase v0.2.3`, `nal-server v0.2.3`, `nal-agent v0.2.2`, `nal-broker v0.2.2`
- 방식: 최초 감사 보고서, 이전 패치 검증 결과, `nal-server v0.2.2..v0.2.3` diff 및 현재 checkout의 producer/consumer·저장소·오류 복구 경로를 교차 정적 검증했다.
- 제약: 코드 읽기 전용 조건에 따라 빌드·실행·랩 시험은 수행하지 않았다. 아래 판정은 정적 코드와 포함된 시험 코드에 대한 검증 결과이다.

## 최종 판정

| 항목 | 상태 | 결론 |
|---|---|---|
| `NAL-SEC-001` | **RESOLVED** | 미지 phase, 미배정 객체, 과대·과속 영수증 및 호스트별 보존량이 제한된다. |
| `NAL-SEC-002` | **RESOLVED** | 실패 전이를 포함한 sequence/ACK/outbox 경로와 event별 영구 감사가 정합하다. |
| `NAL-SEC-003` | **RESOLVED** | offline-root 서명, epoch/digest 고정, 만료 및 usage-key 폐기가 전 경로에서 집행된다. |
| `NAL-SEC-004` | **RESOLVED** | 만료된 온라인 bundle과 분리된 armed Audit-only 복구 검증이 구현됐다. |
| `NAL-SEC-005` | **RESOLVED** | 64 KiB incremental 검증·복사, 익명 파일 snapshot, bounded channel 및 동시성 제한이 적용됐다. |
| `NAL-REG-001` | **RESOLVED** | 실제 `GrantConsumed → GrantFailed` 생산 순서를 server가 수용한다. |
| `NAL-REG-002` | **RESOLVED** | 새 sequence마다 전체 event가 감사되며 replay는 중복 감사되지 않는다. |
| 신규 회귀 | **NONE** | 새 Critical/High/Medium 취약점은 확인되지 않았다. |

잔여 심각도는 Critical 0, High 0, Medium 0이다. 아래 P2 운영 참고는 공개를 막는 보안 finding이 아니다.

## 항목별 근거

### `NAL-SEC-001` — RESOLVED

- 공통 allowlist는 정책 적용, 복구, ACL 및 Grant phase만 허용한다 (`nal-common/crates/common-policy/src/lib.rs:32`, `nal-common/crates/common-policy/src/lib.rs:36`).
- heartbeat는 요청당 총 64개, 개별 오류 1 KiB, `observed` 16 KiB 및 정수 범위를 선검사하고 host별 분당 60요청·256영수증을 과금한다 (`nal-server/crates/policy-server/src/gateway.rs:102`, `nal-server/crates/policy-server/src/gateway.rs:109`, `nal-server/crates/policy-server/src/gateway.rs:582`).
- 모든 일반 phase는 mTLS host에 배정된 `publish_job`을 먼저 조회한다. recovery는 V+1에서 V를 checked 역산하여 해당 manifest와 bundle digest를 확인한다 (`nal-server/crates/policy-server/src/gateway.rs:169`, `nal-server/crates/policy-server/src/gateway.rs:178`).
- Grant는 동일 host의 서명 envelope 및 `policy_digest`, ACL은 동일 host의 rule/revision과 bundle 포함 여부, 정책 phase는 배정 bundle 원문 digest에 결속된다 (`nal-server/crates/policy-server/src/gateway.rs:191`, `nal-server/crates/policy-server/src/gateway.rs:210`, `nal-server/crates/policy-server/src/gateway.rs:234`, `nal-server/crates/policy-server/src/gateway.rs:297`).
- `apply_receipt`는 host별 최신 1,024행만 남기며 rate 및 Grant receipt 표도 host key를 갖는다 (`nal-server/crates/policy-server/src/gateway.rs:346`, `nal-server/crates/policy-server/migrations/003_security.sql:2`).

### `NAL-SEC-002`, `NAL-REG-001`, `NAL-REG-002` — RESOLVED

종단 간 연결:

- broker는 설치/outbox 및 소진 차감/`GrantConsumed` sequence를 각각 같은 transaction에 commit한다. ACK 이하만 삭제하고 `AUTOINCREMENT` sequence를 재사용하지 않는다 (`nal-broker/crates/win-broker/src/m2/receipts.rs:26`, `nal-broker/crates/win-broker/src/m2/receipts.rs:46`, `nal-broker/crates/win-broker/src/m2.rs:40`, `nal-broker/crates/win-broker/src/m2/receipts.rs:119`).
- Internal.v2 operation 11/12와 Heartbeat request field 8/response field 5는 공통 proto와 win-ipc codec에서 일치한다 (`nal-common/proto/internal_v2.proto:15`, `nal-common/proto/internal_v2.proto:25`, `nal-common/proto/agent_gateway.proto:13`, `nal-common/proto/agent_gateway.proto:18`, `nal-winbase/crates/win-ipc/src/internal_v2.rs:14`).
- agent는 영속 cursor 다음의 연속 batch만 relay하고 server ACK가 relay 범위 이하인지 확인한 뒤 cursor를 단조 갱신한다. 다음 drain에서 그 cursor가 broker의 `ack_through_seq`가 된다 (`nal-agent/crates/win-agent/src/grant_receipts.rs:7`, `nal-agent/crates/win-agent/src/grant_receipts.rs:14`, `nal-agent/crates/win-agent/src/grant_receipts.rs:31`, `nal-agent/crates/win-agent/src/sync_v2.rs:326`, `nal-agent/crates/win-agent/src/sync_v2.rs:374`).

`v0.2.3` 수정 검증:

- 허용 상태 전이는 설치 후 소진/실패, 소진 후 실패이며, 다회용으로 서명된 Grant만 실패 후 다음 소진으로 복귀할 수 있다. 임의 phase와 단일 사용 Grant의 재소진은 fail-closed한다 (`nal-server/crates/policy-server/src/gateway.rs:600`, `nal-server/crates/policy-server/src/gateway.rs:620`). 따라서 broker의 실제 `Installed → Consumed → Failed` 순서가 더 이상 outbox를 정체시키지 않는다.
- 각 새 event는 Grant/request/host/envelope digest를 다시 결속하고, phase별 event 수를 서명된 `max_uses` 이하로 제한한 뒤 상태 변경 여부와 무관하게 전체 event(PID·발생 시각 포함)를 감사 체인에 기록한다 (`nal-server/crates/policy-server/src/gateway.rs:688`, `nal-server/crates/policy-server/src/gateway.rs:724`, `nal-server/crates/policy-server/src/gateway.rs:730`, `nal-server/crates/policy-server/src/gateway.rs:741`). server가 발행하는 Grant는 단일 사용으로 고정된다 (`nal-server/crates/policy-server/src/console.rs:835`).
- 최근 4,096개 replay는 `(host, seq, event bytes)` 완전 일치를 요구한다. compact 이후에는 감사 체인의 동일 sequence 전체 event를 비교하며, `v0.2.2`에서 전체 event가 없던 역사적 ACK만 host/grant/phase no-op 호환 경로를 사용한다. 어느 경로도 job 변경이나 새 감사를 재실행하지 않는다 (`nal-server/crates/policy-server/src/gateway.rs:673`, `nal-server/crates/policy-server/src/gateway.rs:699`).
- 상태 변경, 감사 삽입, receipt 저장, ACK 갱신은 하나의 `IMMEDIATE` heartbeat transaction에서 수행되고 commit 후 ACK가 반환된다 (`nal-server/crates/policy-server/src/gateway.rs:133`, `nal-server/crates/policy-server/src/gateway.rs:347`, `nal-server/crates/policy-server/src/gateway.rs:352`).
- 포함된 protocol 시험은 단일 사용 실패 batch의 동시 replay, 이미 ACK된 설치 뒤 실패, 다회 소진/실패, phase·use 상한, 감사 원문의 PID·시각, compact 이후 동일/충돌 replay를 다룬다 (`nal-server/crates/policy-server/tests/protocol.rs:664`, `nal-server/crates/policy-server/tests/protocol.rs:743`, `nal-server/crates/policy-server/tests/protocol.rs:793`, `nal-server/crates/policy-server/tests/protocol.rs:822`).

### `NAL-SEC-003` — RESOLVED

- `RevocationSet`은 `PayloadType::RevocationSet` domain separation으로 offline root가 raw protobuf bytes에 직접 서명한다. epoch 0, 잘못된 ID, 미서명/usage-key 서명, 만료, 낮은 epoch 및 동일 epoch의 다른 digest가 거부된다 (`nal-common/crates/common-crypto/src/revocations.rs:5`, `nal-common/crates/common-crypto/src/revocations.rs:24`, `nal-common/crates/common-crypto/src/revocations.rs:68`, `nal-common/crates/common-crypto/src/revocations.rs:87`).
- server는 기존 epoch/digest floor와 root 서명을 transaction 안에서 확인하고 heartbeat 및 `GetBundleV2`로 동일 signed bytes를 배포한다 (`nal-server/crates/policy-server/src/revocations.rs:5`, `nal-server/crates/policy-server/src/revocations.rs:30`, `nal-server/crates/policy-server/src/gateway.rs:136`, `nal-server/crates/policy-server/src/gateway.rs:541`).
- agent는 signed set과 floor/key IDs를 보호 DB에 영속화하고 broker Hello로 전달한다. 독립 복구도 같은 key ID 집합을 사용한다 (`nal-agent/crates/win-agent/src/security_state.rs:8`, `nal-agent/crates/win-agent/src/security_state.rs:42`, `nal-agent/crates/win-agent/src/sync_v2.rs:127`, `nal-agent/crates/win-agent/src/recover.rs:104`).
- broker는 persisted set과 구성 폐기 ID를 합집합으로 로드하고, 정책/Grant를 설치 시와 실행 직전에 현재 집합으로 재검증한다 (`nal-broker/crates/win-broker/src/m2/revocations.rs:6`, `nal-broker/crates/win-broker/src/m2/revocations.rs:10`, `nal-broker/crates/win-broker/src/windows/service/m2_service.rs:94`, `nal-broker/crates/win-broker/src/windows/service/m2_service.rs:923`).

### `NAL-SEC-004` — RESOLVED

- break-glass 검증은 온라인 bundle 만료만 예외로 두고 서명 인증서, issued 하한, 고정 version/digest/domain, live manifest 및 현재 폐기 목록은 계속 검사한다 (`nal-common/crates/common-crypto/src/m2.rs:90`, `nal-common/crates/common-crypto/src/m2.rs:123`, `nal-common/crates/common-crypto/src/m2.rs:432`, `nal-common/crates/common-crypto/src/m2.rs:442`).
- manifest는 host, V/V+1, bundle digest, 허용 SID, one-use nonce, 모든 WDAC XML/CIP digest·GUID·version과 다섯 AppLocker Audit-only collection을 결속한다 (`nal-common/crates/common-crypto/src/m2.rs:242`, `nal-common/crates/common-crypto/src/m2.rs:263`, `nal-common/crates/common-crypto/src/m2.rs:351`, `nal-common/crates/common-crypto/src/m2.rs:450`).
- server는 온라인 bundle보다 길고 최대 30일이며 usage 인증서 만료 전인 manifest와 무작위 nonce를 발행하고, 모든 host/profile에 공통 verifier를 실행한다 (`nal-server/crates/policy-server/src/artifacts.rs:48`, `nal-server/crates/policy-server/src/artifacts.rs:55`, `nal-server/crates/policy-server/src/artifacts.rs:64`, `nal-server/crates/policy-server/src/artifacts.rs:111`).
- recover는 보호 디렉터리·agent lock·서비스 정지·wall-clock floor·폐기 목록·호출자 SID를 확인하고 nonce claim과 `Applying` journal을 원자화한다 (`nal-agent/crates/win-agent/src/recover.rs:39`, `nal-agent/crates/win-agent/src/recover.rs:73`, `nal-agent/crates/win-agent/src/recover.rs:104`, `nal-agent/crates/win-agent/src/recover.rs:138`, `nal-agent/crates/win-agent/src/recover.rs:179`).

### `NAL-SEC-005` — RESOLVED

- 기존 전역 8개, actor SID별 2개 permit은 검증 시작부터 response body 완료/drop까지 유지된다. 한도 초과는 대기열을 만들지 않고 HTTP 429로 거부된다 (`nal-server/crates/policy-server/src/console.rs:985`, `nal-server/crates/policy-server/src/console.rs:997`, `nal-server/crates/policy-server/src/console.rs:1092`, `nal-server/crates/policy-server/src/console.rs:1126`).
- ring 권한과 1..32 MiB 크기를 snapshot transaction에서 확인하고 SQLite incremental BLOB을 64 KiB buffer로 읽는다. 읽은 동일 block을 SHA-256에 넣고 익명 임시 파일에 기록하며 전체 digest가 요청 hash와 일치하기 전에는 HTTP body를 만들지 않는다 (`nal-server/crates/policy-server/src/console.rs:1028`, `nal-server/crates/policy-server/src/console.rs:1030`, `nal-server/crates/policy-server/src/console.rs:1037`, `nal-server/crates/policy-server/src/console.rs:1055`).
- 검증된 파일을 rewind한 뒤 용량 2의 channel로 64 KiB씩 전송하므로 요청별 heap은 BLOB 크기가 아니라 소수의 고정 chunk로 제한된다 (`nal-server/crates/policy-server/src/console.rs:1064`, `nal-server/crates/policy-server/src/console.rs:1079`, `nal-server/crates/policy-server/src/console.rs:1093`, `nal-server/crates/policy-server/src/console.rs:1103`).
- DB snapshot은 temp file 복사가 끝나면 해제된다. 이후 DB BLOB이 교체돼도 이미 검증된 익명 파일만 전송하므로 검증/전송 TOCTOU가 없다. 32 MiB 마지막 byte 변경과 snapshot 전송을 포함한 시험이 있다 (`nal-server/crates/policy-server/src/console.rs:1048`, `nal-server/crates/policy-server/src/console.rs:1292`).
- `tempfile`은 production dependency로 고정되어 있고 anonymous handle은 정상 완료, client/body drop, cancellation, 검증/읽기 오류 및 worker 종료 때 닫혀 자동 정리된다 (`nal-server/crates/policy-server/Cargo.toml:29`, `nal-server/Cargo.lock:1860`, `nal-server/crates/policy-server/src/console.rs:1050`, `nal-server/crates/policy-server/src/console.rs:1068`, `nal-server/crates/policy-server/src/console.rs:1100`, `nal-server/crates/policy-server/src/console.rs:1110`). 경로가 노출되지 않고 잠긴 dependency의 Unix 기본 file mode는 owner-only이다.

## 신규 회귀 점검

- **상태 전이 우회:** `Failed → Consumed`는 서명된 `max_uses > 1`에만 허용되고, phase별 감사 수는 그 상한을 넘을 수 없다. 단일 사용 Grant, 중복 설치, 누락 sequence 및 잘못된 digest는 거부된다 (`nal-server/crates/policy-server/src/gateway.rs:620`, `nal-server/crates/policy-server/src/gateway.rs:683`, `nal-server/crates/policy-server/src/gateway.rs:724`).
- **감사 replay:** 새 sequence는 상태가 같아도 감사되고, 최근/compact replay는 원문 동일성을 확인한 뒤 no-op한다. 동일 sequence의 PID·시각·phase 변경은 거부된다 (`nal-server/crates/policy-server/src/gateway.rs:673`, `nal-server/crates/policy-server/src/gateway.rs:699`, `nal-server/crates/policy-server/src/gateway.rs:741`).
- **메모리/lock:** 64 KiB incremental buffer와 capacity-2 channel로 32 MiB `Vec` 적재가 제거됐다. DB read mutex와 snapshot은 검증·temp 복사 동안만 유지되고 느린 client 전송 동안에는 유지되지 않는다 (`nal-server/crates/policy-server/src/console.rs:1037`, `nal-server/crates/policy-server/src/console.rs:1048`, `nal-server/crates/policy-server/src/console.rs:1095`).
- **temp file cleanup/권한:** anonymous file은 path가 없어 다른 process가 이름으로 재개방할 수 없고 handle drop으로 정리된다. cancel은 각 64 KiB DB chunk 사이에서 감지되며 body drop은 bounded channel을 닫아 blocking worker를 해제한다 (`nal-server/crates/policy-server/src/console.rs:1067`, `nal-server/crates/policy-server/src/console.rs:1097`, `nal-server/crates/policy-server/src/console.rs:1110`).
- **panic/overflow/SQLi:** `v0.2.3` production diff에 새 `panic!`/`unwrap()`은 없다. artifact offset은 query로 32 MiB 이하가 보장되고 Grant count 변환은 `u32 → u64` 무손실이다. 새 SQL은 고정문과 bind parameter를 사용한다.
- **TOCTOU/fail-open:** digest 불일치, temp write 실패, worker panic, channel 오류는 성공 body나 ACK로 전환되지 않는다. 검증 전 DB snapshot과 검증 후 anonymous file의 경계가 명확하며 오류는 fail-closed한다 (`nal-server/crates/policy-server/src/console.rs:1072`, `nal-server/crates/policy-server/src/console.rs:1076`, `nal-server/crates/policy-server/src/console.rs:1119`, `nal-server/crates/policy-server/src/gateway.rs:736`).

신규 Critical/High/Medium 취약점은 확인되지 않았다.

## 잔여 P2/운영 참고

- 파일 기반 DB에서는 download 하나당 최대 32 MiB의 익명 임시 공간을 DB와 같은 filesystem에서 사용한다. 전역 동시성 8개로 동시 점유는 최대 약 256 MiB, SID 하나는 약 64 MiB로 제한되고 누적 파일은 남지 않지만, DB filesystem에는 이 여유 공간을 별도로 확보하고 ENOSPC 경보를 두어야 한다 (`nal-server/README.md:215`).
- 단일 component 상대 DB 경로는 parent가 빈 경로로 해석될 수 있으므로 운영 배포에서는 문서화된 절대 DB 경로를 유지해야 한다 (`nal-server/crates/policy-server/src/console.rs:1050`). 이는 권한 우회가 아닌 배포 가용성 참고이다.
- broker의 `grant_last_launch`는 여전히 `grant_id` 단일 key이므로 동일 다회용 Grant의 로컬 동시 실행은 P2 신뢰성 시험 대상으로 남는다 (`nal-broker/crates/win-broker/src/m2/receipts.rs:9`, `nal-broker/crates/win-broker/src/m2.rs:54`). server가 발행하는 표준 Grant는 `max_uses=1`이다.
- 현재 server의 `TIME_TOKEN` usage key 자체를 폐기하면 heartbeat가 set을 반환하기 전에 token 자체 검증이 fail-closed한다. 해당 key 폐기는 새 usage key 배포와 묶는 runbook이 필요하다 (`nal-server/crates/policy-server/src/gateway.rs:136`, `nal-server/crates/policy-server/src/gateway.rs:147`).
- 공개 후 첫 릴리스 게이트에는 실제 Windows에서 Grant 실행 실패/응답 유실/재시작 E2E와 8×32 MiB slow-client·cancel·ENOSPC 부하 시험을 포함하는 것이 좋다. 정적 검증은 OS/파일시스템별 crash durability를 대체하지 않는다.
