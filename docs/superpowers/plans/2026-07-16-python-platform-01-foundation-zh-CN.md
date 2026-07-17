# Python 平台基础实施计划

> **面向智能体执行者：** 必须使用 `superpowers:subagent-driven-development`（推荐）或 `superpowers:executing-plans`，逐项执行本计划。步骤使用复选框（`- [ ]`）语法跟踪。

**目标：** 建立可启动的 FastAPI 后端、React 前端、认证、统一 HTTP/SSE 合同、异步数据库和 Transactional Outbox 基线。

**架构：** FastAPI 使用 application factory 和依赖注入；React 通过 OpenAPI generated types 调用 API。PostgreSQL 保存用户、刷新令牌、任务和 Outbox，所有后续模块建立在同一错误、身份和事务边界之上。

**技术栈：** Python 3.13、FastAPI、Pydantic v2、SQLAlchemy 2 async、Alembic、PostgreSQL、PyJWT、pwdlib、React 18、TypeScript、Vite、React hooks and Context、React Router、Tailwind CSS、lucide-react、pytest、Vitest、Playwright。

**总计划：** [Python 简历分析与模拟面试平台](./2026-07-16-python-resume-interview-platform-zh-CN.md)

**前置依赖：** 无。

**产出：** 后端/前端工程、认证、ProblemDetail、SSE 合同、数据库会话、基础 schema、任务表和 Outbox。

## 全局约束

本计划继承总计划的全部 全局约束。

---

### 任务 1：搭建 FastAPI 与 React 工作区

**文件：**
- 新建： `python-backend/pyproject.toml`
- 新建： `python-backend/src/interview_guide/__init__.py`
- 新建： `python-backend/src/interview_guide/main.py`
- 新建： `python-backend/src/interview_guide/api/router.py`
- 新建： `python-backend/src/interview_guide/core/config.py`
- 新建： `python-backend/src/interview_guide/core/lifespan.py`
- 新建： `python-backend/tests/unit/test_app_bootstrap.py`
- 新建： `python-backend/.env.example`
- 新建： `frontend/package.json`
- 新建： `frontend/pnpm-lock.yaml`
- 新建： `frontend/index.html`
- 新建： `frontend/tsconfig.json`
- 新建： `frontend/tsconfig.app.json`
- 新建： `frontend/src/vite-env.d.ts`
- 新建： `frontend/src/main.tsx`
- 新建： `frontend/src/App.tsx`
- 新建： `frontend/src/constants/routes.ts`
- 新建： `frontend/src/pages/HomePage.tsx`
- 新建： `frontend/src/api/client.ts`
- 新建： `frontend/src/types/index.ts`
- 新建： `frontend/src/hooks/useAuth.ts`
- 新建： `frontend/vite.config.ts`
- 新建： `frontend/src/__tests__/app.spec.ts`
- 修改： `.gitignore`

**接口：**
- 产出： `create_app(settings: Settings | None = None) -> FastAPI`.
- 产出：React 应用根节点、路由和类型化 API 基础客户端。

- [ ] **步骤 1：编写失败的后端启动测试**

