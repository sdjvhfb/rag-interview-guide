# Python 数据与 AI 基础设施实施计划

> **面向智能体执行者：** 必须使用 `superpowers:subagent-driven-development`（推荐）或 `superpowers:executing-plans`，逐项执行本计划。步骤使用复选框（`- [ ]`）语法跟踪。

**目标：** 建立业务 Repository、模型供应商、Prompt/Skill、LangGraph、Celery/Outbox、对象存储、文档解析和 PDF 导出基础设施。

**架构：** Repository 接收 AsyncSession 且不自行提交；外部资源通过 Protocol 暴露。Celery 执行长任务，Outbox 可靠投递，LangGraph checkpoint 存入 PostgreSQL，S3 和同步解析 SDK 通过线程边界隔离。

**技术栈：** SQLAlchemy 2 async、Celery、Redis、LangChain、LangGraph、cryptography AES-GCM、boto3、PyMuPDF、python-docx、ReportLab、Jinja2 sandbox、pytest、Testcontainers。

**总计划：** [Python 简历分析与模拟面试平台](./2026-07-16-python-resume-interview-platform-zh-CN.md)

**前置依赖：** 完成阶段 01（Tasks 1-4）。

**产出：** 领域模型、ProviderFactory、StructuredOutputInvoker、PromptRegistry、GraphRuntime、Celery jobs、Outbox dispatcher、ObjectStorage、DocumentParser 和 PdfExporter。

## 全局约束

本计划继承总计划的全部 全局约束。

---

### 任务 5：实现领域模型与所有权安全的 Repository

**文件：**
- 新建： `python-backend/src/interview_guide/modules/resume/models.py`
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/models.py`
- 新建： `python-backend/src/interview_guide/modules/interview/models.py`
- 新建： `python-backend/src/interview_guide/modules/interview_schedule/models.py`
- 新建： `python-backend/src/interview_guide/modules/llm_provider/models.py`
- 新建： `python-backend/src/interview_guide/modules/resume/repository.py`
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/repository.py`
- 新建： `python-backend/src/interview_guide/modules/interview/repository.py`
- 新建： `python-backend/src/interview_guide/modules/interview_schedule/repository.py`
- 新建： `python-backend/src/interview_guide/modules/llm_provider/repository.py`
- 新建： `python-backend/alembic/versions/0002_domain_models.py`
- 新建： `python-backend/tests/integration/test_domain_models.py`
- 新建： `python-backend/tests/unit/test_repository_ownership.py`

**接口：**
- 产出：类型化 SQLAlchemy 模型和模块 Repository。
- Repository 公共方法接收 `owner_id: UUID`，且绝不返回其他所有者的数据行。

- [ ] **步骤 1：编写失败的元数据与所有权测试**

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

添加双用户测试，证明 `repository.get(id, owner_id)` 对其他所有者返回 `None`，且列表与计数查询都受作用域限制。

- [ ] **步骤 2：运行测试并确认模型缺失**

```bash
cd python-backend && uv run pytest tests/integration/test_domain_models.py tests/unit/test_repository_ownership.py -v
```

预期：失败。

- [ ] **步骤 3：实现模型与枚举**

使用 UUID 主键、带时区时间戳、用于结构化载荷的 JSONB、显式字符串枚举，并在用户可编辑数据上使用乐观锁 `version` 列。使用显式预加载策略定义关系；禁用隐式异步延迟加载。

- [ ] **步骤 4：实现聚焦的 Repository**

```python
class ResumeRepository:
    def __init__(self, session: AsyncSession) -> None:
        self.session = session

    async def get(self, resume_id: UUID, owner_id: UUID) -> Resume | None:
        stmt = select(Resume).where(Resume.id == resume_id, Resume.owner_id == owner_id)
        return await self.session.scalar(stmt)
```

Repository 只暴露后续任务所需的模块专用查询；可以 flush，但绝不 commit。

- [ ] **步骤 5：应用迁移并验证**

```bash
cd python-backend
uv run alembic upgrade head
uv run pytest tests/integration/test_domain_models.py tests/unit/test_repository_ownership.py -v
uv run alembic check
```

预期：通过。

- [ ] **步骤 6：提交领域持久化**

