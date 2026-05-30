# Implement Analyzer Labeling Pass

Type: AFK

## What to build

Implement the analyzer slice for one complete daily run: read the latest collector raw file, analyze every candidate item, and produce structured analysis output that includes a Chinese summary, key highlights, score, score reason, verification status, and 3 dimension labels.

This should be a complete vertical slice from raw input to analyzer output, but it should not write final article files. Final knowledge entry creation belongs to the organizer.

## Acceptance criteria

- [ ] Read the latest compatible file from `knowledge/raw/`.
- [ ] Produce one analysis record per valid raw item.
- [ ] Each record includes a Chinese summary and 3 to 5 highlights.
- [ ] Each record includes a 1 to 10 integer score and Chinese score reason.
- [ ] Each record includes exactly 3 dimension labels or a documented reason if labels cannot be assigned.
- [ ] Mark incomplete or uncertain records as `needs_review`.
- [ ] Do not edit raw files or final article files.

## Blocked by

- `001-define-pipeline-data-contracts.md`
- `002-implement-collector-daily-raw-capture.md`