```python
from fastapi.testclient import TestClient
from interview_guide.main import create_app


def test_liveness_endpoint() -> None:
    with TestClient(create_app()) as client:
        response = client.get("/health/live")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

- [ ] **步骤 2：编写失败的 React 启动测试**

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

- [ ] **步骤 3：安装锁定依赖并确认失败**

后端依赖包括 FastAPI、Uvicorn、Pydantic、pydantic-settings、SQLAlchemy asyncio、asyncpg、Alembic、psycopg、Celery、redis、LangChain、LangGraph、pgvector、boto3、cryptography、PyJWT、支持 Argon2 的 pwdlib、PyMuPDF、python-docx、ReportLab、python-multipart、sse-starlette、structlog 和 orjson。开发依赖包括 pytest、pytest-asyncio、HTTPX、Ruff、mypy 和 Testcontainers。使用有边界的兼容版本范围并提交 `uv.lock`。

前端依赖包括 React 18、React Router、Tailwind CSS、lucide-react，以及仅用于普通 JSON 请求的 Axios；流式请求使用原生 Fetch。开发依赖包括 TypeScript、Vite、Vitest、React Testing Library、jsdom、Playwright、ESLint 和 Prettier。目录结构参考 Snailclimb/interview-guide 的 `frontend/src/api`、`types`、`pages`、`components`、`hooks` 和 `constants`。提交 `pnpm-lock.yaml`。

运行：

```bash
cd python-backend && uv sync && uv run pytest tests/unit/test_app_bootstrap.py -v
cd ../frontend && pnpm install && pnpm run test:unit -- --run
```

预期：两个测试都失败，因为应用根节点尚未实现。

- [ ] **步骤 4：实现应用工厂**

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

将 Vite 的 `/api` 和 `/health` 代理配置到 `http://localhost:8080`。所有 API 基础 URL 的访问都集中在 `frontend/src/api/client.ts`。

- [ ] **步骤 5：运行启动质量门禁**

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

预期：每条命令都以状态码 0 退出。

- [ ] **步骤 6：提交工作区基础**

```bash
git add .gitignore python-backend frontend
git commit -m "feat: scaffold FastAPI and React platform"
```

---

### 任务 2：实现认证与请求上下文

**文件：**
- 新建： `python-backend/src/interview_guide/modules/auth/models.py`
- 新建： `python-backend/src/interview_guide/modules/auth/schemas.py`
- 新建： `python-backend/src/interview_guide/modules/auth/repository.py`
- 新建： `python-backend/src/interview_guide/modules/auth/service.py`
- 新建： `python-backend/src/interview_guide/modules/auth/router.py`
- 新建： `python-backend/src/interview_guide/modules/auth/dependencies.py`
- 新建： `python-backend/src/interview_guide/core/security.py`
- 新建： `python-backend/src/interview_guide/core/request_context.py`
- 新建： `python-backend/tests/api/test_auth.py`
- 新建： `frontend/src/api/auth.ts`
- 新建： `frontend/src/hooks/useAuth.ts`
- 新建： `frontend/src/types/auth.ts`
- 新建： `frontend/src/pages/LoginPage.tsx`
- 新建： `frontend/src/pages/RegisterPage.tsx`
- 新建： `frontend/src/hooks/__tests__/useAuth.spec.ts`
- 修改： `python-backend/src/interview_guide/api/router.py`
- 修改： `frontend/src/constants/routes.ts`

**接口：**
- 产出： `CurrentUser` dependency and `require_user() -> User`.
- 产出： `/api/auth/register`, `/login`, `/refresh`, `/logout`, `/me`.
- 产出：React `AuthContext` 和 `useAuth()` hook，包含内存访问令牌与刷新 Cookie 流程。

- [ ] **步骤 1：编写失败的认证 API 测试**

覆盖 Argon2 密码哈希、重复邮箱返回 409、无效登录返回 401、短期访问令牌、存放于 `HttpOnly; Secure; SameSite=Lax` Cookie 中的轮换刷新令牌、退出吊销以及 `/me` 所有权。

```python
def test_login_sets_refresh_cookie(client: TestClient, registered_user: User) -> None:
    response = client.post("/api/auth/login", json={"email": registered_user.email, "password": "correct-horse"})
    assert response.status_code == 200
    assert response.json()["access_token"]
    assert "HttpOnly" in response.headers["set-cookie"]
```

- [ ] **步骤 2：编写失败的前端认证 hook 测试**

```ts
it('refreshes once after a 401 and retries the original request', async () => {
  const auth = renderUseAuth()
  await auth.login('user@example.com', 'correct-horse')
  expect(auth.user?.email).toBe('user@example.com')
})
```

- [ ] **步骤 3：运行测试并确认路由/hook 缺失**

