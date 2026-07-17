# Python Platform Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 建立可启动的 FastAPI 后端、React 前端、认证、统一 HTTP/SSE 合同、异步数据库和 Transactional Outbox 基线。

**Architecture:** FastAPI 使用 application factory 和依赖注入；React 通过 OpenAPI generated types 调用 API。PostgreSQL 保存用户、刷新令牌、任务和 Outbox，所有后续模块建立在同一错误、身份和事务边界之上。

**Tech Stack:** Python 3.13、FastAPI、Pydantic v2、SQLAlchemy 2 async、Alembic、PostgreSQL、PyJWT、pwdlib、React 18、TypeScript、Vite、React hooks and Context、React Router、Tailwind CSS、lucide-react、pytest、Vitest、Playwright。

**Master Plan:** [Python Resume Analysis and Mock Interview Platform](./2026-07-16-python-resume-interview-platform.md)

**Depends on:** 无。

**Produces:** 后端/前端工程、认证、ProblemDetail、SSE 合同、数据库会话、基础 schema、任务表和 Outbox。

## Global Constraints

本计划继承总计划的全部 Global Constraints。

---

### Task 1: Scaffold FastAPI and React Workspaces

**Files:**
- Create: `python-backend/pyproject.toml`
- Create: `python-backend/src/interview_guide/__init__.py`
- Create: `python-backend/src/interview_guide/main.py`
- Create: `python-backend/src/interview_guide/api/router.py`
- Create: `python-backend/src/interview_guide/core/config.py`
- Create: `python-backend/src/interview_guide/core/lifespan.py`
- Create: `python-backend/tests/unit/test_app_bootstrap.py`
- Create: `python-backend/.env.example`
- Create: `frontend/package.json`
- Create: `frontend/pnpm-lock.yaml`
- Create: `frontend/index.html`
- Create: `frontend/tsconfig.json`
- Create: `frontend/tsconfig.app.json`
- Create: `frontend/src/vite-env.d.ts`
- Create: `frontend/src/main.tsx`
- Create: `frontend/src/App.tsx`
- Create: `frontend/src/constants/routes.ts`
- Create: `frontend/src/pages/HomePage.tsx`
- Create: `frontend/src/api/client.ts`
- Create: `frontend/src/types/index.ts`
- Create: `frontend/src/hooks/useAuth.ts`
- Create: `frontend/vite.config.ts`
- Create: `frontend/src/__tests__/app.spec.ts`
- Modify: `.gitignore`

**Interfaces:**
- Produces: `create_app(settings: Settings | None = None) -> FastAPI`.
- Produces: React application root, router and typed API base client.

- [ ] **Step 1: Write failing backend bootstrap test**

```python
from fastapi.testclient import TestClient
from interview_guide.main import create_app


def test_liveness_endpoint() -> None:
    with TestClient(create_app()) as client:
        response = client.get("/health/live")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

- [ ] **Step 2: Write failing React bootstrap test**

```ts
import { render, screen } from '@testing-library/react'
import { MemoryRouter } from 'react-router-dom'
import App from '../App'

it('renders the platform shell', () => {
  render(
    <MemoryRouter>
      <App />
    </MemoryRouter>,
  )
  expect(screen.getByText('简历分析与模拟面试')).toBeInTheDocument()
})
```

- [ ] **Step 3: Install locked dependencies and confirm failures**

Backend dependencies include FastAPI, Uvicorn, Pydantic, pydantic-settings, SQLAlchemy asyncio, asyncpg, Alembic, psycopg, Celery, redis, LangChain, LangGraph, pgvector, boto3, cryptography, PyJWT, pwdlib with Argon2, PyMuPDF, python-docx, ReportLab, python-multipart, sse-starlette, structlog and orjson. Development dependencies include pytest, pytest-asyncio, HTTPX, Ruff, mypy and Testcontainers. Use bounded compatible ranges and commit `uv.lock`.

Frontend dependencies include React 18, React Router, Tailwind CSS, lucide-react and Axios only for ordinary JSON requests; stream requests use native Fetch. Development dependencies include TypeScript, Vite, Vitest, React Testing Library, jsdom, Playwright, ESLint and Prettier. Follow Snailclimb/interview-guide's `frontend/src/api`, `types`, `pages`, `components`, `hooks` and `constants` layout. Commit `pnpm-lock.yaml`.

Run:

```bash
cd python-backend && uv sync && uv run pytest tests/unit/test_app_bootstrap.py -v
cd ../frontend && pnpm install && pnpm run test:unit -- --run
```

Expected: both tests fail because the application roots are not implemented.

- [ ] **Step 4: Implement application factories**

```python
def create_app(settings: Settings | None = None) -> FastAPI:
    resolved = settings or get_settings()
    app = FastAPI(title=resolved.app_name, lifespan=build_lifespan(resolved))
    app.state.settings = resolved
    app.include_router(api_router)

    @app.get("/health/live")
    async def live() -> dict[str, str]:
        return {"status": "ok"}

    return app
