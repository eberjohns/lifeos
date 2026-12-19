# Data model

Related ADRs: 0003, 0006, 0007, 0008, 0013. Authoritative schema is the Drift code; update this file in the same commit as any change.

## Conventions
- Timestamps: INTEGER UTC epoch milliseconds. Dates without time (checklist occurrence day): TEXT `YYYY-MM-DD`.
- IDs: UUIDv7 as TEXT, generated on the device that creates the row.
- Booleans: INTEGER 0/1. Enums: TEXT with a CHECK or a Dart enum mapped by name.
- JSON columns: TEXT, validated in Dart.

## Standard sync columns (every synced table)
| Column | Type | Meaning |
|---|---|---|
| `id` | TEXT PK | UUIDv7 |
| `created_at` | INTEGER | creation time |
| `updated_at` | INTEGER | last local edit time (device clock; only a tie-breaker) |
| `deleted_at` | INTEGER NULL | soft delete (tombstone) |
| `device_id` | TEXT | device that made the last change |
| `rev` | INTEGER | local counter, +1 per write |
| `server_seq` | INTEGER NULL | hub-assigned order; NULL until the hub accepted this version |

`change_log` (not synced as a table; it is the outbox): `change_id` (UUIDv7 PK), `entity`, `entity_id`, `op` (`upsert`|`delete`), `base_server_seq`, `payload` (JSON of the row), `created_at`, `pushed_at` NULL.

## Tables by feature

### F01 to F03 (Weeks 1-2)
**notes**: sync columns + `title` NULL, `raw_text` NOT NULL (immutable), `body` NOT NULL, `note_type` DEFAULT `generic`, `structured_data` JSON NULL, `capture_method` (`typed`|`voice`|`shared`|`quickdrop`|`import`), `pinned` 0/1.
- Invariant: `raw_text` never changes after insert (test + repository guard). `body` starts equal to `raw_text`.
- Note types in v1: `generic`, `checklist` (reserved), `song`, `media`, `research`, `reference`. Renderers choose presentation; storage is the same table.

**tags**: sync columns + `name` (unique, case-insensitive), `color` NULL.
**record_tags**: sync columns + `record_type`, `record_id`, `tag_id` (unique triple).
**notes_fts**: FTS5 virtual table over `title`, `body` (external content or triggers). Local only, never synced; rebuilt after import or sync apply.
**app_meta**: key/value local settings and `schema_version`, `device_id`, `hub_cursor`. Not synced.
**conflict_log**: `id`, `entity`, `entity_id`, `losing_payload` JSON, `winning_server_seq`, `detected_at`, `resolved_at` NULL. Local record that no edit is silently lost.

### F05 to F07 (Weeks 4-5)
**devices**: `id`, `name`, `role` (`phone`|`laptop`), `paired_at`, `last_seen_at`, `revoked_at` NULL, `token_hash`, `cert_fingerprint`.
**quickdrop_items**: sync-free (hub-owned, transient): `id`, `kind` (`text`|`code`|`file`), `text` NULL, `attachment_id` NULL, `language` NULL, `from_device_id`, `created_at`, `expires_at` NULL, `status` (`ready`|`downloaded`|`deleted`).
**attachments**: sync columns + `owner_type` NULL, `owner_id` NULL, `file_name`, `mime`, `size_bytes`, `sha256`, `local_path` NULL, `transfer_state` (`local_only`|`pending_upload`|`uploaded`|`pending_download`|`complete`|`failed`).

### F09 (Week 8)
**tasks**: sync columns + `title`, `status` (`todo`|`doing`|`done`|`cancelled`), `priority` (0-3), `due_at` NULL, `due_all_day` 0/1, `notes`, `completed_at` NULL.
**checklists**: sync columns + `title`, `rrule` NULL, `anchor_date` NULL, `archived_at` NULL.
**checklist_items**: sync columns + `checklist_id`, `text`, `position`. These are the template items.
**checklist_occurrences**: sync columns + `checklist_id`, `occurrence_date` (`YYYY-MM-DD`), `completed_at` NULL. Unique on (`checklist_id`, `occurrence_date`).
**occurrence_items**: sync columns + `occurrence_id`, `item_id`, `checked_at` NULL. Each occurrence keeps its own completion history.

### F10 and F11 (Weeks 9-10)
**events**: sync columns + `title`, `start_at`, `end_at` NULL, `tz` (IANA id), `all_day` 0/1, `event_type` (`meeting`|`academic`|`personal`|`deadline`|`appointment`|`project`), `status` (`confirmed`|`tentative`|`cancelled`), `description`, `rrule` NULL, `reminder_minutes` JSON NULL, `source_capture_ref` NULL.
**projects**: sync columns + `title`, `description`, `status` (`active`|`paused`|`done`|`archived`).
**relations**: sync columns + `source_type`, `source_id`, `target_type`, `target_id`, `relation_type` (`links_to`|`belongs_to`|`derived_from`|`supports`|`mentions`), unique on the quadruple.

### F12 to F14 (Weeks 11+)
**captures**: sync columns + `capture_method`, `raw_content` (immutable), `audio_path` NULL, `transcript_confidence` NULL, `captured_at`, `processing_status` (`none`|`pending`|`processing`|`needs_review`|`confirmed`|`failed`|`dismissed`).
**proposals**: sync columns + `capture_id`, `target_type` (`event`|`task`|`note`|`link`), `fields` JSON, `field_provenance` JSON (per field: `deterministic`|`ml`|`llm`|`user`, plus method/version and confidence), `status` (`needs_review`|`confirmed`|`dismissed`), `resulting_record_id` NULL.
**processing_jobs**: sync columns + `capture_id`, `job_type`, `status`, `attempts`, `result` JSON, `model_name`, `model_version`, `error` NULL.

### F15 to F17
**vault_entries**: sync columns + `category` (`education`|`skill`|`achievement`|`project`|`experience`|`research`|`course`|`goal`|`reflection`|`milestone`), `title`, `description`, `date_start` NULL, `date_end` NULL, `verification` (`user_claim`|`user_confirmed`|`source_attached`|`third_party_verified`).
**sources**: sync columns + `owner_type`, `owner_id`, `service`, `source_item_id`, `url`, `collection`, `imported_at`, `last_synced_at`, `source_modified_at`, `import_method`, `integration_version`, `mode` (`snapshot`|`live`|`synced`).
**import_jobs**: sync columns + `service`, `status`, `started_at`, `finished_at`, `item_count`, `error`.

## Rules
- Adding a table: follow skill `add-synced-entity`. Changing one: skill `write-migration`.
- Relations are rows, not foreign keys, so any record can link to any other and export stays portable.
- Never store derived data without its provenance (method, version, confirmation state).
- Export format and version live in `features/F03-export-backup-migrations.md`.
