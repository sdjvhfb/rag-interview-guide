# Python Backend PostgreSQL + pgvector Migration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在保留现有 React 前端、PostgreSQL/pgvector、Redis 与 RustFS 的前提下，以 Python 后端逐步替换 Spring Boot 后端；使用 LangChain 统一 AI 能力、使用 LangGraph 编排有状态 AI 工作流，并保持现有 REST、SSE、数据表、Redis Stream 和错误码合同兼容。

**Architecture:** 新建 `python-backend/` 模块化单体，与 Java 后端并行运行。FastAPI 承担 HTTP/SSE，SQLAlchemy Async 承担业务持久化，LangChain 承担模型、Prompt、结构化输出和 Retriever，LangGraph 承担简历分析、知识库入库、RAG 对话、文字面试与评估工作流；PostgreSQL 是业务事实来源，现有 `vector_store` + pgvector 是唯一向量存储。迁移采用合同测试和按路由灰度切换，语音模块本期只保留稳定接口与禁用实现。

**Tech Stack:** Python 3.13、uv、FastAPI、Uvicorn、Pydantic v2、SQLAlchemy 2 Async、asyncpg、Alembic、LangChain 1.x、LangGraph 1.x、LangGraph PostgreSQL Checkpointer、pgvector-python、redis.asyncio、boto3、PyMuPDF、python-docx、ReportLab、pytest、pytest-asyncio、Testcontainers、Ruff、MyPy。

## Global Constraints

- 保留 `frontend/` React 代码和现有 API 路径；前端不因后端语言切换而修改业务调用。
- 普通接口继续返回 HTTP 200 + `Result<T>`；成功码为 `200`，业务错误码与 `app/src/main/java/interview/guide/common/exception/ErrorCode.java` 一致。
- PostgreSQL 继续保存业务数据和 1024 维向量；pgvector 距离为 COSINE，索引为 HNSW。
- 现有 `vector_store` 表和 metadata 键 `kb_id`、`kb_target_id`、`kb_vector_job_id` 必须兼容，不在首轮迁移中重建已有向量。
- Redis Stream 保持现有 key、group、consumer prefix、消息字段、最大重试 3 次、pending claim 与 ACK 语义。
- RustFS/S3 保持 bucket、storage key 和原始文件兼容。
- LLM、Embedding、S3、外部 HTTP 和耗时文档解析不得在数据库事务内执行。
- LangGraph checkpoint 只保存工作流运行状态；简历、面试、知识库和聊天业务表仍是最终事实来源。
- 语音面试不实现 ASR、TTS、音频 WebSocket 或语音评估；只交付 contracts、ports、feature flag 和禁用响应。
- 新代码使用 4 空格缩进、完整类型标注、无通配符导入；Ruff 和 MyPy 必须通过。
- 每个任务遵循红—绿—重构：先写失败测试、确认失败、写最小实现、确认通过，再提交。

---

## Scope Decomposition

本主计划按可独立验收的子系统分为七个执行波次：

1. **兼容基线与 Python 骨架**：冻结 Java 行为，建立 FastAPI、Result、异常和健康检查。
2. **数据与公共基础设施**：兼容现有表、事务、Redis、RustFS、文档解析、PDF 和限流。
3. **AI 平台**：Provider Registry、Prompt、结构化输出、Embedding、LangGraph runtime。
4. **低风险业务**：面试日程、Provider 管理、Skill/JD 解析。
5. **异步 AI 业务**：简历分析、知识库入库、pgvector 检索、RAG Chat。
6. **文字面试**：题目生成、答题、异步评估、报告导出。
7. **语音占位与切流**：禁用接口、Docker/Nginx 灰度、最终合同验证和回滚演练。

每个波次结束后必须执行该波次的集成测试；不得在前一波次失败时继续切换生产路由。

## Target File Map

```text
python-backend/
├── pyproject.toml
├── uv.lock
├── alembic.ini
├── alembic/
│   ├── env.py
│   └── versions/
├── src/interview_guide/
│   ├── main.py
│   ├── api/router.py
│   ├── core/
│   │   ├── config.py
│   │   ├── errors.py
│   │   ├── result.py
│   │   ├── logging.py
│   │   └── lifespan.py
│   ├── infrastructure/
│   │   ├── db/{base.py,session.py,types.py}
│   │   ├── llm/{provider_factory.py,prompt_loader.py,structured_output.py,graph_runtime.py}
│   │   ├── vector/{models.py,pgvector_store.py}
│   │   ├── redis/{client.py,streams.py,rate_limit.py}
│   │   ├── storage/{s3.py,documents.py}
│   │   └── export/pdf.py
│   └── modules/
│       ├── llm_provider/
│       ├── interview_schedule/
│       ├── resume/
│       ├── knowledge_base/
│       ├── interview/
│       └── voice_interview/
├── resources/
│   ├── prompts/
│   ├── skills/
│   └── fonts/
├── tests/
│   ├── contract/
│   ├── integration/
│   └── unit/
└── Dockerfile
```

## Shared Interfaces

后续任务统一依赖以下接口名称，不得在模块内部创建同义接口：

```python
class ChatModelFactory(Protocol):
    def get_chat_model(self, provider_id: str | None = None) -> BaseChatModel: ...
    def get_embedding_model(self, provider_id: str | None = None) -> Embeddings: ...
    async def reload(self) -> None: ...

class KnowledgeVectorStore(Protocol):
    async def add_pending(self, kb_id: int, job_id: str, documents: list[Document]) -> int: ...
    async def promote(self, kb_id: int, job_id: str) -> int: ...
    async def cleanup_job(self, job_id: str) -> int: ...
    async def delete_by_kb_id(self, kb_id: int) -> int: ...
    async def search(self, query: str, kb_ids: list[int], top_k: int, min_score: float) -> list[Document]: ...

class StreamTaskHandler(Protocol):
    async def should_skip(self, payload: Mapping[str, str]) -> bool: ...
    async def mark_processing(self, payload: Mapping[str, str]) -> None: ...
    async def process(self, payload: Mapping[str, str]) -> None: ...
    async def mark_completed(self, payload: Mapping[str, str]) -> None: ...
    async def mark_failed(self, payload: Mapping[str, str], error: str) -> None: ...

class VoiceAsrPort(Protocol):
    async def transcribe(self, audio: AsyncIterator[bytes]) -> AsyncIterator[str]: ...

class VoiceTtsPort(Protocol):
    async def synthesize(self, text: str) -> AsyncIterator[bytes]: ...
```

---