```

Configure Vite `/api` and `/health` proxies to `http://localhost:8080`. Keep all API base URL access inside `frontend/src/api/client.ts`.

- [ ] **Step 5: Run bootstrap quality gates**

```bash
cd python-backend
uv run pytest tests/unit/test_app_bootstrap.py -v
uv run ruff check src tests
uv run mypy src

cd ../frontend
pnpm run typecheck
pnpm run test:unit -- --run
pnpm run build
```

Expected: every command exits 0.

- [ ] **Step 6: Commit workspace foundation**

```bash
git add .gitignore python-backend frontend
git commit -m "feat: scaffold FastAPI and React platform"
```

---

### Task 2: Implement Authentication and Request Context

**Files:**
- Create: `python-backend/src/interview_guide/modules/auth/models.py`
- Create: `python-backend/src/interview_guide/modules/auth/schemas.py`
- Create: `python-backend/src/interview_guide/modules/auth/repository.py`
- Create: `python-backend/src/interview_guide/modules/auth/service.py`
- Create: `python-backend/src/interview_guide/modules/auth/router.py`
- Create: `python-backend/src/interview_guide/modules/auth/dependencies.py`
- Create: `python-backend/src/interview_guide/core/security.py`
- Create: `python-backend/src/interview_guide/core/request_context.py`
- Create: `python-backend/tests/api/test_auth.py`
- Create: `frontend/src/api/auth.ts`
- Create: `frontend/src/hooks/useAuth.ts`
- Create: `frontend/src/types/auth.ts`
- Create: `frontend/src/pages/LoginPage.tsx`
- Create: `frontend/src/pages/RegisterPage.tsx`
- Create: `frontend/src/hooks/__tests__/useAuth.spec.ts`
- Modify: `python-backend/src/interview_guide/api/router.py`
- Modify: `frontend/src/constants/routes.ts`

**Interfaces:**
- Produces: `CurrentUser` dependency and `require_user() -> User`.
- Produces: `/api/auth/register`, `/login`, `/refresh`, `/logout`, `/me`.
- Produces: React `AuthContext` and `useAuth()` hook with in-memory access token and refresh-cookie flow.

- [ ] **Step 1: Write failing auth API tests**

Cover Argon2 password hashing, duplicate email 409, invalid login 401, short-lived access token, rotating refresh token in `HttpOnly; Secure; SameSite=Lax` cookie, logout revocation and `/me` ownership.

```python
def test_login_sets_refresh_cookie(client: TestClient, registered_user: User) -> None:
    response = client.post("/api/auth/login", json={"email": registered_user.email, "password": "correct-horse"})
    assert response.status_code == 200
    assert response.json()["access_token"]
    assert "HttpOnly" in response.headers["set-cookie"]
```

- [ ] **Step 2: Write failing frontend auth hook test**

```ts
it('refreshes once after a 401 and retries the original request', async () => {
  const auth = renderUseAuth()
  await auth.login('user@example.com', 'correct-horse')
  expect(auth.user?.email).toBe('user@example.com')
})
```

- [ ] **Step 3: Run tests and confirm missing routes/hooks**

```bash
cd python-backend && uv run pytest tests/api/test_auth.py -v
cd ../frontend && pnpm run test:unit -- --run src/hooks/__tests__/useAuth.spec.ts
```

