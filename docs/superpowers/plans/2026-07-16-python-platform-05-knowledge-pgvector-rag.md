# Knowledge Base, pgvector and RAG Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 使用 Python 原生 SQLAlchemy/pgvector 实现知识库摄取、版本化向量发布、检索、RAG SSE 会话和 React 知识库界面。

**Architecture:** 知识文档通过 Celery + LangGraph 异步解析、切块和 Embedding；pending chunks 全部成功后原子 promote。Web 进程负责权限过滤、检索和可取消的 SSE 生成，PostgreSQL 保存消息、引用和完成状态。

**Tech Stack:** pgvector-python、SQLAlchemy 2、Alembic、LangChain Documents/Embeddings、LangGraph、Celery、SSE-Starlette、React 18、React hooks and Context、React Virtuoso、react-markdown、Tailwind CSS、lucide-react、Vitest、Playwright。

**Master Plan:** [Python Resume Analysis and Mock Interview Platform](./2026-07-16-python-resume-interview-platform.md)

**Depends on:** 完成 Tasks 1-9。

**Produces:** KnowledgeVectorStore、ingestion workflow、知识库 API/UI、RAG session API、typed SSE client 和端到端测试。

## Global Constraints

本计划继承总计划的全部 Global Constraints。

---

### Task 15: Implement Python-Native pgvector Store and Versioned Ingestion

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/vector/models.py`
- Create: `python-backend/src/interview_guide/infrastructure/vector/store.py`
- Create: `python-backend/src/interview_guide/infrastructure/vector/splitter.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/ingestion_graph.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/tasks.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/worker.py`
- Create: `python-backend/alembic/versions/0004_pgvector_indexes.py`
- Create: `python-backend/tests/integration/test_pgvector_store.py`
- Create: `python-backend/tests/integration/test_knowledge_ingestion.py`
- Create: `python-backend/tests/unit/vector/test_splitter.py`
- Modify: `python-backend/src/interview_guide/infrastructure/tasks/registry.py`

**Interfaces:**
- Produces: `KnowledgeVectorStore.add_pending/promote/search/cleanup_job/delete_knowledge_base`.
- Produces: registered topic `knowledge.ingestion.requested`.

- [ ] **Step 1: Write failing vector schema and index tests**

Assert `embedding vector(1024)`, HNSW `vector_cosine_ops`, btree indexes for `knowledge_base_id/status/version`, UUID ownership columns and no runtime DDL. Use `EXPLAIN (FORMAT JSON)` to assert a representative active-vector query can use the expected indexes with a seeded dataset.

- [ ] **Step 2: Write failing pending/promote/concurrency tests**

Add pending chunks for two jobs, fail one, promote the other and assert searches see only the previous active version until promotion. Start two ingestion jobs for one knowledge base and use row/advisory locking so only the newest allowed version becomes active.

- [ ] **Step 3: Write failing splitter tests**

Markdown preserves heading hierarchy; PDF/DOCX retains page/paragraph; chunks target approximately 800 tokens with bounded overlap. Metadata contains source object, document ID, page, ordinal, content hash, embedding model and job/version identifiers.

- [ ] **Step 4: Implement Alembic vector DDL**

Create vector indexes only in `0004_pgvector_indexes.py`. Migration verifies extension availability and uses cosine operations. Store methods use parameterized SQLAlchemy expressions and `embedding.cosine_distance(query_vector)`; convert distance to similarity as `1 - distance`.

- [ ] **Step 5: Implement ingestion graph**

Nodes are `load_job`, `mark_processing`, `load_documents`, `parse_documents`, `split_documents`, `embed_batches`, `write_pending`, `promote_version`, `mark_completed`. Embedding batch size is configurable and defaults to 10. Failure cleans only the current job.

- [ ] **Step 6: Verify vector and ingestion behavior**

```bash
cd python-backend
uv run alembic upgrade head
uv run pytest tests/unit/vector/test_splitter.py tests/integration/test_pgvector_store.py tests/integration/test_knowledge_ingestion.py -v
uv run alembic check
```

Expected: PASS.

- [ ] **Step 7: Commit vector infrastructure**

```bash
git add python-backend/src/interview_guide/infrastructure/vector python-backend/src/interview_guide/modules/knowledge_base python-backend/src/interview_guide/infrastructure/tasks/registry.py python-backend/alembic/versions/0004_pgvector_indexes.py python-backend/tests
git commit -m "feat: add versioned pgvector ingestion"
```

---

### Task 16: Implement Knowledge Base Management API and React UI

**Files:**
- Create: `python-backend/src/interview_guide/modules/knowledge_base/schemas.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/service.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/router.py`
- Create: `python-backend/tests/api/test_knowledge_base_api.py`
- Create: `python-backend/tests/integration/test_knowledge_cleanup.py`
- Create: `frontend/src/modules/knowledge/api.ts`
- Create: `frontend/src/modules/knowledge/store.ts`
- Create: `frontend/src/modules/knowledge/types.ts`
- Create: `frontend/src/pages/KnowledgeBaseListPage.tsx`
- Create: `frontend/src/pages/KnowledgeBaseDetailPage.tsx`
- Create: `frontend/src/modules/knowledge/components/KnowledgeUploader.tsx`
- Create: `frontend/src/modules/knowledge/components/DocumentTable.tsx`
- Create: `frontend/src/modules/knowledge/components/IngestionProgress.tsx`
- Create: `frontend/src/modules/knowledge/__tests__/knowledge.spec.ts`
- Create: `frontend/tests/e2e/knowledge-base.spec.ts`
- Modify: `python-backend/src/interview_guide/api/router.py`

**Interfaces:**
- Produces: knowledge-base CRUD, document upload/list/download/delete, ingestion progress, re-index and stats APIs.

- [ ] **Step 1: Write failing management API tests**

Cover create/list/detail/update/delete, category/tag filters, document upload, 202 JobRef, progress, re-index version, signed download, stats and ownership. Deleting a knowledge base creates cleanup job and Outbox rather than performing cross-resource deletion inside the HTTP request.

- [ ] **Step 2: Write failing cleanup tests**

Verify cleanup removes documents, S3 objects, pending/active vectors, RAG selection links and checkpoints idempotently. Active chat messages retain citation snapshots but no live foreign keys to deleted chunks.

- [ ] **Step 3: Write failing React and E2E tests**

Test multiple upload, per-document progress, failed retry, filters, stats, re-index and delete confirmation. Playwright refreshes mid-ingestion and restores progress from the API.

- [ ] **Step 4: Implement services, routes and React module**

Every Repository call includes owner ID. API returns JobRef for ingestion and cleanup. UI polls only visible active jobs, pauses polling in background tabs and never treats local React hooks and Context state as authoritative.

- [ ] **Step 5: Verify knowledge management**

```bash
cd python-backend && uv run pytest tests/api/test_knowledge_base_api.py tests/integration/test_knowledge_cleanup.py tests/integration/test_knowledge_ingestion.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/knowledge && pnpm exec playwright test tests/e2e/knowledge-base.spec.ts
```

Expected: PASS.

- [ ] **Step 6: Commit knowledge management**

```bash
git add python-backend/src/interview_guide/modules/knowledge_base python-backend/tests frontend/src/modules/knowledge frontend/src/pages/KnowledgeBaseListPage.tsx frontend/src/pages/KnowledgeBaseDetailPage.tsx frontend/tests/e2e/knowledge-base.spec.ts frontend/src/api/generated.ts
git commit -m "feat: add knowledge base management"
```

---

### Task 17: Implement RAG Sessions, Typed SSE and React Chat

**Files:**
- Create: `python-backend/src/interview_guide/modules/knowledge_base/rag_graph.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/rag_service.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/rag_router.py`
- Create: `python-backend/src/interview_guide/modules/knowledge_base/rag_schemas.py`
- Create: `python-backend/src/interview_guide/resources/prompts/rag_system.j2`
- Create: `python-backend/src/interview_guide/resources/prompts/rag_query_rewrite.j2`
- Create: `python-backend/src/interview_guide/resources/prompts/rag_answer.j2`
- Create: `python-backend/tests/contract/test_rag_sse.py`
- Create: `python-backend/tests/integration/test_rag_graph.py`
- Create: `frontend/src/modules/rag/api.ts`
- Create: `frontend/src/modules/rag/store.ts`
- Create: `frontend/src/modules/rag/types.ts`
- Create: `frontend/src/pages/RagChatPage.tsx`
- Create: `frontend/src/modules/rag/components/ChatSessionList.tsx`
- Create: `frontend/src/modules/rag/components/ChatComposer.tsx`
- Create: `frontend/src/modules/rag/components/StreamingAnswer.tsx`
- Create: `frontend/src/modules/rag/components/CitationList.tsx`
- Create: `frontend/src/modules/rag/__tests__/stream.spec.ts`
- Create: `frontend/tests/e2e/rag-chat.spec.ts`
- Modify: `python-backend/src/interview_guide/api/router.py`

**Interfaces:**
- Produces: RAG session CRUD and `POST /api/rag/sessions/{id}/messages/stream`.
- Produces: frontend `startRagStream()` with AbortSignal and typed SSE reducer.

- [ ] **Step 1: Write failing SSE byte-contract tests**

Assert `text/event-stream`, blank-line boundaries, monotonic event IDs, metadata first, zero or more content/citation events, exactly one terminal done/error event and heartbeat comments during idle periods. Test Unicode split across network chunks.

- [ ] **Step 2: Write failing RAG graph tests**

Nodes are `load_session`, `persist_user_message`, `rewrite_query`, `retrieve_owned_chunks`, `build_context`, `generate_stream`, `persist_assistant_message`. Verify no cross-owner retrieval, context token budget, prompt-injection delimiters, empty retrieval, citation snapshots, message idempotency and checkpoint recovery.

- [ ] **Step 3: Write failing cancellation and partial-message tests**

Disconnect/AbortSignal cancels generation, closes the model iterator and marks assistant message `PARTIAL`. Error after content produces SSE error rather than changing HTTP status. Retry creates a new assistant message linked to the failed attempt.

- [ ] **Step 4: Write failing React stream tests**

Feed shared fixtures in single-byte and arbitrary chunks. Verify content aggregation, deduplicated event IDs, citation rendering, cancellation, retry and browser refresh loading persisted partial messages.

- [ ] **Step 5: Implement RAG graph and SSE adapter**

Do not hold an AsyncSession transaction while retrieving or streaming. Persist user and placeholder assistant message first. `thread_id=rag:{session_id}`. Use `request.is_disconnected()` and generator cancellation to stop upstream work.

- [ ] **Step 6: Implement React chat**

Use native Fetch/ReadableStream, not EventSource, because the stream request is POST with a JSON body. Keep stream state in a React hooks and Context state but restore canonical messages from API on navigation/refresh.

- [ ] **Step 7: Verify RAG end to end**

```bash
cd python-backend && uv run pytest tests/contract/test_rag_sse.py tests/integration/test_rag_graph.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/rag src/api && pnpm exec playwright test tests/e2e/rag-chat.spec.ts
```

Expected: PASS.

- [ ] **Step 8: Commit RAG feature**

```bash
git add python-backend/src/interview_guide/modules/knowledge_base python-backend/src/interview_guide/resources/prompts python-backend/tests frontend/src/modules/rag frontend/src/pages/RagChatPage.tsx frontend/tests/e2e/rag-chat.spec.ts frontend/src/api/generated.ts
git commit -m "feat: add streaming RAG chat"
```
