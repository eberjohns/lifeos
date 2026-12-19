# F03: Export, backup, and safe migrations

**Week(s):** 2  |  **Depends on:** F01  |  **Status:** not started

## Context to load
- `docs/02-data-model.md`
- `docs/06-testing-strategy.md`
- Skill: `write-migration`

## Goal
The developer's data is never trapped or lost: one-tap backup, restore that is tested, a documented JSON export, and automatic backup before any migration.

## In scope
- Automatic pre-migration database backup, keep the last 5, abort migration if backup fails
- Manual 'Back up now' producing a single `.lifeos` archive (zip: `manifest.json`, `data/*.json`, `attachments/` later)
- Versioned export schema (`format_version`), checksums, device and time metadata
- Restore from archive: replace mode with a preview (counts per type) and a final confirmation; merge mode may wait for F08
- Share/save the archive through the Android share sheet
- Recovery screen if the DB is unreadable after migration

## Not in this feature
- Merge restore (decide after F08)
- Backup encryption (backlog until after daily use)
- Scheduled automatic backups (Week 10 candidate)

## Behavior and UX
- Backup shows size and counts; restore preview shows what will change
- Restore never starts without explicit confirmation and a pre-restore backup
- Errors say what is safe: 'Your current data was not changed.'

## Data
- `manifest.json`: `format_version`, `app_version`, `created_at`, `device_id`, counts, sha256 per file
- One JSON file per entity type, array of rows with all columns, including soft-deleted rows
- Schema document `docs/export-format.md` created and kept current

## Offline and failure behavior
- Works offline
- Interrupted export leaves no half-written file visible
- Low disk space: fail early with a clear message

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Round trip: export, wipe a test DB, import: identical logical content
- [ ] A corrupted or newer-format archive fails safely with a clear message
- [ ] Migration test proves the backup is created before migrating and restore of that backup works
- [ ] Export of 10,000 notes finishes without freezing the UI (runs in an isolate)
- [ ] `raw_text` preserved bit-for-bit

## Tasks
- [ ] Write `docs/export-format.md`
- [ ] Pre-migration backup hook + recovery screen
- [ ] Export/import engine in `lifeos_core`
- [ ] Backup and restore UI in Settings
- [ ] Round-trip and failure tests
- [ ] Polish pass

## Tests required
- Round trip test for every entity type present
- Archive validation tests (bad checksum, missing manifest, future version)
- Migration backup test

## Manual check by the developer
- Make a backup, restore it on a spare install or emulator, and check your real notes appear

## Risks and watch-outs
- Keep export code table-driven so each new entity registers itself (see `add-synced-entity`)
- Do not include secrets or tokens in exports
