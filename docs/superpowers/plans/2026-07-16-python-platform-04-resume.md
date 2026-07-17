# Resume Upload and Analysis Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 实现安全简历上传、可靠异步解析/分析、任务进度、结构化报告、导出和 React 用户界面。

**Architecture:** Web 请求只校验、上传对象并在一个事务中创建 Resume、Job 和 Outbox。Celery Worker 运行版本化 LangGraph；业务表保存分析结果，React 通过任务接口轮询进度并展示报告。

**Tech Stack:** FastAPI、Celery、LangGraph、Pydantic structured output、PostgreSQL、S3/RustFS、PyMuPDF、python-docx、ReportLab、React 18、Tailwind CSS、lucide-react、Playwright。

**Master Plan:** [Python Resume Analysis and Mock Interview Platform](./2026-07-16-python-resume-interview-platform.md)

**Depends on:** 完成 Tasks 1-9。

**Produces:** Resume API、analysis workflow、Celery task、进度/报告 API、React 简历页面和浏览器 E2E。

## Global Constraints

本计划继承总计划的全部 Global Constraints。

---

### Task 12: Implement Resume Upload, Deduplication and Job Creation

**Files:**
- Create: `python-backend/src/interview_guide/modules/resume/schemas.py`
- Create: `python-backend/src/interview_guide/modules/resume/service.py`
- Create: `python-backend/src/interview_guide/modules/resume/router.py`
- Create: `python-backend/alembic/versions/0003_resume_constraints.py`
- Create: `python-backend/tests/api/test_resume_upload.py`
- Create: `python-backend/tests/integration/test_resume_outbox.py`
- Create: `frontend/src/modules/resumes/api.ts`
- Create: `frontend/src/modules/resumes/store.ts`
- Create: `frontend/src/modules/resumes/types.ts`
- Create: `frontend/src/pages/ResumeListPage.tsx`
- Create: `frontend/src/modules/resumes/components/ResumeUploader.tsx`
- Create: `frontend/src/modules/resumes/__tests__/uploader.spec.ts`
- Modify: `python-backend/src/interview_guide/api/router.py`

**Interfaces:**
- Produces: `POST /api/resumes`, list/detail/delete and `POST /api/resumes/{id}/analyses`.
- Upload/reanalysis returns `JobRef` with HTTP 202.

- [ ] **Step 1: Write failing upload API tests**

Cover PDF/DOCX/TXT/Markdown, unsupported type 422, spoofed MIME 422, oversized file 413, same-owner duplicate 409, different-owner same hash allowed, S3 failure rollback, database failure object cleanup and foreign-owner 404.

- [ ] **Step 2: Write failing Outbox atomicity test**

Assert one upload produces exactly one Resume, one version-1 Job and one Outbox row. Simulate rollback after object upload and verify compensation deletes the object. Simulate duplicate HTTP retry with the same idempotency key and return the original JobRef.

- [ ] **Step 3: Write failing React uploader test**

Test drag/drop, client size/type hints, progress, 202 JobRef handling, duplicate error and retry without duplicate submission.

- [ ] **Step 4: Implement streaming upload orchestration**

Read `UploadFile` in bounded chunks to a spooled temporary file while computing SHA-256. Validate content before S3 upload. Use UUID object keys; original filename is sanitized metadata. After upload, create Resume, Job and Outbox in one short transaction.

- [ ] **Step 5: Implement list/detail/delete foundation**

Delete marks the resume `DELETING` and creates a cleanup job rather than synchronously coordinating DB, S3 and future analysis. Reanalysis increments version and produces a unique job/thread ID.

- [ ] **Step 6: Verify upload flow**

```bash
cd python-backend && uv run pytest tests/api/test_resume_upload.py tests/integration/test_resume_outbox.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/resumes
```

Expected: PASS.

- [ ] **Step 7: Commit upload flow**

```bash
git add python-backend/src/interview_guide/modules/resume python-backend/alembic/versions/0003_resume_constraints.py python-backend/tests frontend/src/modules/resumes frontend/src/pages/ResumeListPage.tsx frontend/src/api/generated.ts
git commit -m "feat: add reliable resume uploads"
```

---

### Task 13: Implement Resume Analysis LangGraph and Celery Worker

**Files:**
- Create: `python-backend/src/interview_guide/modules/resume/analysis_schema.py`
- Create: `python-backend/src/interview_guide/modules/resume/graph.py`
- Create: `python-backend/src/interview_guide/modules/resume/tasks.py`
- Create: `python-backend/src/interview_guide/modules/resume/worker.py`
- Create: `python-backend/src/interview_guide/resources/prompts/resume_analysis_system.j2`
- Create: `python-backend/src/interview_guide/resources/prompts/resume_analysis_user.j2`
- Create: `python-backend/tests/unit/resume/test_analysis_schema.py`
- Create: `python-backend/tests/integration/test_resume_analysis_graph.py`
- Modify: `python-backend/src/interview_guide/infrastructure/tasks/registry.py`

