# Schedule and LLM Provider Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 实现面试日程和 LLM Provider 的 FastAPI 接口与 React 管理页面。

**Architecture:** Router 处理 HTTP 与依赖注入，Service 管理事务和业务状态，Repository 负责带所有权的数据访问。React 使用 generated API client、React hooks and Context 和 Tailwind CSS、lucide-react 构建管理界面。

**Tech Stack:** FastAPI、SQLAlchemy async、Pydantic、cryptography、React 18、React hooks and Context、React Big Calendar、Tailwind CSS、lucide-react、Vitest、Playwright。

**Master Plan:** [Python Resume Analysis and Mock Interview Platform](./2026-07-16-python-resume-interview-platform.md)

**Depends on:** 完成 Tasks 1-9。

**Produces:** 日程 API/UI、Provider API/UI、连接测试和多进程缓存失效。

## Global Constraints

本计划继承总计划的全部 Global Constraints。

---

### Task 10: Implement Interview Schedule API and React Calendar

**Files:**
- Create: `python-backend/src/interview_guide/modules/interview_schedule/schemas.py`
- Create: `python-backend/src/interview_guide/modules/interview_schedule/service.py`
- Create: `python-backend/src/interview_guide/modules/interview_schedule/router.py`
- Create: `python-backend/tests/api/test_schedule_api.py`
- Create: `frontend/src/modules/schedule/api.ts`
- Create: `frontend/src/modules/schedule/store.ts`
- Create: `frontend/src/modules/schedule/types.ts`
- Create: `frontend/src/pages/SchedulePage.tsx`
- Create: `frontend/src/modules/schedule/components/ScheduleCalendar.tsx`
- Create: `frontend/src/modules/schedule/components/ScheduleForm.tsx`
- Create: `frontend/src/modules/schedule/__tests__/schedule.spec.ts`
- Create: `frontend/tests/e2e/schedule.spec.ts`
- Modify: `python-backend/src/interview_guide/api/router.py`
- Modify: `frontend/src/constants/routes.ts`

**Interfaces:**
- Produces: `/api/schedules` CRUD, paginated list and status transition endpoints.
- Produces: UTC ISO timestamps over API and user-timezone presentation in React.

- [ ] **Step 1: Write failing schedule API tests**

Cover create, detail, cursor/limit list, optimistic update by version, delete, ownership, invalid timezone, start-before-end, and transitions `PENDING -> COMPLETED|CANCELLED`. A stale version returns 409.

- [ ] **Step 2: Write failing React component and E2E tests**

Test calendar loading, timezone conversion, create/edit validation, conflict refresh and status badges. Playwright creates a schedule, edits it and marks it complete.

- [ ] **Step 3: Run tests and confirm failures**

```bash
cd python-backend && uv run pytest tests/api/test_schedule_api.py -v
cd ../frontend && pnpm run test:unit -- --run src/modules/schedule
```

Expected: 404/import failures.

- [ ] **Step 4: Implement services, routes and React module**

Service methods own short transactions and compare the submitted `version`. Persist timestamps in UTC. Frontend stores ISO UTC, formats with `Intl.DateTimeFormat`, and sends the browser IANA timezone separately.

- [ ] **Step 5: Generate types and verify**

```bash
cd python-backend && uv run pytest tests/api/test_schedule_api.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/schedule && pnpm exec playwright test tests/e2e/schedule.spec.ts
```

Expected: PASS.

- [ ] **Step 6: Commit schedule feature**

```bash
git add python-backend/src/interview_guide/modules/interview_schedule python-backend/src/interview_guide/api/router.py python-backend/tests/api/test_schedule_api.py frontend/src/modules/schedule frontend/src/pages/SchedulePage.tsx frontend/src/constants frontend/tests/e2e/schedule.spec.ts frontend/src/api/generated.ts
git commit -m "feat: add interview schedule management"
```

---

### Task 11: Implement Provider API, Connectivity Test and React Settings

**Files:**
- Create: `python-backend/src/interview_guide/modules/llm_provider/schemas.py`
- Create: `python-backend/src/interview_guide/modules/llm_provider/service.py`
- Create: `python-backend/src/interview_guide/modules/llm_provider/router.py`
- Create: `python-backend/src/interview_guide/modules/llm_provider/events.py`
- Create: `python-backend/tests/api/test_provider_api.py`
- Create: `python-backend/tests/integration/test_provider_invalidation.py`
- Create: `frontend/src/modules/providers/api.ts`
- Create: `frontend/src/modules/providers/store.ts`
- Create: `frontend/src/modules/providers/types.ts`
- Create: `frontend/src/pages/ProviderSettingsPage.tsx`
- Create: `frontend/src/modules/providers/components/ProviderForm.tsx`
- Create: `frontend/src/modules/providers/components/ProviderTable.tsx`
- Create: `frontend/src/modules/providers/__tests__/providers.spec.ts`
- Create: `frontend/tests/e2e/providers.spec.ts`
- Modify: `python-backend/src/interview_guide/api/router.py`

**Interfaces:**
- Produces: provider CRUD, masked detail, connection test, enable/disable and default chat/embedding selection.
- Produces: Redis channel `provider.config.changed` for cache invalidation.

- [ ] **Step 1: Write failing Provider API tests**

Cover create, masked get/list, update without replacing an omitted key, delete, default conflicts, encrypted-at-rest assertion, ownership/admin policy, local-provider allowlist and SSRF protection. Responses never return encrypted or decrypted keys.

- [ ] **Step 2: Write failing multi-process invalidation test**

Instantiate two ProviderFactory caches, update through the service, publish the provider ID and assert both factories evict it. If Redis is unavailable, the 60-second TTL remains a bounded fallback.

- [ ] **Step 3: Write failing React settings tests**

Verify masked keys, blank key on edit means unchanged, explicit replace-key action, connection-test progress, default markers and validation errors.

- [ ] **Step 4: Implement service and connectivity probe**

Connectivity tests build a temporary client with strict timeout and one harmless model-list or minimal completion request. Reject resolved loopback/private/link-local IPs unless `allow_local=true`. Audit create/update/delete/default/test without recording secrets.

- [ ] **Step 5: Implement React settings**

Use generated request/response types. Keep secret inputs write-only and clear them after submission. Do not copy secret values into React hooks and Context or browser storage.

- [ ] **Step 6: Verify Provider management**

```bash
cd python-backend && uv run pytest tests/api/test_provider_api.py tests/integration/test_provider_invalidation.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/providers && pnpm exec playwright test tests/e2e/providers.spec.ts
```

Expected: PASS with provider network calls faked.

- [ ] **Step 7: Commit Provider feature**

```bash
git add python-backend/src/interview_guide/modules/llm_provider python-backend/tests frontend/src/modules/providers frontend/src/pages/ProviderSettingsPage.tsx frontend/tests/e2e/providers.spec.ts frontend/src/api/generated.ts
git commit -m "feat: add LLM provider settings"
```
