# AI 知识库 · 编码规范 v0.1

本规范用于约束人类开发者和 Agent 的代码变更行为。规则按强度分为
`MUST`、`SHOULD`、`MAY` 三层：`MUST` 优先面向 CI、pre-commit
和 Agent 自检；`SHOULD` 面向代码评审和设计判断；`MAY` 面向项目演进建议。

## MUST

- 所有文本、Markdown、JSON、Python 源文件必须使用 UTF-8 编码。
- Python 代码必须遵循 PEP 8，并使用 `black` 格式化。
- 新增或修改 Python 代码时，必须优先运行项目质量门禁：`black`、`ruff`、`pytest`、`pytest --cov`。
- 若当前仓库尚未配置对应工具，必须在变更说明中明确说明“未配置，未运行”。
- 禁止使用裸 `print()` 输出日志、调试信息或分发内容；必须使用 Python `logging` 或项目日志工具。
- 禁止提交、保存或分发 API Key、访问令牌、Cookie、私钥、密码等敏感信息。
- 写入 `knowledge/articles/` 前，知识条目必须通过 JSON schema 校验。
- 禁止自动分发 `draft` 状态的知识条目。
- 禁止覆盖或删除 `knowledge/raw/` 原始采集数据，除非任务明确要求并说明备份策略。
- 若引入 TypeScript，必须启用 `strict` mode。

## SHOULD

- 公共模块、类、函数应编写 Google 风格 docstring。
- Python 变量名、函数名、文件名应使用 `snake_case`。
- 采集、分析、存储、分发逻辑应保持职责分离，避免在单个函数中混合多个阶段。
- 外部 API、网页内容和 AI 生成结果应做异常处理和数据校验。
- AI 生成内容不得冒充原文事实；不确定信息应标记为待核验。
- TODO 应写明负责人或原因，例如 `TODO(owner): reason`，避免无归属 TODO 长期留在主分支。
- 魔法字符串应优先替换为常量、枚举或配置；JSON 字段名、测试样例、日志文本等合理场景除外。

## MAY

- 新增复杂规则时，可以在 `specs/` 下补充设计说明或验收清单。
- 对跨模块行为、分发策略、标签体系等长期决策，可以使用 ADR 或独立规范文档记录。
- 当规则尚未具备自动化校验时，可以先以 review checklist 形式执行，再逐步接入 CI。

## 验证目标

项目质量门禁的目标工具链为：`black`、`ruff`、`pytest`、`pytest-cov`、
JSON schema validator、敏感信息扫描工具。若这些工具尚未配置，提交说明或
Agent 最终回复必须如实说明未运行的项目。
