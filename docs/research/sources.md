# 부록 B. 출처 목록과 조사 한계

- 상위 문서: [adlockdown-research.md](../adlockdown-research.md)
- 접근일: 모두 2026-12-04 (원문 페이지를 직접 받아 확인한 항목은 "직접 확인"으로 표시)
- 신뢰도: **A** 1차 공식 문서 / **B** 벤더 자체 주장(마케팅) / **C** 언론 보도(보도자료 기반) / **D** 커뮤니티·제3자

## 1. adLockDown·아이큐패드 관련

| ID | 출처 | 내용 | 신뢰도 | 확인 방식 |
|---|---|---|---|---|
| S1 | 아이큐패드 adLockDown 제품 페이지 https://www.iqpad.com/Product/adLockdown.html 와 포함 이미지 `https://www.iqpad.com/img/adLockdown_01_1.png`, `_02_1.png`, `_03_N1.png`, `_03_N2.png`, `_04_N1.png` | 배경, 특장점, 비교표, 4단계 도입 절차, 주요 기능, "Security Descriptor Patching", "Kernel Level 非 Run-As", 오프라인/반출, 확장자 정책 등 | B | 직접 확인 (HTML 본문 + 이미지 판독) |
| S2 | 아이큐패드 홈, Privilege Management, About https://www.iqpad.com/index.html , https://www.iqpad.com/PrivilegeManagement.html , https://www.iqpad.com/About.html | 회사 개요(2000-03 설립), 제품군, adLockDown V2 설명 | B | 직접 확인 |
| S3 | 보안뉴스, "아이큐패드, Active Directory 시장 확산을 위한 전략적 사업제휴 발표", 2014-01-23 https://www.boannews.com/media/view.asp?idx=39494 | adLockDown을 "Power User/User 제한 시 ActiveX, 응용프로그램 실행 오류 해결, 특정 앱/URL 실시간 관리자 권한상승"으로 소개 | C | 직접 확인 |
| S4 | 뉴스탭, "아이큐패드, 윈도우 보안 위험 96% 감소시키는 신개념 PC 보안 솔루션 'G2' GS인증 획득", 2015-04-21 https://www.newstap.co.kr/news/articleView.html?idxno=21462 | G2 = 중앙계정 기반 PC 관리, 사용자 권한통제, 인터넷 접근통제 패키지. TTA GS인증. 92/96/100/91% 수치 | C | 직접 확인 |
| S5 | K-Global TechHub, (주)아이큐패드 기업 페이지 https://techhub.researchall.net/company/LvX2JXDq4G | 설립일, 대표, 규모, "프로세스 권한 제어 기술", ubCUBE "커널 기반 가상 디스크 기술" | D | 직접 확인 |
| S6 | 아이큐패드 DirectoryWorks, adDeployCenter+ 페이지 https://www.iqpad.com/Product/DirectoryWorks.html , https://www.iqpad.com/Product/adDC.html | AD 계정 동기화, 도메인 이행 제품(제품군 맥락) | B | 직접 확인 |

## 2. 경쟁·플랫폼 동향

| ID | 출처 | 내용 | 신뢰도 | 확인 방식 |
|---|---|---|---|---|
| S7 | Microsoft Windows IT Pro Blog, "What's next: Windows endpoint security platform and driver quality", 2026-11-16 https://techcommunity.microsoft.com/blog/windows-itpro-blog/whats-next-windows-endpoint-security-platform-and-driver-quality/4572663 | WESP Windows 11 GA, 사용자 모드 API로 파일, 프로세스, 레지스트리, Object Manager 감시와 차단, 파트너 채택 일정, Driver Quality Initiative | A | 직접 확인 |
| S8 | Microsoft Learn, Administrator protection https://learn.microsoft.com/en-us/windows/security/application-security/application-control/administrator-protection/ 과 Windows IT Pro Blog 공지 https://techcommunity.microsoft.com/blog/windows-itpro-blog/administrator-protection-on-windows-11/4303482 | 2026-09 GA(기본 꺼짐), 보안 기준 사용 시 2026-10 기본 활성화, Windows 11 대상, Server 미지원 | A | 직접 확인 |
| S9 | BeyondTrust 커뮤니티, "EPM - Windows - How the agent handles elevation", 2024-12 https://beekeepers.beyondtrust.com/windows-macos-7/epm-windows-how-the-agent-handles-elevation-os-logging-av-interaction-6022 | SYSTEM 서비스가 토큰을 만들어 할당, 이벤트 4696 | D (벤더 직원 답변) | 직접 확인 |
| S10 | BeyondTrust 문서, Workstyles https://docs.beyondtrust.com/epm-wm/docs/workstyles | 정책(Workstyle) 구조, 토큰 템플릿 개념 | A(벤더 문서) | 검색 요약 경유, 본문 미정독 |
| S11 | microsoft/windows-drivers-rs https://github.com/microsoft/windows-drivers-rs | "early stages, not yet recommended for production", WDM/KMDF/UMDF 지원 설계, crates.io는 KMDF 1.33만 | A | 직접 확인 |
| S12 | Microsoft Learn, Intune Endpoint Privilege Management 개요 https://learn.microsoft.com/en-us/intune/intune-service/protect/epm-overview | 대부분의 상승에 가상 계정 사용, "Elevate as current user" 예외 | A | 직접 확인 |

