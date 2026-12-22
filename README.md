<div align="center">
<img src="./assets/terminal-bar.svg" width="100%" alt="minsoo@dev: ~/profile" /><br />
<img src="./assets/workspace.gif" width="100%" alt="Animated pixel art of a developer's workspace overlooking a city at night" /><br />
<img src="./assets/identity.svg" width="100%" alt="Minsoo Park — Backend Software Engineer" />
</div>

<h2>👋 About</h2>

문제를 끝까지 파고들어 해결하는 과정을 즐기는 **백엔드 개발자 박민수**입니다.<br />
**Java와 Spring Boot**로 동시성과 인증처럼 서비스의 신뢰를 지키는 서버를 만드는 데 관심이 많습니다.

- 🚩 보안동아리 CTF 대회 플랫폼 **MSG CTF**에서 동시 제출 문제를 Redisson 분산 락과 비관적 락으로 해결했습니다.
- 🎣 피싱 URL 검사 엔진 **LinClean**의 판정 파이프라인을 설계했습니다.
- 📄 **방산안보연구실**에서 MCP 취약점 연구 논문을 발표했습니다.

<h2>🛠️ Technical Skills</h2>

**Languages**  
<img src="https://img.shields.io/badge/Java-101823?style=flat-square&amp;logo=openjdk&amp;logoColor=ED8B00" alt="Java" />
<img src="https://img.shields.io/badge/C%2B%2B-101823?style=flat-square&amp;logo=cplusplus&amp;logoColor=93C5FD" alt="C++" />
<img src="https://img.shields.io/badge/C-101823?style=flat-square&amp;logo=c&amp;logoColor=A8B9CC" alt="C" />
<img src="https://img.shields.io/badge/C%23-101823?style=flat-square" alt="C#" />

**Backend**  
<img src="https://img.shields.io/badge/Spring_Boot-101823?style=flat-square&amp;logo=springboot&amp;logoColor=6DB33F" alt="Spring Boot" />
<img src="https://img.shields.io/badge/Spring_Security-101823?style=flat-square&amp;logo=springsecurity&amp;logoColor=6DB33F" alt="Spring Security" />
<img src="https://img.shields.io/badge/JPA-101823?style=flat-square" alt="JPA" />
<img src="https://img.shields.io/badge/JWT-101823?style=flat-square&amp;logo=jsonwebtokens&amp;logoColor=F7CF6B" alt="JWT" />
<img src="https://img.shields.io/badge/REST_API-101823?style=flat-square" alt="REST API" />
<img src="https://img.shields.io/badge/Swagger-101823?style=flat-square&amp;logo=swagger&amp;logoColor=85EA2D" alt="Swagger" />
<img src="https://img.shields.io/badge/Redisson-101823?style=flat-square&amp;logo=redis&amp;logoColor=FF6262" alt="Redisson" />

**Databases**<br />
<img src="https://img.shields.io/badge/MySQL-101823?style=flat-square&amp;logo=mysql&amp;logoColor=75B5D9" alt="MySQL" /> <img src="https://img.shields.io/badge/MariaDB-101823?style=flat-square&amp;logo=mariadb&amp;logoColor=C49A6C" alt="MariaDB" /> <img src="https://img.shields.io/badge/Redis-101823?style=flat-square&amp;logo=redis&amp;logoColor=FF6262" alt="Redis" /> <img src="https://img.shields.io/badge/SQLite-101823?style=flat-square&amp;logo=sqlite&amp;logoColor=7FB2E5" alt="SQLite" />

**Infra & Tools**<br />
<img src="https://img.shields.io/badge/Docker-101823?style=flat-square&amp;logo=docker&amp;logoColor=2496ED" alt="Docker" /> <img src="https://img.shields.io/badge/AWS_S3-101823?style=flat-square" alt="AWS S3" /> <img src="https://img.shields.io/badge/Git-101823?style=flat-square&amp;logo=git&amp;logoColor=F05032" alt="Git" /> <img src="https://img.shields.io/badge/Visual_Studio-101823?style=flat-square" alt="Visual Studio" />

**Security**  
<img src="https://img.shields.io/badge/Vulnerability_Research-101823?style=flat-square" alt="Vulnerability Research" />
<img src="https://img.shields.io/badge/Reverse_Engineering_Studies-101823?style=flat-square" alt="Reverse Engineering Studies" />

<h2>🚀 Featured Projects</h2>

