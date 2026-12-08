<div align="center">

# 명현철 · Myeong Hyeon-cheol

**정상 작동하는 코드를 넘어, 예외 상황에서도 무너지지 않는 완성도를 추구하는 백엔드 개발자**

기능을 구현한 뒤에도 잠재된 병목과 데이터 불일치 지점을 끝까지 추적해 구조적으로 개선해 왔습니다.<br>
결제처럼 실패하면 안 되는 흐름의 동시성·정합성과 조회 성능을 주로 다룹니다.

<br>

<a href="https://myeonghyeoncheol.github.io/MyeongHyeonCheol/portfolio.pdf"><img src="https://img.shields.io/badge/Portfolio_PDF-B30B00?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"></a>
<a href="mailto:audguscjf@naver.com"><img src="https://img.shields.io/badge/audguscjf@naver.com-03C75A?style=for-the-badge&logo=naver&logoColor=white"></a>

</div>

<br>

## 🛠️ Tech Stack

#### Backend

| | 기술 | 숙련도 | 설명 |
|:-:|---|:-:|---|
| <img src="https://skillicons.dev/icons?i=java" width="22"> | **Java** | ▰▰▰▰▱ | ARA 거래 서비스, StockMoa 인증·랭킹·배치, Do It 운동 기록 API를 구현한 주 언어 |
| <img src="https://skillicons.dev/icons?i=spring" width="22"> | **Spring Boot** | ▰▰▰▰▱ | REST API 설계, Security(JWT·Refresh Token 회전), Data JPA, Spring Batch |
| <img src="https://skillicons.dev/icons?i=docker" width="22"> | **Docker** | ▰▰▰▱▱ | 개발용 DB·캐시 컨테이너, Testcontainers로 실제 PostgreSQL·Redis 통합 테스트 |
| <img src="https://skillicons.dev/icons?i=aws" width="22"> | **AWS** | ▰▰▰▱▱ | EC2·S3·RDS로 서버·저장소·DB 구성, 서비스 간 이벤트는 SNS·SQS로 연동 |

#### Data

| | 기술 | 숙련도 | 설명 |
|:-:|---|:-:|---|
| <img src="https://skillicons.dev/icons?i=postgres" width="22"> | **PostgreSQL** | ▰▰▰▱▱ | 행 잠금 순서 고정, 멱등 키, Outbox, Flyway 마이그레이션 |
| <img src="https://skillicons.dev/icons?i=mysql" width="22"> | **MySQL** | ▰▰▰▱▱ | 종목·모의투자·운동 기록 스키마 설계, N+1 조회를 묶음 조회로 축소 |
| <img src="https://skillicons.dev/icons?i=redis" width="22"> | **Redis** | ▰▰▰▱▱ | Sorted Set 실시간 랭킹, 리프레시 토큰 원자적 회전(GETDEL → Lua) |
| <img src="https://skillicons.dev/icons?i=mongodb" width="22"> | **MongoDB** | ▰▰▰▱▱ | 커뮤니티 글·댓글·좋아요를 문서 모델에 맞춰 조회·갱신 |

#### Frontend · Mobile

| | 기술 | 숙련도 | 설명 |
|:-:|---|:-:|---|
| <img src="https://skillicons.dev/icons?i=ts" width="22"> | **TypeScript** | ▰▰▰▱▱ | 결제·배송 화면, 종목 상세·차트 화면을 타입 기반으로 개발 |
| <img src="https://skillicons.dev/icons?i=react" width="22"> | **React** | ▰▰▰▱▱ | TanStack Query 서버 상태, Zod 응답 검증, MSW 목 서버로 화면 개발 |
| <img src="https://skillicons.dev/icons?i=kotlin" width="22"> | **Kotlin · Compose** | ▰▰▱▱▱ | Do It 앱 화면 전체: 센서 연결·캘리브레이션부터 운동 결과 리포트까지 |
| <img src="https://skillicons.dev/icons?i=nextjs" width="22"> | **Next.js** | ▰▰▱▱▱ | FoodPick 웹 화면, 첫 웹 프로젝트로 익혀 담당 화면 구현 |

#### Collaboration

| | 기술 | 숙련도 | 설명 |
|:-:|---|:-:|---|
| <img src="https://skillicons.dev/icons?i=git" width="22"> | **Git** | ▰▰▰▱▱ | 기능 브랜치로 작업하고 코드 리뷰를 거쳐 병합 |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/jira/jira-original.svg" width="22"> | **Jira** | ▰▰▰▱▱ | ARA 팀장으로 이슈·일정 관리 |
| <img src="https://skillicons.dev/icons?i=figma" width="22"> | **Figma** | ▰▰▱▱▱ | 화면 시안과 공통 컴포넌트·디자인 시스템 구성 |