```bash
cd python-backend && uv run pytest tests/api/test_auth.py -v
cd ../frontend && pnpm run test:unit -- --run src/hooks/__tests__/useAuth.spec.ts
```

预期：出现 404 或导入失败。

- [ ] **步骤 4：实现令牌与所有权基础**

```python
@dataclass(frozen=True)
class CurrentUser:
    id: UUID
    email: str


async def require_user(credentials: HTTPAuthorizationCredentials = Depends(bearer)) -> CurrentUser:
    claims = decode_access_token(credentials.credentials)
    return CurrentUser(id=UUID(claims["sub"]), email=claims["email"])
```

每个刷新令牌只存储其哈希、令牌族 ID、过期时间和吊销时间戳。添加请求中间件以接收或创建 `request_id`，将其绑定到 structlog 上下文并返回 `X-Request-ID`。

- [ ] **步骤 5：实现 React 认证流程**

访问令牌只保存在 `AuthContext` 内存中。应用启动时携带凭据调用刷新接口，安装单次重试拦截器，并使用 React Router 守卫保护已认证路由。绝不把令牌写入 localStorage。

- [ ] **步骤 6：验证认证功能**

```bash
cd python-backend && uv run pytest tests/api/test_auth.py -v
cd ../frontend && pnpm run typecheck && pnpm run test:unit -- --run src/hooks src/api
```

预期：通过。

- [ ] **步骤 7：提交认证功能**

```bash
git add python-backend/src/interview_guide/modules/auth python-backend/src/interview_guide/core python-backend/tests/api frontend/src/api frontend/src/hooks frontend/src/types frontend/src/pages frontend/src/constants
git commit -m "feat: add secure user authentication"
```

---

### 任务 3：建立 HTTP、ProblemDetail、OpenAPI 与 SSE 合同

**文件：**
- 新建： `python-backend/src/interview_guide/core/errors.py`
- 新建： `python-backend/src/interview_guide/core/problem.py`
- 新建： `python-backend/src/interview_guide/core/sse.py`
- 新建： `python-backend/tests/contract/test_problem_detail.py`
- 新建： `python-backend/tests/contract/test_sse_contract.py`
- 新建： `python-backend/tests/contract/test_openapi.py`
- 新建： `python-backend/tests/contract/fixtures/sse_events.json`
- 新建： `python-backend/scripts/export_openapi.py`
- 新建： `frontend/openapi.json`
- 新建： `frontend/src/api/generated.ts`
- 新建： `frontend/src/api/sse.ts`
- 新建： `frontend/src/api/__tests__/sse.spec.ts`
- 修改： `python-backend/src/interview_guide/main.py`
- 修改： `frontend/package.json`

**接口：**
- 产出： `ProblemDetail`, `DomainError`, `install_exception_handlers(app)`.
- 产出： `SseEnvelope` and `encode_sse(event) -> str`.
- 产出：生成的 TypeScript API 类型和 `consumeSse(response, onEvent, signal)`。

- [ ] **步骤 1：编写失败的 ProblemDetail 测试**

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

- [ ] **步骤 2：编写失败的共享 SSE fixture 测试**

Fixture 事件必须覆盖 `metadata`、`content`、`citation`、`progress`、`done` 和 `error`，包括 Unicode、转义换行符与分块边界。Python 测试逐字节编码 fixture；TypeScript 测试则以任意网络分块方式输入相同字节。

- [ ] **步骤 3：实现错误与 SSE 类型**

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

将 Pydantic 校验映射为 422、认证失败映射为 401、授权失败映射为 403、未找到映射为 404、冲突映射为 409、限流映射为 429，未预期错误映射为不含堆栈跟踪的 500。

- [ ] **步骤 4：生成并验证前端类型**

