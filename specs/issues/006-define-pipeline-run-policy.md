# Define Pipeline Run Policy

Type: HITL

## What to build

Define the daily pipeline run policy, combining failure handling and rerun behavior into one decision. The policy should explain what happens when `collector`, `analyzer`, or `organizer` fails, and how operators can rerun the whole pipeline or a single stage without duplicating data or losing raw records.

This issue exists because failure behavior and rerun behavior are tightly coupled: the rerun strategy depends on what partial outputs are considered valid after failure.

## Acceptance criteria

- [ ] Define what happens when collector fails before producing raw output.
- [ ] Define what happens when analyzer partially analyzes a raw file.
- [ ] Define what happens when organizer detects duplicates or invalid entries.
- [ ] Define whether reruns are allowed by date, by stage, and by individual item.
- [ ] Define how reruns avoid duplicate article files.
- [ ] Define when human confirmation is required.
- [ ] Define how failed or skipped states are recorded.

## Blocked by

- `001-define-pipeline-data-contracts.md`
