## 안녕하세요 <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f44b.png" width="24" height="24" alt="👋">

**데이터를 수집·정제·적재하는 파이프라인을 만들고, 데이터가 정확한지 검증하는 데 집중합니다.**

- **파이프라인 운영:** 1990년 이후 미국 국채 수익률(약 1.3만 영업일)을 GitHub Actions로 매일 수집·적재하고, 원천 변경으로 인한 수집 장애를 직접 복구
- **데이터 검증:** 오픈소스 금융 데이터 라이브러리 `edgartools`의 데이터 오류 2건을 분석·제보해 릴리스에 반영
<br>

## <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f4bc.png" width="24" height="24" alt="💼"> 오픈소스 기여(이슈 제보)

[edgartools](https://github.com/dgunning/edgartools)의 데이터 정확성 문제를 분석해 제보했고, 메인테이너의 수정으로 릴리스에 반영되었습니다.

| 이슈 | 문제 | 결과 |
|---|---|---|
| [#885](https://github.com/dgunning/edgartools/issues/885) | `get_revenue()`가 최신 분기 대신 전년 동기 매출 반환 | [`058648b`](https://github.com/dgunning/edgartools/commit/058648b8a01c510bff318b9be326debc089c17fc) 수정, `v5.41.0` 반영 |
| [#1083](https://github.com/dgunning/edgartools/issues/1083) | `get_operating_cash_flow()`가 `None` 반환 | [PR #1089](https://github.com/dgunning/edgartools/pull/1089) 병합, `v5.52.0` 반영 |

<br>

## <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f680.png" width="24" height="24" alt="🚀"> 주요 프로젝트

### 1. [us-treasury-yield-timeseries-pipeline](https://github.com/QAAAQ123/us-treasury-yield-timeseries-pipeline) — 미국 국채 수익률 시계열 데이터 파이프라인

**시각화 대시보드:** https://qaaaq123.github.io/us-treasury-yield-timeseries-pipeline/

미국 재무부 데이터를 매일 수집해 1990년부터의 만기별 수익률과 일드 스프레드 시계열을 적재하고, 시각화를 GitHub Pages에 자동 배포하는 배치 파이프라인입니다.

- **파이프라인:** XML 수집 → 결측·중복 처리 정책 기반 정제 → CSV 적재 → GitHub Actions 매일 실행·배포
- **운영:** 원천 엔드포인트 변경으로 인한 수집 실패를 원인 확인 후 복구 ([PR #11](https://github.com/QAAAQ123/us-treasury-yield-timeseries-pipeline/pull/11))
- **품질:** pytest 단위·통합·E2E 테스트와 CI, [리뷰 및 회고](https://github.com/QAAAQ123/us-treasury-yield-timeseries-pipeline/blob/main/docs/retro/review.md) 문서화
- **사용 기술:** `Python`, `pandas`, `Plotly`, `pytest`, `GitHub Actions`

### 2. [seoul-local-shops-pipeline](https://github.com/QAAAQ123/seoul-local-shops-pipeline) — 서울 소상공인 상권 변화 추적 파이프라인 (개발 중)

여러 서울시 공공데이터를 통합·증분 수집해 사업체 등록·변경·폐업 이력과 상권 변화를 추적하는 파이프라인입니다.

- **구현:** 업종별 공공데이터 CSV·API(변동분 이력)를 수집해 S3(로컬 MinIO)에 원본 보존, manifest에 행 수·용량 기록, 응답 코드별 오류 처리
- **설계:** DuckDB DW + dbt 기반 ELT, Airflow 오케스트레이션 결정([ADR](https://github.com/QAAAQ123/seoul-local-shops-pipeline/blob/main/docs/requirements/ADR.md)), 원천 데이터 프로파일링과 데이터 모델 문서화
- **다음 단계:** dbt 변환·적재, Airflow DAG 구성
- **사용 기술:** `Python`, `boto3`, `DuckDB`, `MinIO`, `pytest`, `Docker`

<br>

## <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f527.png" width="24" height="24" alt="🔧"> 주요 기술 스택

| Category | Stack |
|---|---|
| **Language** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxlbGxpcHNlIGN4PSIxMiIgY3k9IjUiIHJ4PSI4IiByeT0iMyIvPjxwYXRoIGQ9Ik00IDd2NGMwIDEuNjYgMy41OCAzIDggM3M4LTEuMzQgOC0zVjdjMCAxLjY2LTMuNTggMy04IDNTNCA4LjY2IDQgN3oiLz48cGF0aCBkPSJNNCAxM3Y0YzAgMS42NiAzLjU4IDMgOCAzczgtMS4zNCA4LTN2LTRjMCAxLjY2LTMuNTggMy04IDNzLTgtMS4zNC04LTN6Ii8+PC9zdmc+&logoColor=white) ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white) |
| **Data** | ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black) ![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBmaWxsPSJ3aGl0ZSIgcm9sZT0iaW1nIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PHRpdGxlPmRidDwvdGl0bGU+PHBhdGggZD0iTTE3LjkwMDQgOS4zNzYzYTguMTQ4OCA4LjE0ODggMCAwIDAtMy4wNDIxLTMuMTIwNmwxLjc3MDguODM4NWExMC4yODc0IDEwLjI4NzQgMCAwIDEgMy43NCAzLjAwMDdsMy4yMzQtNS45Mjk1YTIuODU0NiAyLjg1NDYgMCAwIDAtLjA2MTEtMi45NjA0QzIyLjc1NjYuMDM3MSAyMS4yMTEyLS4zNDA5IDE5Ljk3NTQuMzMyN2wtNS44NzQ5IDMuMjEwMWE0LjM2MTIgNC4zNjEyIDAgMCAxLTQuMTc2MSAwTDQuMTc2OS40MDhhMi44NTQ1IDIuODU0NSAwIDAgMC0yLjk1OTIuMDYzMmMtMS4xNjczLjc4NTMtMS41NDUyIDIuMzMtLjg3MjMgMy41NjU1TDMuNTUgOS45MTA2YTQuMzYxMiA0LjM2MTIgMCAwIDEgMCA0LjE3NzJsLTMuMTI3MiA1Ljc0M2EyLjg2IDIuODYgMCAwIDAgLjA4NSAyLjk5NzRjLjc5NCAxLjE0MzggMi4zMjI1IDEuNTA1NCAzLjU0NDguODM4NWw2LjA1ODEtMy4zMDQ5YTEwLjI4NzcgMTAuMjg3NyAwIDAgMS0zLjAwNTEtMy43NDU0bC0uODM3NC0xLjc3MDhhOC4xNDggOC4xNDggMCAwIDAgMy4xMjA2IDMuMDQyMWwxMC41ODMyIDUuNzc5YzEuMjIxMy42NjYgMi43NDgxLjMwNTUgMy41NDI2LS44MzYzYTIuODY5OSAyLjg2OTkgMCAwIDAgLjA3OTYtMy4wMDE4TDE3LjkwMDQgOS4zNzYzem0zLjM4MDEtNy43MzUxYy42MDIyIDAgMS4wOTA0LjQ4ODIgMS4wOTA0IDEuMDkwNHMtLjQ4ODIgMS4wOTA0LTEuMDkwNCAxLjA5MDQtMS4wOTA0LS40ODgyLTEuMDkwNC0xLjA5MDQuNDg4Mi0xLjA5MDQgMS4wOTA0LTEuMDkwNHpNMi43NDQyIDMuODIyYy0uNjAyMiAwLTEuMDkwNC0uNDg4Mi0xLjA5MDQtMS4wOTA0cy40ODgyLTEuMDkwNCAxLjA5MDQtMS4wOTA0IDEuMDkwNC40ODgyIDEuMDkwNCAxLjA5MDRTMy4zNDY0IDMuODIyIDIuNzQ0MiAzLjgyMnptMCAxOC41MzYzYy0uNjAyMiAwLTEuMDkwNC0uNDg4Mi0xLjA5MDQtMS4wOTA0IDAtLjYwMjIuNDg4Mi0xLjA5MDQgMS4wOTA0LTEuMDkwNHMxLjA5MDQuNDg4MiAxLjA5MDQgMS4wOTA0YzAgLjYwMjItLjQ4ODIgMS4wOTA0LTEuMDkwNCAxLjA5MDR6bTEwLjM1ODUtMTEuNDQ4OWMtMS4yMDA4LS4wMDM1LTIuMTc3Ljk2NzItMi4xODA1IDIuMTY3OWEyLjE3MzggMi4xNzM4IDAgMCAwIC43MDUyIDEuNjA5MWMtMS40ODcyLS4yMDkxLTIuNTIzNC0xLjU4NDMtMi4zMTQyLTMuMDcxNi4yMDkxLTEuNDg3MiAxLjU4NDMtMi41MjM0IDMuMDcxNi0yLjMxNDJhMi43MTk0IDIuNzE5NCAwIDAgMSAyLjMxNDIgMi4zMTQyIDIuMTYyMyAyLjE2MjMgMCAwIDAtMS41OTYzLS43MDU0em04LjE3NzggMTEuNDQ4OWMtLjYwMjIgMC0xLjA5MDQtLjQ4ODItMS4wOTA0LTEuMDkwNCAwLS42MDIyLjQ4ODItMS4wOTA0IDEuMDkwNC0xLjA5MDRzMS4wOTA0LjQ4ODIgMS4wOTA0IDEuMDkwNGMwIC42MDIyLS40ODgyIDEuMDkwNC0xLjA5MDQgMS4wOTA0eiIvPjwvc3ZnPg==&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white) |
| **DevOps & Test** | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black) |
| **Backend** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |

<br>

## <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f468-1f3eb.png" width="24" height="24" alt="👨‍🏫"> 자격증

| 취득일 | 자격 | 발행처 |
|---|---|---|
| 2026.12 | SQLD (SQL 개발자) | 한국데이터산업진흥원 |

