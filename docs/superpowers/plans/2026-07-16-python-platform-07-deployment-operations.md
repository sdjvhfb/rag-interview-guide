# Deployment and Operations Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将 FastAPI、React、Celery 和依赖服务容器化，建立 Nginx、观测、备份恢复、全链路 E2E、性能基线和生产发布门禁。

**Architecture:** Frontend、Web、Worker 和 Dispatcher 使用独立容器与扩缩容策略。Alembic 由独立 migration job 执行；Nginx 提供同源入口、静态资源和 SSE 代理；OpenTelemetry/Prometheus/结构化日志贯穿 HTTP、Celery、LangGraph 和外部调用。

**Tech Stack:** Docker、Docker Compose、Nginx、Uvicorn、Celery、OpenTelemetry、Prometheus、structlog、Playwright、pytest、Vitest。

**Master Plan:** [Python Resume Analysis and Mock Interview Platform](./2026-07-16-python-resume-interview-platform.md)

**Depends on:** 完成 Tasks 1-21。

**Produces:** 生产镜像、运行拓扑、健康检查、备份恢复、观测面板、端到端验证和发布 runbook。

## Global Constraints

本计划继承总计划的全部 Global Constraints。

---

### Task 22: Containerize Frontend, Web, Worker and Dispatcher

**Files:**
- Create: `python-backend/Dockerfile`
- Create: `frontend/Dockerfile`
- Create: `docker-compose.yml`
- Create: `docker-compose.dev.yml`
- Create: `docker/nginx/platform.conf`
- Create: `python-backend/src/interview_guide/cli.py`
- Create: `python-backend/tests/operations/test_readiness.py`
- Create: `scripts/smoke-compose.ps1`
- Create: `scripts/smoke-compose.sh`

**Interfaces:**
- Produces: `frontend`, `web`, `worker`, `dispatcher`, `migrate`, `postgres`, `redis`, `rustfs` services.
- Produces: `/health/live` and dependency-aware `/health/ready`.

- [ ] **Step 1: Write failing readiness tests**

Liveness succeeds without dependencies. Readiness checks PostgreSQL, Redis and S3 with short timeouts and returns 503 ProblemDetail when any required dependency is unavailable. Worker/dispatcher use command-level health checks rather than Web endpoints.

- [ ] **Step 2: Write compose configuration assertions**

```bash
docker compose -f docker-compose.yml config
```

The generated config must show distinct Web, Worker and Dispatcher commands; only `migrate` runs Alembic; secrets come from environment/file mounts; application containers use non-root users and no Docker socket.

- [ ] **Step 3: Build production images**

Backend uses multi-stage Python 3.13 slim, installs `uv.lock` with production dependencies, copies package resources and runs as an unprivileged user. Frontend builds with `pnpm install --frozen-lockfile && pnpm run build` and serves immutable hashed assets from Nginx.

- [ ] **Step 4: Configure same-origin Nginx**

Route `/api/` and `/health/` to Web and all other routes to React history fallback. For SSE set `proxy_buffering off`, `proxy_cache off`, `X-Accel-Buffering no`, sufficient `proxy_read_timeout` and HTTP/1.1. Set explicit upload body limit and security headers.

- [ ] **Step 5: Run container smoke**

```bash
docker compose up -d --build
docker compose run --rm migrate
pwsh scripts/smoke-compose.ps1
```

Linux CI runs `bash scripts/smoke-compose.sh`. Smoke registers, logs in, checks readiness, uploads one fixture and confirms Worker/Dispatcher health.

- [ ] **Step 6: Commit deployment topology**

```bash
git add python-backend/Dockerfile frontend/Dockerfile docker-compose.yml docker-compose.dev.yml docker scripts python-backend/src/interview_guide/cli.py python-backend/tests/operations
git commit -m "chore: containerize platform services"
```

---

### Task 23: Add Observability, Backup, Restore and Operational Runbook

**Files:**
- Create: `python-backend/src/interview_guide/infrastructure/observability/logging.py`
- Create: `python-backend/src/interview_guide/infrastructure/observability/tracing.py`
- Create: `python-backend/src/interview_guide/infrastructure/observability/metrics.py`
- Create: `python-backend/tests/operations/test_log_redaction.py`
- Create: `python-backend/tests/operations/test_trace_context.py`
- Create: `python-backend/tests/operations/test_metrics.py`
- Create: `deploy/prometheus/prometheus.yml`
- Create: `deploy/grafana/dashboards/platform.json`
- Create: `scripts/backup.ps1`
- Create: `scripts/backup.sh`
- Create: `scripts/restore.ps1`
- Create: `scripts/restore.sh`
- Create: `docs/python-platform-runbook.md`
- Modify: `docker-compose.yml`

