# F11: Projects, relations, and links

**Week(s):** 10  |  **Depends on:** F08, F09, F10  |  **Status:** not started

## Context to load
- `docs/02-data-model.md` (projects, relations)
- Skill: `add-synced-entity`

## Goal
Connect things: projects group notes, tasks, and events; any record can link to any other, and links are visible both ways. Week 10 is also a polish and debt week.

## In scope
- Projects with status and description
- Relations: link picker, backlinks panel on every record, relation types per data model
- Project page: its notes, tasks, events
- Wiki-style `[[` link suggestions in the editor (plain text insertion, link row created)
- Polish and tech-debt pass across the whole app; fix top friction items

## Not in this feature
- Graph visualization
- Automatic link suggestions (F13/F14)

## Behavior and UX
- From any record: 'Link to...' sheet with search; backlinks listed under the record
- Project page doubles as a dashboard

## Data
- `projects`, `relations`

## Offline and failure behavior
- Offline: all works

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] A link made on one device shows on the other after sync, from both ends
- [ ] Deleting a record keeps relation tombstones consistent; backlinks never show deleted records
- [ ] Project page loads in under 300 ms with 1,000 related records

## Tasks
- [ ] Schema + migration + sync wiring
- [ ] Link picker and backlinks UI
- [ ] Project screens
- [ ] Editor link helper
- [ ] Friction review: top 10 items from FRICTION.md
- [ ] Performance and polish checklist across screens

## Tests required
- Relation integrity and sync tests
- Widget tests for linking

## Manual check by the developer
- Link your real project notes, tasks, and events; ask yourself if finding things is easier

## Risks and watch-outs
- Keep relations generic; resist per-type join tables