<br>

## 🚀 Projects

### ARA
작가의 제작 과정 숏폼에서 경매·결제·검수·배송까지 잇는 MSA 미술품 거래 플랫폼  
`2026.10 – 11` `6인 팀 · 팀장` `SSAFY 자율 프로젝트 우수상`

- 거래 서비스 백엔드: 낙찰 주문·결제, 토스페이먼츠 승인·환불, 검수·배송·구매 확정·정산
- 같은 주문에 승인 요청 6건을 동시에 보내도 PG 승인 **1회**
- 가상계좌 입금은 웹훅 대신 PG 재조회로 확정해 입금 전 결제 완료 **0건**
- 중복·순서가 뒤바뀐 낙찰 이벤트 12건을 동시에 받아도 주문·보증금 이관 **1회**
- 서비스가 멈춘 시간만큼 결제 기한을 늘려 장애로 인한 보증금 부당 몰수 방지
- 구매 확정 수동·자동 동시 실행에도 판매자 지급 **1회**

### StockMoa
실제 시세로 하는 모의투자와 수익률 랭킹 · 주식 정보 서비스  
`2026.08 – 09` `6인 팀`

- 로그인·세션(JWT·Refresh Token), 모의투자 수익률 랭킹, 뉴스 수집 배치, 커뮤니티 API / 종목 상세·차트 화면
- 리프레시 토큰 확인과 삭제를 Redis GETDEL 한 명령으로 묶어 동시 갱신 시 발급 **2건 → 1건**
- *(사후 개선)* 회전·로그아웃 경합을 Lua 스크립트로 묶어 동시 2,000회 뒤 남은 토큰 **0**
- *(사후 검증)* 300만 명 중 중간 순위 사용자의 내 순위 조회 **124ms → 0.08ms** (MySQL → Redis)
- *(사후 개선)* 종목 마스터 갱신의 N+1 조회를 묶음 조회로 바꿔 SELECT **2,875번 → 12번**

### Do It
카메라 없이 IMU 센서 6개로 운동 자세 점수와 AI 코칭  
`2026.07 – 08` `6인 팀` `풀스택`

- Spring 서버의 운동 기록·세션 API, 자세 점수와 LLM 코칭 연결 / 센서 연결부터 결과 리포트까지 Android 앱 화면
- 점수는 서버 계산식, LLM은 결과 설명만 맡겨 같은 입력이면 **같은 점수**
- 앱이 종료돼도 진행 중인 운동 세션을 이어서 하기로 복귀
- *(사후 개선)* 토큰 갱신 일시 실패 시 로그인 유지, 회귀 테스트 **7 → 25 / 25** 통과

### FoodPick
광고 리뷰 대신 '지금 내 상황'으로 맛집 추천  
`2025 상반기` `캡스톤디자인 · 팀장` `학술제 우수상`

- Next.js 프론트엔드: 위치·시간·취향 같은 상황과 LLM 음식 태그로 추천하는 화면 구현

> 문제 해결 과정과 다이어그램은 [포트폴리오 PDF](https://myeonghyeoncheol.github.io/MyeongHyeonCheol/portfolio.pdf)에 정리했습니다.<br>
> *(사후 개선)* 표시는 프로젝트 종료 뒤 개인적으로 다시 검증·개선한 항목입니다.

<br>

## 🏆 Awards

| 수상 | 프로젝트 | 시기 |
|---|---|---|
| 삼성청년SW·AI아카데미(SSAFY) 자율 프로젝트 우수상 | ARA | 2026.12 |
| 한남대학교 캡스톤디자인 학술제 우수상 | FoodPick | 2025.06 |

## 📜 Certifications

| 자격증 | 기관 | 취득 |
|---|---|---|
| 정보처리기사 | 한국산업인력공단 | 2025.09 |
| SQL 개발자(SQLD) | 한국데이터산업진흥원 | 2025.09 |
| 데이터 분석 준전문가(ADsP) | 한국데이터산업진흥원 | 2026.06 |
| 빅데이터분석기사 | 한국데이터산업진흥원 | 2026.07 |

## 🎓 Education

| 과정 | 기간 |
|---|---|
| 삼성청년SW·AI아카데미(SSAFY) 15기 | 2026.01 – 2026.12 |
| 한남대학교 컴퓨터공학과 졸업 (학점 4.23 / 4.5) | 2020.03 – 2026.02 |
