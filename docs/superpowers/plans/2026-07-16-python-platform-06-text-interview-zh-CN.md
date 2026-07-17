# 文本模拟面试与评估实施计划

> **面向智能体执行者：** 必须使用 `superpowers:subagent-driven-development`（推荐）或 `superpowers:executing-plans`，逐项执行本计划。步骤使用复选框（`- [ ]`）语法跟踪。

**目标：** 实现基于简历、岗位描述和技能模板的文本模拟面试，包括会话、异步出题、幂等答题、并行评估、报告与 React 面试体验。

**架构：** 会话 Service 管理生命周期，QuestionGraph 和 EvaluationGraph 分别作为版本化 Celery jobs 执行。答案同步短事务保存；完成会话与 Evaluation Outbox 原子提交；React 从 API 恢复状态并支持中断后继续。

**技术栈：** FastAPI、SQLAlchemy async、Celery、LangGraph、Pydantic structured output、React 18、React hooks and Context、Recharts、react-markdown、Tailwind CSS、lucide-react、Vitest、Playwright。

**总计划：** [Python 简历分析与模拟面试平台](./2026-07-16-python-resume-interview-platform-zh-CN.md)

**前置依赖：** 完成 Tasks 1-17。

**产出：** Interview domain API、question/evaluation workflows、answer/report APIs、React interview room 和完整 E2E。

## 全局约束

本计划继承总计划的全部 全局约束。

---

### 任务 18：实现面试会话生命周期与 React 配置向导

**文件：**
- 新建： `python-backend/src/interview_guide/modules/interview/schemas.py`
- 新建： `python-backend/src/interview_guide/modules/interview/service.py`
- 新建： `python-backend/src/interview_guide/modules/interview/router.py`
- 新建： `python-backend/tests/api/test_interview_sessions.py`
- 新建： `frontend/src/modules/interview/api.ts`
- 新建： `frontend/src/modules/interview/store.ts`
- 新建： `frontend/src/modules/interview/types.ts`
- 新建： `frontend/src/pages/InterviewListPage.tsx`
- 新建： `frontend/src/pages/InterviewSetupPage.tsx`
- 新建： `frontend/src/modules/interview/components/InterviewSetupWizard.tsx`
- 新建： `frontend/src/modules/interview/components/SkillSelector.tsx`
- 新建： `frontend/src/modules/interview/components/ResumeSelector.tsx`
- 新建： `frontend/src/modules/interview/__tests__/setup.spec.ts`
- 修改： `python-backend/src/interview_guide/api/router.py`
- 修改： `frontend/src/constants/routes.ts`

**接口：**
- 产出：Skill 列表/详情、JD 校验，以及面试会话创建/列表/详情/取消/删除。
- 创建会话时通过 HTTP 202 返回问题生成 `JobRef`。

- [ ] **步骤 1：编写失败的会话 API 测试**

覆盖可用 Skill、简历所有权、JD 长度、问题数量限制、随 Job/Outbox 创建、分页列表、详情、取消、删除、非法状态返回 409，以及幂等创建键。

- [ ] **步骤 2：编写失败的 React 配置测试**

测试简历/Skill 选择、JD 输入、问题数量、校验、提交、202 进度导航和服务端冲突展示。

- [ ] **步骤 3：实现会话生命周期**

状态为 `PREPARING`、`READY`、`IN_PROGRESS`、`EVALUATING`、`COMPLETED`、`FAILED`、`CANCELLED`。创建事务对简历分析版本、JD 哈希、Skill 版本和请求数量生成快照，并创建 QuestionJob + Outbox。

- [ ] **步骤 4：实现 React 配置向导**

使用生成的类型和服务端提供的 Skill 元数据。导航期间表单草稿状态可以保存在 React hooks and Context 中，但已创建会话的状态始终从 API 重新加载。

- [ ] **步骤 5：验证会话基础**

```bash
cd python-backend && uv run pytest tests/api/test_interview_sessions.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/interview
```

预期：通过。

- [ ] **步骤 6：提交会话生命周期**

```bash
git add python-backend/src/interview_guide/modules/interview python-backend/tests/api/test_interview_sessions.py frontend/src/modules/interview frontend/src/pages/InterviewListPage.tsx frontend/src/pages/InterviewSetupPage.tsx frontend/src/constants frontend/src/api/generated.ts
git commit -m "feat: add mock interview sessions"
```

---

### 任务 19：实现版本化问题生成工作流