## 3. Windows 플랫폼 레퍼런스 (Microsoft Learn 등, 링크 유효성 확인함)

| ID | 문서 |
|---|---|
| M1 | PsSetCreateProcessNotifyRoutineEx https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/nf-ntddk-pssetcreateprocessnotifyroutineex (`FORCE_INTEGRITY` 요건 본문 확인) |
| M2 | PS_CREATE_NOTIFY_INFO https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/ns-ntddk-_ps_create_notify_info |
| M3 | ObRegisterCallbacks https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-obregistercallbacks |
| M4 | CmRegisterCallbackEx https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-cmregistercallbackex |
| M5 | PsSetLoadImageNotifyRoutine https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/nf-ntddk-pssetloadimagenotifyroutine |
| M6 | Filter Manager concepts https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/filter-manager-concepts |
| M7 | Kernel-mode code signing policy https://learn.microsoft.com/en-us/windows-hardware/drivers/install/kernel-mode-code-signing-policy--windows-vista-and-later- |
| M8 | Attestation signing https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-attestation |
| M9 | App Control for Business https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol |
| M10 | AppLocker overview https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/applocker-overview |
| M11 | Requirements to use AppLocker https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/requirements-to-use-applocker (GPO 정책은 Enterprise/Server만, MDM은 전 에디션: 본문 확인) |
| M12 | App Control feature availability https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/feature-availability |
| M13 | Applications that can bypass App Control (권장 차단 규칙) https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/applications-that-can-bypass-appcontrol |
| M14 | Microsoft recommended driver block rules https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules |
| M15 | Protecting anti-malware services (PPL) https://learn.microsoft.com/en-us/windows/win32/services/protecting-anti-malware-services- |
| M16 | Event 4696 (primary token assigned) https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4696 |
| M17 | microsoft/windows-rs https://github.com/microsoft/windows-rs |
| M18 | windows-service-rs https://github.com/mullvad/windows-service-rs |
| M-UAC | How UAC works https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/how-it-works |
| M-LAPS | Windows LAPS overview https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview |

> [!NOTE]
> M2~M10, M12~M18, M-UAC, M-LAPS는 링크가 살아 있는지(HTTP 200)만 확인했다. 인용한 내용은 널리 알려진 플랫폼 동작이며, 이번 조사에서 본문을 다시 읽지는 않았다.

## 4. 조사 한계와 확인하지 못한 항목

- **특허**: Google Patents 조회는 자동화 차단 페이지(anti-bot)가 떠서 진행하지 않았다(우회하지 않음). KIPRIS 조회도 하지 않았다. 아이큐패드의 권한 제어 관련 특허 존재 여부는 **미확인**이다.
- **기술 문서**: 매뉴얼, 백서, 설치 패키지, 드라이버와 서비스 이름, 지원 OS 목록, 서버 스택은 공개 자료에서 찾지 못했다.
- **검색 요약 신뢰성**: 웹 검색 요약에는 출처가 뒷받침하지 않는 일반론(예: "adLockDown.exe 삭제 방법", 다른 제품의 드라이버 파일명)이 섞여 있었다. 원문으로 확인한 내용만 사실로 채택했다.
- **비교표 열 배치**: S1 비교표(아이큐패드, 타사, 비고)는 HTML 텍스트만으로 재구성했으므로 셀 배치에 해석 오차가 있을 수 있다.
- **블랙박스 검증 미실시**: 실제 설치 환경에서 관찰(토큰, LUID, IL, 이벤트)하지 않았다. 본문 4장은 전부 추론이다.
