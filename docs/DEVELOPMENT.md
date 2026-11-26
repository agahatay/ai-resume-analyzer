# Development Guide

Developer notes that complement the [README](../README.md), which covers installation, Docker, CI and deployment. This guide covers running the tests, database migrations, the codebase architecture, and contribution conventions.

## Running tests

### Backend

Run from `backend/` with the virtual environment active (`pytest.ini` sets `testpaths = tests`):

```bash
pytest                                                  # whole suite
pytest tests/test_resume_repository.py                  # one file
pytest tests/test_resume_repository.py::<test_name> -v  # one test
```

The tests run against a **real PostgreSQL database** configured by `backend/.env`. There is no mocked or in-memory database, so PostgreSQL must be reachable (for example via `docker compose up -d postgres`, see the README).

- Tests using the `db_session` fixture run inside a SAVEPOINT that is always rolled back, so they leave no data behind.
- Tests that go through `TestClient` (the live HTTP API) commit for real. They must clean up explicitly with the `cleanup_resumes`, `cleanup_job_descriptions` and `cleanup_users` fixtures in `tests/conftest.py`.

### Frontend

Run from `frontend/`:

```bash
npx tsc -b          # type-check
npm run lint        # ESLint
npm run build       # tsc -b && vite build
npm run test:e2e    # Playwright suite in frontend/e2e/
```

The Playwright config does not start any servers. Before `npm run test:e2e`, the backend (with PostgreSQL reachable) must be running on `http://localhost:8000` and the frontend on `http://localhost:5173`. Either start both manually (`uvicorn app.main:app` and `npm run dev`) or run the whole stack with `docker compose up -d`. If Playwright's browser is not installed yet, run `npx playwright install chromium` first.

The E2E tests register throwaway `e2e-*@example.com` users and do not delete them, so run them against a development database, never one with real data.

## Database migrations

Run from `backend/`:

```bash
alembic revision --autogenerate -m "short imperative message"
# review the generated file in alembic/versions/ before applying it
alembic upgrade head
alembic current     # confirm the new revision is head
```

- `alembic.ini` deliberately has no `sqlalchemy.url`. `alembic/env.py` builds it at runtime from `app.core.config.Settings`, so database credentials are never checked in. A missing or wrong `backend/.env` makes the migration fail at startup.
- Autogenerate is a starting point. Before applying a migration, check for an empty `upgrade()`/`downgrade()`, unintended dropped columns or tables, and new `NOT NULL` columns on tables that may already have rows.
- If autogenerate detects nothing, check that the model is imported in `app/models/__init__.py`. `alembic/env.py` imports `app.models` to register every table on the metadata.
- Never edit a migration that has already been applied to a shared database. Create a new one instead.
- `alembic check` reports model changes that have no matching migration. CI runs it on every push and pull request.
- The backend Docker image runs `alembic upgrade head` on every container start, so committed migrations are applied automatically there.

## Backend architecture

Dependencies flow one way only. Each layer calls only the layer below it:

```
app/api/*.py        FastAPI routers: HTTP concerns only (status codes, request/response
                    shapes). Auth via Depends(get_current_user); DB via Depends(get_db).
app/services/*.py   Business logic, persistence (the *_repository.py files), parsers, matchers.
app/models/*.py     SQLAlchemy ORM models.
app/schemas/*.py    Pydantic request/response models. No logic.
app/core/*.py       Cross-cutting: config, database engine/session, JWT + password hashing.
```

- `app/main.py` sets up CORS and mounts `api_router` from `app/api/router.py` (prefix `/api`), which includes each resource router: `health`, `auth`, `resume`, `job_description` and `analysis`.
- `app/core/config.py`'s `Settings` (pydantic-settings, loads `backend/.env`) is the single source of configuration. Access it with the cached `get_settings()`, never by reading environment variables directly. `db_password` and `jwt_secret_key` are `SecretStr` so they never leak into logs, tracebacks or `repr()`.
- `app/core/database.py` defines the engine, the session factory and the declarative `Base`. `get_db()` is the request-scoped session dependency.
- ORM models compose `UUIDPrimaryKeyMixin` and `TimestampMixin`/`CreatedAtMixin` from `app/models/mixins.py` instead of redeclaring `id`/`created_at`/`updated_at`.
- `app/core/security.py` holds the pure crypto (Argon2id password hashing, HS256 JWTs) and touches no database. `app/services/auth_service.py` holds registration and authentication. `app/api/deps.py:get_current_user` resolves the `User` from the `Authorization: Bearer` header.