### Task 1: Freeze Java API and Protocol Contracts

**Files:**
- Create: `python-backend/pyproject.toml`
- Create: `python-backend/tests/contract/fixtures/error_codes.json`
- Create: `python-backend/tests/contract/fixtures/redis_streams.json`
- Create: `python-backend/tests/contract/fixtures/routes.json`
- Create: `python-backend/tests/contract/test_contract_fixtures.py`
- Create: `python-backend/scripts/extract_java_contracts.py`

**Interfaces:**
- Consumes: Java source under `app/src/main/java/interview/guide/` and frontend clients under `frontend/src/api/`.
- Produces: stable JSON fixtures used by all Python compatibility tests.

- [ ] **Step 1: Write the failing fixture test**

```python
from pathlib import Path
import json

FIXTURES = Path(__file__).parent / "fixtures"


def test_contract_fixture_counts() -> None:
    errors = json.loads((FIXTURES / "error_codes.json").read_text("utf-8"))
    streams = json.loads((FIXTURES / "redis_streams.json").read_text("utf-8"))
    routes = json.loads((FIXTURES / "routes.json").read_text("utf-8"))

    assert errors["RESUME_NOT_FOUND"] == 2001
    assert errors["KNOWLEDGE_BASE_QUERY_FAILED"] == 6004
    assert errors["PROVIDER_NOT_FOUND"] == 11001
    assert streams["resume"]["key"] == "resume:analyze:stream"
    assert streams["interview"]["key"] == "interview:evaluate:stream"
    assert streams["max_retry_count"] == 3
    assert "/api/resumes" in routes
    assert "/api/rag-chat/sessions/{sessionId}/messages/stream" in routes
```

- [ ] **Step 2: Create the minimal test project and confirm missing fixtures**

Create a minimal `pyproject.toml` with project name `interview-guide-python`, Python `>=3.13,<3.14`, a development dependency on `pytest>=8,<9`, and pytest `pythonpath = ["src"]`. Then install the test environment.

Run: `cd python-backend && uv sync && uv run pytest tests/contract/test_contract_fixtures.py -v`

Expected: FAIL because the fixture files do not exist.

- [ ] **Step 3: Implement deterministic Java contract extraction**

`extract_java_contracts.py` must parse `ErrorCode.java`, `AsyncTaskStreamConstants.java`, controller mapping annotations and frontend literal API paths. It must write sorted UTF-8 JSON and fail when duplicate error names or route strings are found.

Run: `cd python-backend && uv run python scripts/extract_java_contracts.py ..`

Expected: three fixture files are created and the command exits 0.

- [ ] **Step 4: Run the fixture test**

Run: `cd python-backend && uv run pytest tests/contract/test_contract_fixtures.py -v`

Expected: PASS.

- [ ] **Step 5: Commit the compatibility baseline**

```bash
git add python-backend/pyproject.toml python-backend/tests/contract python-backend/scripts/extract_java_contracts.py
git commit -m "test: freeze Java backend contracts"
```

---

### Task 2: Scaffold the Python Backend and Quality Gates

**Files:**
- Modify: `python-backend/pyproject.toml`
- Create: `python-backend/src/interview_guide/__init__.py`
- Create: `python-backend/src/interview_guide/main.py`
- Create: `python-backend/src/interview_guide/api/router.py`
- Create: `python-backend/src/interview_guide/core/config.py`
- Create: `python-backend/src/interview_guide/core/lifespan.py`
- Create: `python-backend/tests/unit/test_app_bootstrap.py`
- Create: `python-backend/.env.example`
- Modify: `.gitignore`

**Interfaces:**
- Consumes: environment names from root `.env.example` and `app/src/main/resources/application.yml`.
- Produces: `create_app(settings: Settings | None = None) -> FastAPI` and cached `get_settings() -> Settings`.

- [ ] **Step 1: Write the failing bootstrap test**

```python
from fastapi.testclient import TestClient
from interview_guide.main import create_app


def test_health_endpoint() -> None:
    with TestClient(create_app()) as client:
        response = client.get("/actuator/health")
    assert response.status_code == 200
    assert response.json() == {"status": "UP"}
```

- [ ] **Step 2: Expand dependency and tooling constraints**

Expand the Task 1 `pyproject.toml` with package source at `src/` and these dependency families: FastAPI, Uvicorn, Pydantic, pydantic-settings, SQLAlchemy asyncio, asyncpg, psycopg pool, Alembic, LangChain, LangGraph, langchain-openai, langgraph-checkpoint-postgres, pgvector, redis, boto3, cryptography, PyMuPDF, python-docx, ReportLab, python-multipart and orjson. Add pytest-asyncio, httpx, Ruff, MyPy, sqlacodegen and Testcontainers to the development group. Use upper major-version bounds and generate `uv.lock` with `uv lock`.

- [ ] **Step 3: Run the test and confirm import failure**

Run: `cd python-backend && uv sync && uv run pytest tests/unit/test_app_bootstrap.py -v`

Expected: FAIL because `interview_guide.main` is not implemented.

- [ ] **Step 4: Implement settings and application factory**

```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=("../.env", ".env"), extra="ignore")
    app_name: str = "interview-guide-python"
    server_port: int = 8081
    database_url: str = "postgresql+asyncpg://postgres:123456@localhost:5432/interview_guide"
    redis_url: str = "redis://localhost:6379/0"
    vector_dimensions: int = 1024
    vector_distance: Literal["cosine"] = "cosine"
    voice_interview_enabled: bool = False
```

`create_app()` must register `/actuator/health`, include the API router, and use a lifespan context supplied by `core/lifespan.py`.

- [ ] **Step 5: Run bootstrap and static checks**

Run: `cd python-backend && uv run pytest tests/unit/test_app_bootstrap.py -v && uv run ruff check src tests && uv run mypy src`

Expected: all commands exit 0.

- [ ] **Step 6: Commit the skeleton**

```bash
git add .gitignore python-backend
git commit -m "feat: scaffold FastAPI backend"
```

---

### Task 3: Implement Result Envelope and Business Errors

**Files:**
- Create: `python-backend/src/interview_guide/core/result.py`
- Create: `python-backend/src/interview_guide/core/errors.py`
- Create: `python-backend/tests/contract/test_result_contract.py`
- Modify: `python-backend/src/interview_guide/main.py`

**Interfaces:**
- Consumes: `error_codes.json` from Task 1.
- Produces: `Result[T]`, `BusinessError`, `ErrorCode`, and `install_exception_handlers(app: FastAPI) -> None`.

