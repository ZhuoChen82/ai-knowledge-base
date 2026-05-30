# Add Progress Tracking

Type: AFK

## What to build

Add progress tracking for each daily pipeline run. The tracking record should capture stage status, timing, input and output artifacts, item counts, and error summaries for `collector`, `analyzer`, and `organizer`.

The completed slice should make a run auditable without exposing secrets or storing unnecessary raw error dumps.

## Acceptance criteria

- [ ] Record each run with a stable run ID or date-based identifier.
- [ ] Track `collector`, `analyzer`, and `organizer` stage status separately.
- [ ] Record start time, end time, input files, output files, and item counts.
- [ ] Record concise failure summaries without secrets.
- [ ] Support statuses such as `pending`, `running`, `succeeded`, `failed`, and `skipped`.
- [ ] Make the tracking record readable by humans and future automation.

## Blocked by

- `006-define-pipeline-run-policy.md`
