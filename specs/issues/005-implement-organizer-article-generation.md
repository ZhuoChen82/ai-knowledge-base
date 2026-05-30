# Implement Organizer Article Generation

Type: AFK

## What to build

Implement the organizer slice for one complete daily run: read analyzer output, check for duplicates, normalize fields, and write final knowledge entries to `knowledge/articles/` according to the decided output format.

This issue should deliver a demoable path where analyzed GitHub Trending records become draft knowledge entries without modifying raw source files.

## Acceptance criteria

- [ ] Read analyzer output using the agreed contract.
- [ ] Check for duplicate URL, title, repository, and stable ID before writing.
- [ ] Write each final knowledge entry as a separate file.
- [ ] Use stable file names that include date, source, and slug.
- [ ] Default new entries to `draft`.
- [ ] Default distribution statuses to `pending`.
- [ ] Do not overwrite `knowledge/raw/` files.

## Blocked by

- `003-implement-analyzer-labeling-pass.md`
- `004-decide-organizer-output-format.md`