**Interfaces:**
- Produces: trace propagation across HTTP -> Outbox -> Celery -> LangGraph.
- Produces: Prometheus metrics, Grafana dashboard and verified backup/restore commands.

- [ ] **Step 1: Write failing redaction and propagation tests**

Inject access token, refresh token, Provider key and resume text into controlled errors; assert structured logs and spans redact them. Assert `request_id`, `job_id`, `thread_id` and `user_id` propagate into Celery headers and Worker logs.

- [ ] **Step 2: Write failing metrics tests**

Assert counters/histograms for HTTP latency/status, Outbox backlog, task queue/run/retry/failure, LangGraph node duration, LLM token/latency, SSE first content, pgvector latency and S3 operations. Labels must not include raw user IDs, filenames, prompts or error messages.

- [ ] **Step 3: Implement observability hooks**

Initialize logging/tracing in Web and Celery process entry points, not module imports. Instrument FastAPI, SQLAlchemy, Redis, HTTPX and Celery. Add bounded-cardinality workflow/model/provider labels.

- [ ] **Step 4: Implement and verify backup/restore**

Backup includes PostgreSQL, private S3 buckets and encryption-key metadata references. Restore into an empty disposable environment, run Alembic verification, compare entity/chunk/object counts and execute one RAG and report download smoke. Never overwrite a running environment without an explicit target flag.

- [ ] **Step 5: Write the runbook**

Document environment variables, secrets rotation, migration, scaling, queue pause/drain, Outbox replay, failed-job replay, backup/restore, vector-index verification, signed URL diagnosis, SSE proxy diagnosis, rollback to previous image and incident data-redaction rules.

- [ ] **Step 6: Verify operations**

```bash
cd python-backend && uv run pytest tests/operations -v
docker compose -f docker-compose.yml config
```

Run backup and restore scripts against disposable Compose data and record exit 0 plus smoke-test success.

- [ ] **Step 7: Commit operations**

```bash
git add python-backend/src/interview_guide/infrastructure/observability python-backend/tests/operations deploy scripts docs/python-platform-runbook.md docker-compose.yml
git commit -m "chore: add observability and recovery operations"
```

---

### Task 24: Add Full E2E, Performance Baselines and Release Gates

**Files:**
- Create: `python-backend/tests/performance/test_rag_stream.py`
- Create: `python-backend/tests/performance/test_vector_search.py`
- Create: `python-backend/tests/performance/test_job_latency.py`
- Create: `frontend/tests/e2e/platform-smoke.spec.ts`
- Create: `frontend/tests/e2e/platform-recovery.spec.ts`
- Create: `scripts/release-gate.ps1`
- Create: `scripts/release-gate.sh`
- Create: `docs/release-checklist.md`
- Modify: `README.md`

**Interfaces:**
- Produces: one-command release gate and documented performance baseline.

- [ ] **Step 1: Write full product E2E**

Using Fake LLM/Embedding, Playwright performs registration/login, Provider setup, resume upload/analysis/report, knowledge upload/ingestion/RAG, schedule creation, interview generation/answer/evaluation/report and PDF download. It asserts ownership isolation with a second user.

- [ ] **Step 2: Write crash-recovery E2E**

Restart Dispatcher after database commit but before publish, restart Worker during a checkpointed graph, deliver the same Celery task twice, refresh React during every active job and temporarily stop S3/Redis. Verify recovery, bounded failure and no duplicate business rows.

- [ ] **Step 3: Define performance baselines**

Record environment metadata and thresholds for API p95, SSE time-to-first-content, vector query p95, resume/knowledge queue time, analysis total time and interview evaluation throughput. Use deterministic Fake provider delays so CI thresholds are repeatable; keep paid-provider benchmarks optional and separately reported.

- [ ] **Step 4: Implement release scripts**

Release gate runs migrations/checks, backend test/lint/type, frontend type/unit/build, Playwright E2E, Compose config, image build, security fixture tests and backup/restore smoke. Stop immediately on failure and print the failing command.

- [ ] **Step 5: Run the complete gate**

```bash
pwsh scripts/release-gate.ps1
```

Linux CI runs:

```bash
bash scripts/release-gate.sh
```

Expected: every command exits 0; default CI makes no paid network calls and skips no contract, security, recovery or product E2E test.

- [ ] **Step 6: Complete release checklist**

Review migration backup, secrets, object-storage policy, CORS/same-origin, Nginx SSE, rate limits, Outbox backlog, DLQ, dashboards, alerts, restore drill, rollback image and data-retention configuration. Store evidence links in the release record.

- [ ] **Step 7: Commit release gates**

```bash
git add python-backend/tests/performance frontend/tests/e2e scripts docs/release-checklist.md README.md
git commit -m "test: add platform release gates"
```
