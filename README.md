<div align="center">

# 명현철 · Myeong Hyeon-cheol

**재현하고, 고치고, 다시 확인하는 백엔드 개발자**

문제가 생기는 상황을 먼저 재현하고, 고친 뒤 같은 상황에서 다시 확인합니다.<br>
결제처럼 실패하면 안 되는 흐름의 예외 상황과 조회 성능 개선을 주로 다뤄 왔습니다.

<br>

<a href="https://app.notion.com/p/95d7a3c0a4ec827b83b781b3515d7e1e"><img src="https://img.shields.io/badge/Notion_Portfolio-000000?style=for-the-badge&logo=notion&logoColor=white"></a>
<a href="https://myeonghyeoncheol.github.io/MyeongHyeonCheol/portfolio.pdf"><img src="https://img.shields.io/badge/Portfolio_PDF-B30B00?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"></a>
<a href="mailto:audguscjf@naver.com"><img src="https://img.shields.io/badge/audguscjf@naver.com-03C75A?style=for-the-badge&logo=naver&logoColor=white"></a>

</div>

<br>

## 🛠️ Tech Stack

#### Backend

| | 기술 | 숙련도 | 설명 |
|:-:|---|:-:|---|
| <img src="https://skillicons.dev/icons?i=spring" width="22"> | **Java · Spring** | ▰▰▰▰▱ | Spring Boot REST API 설계·개발, Security(JWT)·Data JPA·Batch 활용 |
| <img src="https://skillicons.dev/icons?i=mysql" width="22"> | **MySQL** | ▰▰▰▱▱ | 관계형 스키마 설계, 불필요한 쿼리 축소 |
| <img src="https://skillicons.dev/icons?i=postgres" width="22"> | **PostgreSQL** | ▰▰▰▱▱ | AWS RDS 기반 데이터·트랜잭션 처리 |
| <img src="https://skillicons.dev/icons?i=redis" width="22"> | **Redis** | ▰▰▰▱▱ | 캐시·인증 코드·랭킹 등 용도별 자료구조 활용 |
| <img src="https://skillicons.dev/icons?i=mongodb" width="22"> | **MongoDB** | ▰▰▰▱▱ | 문서형 모델에 맞춘 조회·갱신 설계 |

#### Frontend · Mobile

| | 기술 | 숙련도 | 설명 |
|:-:|---|:-:|---|
| <img src="https://skillicons.dev/icons?i=ts" width="22"> | **TypeScript** | ▰▰▰▱▱ | 타입 기반 웹 프론트엔드 개발 |
| <img src="https://skillicons.dev/icons?i=react" width="22"> | **React** | ▰▰▰▱▱ | Zustand·TanStack Query·Zod·MSW로 화면 개발 |
| <img src="https://skillicons.dev/icons?i=nextjs" width="22"> | **Next.js** | ▰▰▱▱▱ | 페이지 기반 웹 서비스 개발 |
| <img src="https://skillicons.dev/icons?i=androidstudio" width="22"> | **Android** | ▰▰▱▱▱ | Kotlin·Jetpack Compose 앱 화면 개발 |
| <img src="https://skillicons.dev/icons?i=figma" width="22"> | **Figma** | ▰▰▱▱▱ | 디자인 시안, 공통 컴포넌트·디자인 시스템 구성 |

#### DevOps · Collaboration

| | 기술 | 숙련도 | 설명 |
|:-:|---|:-:|---|
| <img src="https://skillicons.dev/icons?i=docker" width="22"> | **Docker** | ▰▰▰▱▱ | DB·캐시 개발 환경 컨테이너 구성 |
| <img src="https://skillicons.dev/icons?i=aws" width="22"> | **AWS** | ▰▰▰▱▱ | EC2·S3·RDS로 서버·저장소·DB 구성 |
| <img src="https://skillicons.dev/icons?i=git" width="22"> | **Git** | ▰▰▰▱▱ | 브랜치 작업, 코드 리뷰 후 병합 |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/jira/jira-original.svg" width="22"> | **Jira** | ▰▰▰▱▱ | 이슈·일정 관리로 팀 프로젝트 진행 |

<br>

## 🚀 Projects

### ARA
실시간 경매·결제·검수를 잇는 MSA 미술품 경매 플랫폼  
`2026.10 – 11` `6인 팀 · 팀장` `SSAFY 자율 프로젝트 우수상`

- 거래 서비스 백엔드: 낙찰 주문·결제, 토스페이먼츠 승인·환불, 검수·배송·구매 확정
- 같은 주문에 승인 요청 6건을 동시에 보내도 PG 승인 **1회**
- 중복·위조·순서가 뒤바뀐 입금 알림 108건에도 입금 전 결제 **0건**
- 서버가 멈춘 시간만큼 결제 기한을 늘려 장애로 인한 보증금 몰수 방지

### StockMoa
시세·뉴스·공시·모의투자·커뮤니티 통합 주식 정보 서비스  
`2026.08 – 09` `6인 팀`

- 로그인·세션, 모의투자 랭킹, 뉴스 수집 배치, 커뮤니티 API / 종목 상세·차트·실시간 시세 화면
- 리프레시 토큰 동시 갱신을 Redis GETDEL로 막아 갱신 성공 **2건 → 1건**
- 종목 마스터 갱신의 N+1 조회를 묶음 조회로 바꿔 조회 **2,875번 → 12번**
- 300만 명 데이터에서 내 순위 조회 **124ms → 0.08ms** (Redis Sorted Set)

### Do It
IMU 센서 기반 운동 자세 코칭 AIoT 서비스  
`2026.07 – 08` `6인 팀`

- 운동 기록 API·자세 점수 계산·LLM 코칭 문구 / Android 앱 화면 전반
- 점수는 서버 계산식, LLM은 코칭 문구만 담당해 같은 입력이면 같은 점수
- 토큰 갱신 중 일시 오류에도 로그인 유지, 회귀 테스트 **25개** 통과

> 문제 해결 과정과 다이어그램은 [Notion 포트폴리오](https://app.notion.com/p/95d7a3c0a4ec827b83b781b3515d7e1e)와 [PDF](https://myeonghyeoncheol.github.io/MyeongHyeonCheol/portfolio.pdf)에 정리했습니다.

<br>

## 🏆 Awards

| 수상 | 프로젝트 | 시기 |
|---|---|---|
| SSAFY 자율 프로젝트 우수상 | ARA | 수상 예정 |
| 한남대학교 캡스톤디자인 학술제 우수상 | FoodPick | 2025.06 |

## 📜 Certifications

| 자격증 | 기관 | 취득 |
|---|---|---|
| 정보처리기사 | 한국산업인력공단 | 2025.09 |
| 빅데이터분석기사 | 한국데이터산업진흥원 | 2026.07 |
| SQL 개발자(SQLD) | 한국데이터산업진흥원 | 2025.09 |
| 데이터 분석 준전문가(ADsP) | 한국데이터산업진흥원 | 2026.06 |

## 🎓 Education

| 과정 | 기간 |
|---|---|
| 삼성청년SW·AI아카데미(SSAFY) 15기 | 2026.01 – 2026.12 |
| 한남대학교 컴퓨터공학과 졸업 (학점 4.23 / 4.5) | 2020.03 – 2026.02 |
