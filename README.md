# 김두현

백석대학교 정보보호학 전공 · **2027년 2월 졸업 예정** · [dscd3152@gmail.com](mailto:dscd3152@gmail.com)

보안관제와 시스템·서버·네트워크 운영 직무를 준비하고 있습니다. Windows에서 응용 프로그램의 사용 흔적을 조사했고, 사내 업무 서비스의 접근 권한과 Android 앱의 중복 요청 처리 로직을 구현했습니다.

[Notion 포트폴리오](https://boggy-step-812.notion.site/445d9a7c095e816aa34dd7cbef95a5aa)

## 주요 실습과 프로젝트

### [Windows 응용 프로그램 사용 흔적 분석](https://github.com/dscd3152/Windows-Forensics) · 디지털 포렌식

**개인 실습 · Windows 11**<br>
Excel, Chrome, 카카오톡, 한글의 실행 기록을 조사했습니다. Chrome의 방문·다운로드 기록과 한글의 최근 문서 목록을 확인하고, 실행 시각만으로는 어떤 파일을 열거나 편집했는지 판단하기 어려운 이유를 사례별로 정리했습니다.

Process Monitor · WinPrefetchView · DB Browser for SQLite · ChromeCacheView · HxD

[Notion 프로젝트 개요](https://boggy-step-812.notion.site/01-Windows-445d9a7c095e811ab6e8f13846b44332) · [조사 보고서](https://boggy-step-812.notion.site/445d9a7c095e8165a3d6fefea3cd2d26)


### [Hacking Festival](https://github.com/dscd3152/Hacking-Festival) · 협력사 계정 복구와 견적서 노출 분석

**제9회 Hacking Festival · 개인 창작 시나리오**<br>
가상 감사기록에서 계정 복구 승인과 새 세션을 연결해 비공개 견적서 3건의 다운로드를 확인했습니다. 제3자 전달 여부는 추가 조사 항목으로 남겼습니다. 담당자의 위임 여부를 독립적으로 확인하는 절차와 배포 전 검증 기준 4가지를 제안했습니다.

[Notion 프로젝트 개요](https://boggy-step-812.notion.site/02-Hacking-Festival-445d9a7c095e817e9ff2cc0678d60a41) · [대응 설계서](https://boggy-step-812.notion.site/445d9a7c095e811bb67eedc5dfcece95)


### [LeanDash](https://github.com/dscd3152/LeanDash-Portfolio) · 사내 업무 관리 서비스

**6인 팀 · 백엔드 개발**<br>
담당 부서의 관리자만 문의에 답변할 수 있도록 사용자 역할과 부서 정보를 함께 확인했습니다. 문의 작성자에게만 첨부파일 등록을 허용하고, 직원이 남아 있는 부서는 삭제할 수 없도록 구현했습니다.

Java 21 · Spring Boot · Spring Data JPA · MySQL

[문의 권한 검사](https://github.com/kdtLEANDASH/2026leandash/blob/76fd23b1b83b6c7bf377d33e1bf983dc2788bbec/backend/src/main/java/com/onlyman/leandash/service/InquiryService.java#L165-L194) · [부서 삭제 조건](https://github.com/kdtLEANDASH/2026leandash/blob/76fd23b1b83b6c7bf377d33e1bf983dc2788bbec/backend/src/main/java/com/onlyman/leandash/service/DepartmentService.java#L55-L64) · [팀 저장소](https://github.com/kdtLEANDASH/2026leandash)

[Notion 프로젝트 개요](https://boggy-step-812.notion.site/03-LeanDash-445d9a7c095e810b8d8ec1944ba8264c) · [문의·부서 관리 요구사항](https://boggy-step-812.notion.site/445d9a7c095e81239108ff8de7e95c56)


### [GreenChallenger](https://github.com/dscd3152/GreenChallenger) · 친환경 미션 인증 앱

**3인 캡스톤 · Android 앱 및 서버 기능 개발**<br>
미션 사진을 다시 제출하면 이전 검증 결과가 최신 기록을 덮어쓰지 않도록 제출 ID를 대조했습니다. 포인트를 지급하기 전에는 Firestore 트랜잭션에서 기존 지급 여부를 확인했습니다.

Java · Android · Firebase Authentication · Firestore · Cloud Functions · Node.js

[검증과 보상 처리](https://github.com/dscd3152/GreenChallenger/blob/dbde09bbef69326dfb8499fa4ea2a79b2a54ca5c/functions/index.js#L51-L184) · [사진 접근 규칙](https://github.com/dscd3152/GreenChallenger/blob/dbde09bbef69326dfb8499fa4ea2a79b2a54ca5c/storage.rules)

[Notion 프로젝트 개요](https://boggy-step-812.notion.site/04-GreenChallenger-445d9a7c095e815c8f0deaa170f5f75c) · [사진 판정·보상 요구사항](https://boggy-step-812.notion.site/445d9a7c095e81029a20f1aba0283f40)
