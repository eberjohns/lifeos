---
name: add-synced-entity
description: Use when adding any new table or record type that must sync between phone and laptop (notes, tasks, events, projects, tags, and so on). Ensures sync columns, repository, change log, migration, tests, export, and search wiring are all done.
---

# add-synced-entity

Read `docs/02-data-model.md` (sync columns) and `docs/03-sync-protocol.md` (change envelope) first.

1. **Table:** add to the Drift schema with the standard sync columns and sensible indexes (`updated_at`, `deleted_at`, foreign keys).
2. **Migration:** use the `write-migration` skill.
3. **Repository:** create/update/soft-delete/restore methods. Each write runs in one transaction that updates the row (`rev + 1`, `updated_at`, `device_id`) and appends to `change_log`.
4. **Entity registry:** register the entity name in the sync registry so push/pull can serialize and apply it. The apply path must be idempotent and ignore changes older than the stored `server_seq`.
5. **Export:** add the entity to the JSON export and import mapping (`docs/features/F03-export-backup-migrations.md`).
6. **Search:** if it has user text, add it to the FTS index.
7. **Tests:** repository CRUD, soft delete and restore, change-log written, idempotent apply of the same change twice, export/import round trip.
8. **Docs:** update `docs/02-data-model.md` in the same commit.