将 `openapi-typescript` 添加为前端开发依赖。`python-backend/scripts/export_openapi.py` 导入 `create_app()`，把 `app.openapi()` 序列化为经过排序的 UTF-8 `frontend/openapi.json`；schema 无法生成时以非零状态退出。添加 `api:generate` 和 `api:check` 脚本；`api:generate` 运行导出器以及 `openapi-typescript openapi.json -o src/api/generated.ts`，`api:check` 重新生成两个文件，并在结果与已提交内容不同时失败。

```bash
cd python-backend && uv run pytest tests/contract -v
cd ../frontend && pnpm run api:generate && pnpm run test:unit -- --run src/api
```

预期：所有测试通过，且生成的类型可以编译。

- [ ] **步骤 5：提交 API 合同**

```bash
git add python-backend/src/interview_guide/core python-backend/scripts/export_openapi.py python-backend/tests/contract frontend/openapi.json frontend/src/api frontend/package.json frontend/pnpm-lock.yaml
git commit -m "feat: define typed HTTP and SSE contracts"
```

---

### 任务 4：建立异步数据库、Alembic、Job 与 Outbox 基线

**文件：**
- 新建： `python-backend/src/interview_guide/infrastructure/db/base.py`
- 新建： `python-backend/src/interview_guide/infrastructure/db/session.py`
- 新建： `python-backend/src/interview_guide/infrastructure/db/types.py`
- 新建： `python-backend/src/interview_guide/infrastructure/tasks/models.py`
- 新建： `python-backend/src/interview_guide/infrastructure/tasks/outbox_repository.py`
- 新建： `python-backend/alembic.ini`
- 新建： `python-backend/alembic/env.py`
- 新建： `python-backend/alembic/versions/0001_platform_baseline.py`
- 新建： `python-backend/tests/integration/test_database_baseline.py`
- 新建： `python-backend/tests/integration/test_outbox_transaction.py`
- 新建： `docker-compose.dev.yml`

**接口：**
- 产出： `async_session_factory`, `get_db_session()`, `transaction()`.
- 产出： `Job`, `OutboxMessage`, `OutboxRepository.add(topic, payload, idempotency_key)`.

- [ ] **步骤 1：编写失败的数据库与 Outbox 测试**

测试必须验证会话相互独立、事务回滚、pgvector 扩展、所有基线表、Outbox 幂等键唯一性，以及业务行和 Outbox 行的原子回滚。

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

- [ ] **步骤 2：启动一次性基础设施并确认失败**

```bash
docker compose -f docker-compose.dev.yml up -d postgres redis rustfs
cd python-backend && uv run pytest tests/integration/test_database_baseline.py tests/integration/test_outbox_transaction.py -v
```

预期：失败，因为迁移和会话辅助器尚不存在。

- [ ] **步骤 3：实现会话与事务辅助器**

使用 `create_async_engine(pool_pre_ping=True)`、`async_sessionmaker(expire_on_commit=False)`，以及成功时提交、异常时回滚的异步上下文管理器。Repository 永不在内部提交。

- [ ] **步骤 4：实现显式基线迁移**

创建 `pgcrypto` 和 `vector` 扩展，以及 `users`、`refresh_tokens`、`jobs` 和 `outbox_messages` 表。为 `(job_type, entity_id, version)` 和 `outbox_messages.idempotency_key` 添加唯一约束，并为待处理任务与未发布 Outbox 记录添加索引。迁移降级只删除本次迁移创建的对象。

- [ ] **步骤 5：验证升级、降级与回滚**

```bash
cd python-backend
uv run alembic upgrade head
uv run pytest tests/integration/test_database_baseline.py tests/integration/test_outbox_transaction.py -v
uv run alembic downgrade base
uv run alembic upgrade head
uv run alembic check
```

预期：每条命令都以状态码 0 退出。

- [ ] **步骤 6：提交持久化基线**

```bash
git add docker-compose.dev.yml python-backend/alembic.ini python-backend/alembic python-backend/src/interview_guide/infrastructure python-backend/tests/integration
git commit -m "feat: add PostgreSQL and transactional outbox baseline"
```