**文件：**
- 新建： `python-backend/src/interview_guide/modules/interview/question_schema.py`
- 新建： `python-backend/src/interview_guide/modules/interview/question_graph.py`
- 新建： `python-backend/src/interview_guide/modules/interview/tasks.py`
- 新建： `python-backend/src/interview_guide/modules/interview/question_worker.py`
- 新建： `python-backend/src/interview_guide/resources/prompts/interview_questions_system.j2`
- 新建： `python-backend/src/interview_guide/resources/prompts/interview_questions_user.j2`
- 新建： `python-backend/tests/unit/interview/test_question_schema.py`
- 新建： `python-backend/tests/integration/test_question_graph.py`
- 修改： `python-backend/src/interview_guide/infrastructure/tasks/registry.py`

**接口：**
- 产出：已注册 topic `interview.questions.requested`。
- 产出：带类别、难度、预期信号和追问资格的有序问题。

- [ ] **步骤 1：编写失败的分配与 schema 测试**

断言问题数量与请求值完全一致、类别权重总和为一、难度分布正确、追问数量不超过上限、规范化主题不重复，并且每个问题都可追溯到简历/JD/Skill 上下文，同时不把敏感上下文复制到日志。

- [ ] **步骤 2：编写失败的图恢复测试**

节点依次为 `load_snapshot`、`resolve_skill`、`calculate_allocation`、`load_prior_topics`、`generate_structured`、`validate_questions`、`persist_questions`、`mark_ready`。覆盖结构化输出修复、checkpoint 重启、重复任务投递、已取消会话和版本替换。

- [ ] **步骤 3：实现类型化问题载荷**

```python
class GeneratedQuestion(BaseModel):
    text: str
    category: str
    difficulty: Literal["EASY", "MEDIUM", "HARD"]
    expected_signals: list[str]
    follow_up_allowed: bool
```

持久化稳定序号和载荷哈希。唯一约束 `(session_id, generation_version, ordinal)` 防止重复。

- [ ] **步骤 4：注册 Worker 并验证**

```bash
cd python-backend && uv run pytest tests/unit/interview/test_question_schema.py tests/integration/test_question_graph.py -v
```

预期：使用 Fake ChatModel 时通过。

- [ ] **步骤 5：提交问题生成工作流**

```bash
git add python-backend/src/interview_guide/modules/interview python-backend/src/interview_guide/resources/prompts python-backend/src/interview_guide/infrastructure/tasks/registry.py python-backend/tests
git commit -m "feat: add interview question generation"
```

---

### 任务 20：实现答题流程、完成 Outbox 与评估图

**文件：**
- 新建： `python-backend/src/interview_guide/modules/interview/answer_service.py`
- 新建： `python-backend/src/interview_guide/modules/interview/evaluation_schema.py`
- 新建： `python-backend/src/interview_guide/modules/interview/evaluation_graph.py`
- 新建： `python-backend/src/interview_guide/modules/interview/evaluation_worker.py`
- 新建： `python-backend/src/interview_guide/resources/prompts/answer_evaluation_system.j2`
- 新建： `python-backend/src/interview_guide/resources/prompts/answer_evaluation_user.j2`
- 新建： `python-backend/tests/api/test_interview_answers.py`
- 新建： `python-backend/tests/integration/test_evaluation_graph.py`
- 新建： `frontend/src/pages/InterviewRoomPage.tsx`
- 新建： `frontend/src/modules/interview/components/QuestionNavigator.tsx`
- 新建： `frontend/src/modules/interview/components/AnswerEditor.tsx`
- 新建： `frontend/src/modules/interview/components/InterviewProgress.tsx`
- 新建： `frontend/src/modules/interview/__tests__/room.spec.ts`
- 修改： `python-backend/src/interview_guide/modules/interview/router.py`

**接口：**
- 产出：开始、当前问题、提交/更新答案、下一题、恢复未完成会话和完成会话端点。
- 产出：已注册 topic `interview.evaluation.requested`。

- [ ] **步骤 1：编写失败的答题 API 测试**

覆盖开始、答案创建/更新、`Idempotency-Key`、过期 version 返回 409、问题所有权、空/超长答案、恢复当前序号、完成前置条件，以及原子的 `EVALUATING + EvaluationJob + Outbox` 事务。

- [ ] **步骤 2：编写失败的评估图测试**

把答案划分为每批最多 8 条的稳定批次，最大可配置并发为 3。断言批次 ID 确定、只重试失败批次、每个 answer/version 只有一个结果、加权聚合、跳过已删除/已取消会话、重复任务投递安全，以及 checkpoint 恢复。

