# Decide Organizer Output Format

Type: HITL

## What to build

Decide the final output format for the organizer. The PRD says the organizer should produce Markdown, while the current knowledge base specification stores structured knowledge entries as JSON under `knowledge/articles/`.

The decision should settle whether organizer output is JSON, Markdown, or both, and how that choice affects downstream distribution through Telegram, Feishu, or other channels.

## Acceptance criteria

- [ ] Decide whether final organizer output is JSON, Markdown, or both.
- [ ] Define the target output directory structure.
- [ ] Define file naming rules for final artifacts.
- [ ] Decide whether the existing `draft`, `reviewed`, `published`, `archived` status model remains canonical.
- [ ] Document how final artifacts relate to Telegram and Feishu distribution.

## Blocked by

- `001-define-pipeline-data-contracts.md`
