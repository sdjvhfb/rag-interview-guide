# Text Mock Interview and Evaluation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 实现基于简历、岗位描述和技能模板的文本模拟面试，包括会话、异步出题、幂等答题、并行评估、报告与 React 面试体验。

**Architecture:** 会话 Service 管理生命周期，QuestionGraph 和 EvaluationGraph 分别作为版本化 Celery jobs 执行。答案同步短事务保存；完成会话与 Evaluation Outbox 原子提交；React 从 API 恢复状态并支持中断后继续。

**Tech Stack:** FastAPI、SQLAlchemy async、Celery、LangGraph、Pydantic structured output、React 18、React hooks and Context、Recharts、react-markdown、Tailwind CSS、lucide-react、Vitest、Playwright。

**Master Plan:** [Python Resume Analysis and Mock Interview Platform](./2026-07-16-python-resume-interview-platform.md)

**Depends on:** 完成 Tasks 1-17。

**Produces:** Interview domain API、question/evaluation workflows、answer/report APIs、React interview room 和完整 E2E。

## Global Constraints

本计划继承总计划的全部 Global Constraints。

---

### Task 18: Implement Interview Session Lifecycle and React Setup Wizard

**Files:**
- Create: `python-backend/src/interview_guide/modules/interview/schemas.py`
- Create: `python-backend/src/interview_guide/modules/interview/service.py`
- Create: `python-backend/src/interview_guide/modules/interview/router.py`
- Create: `python-backend/tests/api/test_interview_sessions.py`
- Create: `frontend/src/modules/interview/api.ts`
- Create: `frontend/src/modules/interview/store.ts`
- Create: `frontend/src/modules/interview/types.ts`
- Create: `frontend/src/pages/InterviewListPage.tsx`
- Create: `frontend/src/pages/InterviewSetupPage.tsx`
- Create: `frontend/src/modules/interview/components/InterviewSetupWizard.tsx`
- Create: `frontend/src/modules/interview/components/SkillSelector.tsx`
- Create: `frontend/src/modules/interview/components/ResumeSelector.tsx`
- Create: `frontend/src/modules/interview/__tests__/setup.spec.ts`
- Modify: `python-backend/src/interview_guide/api/router.py`
- Modify: `frontend/src/constants/routes.ts`

**Interfaces:**
- Produces: skill list/detail, JD validation, interview session create/list/detail/cancel/delete.
- Creating a session returns a question-generation `JobRef` with HTTP 202.

- [ ] **Step 1: Write failing session API tests**

Cover available skills, resume ownership, JD length, question count limits, create with Job/Outbox, paginated list, detail, cancel, delete, illegal state 409 and idempotent create key.

- [ ] **Step 2: Write failing React setup tests**

Test resume/skill selection, JD input, question count, validation, submission, 202 progress navigation and server conflict display.

- [ ] **Step 3: Implement session lifecycle**

States are `PREPARING`, `READY`, `IN_PROGRESS`, `EVALUATING`, `COMPLETED`, `FAILED`, `CANCELLED`. The create transaction snapshots resume analysis version, JD hash, skill version, requested count and creates QuestionJob + Outbox.

- [ ] **Step 4: Implement React setup wizard**

Use generated types and server-provided skill metadata. Draft form state may live in React hooks and Context during navigation, but created session state always reloads from API.

- [ ] **Step 5: Verify session foundation**

```bash
cd python-backend && uv run pytest tests/api/test_interview_sessions.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/interview
```

Expected: PASS.

- [ ] **Step 6: Commit session lifecycle**

```bash
git add python-backend/src/interview_guide/modules/interview python-backend/tests/api/test_interview_sessions.py frontend/src/modules/interview frontend/src/pages/InterviewListPage.tsx frontend/src/pages/InterviewSetupPage.tsx frontend/src/constants frontend/src/api/generated.ts
git commit -m "feat: add mock interview sessions"
```

---

### Task 19: Implement Versioned Question Generation Workflow

