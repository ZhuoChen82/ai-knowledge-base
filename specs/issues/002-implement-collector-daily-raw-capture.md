# Implement Collector Daily Raw Capture

Type: AFK

## What to build

Implement the collector slice for one complete daily run: fetch the weekly GitHub Trending list, filter for AI/LLM/Agent/AIGC/developer-tool relevance, rank candidates by visible popularity, and write the Top 10 raw records to `knowledge/raw/`.

The completed slice should produce a date-stamped raw JSON file that downstream stages can consume without needing to re-fetch the source page.

## Acceptance criteria

- [ ] Generate `knowledge/raw/github-trending-{date}.json`.
- [ ] Include at least `title`, `url`, `source`, `popularity`, `summary`, and `collected_at` for each item.
- [ ] Use `github_trending` as the source value.
- [ ] Sort results by weekly popularity, preferring `stars_this_week` when available.
- [ ] Do not overwrite or delete existing raw collection files unless explicitly requested.
- [ ] Handle source fetch or parsing failures with a clear error result.

## Blocked by

- `001-define-pipeline-data-contracts.md`