Expected: 404/import failures.

- [ ] **Step 4: Implement token and ownership foundations**

```python
@dataclass(frozen=True)
class CurrentUser:
    id: UUID
    email: str


async def require_user(credentials: HTTPAuthorizationCredentials = Depends(bearer)) -> CurrentUser:
    claims = decode_access_token(credentials.credentials)
    return CurrentUser(id=UUID(claims["sub"]), email=claims["email"])
```

Store only a hash of each refresh token with family ID, expiry and revocation timestamp. Add request middleware that accepts or creates `request_id`, binds it to structlog context and returns `X-Request-ID`.

- [ ] **Step 5: Implement React authentication flow**

Keep access tokens only in `AuthContext` memory. On application boot call refresh with credentials included, install a single retry interceptor, and protect authenticated routes with a React Router guard. Never write tokens to localStorage.

- [ ] **Step 6: Verify authentication**

```bash
cd python-backend && uv run pytest tests/api/test_auth.py -v
cd ../frontend && pnpm run typecheck && pnpm run test:unit -- --run src/hooks src/api
```

Expected: PASS.

- [ ] **Step 7: Commit authentication**

```bash
git add python-backend/src/interview_guide/modules/auth python-backend/src/interview_guide/core python-backend/tests/api frontend/src/api frontend/src/hooks frontend/src/types frontend/src/pages frontend/src/constants
git commit -m "feat: add secure user authentication"
```

---

### Task 3: Establish HTTP, ProblemDetail, OpenAPI and SSE Contracts

**Files:**
- Create: `python-backend/src/interview_guide/core/errors.py`
- Create: `python-backend/src/interview_guide/core/problem.py`
- Create: `python-backend/src/interview_guide/core/sse.py`
- Create: `python-backend/tests/contract/test_problem_detail.py`
- Create: `python-backend/tests/contract/test_sse_contract.py`
- Create: `python-backend/tests/contract/test_openapi.py`
- Create: `python-backend/tests/contract/fixtures/sse_events.json`
- Create: `python-backend/scripts/export_openapi.py`
- Create: `frontend/openapi.json`
- Create: `frontend/src/api/generated.ts`
- Create: `frontend/src/api/sse.ts`
- Create: `frontend/src/api/__tests__/sse.spec.ts`
- Modify: `python-backend/src/interview_guide/main.py`
- Modify: `frontend/package.json`

**Interfaces:**
- Produces: `ProblemDetail`, `DomainError`, `install_exception_handlers(app)`.
- Produces: `SseEnvelope` and `encode_sse(event) -> str`.
- Produces: generated TypeScript API types and `consumeSse(response, onEvent, signal)`.

- [ ] **Step 1: Write failing ProblemDetail tests**

```python
def test_domain_error_uses_http_status_and_request_id(client: TestClient) -> None:
    response = client.get("/__test__/missing", headers={"X-Request-ID": "req_test"})
    assert response.status_code == 404
    assert response.json() == {
        "code": "RESOURCE_NOT_FOUND",
        "title": "Resource not found",
        "detail": "The requested resource does not exist.",
        "request_id": "req_test",
    }
```

- [ ] **Step 2: Write failing shared SSE fixture tests**

Fixture events must cover `metadata`, `content`, `citation`, `progress`, `done` and `error`, including Unicode, escaped newlines and chunk boundaries. Python tests encode fixtures byte-for-byte; TypeScript tests feed the same bytes in arbitrary network chunks.

- [ ] **Step 3: Implement error and SSE types**

```python
class ProblemDetail(BaseModel):
    code: str
    title: str
    detail: str
    request_id: str


class SseEnvelope(BaseModel):
    event_id: str
    request_id: str
    type: Literal["metadata", "content", "citation", "progress", "done", "error"]
    data: dict[str, Any]
```

Map Pydantic validation to 422, authentication to 401, authorization to 403, not found to 404, conflict to 409, rate limit to 429 and unexpected errors to 500 without stack traces.

- [ ] **Step 4: Generate and verify frontend types**

