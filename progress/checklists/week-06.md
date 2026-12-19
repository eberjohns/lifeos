# Week 06: Sync v1, part A (push/pull core)

**Branch:** `week-06-sync-a`  |  **Tag when done:** `week-06-done`  |  **Features:** F08 (Week 6 items)

## Context to load (only these)
- `docs/features/F08-sync-v1.md`
- `docs/03-sync-protocol.md`
- `docs/decisions/ADR-0007-sync-v1-conflicts.md`
- `docs/02-data-model.md`
- Tasks and acceptance criteria live in the feature file(s). This checklist adds the gates.

## Definition of done for the week
- [ ] Contract fixtures shared by client and hub tests
- [ ] Notes, tags, and record_tags sync both ways
- [ ] Idempotent apply verified; repeated sync changes nothing
- [ ] Status pill and manual Sync now work

## Standard gates (every week)
- [ ] `flutter analyze` and all tests pass
- [ ] New or changed schema has a migration and a migration test
- [ ] Works with laptop off, internet off, and AI off where relevant
- [ ] Polish checklist passed for touched screens (`docs/05-ux-and-design-system.md`)
- [ ] Installed on the real device and used for at least one real day
- [ ] `progress/LOG.md`, feature checklist, `progress/ROADMAP.md`, and `docs/` updated
- [ ] Review request written at `progress/reviews/week-06.md`
- [ ] Merged to `main`, tagged `week-06-done`

## What to send Claude
Claude reviews the protocol implementation and tests against the spec.