- [ ] **Step 1: Write envelope and exception tests**

```python
def test_success_result_shape() -> None:
    assert Result.success({"id": 1}).model_dump() == {
        "code": 200,
        "message": "success",
        "data": {"id": 1},
    }


def test_business_error_uses_http_200(client: TestClient) -> None:
    response = client.get("/__test__/missing-resume")
    assert response.status_code == 200
    assert response.json() == {
        "code": 2001,
        "message": "简历不存在",
        "data": None,
    }
```

- [ ] **Step 2: Run tests and confirm missing types**

Run: `cd python-backend && uv run pytest tests/contract/test_result_contract.py -v`

Expected: FAIL because `Result`, `BusinessError` and handlers are missing.

- [ ] **Step 3: Implement exact envelope semantics**

```python
class Result(BaseModel, Generic[T]):
    code: int
    message: str
    data: T | None = None

    @classmethod
    def success(cls, data: T | None = None, message: str = "success") -> "Result[T]":
        return cls(code=200, message=message, data=data)

    @classmethod
    def error(cls, code: int, message: str) -> "Result[None]":
        return cls(code=code, message=message, data=None)
```

Generate the Python `ErrorCode` enum from Task 1's fixture and install handlers for validation errors, `BusinessError`, rate limit errors and unexpected exceptions. Validation errors must map to code `400`; unexpected exceptions must map to `500` without exposing stack traces.

- [ ] **Step 4: Verify contracts**

Run: `cd python-backend && uv run pytest tests/contract/test_result_contract.py tests/unit/test_app_bootstrap.py -v`

Expected: PASS.

- [ ] **Step 5: Commit error compatibility**

```bash
git add python-backend/src/interview_guide/core python-backend/tests/contract
git commit -m "feat: preserve Result and error contracts"
```

---

### Task 4: Establish Async Database Sessions and Alembic Baseline

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/db/base.py`
- Create: `python-backend/src/interview_guide/infrastructure/db/session.py`
- Create: `python-backend/alembic.ini`
- Create: `python-backend/alembic/env.py`
- Create: `python-backend/alembic/versions/0001_existing_schema_baseline.py`
- Create: `python-backend/tests/integration/test_database_baseline.py`
- Create: `python-backend/scripts/compare_schema.py`

**Interfaces:**
- Consumes: `Settings.database_url`.
- Produces: `async_session_factory`, `get_db_session()`, `transaction()`, and a schema comparison command.

- [ ] **Step 1: Write session isolation and schema tests**

```python
@pytest.mark.asyncio
async def test_each_dependency_gets_a_distinct_session() -> None:
    async with async_session_factory() as first, async_session_factory() as second:
        assert first is not second


@pytest.mark.asyncio
async def test_pgvector_dimension(connection: AsyncConnection) -> None:
    result = await connection.execute(text("SELECT format_type(atttypid, atttypmod) FROM pg_attribute WHERE attrelid = 'vector_store'::regclass AND attname = 'embedding'"))
    assert result.scalar_one() == "vector(1024)"
