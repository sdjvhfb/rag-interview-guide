# 简历上传与分析实施计划

> **面向智能体执行者：** 必须使用 `superpowers:subagent-driven-development`（推荐）或 `superpowers:executing-plans`，逐项执行本计划。步骤使用复选框（`- [ ]`）语法跟踪。

**目标：** 实现安全简历上传、可靠异步解析/分析、任务进度、结构化报告、导出和 React 用户界面。

**架构：** Web 请求只校验、上传对象并在一个事务中创建 Resume、Job 和 Outbox。Celery Worker 运行版本化 LangGraph；业务表保存分析结果，React 通过任务接口轮询进度并展示报告。

**技术栈：** FastAPI、Celery、LangGraph、Pydantic structured output、PostgreSQL、S3/RustFS、PyMuPDF、python-docx、ReportLab、React 18、Tailwind CSS、lucide-react、Playwright。

**总计划：** [Python 简历分析与模拟面试平台](./2026-07-16-python-resume-interview-platform-zh-CN.md)

**前置依赖：** 完成 Tasks 1-9。

**产出：** Resume API、analysis workflow、Celery task、进度/报告 API、React 简历页面和浏览器 E2E。

## 全局约束

本计划继承总计划的全部 全局约束。

---

### 任务 12：实现简历上传、去重与任务创建

**文件：**
- 新建： `python-backend/src/interview_guide/modules/resume/schemas.py`
- 新建： `python-backend/src/interview_guide/modules/resume/service.py`
- 新建： `python-backend/src/interview_guide/modules/resume/router.py`
- 新建： `python-backend/alembic/versions/0003_resume_constraints.py`
- 新建： `python-backend/tests/api/test_resume_upload.py`
- 新建： `python-backend/tests/integration/test_resume_outbox.py`
- 新建： `frontend/src/modules/resumes/api.ts`
- 新建： `frontend/src/modules/resumes/store.ts`
- 新建： `frontend/src/modules/resumes/types.ts`
- 新建： `frontend/src/pages/ResumeListPage.tsx`
- 新建： `frontend/src/modules/resumes/components/ResumeUploader.tsx`
- 新建： `frontend/src/modules/resumes/__tests__/uploader.spec.ts`
- 修改： `python-backend/src/interview_guide/api/router.py`

**接口：**
- 产出： `POST /api/resumes`, list/detail/delete and `POST /api/resumes/{id}/analyses`.
- 上传/重新分析通过 HTTP 202 返回 `JobRef`。

- [ ] **步骤 1：编写失败的上传 API 测试**

覆盖 PDF/DOCX/TXT/Markdown、不支持类型返回 422、伪造 MIME 返回 422、超大文件返回 413、同一所有者重复返回 409、允许不同所有者具有相同哈希、S3 失败回滚、数据库失败时清理对象，以及其他所有者访问返回 404。

- [ ] **步骤 2：编写失败的 Outbox 原子性测试**

断言一次上传只产生一个 Resume、一个 version-1 Job 和一条 Outbox 记录。模拟对象上传后的回滚，并验证补偿操作删除对象。模拟使用相同幂等键的重复 HTTP 重试，并返回原始 JobRef。

- [ ] **步骤 3：编写失败的 React 上传器测试**

测试拖放、客户端大小/类型提示、进度、202 JobRef 处理、重复错误，以及不会重复提交的重试。

- [ ] **步骤 4：实现流式上传编排**

以有界分块读取 `UploadFile` 到 spooled 临时文件，同时计算 SHA-256。在上传 S3 前校验内容。对象键使用 UUID；原始文件名仅作为清理后的元数据。上传后在一个短事务中创建 Resume、Job 和 Outbox。

- [ ] **步骤 5：实现列表、详情与删除基础**

删除操作把简历标记为 `DELETING` 并创建清理任务，而不是同步协调数据库、S3 和未来分析。重新分析递增 version，并产生唯一 job/thread ID。

- [ ] **步骤 6：验证上传流程**

```bash
cd python-backend && uv run pytest tests/api/test_resume_upload.py tests/integration/test_resume_outbox.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/resumes
```

预期：通过。

- [ ] **步骤 7：提交上传流程**

```bash
git add python-backend/src/interview_guide/modules/resume python-backend/alembic/versions/0003_resume_constraints.py python-backend/tests frontend/src/modules/resumes frontend/src/pages/ResumeListPage.tsx frontend/src/api/generated.ts
git commit -m "feat: add reliable resume uploads"
```

---

### 任务 13：实现简历分析 LangGraph 与 Celery Worker

**文件：**
- 新建： `python-backend/src/interview_guide/modules/resume/analysis_schema.py`
- 新建： `python-backend/src/interview_guide/modules/resume/graph.py`
- 新建： `python-backend/src/interview_guide/modules/resume/tasks.py`
- 新建： `python-backend/src/interview_guide/modules/resume/worker.py`
- 新建： `python-backend/src/interview_guide/resources/prompts/resume_analysis_system.j2`
- 新建： `python-backend/src/interview_guide/resources/prompts/resume_analysis_user.j2`
- 新建： `python-backend/tests/unit/resume/test_analysis_schema.py`
- 新建： `python-backend/tests/integration/test_resume_analysis_graph.py`
- 修改： `python-backend/src/interview_guide/infrastructure/tasks/registry.py`

