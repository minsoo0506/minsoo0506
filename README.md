<div align="center">

# 안녕하세요, 백엔드 개발자 박민수입니다 👋

**Java · Spring Boot로 보안 서비스의 백엔드를 만듭니다.**

<a href="mailto:mspark010506@gmail.com"><img src="https://img.shields.io/badge/Email-mspark010506%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

<br />

## 🙋 About Me

- 🔐 보안동아리 CTF 대회 플랫폼 **MSG CTF** 백엔드 개발 — Redisson 분산 락과 비관적 락으로 동시 제출 처리
- 🎣 피싱 URL 검사 엔진 **LinClean**의 판정 파이프라인 설계와 검증
- 📄 **MCP 취약점 연구** 논문 한국국방기술학회 발표
- 📜 정보처리기사

<br />

## 🛠 Tech Stack

| 분야 | 기술 |
| :-- | :-- |
| **Language** | <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" /> <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" /> <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" /> |
| **Backend** | <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" /> <img src="https://img.shields.io/badge/JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white" /> <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" /> <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" /> |
| **Database** | <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" /> |
| **Infra & Tools** | <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/AWS_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white" /> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" /> |

<br />

## 🚀 Projects

### 🚩 [MSG CTF](https://github.com/minsoo0506/MSG_CTF_BACK_v2.0) — CTF 대회 플랫폼
`Java` `Spring Boot` `MySQL` `Redis` · 2025.03 ~ 2025.10

- 동시에 들어온 정답 제출로 점수·순위가 잘못 갱신되지 않도록 **Redisson 분산 락 + 비관적 락** 적용
- 무차별 제출 페널티, 대회 시각 기반 **접근 제어 필터**, 필터에서 **JWT 자동 재발급**
- v2: 개인전 → 팀전 전환, 팀 총점 갱신, 마일리지 결제

### 🎣 [LinClean](https://github.com/minsoo0506/LinClean-BE-fastapi) — 피싱 URL 검사 엔진
`팀 프로젝트` `판정 파이프라인 설계·검증` · 2026.04 ~ 2026.06

- 단축 URL·리다이렉트 추적 → 위협 DB 조회 → 도메인 휴리스틱 → 콘텐츠·AI 분석을 합산해 **safe / caution / danger** 판정
- 사라진 페이지나 4xx 응답은 판정을 보류하고 실패 상태로 반환하도록 기준 정의
- 설계한 단계에 맞춰 AI 코딩 도구로 FastAPI 엔진을 구현하고, 실제 피싱 URL로 오탐 여부 검증

### 🎨 [ClassBridge](https://github.com/minsoo0506/ClassBridge-BE) — 원데이 클래스 플랫폼
`Java` `Spring Boot` `Spring Security` `JPA` · 4인 팀 · 2024.05 ~ 2024.07

- **JWT Refresh 토큰**, 로그아웃, Spring Security 인증·인가 예외 처리
- 공공 OpenAPI로 강사 사업자등록번호 검증, 출석·스탬프·뱃지, 맞춤 클래스 추천
- H2 기반 테스트 코드, AWS S3 프로필 이미지 업로드

<br />

## 💼 Experience

| 기간 | 소속 | 내용 |
| :-- | :-- | :-- |
| 2026.08 ~ 2027.02 | **멜콘**<br />제어팀 일학습병행 | C++ 장비 펌웨어 분석·수정, C# 장비 DB 스키마 이관 ETL 개발 |
| 2025.04 ~ 2026.02 | **방산안보연구실**<br />학부연구원 | MCP 취약점 연구 논문 발표, CMMC 컴플라이언스 점검 툴 개발 참여 |
| 2024.12 ~ 2026.03 | **MJSEC 보안동아리**<br />백엔드 멘토 | CTF 대회 플랫폼 백엔드 개발, 리버스 엔지니어링·보안 스터디 |
| 2023.11 ~ 2024.07 | **제로베이스 백엔드 부트캠프**<br />수료 | Java·Spring Boot 백엔드 과정, 팀 프로젝트 ClassBridge |
