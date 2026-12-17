<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" width="100%" alt="지승현, 의료 데이터를 다루는 백엔드를 만듭니다. MediCode에서 31만 행의 대체 약 후보를 찾는 시간을 3.4초에서 0.1초로 줄였습니다.">
</picture>

<p align="center">
건양대학교 의료IT공학과 지승현입니다. 2027년 2월 졸업 예정입니다.<br>
<b>프로젝트 12개</b> · <b>수상 6회</b> (대상 1회, 우수상 5회)
</p>

## 프로젝트 한눈에 보기

| 프로젝트 | 기간 · 팀 | 내 역할 | 핵심 결과 |
|---|---|---|---|
| [**MediCode**](#medicode)<br>병원 약품 기준정보 점검 | 2026.11 ~ 12<br>4명 | 대체 약 후보 · 보안 · 동시 처리 | **조회 3.4초 → 0.1초** |
| [**뉴스톡**](#뉴스톡)<br>뉴스로 보는 종목 | 2026.10 ~ 11<br>4명 | 팀장 · AI 파이프라인 | **기사·공시 24,877건 수집** |
| [**L-POT**](#l-pot)<br>간·폐 CT 3D 시각화 | 2025.08 ~ 12<br>6명 | PL · 간 CT 전처리 | **DYC 경진대회 대상** |
| [**SEED**](#seed)<br>현미경 영상 분석 | 2026.03 ~ 06<br>5명 | CM · 데이터 전처리 | **성과전시회 우수상** |
| [**STRAVERLY**](#straverly)<br>하코다테 여행 모바일 웹 | 2026.02<br>한·일 혼성팀 | 서비스 구현 | **워크숍 우수상** |
| [**룸부킹**](#룸부킹)<br>강의실 예약 웹 서비스 | 2025.09 ~ 11<br>팀 프로젝트 | PM · AWS 배포 · AI 연동 | **챗봇까지 AWS 연동** |
| [**간 메시 전처리**](#간-메시-전처리)<br>L-POT의 간 데이터 준비 | 2025.08 ~ 12<br>6명 (L-POT) | 간 전처리 | **데이터 41배로 늘림** |
| [**태스크 캘린더**](#태스크-캘린더)<br>윈도우·안드로이드 위젯 | 2026.12<br>개인 | 전체 | **윈도우·안드로이드 동작** |
| [**이순신 서바이버**](#이순신-서바이버)<br>탑다운 생존 게임 | 2026.07 ~ 08<br>개인 | 전체 | **테스트 154개 통과** |
| [**hand-lab**](#hand-lab)<br>손바닥 생체인증 실험 | 2026.03<br>개인 | 전체 | **EER 3.42%** |
| [**주식 대시보드**](#주식-대시보드)<br>미국 주식 시세 웹 앱 | 2026.07 ~ 08<br>개인 | 전체 | **시세 API 2개 연결** |
| [**온빵 SQLD 노트**](#온빵-sqld-노트)<br>이야기로 읽는 SQL | 2026.10<br>개인 | 전체 | **20일 분량 완성** |
| [**만다라트**](#만다라트)<br>9×9 목표 관리 웹 페이지 | 2026.10<br>개인 | 전체 | **설치 없이 파일 하나** |

이름을 누르면 아래 설명으로 이동합니다. 팀 프로젝트는 설명의 그림을 누르면 저장소가 열리고, 개인 프로젝트 저장소는 비공개입니다. [수상과 발표](#수상과-발표)는 맨 아래에 있습니다.

---

## MediCode

<a href="https://github.com/MoriochoRadio/medicode"><img src="./assets/projects/medicode.png" width="100%" alt="MediCode: 병원 약 목록의 보험코드를 심평원 표준코드와 맞춰 보고, 바꾼 과정을 승인과 이력으로 남기는 웹 서비스입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">병원 약 목록의 보험코드를 심평원 표준코드와 맞춰 보고, 바꾼 과정을 승인과 이력으로 남기는 웹 서비스입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.11.23 ~ 12.11 (3주)</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">4명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">표준코드는 계속 바뀌는데 병원 약 목록은 그대로 남습니다. 어긋난 약을 찾고 왜 바꿨는지 남깁니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 병원 약과 표준코드 자동 연결, 문제 있는 약 점검<br>• 제안한 사람이 아닌 다른 사람이 승인하고 이력 저장<br>• 공급이 중단된 약의 대체 후보 보기</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780"><b>공급중단 약의 대체 후보 화면</b>, 보고용 1쪽 요약, <b>동시 처리 잠금</b>, 보안 점검 (자동 연결과 점검 기능은 팀원)</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">대체 후보를 찾을 때마다 표준코드 31만 행의 원본 줄을 전부 훑어 3.4초가 걸렸습니다. 승인과 자동 연결이 겹치면 작업 전체가 취소되기도 했습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">일반명코드를 계산 열로 빼고 색인을 걸었습니다 (<a href="https://github.com/MoriochoRadio/medicode/commit/a00bc67">a00bc67</a>). 두 작업은 같은 잠금을 먼저 잡고 차례로 돌게 했습니다 (<a href="https://github.com/MoriochoRadio/medicode/commit/7e78428">7e78428</a>).</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">조회 시간이 <b>3.4초에서 0.1초</b>로 줄었습니다. 로그인 잠금 우회, 중복 제출 같은 결함은 <b>실패하는 테스트로 먼저 재현한 뒤</b> 고쳤습니다 (<a href="https://github.com/MoriochoRadio/medicode/commit/6d1e331">6d1e331</a>).</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&amp;logoColor=white" height="22" alt="Java">
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&amp;logoColor=white" height="22" alt="Spring Boot">
<img src="https://img.shields.io/badge/Spring_Security-6DB33F?logo=springsecurity&amp;logoColor=white" height="22" alt="Spring Security">
<img src="https://img.shields.io/badge/MyBatis-B03A2E?style=flat" height="22" alt="MyBatis">
<img src="https://img.shields.io/badge/MariaDB-003545?logo=mariadb&amp;logoColor=white" height="22" alt="MariaDB">
<img src="https://img.shields.io/badge/Flyway-CC0200?logo=flyway&amp;logoColor=white" height="22" alt="Flyway">
<img src="https://img.shields.io/badge/Testcontainers-291A3F?logo=testcontainers&amp;logoColor=white" height="22" alt="Testcontainers">
<img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&amp;logoColor=white" height="22" alt="Docker">
</td></tr>
</table>

<p align="right"><a href="https://github.com/MoriochoRadio/medicode/commits?author=mangtion">내 커밋 보기</a> · <a href="https://github.com/MoriochoRadio/medicode"><b>MediCode 저장소 보기 →</b></a></p>

---

## 뉴스톡

<a href="https://github.com/MoriochoRadio/newstalk"><img src="./assets/projects/newstalk.png" width="100%" alt="뉴스톡: 뉴스와 공시가 어떤 종목에 왜 언급되는지, 원문 근거 문장과 함께 보여 주는 웹 서비스입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">뉴스와 공시가 어떤 종목에 왜 언급되는지, 원문 근거 문장과 함께 보여 주는 웹 서비스입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.10.28 ~ 11.18 (3주)</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">4명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">하루 1,200건 넘게 쌓이는 기사를 다 읽지 않아도 되게 하고, AI 요약을 원문으로 확인할 수 있게 합니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 5분마다 뉴스와 공시 수집, 같은 소식 묶기<br>• 기사 요약과 관련 종목, 연결 이유<br>• 원문에서 그대로 가져온 근거 문장</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780">팀장. 수집부터 요약, 종목 연결, 종목별 하루 요약까지 <b>AI 파이프라인의 첫 버전을 설계·구현</b>, 로그인 보안 강화 (정확도 평가 체계와 서버 골격, 화면은 팀원)</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">기사 본문에 숨은 명령이 AI에 전달될 수 있었습니다. 로그인은 같은 아이디로 동시에 50번 시도하면 잠기기 전에 모두 비밀번호 검사까지 갔습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">본문의 구분 기호를 바꿔 명령이 끼어들지 못하게 하고 AI의 답은 검사한 뒤 저장했습니다. 로그인은 검사 중인 시도까지 세어 한도를 넘으면 먼저 막았습니다 (<a href="https://github.com/hk-finance-team2/stock-news-matching/pull/131">PR #131</a>).</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">팀 결과로 17일 동안 기사와 공시 <b>24,877건을 모아 13,376건을 분석</b>했습니다. 제가 쓴 테스트 <b>75개</b>가 팀 코드에 들어갔습니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&amp;logoColor=white" height="22" alt="Python">
<img src="https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&amp;logoColor=white" height="22" alt="LangChain">
<img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&amp;logoColor=white" height="22" alt="FastAPI">
<img src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&amp;logoColor=white" height="22" alt="Java">
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&amp;logoColor=white" height="22" alt="Spring Boot">
<img src="https://img.shields.io/badge/MariaDB-003545?logo=mariadb&amp;logoColor=white" height="22" alt="MariaDB">
<img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&amp;logoColor=white" height="22" alt="Docker">
</td></tr>
</table>

<p align="right"><a href="https://github.com/MoriochoRadio/newstalk/commits?author=mangtion">내 커밋 보기</a> · <a href="https://github.com/MoriochoRadio/newstalk"><b>뉴스톡 저장소 보기 →</b></a></p>

---

## L-POT

<a href="https://github.com/MoriochoRadio/AILungandLiver"><img src="./assets/projects/lpot.png" width="100%" alt="L-POT: 간·폐 CT를 3D로 다시 그리고 결절이 의심되는 곳을 표시하는 윈도우 앱입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">간·폐 CT를 3D로 다시 그리고 결절이 의심되는 곳을 표시하는 윈도우 앱입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2025.08 ~ 2025.12</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">6명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">흑백 CT만으로는 알아보기 어려운 부위를 환자가 3D로 쉽게 볼 수 있게 합니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• CT를 올리면 간이나 폐를 3D로 재구성<br>• 결절이 의심되는 부위를 빨간색으로 표시<br>• 회전하고 확대하는 3D 화면</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780">PL. 설계·구현 주도와 업무 분담, <b>간 CT 3D 전처리 구현</b>, 팀원 결과물을 윈도우 앱으로 통합</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">발표 뒤 코드를 다시 보다가, 같은 간을 변형한 데이터가 학습과 검증 양쪽에 들어간 것을 찾았습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">환자 단위로 먼저 나누고 학습 데이터만 변형해야 한다고 정리했습니다. 다시 학습하지는 못해서 정확도는 여기에 적지 않았습니다.</td></tr>
<tr><th width="120" align="left">결과</th><td width="780"><b>DYC 경진대회 대상 (2025.12)</b></td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&amp;logoColor=white" height="22" alt="Python">
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&amp;logoColor=white" height="22" alt="PyTorch">
<img src="https://img.shields.io/badge/Open3D-4B5563?style=flat" height="22" alt="Open3D">
<img src="https://img.shields.io/badge/PyQt6-41CD52?logo=qt&amp;logoColor=white" height="22" alt="PyQt6">
</td></tr>
</table>

<p align="right"><a href="https://github.com/MoriochoRadio/AILungandLiver"><b>L-POT 저장소 보기 →</b></a></p>

---

## SEED

<a href="https://github.com/MoriochoRadio/seed-project"><img src="./assets/projects/seed.png" width="100%" alt="SEED: 현미경 영상에서 정자를 자동으로 찾아 따라가며 운동성과 형태를 함께 분석하는 시스템입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">현미경 영상에서 정자를 자동으로 찾아 따라가며 운동성과 형태를 함께 분석하는 시스템입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.03 ~ 2026.06</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">5명</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">사람이 눈으로 판독할 때 생기는 차이를 줄이고 결과를 숫자로 보여 줍니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 영상을 올리면 정자 탐지와 추적<br>• 운동성과 형태를 한 화면에서 분석<br>• WHO 기준에 맞춘 결과 보고</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780">CM. <b>데이터 수집·전처리</b>, 개발 환경 표준화, 소스 코드 통합, <b>산출물 21개 형상 관리</b> (탐지·운동성·형태 모델과 웹 화면은 팀원)</td></tr>
<tr><th width="120" align="left">결과</th><td width="780"><b>설계교과목 성과전시회 우수상 (2026년 1학기).</b> 팀이 정한 목표 3개를 모두 넘었습니다. 운동성 평균 오차 <b>6.90%p</b>, 탐지 mAP@50 <b>0.677</b>, 형태 AUC <b>0.727</b>입니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&amp;logoColor=white" height="22" alt="Python">
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&amp;logoColor=white" height="22" alt="PyTorch">
<img src="https://img.shields.io/badge/YOLO11-111F68?style=flat" height="22" alt="YOLO11">
<img src="https://img.shields.io/badge/Flask-3B3B3B?logo=flask&amp;logoColor=white" height="22" alt="Flask">
</td></tr>
</table>

<p align="right"><a href="https://github.com/MoriochoRadio/seed-project"><b>SEED 저장소 보기 →</b></a></p>

---

## STRAVERLY

<a href="https://github.com/mangtion/japan2-app"><img src="./assets/projects/straverly.png" width="100%" alt="STRAVERLY: 하코다테를 이야기로 여행하고, 짐은 노면전차로 먼저 보내는 모바일 웹 프로토타입입니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">하코다테를 이야기로 여행하고, 짐은 노면전차로 먼저 보내는 모바일 웹 프로토타입입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.02 (6일)</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">한·일 혼성팀</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">짐 걱정 없이 하코다테의 이야기를 따라 여행하게 합니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 미스테리, 역사, 음식 같은 주제별 경로<br>• 거점과 시간, 짐 크기를 골라 배송 예약<br>• 짐 위치 확인, 한국어·일본어·영어 지원</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780"><b>서비스 구현</b></td></tr>
<tr><th width="120" align="left">결과</th><td width="780"><b>건양대–하코다테미래대 글로벌 문제해결 워크숍 우수상 (2026.02).</b> 서버 없이 예시 데이터로 화면 흐름을 보여 주는 단계입니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&amp;logoColor=white" height="22" alt="Next.js">
<img src="https://img.shields.io/badge/React-087EA4?logo=react&amp;logoColor=white" height="22" alt="React">
<img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&amp;logoColor=white" height="22" alt="TypeScript">
<img src="https://img.shields.io/badge/Tailwind_CSS-0891B2?logo=tailwindcss&amp;logoColor=white" height="22" alt="Tailwind CSS">
</td></tr>
</table>

<p align="right"><a href="https://github.com/mangtion/japan2-app"><b>STRAVERLY 저장소 보기 →</b></a></p>

---

## 룸부킹

<a href="https://github.com/rome5200/2025_roombooked"><img src="./assets/projects/roombook.png" width="100%" alt="룸부킹: 강의실 시간표를 보고 예약하는 웹 서비스입니다. 궁금한 것은 챗봇에 물어볼 수 있습니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">강의실 시간표를 보고 예약하는 웹 서비스입니다. 궁금한 것은 챗봇에 물어볼 수 있습니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2025.09 ~ 2025.11 (AWS AI 부트캠프)</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">팀 프로젝트</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">비어 있는 강의실을 쉽게 찾고 바로 예약하게 합니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 강의실별 수용 인원과 시설 확인<br>• 시간표 조회와 예약<br>• Amazon Bedrock 챗봇</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780">PM. <b>EC2 배포</b>, Lambda를 거치는 <b>Bedrock 챗봇 연동</b></td></tr>
<tr><th width="120" align="left">결과</th><td width="780">예약 화면부터 챗봇까지 AWS에서 이어지게 했습니다. 부트캠프는 <b>우수 수료</b>했습니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/React-087EA4?logo=react&amp;logoColor=white" height="22" alt="React">
<img src="https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&amp;logoColor=white" height="22" alt="Node.js">
<img src="https://img.shields.io/badge/Express-3B3B3B?logo=express&amp;logoColor=white" height="22" alt="Express">
<img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&amp;logoColor=white" height="22" alt="MySQL">
<img src="https://img.shields.io/badge/AWS_EC2-D86613?style=flat" height="22" alt="AWS EC2">
<img src="https://img.shields.io/badge/AWS_Lambda-D86613?style=flat" height="22" alt="AWS Lambda">
<img src="https://img.shields.io/badge/Amazon_Bedrock-01A88D?style=flat" height="22" alt="Amazon Bedrock">
</td></tr>
</table>

<p align="right"><a href="https://github.com/rome5200/2025_roombooked"><b>룸부킹 저장소 보기 →</b></a></p>

---

## 간 메시 전처리

<a href="https://github.com/mangtion/liver-mesh-preprocessing"><img src="./assets/projects/livermesh.png" width="100%" alt="간 메시 전처리: L-POT에서 맡은 간 전처리 노트북입니다. 간과 결절의 3D 메시를 결절 분류 모델의 학습 데이터로 바꿉니다."></a>

<table>
<tr><th width="120" align="left">개요</th><td width="780">L-POT에서 맡은 간 전처리 노트북입니다. 간과 결절의 3D 메시를 결절 분류 모델의 학습 데이터로 바꿉니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2025.08 ~ 2025.12 (L-POT 기간)</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">6명 (L-POT)</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">간마다 정점 수가 다른 3D 메시를 모델에 넣을 수 있는 같은 크기의 배열로 맞춥니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 가장 가까운 결절과의 거리로 정점마다 결절 여부 표시<br>• 간마다 정점 2,674개, 특징 7개로 통일<br>• 크기를 0.80~1.20배로 바꿔 데이터 늘리기</td></tr>
<tr><th width="120" align="left">내 역할</th><td width="780"><b>간 전처리 구현</b></td></tr>
<tr><th width="120" align="left">결과</th><td width="780">간 하나로 크기가 다른 데이터 <b>41개</b>를 만듭니다. 의료 데이터는 저장소에 없습니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&amp;logoColor=white" height="22" alt="Python">
<img src="https://img.shields.io/badge/Open3D-4B5563?style=flat" height="22" alt="Open3D">
<img src="https://img.shields.io/badge/SciPy-4B5563?style=flat" height="22" alt="SciPy">
<img src="https://img.shields.io/badge/Jupyter_Notebook-F37626?logo=jupyter&amp;logoColor=white" height="22" alt="Jupyter Notebook">
</td></tr>
</table>

<p align="right"><a href="https://github.com/mangtion/liver-mesh-preprocessing"><b>간 메시 전처리 저장소 보기 →</b></a></p>

---

## 태스크 캘린더

<img src="./assets/projects/calendar.png" width="100%" alt="태스크 캘린더: Notion 데이터베이스 하나를 윈도우 바탕화면과 안드로이드 홈 화면 위젯에서 함께 쓰는 캘린더입니다.">

<table>
<tr><th width="120" align="left">개요</th><td width="780">Notion 데이터베이스 하나를 윈도우 바탕화면과 안드로이드 홈 화면 위젯에서 함께 쓰는 캘린더입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.12</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">개인</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">컴퓨터와 폰 어디서든 앱을 열지 않고 오늘 할 일을 보고 체크합니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 할 일, 루틴, 목표, 챌린지, 마음가짐을 한곳에서 관리<br>• 지난 할 일 미루기, 시간 알림, 저녁 루틴 알림<br>• 인터넷이 끊겨도 변경을 보관했다가 저장</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">폰에서 앱을 업데이트하면 홈 화면 위젯이 뜨지 않는 문제가 있었습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">버전이 바뀌어도 화면 부품 번호가 그대로 유지되게 고정했습니다 (1.2).</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">안드로이드 <b>자동 테스트 20개를 통과</b>했고, 위젯과 알림(1.2)은 실제 폰에서 확인했습니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&amp;logoColor=white" height="22" alt="Java">
<img src="https://img.shields.io/badge/Android-34A853?logo=android&amp;logoColor=white" height="22" alt="Android">
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat" height="22" alt="PowerShell">
<img src="https://img.shields.io/badge/WPF-512BD4?logo=dotnet&amp;logoColor=white" height="22" alt="WPF">
<img src="https://img.shields.io/badge/Notion_API-3B3B3B?logo=notion&amp;logoColor=white" height="22" alt="Notion API">
</td></tr>
</table>

<p align="right">비공개 저장소</p>

---

## 이순신 서바이버

<img src="./assets/projects/game.png" width="100%" alt="이순신 서바이버: 임진왜란을 무대로, 몰려오는 적 사이에서 살아남는 탑다운 게임입니다. 웹으로 만든 시제품을 Unity 6로 옮겼습니다.">

<table>
<tr><th width="120" align="left">개요</th><td width="780">임진왜란을 무대로, 몰려오는 적 사이에서 살아남는 탑다운 게임입니다. 웹으로 만든 시제품을 Unity 6로 옮겼습니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.07 ~ 2026.08</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">개인</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">편전, 신기전, 비격진천뢰 같은 조선 무기를 서로 다른 공격 방식으로 살립니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 공격 방식이 다른 무기 6종<br>• 레벨이 오를 때마다 강화 카드 3장 중 선택<br>• 끝없이 이어지는 맵과 보스</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">자동 테스트 <b>154개를 모두 통과</b>했습니다 (0.6.0). 소리와 세부 난이도 조정은 아직 남아 있습니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/Unity_6-222C37?logo=unity&amp;logoColor=white" height="22" alt="Unity 6">
<img src="https://img.shields.io/badge/C%23-512BD4?logo=dotnet&amp;logoColor=white" height="22" alt="C#">
</td></tr>
</table>

<p align="right">비공개 저장소</p>

---

## hand-lab

<img src="./assets/projects/handlab.png" width="100%" alt="hand-lab: 손바닥 사진과 정맥 이미지를 함께 써서 본인인지 판별하는 생체인증 실험입니다.">

<table>
<tr><th width="120" align="left">개요</th><td width="780">손바닥 사진과 정맥 이미지를 함께 써서 본인인지 판별하는 생체인증 실험입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.03</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">개인</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">한 가지 이미지만 쓸 때보다 많은 단서를 써서 사람을 구분합니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 사진과 정맥 이미지의 특징을 각각 뽑아 결합<br>• 두 손바닥이 같은 사람인지 비교 (1:1)<br>• 등록된 사람 중에서 찾기 (1:N)</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">같은 사람의 이미지가 학습과 평가에 함께 들어가면 점수가 실제보다 높게 나옵니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">전체의 15%인 15명을 처음부터 떼어 두고, <b>학습에 없던 사람으로만</b> 평가했습니다.</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">98명 데이터에서 ROC-AUC <b>0.9942</b>, EER <b>3.42%</b>입니다. 평가 인원이 15명으로 적습니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&amp;logoColor=white" height="22" alt="Python">
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&amp;logoColor=white" height="22" alt="PyTorch">
<img src="https://img.shields.io/badge/Jupyter_Notebook-F37626?logo=jupyter&amp;logoColor=white" height="22" alt="Jupyter Notebook">
</td></tr>
</table>

<p align="right">비공개 저장소</p>

---

## 주식 대시보드

<img src="./assets/projects/stock.png" width="100%" alt="주식 대시보드: 미국 주식의 시세와 차트, 투자의견, 실적, 뉴스를 한 화면에서 보는 웹 앱입니다.">

<table>
<tr><th width="120" align="left">개요</th><td width="780">미국 주식의 시세와 차트, 투자의견, 실적, 뉴스를 한 화면에서 보는 웹 앱입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.07 ~ 2026.08 (KDT 풀스택 과정 과제)</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">개인</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">외부 API와 실시간 데이터를 다루며 React와 Next.js를 익힙니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 종목 검색, 최근 1개월 종가 차트<br>• 시세 카드와 실시간 체결가 전광판<br>• 투자의견, 실적, 뉴스, 관심 종목 저장</td></tr>
<tr><th width="120" align="left">어려웠던 점</th><td width="780">시세를 받던 Finnhub의 무료 요금제로는 차트에 쓸 일별 시세를 받을 수 없었습니다.</td></tr>
<tr><th width="120" align="left">해결</th><td width="780">차트만 Yahoo Finance에서 받고, 서버에서 같은 형식으로 바꿔 화면에 넘겼습니다.</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">AI와 함께 구현하면서 찾아 고친 오류를 코드 검토 기록으로 남겼습니다. 전광판의 API 키가 브라우저에 노출되는 문제는 남아 있습니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&amp;logoColor=white" height="22" alt="Next.js">
<img src="https://img.shields.io/badge/React-087EA4?logo=react&amp;logoColor=white" height="22" alt="React">
<img src="https://img.shields.io/badge/Tailwind_CSS-0891B2?logo=tailwindcss&amp;logoColor=white" height="22" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Zustand-4B5563?style=flat" height="22" alt="Zustand">
<img src="https://img.shields.io/badge/Recharts-4B5563?style=flat" height="22" alt="Recharts">
</td></tr>
</table>

<p align="right">비공개 저장소</p>

---

## 온빵 SQLD 노트

<img src="./assets/projects/sqld.png" width="100%" alt="온빵 SQLD 노트: 빵집 인턴 다온이가 선배에게 SQL을 배우는 20일 이야기로 정리한 SQLD 1·2과목 노트입니다.">

<table>
<tr><th width="120" align="left">개요</th><td width="780">빵집 인턴 다온이가 선배에게 SQL을 배우는 20일 이야기로 정리한 SQLD 1·2과목 노트입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.10</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">개인</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">외울 것이 많은 시험 내용을 이야기와 같은 예제 데이터로 이어서 익힙니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 하루에 개념 하나, 기출 함정 하나<br>• 읽은 날 체크와 진도 보기<br>• 밝은 화면과 어두운 화면</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">1과목 5일, 2과목 15일 분량을 파일 하나로 만들었습니다. 설치 없이 브라우저로 열립니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/HTML-E34F26?logo=html5&amp;logoColor=white" height="22" alt="HTML">
<img src="https://img.shields.io/badge/CSS-663399?logo=css&amp;logoColor=white" height="22" alt="CSS">
<img src="https://img.shields.io/badge/JavaScript-8A7500?logo=javascript&amp;logoColor=white" height="22" alt="JavaScript">
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat" height="22" alt="SQL">
</td></tr>
</table>

<p align="right">비공개 저장소</p>

---

## 만다라트

<img src="./assets/projects/mandalart.png" width="100%" alt="만다라트: 핵심목표 1개, 세부목표 8개, 실천과제 64개를 9×9 표로 정리하는 웹 페이지입니다.">

<table>
<tr><th width="120" align="left">개요</th><td width="780">핵심목표 1개, 세부목표 8개, 실천과제 64개를 9×9 표로 정리하는 웹 페이지입니다.</td></tr>
<tr><th width="120" align="left">기간</th><td width="780">2026.10</td></tr>
<tr><th width="120" align="left">팀</th><td width="780">개인</td></tr>
<tr><th width="120" align="left">목적</th><td width="780">큰 목표를 바로 할 수 있는 일로 나누고 얼마나 했는지 봅니다.</td></tr>
<tr><th width="120" align="left">주요 기능</th><td width="780">• 실천과제마다 완료 표시, 기한, 메모<br>• 블록별 진행률과 전체 진행률<br>• 이미지로 저장, 텍스트 백업과 불러오기</td></tr>
<tr><th width="120" align="left">결과</th><td width="780">HTML 파일 하나로 만들었습니다. 설치 없이 브라우저로 열리고, 내용은 그 브라우저에 저장됩니다.</td></tr>
<tr><th width="120" align="left">사용 기술</th><td width="780">
<img src="https://img.shields.io/badge/HTML-E34F26?logo=html5&amp;logoColor=white" height="22" alt="HTML">
<img src="https://img.shields.io/badge/CSS-663399?logo=css&amp;logoColor=white" height="22" alt="CSS">
<img src="https://img.shields.io/badge/JavaScript-8A7500?logo=javascript&amp;logoColor=white" height="22" alt="JavaScript">
</td></tr>
</table>

<p align="right">비공개 저장소</p>

---

## 수상과 발표

| 시기 | 내용 |
|---|---|
| 2026.07 | 한국지식정보기술학회(KKITS) 학술대회 발표, 「금융 사기 탐지를 위한 프라이버시 보존 연합 그래프 신경망」 |
| 2026년 1학기 | 설계교과목 성과전시회 우수상 (SEED) |
| 2026.02 | 건양대–하코다테미래대 글로벌 문제해결 워크숍 우수상 (STRAVERLY) |
| 2025.12 | DYC 경진대회 대상 (L-POT) |
| 2025.12 | KYU VIBE-UP AI Camp 우수상 |
| 2025년 1학기 | 설계 프로젝트 성과전시회 우수상 (폐 CT 결절 탐지) |
| 2024.12 | 헬스케어 창의 아이디어 캠프 우수상 |