```

- [ ] **Step 2: Run tests against the development PostgreSQL**

Run: `docker compose -f docker-compose.dev.yml up -d postgres`

Run: `cd python-backend && uv run pytest tests/integration/test_database_baseline.py -v`

Expected: FAIL because the async engine and Alembic baseline are missing.

- [ ] **Step 3: Implement engine and transaction boundaries**

Use `create_async_engine(pool_pre_ping=True)`, `async_sessionmaker(expire_on_commit=False)`, and an async context manager that commits on success and rolls back on exception. Never share one `AsyncSession` across concurrent LangGraph nodes.

- [ ] **Step 4: Generate and review the baseline**

Start the Java backend once against a clean development database so Hibernate creates the current schema. Export schema-only SQL, generate SQLAlchemy models with `sqlacodegen`, then create an Alembic baseline capable of creating every existing table, including the three voice tables and `vector_store`, on a new database. Voice tables are schema-compatibility artifacts only and are not used by the Python runtime in this plan. For an existing Java database use `uv run alembic stamp 0001`; for a clean Python database use `uv run alembic upgrade head`.

`compare_schema.py` must compare table names, columns, nullable flags, types, indexes and foreign keys; it must ignore only Alembic and LangGraph checkpoint tables.

- [ ] **Step 5: Verify both database paths**

Run existing path: `cd python-backend && uv run alembic stamp 0001 && uv run python scripts/compare_schema.py`

Run clean path against a disposable Testcontainers PostgreSQL: `cd python-backend && uv run pytest tests/integration/test_database_baseline.py -v`

Expected: both paths exit 0 and schema diff is empty.

- [ ] **Step 6: Commit database foundation**

```bash
git add python-backend/alembic.ini python-backend/alembic python-backend/src/interview_guide/infrastructure/db python-backend/tests/integration/test_database_baseline.py python-backend/scripts/compare_schema.py
git commit -m "feat: add compatible PostgreSQL schema baseline"
```

---

### Task 5: Map Business Models and Repositories

**Files:**
- Create: `python-backend/src/interview_guide/modules/resume/models.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/models.py`
- Create: `python-backend/src/interview_guide/modules/interview/models.py`
- Create: `python-backend/src/interview_guide/modules/interview_schedule/models.py`
- Create: `python-backend/src/interview_guide/modules/llm_provider/models.py`
- Create: `python-backend/src/interview_guide/modules/*/repository.py`
- Create: `python-backend/tests/integration/test_model_compatibility.py`

**Interfaces:**
- Consumes: `Base`, `async_session_factory`, existing PostgreSQL schema.
- Produces: typed SQLAlchemy models and repositories with `get`, `list`, `save`, `delete` and module-specific query methods.

- [ ] **Step 1: Write table and enum compatibility tests**

```python
EXPECTED_TABLES = {
    "resumes", "resume_analyses", "knowledge_bases", "rag_chat_sessions",
    "rag_chat_messages", "interview_sessions", "interview_answers",
    "interview_schedule", "llm_provider_config", "llm_global_setting",
}


def test_python_models_cover_non_voice_tables() -> None:
    assert EXPECTED_TABLES <= set(Base.metadata.tables)
```

Add tests that load rows created by Java for `AsyncTaskStatus`, interview session status, knowledge-base vector status, RAG message type and schedule status without conversion errors.

- [ ] **Step 2: Run compatibility tests**

Run: `cd python-backend && uv run pytest tests/integration/test_model_compatibility.py -v`

Expected: FAIL because models and repositories are missing.

- [ ] **Step 3: Implement models from the inspected schema**

Preserve physical snake_case column names, Java enum string values, timestamp semantics, JSON-as-TEXT fields and relationship cascade behavior. Do not rename existing tables or columns. Exclude the three voice tables from active Python ORM registration; Alembic must leave them untouched.

- [ ] **Step 4: Implement focused repositories**

Repositories accept an `AsyncSession` in their constructor and never commit internally. Service-layer transaction contexts own commit/rollback. Queries that load session details must use explicit eager loading; no implicit async lazy loading is permitted.

- [ ] **Step 5: Verify Java-created rows round-trip unchanged**

Run: `cd python-backend && uv run pytest tests/integration/test_model_compatibility.py -v`

Expected: PASS and row snapshots before/after a read-only round trip are byte-equivalent for JSON text fields.

- [ ] **Step 6: Commit models and repositories**

```bash
git add python-backend/src/interview_guide/modules python-backend/tests/integration/test_model_compatibility.py
git commit -m "feat: map existing business tables"
```

---

### Task 6: Implement Provider Registry, Encryption and Structured Output

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/llm/provider_factory.py`
- Create: `python-backend/src/interview_guide/infrastructure/llm/structured_output.py`
- Create: `python-backend/src/interview_guide/modules/llm_provider/encryption.py`
- Create: `python-backend/tests/unit/llm/test_provider_factory.py`
- Create: `python-backend/tests/unit/llm/test_structured_output.py`
- Create: `python-backend/tests/integration/test_provider_cipher_compatibility.py`

**Interfaces:**
- Consumes: provider repositories, encrypted API key columns, default provider settings.
- Produces: `ChatModelFactory`, `StructuredOutputInvoker.invoke(model, schema, messages)`, and Java-compatible encryption/decryption.

- [ ] **Step 1: Write provider cache and fallback tests**

```python
@pytest.mark.asyncio
async def test_factory_uses_default_provider_when_id_is_none(factory: ProviderFactory) -> None:
    model = await factory.get_chat_model(None)
    assert model.model_name == "qwen3.5-flash"


@pytest.mark.asyncio
async def test_reload_clears_chat_and_embedding_caches(factory: ProviderFactory) -> None:
    first = await factory.get_chat_model("dashscope")
    await factory.reload()
    second = await factory.get_chat_model("dashscope")
    assert first is not second
```

- [ ] **Step 2: Write structured-output retry test**

Use a fake model that first returns invalid JSON and then returns a valid Pydantic payload. Assert exactly two attempts, truncated error injection and no retry for authentication or rate-limit errors.

- [ ] **Step 3: Run tests and confirm missing implementations**

Run: `cd python-backend && uv run pytest tests/unit/llm tests/integration/test_provider_cipher_compatibility.py -v`

Expected: FAIL.

- [ ] **Step 4: Implement LangChain provider construction**

Create `ChatOpenAI` and `OpenAIEmbeddings` with each provider's `base_url`, decrypted API key, model, temperature and 1024 embedding dimensions. Set SDK retries to zero so only `StructuredOutputInvoker` owns structured-output retries. Validate provider test URLs against loopback/private/link-local destinations unless the provider is explicitly marked as local.

- [ ] **Step 5: Implement Java cipher compatibility**

Port the exact algorithm, nonce format and key derivation from `ApiKeyEncryptionService.java`. Verify that Python decrypts a Java-created fixture and Java decrypts a Python-created fixture without logging plaintext.

- [ ] **Step 6: Implement structured output**

Use `model.with_structured_output(PydanticModel, include_raw=True)` and a two-attempt wrapper. Preserve metrics for invocation count, attempt count and latency. Map timeout, invalid key, rate limit and generic model errors to codes 7002, 7004, 7005 and 7003.

- [ ] **Step 7: Verify AI foundation**

Run: `cd python-backend && uv run pytest tests/unit/llm tests/integration/test_provider_cipher_compatibility.py -v`

Expected: PASS with network calls fully faked.

- [ ] **Step 8: Commit AI provider foundation**

```bash
git add python-backend/src/interview_guide/infrastructure/llm python-backend/src/interview_guide/modules/llm_provider/encryption.py python-backend/tests/unit/llm python-backend/tests/integration/test_provider_cipher_compatibility.py
git commit -m "feat: add LangChain provider registry"
```

---

### Task 7: Port Prompt Resources, Skills and LangGraph Runtime

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/llm/prompt_loader.py`
- Create: `python-backend/src/interview_guide/infrastructure/llm/graph_runtime.py`
- Create: `python-backend/src/interview_guide/modules/interview/skills.py`
- Copy: `app/src/main/resources/prompts/` to `python-backend/resources/prompts/`
- Copy: `app/src/main/resources/skills/` to `python-backend/resources/skills/`
- Create: `python-backend/tests/unit/llm/test_prompt_loader.py`
- Create: `python-backend/tests/integration/test_graph_checkpoint.py`

**Interfaces:**
- Consumes: existing `{variable}` prompt templates and skill YAML/Markdown.
- Produces: `PromptLoader.render(name, values) -> str`, `SkillRegistry`, and `GraphRuntime.compile(builder, namespace) -> CompiledStateGraph`.

- [ ] **Step 1: Write prompt parity tests**

Render `resume-analysis-user.st`, `knowledgebase-query-user.st` and `interview-question-skill-user.st` with fixed inputs. Assert that all required variables are replaced, unknown variables raise `PromptRenderError`, and user content remains between the existing untrusted-data delimiters.

- [ ] **Step 2: Write checkpoint persistence test**

Compile a two-node graph with `AsyncPostgresSaver`, invoke with `thread_id="contract-session-1"`, recreate the runtime, resume the same thread and assert prior state is restored.

- [ ] **Step 3: Run tests and confirm failures**

Run: `cd python-backend && uv run pytest tests/unit/llm/test_prompt_loader.py tests/integration/test_graph_checkpoint.py -v`

Expected: FAIL.

- [ ] **Step 4: Implement resource loading and safe rendering**

Load resources only from configured roots, reject `..` traversal, cache immutable files by path and modification time, and replace only declared `{identifier}` tokens. Preserve the original prompt text byte-for-byte outside substitutions.

- [ ] **Step 5: Implement SkillRegistry**

Parse `skill.meta.yml` and `SKILL.md`, validate skill IDs and reference paths, expose `list_skills()`, `get_skill(skill_id)`, `build_reference_section()` and `calculate_allocation()`. Port the Java allocation tests before using the registry in interview graphs.

- [ ] **Step 6: Implement graph runtime**

Create LangGraph checkpoint tables using `AsyncPostgresSaver.setup()` during an explicit migration/startup command, not on every request. Namespace graph thread IDs as `resume:{id}`, `rag:{id}` and `interview:{session_id}`. Business IDs remain in business tables.

- [ ] **Step 7: Verify resources and checkpointing**

Run: `cd python-backend && uv run pytest tests/unit/llm/test_prompt_loader.py tests/integration/test_graph_checkpoint.py -v`

Expected: PASS.

- [ ] **Step 8: Commit graph foundation**

```bash
git add python-backend/resources python-backend/src/interview_guide/infrastructure/llm python-backend/src/interview_guide/modules/interview/skills.py python-backend/tests
git commit -m "feat: add prompts skills and LangGraph runtime"
```

---

### Task 8: Implement Redis Streams, Rate Limiting, S3, Documents and PDF

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/redis/client.py`
- Create: `python-backend/src/interview_guide/infrastructure/redis/streams.py`
- Create: `python-backend/src/interview_guide/infrastructure/redis/rate_limit.py`
- Create: `python-backend/src/interview_guide/infrastructure/storage/s3.py`
- Create: `python-backend/src/interview_guide/infrastructure/storage/documents.py`
- Create: `python-backend/src/interview_guide/infrastructure/export/pdf.py`
- Copy: `app/src/main/resources/scripts/rate_limit_single.lua` to `python-backend/resources/scripts/rate_limit_single.lua`
- Copy: `app/src/main/resources/fonts/ZhuqueFangsong-Regular.ttf` to `python-backend/resources/fonts/ZhuqueFangsong-Regular.ttf`
- Create: `python-backend/tests/integration/test_stream_worker.py`
- Create: `python-backend/tests/integration/test_storage_documents_pdf.py`

**Interfaces:**
- Consumes: Redis/S3 settings and `StreamTaskHandler`.
- Produces: `StreamProducer`, `StreamConsumer`, `RateLimiter`, `S3Storage`, `DocumentParser`, `PdfExporter`.

- [ ] **Step 1: Write Redis retry and ACK tests**

Cover successful ACK, malformed-message ACK-and-discard, deleted-entity skip, retry counts 1/2/3, final FAILED status, pending claim after 300000 ms and stream max length 1000.

- [ ] **Step 2: Write storage and parsing tests**

Upload/download/delete a file against the existing RustFS-compatible API. Parse PDF, DOCX, TXT and Markdown fixtures. Export a Chinese report and assert the PDF contains an embedded font and non-empty pages.

- [ ] **Step 3: Run tests and confirm failures**

Run: `cd python-backend && uv run pytest tests/integration/test_stream_worker.py tests/integration/test_storage_documents_pdf.py -v`

Expected: FAIL.

- [ ] **Step 4: Implement Redis Stream templates**

Use `XGROUP CREATE ... MKSTREAM`, `XREADGROUP`, `XAUTOCLAIM`, `XACK` and `XADD MAXLEN`. Preserve exact stream names, groups and consumer prefixes. A failed attempt must enqueue one replacement message with incremented `retry_count` before acknowledging the original.

- [ ] **Step 5: Implement rate limiting**

Load and cache the existing Lua script, retry `SCRIPT LOAD` after `NOSCRIPT`, and construct keys as `ratelimit:{ClassName:MethodName}:dimension`. Map rejection to code 8001.

- [ ] **Step 6: Implement blocking infrastructure safely**

Wrap boto3, PyMuPDF/python-docx parsing and ReportLab generation with `anyio.to_thread.run_sync`. Enforce existing content-type allowlists and file-size limits. Preserve S3 object keys and download filenames.

- [ ] **Step 7: Verify infrastructure**

Run: `cd python-backend && uv run pytest tests/integration/test_stream_worker.py tests/integration/test_storage_documents_pdf.py -v`

Expected: PASS with PostgreSQL, Redis and RustFS from `docker-compose.dev.yml`.

- [ ] **Step 8: Commit shared infrastructure**

```bash
git add python-backend/src/interview_guide/infrastructure python-backend/resources python-backend/tests/integration
git commit -m "feat: add Redis storage parsing and export infrastructure"
```

---

### Task 9: Migrate Interview Schedule and LLM Provider APIs

**Files:**
- Create: `python-backend/src/interview_guide/modules/interview_schedule/{schemas.py,service.py,router.py}`
- Create: `python-backend/src/interview_guide/modules/llm_provider/{schemas.py,service.py,router.py}`
- Create: `python-backend/tests/contract/test_schedule_api.py`
- Create: `python-backend/tests/contract/test_provider_api.py`
- Modify: `python-backend/src/interview_guide/api/router.py`

**Interfaces:**
- Consumes: repositories, `ProviderFactory`, Result/errors.
- Produces: existing `/api/interview-schedule/**` and non-voice `/api/llm-provider/**` contracts.

- [ ] **Step 1: Capture Java golden responses**

Create fixed request/response fixtures for create, get, list, update, delete and status update. For Provider APIs include list, get, create, update, delete, test, reload and default chat/embedding provider. Exclude `/voice/asr/**` and `/voice/tts/**` from active migration.

- [ ] **Step 2: Write failing FastAPI contract tests**

Run: `cd python-backend && uv run pytest tests/contract/test_schedule_api.py tests/contract/test_provider_api.py -v`

Expected: FAIL with 404 routes.

- [ ] **Step 3: Implement schedule services and routes**

Controllers only validate and delegate. Service methods own transactions, map Entity to Pydantic response models, and preserve `PENDING`, `COMPLETED`, `CANCELLED` and time-based status update behavior.

- [ ] **Step 4: Implement Provider APIs**

Never return decrypted API keys. Provider connectivity tests must use timeouts and SSRF protection. Deleting the default provider must raise 11007. Successful create/update/delete/default changes must call `ProviderFactory.reload()` after commit.

- [ ] **Step 5: Verify API parity**

Run: `cd python-backend && uv run pytest tests/contract/test_schedule_api.py tests/contract/test_provider_api.py -v`

Expected: PASS and JSON snapshots equal Java golden responses.

- [ ] **Step 6: Commit low-risk APIs**

```bash
git add python-backend/src/interview_guide/modules/interview_schedule python-backend/src/interview_guide/modules/llm_provider python-backend/src/interview_guide/api/router.py python-backend/tests/contract
git commit -m "feat: migrate schedule and provider APIs"
```

---

### Task 10: Migrate Resume Upload and Analysis Graph

**Files:**
- Create: `python-backend/src/interview_guide/modules/resume/{schemas.py,service.py,router.py,tasks.py,graph.py}`
- Create: `python-backend/tests/contract/test_resume_api.py`
- Create: `python-backend/tests/integration/test_resume_analysis_graph.py`
- Modify: `python-backend/src/interview_guide/api/router.py`

**Interfaces:**
- Consumes: S3Storage, DocumentParser, PdfExporter, ProviderFactory, StructuredOutputInvoker, Redis Streams, GraphRuntime.
- Produces: resume REST endpoints and `resume_analysis_graph`.

- [ ] **Step 1: Write upload/duplicate/delete/export contract tests**

Cover supported file types, SHA-256 duplicate handling, S3 failure, parse failure, list/detail, reanalysis, delete ordering and PDF filename/content type.

- [ ] **Step 2: Write graph transition tests**

Assert `PENDING -> PROCESSING -> COMPLETED`, retry recovery, `FAILED` with error truncated to 500 characters, and skip+ACK when the resume was deleted before consumption.

- [ ] **Step 3: Run tests and confirm failures**

Run: `cd python-backend && uv run pytest tests/contract/test_resume_api.py tests/integration/test_resume_analysis_graph.py -v`

Expected: FAIL.

- [ ] **Step 4: Implement upload orchestration outside long transactions**

Parse and upload outside a database transaction. Persist the resume in a short transaction. Send `resume:analyze:stream` only after commit; if enqueue fails, mark `FAILED` with the queue error.

- [ ] **Step 5: Implement resume LangGraph**

Nodes: `load_resume`, `mark_processing`, `analyze_structured`, `persist_analysis`, `mark_completed`. `analyze_structured` uses the copied resume prompts and a Pydantic schema matching `ResumeAnalysisResponse`. Persisting analysis is idempotent for `(resume_id, graph_run_id)`.

- [ ] **Step 6: Verify resume module**

Run: `cd python-backend && uv run pytest tests/contract/test_resume_api.py tests/integration/test_resume_analysis_graph.py -v`

Expected: PASS.

- [ ] **Step 7: Commit resume migration**

```bash
git add python-backend/src/interview_guide/modules/resume python-backend/src/interview_guide/api/router.py python-backend/tests
git commit -m "feat: migrate resume analysis workflow"
```

---

### Task 11: Implement Spring-AI-Compatible pgvector Store

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/vector/models.py`
- Create: `python-backend/src/interview_guide/infrastructure/vector/pgvector_store.py`
- Create: `python-backend/tests/integration/test_pgvector_store.py`
- Create: `python-backend/tests/integration/fixtures/vector_golden_queries.json`

**Interfaces:**
- Consumes: ProviderFactory embedding model and existing `vector_store` table.
- Produces: `KnowledgeVectorStore` implementation compatible with LangChain `Document`.

- [ ] **Step 1: Write compatibility tests using Java-created vectors**

Assert Python can load existing `id`, `content`, `metadata` and `embedding`; metadata may be JSON or JSONB. Assert filtering accepts both string `kb_id` and legacy numeric-compatible `kb_id_long`.

- [ ] **Step 2: Write pending/promote/cleanup tests**

Add chunks with `kb_id=pending:{kb_id}:{job_id}`, `kb_target_id` and `kb_vector_job_id`; promote them to final string `kb_id`; ensure a failed job cleans only its own chunks.

- [ ] **Step 3: Write search parity tests**

For fixed embeddings, compare Python TopK order and score threshold behavior with Java golden results. Convert cosine distance to similarity with `1 - distance` and apply `min_score` to similarity.

- [ ] **Step 4: Run tests and confirm failures**

Run: `cd python-backend && uv run pytest tests/integration/test_pgvector_store.py -v`

Expected: FAIL.

- [ ] **Step 5: Implement vector store SQL**

Use parameterized SQLAlchemy statements and pgvector operators. Create/verify an HNSW `vector_cosine_ops` index and a metadata expression index for `metadata->>'kb_id'`. Embed in batches of at most 10 to preserve DashScope limits.

- [ ] **Step 6: Expose LangChain documents**

Return `langchain_core.documents.Document(page_content=content, metadata=metadata)` and include normalized `score` in metadata. Never expose pending jobs in search results.

- [ ] **Step 7: Verify vector parity**

Run: `cd python-backend && uv run pytest tests/integration/test_pgvector_store.py -v`

Expected: PASS.

- [ ] **Step 8: Commit vector implementation**

```bash
git add python-backend/src/interview_guide/infrastructure/vector python-backend/tests/integration/test_pgvector_store.py python-backend/tests/integration/fixtures
git commit -m "feat: add compatible pgvector store"
```

---

### Task 12: Migrate Knowledge Base Ingestion and Management

**Files:**
- Create: `python-backend/src/interview_guide/modules/knowledge_base/{schemas.py,service.py,router.py,tasks.py,ingestion_graph.py}`
- Create: `python-backend/tests/contract/test_knowledge_base_api.py`
- Create: `python-backend/tests/integration/test_knowledge_ingestion_graph.py`
- Modify: `python-backend/src/interview_guide/api/router.py`

**Interfaces:**
- Consumes: S3Storage, DocumentParser, KnowledgeVectorStore, Redis Streams, GraphRuntime.
- Produces: `/api/knowledgebase/**` management endpoints and `knowledge_ingestion_graph`.

- [ ] **Step 1: Write management API contract tests**

Cover upload, list, detail, categories, category update, uncategorized list, search, stats, download, revectorize and delete.

- [ ] **Step 2: Write ingestion graph tests**

Graph nodes are `load_source`, `split_text`, `embed_pending_batches`, `promote_job`, `mark_completed`. Assert old vectors remain active until promotion, partial failure cleans the new job, and revectorization replaces old vectors atomically inside one PostgreSQL transaction for delete+promote.

- [ ] **Step 3: Run tests and confirm failures**

Run: `cd python-backend && uv run pytest tests/contract/test_knowledge_base_api.py tests/integration/test_knowledge_ingestion_graph.py -v`

Expected: FAIL.

- [ ] **Step 4: Implement management service**

Keep external calls outside transactions. Entity-existence checks occur before worker processing; deleted entities cause ACK-and-discard. Delete removes vectors, S3 object and entity in the current Java-compatible order while surfacing storage/vector failures with codes 6005 or 4003.

- [ ] **Step 5: Implement ingestion graph and consumer**

Use the existing chunking target of approximately 800 tokens with no overlap and batch Embedding size 10. Preserve `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED`, `chunk_count` and `vector_error` fields.

- [ ] **Step 6: Verify knowledge-base ingestion**

Run: `cd python-backend && uv run pytest tests/contract/test_knowledge_base_api.py tests/integration/test_knowledge_ingestion_graph.py -v`

Expected: PASS.

- [ ] **Step 7: Commit knowledge-base management**

```bash
git add python-backend/src/interview_guide/modules/knowledge_base python-backend/src/interview_guide/api/router.py python-backend/tests
git commit -m "feat: migrate knowledge base ingestion"
```

---

### Task 13: Migrate RAG Query and Chat Streaming

**Files:**
- Create: `python-backend/src/interview_guide/modules/knowledge_base/rag_graph.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/rag_service.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/rag_router.py`
- Create: `python-backend/tests/contract/test_rag_sse.py`
- Create: `python-backend/tests/integration/test_rag_graph.py`
- Modify: `python-backend/src/interview_guide/api/router.py`

**Interfaces:**
- Consumes: KnowledgeVectorStore, ProviderFactory, PromptLoader, GraphRuntime and RAG repositories.
- Produces: synchronous query, streaming query and `/api/rag-chat/**` session APIs.

- [ ] **Step 1: Write SSE byte-contract tests**

Assert response content type is `text/event-stream`, event boundaries use blank lines, each data line begins with `data:`, escaped newlines match `frontend/src/api/stream.ts`, completion closes normally and business failures emit an `event: error` block parseable by the existing frontend.

- [ ] **Step 2: Write RAG graph tests**

Nodes: `load_history`, `rewrite_query`, `select_search_policy`, `retrieve`, `build_context`, `generate_stream`, `persist_messages`. Verify short/medium/long query TopK and thresholds from application settings, history sanitization, empty-context response and message-order idempotency.

- [ ] **Step 3: Run tests and confirm failures**

Run: `cd python-backend && uv run pytest tests/contract/test_rag_sse.py tests/integration/test_rag_graph.py -v`

Expected: FAIL.

- [ ] **Step 4: Implement RAG graph**

Use LangGraph `astream` for token flow and `thread_id=rag:{session_id}`. Do not hold an SQLAlchemy transaction while streaming. Insert the user message and incomplete assistant message first; update assistant content and `completed=true` only after stream completion.

- [ ] **Step 5: Implement session APIs**

Preserve create/list/detail/title/pin/knowledge-base selection/delete routes and DTO field names. Increment knowledge-base question counts in one bulk update.

- [ ] **Step 6: Verify RAG behavior**

Run: `cd python-backend && uv run pytest tests/contract/test_rag_sse.py tests/integration/test_rag_graph.py -v`

Expected: PASS.

- [ ] **Step 7: Commit RAG migration**

```bash
git add python-backend/src/interview_guide/modules/knowledge_base python-backend/src/interview_guide/api/router.py python-backend/tests
git commit -m "feat: migrate LangGraph RAG chat"
```

---

### Task 14: Migrate Text Interview and Evaluation Graphs

**Files:**
- Create: `python-backend/src/interview_guide/modules/interview/{schemas.py,service.py,router.py,question_graph.py,evaluation_graph.py,tasks.py}`
- Create: `python-backend/tests/contract/test_interview_api.py`
- Create: `python-backend/tests/integration/test_interview_graphs.py`
- Modify: `python-backend/src/interview_guide/api/router.py`

**Interfaces:**
- Consumes: SkillRegistry, ProviderFactory, StructuredOutputInvoker, PromptLoader, GraphRuntime, Redis Streams and PdfExporter.
- Produces: `/api/interview/**`, `/api/interview/skills/**`, question generation and evaluation graphs.

- [ ] **Step 1: Write interview contract tests**

Cover skill list/detail, JD parsing, create/list/detail session, next question, submit/update answer, unfinished lookup, complete, report, details, export and delete.

- [ ] **Step 2: Write question graph tests**

Nodes: `load_context`, `resolve_skill`, `calculate_allocation`, `load_history`, `generate_questions`, `validate_question_count`, `persist_session`. Assert exact question count, follow-up count, category allocation and historical topic deduplication.

- [ ] **Step 3: Write evaluation graph tests**

Nodes: `load_answers`, `partition_batches`, parallel `evaluate_batch`, `aggregate`, `persist_report`, `mark_completed`. Assert batch size 8, deterministic score aggregation, retry idempotency and deleted-session skip.

- [ ] **Step 4: Run tests and confirm failures**

Run: `cd python-backend && uv run pytest tests/contract/test_interview_api.py tests/integration/test_interview_graphs.py -v`

Expected: FAIL.

- [ ] **Step 5: Implement session and answer services**

Preserve session state transitions and existing string enum values. Use bulk fetch/write for answers. Complete endpoint commits session completion before enqueuing `interview:evaluate:stream`; enqueue failure records `evaluate_status=FAILED`.

- [ ] **Step 6: Implement LangGraph workflows**

Use `thread_id=interview:{session_id}`. Parallel evaluation nodes may share immutable inputs but each database-writing node must open its own session. External LLM calls occur before short persistence transactions.

- [ ] **Step 7: Verify text interview**

Run: `cd python-backend && uv run pytest tests/contract/test_interview_api.py tests/integration/test_interview_graphs.py -v`

Expected: PASS.

- [ ] **Step 8: Commit text interview migration**

```bash
git add python-backend/src/interview_guide/modules/interview python-backend/src/interview_guide/api/router.py python-backend/tests
git commit -m "feat: migrate text interview workflows"
```

---

### Task 15: Add Disabled Voice Contracts Without Voice Runtime

**Files:**
- Create: `python-backend/src/interview_guide/modules/voice_interview/contracts.py`
- Create: `python-backend/src/interview_guide/modules/voice_interview/ports.py`
- Create: `python-backend/src/interview_guide/modules/voice_interview/disabled.py`
- Create: `python-backend/src/interview_guide/modules/voice_interview/router.py`
- Create: `python-backend/tests/contract/test_voice_disabled.py`
- Modify: `python-backend/src/interview_guide/core/errors.py`
- Modify: `python-backend/src/interview_guide/api/router.py`

**Interfaces:**
- Consumes: `Settings.voice_interview_enabled`.
- Produces: stable voice DTOs, `VoiceAsrPort`, `VoiceTtsPort`, and disabled feature response.

- [ ] **Step 1: Write disabled-feature tests**

```python
def test_voice_session_creation_is_disabled(client: TestClient) -> None:
    response = client.post("/api/voice-interview/sessions", json={"skillId": "java-backend"})
    assert response.status_code == 200
    assert response.json()["code"] == 11008
    assert response.json()["data"] is None
```

Also assert that no DashScope ASR/TTS client, audio worker, voice Redis consumer or WebSocket endpoint is created during application lifespan.

- [ ] **Step 2: Run the tests and confirm 404**

Run: `cd python-backend && uv run pytest tests/contract/test_voice_disabled.py -v`

Expected: FAIL because the route is absent.

- [ ] **Step 3: Implement contracts and ports**

Mirror current frontend request/response field names and WebSocket message discriminators in Pydantic models. Define ports only; do not add ASR/TTS dependencies.

- [ ] **Step 4: Implement disabled router**

When the flag is false, all registered voice REST routes return `Result.error(11008, "语音面试功能暂未启用")`. Do not register a WebSocket route. The flag cannot be enabled until a separate approved implementation plan supplies concrete ASR/TTS adapters.

- [ ] **Step 5: Verify voice remains inert**

Run: `cd python-backend && uv run pytest tests/contract/test_voice_disabled.py -v`

Expected: PASS.

- [ ] **Step 6: Commit voice contracts**

```bash
git add python-backend/src/interview_guide/modules/voice_interview python-backend/src/interview_guide/core/errors.py python-backend/src/interview_guide/api/router.py python-backend/tests/contract/test_voice_disabled.py
git commit -m "feat: reserve disabled voice interfaces"
```

---

### Task 16: Containerize, Route Gradually and Verify Full Compatibility

**Files:**
- Create: `python-backend/Dockerfile`
- Create: `docker-compose.python.yml`
- Create: `docker/nginx/interview-guide.conf`
- Create: `python-backend/tests/contract/test_all_routes.py`
- Create: `python-backend/tests/performance/test_rag_stream_latency.py`
- Create: `docs/python-backend-runbook.md`
- Modify: `README.md`

**Interfaces:**
- Consumes: complete Python application and Java contract fixtures.
- Produces: deployable Python service, route-level cutover configuration, rollback procedure and operator documentation.

- [ ] **Step 1: Write full route coverage test**

Compare FastAPI OpenAPI paths with Task 1 routes after excluding voice WebSocket/ASR/TTS and Java actuator-only endpoints. Fail on missing methods, parameter-name drift or response-schema drift.

- [ ] **Step 2: Write smoke and latency tests**

Smoke flow: create provider fixture, upload resume, finish analysis, upload knowledge base, vectorize, run RAG SSE, create text interview, submit answers, complete evaluation and export PDF. Record RAG time-to-first-chunk and total latency; initial acceptance is no worse than the Java baseline by more than 20% on the same machine and provider mock.

- [ ] **Step 3: Run tests before deployment files**

Run: `cd python-backend && uv run pytest tests/contract/test_all_routes.py tests/performance/test_rag_stream_latency.py -v`

Expected: FAIL because deployment routing and complete OpenAPI coverage are not finalized.

- [ ] **Step 4: Build the production image**

Use a multi-stage Python 3.13 slim image, `uv sync --frozen --no-dev`, a non-root user, read-only application files, health check `/actuator/health`, port 8081 and one Uvicorn worker per container. Scale with container replicas rather than in-process workers because Redis consumers require explicit ownership.

- [ ] **Step 5: Add route-level strangler configuration**

Start with all `/api/**` routed to Java. Add named upstreams for Java and Python. Switch in this order: schedule/provider, resume, knowledgebase/RAG, interview. Each switch is one independent config commit and supports immediate rollback to Java. Keep `/api/voice-interview/**` routed to Java or hidden until the separate voice project is approved.

- [ ] **Step 6: Write the runbook**

Document environment variables, database stamp/upgrade rules, LangGraph checkpoint setup, Redis consumer uniqueness, S3 bucket verification, health checks, metrics, rollback commands, data backup, vector index validation and how to stop Java only after all routes pass.

- [ ] **Step 7: Run the complete verification suite**

Run: `cd python-backend && uv run pytest -v`

Run: `cd python-backend && uv run ruff check src tests && uv run ruff format --check src tests && uv run mypy src`

Run: `cd python-backend && uv run alembic check`

Run: `docker compose -f docker-compose.dev.yml -f docker-compose.python.yml config`

Run: `cd frontend && pnpm run build`

Expected: every command exits 0; no test is skipped except cases explicitly marked as requiring live paid LLM credentials, and contract tests use fakes instead of skipping.

- [ ] **Step 8: Perform rollback drill**

Route one migrated module to Python, create and read data, switch the module back to Java, and verify Java reads the same rows and vectors. Repeat for resume, knowledge base and interview before declaring Java removable.

- [ ] **Step 9: Commit deployment and runbook**

```bash
git add python-backend/Dockerfile docker-compose.python.yml docker/nginx/interview-guide.conf python-backend/tests docs/python-backend-runbook.md README.md
git commit -m "chore: add Python backend cutover and runbook"
```

---

## Release Gates

### Gate A: Foundation

- `Result<T>` and ErrorCode snapshots match Java.
- Existing and clean database paths both pass schema comparison.
- Java-created rows can be read and rewritten without data drift.

### Gate B: Infrastructure and AI

- Provider ciphertext is mutually readable by Java and Python.
- Prompt snapshots match outside substituted values.
- Redis retry/ACK/pending semantics pass against real Redis.
- pgvector search passes golden TopK and threshold tests.

### Gate C: Business Modules

- Schedule and Provider API snapshots match.
- Resume upload/analysis/delete/export end-to-end passes.
- Knowledge ingestion never exposes pending vectors.
- RAG SSE is parsed without frontend changes.
- Text interview state and evaluation results survive process restart.

### Gate D: Cutover

- Complete pytest, Ruff, MyPy, Alembic and frontend build checks pass.
- Route-by-route rollback drill succeeds with shared data.
- Voice code remains disabled and adds no ASR/TTS runtime dependency.

## Explicit Non-Goals

- 本计划不实现语音识别、语音合成、实时音频 WebSocket、音频播放顺序或语音评估。
- 本计划不替换 React 前端、不引入新的 UI 框架。
- 本计划不拆分微服务、不引入 Kafka、Milvus、Qdrant 或新的对象存储。
- 本计划不改变现有业务表名、API 路径、错误码或 Redis Stream 名称。
- 本计划不在首轮切换中删除 Java 代码；Java 在全部路由完成灰度和回滚验证后另行下线。
