# 知识库、pgvector 与 RAG 实施计划

> **面向智能体执行者：** 必须使用 `superpowers:subagent-driven-development`（推荐）或 `superpowers:executing-plans`，逐项执行本计划。步骤使用复选框（`- [ ]`）语法跟踪。

**目标：** 使用 Python 原生 SQLAlchemy/pgvector 实现知识库摄取、版本化向量发布、检索、RAG SSE 会话和 React 知识库界面。

**架构：** 知识文档通过 Celery + LangGraph 异步解析、切块和 Embedding；pending chunks 全部成功后原子 promote。Web 进程负责权限过滤、检索和可取消的 SSE 生成，PostgreSQL 保存消息、引用和完成状态。

**技术栈：** pgvector-python、SQLAlchemy 2、Alembic、LangChain Documents/Embeddings、LangGraph、Celery、SSE-Starlette、React 18、React hooks and Context、React Virtuoso、react-markdown、Tailwind CSS、lucide-react、Vitest、Playwright。

**总计划：** [Python 简历分析与模拟面试平台](./2026-07-16-python-resume-interview-platform-zh-CN.md)

**前置依赖：** 完成 Tasks 1-9。

**产出：** KnowledgeVectorStore、ingestion workflow、知识库 API/UI、RAG session API、typed SSE client 和端到端测试。

## 全局约束

本计划继承总计划的全部 全局约束。

---

### 任务 15：实现 Python 原生 pgvector 存储与版本化摄取

**文件：**
- 新建： `python-backend/src/interview_guide/infrastructure/vector/models.py`
- 新建： `python-backend/src/interview_guide/infrastructure/vector/store.py`
- 新建： `python-backend/src/interview_guide/infrastructure/vector/splitter.py`
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/ingestion_graph.py`
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/tasks.py`
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/worker.py`
- 新建： `python-backend/alembic/versions/0004_pgvector_indexes.py`
- 新建： `python-backend/tests/integration/test_pgvector_store.py`
- 新建： `python-backend/tests/integration/test_knowledge_ingestion.py`
- 新建： `python-backend/tests/unit/vector/test_splitter.py`
- 修改： `python-backend/src/interview_guide/infrastructure/tasks/registry.py`

**接口：**
- 产出： `KnowledgeVectorStore.add_pending/promote/search/cleanup_job/delete_knowledge_base`.
- 产出：已注册 topic `knowledge.ingestion.requested`。

- [ ] **步骤 1：编写失败的向量 schema 与索引测试**

断言 `embedding vector(1024)`、HNSW `vector_cosine_ops`、`knowledge_base_id/status/version` 的 btree 索引、UUID 所有权列，以及运行时不存在 DDL。使用 `EXPLAIN (FORMAT JSON)` 断言代表性的 active-vector 查询能在种子数据集上使用预期索引。

- [ ] **步骤 2：编写失败的 pending、promote 与并发测试**

为两个任务添加 pending chunks，使其中一个失败、另一个 promote，并断言在 promote 之前检索只能看到先前 active version。为同一知识库启动两个摄取任务，使用行锁/咨询锁确保只有允许的最新版本变为 active。

- [ ] **步骤 3：编写失败的切分器测试**

Markdown 保留标题层级；PDF/DOCX 保留页码/段落；分块目标约为 800 tokens，并使用有界重叠。元数据包含源对象、文档 ID、页码、序号、内容哈希、Embedding 模型以及 job/version 标识。

- [ ] **步骤 4：实现 Alembic 向量 DDL**

只在 `0004_pgvector_indexes.py` 中创建向量索引。迁移验证扩展可用性并使用 cosine 运算。Store 方法使用参数化 SQLAlchemy 表达式和 `embedding.cosine_distance(query_vector)`；以 `1 - distance` 将距离转换为相似度。

- [ ] **步骤 5：实现摄取图**

节点依次为 `load_job`、`mark_processing`、`load_documents`、`parse_documents`、`split_documents`、`embed_batches`、`write_pending`、`promote_version`、`mark_completed`。Embedding 批大小可配置，默认为 10。失败时只清理当前任务。

- [ ] **步骤 6：验证向量与摄取行为**

```bash
cd python-backend
uv run alembic upgrade head
uv run pytest tests/unit/vector/test_splitter.py tests/integration/test_pgvector_store.py tests/integration/test_knowledge_ingestion.py -v
uv run alembic check
```

预期：通过。

- [ ] **步骤 7：提交向量基础设施**

```bash
git add python-backend/src/interview_guide/infrastructure/vector python-backend/src/interview_guide/modules/knowledge_base python-backend/src/interview_guide/infrastructure/tasks/registry.py python-backend/alembic/versions/0004_pgvector_indexes.py python-backend/tests
git commit -m "feat: add versioned pgvector ingestion"
```

---

### 任务 16：实现知识库管理 API 与 React UI

**文件：**
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/schemas.py`
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/service.py`
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/router.py`
- 新建： `python-backend/tests/api/test_knowledge_base_api.py`
- 新建： `python-backend/tests/integration/test_knowledge_cleanup.py`
- 新建： `frontend/src/modules/knowledge/api.ts`
- 新建： `frontend/src/modules/knowledge/store.ts`
- 新建： `frontend/src/modules/knowledge/types.ts`
- 新建： `frontend/src/pages/KnowledgeBaseListPage.tsx`
- 新建： `frontend/src/pages/KnowledgeBaseDetailPage.tsx`
- 新建： `frontend/src/modules/knowledge/components/KnowledgeUploader.tsx`
- 新建： `frontend/src/modules/knowledge/components/DocumentTable.tsx`
- 新建： `frontend/src/modules/knowledge/components/IngestionProgress.tsx`
- 新建： `frontend/src/modules/knowledge/__tests__/knowledge.spec.ts`
- 新建： `frontend/tests/e2e/knowledge-base.spec.ts`
- 修改： `python-backend/src/interview_guide/api/router.py`

