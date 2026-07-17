# Python Data and AI Infrastructure Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 建立业务 Repository、模型供应商、Prompt/Skill、LangGraph、Celery/Outbox、对象存储、文档解析和 PDF 导出基础设施。

**Architecture:** Repository 接收 AsyncSession 且不自行提交；外部资源通过 Protocol 暴露。Celery 执行长任务，Outbox 可靠投递，LangGraph checkpoint 存入 PostgreSQL，S3 和同步解析 SDK 通过线程边界隔离。

**Tech Stack:** SQLAlchemy 2 async、Celery、Redis、LangChain、LangGraph、cryptography AES-GCM、boto3、PyMuPDF、python-docx、ReportLab、Jinja2 sandbox、pytest、Testcontainers。

**Master Plan:** [Python Resume Analysis and Mock Interview Platform](./2026-07-16-python-resume-interview-platform.md)

**Depends on:** 完成阶段 01（Tasks 1-4）。

**Produces:** 领域模型、ProviderFactory、StructuredOutputInvoker、PromptRegistry、GraphRuntime、Celery jobs、Outbox dispatcher、ObjectStorage、DocumentParser 和 PdfExporter。

## Global Constraints

本计划继承总计划的全部 Global Constraints。

---

### Task 5: Implement Domain Models and Ownership-Safe Repositories

**Files:**
- Create: `python-backend/src/interview_guide/modules/resume/models.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/models.py`
- Create: `python-backend/src/interview_guide/modules/interview/models.py`
- Create: `python-backend/src/interview_guide/modules/interview_schedule/models.py`
- Create: `python-backend/src/interview_guide/modules/llm_provider/models.py`
- Create: `python-backend/src/interview_guide/modules/resume/repository.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/repository.py`
- Create: `python-backend/src/interview_guide/modules/interview/repository.py`
- Create: `python-backend/src/interview_guide/modules/interview_schedule/repository.py`
- Create: `python-backend/src/interview_guide/modules/llm_provider/repository.py`
- Create: `python-backend/alembic/versions/0002_domain_models.py`
- Create: `python-backend/tests/integration/test_domain_models.py`
- Create: `python-backend/tests/unit/test_repository_ownership.py`

**Interfaces:**
- Produces: typed SQLAlchemy models and module repositories.
- Repository public methods accept `owner_id: UUID` and never return another owner's rows.

- [ ] **Step 1: Write failing metadata and ownership tests**

```python
EXPECTED_TABLES = {
    "resumes", "resume_analyses", "knowledge_bases", "knowledge_documents",
    "knowledge_chunks", "rag_chat_sessions", "rag_chat_messages",
    "interview_sessions", "interview_questions", "interview_answers",
    "interview_reports", "interview_schedules", "llm_provider_configs",
}


def test_domain_models_register_expected_tables() -> None:
    assert EXPECTED_TABLES <= set(Base.metadata.tables)
```

Add a two-user test proving `repository.get(id, owner_id)` returns `None` for a foreign owner and list/count queries are scoped.

- [ ] **Step 2: Run tests and confirm missing models**

```bash
cd python-backend && uv run pytest tests/integration/test_domain_models.py tests/unit/test_repository_ownership.py -v
```

Expected: FAIL.

- [ ] **Step 3: Implement models and enums**

Use UUID primary keys, timezone-aware timestamps, JSONB for structured payloads, explicit string enums and optimistic `version` columns where users can edit data. Define relationships with explicit eager-loading strategies; disable implicit async lazy loading.

- [ ] **Step 4: Implement focused repositories**

```python
class ResumeRepository:
    def __init__(self, session: AsyncSession) -> None:
        self.session = session

    async def get(self, resume_id: UUID, owner_id: UUID) -> Resume | None:
        stmt = select(Resume).where(Resume.id == resume_id, Resume.owner_id == owner_id)
        return await self.session.scalar(stmt)
```

Repositories expose only module-specific queries required by later tasks; they flush but never commit.

- [ ] **Step 5: Apply migration and verify**

```bash
cd python-backend
uv run alembic upgrade head
uv run pytest tests/integration/test_domain_models.py tests/unit/test_repository_ownership.py -v
uv run alembic check
```