**接口：**
- 产出： `resume_analysis_graph` and registered topic `resume.analysis.requested`.
- 产出： `ResumeAnalysisPayload` containing summary, strengths, risks, skills, experiences, education and recommendations.

- [ ] **步骤 1：编写失败的 schema 与图状态转换测试**

断言 `PENDING -> PROCESSING -> COMPLETED`、解析器重试、LLM 重试、不可重试的无效文档、FAILED 错误截断、跳过已删除简历、跳过版本不匹配，以及 Worker 重启后从 checkpoint 恢复。

- [ ] **步骤 2：编写失败的幂等性测试**

并发投递同一个 Job 两次，断言 `(resume_id, version)` 只有一条 `resume_analyses` 记录。在 version 2 完成后投递 version 1，断言 version 2 仍为当前版本。

- [ ] **步骤 3：实现类型化图状态与节点**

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

节点依次为 `load_job`、`mark_processing`、`load_object`、`parse_document`、`analyze_structured`、`persist_analysis`、`mark_completed`。外部工作在短持久化事务之前执行。

- [ ] **步骤 4：注册 Celery Worker**

任务入口只接收 `job_id`；所有受保护数据从 PostgreSQL/S3 重新加载。任务参数和 checkpoint 绝不包含 Provider 密钥。重试分类沿用任务 8。

- [ ] **步骤 5：验证工作流**

```bash
cd python-backend && uv run pytest tests/unit/resume/test_analysis_schema.py tests/integration/test_resume_analysis_graph.py -v
```

预期：通过，并使用 Fake 解析器/模型进行故障注入。

- [ ] **步骤 6：提交分析工作流**

```bash
git add python-backend/src/interview_guide/modules/resume python-backend/src/interview_guide/resources/prompts python-backend/src/interview_guide/infrastructure/tasks/registry.py python-backend/tests
git commit -m "feat: add resume analysis workflow"
```

---

### 任务 14：实现进度、报告、导出、清理与简历 E2E

**文件：**
- 新建： `python-backend/src/interview_guide/modules/resume/report_service.py`
- 新建： `python-backend/tests/api/test_resume_reports.py`
- 新建： `python-backend/tests/integration/test_resume_cleanup.py`
- 新建： `frontend/src/pages/ResumeDetailPage.tsx`
- 新建： `frontend/src/modules/resumes/components/AnalysisProgress.tsx`
- 新建： `frontend/src/modules/resumes/components/ResumeReport.tsx`
- 新建： `frontend/src/modules/resumes/components/ResumeEditor.tsx`
- 新建： `frontend/src/modules/resumes/__tests__/report.spec.ts`
- 新建： `frontend/tests/e2e/resume-analysis.spec.ts`
- 修改： `python-backend/src/interview_guide/modules/resume/router.py`

**接口：**
- 产出：任务进度、当前/版本化分析、用户更正、PDF 导出、重试和删除状态 API。
- 产出：完整的简历 React 流程。

- [ ] **步骤 1：编写失败的报告 API 测试**

覆盖轮询进度、完成载荷、失败 ProblemDetail、版本历史、用户乐观编辑、PDF 下载元数据、签名 URL 过期、重试创建新版本，以及其他所有者访问。

- [ ] **步骤 2：编写失败的清理测试**

清理任务在最终设置 tombstone/删除前，清除 S3 源文件、导出文件、分析、checkpoint 和相关向量。每一步都幂等；S3 部分失败时保留 `DELETING`，并可重放。

- [ ] **步骤 3：编写失败的 React 与 Playwright 测试**

使用会发出进度的 Fake Worker。验证上传 -> 进度 -> 报告、刷新/恢复、失败/重试、编辑冲突、PDF 下载和删除。浏览器刷新必须从 API 重建状态，而不是使用 localStorage。

- [ ] **步骤 4：实现 API 与 UI**

以最长五秒的指数客户端间隔轮询活动任务，并在终态停止。渲染结构化章节、model/prompt/version 来源信息和显式用户更正。下载使用短期签名 URL。

- [ ] **步骤 5：验证完整简历功能**

```bash
cd python-backend && uv run pytest tests/api/test_resume_reports.py tests/integration/test_resume_cleanup.py tests/integration/test_resume_analysis_graph.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/resumes && pnpm exec playwright test tests/e2e/resume-analysis.spec.ts
```

预期：通过。

- [ ] **步骤 6：提交简历 UI 与报告**

```bash
git add python-backend/src/interview_guide/modules/resume python-backend/tests frontend/src/modules/resumes frontend/src/pages/ResumeDetailPage.tsx frontend/tests/e2e/resume-analysis.spec.ts frontend/src/api/generated.ts
git commit -m "feat: complete resume analysis experience"
```
