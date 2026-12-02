# ASMR Recommender

**사용자 취향 및 행동 데이터 기반 개인화 추천 서비스**  
*Personalized Recommendation & User Behavior Data*

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## 01. 프로젝트 개요 | Overview

ASMR은 수면, 휴식, 집중 등을 목적으로 이용하는 콘텐츠로, 두드리는 소리(Tapping), 속삭이는 목소리(Whispering), 긁는 소리(Scratching) 등 다양한 청각적·시각적 자극을 포함합니다. 같은 ASMR 콘텐츠라도 소리의 종류, 음성 유무, 자극의 속도와 강도에 따라 사용자마다 선호도가 다릅니다.

잠들기 전 ASMR을 듣기 위해 유튜브에 접속하면 평소 즐겨 보던 예능이나 쇼츠가 함께 추천되어 다른 영상을 시청하다 취침 시간이 늦어지곤 했습니다. 또한 자신의 취향에 맞는 ASMR 영상을 찾기 위해 여러 검색어를 입력하거나 영상을 하나씩 재생해 확인해야 하는 불편함이 있었습니다.

이러한 경험을 바탕으로 ASMR 콘텐츠에 집중할 수 있는 환경을 제공하고, 콘텐츠의 세부 특성과 사용자 선호도, 이용 과정에서 발생하는 행동 데이터를 활용해 개인별 취향에 맞는 영상을 추천하는 서비스를 기획·개발했습니다. 익숙한 취향에 맞는 콘텐츠뿐 아니라 아직 경험하지 않은 새로운 자극도 발견할 수 있도록 설계했습니다.

| 구분 | 내용 |
| --- | --- |
| 프로젝트 유형 | 개인 프로젝트 |
| 담당 범위 | 서비스 기획, 데이터 수집·가공, DB 설계, 추천·랭킹 로직 및 웹서비스 개발 |
| 주요 기술 | Python, SQL, PostgreSQL, FastAPI, Next.js |
| 진행 상태 | MVP 코드 구현 단계, 최종 릴리스 검증 및 운영 배포 미완료 |

## 02. 문제 정의 | Problem Definition

| 유튜브 ASMR 이용 시 불편함 및 설계 과제 | 해결 방향 |
| --- | --- |
| 원하는 소리인지 제목과 썸네일만으로 판단하기 어려움 | 콘텐츠 특성별 분류 및 태그 구축 |
| 소리, 음성, 속도 등의 조건을 검색어만으로 표현하기 어려움 | 콘텐츠 특성별 검색 및 필터링 |
| 신규 사용자의 선호 정보 부족 | 초기 청취 테스트를 통한 선호 데이터 확보 |
| 자신의 ASMR 취향을 구체적으로 파악하기 어려움 | 콘텐츠 특성별 선호 점수 산출 및 시각화 |
| 유사한 콘텐츠의 반복 추천 | 최근 추천 이력 및 채널 다양성을 고려한 랭킹 |
| 새로운 유형의 ASMR을 발견하기 어려움 | 선호 근거가 부족한 특성 중심의 탐색 기능 |
| 수면을 위해 접속했지만 예능·쇼츠 등 다른 콘텐츠를 시청하게 됨 | ASMR에 특화된 콘텐츠 탐색 환경 |

위 문제는 개인적인 이용 경험과 서비스 기획 과정에서 설정한 문제이며, 사용자 설문이나 시장조사로 검증한 결과는 아닙니다.

## 03. 프로젝트 목표 및 주요 기능 | Objectives & Features

- **콘텐츠 데이터 구조화:** 영상 메타데이터를 추천에 활용할 수 있는 특성 데이터로 변환
- **사용자 취향 정량화:** 초기 청취 평가와 선호 응답을 바탕으로 사용자별 취향 점수 구성
- **사용자 행동 데이터 활용:** 좋아요·싫어요·스킵·저장 등 행동별 의미와 추천 반영 기준 구분
- **개인화 추천 및 랭킹:** 콘텐츠 특성과 사용자 선호도를 결합하여 추천 순위 산정
- **콘텐츠 탐색 다양성:** 기존 취향 추천과 새로운 취향 탐색을 별도로 설계
- **서비스 분석 기반:** 사용자 행동 이력, 선호도 변경 근거, 추천 점수 및 알고리즘 버전 기록