Expected: PASS.

- [ ] **Step 6: Commit domain persistence**

```bash
git add python-backend/src/interview_guide/modules python-backend/alembic/versions/0002_domain_models.py python-backend/tests
git commit -m "feat: add owned domain models and repositories"
```

---

### Task 6: Implement Python-Native LLM Provider Registry and Structured Output

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/llm/provider_factory.py`
- Create: `python-backend/src/interview_guide/infrastructure/llm/structured_output.py`
- Create: `python-backend/src/interview_guide/infrastructure/llm/errors.py`
- Create: `python-backend/src/interview_guide/modules/llm_provider/encryption.py`
- Create: `python-backend/tests/unit/llm/test_provider_factory.py`
- Create: `python-backend/tests/unit/llm/test_structured_output.py`
- Create: `python-backend/tests/unit/llm/test_encryption.py`

**Interfaces:**
- Produces: `ProviderFactory.get_chat_model()`, `get_embedding_model()`, `invalidate()`.
- Produces: `StructuredOutputInvoker.invoke(model, schema, messages)`.
- Produces: versioned AES-GCM `SecretCipher.encrypt/decrypt`.

- [ ] **Step 1: Write failing ProviderFactory tests**

Test default provider selection, OpenAI-compatible base URL, 1024-dimension embedding construction, disabled provider rejection, TTL cache, explicit invalidation and concurrent construction protected by an async lock. All model clients are fakes.

- [ ] **Step 2: Write failing encryption and structured-output tests**

Encryption tests assert random 12-byte nonce, versioned ciphertext, wrong-key failure and no plaintext in `repr` or logs. Structured output uses a fake model that returns invalid JSON once and a valid Pydantic result second; authentication, permission and rate-limit errors do not retry locally.

- [ ] **Step 3: Run tests and confirm failures**

```bash
cd python-backend && uv run pytest tests/unit/llm -v
```

Expected: import failures.

- [ ] **Step 4: Implement provider construction**

```python
class ProviderFactory:
    async def get_chat_model(self, provider_id: UUID | None = None) -> BaseChatModel:
        config = await self._repository.resolve_enabled(provider_id)
        return ChatOpenAI(
            model=config.chat_model,
            base_url=config.base_url,
            api_key=self._cipher.decrypt(config.encrypted_api_key),
            temperature=config.temperature,
            max_retries=0,
            timeout=config.timeout_seconds,
        )
```

Reject non-HTTPS provider endpoints unless `allow_local=true`; local addresses are limited to configured development CIDRs. Cache entries contain provider `updated_at` and expire within 60 seconds.

- [ ] **Step 5: Implement structured output**

Call `model.with_structured_output(schema, include_raw=True)` and perform at most one repair attempt for schema/JSON errors. Record invocation, attempts, latency, prompt version and model without logging input content or keys.

- [ ] **Step 6: Verify LLM infrastructure**

```bash
cd python-backend && uv run pytest tests/unit/llm -v
```

Expected: PASS with zero network calls.

- [ ] **Step 7: Commit Provider infrastructure**

```bash
git add python-backend/src/interview_guide/infrastructure/llm python-backend/src/interview_guide/modules/llm_provider/encryption.py python-backend/tests/unit/llm
git commit -m "feat: add Python LLM provider registry"
```

---

### Task 7: Implement Prompt, Skill and LangGraph Runtime

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/llm/prompt_registry.py`
- Create: `python-backend/src/interview_guide/infrastructure/llm/graph_runtime.py`
- Create: `python-backend/src/interview_guide/modules/interview/skill_registry.py`
- Create: `python-backend/src/interview_guide/resources/prompts/common_system.j2`
- Create: `python-backend/src/interview_guide/resources/skills/general/skill.yml`
- Create: `python-backend/src/interview_guide/resources/skills/general/SKILL.md`
- Create: `python-backend/tests/unit/llm/test_prompt_registry.py`
- Create: `python-backend/tests/unit/interview/test_skill_registry.py`
- Create: `python-backend/tests/integration/test_graph_checkpoint.py`
- Modify: `python-backend/pyproject.toml`

