# 김두현

백석대학교 정보보호학 전공 · **2027년 2월 졸업 예정** · [dscd3152@gmail.com](mailto:dscd3152@gmail.com)

보안관제와 시스템·서버·네트워크 운영 직무를 준비하고 있습니다. 사내 업무 서비스에서 문의 접근 권한을 구현했고, Android 앱에서는 사진 검증 요청이 중복되거나 응답 순서가 바뀌는 상황을 다뤘습니다.

## 주요 프로젝트

### [LeanDash](https://github.com/dscd3152/LeanDash-Portfolio) · 사내 업무 관리 서비스

**6인 팀 · 백엔드 개발**<br>
담당 부서의 관리자만 문의에 답변할 수 있도록 사용자 역할과 부서 정보를 함께 확인했습니다. 문의 작성자에게만 첨부파일 등록을 허용하고, 직원이 남아 있는 부서는 삭제할 수 없도록 구현했습니다.

Java 21 · Spring Boot · Spring Data JPA · MySQL

[문의 권한 검사](https://github.com/kdtLEANDASH/2026leandash/blob/76fd23b1b83b6c7bf377d33e1bf983dc2788bbec/backend/src/main/java/com/onlyman/leandash/service/InquiryService.java#L165-L194) · [부서 삭제 조건](https://github.com/kdtLEANDASH/2026leandash/blob/76fd23b1b83b6c7bf377d33e1bf983dc2788bbec/backend/src/main/java/com/onlyman/leandash/service/DepartmentService.java#L55-L64) · [팀 저장소](https://github.com/kdtLEANDASH/2026leandash)

### [GreenChallenger](https://github.com/dscd3152/GreenChallenger) · 친환경 미션 인증 앱

**3인 캡스톤 · Android 앱 및 서버 기능 개발**<br>
미션 사진을 다시 제출하면 이전 검증 결과가 최신 기록을 덮어쓰지 않도록 제출 ID를 대조했습니다. 포인트를 지급하기 전에는 Firestore 트랜잭션에서 기존 지급 여부를 확인했습니다.

Java · Android · Firebase Authentication · Firestore · Cloud Functions · Node.js

[검증과 보상 처리](https://github.com/dscd3152/GreenChallenger/blob/dbde09bbef69326dfb8499fa4ea2a79b2a54ca5c/functions/index.js#L51-L184) · [사진 접근 규칙](https://github.com/dscd3152/GreenChallenger/blob/dbde09bbef69326dfb8499fa4ea2a79b2a54ca5c/storage.rules)
