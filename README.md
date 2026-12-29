# 김두현

백석대학교 정보보호학 전공 · **2027년 2월 졸업 예정** · [이메일](mailto:dscd3152@gmail.com) · [보안 분석 포트폴리오](https://boggy-step-812.notion.site/445d9a7c095e816aa34dd7cbef95a5aa)

Android 앱과 백엔드를 개발하며 **같은 요청이 두 번 들어오면 어떻게 처리할지**, **누가 어떤 데이터에 접근할 수 있는지**를 다뤘습니다. Windows 실습과 가상 사고 분석에서는 기록을 대조해 사용자의 행동을 어디까지 확인할 수 있는지 조사했습니다.

## 프로젝트 한눈에 보기

| 프로젝트 | 맡은 일 | 주요 결과물 |
| --- | --- | --- |
| [GreenChallenger](https://github.com/dscd3152/GreenChallenger) | Android 앱과 서버 기능 개발 전담 | [사진 판정과 보상 처리](https://github.com/dscd3152/GreenChallenger/blob/main/functions/index.js) · [모의 테스트 7건](https://github.com/dscd3152/GreenChallenger/blob/main/tests/mission-verification.test.cjs) |
| [LeanDash](https://github.com/dscd3152/LeanDash-Portfolio) | 사내 업무 서비스 백엔드 개발 | [문의 API 구현 커밋](https://github.com/kdtLEANDASH/2026leandash/commit/7fc82975dbf2c8722c479a9d48ee3eae37f41b86) · [권한표](https://boggy-step-812.notion.site/03-LeanDash-445d9a7c095e810b8d8ec1944ba8264c) |
| [Windows 포렌식](https://github.com/dscd3152/Windows-Forensics) | 응용 프로그램 4종의 사용 흔적 조사 | [조사 보고서](https://github.com/dscd3152/Windows-Forensics/blob/main/reports/investigation-report.md) · [실행 기록 CSV](https://github.com/dscd3152/Windows-Forensics/blob/main/results/prefetch-timeline.csv) |
| [Hacking Festival](https://github.com/dscd3152/Hacking-Festival) | 가상 사건 설계와 감사기록 분석 | [사고 인계 메모](https://github.com/dscd3152/Hacking-Festival/blob/main/reports/incident-handoff.md) · [가상 감사기록 CSV](https://github.com/dscd3152/Hacking-Festival/blob/main/data/simulated-audit.csv) |

## 앱과 백엔드 개발

### GreenChallenger · 친환경 미션 인증 앱

**3인 캡스톤 · PM 및 앱·서버 개발** · Java, Android, Firebase, Node.js

미션 사진을 다시 제출하면 이전 사진의 판정 결과가 더 늦게 도착할 수 있습니다. 결과를 저장하기 전에 제출 ID를 다시 확인하고, 같은 날 같은 미션에 포인트가 두 번 지급되지 않도록 Firestore 트랜잭션에서 지급 이력을 검사했습니다.

저장소를 정리하면서 재제출과 중복 지급 등을 다룬 서버 테스트 7건을 추가했습니다. Firebase와 외부 API의 응답을 모의한 환경에서 모두 통과했습니다.

[Android 제출 코드](https://github.com/dscd3152/GreenChallenger/blob/main/app/src/main/java/com/example/greenchallenger/MissionDetailActivity.java) · [검증과 보상 처리](https://github.com/dscd3152/GreenChallenger/blob/dbde09bbef69326dfb8499fa4ea2a79b2a54ca5c/functions/index.js#L51-L184) · [사진 접근 규칙](https://github.com/dscd3152/GreenChallenger/blob/dbde09bbef69326dfb8499fa4ea2a79b2a54ca5c/storage.rules) · [Notion 개요](https://boggy-step-812.notion.site/04-GreenChallenger-445d9a7c095e815c8f0deaa170f5f75c) · [요구사항](https://boggy-step-812.notion.site/445d9a7c095e81029a20f1aba0283f40)

### LeanDash · 사내 업무 관리 서비스

**6인 팀 · 백엔드 개발** · Java 21, Spring Boot, Spring Security, Spring Data JPA, MySQL

계정·부서·공지·검색·문의 API를 맡았습니다. 문의 작성자는 파일을 추가할 수 있고, 담당 부서 관리자는 답변할 수 있습니다. 서버에서 요청마다 작성자 ID, 관리자 역할, 대상 부서를 구분해 검사했습니다.

[문의 권한 검사](https://github.com/kdtLEANDASH/2026leandash/blob/76fd23b1b83b6c7bf377d33e1bf983dc2788bbec/backend/src/main/java/com/onlyman/leandash/service/InquiryService.java#L165-L194) · [부서 삭제 조건](https://github.com/kdtLEANDASH/2026leandash/blob/76fd23b1b83b6c7bf377d33e1bf983dc2788bbec/backend/src/main/java/com/onlyman/leandash/service/DepartmentService.java#L55-L64) · [팀 저장소](https://github.com/kdtLEANDASH/2026leandash) · [Notion 개요](https://boggy-step-812.notion.site/03-LeanDash-445d9a7c095e810b8d8ec1944ba8264c) · [요구사항](https://boggy-step-812.notion.site/445d9a7c095e81239108ff8de7e95c56)

## 시스템과 보안 분석

### Windows 포렌식 · 프로그램 실행과 파일 사용 흔적

**개인 실습** · Windows 11, Process Monitor, WinPrefetchView, DB Browser for SQLite

Excel·Chrome·카카오톡·한글의 Prefetch 파일은 최근 실행보다 4~11초 뒤에 수정됐습니다. 카카오톡 수신 이미지의 생성 시각은 최근 실행보다 19분 11초 앞섰습니다. 이전 실행의 종료 시각을 확인할 수 없어 어느 실행 중에 파일을 저장했는지는 판단을 보류했습니다.

[사용 흔적 10건 비교](https://github.com/dscd3152/Windows-Forensics/blob/main/results/artifact-comparison.csv) · [Notion 개요](https://boggy-step-812.notion.site/01-Windows-445d9a7c095e811ab6e8f13846b44332) · [문서 열람 근거](https://boggy-step-812.notion.site/445d9a7c095e8165a3d6fefea3cd2d26)

### Hacking Festival · 계정 복구와 견적서 노출 분석

**개인 창작 시나리오** · 가상 감사기록 작성·분석, 대응 설계 및 발표

가상 감사기록 8건에서 계정과 세션을 연결했습니다. 복구 승인부터 견적서 3건의 다운로드가 끝날 때까지 9분이 걸렸습니다. 제3자 전달 여부는 추가 조사 항목으로 남기고, 담당자의 위임 여부를 별도로 확인하는 절차를 제안했습니다.

[복구 절차 검증 계획](https://github.com/dscd3152/Hacking-Festival/blob/main/docs/response.md) · [Notion 개요](https://boggy-step-812.notion.site/02-Hacking-Festival-445d9a7c095e817e9ff2cc0678d60a41) · [대응 설계서](https://boggy-step-812.notion.site/445d9a7c095e811bb67eedc5dfcece95)