| 기능 | 설명 |
| --- | --- |
| Listening Test | 기본 6개 청취 샘플과 선택형 추가 테스트, 음성·언어·기타 취향 입력 |
| My Taste | 사용자별 취향 프로필 확인 |
| Home | 사용자 선호 점수 기반 개인화 추천 |
| Discover | 새로운 콘텐츠 및 취향 탐색 |
| Search | 콘텐츠 특성·언어·재생 시간 등 조건별 검색 |
| Saved | 콘텐츠 저장 및 관리 |

## 04. 데이터 수집 및 가공 | Data Pipeline

- YouTube Data API v3 기반 영상 메타데이터 수집·갱신 파이프라인
- Sound, Voice, Visual, Format, Speed, Intensity의 6개 특성군과 27개 표준 분류 키 정의; 언어는 별도 속성으로 관리
- 영상별 특성 태그, 분류 신뢰도, 태그 출처 및 버전 저장
- 영상 ID 중복 방지 및 비공개·임베드 불가 콘텐츠의 활성 추천·검색 대상 제외

```mermaid
flowchart TD
    A[YouTube Data API] --> B[영상 메타데이터 수집 및 특성 분류]
    B --> C[PostgreSQL 콘텐츠 데이터]
    D[초기 청취 테스트 및 취향 선택] --> E[사용자 선호 프로필]
    C --> F[콘텐츠 기반 추천 및 랭킹]
    E --> F
    F --> G[Home / Discover]
    F --> H[추천 반환 기록]
    G --> I[사용자 행동 기록]
    I --> J[선호도 변경 근거]
    J --> E
```

## 05. 데이터베이스 설계 | Database Design

PostgreSQL의 13개 관계형 테이블을 통해 사용자, 콘텐츠, 선호도, 행동 이력 및 추천 결과를 연결했습니다. SQLAlchemy 기반 조건 조회·조인·필터링과 Alembic 기반 스키마 관리를 적용했습니다.

| 데이터 영역 | 주요 테이블 | 활용 목적 |
| --- | --- | --- |
| 콘텐츠 | `videos`, `triggers`, `video_triggers` | 영상 메타데이터 및 특성 분류 |
| 초기 취향 | `trigger_samples`, `initial_test_assignments`, `test_responses` | 청취 샘플 배정 및 평가 |
| 사용자 프로필 | `users`, `user_preferences`, `user_language_preferences` | 개인별 취향 점수 및 설정 |
| 행동 데이터 | `interactions`, `favorites` | 재생·반응 이력 및 현재 저장 상태 |
| 선호 근거 | `preference_events` | 선호도 변경 근거 추적 |
| 추천 결과 | `recommendation_impressions` | 추천 반환 영상, 점수, 근거 및 알고리즘 버전 |

상세 스키마: [DATABASE.md](DATABASE.md)

## 06. 사용자 행동 데이터 설계 | User Behavior Data

사용자 행동을 동일한 선호도 신호로 처리하지 않고, 행동의 의미와 목적에 따라 추천에 반영되는 범위를 구분했습니다.

| 행동 유형 | 데이터 해석 및 처리 기준 |
| --- | --- |
| Listening Test | Like / Neutral / Dislike / Skip 응답을 기록하고 초기 취향 구성 |
| Preference Selection | 명시적으로 선택한 관심 특성 반영; 미선택을 비선호로 간주하지 않음 |
| Play | 영상 단위 행동 이력 기록 |
| Like / Dislike | 신뢰도 0.60 이상인 영상 특성에 긍정·부정 관측값 반영 |
| Skip | 해당 영상만 24시간 추천 후보에서 제외; 특성별 선호 점수 유지 |
| Save | 저장 목록 관리; 선호도 갱신과 분리 |
| Search | 요청 조건에 따른 검색; 검색 조건 자체는 선호도에 반영하지 않음 |

