# F09: Tasks and checklists

**Week(s):** 8  |  **Depends on:** F08  |  **Status:** not started

## Context to load
- `docs/02-data-model.md` (tasks, checklists, occurrences)
- `docs/decisions/ADR-0013-rrule-and-timezones.md`
- Skill: `add-synced-entity`

## Goal
Actionable tasks and recurring checklists, with per-occurrence history, synced across devices.

## In scope
- Tasks: title, status, priority, due date, notes; Today and Upcoming views
- Checklists with items; recurring via RRULE; each occurrence has its own completion state
- Plan tab appears (Tasks, Checklists)
- Convert a note into a task (pre-filled, user confirms)
- Sync wiring for all new tables

## Not in this feature
- Reminders and notifications (F10)
- Parsing dates from text (F13)
- Task-note links UI beyond a simple picker (F11)

## Behavior and UX
- Quick add: type a task and optional due chip
- Checklist screen: today's occurrence on top, history below
- Completing items is one tap; unchecking possible

## Data
- `tasks`, `checklists`, `checklist_items`, `checklist_occurrences`, `occurrence_items`

## Offline and failure behavior
- Offline: all works; occurrences are generated lazily on view

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Recurring checklist generates the right occurrences across DST changes and month ends (tested)
- [ ] Completing today's occurrence never alters earlier occurrences
- [ ] Tasks and checklists sync both ways and survive conflicts
- [ ] Today view lists due and overdue tasks

## Tasks
- [ ] Pick and verify an RRULE library (record in DEPENDENCIES.md)
- [ ] Schema migration + tests
- [ ] Repositories and sync registry entries
- [ ] UI for tasks and checklists
- [ ] Occurrence generation and history
- [ ] Export/import mapping
- [ ] Polish pass

## Tests required
- Recurrence table tests (daily, weekly, monthly, last weekday, DST)
- Repository and sync tests via `add-synced-entity`
- Widget tests for completing items

## Manual check by the developer
- Use a real daily checklist for a week

## Risks and watch-outs
- Time zone travel: occurrences are local dates
- Do not generate unbounded future occurrences