**Interfaces:**
- Produces: `resume_analysis_graph` and registered topic `resume.analysis.requested`.
- Produces: `ResumeAnalysisPayload` containing summary, strengths, risks, skills, experiences, education and recommendations.

- [ ] **Step 1: Write failing schema and graph-transition tests**

Assert `PENDING -> PROCESSING -> COMPLETED`, parser retry, LLM retry, non-retryable invalid document, FAILED error truncation, deleted resume skip, version mismatch skip and checkpoint resume after worker restart.

- [ ] **Step 2: Write failing idempotency tests**

Deliver the same Job twice concurrently and assert one `resume_analyses` row for `(resume_id, version)`. Deliver version 1 after version 2 completes and assert version 2 remains current.

- [ ] **Step 3: Implement typed graph state and nodes**

```python
class ResumeAnalysisState(TypedDict):
    job_id: UUID
    resume_id: UUID
    owner_id: UUID
    version: int
    object_key: str
    parsed_text: str
    parsed_metadata: dict[str, Any]
    analysis: ResumeAnalysisPayload | None
```

Nodes are `load_job`, `mark_processing`, `load_object`, `parse_document`, `analyze_structured`, `persist_analysis`, `mark_completed`. External work precedes short persistence transactions.

- [ ] **Step 4: Register Celery worker**

Task entry receives only `job_id`; it reloads all protected data from PostgreSQL/S3. Task arguments and checkpoint never contain Provider keys. Retry classification comes from Task 8.

- [ ] **Step 5: Verify workflow**

```bash
cd python-backend && uv run pytest tests/unit/resume/test_analysis_schema.py tests/integration/test_resume_analysis_graph.py -v
```

Expected: PASS with fake parser/model fault injection.

- [ ] **Step 6: Commit analysis workflow**

```bash
git add python-backend/src/interview_guide/modules/resume python-backend/src/interview_guide/resources/prompts python-backend/src/interview_guide/infrastructure/tasks/registry.py python-backend/tests
git commit -m "feat: add resume analysis workflow"
```

---

### Task 14: Implement Progress, Reports, Export, Cleanup and Resume E2E

**Files:**
- Create: `python-backend/src/interview_guide/modules/resume/report_service.py`
- Create: `python-backend/tests/api/test_resume_reports.py`
- Create: `python-backend/tests/integration/test_resume_cleanup.py`
- Create: `frontend/src/pages/ResumeDetailPage.tsx`
- Create: `frontend/src/modules/resumes/components/AnalysisProgress.tsx`
- Create: `frontend/src/modules/resumes/components/ResumeReport.tsx`
- Create: `frontend/src/modules/resumes/components/ResumeEditor.tsx`
- Create: `frontend/src/modules/resumes/__tests__/report.spec.ts`
- Create: `frontend/tests/e2e/resume-analysis.spec.ts`
- Modify: `python-backend/src/interview_guide/modules/resume/router.py`

**Interfaces:**
- Produces: job progress, current/versioned analysis, user corrections, PDF export, retry and delete status APIs.
- Produces: complete Resume React flow.

- [ ] **Step 1: Write failing report API tests**

Cover polling progress, completed payload, failed ProblemDetail, version history, optimistic user edits, PDF download metadata, signed URL expiry, retry creating a new version and foreign-owner access.

- [ ] **Step 2: Write failing cleanup tests**

Cleanup job deletes S3 source, exports, analyses, checkpoints and related vectors before final tombstone/removal. Each step is idempotent; partial S3 failure leaves `DELETING` and can be replayed.

- [ ] **Step 3: Write failing React and Playwright tests**

Use a fake worker that emits progress. Verify upload -> progress -> report, refresh/resume, failure/retry, edit conflict, PDF download and delete. Browser refresh must reconstruct state from API, not localStorage.

- [ ] **Step 4: Implement APIs and UI**

Poll active jobs with exponential client interval capped at five seconds and stop on terminal state. Render structured sections, model/prompt/version provenance and explicit user corrections. Download uses short-lived signed URL.

- [ ] **Step 5: Verify complete resume feature**

```bash
cd python-backend && uv run pytest tests/api/test_resume_reports.py tests/integration/test_resume_cleanup.py tests/integration/test_resume_analysis_graph.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/resumes && pnpm exec playwright test tests/e2e/resume-analysis.spec.ts
```

Expected: PASS.

- [ ] **Step 6: Commit resume UI and reports**

```bash
git add python-backend/src/interview_guide/modules/resume python-backend/tests frontend/src/modules/resumes frontend/src/pages/ResumeDetailPage.tsx frontend/tests/e2e/resume-analysis.spec.ts frontend/src/api/generated.ts
git commit -m "feat: complete resume analysis experience"
```
