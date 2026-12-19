# S03: Drift, migrations, and FTS5 on both platforms

**Context to load:** `../02-data-model.md`, `../06-testing-strategy.md`, `../decisions/ADR-0003-drift-sqlite-fts5.md`, `../decisions/ADR-0006-ids-and-soft-delete.md`. Skills: `run-spike`, `write-migration`.
**Time box:** 1 day.

## Question
Do Drift + SQLite with FTS5 work on the target Android phone and Windows, with a tested schema migration and fast search at realistic size?

## Procedure
1. `spikes/S03/`: a tiny Dart/Flutter project with a `notes` table (sync columns per data model), an FTS5 table, and a repository that writes the change log in the same transaction.
2. Confirm FTS5 queries (prefix, phrase, ranking) run on Android and Windows.
3. Create schema v1 and v2 (add a nullable column) and run the migration test flow from the `write-migration` skill, including a pre-migration backup copy.
4. Seed 10,000 synthetic notes (average 300 chars, a few 20k chars). Measure insert time, search time, and database size on the phone.
5. Check UUIDv7 generation package choice and that raw_text immutability can be enforced by a test.

## Results (fill in)
| Check | Android | Windows | Notes |
|---|---|---|---|
| FTS5 available | | | |
| Migration v1 to v2 passes | | | |
| 10k notes search p95 | | | |
| DB size at 10k | | | |

## Decision rule
Pass if FTS5 works on both and p95 search is under 200 ms on the phone at 10,000 notes. If FTS5 is missing on a platform, record exactly which package and flags are needed; if no fix exists, write a new ADR before Week 2.

## Output
Verified package set and versions for `docs/DEPENDENCIES.md`, and the reusable migration-test harness for `packages/lifeos_core`.