**Interfaces:**
- Produces: `PromptRegistry.render(name, values) -> RenderedPrompt` including content and SHA-256 version.
- Produces: `SkillRegistry.list/get/calculate_allocation`.
- Produces: `GraphRuntime.compile(builder, workflow_name) -> CompiledStateGraph`.

- [ ] **Step 1: Write failing prompt and skill tests**

Use `SandboxedEnvironment(undefined=StrictUndefined, autoescape=False)`. Tests assert missing variables fail, path traversal fails, untrusted resume/JD text stays inside explicit delimiters, prompt hash is stable and package resources remain readable from an installed wheel.

- [ ] **Step 2: Write failing checkpoint test**

Compile a two-node graph with `AsyncPostgresSaver`, invoke `thread_id="resume:test:analysis:1"`, recreate GraphRuntime and confirm state resumes. A second run with version 2 must not see version 1 state.

- [ ] **Step 3: Run tests and confirm failures**

```bash
cd python-backend && uv run pytest tests/unit/llm/test_prompt_registry.py tests/unit/interview/test_skill_registry.py tests/integration/test_graph_checkpoint.py -v
```

Expected: FAIL.

- [ ] **Step 4: Implement resource registries**

Load immutable package resources with `importlib.resources.files`. Validate skill IDs, weights, category allocations and referenced files. `RenderedPrompt` contains `name`, `content`, `version_hash` and declared variables.

- [ ] **Step 5: Implement GraphRuntime**

```python
class GraphRuntime:
    def __init__(self, checkpointer: AsyncPostgresSaver) -> None:
        self._checkpointer = checkpointer

    def compile(self, builder: StateGraph, workflow_name: str) -> CompiledStateGraph:
        return builder.compile(checkpointer=self._checkpointer, name=workflow_name)
```

Checkpoint setup is an explicit CLI/migration command, never a per-request side effect.

- [ ] **Step 6: Verify installed resources and recovery**

```bash
cd python-backend
uv build
uv run pytest tests/unit/llm/test_prompt_registry.py tests/unit/interview/test_skill_registry.py tests/integration/test_graph_checkpoint.py -v
```

Expected: PASS.

- [ ] **Step 7: Commit AI runtime**

```bash
git add python-backend/src/interview_guide/infrastructure/llm python-backend/src/interview_guide/modules/interview/skill_registry.py python-backend/src/interview_guide/resources python-backend/tests python-backend/pyproject.toml
git commit -m "feat: add prompts skills and LangGraph runtime"
```

---

### Task 8: Implement Celery, Transactional Outbox Dispatcher and Rate Limiting

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/tasks/celery_app.py`
- Create: `python-backend/src/interview_guide/infrastructure/tasks/dispatcher.py`
- Create: `python-backend/src/interview_guide/infrastructure/tasks/runtime.py`
- Create: `python-backend/src/interview_guide/infrastructure/tasks/registry.py`
- Create: `python-backend/src/interview_guide/infrastructure/redis/client.py`
- Create: `python-backend/src/interview_guide/infrastructure/redis/rate_limit.py`
- Create: `python-backend/src/interview_guide/resources/scripts/rate_limit.lua`
- Create: `python-backend/tests/integration/test_outbox_dispatcher.py`
- Create: `python-backend/tests/integration/test_celery_idempotency.py`
- Create: `python-backend/tests/integration/test_rate_limit.py`

**Interfaces:**
- Produces: Celery app and named tasks.
- Produces: `dispatch_outbox_batch(limit: int) -> DispatchSummary`.
- Produces: `RateLimiter.check(key, limit, window_seconds) -> RateLimitDecision`.

- [ ] **Step 1: Write failing Outbox crash-window tests**

Cover unpublished delivery, duplicate delivery after publish-before-mark crash, `FOR UPDATE SKIP LOCKED` concurrency, invalid payload failure, retry exhaustion and replay of a FAILED job with a new version.

- [ ] **Step 2: Write failing Celery wrapper tests**

```python
def test_celery_task_runs_async_worker_once(celery_worker, seeded_job):
    result = run_registered_job.delay(str(seeded_job.id)).get(timeout=10)
    assert result["status"] == "COMPLETED"
    assert count_outputs(seeded_job.id) == 1
