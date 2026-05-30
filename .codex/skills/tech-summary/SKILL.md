---
name: tech-summary
description: 当需要对采集的技术内容进行深度分析总结时使用此技能
allowed-tools:
  - Read
  - Grep
  - Glob
  - WebFetch
---

# Tech Summary 技能

## 使用场景

当需要对 `knowledge/raw/` 中最新采集的技术内容进行深度分析、总结、评分、标签建议和趋势发现时，使用此技能。

适用任务包括：

- 分析 GitHub Trending、Hacker News 等来源的原始采集结果。
- 为每条技术内容生成简洁、准确、可复核的中文摘要。
- 识别项目技术亮点、潜在价值、适用场景和风险。
- 汇总一批技术内容中的共同主题、新概念和趋势信号。

## 执行步骤

1. 读取 knowledge/raw/ 最新采集文件

   使用文件时间或文件名日期定位 `knowledge/raw/` 下最新采集 JSON 文件。读取前确认文件结构完整，优先处理 `items` 数组中的项目条目。

2. 逐条深度分析

   对每个项目进行结构化分析：摘要不超过 50 字；技术亮点提炼 2 到 3 个，并基于仓库描述、README、topics、stars、语言等可验证事实；给出 1 到 10 分评分并附理由；提供标签建议，标签应使用小写英文。

3. 趋势发现

   汇总全部项目，识别共同主题、新概念、技术方向、工具链变化和可能形成后续跟踪价值的趋势信号。趋势判断必须来自项目事实，不得凭空扩展。

4. 输出分析结果 JSON

   将分析结果整理为 JSON。输出应包含来源文件、分析时间、逐条项目分析、整体趋势发现和评分分布，供后续整理 Agent 或人工审核使用。

## 评分标准

- 9-10：改变格局。项目可能显著改变开发范式、基础设施能力或关键技术路线。
- 7-8：直接有帮助。项目能解决明确工程问题，具备较高实用价值或近期采用价值。
- 5-6：值得了解。项目有一定信息价值、启发性或观察价值，但短期影响有限。
- 1-4：可略过。项目相关性较弱、工程成熟度不足、信息增量有限或缺少明确应用场景。

## 注意事项

- 15 个项目中 9-10 分不超过 2 个，避免评分通胀。
- 摘要必须不超过 50 字，表达应准确、克制，不夸大项目能力。
- 技术亮点必须用事实说话，避免把营销口径或推测写成确定结论。
- 不确定的信息必须标记为待核验，不得冒充原文事实。
- 不得伪造 stars、topics、语言、仓库地址、发布日期或作者信息。
- 不得采集、保存或分发 API Key、访问令牌、Cookie、私钥、密码等敏感信息。
- 输出 JSON 前应检查字段完整性，确保可被后续流程稳定读取。

## 输出格式

建议输出文件路径：

```text
knowledge/raw/tech-summary-YYYY-MM-DD.json
```

JSON 结构：

```json
{
  "source": "github_trending",
  "skill": "tech-summary",
  "input_file": "knowledge/raw/github-trending-YYYY-MM-DD.json",
  "analyzed_at": "2026-05-30T09:30:00Z",
  "items": [
    {
      "name": "owner/repo",
      "url": "https://github.com/owner/repo",
      "summary": "项目用于构建 AI Agent 工具链，近期活跃且工程目标清晰。",
      "technical_highlights": [
        "使用 Python 实现，便于与主流 LLM 工具链集成。",
        "topics 包含 llm、agent、rag，定位与项目描述一致。"
      ],
      "score": 8,
      "score_reason": "直接解决 Agent 工程集成问题，项目定位清晰且具备近期采用价值。",
      "tags": [
        "llm",
        "agent",
        "developer-tools"
      ]
    }
  ],
  "trends": {
    "common_themes": [
      "Agent 工具链继续向工程化、可观测和部署集成方向发展。"
    ],
    "new_concepts": [
      "面向多 Agent 协作的轻量运行时。"
    ]
  },
  "score_distribution": {
    "9-10": 1,
    "7-8": 8,
    "5-6": 5,
    "1-4": 1
  }
}
```
