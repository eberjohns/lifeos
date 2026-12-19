# Testing strategy

Related: `skills/write-migration`, `skills/add-synced-entity`.

## Goals
Protect the user's data first, then flows, then looks. Tests must run fast locally and in CI with no devices for the bulk of them.

## Layers
| Layer | What | Tooling |
|---|---|---|
| Unit | Pure logic: date parser, recurrence, ID generation, conflict rules, export mapping | `dart test` |
| Database | DAOs and repositories on in-memory SQLite: CRUD, soft delete, change log, FTS, `raw_text` immutability | Drift in-memory |
| Migration | Open DB at version N-1 with realistic synthetic data, migrate, assert | Drift schema snapshots |
| Contract | Same fixture JSON validated by both client and hub code (push/pull envelopes) | shared fixtures in `packages/lifeos_sync/test/fixtures/` |
| Widget | Key flows: capture, edit, trash/undo, review screen | `flutter_test` |
| Integration | Two in-process "devices" syncing through the real hub code; later on-device smoke test | `integration_test` |
| Manual | On the real phone and laptop each week; listed in the week checklist | the developer |

## Must-have tests by invariant
- `raw_text` is never changed by any repository method.
- Soft-deleted rows disappear from lists but remain in the DB, in exports, and sync as tombstones.
- Applying the same change twice produces the same state.
- Export then import into an empty DB gives an identical logical state.
- Every migration preserves row counts and key values.
- Search finds text in title and body, and not in deleted notes.

## Synthetic data
A `tools/seed` generator produces realistic fake notes, tasks, and events (including unicode, very long text, and code). Never use real personal data in tests or screenshots.

## Benchmarks
Keep small benchmark scripts for list scroll with 5,000 notes, FTS query time at 10,000 notes, export time, and startup time. Record numbers in `progress/LOG.md` when they change.

## Definition of done (every feature)
1. Acceptance criteria in the feature file are met, each with recorded evidence.
2. `flutter analyze` and all tests pass.
3. New or changed schema has a migration and migration test.
4. Works offline and with the laptop off where relevant.
5. Polish checklist passed for touched screens.
6. Docs and checklists updated; review request written.
7. Installed on the real phone and used for at least one real day (for phone-facing features).