Add `openapi-typescript` as a frontend development dependency. `python-backend/scripts/export_openapi.py` imports `create_app()`, serializes `app.openapi()` to sorted UTF-8 `frontend/openapi.json`, and exits non-zero when the schema cannot be generated. Add scripts `api:generate` and `api:check`; `api:generate` runs the exporter and `openapi-typescript openapi.json -o src/api/generated.ts`, while `api:check` regenerates both files and fails when the committed outputs differ.

```bash
cd python-backend && uv run pytest tests/contract -v
cd ../frontend && pnpm run api:generate && pnpm run test:unit -- --run src/api
```

Expected: all tests pass and generated types compile.

- [ ] **Step 5: Commit API contracts**

```bash
git add python-backend/src/interview_guide/core python-backend/scripts/export_openapi.py python-backend/tests/contract frontend/openapi.json frontend/src/api frontend/package.json frontend/pnpm-lock.yaml
git commit -m "feat: define typed HTTP and SSE contracts"
```

---

### Task 4: Establish Async Database, Alembic, Job and Outbox Baseline

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/db/base.py`
- Create: `python-backend/src/interview_guide/infrastructure/db/session.py`
- Create: `python-backend/src/interview_guide/infrastructure/db/types.py`
- Create: `python-backend/src/interview_guide/infrastructure/tasks/models.py`
- Create: `python-backend/src/interview_guide/infrastructure/tasks/outbox_repository.py`
- Create: `python-backend/alembic.ini`
- Create: `python-backend/alembic/env.py`
- Create: `python-backend/alembic/versions/0001_platform_baseline.py`
- Create: `python-backend/tests/integration/test_database_baseline.py`
- Create: `python-backend/tests/integration/test_outbox_transaction.py`
- Create: `docker-compose.dev.yml`

**Interfaces:**
- Produces: `async_session_factory`, `get_db_session()`, `transaction()`.
- Produces: `Job`, `OutboxMessage`, `OutboxRepository.add(topic, payload, idempotency_key)`.

- [ ] **Step 1: Write failing database and Outbox tests**

Tests must verify distinct sessions, rollback, pgvector extension, all baseline tables, unique Outbox idempotency key and atomic rollback of business row plus Outbox row.

```python
@pytest.mark.asyncio
async def test_business_state_and_outbox_commit_together(session: AsyncSession) -> None:
    async with transaction(session):
        job = Job(job_type="TEST", entity_id=uuid4(), version=1)
        session.add(job)
        await OutboxRepository(session).add("test.run", {"job_id": str(job.id)}, f"test:{job.id}")
    assert await count_rows(session, Job) == 1
    assert await count_rows(session, OutboxMessage) == 1
```

- [ ] **Step 2: Start disposable infrastructure and confirm failures**

```bash
docker compose -f docker-compose.dev.yml up -d postgres redis rustfs
cd python-backend && uv run pytest tests/integration/test_database_baseline.py tests/integration/test_outbox_transaction.py -v
```

Expected: FAIL because migrations and session helpers are missing.

- [ ] **Step 3: Implement sessions and transaction helper**

Use `create_async_engine(pool_pre_ping=True)`, `async_sessionmaker(expire_on_commit=False)` and an async context manager that commits on success and rolls back on exception. Repositories never commit internally.

- [ ] **Step 4: Implement explicit baseline migration**

Create `pgcrypto` and `vector` extensions plus `users`, `refresh_tokens`, `jobs` and `outbox_messages`. Add unique `(job_type, entity_id, version)` and unique `outbox_messages.idempotency_key`. Include indexes for pending jobs and unpublished Outbox records. Migration downgrade removes only objects created by this migration.

- [ ] **Step 5: Verify upgrade, downgrade and rollback**

```bash
cd python-backend
uv run alembic upgrade head
uv run pytest tests/integration/test_database_baseline.py tests/integration/test_outbox_transaction.py -v
uv run alembic downgrade base
uv run alembic upgrade head
uv run alembic check
```

Expected: every command exits 0.

- [ ] **Step 6: Commit persistence baseline**

```bash
git add docker-compose.dev.yml python-backend/alembic.ini python-backend/alembic python-backend/src/interview_guide/infrastructure python-backend/tests/integration
git commit -m "feat: add PostgreSQL and transactional outbox baseline"
```
