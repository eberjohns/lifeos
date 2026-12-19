# F07: Android share target

**Week(s):** 5  |  **Depends on:** F01, F05  |  **Status:** not started

## Context to load
- `docs/05-ux-and-design-system.md`
- `docs/02-data-model.md` (notes.capture_method)

## Goal
Share a link, text, or file from any Android app straight into LifeOS in one tap: the lowest-friction capture path.

## In scope
- Android share intent for text, URLs, and files
- Share sheet lands in a tiny confirm card: Save as note (default) or Send to QuickDrop
- Shared URLs saved with the page title when available offline-safe (title fetch is optional, never blocks save)
- `capture_method = shared`, source app recorded when Android provides it

## Not in this feature
- Fetching page previews or full articles
- Other platforms

## Behavior and UX
- The card appears over the source app, auto-saves on tap, and returns the user to where they were
- Multiple shared items handled in order

## Data
- Notes use `capture_method = shared`; optional `structured_data.source`

## Offline and failure behavior
- Offline: save as note locally; QuickDrop queued

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Sharing text from the browser creates a note within 2 taps
- [ ] Works with the app killed and with airplane mode on
- [ ] A shared file goes to QuickDrop queue when the laptop is unreachable

## Tasks
- [ ] Kotlin intent handling behind a Dart interface
- [ ] Confirm card UI
- [ ] QuickDrop routing
- [ ] Polish pass and weekly review

## Tests required
- Dart-side tests with a fake intent source
- Manual test matrix: browser, chat app, gallery, files

## Manual check by the developer
- Share from your browser and a chat app for a few days

## Risks and watch-outs
- Intent filters must not make the app appear for unsupported types
- Keep native code minimal
