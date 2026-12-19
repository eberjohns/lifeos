# F02: Search and tags

**Week(s):** 2  |  **Depends on:** F01  |  **Status:** not started

## Context to load
- `docs/02-data-model.md` (tags, record_tags, notes_fts)
- `docs/spikes/S03-drift-fts5.md` results
- Skill: `add-synced-entity`

## Goal
Find anything quickly and organize lightly: full-text search across notes and tags that can be added in two taps.

## In scope
- FTS5 index over title and body, kept in sync by repository writes
- Search screen: instant results as you type, highlighted matches, recent searches
- Tags: create, rename, delete, add/remove on a note, tag filter chips
- Notes list filter by tag, and by pinned/all/trash
- Inline `#tag` typing in the capture box creates tags (confirm via chips, never silent)

## Not in this feature
- Semantic search
- Search over tasks/events (they do not exist yet)
- Saved searches
- Sync of tags (comes with F08)

## Behavior and UX
- Search is reachable from Home and Notes top bars
- Results show a snippet, tag chips, and date; tap opens the note
- Typing `#` offers existing tags; unknown tag shows 'Create #name?'

## Data
- `tags`, `record_tags` synced tables; `notes_fts` local only
- FTS rebuild routine for repair

## Offline and failure behavior
- Works fully offline
- If the FTS table is corrupt, offer 'Rebuild search index'

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Search p95 under 200 ms with 10,000 seeded notes on the phone
- [ ] Deleted notes never appear in search results
- [ ] Renaming a tag updates every note's display without touching note rows' `raw_text`
- [ ] Removing a tag from a note is a soft delete of the `record_tags` row
- [ ] FTS stays correct after edit, delete, restore

## Tasks
- [ ] Schema v2 migration with test (new tables, FTS)
- [ ] FTS5 table, triggers or repository-maintained index, rebuild function
- [ ] Search screen and result tiles
- [ ] Tag CRUD, picker, filter chips
- [ ] `#tag` quick entry
- [ ] Seed tool: 10,000 notes; benchmark script
- [ ] Polish pass

## Tests required
- FTS tests: insert, update, delete, restore, prefix and phrase queries, unicode
- Migration test from v1 with realistic data
- Widget test: search and tag filter

## Manual check by the developer
- Search your real notes from week 1; note what you could not find

## Risks and watch-outs
- Index maintenance bugs show as missing results; test thoroughly
- Tag name uniqueness is case-insensitive
