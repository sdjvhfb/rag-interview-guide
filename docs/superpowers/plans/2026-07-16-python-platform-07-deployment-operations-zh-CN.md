# 部署与运维实施计划

> **面向智能体执行者：** 必须使用 `superpowers:subagent-driven-development`（推荐）或 `superpowers:executing-plans`，逐项执行本计划。步骤使用复选框（`- [ ]`）语法跟踪。

**目标：** 将 FastAPI、React、Celery 和依赖服务容器化，建立 Nginx、观测、备份恢复、全链路 E2E、性能基线和生产发布门禁。

**架构：** Frontend、Web、Worker 和 Dispatcher 使用独立容器与扩缩容策略。Alembic 由独立 migration job 执行；Nginx 提供同源入口、静态资源和 SSE 代理；OpenTelemetry/Prometheus/结构化日志贯穿 HTTP、Celery、LangGraph 和外部调用。

**技术栈：** Docker、Docker Compose、Nginx、Uvicorn、Celery、OpenTelemetry、Prometheus、structlog、Playwright、pytest、Vitest。

**总计划：** [Python 简历分析与模拟面试平台](./2026-07-16-python-resume-interview-platform-zh-CN.md)

**前置依赖：** 完成 Tasks 1-21。

**产出：** 生产镜像、运行拓扑、健康检查、备份恢复、观测面板、端到端验证和发布 runbook。

## 全局约束

本计划继承总计划的全部 全局约束。

---

### 任务 22：容器化 Frontend、Web、Worker 与 Dispatcher

**文件：**
- 新建： `python-backend/Dockerfile`
- 新建： `frontend/Dockerfile`
- 新建： `docker-compose.yml`
- 新建： `docker-compose.dev.yml`
- 新建： `docker/nginx/platform.conf`
- 新建： `python-backend/src/interview_guide/cli.py`
- 新建： `python-backend/tests/operations/test_readiness.py`
- 新建： `scripts/smoke-compose.ps1`
- 新建： `scripts/smoke-compose.sh`

**接口：**
- 产出： `frontend`, `web`, `worker`, `dispatcher`, `migrate`, `postgres`, `redis`, `rustfs` services.
- 产出： `/health/live` and dependency-aware `/health/ready`.

- [ ] **步骤 1：编写失败的就绪检查测试**

Liveness 不依赖外部服务即可成功。Readiness 以短超时检查 PostgreSQL、Redis 和 S3；任何必需依赖不可用时返回 503 ProblemDetail。Worker/Dispatcher 使用命令级健康检查，而不是 Web 端点。

- [ ] **步骤 2：编写 Compose 配置断言**

```bash
docker compose -f docker-compose.yml config
```

生成的配置必须为 Web、Worker 和 Dispatcher 提供不同命令；只有 `migrate` 运行 Alembic；密钥来自环境变量/文件挂载；应用容器使用非 root 用户，且不挂载 Docker socket。

- [ ] **步骤 3：构建生产镜像**

后端使用多阶段 Python 3.13 slim 镜像，根据 `uv.lock` 安装生产依赖，复制包资源，并以非特权用户运行。前端使用 `pnpm install --frozen-lockfile && pnpm run build` 构建，由 Nginx 提供不可变哈希资源。

- [ ] **步骤 4：配置同源 Nginx**

将 `/api/` 和 `/health/` 路由到 Web，其余所有路由使用 React history fallback。SSE 配置 `proxy_buffering off`、`proxy_cache off`、`X-Accel-Buffering no`、足够的 `proxy_read_timeout` 和 HTTP/1.1。显式设置上传请求体限制与安全响应头。

- [ ] **步骤 5：运行容器冒烟测试**

```bash
docker compose up -d --build
docker compose run --rm migrate
pwsh scripts/smoke-compose.ps1
```

Linux CI 运行 `bash scripts/smoke-compose.sh`。冒烟流程完成注册、登录、就绪检查、上传一个 fixture，并确认 Worker/Dispatcher 健康。

- [ ] **步骤 6：提交部署拓扑**

```bash
git add python-backend/Dockerfile frontend/Dockerfile docker-compose.yml docker-compose.dev.yml docker scripts python-backend/src/interview_guide/cli.py python-backend/tests/operations
git commit -m "chore: containerize platform services"
```

---

### 任务 23：添加可观测性、备份、恢复与运维手册

**文件：**
- 新建： `python-backend/src/interview_guide/infrastructure/observability/logging.py`
- 新建： `python-backend/src/interview_guide/infrastructure/observability/tracing.py`
- 新建： `python-backend/src/interview_guide/infrastructure/observability/metrics.py`
- 新建： `python-backend/tests/operations/test_log_redaction.py`
- 新建： `python-backend/tests/operations/test_trace_context.py`
- 新建： `python-backend/tests/operations/test_metrics.py`
- 新建： `deploy/prometheus/prometheus.yml`
- 新建： `deploy/grafana/dashboards/platform.json`
- 新建： `scripts/backup.ps1`
- 新建： `scripts/backup.sh`
- 新建： `scripts/restore.ps1`
- 新建： `scripts/restore.sh`
- 新建： `docs/python-platform-runbook.md`
- 修改： `docker-compose.yml`

