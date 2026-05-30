# Define Pipeline Data Contracts

Type: HITL

## What to build

Define the data contracts between `collector`, `analyzer`, and `organizer` for the daily AI knowledge pipeline. The contract should clarify how data moves through the pipeline, which fields each stage must produce, and which intermediate artifacts are canonical.

This issue should resolve whether the pipeline passes data through files, messages, or a hybrid approach. The current project already stores raw data in `knowledge/raw/` and final knowledge entries in `knowledge/articles/`, so the decision should fit that structure unless there is a strong reason to change it.

## Acceptance criteria

- [ ] Define the collector raw output contract, including required fields and file location.
- [ ] Define the analyzer output contract, including summary, score, score reason, and 3 dimension labels.
- [ ] Define the organizer input contract and final article output contract.
- [ ] Decide whether stage-to-stage data transfer uses files, messages, or both.
- [ ] Document how `collected_at` is produced and preserved across stages.

## Blocked by

None - can start immediately.
