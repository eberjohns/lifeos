# Week 02: Search, tags, export and backup

**Branch:** `week-02-search-backup`  |  **Tag when done:** `week-02-done`  |  **Features:** F02, F03

## Context to load (only these)
- `docs/features/F02-search-tags.md`
- `docs/features/F03-export-backup-migrations.md`
- `docs/06-testing-strategy.md`
- Tasks and acceptance criteria live in the feature file(s). This checklist adds the gates.

## Definition of done for the week
- [ ] Search over 10,000 seeded notes under 200 ms p95 on phone
- [ ] Tags work and filter
- [ ] Backup and restore proven on a spare install; pre-migration backup verified by test
- [ ] docs/export-format.md written
- [ ] Schema v2 migration test passes from realistic v1 data

## Standard gates (every week)
- [ ] `flutter analyze` and all tests pass
- [ ] New or changed schema has a migration and a migration test
- [ ] Works with laptop off, internet off, and AI off where relevant
- [ ] Polish checklist passed for touched screens (`docs/05-ux-and-design-system.md`)
- [ ] Installed on the real device and used for at least one real day
- [ ] `progress/LOG.md`, feature checklist, `progress/ROADMAP.md`, and `docs/` updated
- [ ] Review request written at `progress/reviews/week-02.md`
- [ ] Merged to `main`, tagged `week-02-done`

## What to send Claude
Send the export-format doc and the backup/restore test evidence; Claude reviews data safety closely.
