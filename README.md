# 안녕하세요, 컴퓨터공학과 3학년 학생입니다

백엔드와 인프라를 공부하고 있습니다.
주로 Java와 Spring Boot로 서버를 만들고, Docker와 Python도 함께 사용합니다.

## Tech Stack

**Backend**
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![JPA](https://img.shields.io/badge/JPA%20%2F%20QueryDSL-59666C?style=flat-square&logo=hibernate&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Infra / Tools**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white)
![AWS RDS](https://img.shields.io/badge/AWS%20RDS-527FFF?style=flat-square&logo=amazonrds&logoColor=white)

**Frontend (협업용)**
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

## Awards

**대상** · 2026 지산학 상생협력 페스타(RIEF-FESTA) 지역현안 및 문제 해결 아이디어 경진대회 · `2026.12.04` · [이어드림](./projects/eardream.md)

<img src="./projects/images/eardream-award-team.jpg" width="420" alt="이어드림 대상 수상">

## Projects

### [이어드림 (Ear Dream)](./projects/eardream.md) · 농인 근로자의 업무 전화를 수어 ↔ 음성·자막으로 통역하는 서비스
`2026.11` · 3인 팀 프로젝트 · 앱 통화 화면, 수어 데이터 녹화, 서버·모델 연동 검증 담당 · 🏆 대상

- 영상은 기기 안에서 좌표로 바꾸고 장면당 숫자 186개만 서버로 보내는 구조, 통화 내용은 저장하지 않음(팀 설계)
- Flutter 통화 화면(수어 입력 → 인식 칩 → 문장 확인 → 전송)을 만들어 iPhone 실기기에서 시연
- 수어 데이터 607개(23개 클래스)를 직접 녹화해 팀 모델 학습과 시연 모델에 사용
- 문장 복원 LLM을 비교해 로컬 모델 대신 Gemini Flash-Lite를 고르고, 프롬프트 규칙을 고쳐 시연 대본 3/3 통과
- 한계: 학습한 23개 클래스 범위, 실제 전화망은 아직 시험 전(시연은 웹폰)

[상세 보기](./projects/eardream.md) · [시연 영상](./projects/videos/eardream-demo.mp4)

### [part너 (student-council)](./projects/student-council.md) · 회의 녹음에서 학생회 업무를 부서별로 나누고, 지출 규정을 원문 근거와 함께 알려 주는 서비스
`2026.10` · 5인 팀 프로젝트 · 지출 절차 안내 담당

- 처음 주제(가구 조립 설명서 3D)를 설문 16명 결과로 접고, 회장 5명 모두 겪는 업무 분배 문제로 전환
- 학교 규정에서 후보 조항을 서버가 찾고(MySQL FULLTEXT), CLOVA Studio가 승인·증빙·금지 항목을 안내
- AI가 낸 인용을 서버가 원문과 조각 단위로 대조하고 금지 조항 뒤집기를 차단, 실제 규정 평가 4/13 → 9/13
- 실제 회의 녹음 약 30분에서 업무 13개 모두 맞는 부서로 분배

[상세 보기](./projects/student-council.md) · [GitHub](https://github.com/naverhood-DKU/student-council) · [서비스](https://council.naverhood.cloud)

### [peerorum](./projects/peerorum.md) · 같은 학교·학과 학생끼리 스펙을 익명으로 비교하는 서비스
`2026.07 ~ 2026.09` · 5인 팀 프로젝트 · 백엔드, 배포 담당 · 사용자 약 50명

- 익명 스펙 비교와 회원 인증 백엔드 MVP 설계, 구현
- 스펙을 1개 이상 인증해야 다른 사람 스펙을 볼 수 있는 Give to Get 접근 정책
- 학교, 학과, 입학년도, 희망직무, 학점 범위 중 선택한 조건만 붙는 동적 검색을 QueryDSL로 타입 안전하게 구현
- Gemini Vision으로 증빙 이미지 OCR 검증, 운영 중 인증 장애의 원인(무료 사용량 소진)을 찾아 복구
- AWS EC2, RDS에 배포

[상세 보기](./projects/peerorum.md) · [Backend](https://github.com/peerorum/peerorum-backend) · [Frontend](https://github.com/peerorum/peerorum-frontend)

## Blog

[velog.io/@jjun030](https://velog.io/@jjun030)
