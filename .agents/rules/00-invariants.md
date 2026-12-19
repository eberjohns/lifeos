# Invariants (always on)

Breaking any of these is a bug, even if tests pass.

## Data
1. **Local save first.** A save writes to the local database and returns. No network, laptop, or AI call may sit in that path.
2. **Raw is sacred.** `notes.raw_text` (and any future `raw_*` column) is set at insert and never updated. Edits go to `body`. A test must enforce this.
3. **Sync columns on every synced table:** `id` (UUIDv7 text), `created_at`, `updated_at` (UTC epoch ms), `deleted_at` (nullable), `device_id`, `rev`, `server_seq` (nullable). See `docs/02-data-model.md`.
4. **Soft delete only.** Hard delete happens only in an explicit "empty trash" action or retention job.
5. **All writes to synced tables go through repositories** that also write the change log in the same transaction. Never write to those tables directly from UI code.
6. **Time:** store UTC epoch ms. Events also store an IANA timezone id. Never compute with the device's current zone implicitly.
7. **Migrations:** every schema change bumps the version, has a migration, a migration test from the previous version using realistic data, and triggers an automatic backup before running.

## Intelligence
8. Core features work with every ML/LLM feature disabled and the laptop offline.
9. Anything inferred (date, type, link, classification) is stored as a *proposal* with method and confidence, and applied only after the user confirms. Ambiguity is shown, never silently resolved.

## Privacy and safety
10. No secrets, tokens, real personal data, or screenshots of real data in the repo, logs, or fixtures. Use synthetic data.
11. Logs never contain note text, transcripts, or file contents.
12. Network endpoints require a paired device token. Nothing listens on a public interface without it.
13. Destructive actions need clear user intent and offer undo or a visible trash.

## Process
14. Do not build beyond the current feature file. Park ideas in `docs/BACKLOG.md`.
15. Accepted ADRs are binding. Change them only through a new ADR.