- [ ] **步骤 3：定义评估载荷**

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

- [ ] **步骤 4：实现图与有界并行**

节点依次为 `load_answers`、`partition_batches`、并行 `evaluate_batch`、`aggregate`、`persist_report`、`mark_completed`。各评估节点不打开共享 AsyncSession；外部调用完成后在短事务中持久化。保存 Prompt、模型、Provider、rubric 和输入哈希。

- [ ] **步骤 5：实现 React 面试房间**

防抖后只通过幂等答案 API 自动保存；展示已保存/保存中/错误状态。重新加载时获取未完成会话和当前答案。只有服务端接受完成状态转换后才禁用编辑。

- [ ] **步骤 6：验证答题与评估**

```bash
cd python-backend && uv run pytest tests/api/test_interview_answers.py tests/integration/test_evaluation_graph.py -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/interview
```

预期：通过。

- [ ] **步骤 7：提交面试执行流程**

```bash
git add python-backend/src/interview_guide/modules/interview python-backend/src/interview_guide/resources/prompts python-backend/tests frontend/src/modules/interview frontend/src/pages/InterviewRoomPage.tsx frontend/src/api/generated.ts
git commit -m "feat: add interview answers and evaluation"
```

---

### 任务 21：实现报告、导出、AI 评测数据集与面试 E2E

**文件：**
- 新建： `python-backend/src/interview_guide/modules/interview/report_service.py`
- 新建： `python-backend/tests/api/test_interview_reports.py`
- 新建： `python-backend/tests/evals/fixtures.py`
- 新建： `python-backend/tests/evals/test_resume_question_relevance.py`
- 新建： `python-backend/tests/evals/test_interview_scoring.py`
- 新建： `python-backend/tests/evals/data/question_cases.json`
- 新建： `python-backend/tests/evals/data/scoring_cases.json`
- 新建： `frontend/src/pages/InterviewReportPage.tsx`
- 新建： `frontend/src/modules/interview/components/EvaluationProgress.tsx`
- 新建： `frontend/src/modules/interview/components/InterviewReport.tsx`
- 新建： `frontend/src/modules/interview/components/ScoreChart.tsx`
- 新建： `frontend/src/modules/interview/__tests__/report.spec.ts`
- 新建： `frontend/tests/e2e/text-interview.spec.ts`

**接口：**
- 产出：评估进度、报告详情、答案详情、重试评估和 PDF 导出。
- 产出：使用确定性评估器 fixture 的离线 AI 质量测试套件。

- [ ] **步骤 1：编写失败的报告 API 测试**

覆盖进度、已完成报告、评估失败、逐答案详情、来源信息、使用新版本重试、签名 PDF、所有权，以及不可变生成报告与独立用户备注。

- [ ] **步骤 2：编写失败的 AI 质量测试**

问题 fixture 断言所需简历/JD 事实已体现、禁止的虚构事实不存在，且类别分配满足边界。评分 fixture 断言优秀、部分相关和无关答案的排序与分数区间；不比较精确措辞。

- [ ] **步骤 3：编写失败的 React 与 Playwright 测试**

Playwright 覆盖配置 -> 生成进度 -> 答案自动保存 -> 浏览器刷新 -> 完成 -> 评估进度 -> 报告 -> PDF。还要测试失败批次重试和未授权报告 URL。

- [ ] **步骤 4：实现报告 API 与 React 报告页**

展示总分/分类分、逐答案证据、优势、改进项、建议和完整来源信息。图表接收规范化类型数据，并提供无障碍表格替代。

- [ ] **步骤 5：验证完整文本面试**

```bash
cd python-backend && uv run pytest tests/api/test_interview_reports.py tests/api/test_interview_answers.py tests/integration/test_evaluation_graph.py tests/evals -v
cd ../frontend && pnpm run api:generate && pnpm run typecheck && pnpm run test:unit -- --run src/modules/interview && pnpm exec playwright test tests/e2e/text-interview.spec.ts
```

预期：使用 Fake LLM/Embedding 时通过。

- [ ] **步骤 6：提交报告与 E2E**

```bash
git add python-backend/src/interview_guide/modules/interview python-backend/tests frontend/src/modules/interview frontend/src/pages/InterviewReportPage.tsx frontend/tests/e2e/text-interview.spec.ts frontend/src/api/generated.ts
git commit -m "feat: complete text mock interview experience"
```
