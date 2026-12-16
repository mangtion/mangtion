<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" width="100%" alt="지승현, 의료 데이터를 다루는 백엔드를 만듭니다. MediCode에서 31만 행의 대체 약 후보를 찾는 시간을 3.4초에서 0.1초로 줄였습니다.">
</picture>

건양대학교 의료IT공학과에서 공부하며 병원과 의료 데이터를 다루는 백엔드를 만듭니다. 2027년 2월 졸업 예정입니다.

## 팀 프로젝트

### [MediCode](https://github.com/MoriochoRadio/medicode)

병원 약 목록의 보험코드를 공식 표준코드와 대조하고, 바꾼 과정을 승인과 이력으로 남기는 웹 서비스입니다. 4명이 3주 동안 만들었고, 저는 공급중단 약의 대체 후보 화면과 보안, 동시 처리를 맡았습니다.

- 31만 행에서 대체 후보를 찾는 시간을 **3.4초에서 0.1초로** 줄였습니다. 원본 줄을 훑던 조회를 계산 열과 색인으로 바꿨습니다. ([a00bc67](https://github.com/MoriochoRadio/medicode/commit/a00bc67))
- 승인과 자동 연결이 겹치면 작업 전체가 취소되던 문제를 잠금으로 고치고, 잠금을 빼면 실패하는 테스트를 남겼습니다. ([7e78428](https://github.com/MoriochoRadio/medicode/commit/7e78428))
- 동시에 들어온 로그인 실패가 이미 걸린 잠금을 풀 수 있던 틈을 막았습니다. ([6d1e331](https://github.com/MoriochoRadio/medicode/commit/6d1e331))

`Java 17` `Spring Boot` `MyBatis` `MariaDB` `Flyway` `Testcontainers` · [내 커밋 보기](https://github.com/MoriochoRadio/medicode/commits?author=mangtion)

<a href="https://github.com/MoriochoRadio/medicode"><img src="https://raw.githubusercontent.com/MoriochoRadio/medicode/main/docs/presentation/slide-12.png" width="720" alt="MediCode 업무 흐름: 기준 자료 등록, 자동 점검, 변경 제안, 다른 사람 승인, 재점검"></a>

### [뉴스톡](https://github.com/MoriochoRadio/newstalk)

뉴스와 공시가 어떤 종목에 왜 언급되는지 원문 근거 문장과 함께 보여 주는 웹 서비스입니다. 4명이 3주 동안 만들었고, 저는 팀장과 AI 파이프라인을 맡았습니다.

- 뉴스 수집, 중복 제거, LLM 요약, 종목 연결, 비슷한 기사 묶기, 종목별 하루 요약까지 파이프라인의 첫 버전을 설계하고 구현했습니다.
- 기사 본문에 섞인 명령이 LLM에 전달되지 않도록 입력을 막고, LLM의 답을 검사한 뒤 저장합니다.
- 로그인 잠금을 강화하고 호출 제한의 주소 인코딩 우회와 접속 IP 위조를 막았습니다. ([PR #131](https://github.com/hk-finance-team2/stock-news-matching/pull/131))

`Python` `LangChain` `FastAPI` `Spring Boot` `MariaDB` `Docker` · [내 커밋 보기](https://github.com/MoriochoRadio/newstalk/commits?author=mangtion)

<a href="https://github.com/MoriochoRadio/newstalk"><img src="https://raw.githubusercontent.com/MoriochoRadio/newstalk/main/docs/presentation/slide-06.png" width="720" alt="뉴스톡 기사 화면: 요약, 관련 종목, 연결 이유, 원문 근거"></a>

### 학교와 캠프에서 만든 것

| 프로젝트 | 내용 | 맡은 일 | 시기 |
|---|---|---|---|
| [SEED](https://github.com/MoriochoRadio/seed-project) | 현미경 영상으로 정자의 운동성과 형태를 분석하는 시스템 | 데이터 수집·전처리, 형상 관리 | 2026.03–06 |
| [STRAVERLY](https://github.com/mangtion/japan2-app) | 하코다테 스토리 여행과 짐 배송 모바일 웹 프로토타입 | 서비스 구현 | 2026.02 |
| [L-POT](https://github.com/MoriochoRadio/AILungandLiver) | 간·폐 CT를 3D로 보여 주고 결절 의심 부위를 표시하는 앱 | 설계·구현 주도(PL), 간 CT 3D 전처리 | 2025.08–12 |
| [룸부킹](https://github.com/rome5200/2025_roombooked) | 챗봇이 있는 강의실 예약 웹 서비스 | PM, AWS 배포, AI 연동 | 2025.09–11 |

## 개인 프로젝트

### [태스크 캘린더](https://github.com/mangtion/task-calendar)

Notion 데이터베이스 하나를 윈도우 바탕화면과 안드로이드 홈 화면 위젯에서 함께 쓰는 캘린더입니다.

`Java` `Android` `PowerShell` `WPF` `Notion API`

<a href="https://github.com/mangtion/task-calendar"><img src="https://raw.githubusercontent.com/mangtion/task-calendar/main/docs/images/windows-big.png" width="720" alt="태스크 캘린더 윈도우 큰 화면"></a>

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| [이순신 서바이버](https://github.com/mangtion/game-unity) | 임진왜란을 무대로 한 탑다운 생존 게임 | Unity 6, C# |
| [온빵 SQLD 노트](https://github.com/mangtion/SQLD_study) | 빵집 인턴의 20일 이야기로 읽는 SQLD 1·2과목 노트 | HTML, SQL |
| [hand-lab](https://github.com/mangtion/hand-lab) | 손바닥 사진과 정맥 이미지를 함께 쓰는 생체인증 실험 | PyTorch |

## 수상과 발표

| 시기 | 내용 |
|---|---|
| 2026.07 | 한국지식정보기술학회(KKITS) 학술대회 발표, 「금융 사기 탐지를 위한 프라이버시 보존 연합 그래프 신경망」 |
| 2026.02 | 건양대–하코다테미래대 글로벌 문제해결 워크숍 우수상 (STRAVERLY) |
| 2025.12 | DYC 경진대회 대상 (L-POT) |
| 2025.12 | KYU VIBE-UP AI Camp 우수상 |
| 2025년 1학기 | 설계 프로젝트 성과전시회 우수상 (폐 CT 결절 탐지) |
| 2024.12 | 헬스케어 창의 아이디어 캠프 우수상 |