**Files:**
- Create: `python-backend/src/interview_guide/modules/interview/question_schema.py`
- Create: `python-backend/src/interview_guide/modules/interview/question_graph.py`
- Create: `python-backend/src/interview_guide/modules/interview/tasks.py`
- Create: `python-backend/src/interview_guide/modules/interview/question_worker.py`
- Create: `python-backend/src/interview_guide/resources/prompts/interview_questions_system.j2`
- Create: `python-backend/src/interview_guide/resources/prompts/interview_questions_user.j2`
- Create: `python-backend/tests/unit/interview/test_question_schema.py`
- Create: `python-backend/tests/integration/test_question_graph.py`
- Modify: `python-backend/src/interview_guide/infrastructure/tasks/registry.py`

**Interfaces:**
- Produces: registered topic `interview.questions.requested`.
- Produces: ordered questions with category, difficulty, expected signals and follow-up eligibility.

- [ ] **Step 1: Write failing allocation and schema tests**

Assert exact requested count, category weights totaling one, difficulty distribution, maximum follow-up count, no duplicate normalized topics and every question traceable to resume/JD/skill context without copying sensitive context into logs.

- [ ] **Step 2: Write failing graph recovery tests**

Nodes are `load_snapshot`, `resolve_skill`, `calculate_allocation`, `load_prior_topics`, `generate_structured`, `validate_questions`, `persist_questions`, `mark_ready`. Cover structured-output repair, checkpoint restart, duplicate task delivery, cancelled session and version replacement.

- [ ] **Step 3: Implement typed question payload**

```python
class GeneratedQuestion(BaseModel):
    text: str
    category: str
    difficulty: Literal["EASY", "MEDIUM", "HARD"]
    expected_signals: list[str]
    follow_up_allowed: bool
```

Persist stable ordinal and payload hash. Unique `(session_id, generation_version, ordinal)` prevents duplicates.

- [ ] **Step 4: Register worker and verify**

```bash
cd python-backend && uv run pytest tests/unit/interview/test_question_schema.py tests/integration/test_question_graph.py -v
```

Expected: PASS with Fake ChatModel.

- [ ] **Step 5: Commit question generation**

```bash
git add python-backend/src/interview_guide/modules/interview python-backend/src/interview_guide/resources/prompts python-backend/src/interview_guide/infrastructure/tasks/registry.py python-backend/tests
git commit -m "feat: add interview question generation"
```

---

### Task 20: Implement Answer Flow, Completion Outbox and Evaluation Graph

**Files:**
- Create: `python-backend/src/interview_guide/modules/interview/answer_service.py`
- Create: `python-backend/src/interview_guide/modules/interview/evaluation_schema.py`
- Create: `python-backend/src/interview_guide/modules/interview/evaluation_graph.py`
- Create: `python-backend/src/interview_guide/modules/interview/evaluation_worker.py`
- Create: `python-backend/src/interview_guide/resources/prompts/answer_evaluation_system.j2`
- Create: `python-backend/src/interview_guide/resources/prompts/answer_evaluation_user.j2`
- Create: `python-backend/tests/api/test_interview_answers.py`
- Create: `python-backend/tests/integration/test_evaluation_graph.py`
- Create: `frontend/src/pages/InterviewRoomPage.tsx`
- Create: `frontend/src/modules/interview/components/QuestionNavigator.tsx`
- Create: `frontend/src/modules/interview/components/AnswerEditor.tsx`
- Create: `frontend/src/modules/interview/components/InterviewProgress.tsx`
- Create: `frontend/src/modules/interview/__tests__/room.spec.ts`
- Modify: `python-backend/src/interview_guide/modules/interview/router.py`

**Interfaces:**
- Produces: start, current question, submit/update answer, next question, resume unfinished and complete endpoints.
- Produces: registered topic `interview.evaluation.requested`.

- [ ] **Step 1: Write failing answer API tests**

Cover start, answer create/update, `Idempotency-Key`, stale version 409, question ownership, empty/oversized answer, resume current ordinal, completion preconditions and atomic `EVALUATING + EvaluationJob + Outbox` transaction.

- [ ] **Step 2: Write failing evaluation graph tests**

Partition answers into stable batches of at most 8 with maximum configurable concurrency 3. Assert deterministic batch IDs, retry only failed batches, one result per answer/version, weighted aggregate, deleted/cancelled session skip, duplicate task delivery and checkpoint recovery.

- [ ] **Step 3: Define evaluation payloads**