**接口：**
- 产出：知识库 CRUD、文档上传/列表/下载/删除、摄取进度、重新索引和统计 API。

- [ ] **步骤 1：编写失败的管理 API 测试**

覆盖创建/列表/详情/更新/删除、分类/标签过滤、文档上传、202 JobRef、进度、重新索引版本、签名下载、统计和所有权。删除知识库时创建清理任务和 Outbox，而不是在 HTTP 请求内执行跨资源删除。

- [ ] **步骤 2：编写失败的清理测试**

验证清理操作以幂等方式删除文档、S3 对象、pending/active 向量、RAG 选择关联和 checkpoint。活动对话消息保留引用快照，但不保留指向已删除 chunk 的活动外键。

- [ ] **步骤 3：编写失败的 React 与 E2E 测试**

测试多文件上传、逐文档进度、失败重试、过滤、统计、重新索引和删除确认。Playwright 在摄取过程中刷新，并从 API 恢复进度。

- [ ] **步骤 4：实现 Service、路由与 React 模块**

每次 Repository 调用都包含所有者 ID。API 为摄取和清理返回 JobRef。UI 只轮询可见的活动任务，在后台标签页暂停轮询，且绝不把本地 React hooks and Context 状态视为权威来源。

- [ ] **步骤 5：验证知识库管理功能**

```bash
cd python-backend && uv run pytest tests/api/test_knowledge_base_api.py tests/integration/test_knowledge_cleanup.py tests/integration/test_knowledge_ingestion.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/knowledge && pnpm exec playwright test tests/e2e/knowledge-base.spec.ts
```

预期：通过。

- [ ] **步骤 6：提交知识库管理功能**

```bash
git add python-backend/src/interview_guide/modules/knowledge_base python-backend/tests frontend/src/modules/knowledge frontend/src/pages/KnowledgeBaseListPage.tsx frontend/src/pages/KnowledgeBaseDetailPage.tsx frontend/tests/e2e/knowledge-base.spec.ts frontend/src/api/generated.ts
git commit -m "feat: add knowledge base management"
```

---

### 任务 17：实现 RAG 会话、类型化 SSE 与 React 对话

