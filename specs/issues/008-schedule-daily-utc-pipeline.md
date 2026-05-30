# Schedule Daily UTC Pipeline

Type: AFK

## What to build

Schedule the full AI knowledge pipeline to run daily at UTC 0:00 in the fixed order `collector -> analyzer -> organizer`.

The scheduled run should respect the data contracts, run policy, and progress tracking decisions. It should not distribute draft entries automatically.

## Acceptance criteria

- [ ] Trigger the pipeline once per day at UTC 0:00.
- [ ] Execute stages strictly in the order `collector -> analyzer -> organizer`.
- [ ] Stop or continue after failures according to the pipeline run policy.
- [ ] Write progress tracking records for every scheduled run.
- [ ] Do not automatically distribute `draft` knowledge entries.
- [ ] Provide a clear manual rerun path.

## Blocked by

- `002-implement-collector-daily-raw-capture.md`
- `003-implement-analyzer-labeling-pass.md`
- `005-implement-organizer-article-generation.md`
- `006-define-pipeline-run-policy.md`
- `007-add-progress-tracking.md`
