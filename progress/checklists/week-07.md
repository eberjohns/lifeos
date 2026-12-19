# Week 07: Sync v1, part B (conflicts and tombstones)

**Branch:** `week-07-sync-b`  |  **Tag when done:** `week-07-done`  |  **Features:** F08 (Week 7 items)

## Context to load (only these)
- `docs/features/F08-sync-v1.md`
- `docs/03-sync-protocol.md`
- `docs/decisions/ADR-0007-sync-v1-conflicts.md`
- Tasks and acceptance criteria live in the feature file(s). This checklist adds the gates.

## Definition of done for the week
- [ ] Deletes and restores sync as tombstones
- [ ] Offline edits on both sides yield conflict copies, nothing lost
- [ ] Failure-injection tests pass
- [ ] 3-day dogfood with no data discrepancy
- [ ] Hub restore from backup triggers safe resync prompt

## Standard gates (every week)
- [ ] `flutter analyze` and all tests pass
- [ ] New or changed schema has a migration and a migration test
- [ ] Works with laptop off, internet off, and AI off where relevant
- [ ] Polish checklist passed for touched screens (`docs/05-ux-and-design-system.md`)
- [ ] Installed on the real device and used for at least one real day
- [ ] `progress/LOG.md`, feature checklist, `progress/ROADMAP.md`, and `docs/` updated
- [ ] Review request written at `progress/reviews/week-07.md`
- [ ] Merged to `main`, tagged `week-07-done`

## What to send Claude
Highest-risk week. Claude reviews conflict code and test evidence before you rely on sync.