**文件：**
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/rag_graph.py`
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/rag_service.py`
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/rag_router.py`
- 新建： `python-backend/src/interview_guide/modules/knowledge_base/rag_schemas.py`
- 新建： `python-backend/src/interview_guide/resources/prompts/rag_system.j2`
- 新建： `python-backend/src/interview_guide/resources/prompts/rag_query_rewrite.j2`
- 新建： `python-backend/src/interview_guide/resources/prompts/rag_answer.j2`
- 新建： `python-backend/tests/contract/test_rag_sse.py`
- 新建： `python-backend/tests/integration/test_rag_graph.py`
- 新建： `frontend/src/modules/rag/api.ts`
- 新建： `frontend/src/modules/rag/store.ts`
- 新建： `frontend/src/modules/rag/types.ts`
- 新建： `frontend/src/pages/RagChatPage.tsx`
- 新建： `frontend/src/modules/rag/components/ChatSessionList.tsx`
- 新建： `frontend/src/modules/rag/components/ChatComposer.tsx`
- 新建： `frontend/src/modules/rag/components/StreamingAnswer.tsx`
- 新建： `frontend/src/modules/rag/components/CitationList.tsx`
- 新建： `frontend/src/modules/rag/__tests__/stream.spec.ts`
- 新建： `frontend/tests/e2e/rag-chat.spec.ts`
- 修改： `python-backend/src/interview_guide/api/router.py`

**接口：**
- 产出：RAG 会话 CRUD 和 `POST /api/rag/sessions/{id}/messages/stream`。
- 产出：带 AbortSignal 和类型化 SSE reducer 的前端 `startRagStream()`。

- [ ] **步骤 1：编写失败的 SSE 字节合同测试**

断言 `text/event-stream`、空行边界、单调递增事件 ID、metadata 事件优先、零个或多个 content/citation 事件、恰好一个终态 done/error 事件，以及空闲期间的心跳注释。测试 Unicode 被拆分到多个网络分块的情况。

- [ ] **步骤 2：编写失败的 RAG 图测试**

节点依次为 `load_session`、`persist_user_message`、`rewrite_query`、`retrieve_owned_chunks`、`build_context`、`generate_stream`、`persist_assistant_message`。验证无跨所有者检索、上下文 token 预算、Prompt 注入分隔符、空检索、引用快照、消息幂等性和 checkpoint 恢复。

- [ ] **步骤 3：编写失败的取消与部分消息测试**

断开连接/AbortSignal 会取消生成、关闭模型迭代器，并把助手消息标记为 `PARTIAL`。内容发送后的错误产生 SSE error，而不是修改 HTTP 状态。重试创建一条关联失败尝试的新助手消息。

- [ ] **步骤 4：编写失败的 React 流测试**

以单字节和任意分块方式输入共享 fixture。验证内容聚合、事件 ID 去重、引用渲染、取消、重试，以及浏览器刷新后加载已持久化的部分消息。

- [ ] **步骤 5：实现 RAG 图与 SSE 适配器**

检索或流式传输期间不得持有 AsyncSession 事务。先持久化用户消息和占位助手消息。使用 `thread_id=rag:{session_id}`。通过 `request.is_disconnected()` 和生成器取消来停止上游工作。

- [ ] **步骤 6：实现 React 对话界面**

使用原生 Fetch/ReadableStream，而不是 EventSource，因为流请求是带 JSON 请求体的 POST。流状态保存在 React hooks and Context state 中，但导航/刷新时从 API 恢复权威消息。

- [ ] **步骤 7：端到端验证 RAG**

```bash
cd python-backend && uv run pytest tests/contract/test_rag_sse.py tests/integration/test_rag_graph.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/rag src/api && pnpm exec playwright test tests/e2e/rag-chat.spec.ts
```

预期：通过。

- [ ] **步骤 8：提交 RAG 功能**

```bash
git add python-backend/src/interview_guide/modules/knowledge_base python-backend/src/interview_guide/resources/prompts python-backend/tests frontend/src/modules/rag frontend/src/pages/RagChatPage.tsx frontend/tests/e2e/rag-chat.spec.ts frontend/src/api/generated.ts
git commit -m "feat: add streaming RAG chat"
```