```bash
git add python-backend/src/interview_guide/modules python-backend/alembic/versions/0002_domain_models.py python-backend/tests
git commit -m "feat: add owned domain models and repositories"
```

---

### 任务 6：实现 Python 原生 LLM Provider 注册表与结构化输出

**文件：**
- 新建： `python-backend/src/interview_guide/infrastructure/llm/provider_factory.py`
- 新建： `python-backend/src/interview_guide/infrastructure/llm/structured_output.py`
- 新建： `python-backend/src/interview_guide/infrastructure/llm/errors.py`
- 新建： `python-backend/src/interview_guide/modules/llm_provider/encryption.py`
- 新建： `python-backend/tests/unit/llm/test_provider_factory.py`
- 新建： `python-backend/tests/unit/llm/test_structured_output.py`
- 新建： `python-backend/tests/unit/llm/test_encryption.py`

**接口：**
- 产出： `ProviderFactory.get_chat_model()`, `get_embedding_model()`, `invalidate()`.
- 产出： `StructuredOutputInvoker.invoke(model, schema, messages)`.
- 产出：版本化 AES-GCM `SecretCipher.encrypt/decrypt`。

- [ ] **步骤 1：编写失败的 ProviderFactory 测试**

测试默认 Provider 选择、OpenAI 兼容基础 URL、1024 维 Embedding 构造、禁用 Provider 拒绝、TTL 缓存、显式失效，以及由异步锁保护的并发构造。所有模型客户端均为 Fake。

- [ ] **步骤 2：编写失败的加密与结构化输出测试**

加密测试断言随机 12 字节 nonce、版本化密文、错误密钥失败，并确保 `repr` 或日志中没有明文。结构化输出使用一个 Fake 模型：第一次返回无效 JSON，第二次返回有效 Pydantic 结果；认证、权限和限流错误不在本地重试。

- [ ] **步骤 3：运行测试并确认失败**

```bash
cd python-backend && uv run pytest tests/unit/llm -v
```

预期：导入失败。

- [ ] **步骤 4：实现 Provider 构造**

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

除非 `allow_local=true`，否则拒绝非 HTTPS Provider 端点；本地地址仅限已配置的开发 CIDR。缓存条目包含 Provider 的 `updated_at`，并在 60 秒内过期。

- [ ] **步骤 5：实现结构化输出**

调用 `model.with_structured_output(schema, include_raw=True)`，对 schema/JSON 错误最多执行一次修复尝试。记录调用、尝试次数、延迟、Prompt 版本和模型，但不记录输入内容或密钥。

- [ ] **步骤 6：验证 LLM 基础设施**

```bash
cd python-backend && uv run pytest tests/unit/llm -v
```

预期：通过，且网络调用为零。

- [ ] **步骤 7：提交 Provider 基础设施**

```bash
git add python-backend/src/interview_guide/infrastructure/llm python-backend/src/interview_guide/modules/llm_provider/encryption.py python-backend/tests/unit/llm
git commit -m "feat: add Python LLM provider registry"
```

---

### 任务 7：实现 Prompt、Skill 与 LangGraph 运行时

**文件：**
- 新建： `python-backend/src/interview_guide/infrastructure/llm/prompt_registry.py`
- 新建： `python-backend/src/interview_guide/infrastructure/llm/graph_runtime.py`
- 新建： `python-backend/src/interview_guide/modules/interview/skill_registry.py`
- 新建： `python-backend/src/interview_guide/resources/prompts/common_system.j2`
- 新建： `python-backend/src/interview_guide/resources/skills/general/skill.yml`
- 新建： `python-backend/src/interview_guide/resources/skills/general/SKILL.md`
- 新建： `python-backend/tests/unit/llm/test_prompt_registry.py`
- 新建： `python-backend/tests/unit/interview/test_skill_registry.py`
- 新建： `python-backend/tests/integration/test_graph_checkpoint.py`
- 修改： `python-backend/pyproject.toml`

**接口：**
- 产出： `PromptRegistry.render(name, values) -> RenderedPrompt` including content and SHA-256 version.
- 产出： `SkillRegistry.list/get/calculate_allocation`.
- 产出： `GraphRuntime.compile(builder, workflow_name) -> CompiledStateGraph`.

- [ ] **步骤 1：编写失败的 Prompt 与 Skill 测试**

