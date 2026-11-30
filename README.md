<div align="center">

# 강규욱 · Kyuuk Kang

**문제를 문서로 정의하고, AI와 함께 만들고, 써 보면서 고칩니다.**

<a href="mailto:morae00.kk@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=Gmail&logoColor=white" /></a>
<a href="mailto:sgerrard8@naver.com"><img src="https://img.shields.io/badge/Naver-03C75A?style=flat-square&logo=Naver&logoColor=white" /></a>

</div>

## 👋 About

- 통계학을 전공하고 데이터 분석과 머신러닝을 공부했습니다. 지금은 **Claude Code와 Codex로 웹 제품을 기획부터 배포까지** 직접 만듭니다.
- 코드를 시키기 전에 스펙과 작업 지침을 먼저 씁니다. AI가 만든 결과는 테스트와 리뷰로 검증하고, 써 보고 아니면 되돌립니다.
- 요즘 관심사는 **AI 에이전트가 하는 일을 사람이 이해하고 통제할 수 있게 보여 주는 화면**입니다.

## 🚀 Projects (2026)

### ⭐ 대표작: AX Office V2 🔒

<div align="center">
  <img src="https://raw.githubusercontent.com/morae00/claude-office/main/docs/office-desktop.png" width="820" alt="AX Office의 사무실 화면: AI 세션이 방을 옮겨 다니며 일하는 모습" />
  <br />
  <sub>예시 화면 (가짜 데이터로 돌린 데모). AI가 지금 무엇을 하는지 방과 캐릭터로 보여 줍니다</sub>
</div>

<br />

