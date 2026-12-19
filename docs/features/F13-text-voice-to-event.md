# F13: Text or voice to event (on-phone parser and review)

**Week(s):** 12  |  **Depends on:** F10, F12  |  **Status:** not started

## Context to load
- `docs/decisions/ADR-0011-parser-on-device.md`
- `docs/decisions/ADR-0013-rrule-and-timezones.md`
- `docs/02-data-model.md` (proposals, events)
- `.agents/rules/00-invariants.md` (rule 9)

## Goal
From a typed or spoken sentence, show an instant review screen with a proposed event; the user fixes anything and confirms. Nothing is created without confirmation.

## In scope
- Deterministic English date/time parser in `lifeos_core` (relative dates, weekdays, 'next Friday', times, ranges, durations), resolved against the device's current date and zone
- Proposal model with per-field provenance and confidence flags; ambiguity highlighted
- Review screen: title, resolved date + weekday, start/end, type, description, source text, Confirm / Edit / Discard
- Entry points: voice, capture box ('Make event' chip), share target
- Event created only after confirm; link to the source note/capture

## Not in this feature
- LLM extraction
- Project auto-linking (F14); the review screen may offer a manual project picker only

## Behavior and UX
- Ambiguous input (for example 'Friday' on a Friday, or '7' without AM/PM) shows both options, never guesses silently
- Typical flow from speech to confirmed event takes under 15 seconds

## Data
- `proposals` table; `events.source_capture_ref`

## Offline and failure behavior
- Fully offline and independent of the laptop

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] A parser test corpus of at least 150 phrases passes, including edge cases (month ends, DST, 'next week', 'the 14th')
- [ ] Confirmed event appears in the calendar at the right time; discarding creates nothing
- [ ] Retrying the same proposal never creates duplicate events
- [ ] Proposal provenance visible on the review screen

## Tasks
- [ ] Build the corpus first (write tests, then the parser)
- [ ] Parser implementation with a clear grammar, no network
- [ ] Proposal storage and review UI
- [ ] Wire entry points
- [ ] Event creation and linking
- [ ] Polish pass and end-to-end test

## Tests required
- Table-driven parser tests with fixed 'now' and zone
- Widget test for review screen flows
- End-to-end: text to confirmed event

## Manual check by the developer
- Say or type your real scheduling phrases for a week; log every phrase it got wrong (they become new corpus tests)

## Risks and watch-outs
- Natural language has endless variety: cover the common phrases well and fail visibly otherwise
- Time zone and device clock changes
