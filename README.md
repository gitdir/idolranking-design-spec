# 💗 IDOL RANKING

**글로벌 K-POP 팬덤 플랫폼 · 서비스 기획 및 화면 스토리보드**

[![IDOL RANKING](https://img.shields.io/badge/IDOL%20RANKING-FF4595?style=flat-square)](https://idolranking.com/) [![Global](https://img.shields.io/badge/Global-9%20Languages-FF4595?style=flat-square)](docs/02-global-strategy.md)

랭킹, 팬 커뮤니티, 활동 보상과 개인화된 정원 성장 경험을 하나의 웹 서비스로 연결한다. 앱 설치 없이 세계 각국의 팬이 좋아하는 아이돌을 발견하고 응원하며, 팬 활동을 지속할 수 있는 환경을 구축한다.

[서비스 웹사이트](https://idolranking.com/) · [전체 기획서 PDF (58p)](downloads/service-planning.pdf) · [PowerPoint 원본](downloads/service-planning.pptx)

## 핵심 전략

| 전략 | 기획 방향 |
| --- | --- |
| Global First | 9개 언어 목표, 국가별 팬덤 집계, 언어와 국가 설정 분리 |
| Web First | 앱 설치 없는 공개 랭킹·콘텐츠 탐색, SEO 및 공유 유입 |
| Fandom Data | 월간 투표, 국가별 기여도, 최근 30일 투표 추이 |
| Reward Economy | 무료 활동 보상 → 투표·정원 아이템 소비 |
| Fan Garden | 응원으로 꽃 성장, 정원 꾸미기와 팬 간 교류 |
| UGC | 팬포스트·댓글·퀴즈·아이돌 등록 신청을 통한 콘텐츠 확장 |

## 서비스 참여 구조

```mermaid
flowchart LR
    A[검색 / SNS 유입] --> B[랭킹 및 아이돌 탐색]
    B --> C[회원가입]
    C --> D[팬 활동 및 Heart 획득]
    D --> E[아이돌 투표]
    D --> F[정원 아이템 구매]
    E --> G[애정도 및 꽃 성장]
    F --> H[정원 꾸미기]
    G --> I[재방문]
    H --> I
    I --> D
    classDef pink fill:#FFF0F6,stroke:#FF4595,color:#29212A
    class A,B,C,D,E,F,G,H,I pink
```

## 주요 화면

![메인 화면 스토리보드](assets/storyboards/sb-01.png)

![Fan Garden 화면 스토리보드](assets/storyboards/sb-08.png)

## 상세 기획 문서

| 번호 | 문서 | 관련 슬라이드 |
| --- | --- | --- |
| 01 | [서비스 기획 및 경쟁 전략](docs/01-product-strategy.md) | 2, 3, 4, 5, 7 |
| 02 | [글로벌 전략 및 검색 유입](docs/02-global-strategy.md) | 6, 17, 50, 51 |
| 03 | [정보 구조 및 사용자 여정](docs/03-ia-user-journey.md) | 8, 9 |
| 04 | [메인 · 공통 UI · 검색](docs/04-main-navigation.md) | 10, 11, 12 |
| 05 | [랭킹 · 아이돌 · 그룹](docs/05-ranking-idols.md) | 13, 14, 15, 16, 18 |
| 06 | [Heart 투표](docs/06-voting.md) | 19, 20 |
| 07 | [팬포스트 · 댓글 · 추천](docs/07-fan-posts.md) | 21, 22, 23, 24, 25 |
| 08 | [회원가입 · 인증 · 마이페이지](docs/08-members.md) | 26, 27, 41, 42 |
| 09 | [Heart 경제 · 보상 · 친구 초대](docs/09-heart-economy.md) | 28, 29, 30, 31, 32, 33 |
| 10 | [Fan Garden · 상점 · 방명록](docs/10-fan-garden.md) | 34, 35, 36, 37, 38 |
| 11 | [아이돌 · 그룹 등록 신청](docs/11-idol-registration.md) | 39, 40 |
| 12 | [퀴즈 제작 · 참여 · 인기 랭킹](docs/12-quiz.md) | 43, 44, 45, 46 |
| 13 | [서비스 정책 및 운영 관리](docs/13-operation-policy.md) | 47, 48, 49 |
| 14 | [비즈니스 모델](docs/14-business-model.md) | 52 |
| 15 | [KPI · 이벤트 · 구축 로드맵](docs/15-kpi-roadmap.md) | 53, 54, 55 |
| 16 | [리스크 및 출시 검증](docs/16-risk-qa.md) | 56, 57 |
| 17 | [경쟁 서비스 참고 자료](docs/17-references.md) | 58 |

## 화면 스토리보드 목록

| ID | 화면 | 상세 명세 |
| --- | --- | --- |
| SB-01 | [메인 / 공개 랭킹과 팬포스트](assets/storyboards/sb-01.png) | [기능 명세](docs/04-main-navigation.md) |
| SB-02 | [전체 랭킹 / 월간 경쟁](assets/storyboards/sb-02.png) | [기능 명세](docs/05-ranking-idols.md) |
| SB-03 | [아이돌 상세 / 팬덤 데이터](assets/storyboards/sb-03.png) | [기능 명세](docs/05-ranking-idols.md) |
| SB-04 | [Heart 투표 / 수량 선택과 확인](assets/storyboards/sb-04.png) | [기능 명세](docs/06-voting.md) |
| SB-05 | [팬포스트 / 상세 및 참여](assets/storyboards/sb-05.png) | [기능 명세](docs/07-fan-posts.md) |
| SB-06 | [회원가입 / 글로벌 온보딩](assets/storyboards/sb-06.png) | [기능 명세](docs/08-members.md) |
| SB-07 | [Heart Mining / 활동 기반 보상](assets/storyboards/sb-07.png) | [기능 명세](docs/09-heart-economy.md) |
| SB-08 | [Fan Garden / 나만의 팬 정원](assets/storyboards/sb-08.png) | [기능 명세](docs/10-fan-garden.md) |
| SB-09 | [등록 신청 / 팬 주도 데이터 확장](assets/storyboards/sb-09.png) | [기능 명세](docs/11-idol-registration.md) |
| SB-10 | [My Page / 개인 활동 관리](assets/storyboards/sb-10.png) | [기능 명세](docs/08-members.md) |
| SB-11 | [퀴즈 / 팬이 만드는 참여 콘텐츠](assets/storyboards/sb-11.png) | [기능 명세](docs/12-quiz.md) |

## 브랜드 컬러

| 메인 | 보조 배경 | 배경 | 본문 |
| --- | --- | --- | --- |
| `#FF4595` | `#FFF0F6` | `#FFFFFF` | `#29212A` |

## 문서 관리

기능별 상세 정책은 `docs/`, 화면 설계는 `assets/storyboards/`, 전체 발표 자료는 `downloads/`에서 관리한다. KPI는 초기 목표값으로 설정하며 운영 데이터를 통해 검증한다. 미확정 정책은 관련 기능 문서에서 운영 정의 항목으로 관리한다.