**AI 세션 · 법무 · 재무 · 결재를 한 건물에서 관리하는 1인 AI 컴퍼니 운영실.** Claude Code 작업을 사무실로 보여 주던 Claude Office를 운영 도구로 키운 두 번째 버전입니다. V2 저장소는 비공개이고, 사무실 화면까지 담긴 첫 버전은 [claude-office](https://github.com/morae00/claude-office)에 공개돼 있습니다.

| | |
|---|---|
| **보이게** | Claude Code와 Codex 세션을 같은 층에 모아 보여 줍니다. 파일을 읽으면 자료실, 명령을 돌리면 서버실로 캐릭터가 움직이고, 원격 서버의 세션도 함께 봅니다. |
| **맡기고** | 법무팀은 규칙 스캐너 → 검토 에이전트 → 게이트 순서로 출시 전 위험을 걸러 냅니다. 재무팀은 원장을 코드로 계산하고, 에이전트는 해석과 주간 브리핑만 맡습니다. |
| **결정만** | 내 승인이 필요한 일은 결재함에 모입니다. 알림 규칙, 하루 요약, 조용한 시간, 미루기를 지원합니다. |
| **만든 방식** | 단계별 지시서(P0 ~ P5)를 쓰고 Claude Code 세션에 한 단계씩 맡겼습니다. 겹치지 않는 단계는 두 세션에 동시에 맡겼고, 단계마다 브랜치와 PR, 완료 기준과 테스트를 뒀습니다. |
| **원칙** | 외부 패키지 0개(Node 내장 기능만), 기본은 읽기 전용, 돈은 LLM이 아니라 코드가 계산, 모르는 값은 추정하지 않고 "미등록"으로 표시 |
| **스택** | Node.js · SQLite · Canvas · SSE · MCP · tmux · SSH |
| **AI 도구** | Claude Code · Codex |

### 다른 프로젝트

| 프로젝트 | 무엇을 만들었나 | 스택 | AI 도구 |
|---|---|---|---|
| **사내 영업 CRM** 🔒 | 잠재고객 → 영업기회 → 수주 → 수금 → 고객문의를 한곳에서 관리하는 사내 포털. 칸반 파이프라인, 수주·수금 피벗 분석, 결재, 대시보드 위젯 배치, 대화형 AI 업무 비서. 스펙 27개 절을 먼저 쓰고 약 3주 반 동안 화면 28개를 구현 | Python · FastAPI · PostgreSQL · SQLAlchemy · Alembic · HTMX · Chart.js | Claude Code |
| [**모바일 청첩장**](https://github.com/morae00/wedding-invitation-template) | 직접 배포해 사용한 모바일 청첩장과 공개 템플릿. 스크롤 등장 애니메이션, 갤러리, 계좌 복사, 방명록, 브라우저에서 바로 고치는 편집 모드 | React · TypeScript · Vite · Tailwind CSS · Framer Motion · Cloudflare Pages · D1 | Codex |
| **RFP 분석·제안서 검토 도구** 🔒 | RFP에서 요구사항을 추출하고 제안서의 누락과 위험을 찾아 주는 Human-in-the-loop 도구. AI 결과를 사람이 승인·수정·제외하는 검수 화면, 문서 기반 챗봇 | Python · FastAPI · RAG · Pydantic · Redis/RQ · PostgreSQL | Claude Code |
| **Daily Briefing Agent** 🔒 | 업무 메일을 매일 아침 수집·요약해 브리핑 메일로 보내는 자동화 에이전트. 내가 직접 해야 할 일을 수신자와 본문 근거로 분류 | Python · OpenAI API · GitHub Actions | |
| **Codex Remote Control** 🔒 | 휴대폰에서 Codex 작업을 승인하고 제어하는 로컬 도구. 허용 목록 방식과 감사 로그 | TypeScript · Node.js · pnpm · zod · Cloudflare Access | Codex |
| [**Blackline Survivor**](https://github.com/morae00/07.playground) | 흑백 잉크 라인 스타일의 서바이벌 액션 게임. 캠페인 50 스테이지와 무한 모드 | React · Canvas · TypeScript · Electron | Codex |

<sub>🔒 표시는 비공개 저장소입니다.</sub>

## 🤝 How I work with AI

| 단계 | 하는 일 |
|---|---|
| **1. 스펙 먼저** | 누가 무엇 때문에 불편한지, 목표와 비목표, 완료 기준을 문서로 씁니다. |
| **2. 지침 파일** | `CLAUDE.md` · `AGENTS.md`에 어기면 안 되는 원칙을 고정합니다. Claude Code와 Codex가 같은 지침을 읽게 합니다. |
| **3. 작게 나눠 끝까지** | 기능 하나를 데이터 모델부터 화면까지 한 번에 끝냅니다. 서로 겹치지 않는 단계는 여러 세션에 동시에 맡깁니다. |
| **4. 적대적 리뷰** | 만든 뒤 AI에게 결함을 찾게 하고, 확인된 결함만 고칩니다. 새 동작에는 테스트를 붙입니다. |
| **5. 써 보고 고치기** | 배포해서 직접 써 보고 대비, 가독성, 흐름을 다듬습니다. 아니다 싶으면 되돌립니다. |

## 🛠 Skills

**AI-Assisted Development**

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic API](https://img.shields.io/badge/Anthropic_API-191919?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-0F766E?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-334155?style=flat-square)
![Prompt & Spec Writing](https://img.shields.io/badge/Prompt_&_Spec_Writing-7C3AED?style=flat-square)

**Frontend**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)
![HTMX](https://img.shields.io/badge/HTMX-3366CC?style=flat-square&logo=htmx&logoColor=white)
![Canvas](https://img.shields.io/badge/Canvas-E34F26?style=flat-square&logo=html5&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)

**Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

**Database**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![Cloudflare D1](https://img.shields.io/badge/Cloudflare_D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Deploy & Tools**

![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-F38020?style=flat-square&logo=cloudflarepages&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![tmux](https://img.shields.io/badge/tmux-1BB91F?style=flat-square&logo=tmux&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square)

**Data & ML**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white)
![RecBole](https://img.shields.io/badge/RecBole-09A3D5?style=flat-square)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![SAS](https://img.shields.io/badge/SAS-2E8B57?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

## 🎓 Background

- 🎓 건국대학교 통계학 학사 (2015.03 ~ 2019.08)
- 🪖 대한민국 공군 중위 전역 (2019.12 ~ 2022.12)
- 🎓 코드스테이츠 AI 부트캠프 18기 (2023.02 ~ 2023.09)

<details>
<summary><b>📊 Earlier work (2023 ~ 2024, Data & ML)</b></summary>

<br />

- [다크웹 마켓 데이터 분석](https://github.com/morae00/-Toy-Project-Darkweb-DA) (2024.01.18 ~ 2024.01.25)
- [영화 추천 시스템 개발](https://github.com/morae00/AIB18Section7PJT_AICINE) (2023.08.09 ~ 2023.09.05)
- [AI 소프트웨어 업그레이드 프로젝트](https://github.com/morae00/AIB_TP1) (2023.07.19 ~ 2023.08.01)
  - 전복의 크기·무게 등으로 Rings 예측 (회귀)
  - 천체 특성 자료에서 펄사 식별 (이진 분류)
  - 27개 특성으로 강판 결함 7종 분류 (다중 분류)
- [심혈관 질환 발병 여부 예측 모델 개발](https://github.com/morae00/AIBproject2) (2023.04.07 ~ 2023.04.12)
- [게임 시장 분석 및 신규 프로젝트 설계 전략 수립](https://github.com/morae00/AIBproject1) (2023.03.08 ~ 2023.03.13)

</details>
