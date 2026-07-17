# Python 简历分析与模拟面试平台设计

## 1. 目标与边界

本项目从零构建简历分析、知识库检索、文本模拟面试和评估报告平台。后端仅使用 Python 技术栈，不存在 Java、Spring Boot、Spring AI、Hibernate、Java 数据兼容或双后端迁移需求。

前端采用 React 18 + TypeScript。这里的“Python 项目技术栈”指以 Python/FastAPI 为核心后端，并选择与 FastAPI 配合成熟、适合复杂交互的 React 工程，而不是强制在浏览器端使用 Python UI 框架。

首期范围包括：

- 用户上传 PDF、DOCX、TXT 或 Markdown 简历并异步生成结构化分析。
- 用户维护岗位描述、知识库和模型供应商配置。
- 系统基于简历、岗位描述和技能模板生成文本面试问题。
- 用户提交答案后异步评估并生成可查看、可导出的报告。
- 知识库支持 pgvector 检索和带引用的 SSE 流式问答。
- 系统提供任务恢复、幂等、观测、权限隔离、备份和部署能力。

首期不包含：

- 语音识别、语音合成、实时音频和语音 WebSocket。
- Java 合同提取、Java 数据兼容、Spring AI 向量表兼容或 Java 回滚。
- 微服务拆分、Kafka、Milvus、Qdrant 或 Kubernetes 强制部署。

## 2. 技术栈

### 2.1 后端与基础设施

- Python 3.13。
- FastAPI、Uvicorn、Pydantic v2 和 pydantic-settings。
- SQLAlchemy 2 async、Alembic、asyncpg、PostgreSQL 和 pgvector。
- Celery 与 Redis；Redis 作为 broker，PostgreSQL 业务表作为任务状态事实来源。
- LangChain、LangGraph 和 PostgreSQL checkpointer。
- boto3 与 RustFS/S3-compatible object storage。
- PyMuPDF、python-docx 和 ReportLab。
- structlog、OpenTelemetry 和 Prometheus metrics。
- pytest、pytest-asyncio、HTTPX、Testcontainers、Ruff 和 mypy。

### 2.2 前端

- React 18、TypeScript、Vite。
- React Router、React hooks and Context、Tailwind CSS、lucide-react。
- 按页面需要引入 Snailclimb/interview-guide 已采用的前端库：React Big Calendar 用于面试日程，React Virtuoso 用于长 RAG 对话虚拟列表，Recharts 用于评分与报告图表，react-markdown/remark-gfm 用于 Markdown 答案渲染。
- 参考 Snailclimb/interview-guide 的 React 前端组织：`api/` 放请求客户端，`types/` 放共享类型，`pages/` 放页面，`components/` 放复用组件，`hooks/` 放业务 hooks，`constants/` 放路由和常量。
- 原生 Fetch、ReadableStream 和 TextDecoder 处理 POST SSE。
- 由 FastAPI OpenAPI 文档生成 TypeScript API 类型和客户端边界。
- Vitest、React Testing Library 和 Playwright。

## 3. 总体架构

系统采用模块化单体和独立 Worker。代码按业务模块组织，基础设施通过清晰端口提供能力。

运行单元包括：

- `frontend`：React 单页应用，由 Nginx 提供静态资源。
- `web`：FastAPI JSON、multipart 和 SSE 服务。
- `worker`：Celery 执行简历解析、知识库摄取、问题生成和答案评估。
- `dispatcher`：扫描 Transactional Outbox 并投递 Celery 任务。
- `postgres`：业务数据、任务状态、Outbox、LangGraph checkpoint 和 pgvector。
- `redis`：Celery broker、限流和短期缓存。
- `object-storage`：原始文件和导出报告。

后端目录按业务能力组织：

```text
python-backend/
  src/interview_guide/
    api/
    core/
    infrastructure/
      db/
      tasks/
      storage/
      llm/
      vector/
      observability/
    modules/
      auth/
      resume/
      knowledge_base/
      interview/
      interview_schedule/
      llm_provider/
  tests/
frontend/
  src/
    api/
    components/
    constants/
    hooks/
    pages/
    types/
    utils/
  tests/
```

