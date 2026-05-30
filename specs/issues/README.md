# Agents PRD Issue Breakdown

Source PRD: `specs/agents-prd.md`

These issue drafts were generated with the `to-issues` skill using tracer-bullet vertical slices. The project does not currently define an external issue tracker or triage label vocabulary, so these files are local publish-ready drafts.

## Dependency Order

1. `001-define-pipeline-data-contracts.md`
2. `002-implement-collector-daily-raw-capture.md`
3. `003-implement-analyzer-labeling-pass.md`
4. `004-decide-organizer-output-format.md`
5. `005-implement-organizer-article-generation.md`
6. `006-define-pipeline-run-policy.md`
7. `007-add-progress-tracking.md`
8. `008-schedule-daily-utc-pipeline.md`

## Notes

- Issues marked `HITL` need a human decision before implementation.
- Issues marked `AFK` should be independently implementable after their blockers are resolved.
- Issue `006` intentionally merges failure handling and rerun strategy into one run-policy decision.
