# Python Resume Analysis and Mock Interview Platform Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 使用 Python/FastAPI 后端和 React 18 前端构建简历分析、知识库 RAG、面试日程、文本模拟面试与评估报告平台。

**Architecture:** 系统采用模块化单体和独立 Celery Worker。FastAPI 提供 JSON、multipart 和 SSE 接口，React 负责交互界面；PostgreSQL 是业务事实来源，Transactional Outbox 负责可靠投递，LangGraph 编排可恢复 AI 工作流。

**Tech Stack:** Python 3.13、FastAPI、Pydantic v2、SQLAlchemy 2 async、Alembic、PostgreSQL + pgvector、Celery、Redis、LangChain、LangGraph、boto3、RustFS/S3、React 18、TypeScript、Vite、React hooks and Context、React Router、Tailwind CSS、lucide-react、pytest、Vitest、Playwright。

## Global Constraints

- 后端只使用 Python 技术栈；这是绿地实现，不承担任何旧后端兼容或迁移要求。
- 前端固定为 React 18 + TypeScript + Vite，不使用服务端页面或 Python UI 框架。
- JSON API 使用标准 HTTP 状态码；错误统一为 `ProblemDetail`，不使用 HTTP 200 表示业务失败。
- PostgreSQL 是业务实体、任务状态、消息和报告的唯一事实来源；Celery result backend 不承载业务状态。
- 数据库与 Outbox 在同一事务提交；Celery 消费必须幂等并允许重复投递。
- LLM、Embedding、S3、Redis publish 和外部 HTTP 调用不得位于数据库事务中。
- LangGraph `thread_id` 必须包含业务 ID、工作流名称和运行版本；checkpoint 不替代业务表。
- pgvector 固定 1024 维和 cosine distance；索引只能由 Alembic migration 创建。
- 所有简历、知识库、会话、答案和报告查询必须带用户或租户所有权条件。
- 文件必须校验扩展名、MIME、magic bytes、大小、页数、解压后大小和解析超时。
- 前后端 JSON 类型从 FastAPI OpenAPI 生成；SSE 使用共享 fixtures 验证字节合同。
- 默认 CI 使用 Fake LLM 和 Fake Embeddings，不依赖付费凭据或公网。
- 每个任务按 Red -> Green -> Refactor 执行，完成后运行任务列出的全部验证命令。
- 所有路径均相对于目标项目根目录，而不是当前参考项目的 `app/` 目录。

---

## 固定技术决策

- Web API：FastAPI application factory、依赖注入、async SQLAlchemy session。
- Web UI：React 18、TypeScript、Vite、Tailwind CSS、lucide-react、React hooks and Context、React Router。
- Snailclimb 前端参考库：React Big Calendar 用于日程视图，React Virtuoso 用于长聊天列表，Recharts 用于评分图表，react-markdown/remark-gfm 用于 Markdown 内容。
- 前端结构参考 Snailclimb/interview-guide：请求客户端集中在 `frontend/src/api/`，共享类型在 `frontend/src/types/`，页面在 `frontend/src/pages/`，复用组件在 `frontend/src/components/`，业务 hooks 在 `frontend/src/hooks/`，路由常量在 `frontend/src/constants/routes.ts`。
- 后台任务：Celery + Redis broker；业务状态保存在 PostgreSQL。
- 可靠投递：Transactional Outbox + Dispatcher + 幂等 job key。
- AI：LangChain 模型接口、Pydantic structured output、LangGraph workflow。
- 向量：`pgvector-python` SQLAlchemy 类型和 PostgreSQL HNSW cosine index。
- 对象存储：boto3 S3 API，开发环境使用 RustFS。
- API 合同：OpenAPI generated TypeScript types、Pydantic `ProblemDetail`、typed SSE events。
- 观测：structlog JSON、OpenTelemetry trace、Prometheus metrics。
- 部署：独立 frontend、web、worker、dispatcher、postgres、redis 和 object-storage 容器。

## 阶段索引

| 阶段 | 子计划 | Tasks | 主要产物 | 前置依赖 |
|---|---|---:|---|---|
| 1 | [Foundation](./2026-07-16-python-platform-01-foundation.md) | 1-4 | 后端/前端骨架、认证、API/SSE 合同、数据库与 Outbox | 无 |
| 2 | [Data and AI Infrastructure](./2026-07-16-python-platform-02-data-ai-infrastructure.md) | 5-9 | Repository、Provider、LangGraph、Celery、S3、解析与 PDF | 阶段 1 |
| 3 | [Schedule and Provider](./2026-07-16-python-platform-03-schedule-provider.md) | 10-11 | 日程、Provider API 与 React 管理页面 | 阶段 1-2 |
| 4 | [Resume](./2026-07-16-python-platform-04-resume.md) | 12-14 | 上传、异步分析、进度、报告与 React 页面 | 阶段 1-2 |
| 5 | [Knowledge and RAG](./2026-07-16-python-platform-05-knowledge-pgvector-rag.md) | 15-17 | pgvector、摄取、RAG SSE 与 React 页面 | 阶段 1-2 |
| 6 | [Text Interview](./2026-07-16-python-platform-06-text-interview.md) | 18-21 | 会话、问题、答题、评估、报告与 React 面试 UI | 阶段 1-5 |
| 7 | [Deployment and Operations](./2026-07-16-python-platform-07-deployment-operations.md) | 22-24 | 容器、Nginx、观测、备份、E2E 和发布门禁 | 阶段 1-6 |