**接口：**
- 产出：跨 HTTP -> Outbox -> Celery -> LangGraph 的 Trace 传播。
- 产出：Prometheus 指标、Grafana 仪表板，以及经过验证的备份/恢复命令。

- [ ] **步骤 1：编写失败的脱敏与传播测试**

把访问令牌、刷新令牌、Provider 密钥和简历文本注入受控错误；断言结构化日志和 Span 对其脱敏。断言 `request_id`、`job_id`、`thread_id` 和 `user_id` 传播到 Celery Header 与 Worker 日志。

- [ ] **步骤 2：编写失败的指标测试**

断言 HTTP 延迟/状态、Outbox 积压、任务排队/运行/重试/失败、LangGraph 节点耗时、LLM token/延迟、SSE 首个内容、pgvector 延迟和 S3 操作的 Counter/Histogram。Label 不得包含原始用户 ID、文件名、Prompt 或错误消息。

- [ ] **步骤 3：实现可观测性钩子**

在 Web 和 Celery 进程入口初始化日志/Tracing，而不是在模块导入时初始化。对 FastAPI、SQLAlchemy、Redis、HTTPX 和 Celery 插桩。添加有界基数的 workflow/model/provider Label。

- [ ] **步骤 4：实现并验证备份/恢复**

备份包括 PostgreSQL、私有 S3 Bucket 和加密密钥元数据引用。恢复到空的一次性环境，运行 Alembic 验证，比较实体/chunk/对象数量，并执行一次 RAG 与报告下载冒烟测试。没有显式目标标志时，绝不覆盖运行中的环境。

- [ ] **步骤 5：编写运维手册**

记录环境变量、密钥轮换、迁移、扩缩容、队列暂停/排空、Outbox 重放、失败任务重放、备份/恢复、向量索引验证、签名 URL 诊断、SSE 代理诊断、回滚到上一镜像，以及事件数据脱敏规则。

- [ ] **步骤 6：验证运维能力**

```bash
cd python-backend && uv run pytest tests/operations -v
docker compose -f docker-compose.yml config
```

针对一次性 Compose 数据运行备份和恢复脚本，并记录状态码 0 与冒烟测试成功。

- [ ] **步骤 7：提交运维功能**

```bash
git add python-backend/src/interview_guide/infrastructure/observability python-backend/tests/operations deploy scripts docs/python-platform-runbook.md docker-compose.yml
git commit -m "chore: add observability and recovery operations"
```

---

### 任务 24：添加全量 E2E、性能基线与发布门禁

**文件：**
- 新建： `python-backend/tests/performance/test_rag_stream.py`
- 新建： `python-backend/tests/performance/test_vector_search.py`
- 新建： `python-backend/tests/performance/test_job_latency.py`
- 新建： `frontend/tests/e2e/platform-smoke.spec.ts`
- 新建： `frontend/tests/e2e/platform-recovery.spec.ts`
- 新建： `scripts/release-gate.ps1`
- 新建： `scripts/release-gate.sh`
- 新建： `docs/release-checklist.md`
- 修改： `README.md`

**接口：**
- 产出：一条命令执行的发布门禁和文档化性能基线。

- [ ] **步骤 1：编写全产品 E2E**

使用 Fake LLM/Embedding，Playwright 执行注册/登录、Provider 配置、简历上传/分析/报告、知识上传/摄取/RAG、日程创建、面试生成/答题/评估/报告和 PDF 下载。使用第二个用户断言所有权隔离。

- [ ] **步骤 2：编写崩溃恢复 E2E**

在数据库提交后、发布前重启 Dispatcher；在带 checkpoint 的图执行期间重启 Worker；投递同一 Celery 任务两次；在每个活动任务期间刷新 React；并临时停止 S3/Redis。验证恢复能力、失败有界，且不存在重复业务行。

- [ ] **步骤 3：定义性能基线**

记录环境元数据，以及 API p95、SSE time-to-first-content、向量查询 p95、简历/知识库排队时间、分析总耗时和面试评估吞吐量阈值。使用确定性的 Fake Provider 延迟，使 CI 阈值可重复；付费 Provider 基准保持可选并单独报告。

- [ ] **步骤 4：实现发布脚本**

发布门禁运行迁移/检查、后端测试/lint/类型检查、前端类型检查/单元测试/构建、Playwright E2E、Compose 配置、镜像构建、安全 fixture 测试和备份/恢复冒烟测试。失败时立即停止并打印失败命令。

- [ ] **步骤 5：运行完整门禁**

```bash
pwsh scripts/release-gate.ps1
```

Linux CI 运行：

```bash
bash scripts/release-gate.sh
```

预期：每条命令都以状态码 0 退出；默认 CI 不执行付费网络调用，也不跳过合同、安全、恢复或产品 E2E 测试。

- [ ] **步骤 6：完成发布检查清单**

检查迁移备份、密钥、对象存储策略、CORS/同源、Nginx SSE、限流、Outbox 积压、DLQ、仪表板、告警、恢复演练、回滚镜像和数据保留配置。把证据链接存入发布记录。

- [ ] **步骤 7：提交发布门禁**

```bash
git add python-backend/tests/performance frontend/tests/e2e scripts docs/release-checklist.md README.md
git commit -m "test: add platform release gates"
```