같은 영상에 대한 동일한 긍정·부정 반응이 반복되면 행동 이력은 남기되 선호도 근거는 중복 반영하지 않습니다. 반응이 바뀌면 새로운 관측값으로 처리합니다.

## 07. 개인화 추천 및 랭킹 | Recommendation System

### Home — Personalized Ranking

사용자별 특성 선호 점수, 영상 태그 신뢰도 및 특성군별 가중치를 결합해 정규화된 콘텐츠 점수를 계산하고, 음성 유형 및 언어 선호에 따른 보정 점수를 적용합니다.

```text
Base Score = Σ(Preference × Tag Confidence × Family Weight)
             / Σ(Tag Confidence × Family Weight)
Final Score = Base Score + Voice Adjustment + Language Adjustment
```

| 특성군 | 가중치 |
| --- | ---: |
| Sound | 1.00 |
| Voice | 0.65 |
| Speed | 0.45 |
| Visual | 0.40 |
| Format | 0.35 |
| Intensity | 0.30 |

- 재생 불가 콘텐츠, 싫어요 영상 및 최근 스킵 영상 제외
- 최근 1시간 이내 반환된 추천 영상의 순위를 후순위로 조정
- 첫 20개 추천 후보 구성 시 동일 채널 최대 2개 제한
- 추천 점수에 긍정적으로 기여한 주요 특성을 추천 근거로 제공

### Discover — Preference Exploration

선호 근거가 적은 특성을 탐색할 수 있도록 콘텐츠 특성 분류 신뢰도와 기존 평가 근거 수를 활용합니다.

```text
Novelty = Tag Confidence / (1 + Evidence Count)
```

기존 긍정적 취향과 인접한 콘텐츠에 추가 점수를 부여하고, 강한 비선호 특성이 높은 신뢰도로 분류된 콘텐츠는 탐색 후보에서 제외합니다.

### Feedback — 사용자 선호도 갱신

```text
α = 0.20 × Tag Confidence
New Preference = (1 − α) × Old Preference + α × Observation
Observation: Like = +1, Dislike = −1
```

위 가중치 및 임계값은 현재 구현된 설계 파라미터이며, 실제 사용자 실험으로 최적화된 값은 아닙니다.

관련 코드: [Home & Feedback](backend/app/recommender.py) · [Discover & Search](backend/app/catalog.py)

## 08. 데이터 품질 및 정합성 | Data Quality

| 검토 항목 | 구현된 처리 기준 |
| --- | --- |
| 중복 데이터 | 영상 ID, 사용자별 샘플 배정 및 평가 고유 제약 |
| 중복 선호도 반영 | 동일 반응 반복 시 선호 근거 중복 반영 방지 |
| 값의 유효성 | 선호 점수 범위 -1~1, 행동 유형 제한, 태그 신뢰도 조건 |
| 콘텐츠 품질 | 이용 가능하고 임베드 가능한 영상만 활성 추천·검색 대상으로 사용 |
| 추적 가능성 | 태그 버전, 선호도 근거, 추천 알고리즘 버전·점수·추천 이유 기록 |
| 사용자 행동 해석 | 미선택 및 스킵을 특성 비선호와 구분 |
| 온보딩 조건 | No Talking 사용자의 언어 선택 단계 생략 |

테스트용 PostgreSQL 분리와 API·E2E 테스트 실행 절차를 마련했습니다. 최종 릴리스 검증은 아래 기존 체크리스트에서 관리합니다.

## 09. 시스템 아키텍처 | System Architecture

```mermaid
flowchart TD
    A[Next.js / TypeScript] --> B[FastAPI / Python]
    B --> C[추천 및 피드백 로직]
    B --> D[콘텐츠 조회 및 검색]
    C --> E[(PostgreSQL)]
    D --> E
    F[YouTube Data API] --> G[메타데이터 수집 및 태깅]
    G --> E
```

## 10. 서비스 데이터 분석 확장 계획 | Product Analytics Roadmap

현재 구축된 사용자·콘텐츠·행동·추천 기록은 후속 SQL 분석의 기반입니다. 아래 항목은 **추가 개발 및 분석 계획**이며, 실제 분석 성과가 아닙니다.