```

Use a sync Celery task entry that calls `asyncio.run(run_job(job_id))`; each invocation creates and closes its async resources.

- [ ] **Step 3: Implement dispatcher and idempotent registry**

```python
@celery_app.task(bind=True, acks_late=True, reject_on_worker_lost=True)
def run_registered_job(self, job_id: str) -> dict[str, str]:
    return asyncio.run(job_registry.run(UUID(job_id)))
```

Dispatcher sends by topic, then marks Outbox published. If marking fails after send, duplicate delivery is safe because the job unique key and output constraints reject duplicate effects.

- [ ] **Step 4: Implement Redis Lua rate limiter**

Use one atomic script for counter and expiry, cache SHA, reload on `NOSCRIPT`, and return remaining count plus reset timestamp. Keys include user ID and route name. Map denial to HTTP 429.

- [ ] **Step 5: Verify task reliability**

```bash
cd python-backend && uv run pytest tests/integration/test_outbox_dispatcher.py tests/integration/test_celery_idempotency.py tests/integration/test_rate_limit.py -v
```

Expected: PASS.

- [ ] **Step 6: Commit task infrastructure**

```bash
git add python-backend/src/interview_guide/infrastructure/tasks python-backend/src/interview_guide/infrastructure/redis python-backend/src/interview_guide/resources/scripts python-backend/tests/integration
git commit -m "feat: add Celery outbox and rate limiting"
```

---

### Task 9: Implement Object Storage, Secure Document Parsing and PDF Export

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/storage/s3.py`
- Create: `python-backend/src/interview_guide/infrastructure/storage/validation.py`
- Create: `python-backend/src/interview_guide/infrastructure/storage/documents.py`
- Create: `python-backend/src/interview_guide/infrastructure/export/pdf.py`
- Create: `python-backend/src/interview_guide/resources/fonts/SourceHanSansSC-Regular.otf`
- Create: `python-backend/tests/integration/test_object_storage.py`
- Create: `python-backend/tests/unit/storage/test_validation.py`
- Create: `python-backend/tests/unit/storage/test_documents.py`
- Create: `python-backend/tests/unit/storage/test_pdf.py`
- Create: `python-backend/tests/fixtures/documents/sample.pdf`
- Create: `python-backend/tests/fixtures/documents/sample.docx`
- Create: `python-backend/tests/fixtures/documents/sample.txt`
- Create: `python-backend/tests/fixtures/documents/sample.md`
- Create: `python-backend/tests/fixtures/documents/fake.pdf`
- Create: `python-backend/tests/fixtures/documents/oversized.docx`

**Interfaces:**
- Produces: `S3Storage`, `FileValidator`, `DocumentParser`, `PdfExporter`.

- [ ] **Step 1: Write failing storage and signed-URL tests**

Upload, download, delete and short-lived signed download against RustFS. Verify object keys are UUID-based, original filenames are metadata only, buckets are private and foreign users cannot request a signed URL.

- [ ] **Step 2: Write failing malicious-file tests**

Fixtures cover extension/MIME mismatch, fake PDF, path traversal filename, oversized input, DOCX zip expansion limit, excessive PDF pages, encrypted PDF and parser timeout. Valid PDF, DOCX, TXT and Markdown retain source/page/paragraph metadata.

- [ ] **Step 3: Write failing PDF export tests**

Render Chinese content and assert embedded font, non-empty pages, report ID metadata and deterministic filename.

- [ ] **Step 4: Implement blocking boundaries**

Wrap boto3, PyMuPDF, python-docx and ReportLab in `anyio.to_thread.run_sync` when called from async Web/Graph code. Celery worker functions may call the sync implementation directly but must enforce the same time and size limits.

- [ ] **Step 5: Verify file infrastructure**

```bash
cd python-backend && uv run pytest tests/integration/test_object_storage.py tests/unit/storage -v
```

Expected: PASS.

- [ ] **Step 6: Commit file infrastructure**

```bash
git add python-backend/src/interview_guide/infrastructure/storage python-backend/src/interview_guide/infrastructure/export python-backend/src/interview_guide/resources/fonts python-backend/tests
git commit -m "feat: add secure storage parsing and PDF export"
```