使用 `SandboxedEnvironment(undefined=StrictUndefined, autoescape=False)`。测试断言缺少变量时失败、路径遍历失败、不可信简历/JD 文本保持在显式分隔符内、Prompt 哈希稳定，且从已安装 wheel 中仍可读取包资源。

- [ ] **步骤 2：编写失败的 checkpoint 测试**

使用 `AsyncPostgresSaver` 编译双节点图，调用 `thread_id="resume:test:analysis:1"`，重新创建 GraphRuntime 并确认状态恢复。版本 2 的第二次运行不得看到版本 1 的状态。

- [ ] **步骤 3：运行测试并确认失败**

```bash
cd python-backend && uv run pytest tests/unit/llm/test_prompt_registry.py tests/unit/interview/test_skill_registry.py tests/integration/test_graph_checkpoint.py -v
```

预期：失败。

- [ ] **步骤 4：实现资源注册表**

使用 `importlib.resources.files` 加载不可变包资源。校验 Skill ID、权重、类别分配和引用文件。`RenderedPrompt` 包含 `name`、`content`、`version_hash` 和已声明变量。

- [ ] **步骤 5：实现 GraphRuntime**

```python
class GraphRuntime:
    def __init__(self, checkpointer: AsyncPostgresSaver) -> None:
        self._checkpointer = checkpointer

    def compile(self, builder: StateGraph, workflow_name: str) -> CompiledStateGraph:
        return builder.compile(checkpointer=self._checkpointer, name=workflow_name)
```

Checkpoint 初始化必须是显式 CLI/迁移命令，绝不能作为每次请求的副作用。

- [ ] **步骤 6：验证已安装资源与恢复能力**

```bash
cd python-backend
uv build
uv run pytest tests/unit/llm/test_prompt_registry.py tests/unit/interview/test_skill_registry.py tests/integration/test_graph_checkpoint.py -v
```

预期：通过。

- [ ] **步骤 7：提交 AI 运行时**

```bash
git add python-backend/src/interview_guide/infrastructure/llm python-backend/src/interview_guide/modules/interview/skill_registry.py python-backend/src/interview_guide/resources python-backend/tests python-backend/pyproject.toml
git commit -m "feat: add prompts skills and LangGraph runtime"
```

---

### 任务 8：实现 Celery、Transactional Outbox Dispatcher 与限流

**文件：**
- 新建： `python-backend/src/interview_guide/infrastructure/tasks/celery_app.py`
- 新建： `python-backend/src/interview_guide/infrastructure/tasks/dispatcher.py`
- 新建： `python-backend/src/interview_guide/infrastructure/tasks/runtime.py`
- 新建： `python-backend/src/interview_guide/infrastructure/tasks/registry.py`
- 新建： `python-backend/src/interview_guide/infrastructure/redis/client.py`
- 新建： `python-backend/src/interview_guide/infrastructure/redis/rate_limit.py`
- 新建： `python-backend/src/interview_guide/resources/scripts/rate_limit.lua`
- 新建： `python-backend/tests/integration/test_outbox_dispatcher.py`
- 新建： `python-backend/tests/integration/test_celery_idempotency.py`
- 新建： `python-backend/tests/integration/test_rate_limit.py`

**接口：**
- 产出：Celery 应用和命名任务。
- 产出： `dispatch_outbox_batch(limit: int) -> DispatchSummary`.
- 产出： `RateLimiter.check(key, limit, window_seconds) -> RateLimitDecision`.

- [ ] **步骤 1：编写失败的 Outbox 崩溃窗口测试**

覆盖未发布投递、发布后标记前崩溃导致的重复投递、`FOR UPDATE SKIP LOCKED` 并发、无效载荷失败、重试耗尽，以及以新版本重放 FAILED 任务。

- [ ] **步骤 2：编写失败的 Celery 包装器测试**

```python
def test_celery_task_runs_async_worker_once(celery_worker, seeded_job):
    result = run_registered_job.delay(str(seeded_job.id)).get(timeout=10)
    assert result["status"] == "COMPLETED"
    assert count_outputs(seeded_job.id) == 1
```

使用同步 Celery 任务入口调用 `asyncio.run(run_job(job_id))`；每次调用都创建并关闭自己的异步资源。

- [ ] **步骤 3：实现 Dispatcher 与幂等注册表**

