# F01: Quick capture and notes (phone)

**Week(s):** 1  |  **Depends on:** Week 0 spikes S03, S04  |  **Status:** not started

## Context to load
- `docs/02-data-model.md` (notes, standard sync columns, change_log)
- `docs/05-ux-and-design-system.md`
- `docs/decisions/ADR-0006-ids-and-soft-delete.md`, `ADR-0008-raw-text-immutable.md`
- Skills: `add-synced-entity`, `write-migration`

## Goal
The developer can open the phone app, type a thought, save it in seconds, see it in a list, edit it later, and recover deleted notes. The first real daily-use build.

## In scope
- Home screen with a focused capture box and recent notes
- Save a note (title optional) with `raw_text` and `body`
- Notes list (newest first, pinned first), note detail, edit body/title, pin
- Soft delete to Trash, restore, empty trash (confirmation)
- Autosave drafts while typing; recover a draft after the app is killed
- Drift schema v1 with sync columns, `change_log`, `app_meta`, `device_id` generation
- Repository layer enforcing raw_text immutability and writing the change log
- Theme from S04, light and dark, empty/loading/error states
- Seed tool for synthetic notes

## Not in this feature
- Search, tags, attachments (F02, F06)
- Networking or sync of any kind
- Note types beyond `generic` (renderers come later)
- Voice input

## Behavior and UX
- Opening the app focuses the capture box; the keyboard is up within the budget in `docs/01-architecture.md`
- Save is one tap (and one gesture for 'save and close'); the new note appears instantly
- Plain text editor; no formatting toolbar in v1
- Delete shows Undo; Trash screen lists deleted notes with restore
- Empty state teaches: 'Type anything. It saves instantly.'

## Data
- `notes` and `change_log` per the data model; `raw_text` immutable
- `device_id` created on first launch and stored in `app_meta`
- Schema version 1 recorded; migration harness from S03 wired

## Offline and failure behavior
- Phone only; everything works with airplane mode on
- App killed mid-typing: draft restored
- Database open failure: show recovery screen, never a blank crash

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] A note typed offline survives app kill, phone reboot, and update to a newer build
- [ ] `raw_text` equals the first saved text after many edits
- [ ] Delete then Undo restores; trash restore works after restart
- [ ] Cold and warm start times measured on the POCO M2 Pro and logged
- [ ] Lists stay smooth with 5,000 seeded notes
- [ ] Light/dark, 130% font scale checked
- [ ] Every create/edit/delete writes exactly one change_log row

## Tasks
- [ ] Create apps/mobile and wire packages (core, ui) if not done in Week 0
- [ ] Drift schema v1, repositories, ID generator, device id
- [ ] Capture box and save flow
- [ ] Notes list and detail/edit
- [ ] Trash and Undo
- [ ] Draft autosave and recovery
- [ ] Seed tool and 5,000-note check
- [ ] Polish pass using the checklist
- [ ] Install release build on the phone

## Tests required
- Repository tests: create, edit, delete, restore, raw_text immutability, change_log rows
- Widget test: capture and save flow; delete with Undo
- Migration harness smoke test (v1 opens clean)

## Manual check by the developer
- Use it for real notes all week; log every annoyance in `progress/FRICTION.md`
- Try capture while walking, one-handed, in the dark

## Risks and watch-outs
- Do not let UI call the database directly
- Avoid heavy work on startup; lazy-load everything not needed for capture
- Keep the editor simple; resist adding formatting