## 4. 数据与任务模型

PostgreSQL 是业务事实来源。Celery result backend 不保存最终业务状态。

所有长任务具有以下字段：

- `job_id`：一次任务的唯一标识。
- `entity_id`：简历、知识库或面试会话标识。
- `job_type`：任务类型。
- `version`：同一实体的运行版本。
- `status`：`PENDING`、`PROCESSING`、`COMPLETED`、`FAILED` 或 `CANCELLED`。
- `attempt_count`、`error_code`、`error_message`、`created_at`、`started_at`、`finished_at`。

数据库事务同时写入业务状态与 Outbox。Dispatcher 成功投递后标记 Outbox 记录；重复投递由 `(job_type, entity_id, version)` 唯一约束和任务幂等检查吸收。

LangGraph `thread_id` 必须包含业务 ID、工作流名称和运行版本，例如：

```text
resume:{resume_id}:analysis:{version}
knowledge:{knowledge_base_id}:ingestion:{version}
interview:{session_id}:questions:{version}
interview:{session_id}:evaluation:{version}
rag:{chat_session_id}
```

Checkpoint 只保存工作流运行状态；业务实体、消息、答案和报告仍保存在业务表中。

## 5. 核心流程

### 5.1 简历分析

1. React 上传文件。
2. FastAPI 校验所有权、扩展名、MIME、magic bytes、大小和摘要。
3. 文件写入私有 S3 object；数据库事务创建 Resume、AnalysisJob 和 Outbox。
4. Celery Worker 启动 LangGraph：加载对象、解析、标准化、结构化分析、保存报告、完成任务。
5. React 通过任务状态接口轮询或订阅进度，并加载结构化报告。

解析和 LLM 调用不在上传请求或数据库事务中执行。重复文件通过用户范围内的 SHA-256 唯一规则处理。

### 5.2 知识库与 RAG

知识库文件通过异步任务完成解析、切块、Embedding 和 pgvector 发布。新版本先写入 pending job，全部完成后在短事务中 promote；失败只删除当前 job 的 pending vectors。

RAG 请求在 Web 进程中执行检索和流式生成。用户消息和未完成助手消息先持久化；成功时保存完整内容、引用和完成状态，取消或失败时保留明确的 partial/error 状态。

### 5.3 模拟面试

创建会话时保存简历、岗位描述、技能模板、问题数量和生成版本。问题生成通过 Celery + LangGraph 异步执行。

答题接口同步保存答案并使用客户端幂等键避免重复提交。完成会话的事务同时写入 EvaluationJob 和 Outbox。评估任务按稳定 batch ID 分批并受并发限制，聚合时按固定 rubric 和权重产生可复现报告。

每份报告保存 prompt version、model、provider、输入 hash、rubric version 和生成时间。

## 6. API 与前端协议

JSON API 使用正常 HTTP 状态码：

- `200/201/204`：成功。
- `400/422`：请求或业务校验失败。
- `401/403`：未认证或无权访问。
- `404`：资源不存在。
- `409`：重复、版本冲突或非法状态转换。
- `429`：限流。
- `500/502/503/504`：服务端或上游故障。

错误响应统一为 `ProblemDetail`：

```json
{
  "code": "RESUME_NOT_FOUND",
  "title": "Resume not found",
  "detail": "The requested resume does not exist or is not accessible.",
  "request_id": "req_..."
}
```

SSE 事件使用稳定联合类型：`metadata`、`content`、`citation`、`progress`、`done`、`error`。每个事件包含 `event_id`、`request_id`、`type` 和 `data`。客户端断开时取消上游 Graph/LLM 调用，并把未完成消息标记为 partial。

FastAPI OpenAPI 是前后端 JSON API 的合同来源。CI 生成 TypeScript 类型并验证工作树无差异。SSE 联合类型在后端 Pydantic 和前端 TypeScript 中分别定义，并通过共享 JSON fixtures 做字节级合同测试。

