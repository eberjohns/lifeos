# Week 00: Spikes and repo bootstrap

**Branch:** `week-00-spikes`  |  **Tag when done:** `week-00-done`  |  **Features:** spikes/S01 to S04 (docs/spikes/*.md)

## Context to load (only these)
- `docs/spikes/S01-stt-benchmark.md`
- `docs/spikes/S02-lan-connectivity.md`
- `docs/spikes/S03-drift-fts5.md`
- `docs/spikes/S04-design-tokens.md`
- `docs/01-architecture.md (repo layout)`
- `docs/05-ux-and-design-system.md`
- Tasks and acceptance criteria live in the feature file(s). This checklist adds the gates.

## Definition of done for the week
- [ ] Repo skeleton created per architecture doc; Dart workspace resolves; `flutter doctor` clean
- [ ] docs/DEPENDENCIES.md and progress/COMMANDS.md created and accurate
- [ ] S01 results recorded, STT model chosen (or flagged to Claude)
- [ ] S02 results recorded; pinned-TLS approach confirmed or new ADR
- [ ] S03 results recorded; FTS5 and migration harness proven on phone and Windows
- [ ] S04: look chosen by the developer; tokens in packages/lifeos_ui; product name decided or deferred explicitly
- [ ] Spike code lives only under spikes/

## Standard gates (every week)
- [ ] `flutter analyze` and all tests pass
- [ ] New or changed schema has a migration and a migration test
- [ ] Works with laptop off, internet off, and AI off where relevant
- [ ] Polish checklist passed for touched screens (`docs/05-ux-and-design-system.md`)
- [ ] Installed on the real device and used for at least one real day
- [ ] `progress/LOG.md`, feature checklist, `progress/ROADMAP.md`, and `docs/` updated
- [ ] Review request written at `progress/reviews/week-00.md`
- [ ] Merged to `main`, tagged `week-00-done`

## What to send Claude
Send Claude the three results tables (S01, S02, S03) and screenshots from S04. Claude confirms decisions before Week 1.