<table>
  <tr>
    <th width="30%">프로젝트</th>
    <th>주요 내용</th>
  </tr>
  <tr>
    <td valign="top">
      <b><a href="https://github.com/minsoo0506/MSG_CTF_BACK_v2.0">MSG CTF</a></b><br />
      <sub>CTF 대회 플랫폼<br />2025.03 ~ 2025.10</sub><br /><br />
      <sub>Java · Spring Boot<br />MySQL · Redis</sub>
    </td>
    <td>
      <ul>
        <li>Redisson 분산 락과 비관적 락으로 동시 제출 시 점수·순위가 잘못 갱신되지 않도록 제어</li>
        <li>무차별 제출 페널티, 대회 시각 기반 접근 제어 필터, 필터에서 JWT 자동 재발급</li>
        <li>v2 개편: 개인전 → 팀전 전환, 팀 총점 갱신, 마일리지 결제</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b><a href="https://github.com/minsoo0506/LinClean-BE-fastapi">LinClean</a></b><br />
      <sub>피싱 URL 검사 엔진<br />2026.04 ~ 2026.06</sub><br /><br />
      <sub>팀 프로젝트<br />판정 파이프라인 설계·검증</sub>
    </td>
    <td>
      <ul>
        <li>단축 URL·리다이렉트 추적 → 위협 DB 조회 → 도메인 휴리스틱 → 콘텐츠·AI 분석을 합산해 safe·caution·danger 판정</li>
        <li>사라진 페이지나 4xx 응답은 판정을 보류하고 실패 상태로 반환하도록 기준 정의</li>
        <li>설계한 기준에 맞춰 AI 코딩 도구로 FastAPI 엔진을 구현하고, 실제 피싱 URL로 오탐 여부 검증</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b><a href="https://github.com/minsoo0506/ClassBridge-BE">ClassBridge</a></b><br />
      <sub>원데이 클래스 플랫폼<br />2024.05 ~ 2024.07</sub><br /><br />
      <sub>4인 팀<br />Java · Spring Boot<br />Spring Security · JPA</sub>
    </td>
    <td>
      <ul>
        <li>JWT Refresh 토큰과 로그아웃, Spring Security 인증·인가 예외 처리</li>
        <li>공공 OpenAPI로 강사 사업자등록번호 검증, 출석·스탬프·뱃지, 맞춤 클래스 추천</li>
        <li>H2 인메모리 DB 테스트 코드, AWS S3 프로필 이미지 업로드</li>
      </ul>
    </td>
  </tr>
</table>

<h2>💼 Experience</h2>

<table>
  <tr>
    <th width="30%">소속</th>
    <th>주요 내용</th>
  </tr>
  <tr>
    <td valign="top"><b>멜콘</b><br /><sub>제어팀 일학습병행<br />2026.08 ~ 2027.02</sub></td>
    <td>
      <ul>
        <li>펌웨어 버전 변경에 맞춰 C++ 장비 펌웨어 분석·수정, 코드 분석 보고서 작성</li>
        <li>기존 장비 SQLite 스키마를 새 통신사양서와 결합해 MariaDB로 옮기는 C# ETL 개발</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top"><b>방산안보연구실</b><br /><sub>학부연구원<br />2025.04 ~ 2026.02</sub></td>
    <td>
      <ul>
        <li>MCP 취약점 연구 논문 한국국방기술학회 발표</li>
        <li>CMMC 컴플라이언스 점검 툴 개발 참여</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top"><b>MJSEC 보안동아리</b><br /><sub>백엔드 멘토<br />2024.12 ~ 2026.03</sub></td>
    <td>
      <ul>
        <li>동아리 CTF 대회 플랫폼 백엔드 개발·운영</li>
        <li>웹 보안·리버스 엔지니어링 스터디</li>
      </ul>
    </td>
  </tr>
</table>

<details>
<summary><strong>Education & Training</strong></summary>

**제로베이스 백엔드 부트캠프** · 수료  
2023.11 ~ 2024.07  
공영 주차장 정보, 매장 테이블 예약, 공공 와이파이 정보 서비스와 원데이 클래스 플랫폼 ClassBridge를 개발했습니다.

**컴퓨터공학 전공**  
2027.02 졸업 예정

</details>

<h2>📜 Certifications</h2>

**정보처리기사** · 2026.12 · 한국산업인력공단

<div align="center">

<h2 align="center">✉️ Contact</h2>

<a href="mailto:mspark010506@gmail.com"><img src="https://img.shields.io/badge/mspark010506%40gmail.com-101823?style=for-the-badge&amp;logo=gmail&amp;logoColor=EA4335" alt="mspark010506@gmail.com" /></a>

</div>
