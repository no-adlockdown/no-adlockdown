# NAL 사용 안내서

이 판본은 **제한된 시험 운영**을 위한 안내서입니다. 사내 지원 담당자에게 부여받은 역할과 담당 단말 범위에서만 사용하세요.

## 역할별 시작점

- [사용자 — Windows 11 신청, 트레이, 취소와 승인 후 실행](windows11.md)
- [사용자 — 파일 신청, 지원번호와 전송 대기](request.md)
- [사용자 — 반려 사유 확인, 승인 후 실행과 취소](run.md)
- [관리자와 감사 담당자 — 로그인, 운영 현황, 지원번호와 로그 검색](console.md)
- [관리자 — 정책 배포, 결재와 실행 영수증 대조](admin.md)
- [운영자 — 설치, 등록, 업데이트, 백업과 복원, 롤백](operator.md)

## 판본과 검증 범위

같은 버전 번호를 가진 이전 설치본과 구별하려면 아래 커밋을 대조하세요. 대표 저장소는 문서 작업을 시작한 시점입니다.

| 구성 요소 | 기준 커밋 |
|---|---|
| no-adlockdown | [f2d252d062539eba381882817083b6bfdbdd6306](https://github.com/no-adlockdown/no-adlockdown/commit/f2d252d062539eba381882817083b6bfdbdd6306) |
| nal-server | [84cef7e37f2c33478dff190c722dd4589e253510](https://github.com/no-adlockdown/nal-server/commit/84cef7e37f2c33478dff190c722dd4589e253510) |
| nal-agent | [4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c](https://github.com/no-adlockdown/nal-agent/commit/4676f6c451637e5c9f1651ce3d3f0b8437e8bc9c) |
| nal-broker | [df207ad4e54c423b78cba7d964c8e03ea2566a75](https://github.com/no-adlockdown/nal-broker/commit/df207ad4e54c423b78cba7d964c8e03ea2566a75) |
| nal-common | [d331370bc1150f72148b5812108aeb200f070523](https://github.com/no-adlockdown/nal-common/commit/d331370bc1150f72148b5812108aeb200f070523) |
| nal-winbase | [d9331dd83c5b0d9da45a1824ab92c6b41cf0d187](https://github.com/no-adlockdown/nal-winbase/commit/d9331dd83c5b0d9da45a1824ab92c6b41cf0d187) |

2026년 12월 15일 UTC에 위 소스와 각 Cargo.lock으로 v0.3.0 릴리스 구성을 새로 빌드했습니다. Linux 서버와 Windows x64 프로그램을 구분해 확인했습니다. 빌드 성공만으로 설치·서명·단말 실행까지 검증되지는 않습니다.

[첫 점검](console.md)의 웹 화면은 Ubuntu 24.04.5에서 실행한 정책 서버에 Chromium 160.0.8195.19로 접속해 찍었습니다. 브라우저 창은 1280 × 850이며 계정 영역을 제외하고 본문을 담았습니다. 이 환경은 별도 신뢰 저장소와 일회용 시험 인증서, 빈 데이터베이스를 사용합니다.

장기 가용성, 독립 장애 영역 간 전환, 동일 PC 복수 사용자, 실제 고대비·배율·보조기기 사용과 별도 참여자 평가는 추가 검증이 필요합니다. [운영 검증 기준](../architecture/operations-validation.md)을 함께 확인하세요.

[첫 등록 확인](operator.md#첫-등록-확인)에는 외부 연결이 없는 별도 가상망에서 Ubuntu 24.04.5 정책 서버, Chromium 160.0.8195.19와 Windows 10 Enterprise 평가판 x64(19045.2006)를 사용했습니다. 위 커밋에서 빌드한 Windows 실행 파일 5개를 새 시험 인증서로 서명하고 설치 시 서명과 파일 해시를 대조했습니다. 시험 서명은 배포용 서명과 구별하세요.
Windows 10 사용자 화면은 위 시험 단말의 비관리자 원격 데스크톱 세션(1440 × 1000)에서 캡처했습니다. 외부와 분리된 평가판에 라이선스 만료 표시가 있어 이 환경은 장기 가용성 평가에서 제외했습니다.

[배포와 결재](admin.md)는 위 격리망에서 새로 구성한 Windows Server 2019 평가판의 Active Directory와 LDAPS로 연결해 검증했습니다. 작성자와 발행자에 별도 시험 관리자 계정을 사용했습니다. Chromium 창은 1366 × 930, 콘솔의 표시 시각은 한국 표준시입니다. [사용자 동의](run.md#승인된-항목-실행)와 영수증은 Windows 10의 동일 신청으로 확인했습니다. 시험은 감사 모드였으며 정책 강제 적용과 프로그램 종료 결과는 검증 범위에서 제외했습니다.

[Windows 11 신청 메뉴](windows11.md)는 같은 격리망의 Windows 11 Enterprise 평가판 x64(26300.9457), 영어 Windows, 비관리자 원격 데스크톱 세션(1440 × 1000)에서 확인했습니다. Windows 10과 같은 시험 서명본 5개의 서명과 해시, 등록, 서비스 실행과 감사 정책 적용을 확인했습니다. 이 평가판도 만료 표시가 있었고 원격 연결이 두 차례 끊겨 가용성 평가에서 제외했습니다.

[Windows 11 후속 시험](windows11.md#신청과-트레이-확인)은 같은 단말의 격리망 통신을 복구한 뒤 별도 비관리자 원격 세션에서 진행했습니다. 신청부터 명시적 취소, 새 동의 창에서 승인, 시작 확인과 서버 영수증까지 한 지원번호로 대조했습니다. 시험 중 가상 단말의 응답 지연으로 재기동과 가상 하드웨어 조정이 필요했습니다. 장기 운영 적합성이나 원격 연결 문제의 해결 여부는 추가 검증이 필요합니다.
