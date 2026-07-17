# 日程与 LLM Provider 实施计划

> **面向智能体执行者：** 必须使用 `superpowers:subagent-driven-development`（推荐）或 `superpowers:executing-plans`，逐项执行本计划。步骤使用复选框（`- [ ]`）语法跟踪。

**目标：** 实现面试日程和 LLM Provider 的 FastAPI 接口与 React 管理页面。

**架构：** Router 处理 HTTP 与依赖注入，Service 管理事务和业务状态，Repository 负责带所有权的数据访问。React 使用 generated API client、React hooks and Context 和 Tailwind CSS、lucide-react 构建管理界面。

**技术栈：** FastAPI、SQLAlchemy async、Pydantic、cryptography、React 18、React hooks and Context、React Big Calendar、Tailwind CSS、lucide-react、Vitest、Playwright。

**总计划：** [Python 简历分析与模拟面试平台](./2026-07-16-python-resume-interview-platform-zh-CN.md)

**前置依赖：** 完成 Tasks 1-9。

**产出：** 日程 API/UI、Provider API/UI、连接测试和多进程缓存失效。

## 全局约束

本计划继承总计划的全部 全局约束。

---

### 任务 10：实现面试日程 API 与 React 日历

**文件：**
- 新建： `python-backend/src/interview_guide/modules/interview_schedule/schemas.py`
- 新建： `python-backend/src/interview_guide/modules/interview_schedule/service.py`
- 新建： `python-backend/src/interview_guide/modules/interview_schedule/router.py`
- 新建： `python-backend/tests/api/test_schedule_api.py`
- 新建： `frontend/src/modules/schedule/api.ts`
- 新建： `frontend/src/modules/schedule/store.ts`
- 新建： `frontend/src/modules/schedule/types.ts`
- 新建： `frontend/src/pages/SchedulePage.tsx`
- 新建： `frontend/src/modules/schedule/components/ScheduleCalendar.tsx`
- 新建： `frontend/src/modules/schedule/components/ScheduleForm.tsx`
- 新建： `frontend/src/modules/schedule/__tests__/schedule.spec.ts`
- 新建： `frontend/tests/e2e/schedule.spec.ts`
- 修改： `python-backend/src/interview_guide/api/router.py`
- 修改： `frontend/src/constants/routes.ts`

**接口：**
- 产出： `/api/schedules` CRUD, paginated list and status transition endpoints.
- 产出：API 使用 UTC ISO 时间戳，React 按用户时区展示。

- [ ] **步骤 1：编写失败的日程 API 测试**

覆盖创建、详情、cursor/limit 列表、基于 version 的乐观更新、删除、所有权、无效时区、开始时间早于结束时间，以及 `PENDING -> COMPLETED|CANCELLED` 状态转换。过期 version 返回 409。

- [ ] **步骤 2：编写失败的 React 组件与 E2E 测试**

测试日历加载、时区转换、创建/编辑校验、冲突刷新和状态徽标。Playwright 创建并编辑日程，然后将其标记为完成。

- [ ] **步骤 3：运行测试并确认失败**

```bash
cd python-backend && uv run pytest tests/api/test_schedule_api.py -v
cd ../frontend && pnpm run test:unit -- --run src/modules/schedule
```

预期：出现 404 或导入失败。

- [ ] **步骤 4：实现 Service、路由与 React 模块**

Service 方法管理短事务并比较提交的 `version`。时间戳以 UTC 持久化。前端存储 ISO UTC，使用 `Intl.DateTimeFormat` 格式化，并单独发送浏览器 IANA 时区。

- [ ] **步骤 5：生成类型并验证**

```bash
cd python-backend && uv run pytest tests/api/test_schedule_api.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/schedule && pnpm exec playwright test tests/e2e/schedule.spec.ts
```

预期：通过。

- [ ] **步骤 6：提交日程功能**

```bash
git add python-backend/src/interview_guide/modules/interview_schedule python-backend/src/interview_guide/api/router.py python-backend/tests/api/test_schedule_api.py frontend/src/modules/schedule frontend/src/pages/SchedulePage.tsx frontend/src/constants frontend/tests/e2e/schedule.spec.ts frontend/src/api/generated.ts
git commit -m "feat: add interview schedule management"
```

---

### 任务 11：实现 Provider API、连通性测试与 React 设置页

**文件：**
- 新建： `python-backend/src/interview_guide/modules/llm_provider/schemas.py`
- 新建： `python-backend/src/interview_guide/modules/llm_provider/service.py`
- 新建： `python-backend/src/interview_guide/modules/llm_provider/router.py`
- 新建： `python-backend/src/interview_guide/modules/llm_provider/events.py`
- 新建： `python-backend/tests/api/test_provider_api.py`
- 新建： `python-backend/tests/integration/test_provider_invalidation.py`
- 新建： `frontend/src/modules/providers/api.ts`
- 新建： `frontend/src/modules/providers/store.ts`
- 新建： `frontend/src/modules/providers/types.ts`
- 新建： `frontend/src/pages/ProviderSettingsPage.tsx`
- 新建： `frontend/src/modules/providers/components/ProviderForm.tsx`
- 新建： `frontend/src/modules/providers/components/ProviderTable.tsx`
- 新建： `frontend/src/modules/providers/__tests__/providers.spec.ts`
- 新建： `frontend/tests/e2e/providers.spec.ts`
- 修改： `python-backend/src/interview_guide/api/router.py`

**接口：**
- 产出：Provider CRUD、脱敏详情、连接测试、启用/禁用，以及默认 Chat/Embedding 选择。
- 产出：用于缓存失效的 Redis Channel `provider.config.changed`。

- [ ] **步骤 1：编写失败的 Provider API 测试**

覆盖创建、脱敏获取/列表、更新时不替换省略的密钥、删除、默认项冲突、静态加密断言、所有权/管理员策略、本地 Provider 白名单和 SSRF 防护。响应绝不返回加密或解密后的密钥。

- [ ] **步骤 2：编写失败的多进程失效测试**

实例化两个 ProviderFactory 缓存，通过 Service 更新并发布 Provider ID，断言两个 Factory 都驱逐该条目。如果 Redis 不可用，60 秒 TTL 仍作为有界降级方案。

- [ ] **步骤 3：编写失败的 React 设置页测试**

验证密钥脱敏、编辑时空密钥表示不变、显式替换密钥操作、连接测试进度、默认标记和校验错误。

- [ ] **步骤 4：实现 Service 与连通性探测**

连通性测试构建带严格超时的临时客户端，并执行一次无害的模型列表请求或最小补全请求。除非 `allow_local=true`，否则拒绝解析出的 loopback、private 和 link-local IP。审计创建、更新、删除、设为默认和测试操作，但不记录密钥。

- [ ] **步骤 5：实现 React 设置页**

使用生成的请求/响应类型。密钥输入保持只写，并在提交后清空。不要把密钥值复制到 React hooks and Context 或浏览器存储。

- [ ] **步骤 6：验证 Provider 管理功能**

```bash
cd python-backend && uv run pytest tests/api/test_provider_api.py tests/integration/test_provider_invalidation.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/providers && pnpm exec playwright test tests/e2e/providers.spec.ts
```

预期：通过，Provider 网络调用均使用 Fake。

- [ ] **步骤 7：提交 Provider 功能**

```bash
git add python-backend/src/interview_guide/modules/llm_provider python-backend/tests frontend/src/modules/providers frontend/src/pages/ProviderSettingsPage.tsx frontend/tests/e2e/providers.spec.ts frontend/src/api/generated.ts
git commit -m "feat: add LLM provider settings"
```