## 执行依赖

```mermaid
flowchart LR
  A["01 Foundation"] --> B["02 Data and AI Infrastructure"]
  B --> C["03 Schedule and Provider"]
  B --> D["04 Resume"]
  B --> E["05 Knowledge and RAG"]
  C --> F["06 Text Interview"]
  D --> F
  E --> F
  F --> G["07 Deployment and Operations"]
```

阶段 3、4、5 可在阶段 2 完成后并行开发；阶段 6 依赖它们的稳定接口；阶段 7 最后执行。

## 共享接口

后续任务必须复用以下接口名称，不得重新定义同义接口：

```python
class ProblemDetail(BaseModel):
    code: str
    title: str
    detail: str
    request_id: str

class JobRef(BaseModel):
    job_id: UUID
    status: Literal["PENDING", "PROCESSING", "COMPLETED", "FAILED", "CANCELLED"]

class ProviderFactory(Protocol):
    async def get_chat_model(self, provider_id: UUID | None) -> BaseChatModel: ...
    async def get_embedding_model(self, provider_id: UUID | None) -> Embeddings: ...

class ObjectStorage(Protocol):
    async def upload(self, key: str, body: BinaryIO, content_type: str) -> StoredObject: ...
    async def download(self, key: str) -> bytes: ...
    async def delete(self, key: str) -> None: ...

class DocumentParser(Protocol):
    async def parse(self, content: bytes, filename: str) -> ParsedDocument: ...

class PdfExporter(Protocol):
    async def render(self, report: ReportPayload) -> bytes: ...
```

任务标识固定为：

```text
resume:{resume_id}:analysis:{version}
knowledge:{knowledge_base_id}:ingestion:{version}
interview:{session_id}:questions:{version}
interview:{session_id}:evaluation:{version}
rag:{chat_session_id}
```

## HTTP 与 SSE 合同

- JSON 错误结构固定为 `code`、`title`、`detail`、`request_id`。
- 认证失败使用 401，无权限使用 403，不存在使用 404，冲突使用 409，限流使用 429。
- SSE event type 固定为 `metadata`、`content`、`citation`、`progress`、`done`、`error`。
- 每个 SSE event 包含 `event_id`、`request_id`、`type` 和 `data`。
- 客户端断开必须取消上游生成；已持久化的助手消息标记为 `partial` 或 `failed`。

## 统一验证策略

每个阶段运行 focused tests 后，还必须运行：

```bash
cd python-backend
uv run pytest
uv run ruff check src tests
uv run ruff format --check src tests
uv run mypy src

cd ../frontend
pnpm run typecheck
pnpm run test:unit -- --run
pnpm run build
```

涉及完整浏览器流程的阶段额外运行：

```bash
cd frontend
pnpm exec playwright test
```

## Release Gates

### Contract Gate

- OpenAPI 生成的 TypeScript 类型与工作树一致。
- JSON、multipart 和 SSE fixtures 在 Python 与 TypeScript 测试中同时通过。
- React 不包含绕过 typed API client 的业务请求。

### Data Gate

- Alembic 可在空 PostgreSQL/pgvector 数据库升级到 head，也可完整 downgrade 测试环境。
- 所有业务查询通过 ownership/tenant 过滤测试。
- Outbox 重复投递不会产生重复分析、问题、答案、消息或报告。
- pgvector 查询只返回 active version，并使用预期 HNSW index。

### Reliability Gate

- Web、Worker 或 Dispatcher 在 commit/publish 任意点崩溃后可恢复。
- LangGraph checkpoint 可恢复所有长工作流。
- S3、LLM、Embedding 和 Redis 不在数据库事务内。
- 失败任务可审计、可安全重放、不可泄露 PII。

### Security Gate

- 认证、权限、对象所有权、签名下载和 API key 加密测试通过。
- 文件类型伪装、超大文档、压缩炸弹、路径遍历和恶意文件名测试通过。
- 日志、trace、SSE 和错误响应不包含访问令牌、Provider 密钥或原始敏感简历内容。

### AI Quality Gate

- 固定评测集验证简历事实一致性、问题相关性、引用正确性和评分稳定性。
- 报告记录 prompt、model、provider、rubric、输入 hash 和运行版本。
- 模型失败、格式错误和限流具有确定的重试或失败语义。

### Performance Gate

- SSE time-to-first-content、任务排队时间、分析总耗时和向量检索延迟达到记录基线。
- Web event loop 不执行同步 S3、PDF/DOCX、ReportLab 或模型 SDK 调用。
- React 大型报告页面和面试页面通过浏览器性能 smoke test。

## Explicit Non-Goals

- 首期不实现语音面试、STT、TTS、实时音频和音频 WebSocket。
- 不实现旧后端兼容、旧数据库迁移、双后端切流或旧错误码复制。
- 不使用服务端模板或 Python UI 框架作为主前端。
- 不引入 Kafka、Milvus、Qdrant、Elasticsearch 或微服务拆分。
- 不在应用启动时自动建表、自动创建 pgvector index 或自动修改生产 schema。

## 推荐执行方式

1. 一次执行一份子计划，每个 Task 使用独立提交。
2. 阶段 3、4、5 可并行，但合并后必须重新运行共享数据库、OpenAPI 和前端类型测试。
3. 每个业务阶段都交付可操作的 React 页面，不把前端工作推迟到阶段 7。
4. 只有全部 Release Gates 通过后才执行生产发布。