## 7. 安全与隐私

- 每个简历、知识库、面试会话、答案和报告都带用户或租户所有权，Repository 查询必须包含所有权条件。
- 认证使用短期访问令牌和可轮换刷新令牌；密码使用 Argon2 哈希。
- S3 对象保持私有，只通过短期签名 URL 下载。
- 文件解析限制页数、解压后大小、处理时间和内存；解析在 Worker 中执行。
- Provider API key 加密保存，只在模型客户端构造期间短暂解密，不进入日志、异常、checkpoint 或任务参数。
- 日志、trace、错误和模型观测数据执行 PII 脱敏。
- 删除流程覆盖业务行、对象存储、向量、checkpoint 和过期导出物，并保留不含内容的审计记录。

## 8. 可观测性与错误处理

HTTP、Celery、LangGraph 和外部调用传播 `request_id`、`job_id`、`thread_id` 和 `user_id`。日志使用结构化 JSON；指标覆盖请求延迟、任务队列时间、任务耗时、重试、LLM token、模型延迟、SSE 首块时间和 pgvector 查询时间。

错误按是否可重试分类。超时、临时网络错误和服务不可用允许有限指数退避；认证失败、输入错误、实体删除和状态冲突不重试。达到上限后任务进入 FAILED，记录脱敏错误，并写入 DLQ/失败任务表供运维重放。

## 9. 测试策略

后端测试包括：

- 单元测试：状态转换、幂等键、Prompt rendering、结构化输出、切分、评分聚合和重试分类。
- API 测试：HTTP 状态、ProblemDetail、权限、multipart 和 SSE 字节合同。
- 集成测试：Testcontainers PostgreSQL/pgvector、Redis 和 S3-compatible storage。
- Graph 测试：Fake ChatModel、Fake Embeddings、checkpoint 恢复、重复投递、取消和故障注入。
- AI 评测：固定简历、岗位描述、答案和 rubric 数据集，验证结构完整性、事实一致性和评分稳定性。

前端测试包括：

- Vitest 与 React Testing Library 验证组件、React hooks and Context state、SSE reducer 和错误展示。
- Playwright 验证登录、简历上传、任务进度、报告查看、知识库问答、模拟面试、会话恢复和导出。
- 同一测试环境中使用 Fake LLM/Embedding，默认 CI 不依赖付费模型。

## 10. 部署与发布

开发环境使用 Docker Compose 启动 PostgreSQL/pgvector、Redis、RustFS、Web、Worker、Dispatcher 和前端。生产镜像使用非 root 用户、只读应用文件、独立健康检查和固定锁文件。

Web 与 Worker 分别扩缩容。Alembic migration 由独立部署步骤执行，应用启动不自动变更 schema。Nginx 为 SSE 禁用 buffering，配置读取超时和上传大小限制。

发布门禁包括：数据库迁移、API/SSE 合同、后端与前端测试、Playwright smoke、Outbox 重放、任务恢复、备份恢复、pgvector 查询计划和性能基线。

## 11. 计划文档重构

实施计划继续拆成七个阶段计划和一个总索引：

1. Foundation：工程、认证、HTTP 合同、数据库和质量门禁。
2. Data and AI Infrastructure：Repository、Provider、Prompt、LangGraph、Celery、Outbox、S3、解析和 PDF。
3. Schedule and Provider：面试日程、模型供应商 API 及 React 管理页面。
4. Resume：上传、异步解析分析、任务进度、报告和 React 页面。
5. Knowledge and RAG：pgvector、摄取、检索、SSE 会话和 React 页面。
6. Text Interview：问题生成、答题、评估、报告和 React 面试页面。
7. Deployment and Operations：容器、Nginx、观测、备份、性能和发布门禁。

总索引统一定义技术栈、全局约束、共享接口、任务身份、错误和 SSE 合同。各阶段计划只实现自身交付物，并包含精确路径、测试、验证命令和提交边界。