### Matching pipeline

- `resume_parser.py` and `job_description_parser.py` extract structured data (skills, education, experience, certifications, languages) from raw text.
- `resume_matcher.py` computes a deterministic, fully explainable match: a skill alias table (`SKILL_ALIASES`), degree-level and years-of-experience regexes, and fixed per-dimension `WEIGHTS`. A dimension the job description doesn't mention gets `NEUTRAL_SCORE` rather than a penalty or reward.
- `semantic_matcher.py` adds an embedding layer (sentence-transformers, cosine similarity against `SEMANTIC_SIMILARITY_THRESHOLD`). The model is loaded at most once per process and cached; `app/main.py` preloads it in a background thread at startup.
- The two are combined 70% deterministic / 30% semantic (`DETERMINISTIC_WEIGHT` / `SEMANTIC_WEIGHT` in `resume_matcher.py`) into `combined_match_score`. The semantic layer only reads parser output; it never modifies the deterministic result.
- A match is persisted as a `ResumeAnalysis` (via `analysis_repository.py`) only when both `resume_id` and `job_description_id` are given and owned by the caller. Standalone matches without ids are not stored.

## Frontend structure

- `src/services/*.ts`: one module per backend resource (`authService`, `resumeService`, `jobDescriptionService`, `matchService`, `analysisService`, `healthService`), built on the shared `apiGet` / `apiPostJson` / `apiPostForm` helpers in `services/api.ts`. These attach the bearer token to every request, and a 401 on an authenticated request clears the stored token.
- `src/context/AuthContext.tsx`: `AuthProvider`, the single source of auth state, read through `useAuth()`.
- `src/components/AuthGate.tsx`: wraps the app (`App.tsx`) and shows the login/register form until the user is authenticated.
- `src/pages/`: `HomePage` (upload, parse, match) and `DashboardPage` (analysis history).
- `src/components/dashboard/`: match results view (score overview, per-dimension analysis, semantic matches, recommendations).
- `src/components/history/`: analysis history list and details.
- `src/components/ui/`: generic presentational primitives (Card, Chip, Spinner, etc.). `src/components/layout/`: page chrome (header, navigation).
- The API base URL comes from `VITE_API_BASE_URL` (see `frontend/.env.example`) and is baked in at build time.

## Contribution conventions

### Adding an endpoint

Use `app/api/resume.py` together with `app/services/resume_repository.py` as the reference implementation. A new endpoint has four pieces, in dependency order:

1. **Schema** in `app/schemas/<resource>.py`: Pydantic models only.
2. **Exception**: one specific class per failure the router must distinguish (e.g. `ResumeNotFoundError`, `InvalidPDFError`, `EmptyPDFTextError`), defined in the service module that raises it. Never raise a bare `Exception`/`ValueError` across the service/API boundary for a case the router needs to handle.
3. **Service function** in `app/services/`: business logic and persistence. It never imports from `app/api/` and never raises `HTTPException`.
4. **Router endpoint** in `app/api/<resource>.py`: depends on `get_current_user` (for user-owned data) and `get_db`, calls the service, and translates each specific exception to its HTTP status. Like the existing routers, it also keeps a generic `except Exception` fallback for unexpected errors. A new router file must be included in `app/api/router.py`.

### Ownership

- Ownership always comes from `current_user.id` (the verified JWT subject), never from an id in the request body, path or query.
- A resource that exists but belongs to another user returns the same 404 as a nonexistent one, so ownership can't be probed by id. See `get_or_create_resume_for_parse` in `resume_repository.py`.
- `Resume` and `JobDescription` carry `user_id`. `ResumeAnalysis` deliberately has no `user_id` column; its owner is `analysis.resume.user_id`.

### Database changes

Every model change needs a matching Alembic migration in the same change (see [Database migrations](#database-migrations)). There is no `Base.metadata.create_all()` anywhere; migrations are the only source of schema changes.

### Style

- The backend has no linter or formatter configured. Match the existing style of the file you're editing. The frontend uses ESLint (`npm run lint`).
- Comments and docstrings explain *why* a decision was made (often referencing the project phase that introduced it, e.g. "Phase 10A"), not what the code does.
- Never commit `.env` files or secrets. Only the `.env.example` / `.env.prod.example` templates are tracked.
