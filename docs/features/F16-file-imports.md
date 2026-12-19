# F16: File-based imports (ICS, Spotify data, Google Takeout)

**Week(s):** 13+  |  **Depends on:** F11  |  **Status:** not started

## Context to load
- `docs/decisions/ADR-0012-file-imports-before-oauth.md`
- `docs/02-data-model.md` (sources, import_jobs)

## Goal
Bring data in from files the user exports, with full provenance, no OAuth.

## In scope
- ICS calendar import (events, with source recorded)
- Spotify account data export import (playlists, library)
- Google Takeout import for YouTube playlists/likes where present
- Import preview with counts, duplicate detection by source id, snapshot mode
- Source browser: where did this come from, and open the original URL

## Not in this feature
- OAuth connectors (F17)
- Continuous sync

## Behavior and UX
- Import wizard: choose file, preview, confirm, result summary

## Data
- `sources`, `import_jobs`

## Offline and failure behavior
- Offline: all works

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Re-importing the same file creates no duplicates
- [ ] Every imported record shows its source info
- [ ] Unsupported items are reported, not silently skipped

## Tasks
- [ ] Plan in detail with Claude when reached; check the current export formats first

## Tests required
- Fixture-based importer tests with synthetic files

## Manual check by the developer
- Import a real export and spot-check

## Risks and watch-outs
- Export formats change; version importers
