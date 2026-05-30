---
name: github-trending
description: Collect GitHub Trending repositories by scraping github.com/trending and repository-page HTML, filter the Top 50 for AI/LLM/agent/ML topics, and return a validated JSON array with name, url, stars, topics, and description. Use when the user asks to collect, fetch, crawl, scrape, pull, list, rank, scan, check, get, or summarize GitHub Trending, trending repos, hot GitHub projects, popular repositories, 今日热门项目, GitHub 热榜, GitHub 趋势, 开源热门项目, AI 项目, LLM 项目, Agent 项目, ML repo, or requests JSON/stdout output for GitHub trending data without using the GitHub API, persistence, deduplication, database writes, or article generation.
allowed-tools:
  - WebFetch
  - Bash
---

# GitHub Trending

## Purpose

Fetch `github.com/trending` Top 50 repositories, inspect each repository page
for topics, keep repositories whose topics include AI, LLM, agent, or ML
signals, and output only a JSON array to stdout.

## Contract

Return a JSON array. Each item must contain exactly these core fields:

```json
[
  {
    "name": "owner/repo",
    "url": "https://github.com/owner/repo",
    "stars": 12345,
    "topics": ["llm", "agent"],
    "description": "Repository description from GitHub."
  }
]
```

## Workflow

1. Fetch `https://github.com/trending`.
2. Parse the Trending HTML, not the GitHub API.
3. Read the first 50 repository cards in page order.
4. Extract `name`, `url`, `stars`, and `description` from the Trending page.
5. Fetch each candidate repository page HTML to extract repo topics.
6. Keep only repositories with at least one normalized topic matching:
   `ai`, `artificial-intelligence`, `llm`, `large-language-model`,
   `agent`, `ai-agent`, `agents`, `ml`, `machine-learning`.
7. Validate the full result with JSON schema before returning it.
8. Output the JSON array to stdout.

## Boundaries

- Do not call the GitHub API.
- Do not infer topics from descriptions, README text, language, or repo names.
- Do not write to a database or persist files.
- Do not deduplicate results; the caller owns deduplication.
- Do not create summaries, articles, tags, categories, or distribution payloads.
- Do not throw on fetch, parse, timeout, or validation failure; return `[]`.
- Complete a single run in under 10 seconds when the network responds normally.

## Failure Policy

Return `[]` when:

- Trending HTML cannot be fetched or parsed.
- Repository topics cannot be fetched within the time budget.
- Any item fails schema validation.
- GitHub changes markup enough that extraction becomes uncertain.

## Validation

The output is valid only when:

- It is parseable JSON.
- The root value is an array.
- Every item has `name`, `url`, `stars`, `topics`, and `description`.
- `name`, `url`, and `description` are strings.
- `stars` is a non-negative integer.
- `topics` is an array of lowercase strings.

Run `skill-invoke github-trending` and verify that stdout is valid JSON with
complete fields. On any failure path, stdout must be `[]`.