```python
@celery_app.task(bind=True, acks_late=True, reject_on_worker_lost=True)
def run_registered_job(self, job_id: str) -> dict[str, str]:
    return asyncio.run(job_registry.run(UUID(job_id)))
```

Dispatcher 按 topic 发送，然后把 Outbox 标记为已发布。若发送后标记失败，重复投递仍然安全，因为任务唯一键和输出约束会拒绝重复副作用。

- [ ] **步骤 4：实现 Redis Lua 限流器**

使用一个原子脚本处理计数器和过期时间，缓存 SHA，在 `NOSCRIPT` 时重新加载，并返回剩余次数与重置时间戳。键包含用户 ID 和路由名。拒绝请求映射为 HTTP 429。

- [ ] **步骤 5：验证任务可靠性**

```bash
cd python-backend && uv run pytest tests/integration/test_outbox_dispatcher.py tests/integration/test_celery_idempotency.py tests/integration/test_rate_limit.py -v
```

预期：通过。

- [ ] **步骤 6：提交任务基础设施**

```bash
git add python-backend/src/interview_guide/infrastructure/tasks python-backend/src/interview_guide/infrastructure/redis python-backend/src/interview_guide/resources/scripts python-backend/tests/integration
git commit -m "feat: add Celery outbox and rate limiting"
```

---

### 任务 9：实现对象存储、安全文档解析与 PDF 导出

**文件：**
- 新建： `python-backend/src/interview_guide/infrastructure/storage/s3.py`
- 新建： `python-backend/src/interview_guide/infrastructure/storage/validation.py`
- 新建： `python-backend/src/interview_guide/infrastructure/storage/documents.py`
- 新建： `python-backend/src/interview_guide/infrastructure/export/pdf.py`
- 新建： `python-backend/src/interview_guide/resources/fonts/SourceHanSansSC-Regular.otf`
- 新建： `python-backend/tests/integration/test_object_storage.py`
- 新建： `python-backend/tests/unit/storage/test_validation.py`
- 新建： `python-backend/tests/unit/storage/test_documents.py`
- 新建： `python-backend/tests/unit/storage/test_pdf.py`
- 新建： `python-backend/tests/fixtures/documents/sample.pdf`
- 新建： `python-backend/tests/fixtures/documents/sample.docx`
- 新建： `python-backend/tests/fixtures/documents/sample.txt`
- 新建： `python-backend/tests/fixtures/documents/sample.md`
- 新建： `python-backend/tests/fixtures/documents/fake.pdf`
- 新建： `python-backend/tests/fixtures/documents/oversized.docx`

**接口：**
- 产出： `S3Storage`, `FileValidator`, `DocumentParser`, `PdfExporter`.

- [ ] **步骤 1：编写失败的存储与签名 URL 测试**

针对 RustFS 测试上传、下载、删除和短期签名下载。验证对象键基于 UUID、原始文件名仅作为元数据、Bucket 为私有，且其他用户无法请求签名 URL。

- [ ] **步骤 2：编写失败的恶意文件测试**

Fixture 覆盖扩展名/MIME 不匹配、伪造 PDF、路径遍历文件名、超大输入、DOCX zip 解压限制、PDF 页数过多、加密 PDF 和解析超时。有效 PDF、DOCX、TXT 和 Markdown 保留来源、页码与段落元数据。

- [ ] **步骤 3：编写失败的 PDF 导出测试**

渲染中文内容，并断言字体已嵌入、页面非空、包含报告 ID 元数据，且文件名确定。

- [ ] **步骤 4：实现阻塞调用边界**

从异步 Web/Graph 代码调用 boto3、PyMuPDF、python-docx 和 ReportLab 时，使用 `anyio.to_thread.run_sync` 包装。Celery Worker 函数可以直接调用同步实现，但必须执行相同的时间和大小限制。

- [ ] **步骤 5：验证文件基础设施**

```bash
cd python-backend && uv run pytest tests/integration/test_object_storage.py tests/unit/storage -v
```

预期：通过。

- [ ] **步骤 6：提交文件基础设施**

```bash
git add python-backend/src/interview_guide/infrastructure/storage python-backend/src/interview_guide/infrastructure/export python-backend/src/interview_guide/resources/fonts python-backend/tests
git commit -m "feat: add secure storage parsing and PDF export"
```