```python
class AnswerEvaluation(BaseModel):
    answer_id: UUID
    score: float = Field(ge=0, le=100)
    strengths: list[str]
    improvements: list[str]
    evidence: list[str]


class EvaluationReport(BaseModel):
    overall_score: float
    category_scores: dict[str, float]
    answer_evaluations: list[AnswerEvaluation]
    summary: str
    recommendations: list[str]
```

- [ ] **Step 4: Implement graph and bounded parallelism**

Nodes are `load_answers`, `partition_batches`, parallel `evaluate_batch`, `aggregate`, `persist_report`, `mark_completed`. Each evaluation node opens no shared AsyncSession; persistence occurs after external calls in short transactions. Save prompt, model, provider, rubric and input hashes.

- [ ] **Step 5: Implement React interview room**

Autosave only through the idempotent answer API after a debounce; show saved/saving/error status. On reload fetch the unfinished session and current answer. Completion disables editing only after the server accepts the transition.

- [ ] **Step 6: Verify answers and evaluation**

```bash
cd python-backend && uv run pytest tests/api/test_interview_answers.py tests/integration/test_evaluation_graph.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/interview
```

Expected: PASS.

- [ ] **Step 7: Commit interview execution**

```bash
git add python-backend/src/interview_guide/modules/interview python-backend/src/interview_guide/resources/prompts python-backend/tests frontend/src/modules/interview frontend/src/pages/InterviewRoomPage.tsx frontend/src/api/generated.ts
git commit -m "feat: add interview answers and evaluation"
```

---

### Task 21: Implement Reports, Export, AI Evaluation Dataset and Interview E2E

**Files:**
- Create: `python-backend/src/interview_guide/modules/interview/report_service.py`
- Create: `python-backend/tests/api/test_interview_reports.py`
- Create: `python-backend/tests/evals/fixtures.py`
- Create: `python-backend/tests/evals/test_resume_question_relevance.py`
- Create: `python-backend/tests/evals/test_interview_scoring.py`
- Create: `python-backend/tests/evals/data/question_cases.json`
- Create: `python-backend/tests/evals/data/scoring_cases.json`
- Create: `frontend/src/pages/InterviewReportPage.tsx`
- Create: `frontend/src/modules/interview/components/EvaluationProgress.tsx`
- Create: `frontend/src/modules/interview/components/InterviewReport.tsx`
- Create: `frontend/src/modules/interview/components/ScoreChart.tsx`
- Create: `frontend/src/modules/interview/__tests__/report.spec.ts`
- Create: `frontend/tests/e2e/text-interview.spec.ts`

**Interfaces:**
- Produces: evaluation progress, report detail, answer detail, retry evaluation and PDF export.
- Produces: offline AI quality suite with deterministic evaluator fixtures.

- [ ] **Step 1: Write failing report API tests**

Cover progress, completed report, failed evaluation, per-answer details, provenance, retry with new version, signed PDF, ownership and immutable generated report plus separate user notes.

- [ ] **Step 2: Write failing AI quality tests**

Question fixtures assert required resume/JD facts are represented, forbidden fabricated facts are absent and category allocation meets bounds. Scoring fixtures assert ranking and score bands for strong, partial and irrelevant answers; exact prose is not compared.

- [ ] **Step 3: Write failing React and Playwright tests**

Playwright covers setup -> generation progress -> answer autosave -> browser refresh -> completion -> evaluation progress -> report -> PDF. It also tests failed batch retry and unauthorized report URL.

- [ ] **Step 4: Implement report API and React report**

Display overall/category scores, per-answer evidence, strengths, improvements, recommendations and full provenance. Charts receive normalized typed data and have accessible tabular alternatives.

- [ ] **Step 5: Verify complete text interview**

```bash
cd python-backend && uv run pytest tests/api/test_interview_reports.py tests/api/test_interview_answers.py tests/integration/test_evaluation_graph.py tests/evals -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/interview && pnpm exec playwright test tests/e2e/text-interview.spec.ts
```

Expected: PASS using Fake LLM/Embedding.

- [ ] **Step 6: Commit reports and E2E**

```bash
git add python-backend/src/interview_guide/modules/interview python-backend/tests frontend/src/modules/interview frontend/src/pages/InterviewReportPage.tsx frontend/tests/e2e/text-interview.spec.ts frontend/src/api/generated.ts
git commit -m "feat: complete text mock interview experience"
```
