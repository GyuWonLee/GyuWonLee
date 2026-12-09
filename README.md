# GyuWon

**화면부터 서버까지 구현하는 웹 개발자입니다.**<br>
React와 Spring Boot를 주로 쓰고, 요청이 실패했을 때의 화면과 데이터까지 확인합니다.

[Tech Blog](https://gwlee.tistory.com/) · [Repositories](https://github.com/GyuWonLee?tab=repositories)

## Tech Stack

| 분야 | 기술 |
| :--- | :--- |
| **Frontend** | `TypeScript` `JavaScript` `React` `Vue 3` `Tailwind CSS` `Zustand` `TanStack Query` |
| **Backend** | `Java` `Spring Boot` `Spring Security` `Spring Batch` `MyBatis` `Python` |
| **Data** | `MySQL` `Redis` |
| **Tools** | `Git` `Jira` `Notion` |

## Projects

### [뮤피드](https://github.com/osundosun/mupid)
좋아한 음악의 순간을 바탕으로 다음 곡을 추천하는 AI 음악 서비스<br>
<sub>2026.08 - 2026.09 · 5인 팀 · 팀장, PM, Frontend · React, TypeScript, Zustand, TanStack Query</sub>

- 홈, 탐색, 플레이어, 취향 리포트 화면을 모바일과 PC로 구현
- 재생 구간을 빠르게 바꾸면 멈추던 문제를 이전 요청을 무시하도록 바꿔 해결

### [말랑교실](https://github.com/GyuWonLee/mallang-classroom)
한 교실에서 두 학년을 가르치는 선생님을 위한 실시간 화상 수업 서비스<br>
<sub>2026.07 - 2026.08 · 5인 팀 · Backend · Spring Boot, LiveKit, Redis, STOMP</sub>

- 수업 입장 검증, 마이크와 카메라 잠금, 판서 권한 서버 구현
- 한 학생의 요청 실패가 전체 잠금을 멈추던 문제를 학생별 처리로 분리해 해결

### [사이42](https://github.com/GyuWonLee/sai42)
공공 입찰 공고를 AI로 분석해 기업의 지원 가능성을 검토하는 서비스<br>
<sub>2026.10 - 2026.11 · 6인 팀, 기업 연계 · Backend · Spring Boot, Spring Batch, Quartz, MySQL</sub>

- 공고 수집과 저장, AI 구조화 실행, 응답 검증과 장애 재시도 구현
- 공고 처리가 중간에 멈추던 원인을 찾아 고치고 73건을 재수집해 정상 처리 확인

### [구해줘 멍즈](https://github.com/GyuWonLee/dog-emergency-care)
반려견 보호자의 응급 대처와 병원 탐색을 돕는 서비스<br>
<sub>2026.06 · 2인 팀 · Full Stack · Vue 3, Spring Boot, Spring Security, MySQL</sub>

- 병원 지도, 인증, 사례 게시판, 반려견 기록을 화면부터 서버까지 구현
- 로그아웃한 JWT가 계속 통하던 문제를 토큰 차단 목록으로 해결

## Awards

| 연도 | 수상 | 프로젝트 |
| :--- | :--- | :--- |
| 2026 | SSAFY 특화 프로젝트 우수상 (반 1등) | [뮤피드](https://github.com/osundosun/mupid) |
| 2026 | SSAFY 공통 프로젝트 우수상 (반 2등) | [말랑교실](https://github.com/GyuWonLee/mallang-classroom) |

## Experience

- 실무 경력 약 2년 8개월: 업무 시스템 화면 개발, AI 키오스크 접근성 개선과 현장 실증
- SSAFY (삼성 청년 SW·AI 아카데미)
- SQLD, OCJP, 프로그래밍기능사
