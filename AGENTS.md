# AGENTS.md

## 项目概述

本项目是一个面向 AI/LLM/Agent 领域的知识库助手，自动从 GitHub Trending 和 Hacker News 采集技术动态，经过 AI 分析、摘要、标签化和结构化处理后，以 JSON 形式沉淀到本地知识库，并支持通过 Telegram、飞书等渠道进行多渠道分发。

## 技术栈

- Python 3.12
- Codex
- LangGraph
- OpenClaw

## 编码规范

编码规范按 `MUST`、`SHOULD`、`MAY` 三层执行：`MUST` 面向 CI、
pre-commit 和 Agent 自检；`SHOULD` 面向代码评审和设计判断；`MAY`
面向项目演进建议。完整规范见 `specs/coding-standards.md`。

### MUST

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

### SHOULD

- 公共模块、类、函数应编写 Google 风格 docstring。
- Python 变量名、函数名、文件名应使用 `snake_case`。
- 采集、分析、存储、分发逻辑应保持职责分离，避免在单个函数中混合多个阶段。
- 外部 API、网页内容和 AI 生成结果应做异常处理和数据校验。
- AI 生成内容不得冒充原文事实；不确定信息应标记为待核验。
- TODO 应写明负责人或原因，例如 `TODO(owner): reason`，避免无归属 TODO 长期留在主分支。
- 魔法字符串应优先替换为常量、枚举或配置；JSON 字段名、测试样例、日志文本等合理场景除外。

### MAY

- 新增复杂规则时，可以在 `specs/` 下补充设计说明或验收清单。
- 对跨模块行为、分发策略、标签体系等长期决策，可以使用 ADR 或独立规范文档记录。
- 当规则尚未具备自动化校验时，可以先以 review checklist 形式执行，再逐步接入 CI。

## 项目结构

```text
.Codex/
  agents/
    collector.md
    analyst.md
    curator.md
  skills/
    github_trending.md
    hacker_news.md
    knowledge_distillation.md
knowledge/
  raw/
    github_trending/
    hacker_news/
  articles/
    YYYY-MM-DD/
```

目录说明：

- `.Codex/agents/`：存放不同 Agent 的角色定义、任务边界和协作规范。
- `.Codex/skills/`：存放可复用技能说明，例如采集、解析、摘要、分发等能力。
- `knowledge/raw/`：保存原始采集数据，按来源和日期归档。
- `knowledge/articles/`：保存经过分析整理后的结构化知识条目。

## 知识条目 JSON 格式

每条知识应保存为独立 JSON 对象，字段如下：

```json
{
  "id": "2026-05-30-github-owner-repo",
  "title": "Example AI Agent Framework",
  "source": "github_trending",
  "source_url": "https://github.com/owner/repo",
  "collected_at": "2026-05-30T09:00:00Z",
  "published_at": null,
  "summary": "一句话概括该项目、文章或讨论的核心价值。",
  "key_points": [
    "关键点 1",
    "关键点 2",
    "关键点 3"
  ],
  "tags": [
    "llm",
    "agent",
    "rag"
  ],
  "category": "agent_framework",
  "language": "Python",
  "importance_score": 0.82,
  "status": "draft",
  "distribution": {
    "telegram": "pending",
    "feishu": "pending"
  },
  "metadata": {
    "stars": 12345,
    "comments": 42,
    "repository": "owner/repo"
  }
}
```

字段要求：

- `id`：全局唯一，建议包含日期、来源和稳定标识。
- `title`：原始标题或经过轻微清洗后的标题。
- `source`：数据来源，例如 `github_trending`、`hacker_news`。
- `source_url`：原文、项目或讨论链接。
- `summary`：AI 生成的中文摘要，要求准确、克制，不夸大。
- `key_points`：结构化要点，通常 3 到 5 条。
- `tags`：标准化标签，全部使用小写英文。
- `status`：知识条目状态，可选值为 `draft`、`reviewed`、`published`、`archived`。
- `distribution`：记录不同渠道的分发状态，可选值为 `pending`、`sent`、`failed`、`skipped`。
- `metadata`：保存来源相关的扩展信息，不得替代核心字段。

## Agent 角色概览

| 角色 | 主要职责 | 输入 | 输出 |
| --- | --- | --- | --- |
| 采集 Agent | 从 GitHub Trending、Hacker News 等来源抓取 AI/LLM/Agent 相关动态，去重并保存原始数据 | 来源配置、关键词、时间窗口 | `knowledge/raw/` 下的原始 JSON |
| 分析 Agent | 对原始内容进行相关性判断、摘要、标签化、重要性评分和风险识别 | 原始 JSON、项目标签体系 | 符合知识条目格式的草稿 JSON |
| 整理 Agent | 审核字段完整性，统一命名、分类、状态，并准备 Telegram/飞书分发内容 | 草稿 JSON、分发规则 | `knowledge/articles/` 下的正式知识条目 |

## 红线

以下操作绝对禁止：

- 禁止提交、保存或分发任何 API Key、访问令牌、Cookie、私钥、密码等敏感信息。
- 禁止绕过 GitHub、Hacker News、Telegram、飞书等平台的访问限制、权限控制或服务条款。
- 禁止伪造来源、伪造发布日期、伪造作者、伪造热度数据或虚构不存在的项目。
- 禁止将 AI 生成内容冒充为原文事实；不确定信息必须标记为待核验。
- 禁止覆盖或删除 `knowledge/raw/` 中的原始采集数据，除非有明确的数据清理任务和备份策略。
- 禁止使用裸 `print()` 输出日志、调试信息或分发内容。
- 禁止在未校验 JSON schema 的情况下写入 `knowledge/articles/`。
- 禁止自动分发 `draft` 状态的知识条目。
- 禁止采集、整理或分发明显涉及恶意软件、凭证盗取、规避安全检测的操作指南。
- 禁止在没有人工确认的情况下批量删除、重命名或迁移知识库文件。