| 분석 영역 | 분석 목적 및 추가 개발 |
| --- | --- |
| Funnel Analysis | 온보딩 단계별 이벤트 수집 및 이탈 구간 분석 |
| User Segmentation | 콘텐츠 특성별 선호 점수와 행동 패턴에 따른 사용자 그룹 분석 |
| Recommendation Analytics | 실제 화면 노출·클릭·추천 순위·요청 ID 수집 및 추천 성과 비교 |
| Cohort & Retention | 방문 세션과 재방문 이벤트 수집 및 신규 사용자 재방문 분석 |
| KPI Dashboard | SQL 집계 및 Metabase 기반 핵심 서비스 지표 모니터링 |
| A/B Testing | 사용자 단위 무작위 배정 및 추천 방식별 개선 효과 검증 |

현재 `recommendation_impressions`는 추천 API 반환 시 생성되는 기록으로, 실제 화면 노출 수를 의미하지 않습니다. 정확한 추천 CTR 분석을 위해서는 화면 노출 이벤트와 클릭 연결 기준을 추가해야 합니다.

실제 운영 사용자 분석 결과, 추천 성능 개선 수치 및 실험 결과는 아직 확보하지 않았습니다.

## 11. 기술 스택 | Tech Stack

| 영역 | 기술 |
| --- | --- |
| 데이터 수집 및 처리 | Python, YouTube Data API v3 |
| 데이터베이스 및 조회 | SQL, PostgreSQL, SQLAlchemy, Alembic |
| Backend | FastAPI, Pydantic |
| Frontend | Next.js, TypeScript |
| 개발 및 검증 환경 | Docker Compose, pytest, Playwright |

---

## 12. Development Guide

Next.js/TypeScript frontend, FastAPI backend, and PostgreSQL. Commands below use
PowerShell from the repository root unless a working directory is specified.

## Local setup

Install Python 3.11+, Node.js 24 LTS with npm, and PostgreSQL 17. Create databases
using your PostgreSQL administrator account (passwords are prompted):

```powershell
createuser -U postgres --pwprompt asmr
createdb -U postgres --owner=asmr asmr
createdb -U postgres --owner=asmr asmr_test
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
Copy-Item .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Edit `backend/.env`: set `SESSION_SECRET` to the generated value and replace the
`DATABASE_URL` password with your database password (URL-encode reserved characters).
Set `TEST_DATABASE_URL` to the separate `asmr_test` database for validation.
Before serving requests, from `backend/` with the virtual environment active:

```powershell
python -c "from app.sessions import session_settings; session_settings()"
python -m alembic upgrade head
python -m app.seed_taxonomy
python -m uvicorn app.main:app --reload --env-file .env --port 8000
```

In another terminal, from the repository root:

```powershell
cd frontend
npm ci
Copy-Item .env.example .env.local
npm run dev
```

Open http://localhost:3000. `/` resumes the anonymous session and routes fresh users
to `/test`, incomplete users to their next step, and completed users to `/home`.
The conditional language route is `/onboarding/languages`.
On macOS/Linux use `source .venv/bin/activate` and `cp` instead.

## Docker setup

Install Docker with Compose v2 and Linux container support. From the root:

```powershell
Copy-Item .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Generate two independent values and put them in root `.env` as `POSTGRES_PASSWORD`
and `SESSION_SECRET`. Without Python, use a password manager to generate random
URL-safe values of at least 32 characters. Root `.env` is Compose configuration;
`backend/.env` and `frontend/.env.local` are for the non-Docker setup.

```powershell
docker compose up --build -d
docker compose ps
docker compose logs backend
docker compose down
```

Startup waits for PostgreSQL, validates the session configuration, migrates to
Alembic head, and runs the idempotent taxonomy seed before FastAPI serves requests.
Frontend startup waits for backend health. A failed migration/seed stops backend
startup. This local setup uses one backend instance; coordinate migrations as a
separate release step before scaling in production.

