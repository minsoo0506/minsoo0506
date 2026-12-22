<img src="./assets/banner.svg" width="100%" alt="Minsoo Park — Backend Engineer, Java · Spring Boot · Security" />

<div align="center">

**동시성과 인증처럼 서비스의 신뢰를 지키는 백엔드에 관심이 많습니다.**

<a href="mailto:mspark010506@gmail.com"><img src="https://img.shields.io/badge/Email-mspark010506%40gmail.com-6DB33F?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a> <img src="https://img.shields.io/badge/정보처리기사-2026-0b1220?style=flat-square" alt="정보처리기사" />

</div>

<br />

## 👨‍💻 About

```java
class Minsoo implements BackendEngineer {
  String focus = "보안 서비스 백엔드";
  String[] stack = { "Java", "Spring", "MySQL", "Redis" };
  String[] interest = { "동시성", "인증·인가", "보안" };
}
```

- 🔐 보안동아리 CTF 대회 플랫폼 **MSG CTF** 백엔드 개발
- 🎣 피싱 URL 검사 엔진 **LinClean** 판정 파이프라인 설계
- 📄 **MCP 취약점 연구** 논문 · 한국국방기술학회 발표

<br />

## 🛠 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,mysql,redis,sqlite,docker,aws,git,cpp,c,cs&perline=11" alt="Java, Spring, MySQL, Redis, SQLite, Docker, AWS, Git, C++, C, C#" />
</p>
<p align="center"><sub>Spring Security · JPA · JWT · REST API · Swagger · Redisson · MariaDB</sub></p>

<br />

## 🚀 Featured Project

### 🚩 [MSG CTF](https://github.com/minsoo0506/MSG_CTF_BACK_v2.0) — CTF 대회 플랫폼
<sub>`Java` `Spring Boot` `MySQL` `Redis` · 2025.03 ~ 2025.10</sub>

> **문제** &nbsp; 대회 중 여러 참가자의 정답이 동시에 들어오면 점수·순위 갱신이 서로를 덮어쓸 수 있었습니다.<br />
> **해결** &nbsp; 제출 처리 구간에 **Redisson 분산 락**, 제출 이력 조회에 **비관적 락**을 걸어 갱신이 순서대로 반영되게 했습니다.

- 무차별 제출 페널티와 대회 시각 기반 **접근 제어 필터**로 비정상 요청 차단
- 토큰 만료 시 필터에서 Refresh 토큰을 확인해 **JWT 자동 재발급**
- v2에서 개인전 → **팀전** 전환, 팀 총점 갱신, 마일리지 결제 추가

<br />

## 📂 More Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎣 <a href="https://github.com/minsoo0506/LinClean-BE-fastapi">LinClean</a></h3>
      <sub>피싱 URL 검사 엔진 · 팀 프로젝트 · 2026</sub>
      <br /><br />
      단축 URL·리다이렉트 추적 → 위협 DB 조회 → 도메인 휴리스틱 → 콘텐츠·AI 분석을 합산해 <b>safe / caution / danger</b>로 판정하는 파이프라인을 설계하고, 실제 피싱 URL로 오탐 여부를 검증했습니다.
      <br /><br />
      <sub>역할: 판정 파이프라인 설계·검증 · 구현은 AI 코딩 도구 활용</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🎨 <a href="https://github.com/minsoo0506/ClassBridge-BE">ClassBridge</a></h3>
      <sub>원데이 클래스 플랫폼 · 4인 팀 · 2024</sub>
      <br /><br />
      <b>JWT Refresh 토큰</b>과 Spring Security 예외 처리로 인증을 구성하고, 공공 OpenAPI 사업자등록번호 검증, 출석·스탬프·뱃지, 맞춤 클래스 추천, S3 이미지 업로드를 구현했습니다.
      <br /><br />
      <sub>Java · Spring Boot · Spring Security · JPA · H2 테스트</sub>
    </td>
  </tr>
</table>

<br />

## 💼 Experience

| 소속 | 한 일 |
| :-- | :-- |
| **멜콘**<br /><sub>제어팀 일학습병행</sub><br /><sub>2026.08 ~ 2027.02</sub> | C++ 장비 펌웨어 분석·수정, C# 장비 DB 스키마 이관 ETL 개발 |
| **방산안보연구실**<br /><sub>학부연구원</sub><br /><sub>2025.04 ~ 2026.02</sub> | MCP 취약점 연구 논문 발표, CMMC 컴플라이언스 점검 툴 개발 참여 |
| **MJSEC 보안동아리**<br /><sub>백엔드 멘토</sub><br /><sub>2024.12 ~ 2026.03</sub> | CTF 대회 플랫폼 백엔드 개발, 리버스 엔지니어링·보안 스터디 |
| **제로베이스 부트캠프**<br /><sub>백엔드 과정 수료</sub><br /><sub>2023.11 ~ 2024.07</sub> | Java·Spring Boot 백엔드 과정, 팀 프로젝트 ClassBridge 개발 |
