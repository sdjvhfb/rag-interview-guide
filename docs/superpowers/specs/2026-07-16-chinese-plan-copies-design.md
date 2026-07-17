# 实施计划中文版副本设计

## 目标

在 `docs/superpowers/plans/` 中为现有 8 份实施计划分别创建完整中文版副本，同时保证英文原计划内容、文件名和链接均不发生变化。

## 文件命名

中文版与英文版位于同一目录，并在扩展名前增加 `-zh-CN`：

- `2026-07-16-python-resume-interview-platform-zh-CN.md`
- `2026-07-16-python-platform-01-foundation-zh-CN.md`
- `2026-07-16-python-platform-02-data-ai-infrastructure-zh-CN.md`
- `2026-07-16-python-platform-03-schedule-provider-zh-CN.md`
- `2026-07-16-python-platform-04-resume-zh-CN.md`
- `2026-07-16-python-platform-05-knowledge-pgvector-rag-zh-CN.md`
- `2026-07-16-python-platform-06-text-interview-zh-CN.md`
- `2026-07-16-python-platform-07-deployment-operations-zh-CN.md`

## 翻译范围

翻译以下内容：

- 文档标题、Goal、Architecture、Tech Stack 周边说明。
- 阶段名、Task 名、Step 名、Interfaces 描述。
- 业务规则、测试说明、运行说明、Expected 文字和提交边界说明。
- 表格标题、流程说明、Release Gates 和 Non-Goals。

保持以下内容原样：

- 文件路径、目录名和文件名。
- Python、TypeScript、JSON、Bash 和 PowerShell 代码块。
- 类名、函数名、方法签名、Protocol、Pydantic/TypeScript 类型名。
- API path、HTTP method、header、environment variable、topic、metric 和状态枚举。
- Shell 命令、测试命令和 Git commit message。
- 固定技术名称和库名称。

## 链接规则

- 中文总计划中的 7 个阶段链接指向对应的 `-zh-CN.md` 文件。
- 中文子计划中的 Master Plan 链接指向中文版总计划。
- 英文计划不增加反向链接，也不进行任何修改。

## 一致性要求

每对中英文文档必须保持：

- Task 数量和编号完全一致。
- Checkbox Step 数量完全一致。
- `Files` 中路径集合完全一致。
- `Run` 命令、代码块和 Git commit 命令完全一致。
- Markdown 代码围栏数量一致且成对闭合。
- 中文版内部相对链接全部有效。

## 验证方式

生成后执行只读检查：

1. 计算生成前后 8 份英文计划的 SHA-256，确认完全一致。
2. 确认新增 8 个 `-zh-CN.md` 文件。
3. 比较每对文档的 Task 编号、Step 数量、路径集合和代码围栏数量。
4. 检查中文版相对 Markdown 链接。
5. 搜索未翻译的主要结构词，例如 `Goal`、`Architecture`、`Task`、`Step`、`Expected`、`Produces` 和 `Depends on`；代码块及技术标识中的匹配不计入问题。
6. 搜索常见未完成标记和空占位内容。

## 非目标

- 不调整现有技术栈、架构、任务拆分和实现顺序。
- 不修复或重写英文计划中的业务内容。
- 不翻译代码标识符、命令、路径或 commit message。
- 不合并中英文内容到同一个文件。