PostgreSQL data persists in `postgres_data` across `docker compose down`. Do not
use `down -v` unless deliberately deleting the database. Changing the root password
does not change the password of an already initialized PostgreSQL volume.
Database ports are not published; app ports bind to host loopback only.

The browser calls `NEXT_PUBLIC_API_BASE_URL`, so the local value is
`http://localhost:8000`, not the container hostname `backend`. Next.js embeds this
public value at build time: rebuild the frontend after changing it. Keep browser
hostnames consistent (do not mix localhost and 127.0.0.1 for session flows).
No secret is passed as a build argument. Docker contexts exclude local env files.

Manual migration/seed commands, if needed:

```powershell
docker compose exec backend python -m alembic upgrade head
docker compose exec backend python -m app.seed_taxonomy
```

## Environment and health

| Variable | Required / purpose |
| --- | --- |
| `DATABASE_URL` | Backend PostgreSQL URL; Compose derives it using the internal `db` host. |
| `SESSION_SECRET` | Random secret of at least 32 bytes; stable across workers/restarts. |
| `SESSION_COOKIE_SECURE` | Defaults to `true` in code; local HTTP examples explicitly use `false`. |
| `CORS_ORIGINS` | Comma-separated exact frontend origins, without paths, trailing slashes, or wildcards. Local default: `http://localhost:3000`. |
| `NEXT_PUBLIC_API_BASE_URL` | Public browser-reachable API origin; frontend build-time setting. |
| `POSTGRES_PASSWORD` | Required for Compose; use a URL-safe random value. |
| `YOUTUBE_API_KEY` | Server-only; required for catalog collection/refresh, not offline tests. |
| `YOUTUBE_TIMEOUT_SECONDS` | Optional, default 10; greater than 0 and at most 120. |
| `YOUTUBE_MAX_RETRIES` | Optional, default 2; range 0–5. |
| `TEST_DATABASE_URL` | Separate disposable PostgreSQL database for integration/E2E tests. |

Backend and Alembic load `backend/.env`; existing environment variables take
precedence. Never commit local env files or put secrets in `NEXT_PUBLIC_*`.

- Backend: http://localhost:8000/health returns `{"status":"ok"}`.
- Frontend: http://localhost:3000/health returns `{"status":"ok"}`.
- API documentation: http://localhost:8000/docs.

Health endpoints are liveness checks, not database/catalog/YouTube readiness checks.
Taxonomy seed inserts 27 canonical keys on an empty database and 0 on a repeat run;
it preserves existing IDs and values, and rejects conflicting key semantics.

## Catalog and reviewed samples

Migration and taxonomy seed do not populate videos or listening samples. From
`backend/` with a server-side API key configured:

```powershell
python -m app.scripts.collect_youtube
python -m app.scripts.import_trigger_samples reviewed.csv
python -m app.scripts.refresh_youtube --stale-days 1
```

Use the importer with an independently reviewed sample CSV. Six base Sound samples
and at least two eligible optional samples are needed for the full onboarding demo.
Never invent timestamps or import E2E fixture intervals into the real catalog.
For automatic metadata tagging, run `python -m app.scripts.tag_videos` with
`DATABASE_URL` exported in the process environment (this CLI does not load `.env`).
Compose already provides that environment variable.
For Docker, prefix module commands with `docker compose exec backend`; to import a
reviewed file first copy it with `docker compose cp reviewed.csv backend:/tmp/reviewed.csv`
and pass `/tmp/reviewed.csv` to the importer.

The pipeline requests metadata through YouTube Data API v3 only. Playback uses
visible official YouTube embeds/IFrame API, with controls enabled. There is no
video/audio downloading, extraction, or rehosting path in the inspected code.
Refresh marks missing/private videos unavailable and non-embeddable videos blocked;
active catalog queries exclude those statuses. Failed API batches do not infer
that videos are missing. The player offers recovery when playback fails.

Schedule refresh externally (for example daily with `--stale-days 1`), monitor its
exit status and quota, and investigate failures before metadata reaches 30 days.
There is no bundled scheduler or read-time stale-metadata cutoff: overdue rows can
remain visible if refresh stops. Operators must restore refresh or remove affected
catalog entries from active service; this is a production operational requirement.

