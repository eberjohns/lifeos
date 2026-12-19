# F15: Personal Vault

**Week(s):** 13+  |  **Depends on:** F11  |  **Status:** not started

## Context to load
- `docs/02-data-model.md` (vault_entries, sources)
- Skill: `add-synced-entity`

## Goal
Long-lived personal records (education, skills, achievements, projects, experience, research, goals, reflections) with dates, evidence links, and verification status.

## In scope
- Vault entry CRUD with categories, date ranges, tags
- Evidence: link notes, files, URLs through relations/sources
- Verification status enum with clear labels
- Timeline view
- Context pack export (selected entries to JSON and Markdown)

## Not in this feature
- Resume templates
- LLM summaries

## Behavior and UX
- Calm timeline; each entry shows its source and verification chip

## Data
- `vault_entries`, uses `relations` and `sources`

## Offline and failure behavior
- Offline: all works

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Entries sync and export
- [ ] A context pack contains selected entries with their sources and relations
- [ ] Verification status is never changed automatically

## Tasks
- [ ] Plan in detail with Claude when reached

## Tests required
- Standard repository, sync, export tests

## Manual check by the developer
- Enter your real history and see if the pack is usable

## Risks and watch-outs
- Keep it a note-like record, not a new subsystem
