---
name: write-migration
description: Use for any database schema change. Bumps the schema version, writes the migration, backs up before running, and adds a migration test using realistic data from the previous version.
---

# write-migration

The developer uses the app daily with real data, so a bad migration is the most expensive bug in this project.

1. Bump the schema version. Keep a snapshot of every released schema version in `packages/lifeos_core/test/schemas/` using Drift's schema tooling (look up the current `drift_dev schema` commands in the official docs).
2. Write the migration step (additive where possible: new nullable column or new table; avoid destructive changes; if a column must be reshaped, copy then swap).
3. **Backup first:** the app copies the database file to `backups/pre-migration-vN-<timestamp>.db` before applying any migration, keeps the last 5, and aborts the migration if the backup fails.
4. **Test:** open a database created at the previous version, filled with realistic synthetic rows (including soft-deleted rows, unicode text, and very long notes), run the migration, and assert row counts, key values, and that `raw_text` is unchanged.
5. **Failure path:** if the migration throws, the app must not open a half-migrated database; it shows a recovery screen offering to restore the backup.
6. Update `docs/02-data-model.md` and add a line to `progress/LOG.md` with the version bump.