## Production configuration

Use HTTPS and explicitly set `SESSION_COOKIE_SECURE=true`; local Compose defaults
are for HTTP development. Serve frontend and API on the same site for SameSite=Lax
cookies, with exact HTTPS frontend origins in `CORS_ORIGINS`. Credentialed CORS is
enabled, and browser API calls include credentials. Wildcard origins are rejected.

Identity comes only from the signed HttpOnly cookie; request user IDs do not select
another user's profile. Keep `SESSION_SECRET` random, private, and identical across
workers. Rotation invalidates existing cookies. No OAuth/authentication is added.

Use a deployment secret store or protected runtime environment for database,
session, and YouTube credentials. Restrict the server-side YouTube key to the Data
API and appropriate server restrictions. Do not enable debug tracebacks, SQL echo,
or HTTP wire/header logging in production. FastAPI defaults to generic unhandled
500 responses; YouTube errors expose fixed categories rather than response bodies
or credentials, and the application SQL engine hides SQL parameter values in errors.
Restrict access to server logs and redact credentials in deployment log collectors.
Back up PostgreSQL and arrange migrations, refresh scheduling, TLS, and monitoring
before deployment. This repository does not establish a production deployment.

## Final release validation checklist

All items below are pending until actually executed and recorded. No tests, lint,
builds, Docker builds, or deployment verification were run for this hardening block.

- [ ] Install backend dependencies with `python -m pip install -e ".[dev]"` from
  `backend/` in the active virtual environment; install frontend dependencies with
  `npm ci` from `frontend/`.
- [ ] Set `TEST_DATABASE_URL` to a disposable PostgreSQL database. Without it,
  database-dependent integration/E2E cases skip; a skipped run is not full validation.
- [ ] From `backend/`: `python -m playwright install chromium`. Browser binaries are
  installed separately, never at Python package installation time. On Linux runners
  that need OS libraries, use `python -m playwright install --with-deps chromium`.
- [ ] From `backend/`: `python -m pytest` and `python -m ruff check .`.
- [ ] From `frontend/`: `npm run lint` and `npm run build`. Use `npm start` after a
  successful build for the production frontend smoke test.
- [ ] From `backend/`: `python -m pytest tests/e2e`. The harness starts Next dev and
  uses real API/database behavior with locally stubbed YouTube; stop any other Next
  dev process for this checkout first. See `backend/tests/e2e/README.md`.
- [ ] Create a separate empty database, point `DATABASE_URL` at it, then from
  `backend/` run `python -m alembic upgrade head`, `python -m alembic current`, and
  `python -m app.seed_taxonomy` twice. Confirm head and seed counts 27 then 0.
  Restore the normal `DATABASE_URL` afterward; do not reset an existing database.
- [ ] Run `docker compose up --build -d` with a fresh project/volume and confirm all
  three services become healthy, migrations complete, and taxonomy is seeded.
- [ ] Verify both `/health` endpoints, then verify an API session request succeeds.
- [ ] With reviewed samples/catalog loaded, use a fresh browser profile: six Sound
  samples, optional two, voice choice, conditional languages, checkbox extras,
  first My Taste, then Home. Check No Talking bypasses languages and reload resumes.
- [ ] Return with the same browser cookie: land on Home, verify saved items/taste
  persist, Like/Dislike work, Skip affects only the item, and Search filters alone
  do not change taste. Verify Discover, Search, Saved, and My Taste navigation.
- [ ] Verify real YouTube playback and an unavailable-video recovery manually;
  offline E2E tests do not validate live YouTube or production networking.

## Known MVP limitations

Identity is an anonymous browser cookie, with no cross-device profile sync or
account recovery after cookie loss. Recommendations are deterministic content-based
only. Onboarding requires manually reviewed timestamps. Catalog collection and
freshness depend on YouTube Data API availability/quota and an external refresh
schedule. An empty setup can pass liveness checks while onboarding lacks samples.
Production rollout remains pending the checklist and operational setup above.
