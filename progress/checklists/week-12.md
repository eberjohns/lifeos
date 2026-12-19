# Week 12: Text or voice to event

**Branch:** `week-12-voice-to-event`  |  **Tag when done:** `week-12-done`  |  **Features:** F13

## Context to load (only these)
- `docs/features/F13-text-voice-to-event.md`
- `docs/decisions/ADR-0011-parser-on-device.md`
- `docs/decisions/ADR-0013-rrule-and-timezones.md`
- Tasks and acceptance criteria live in the feature file(s). This checklist adds the gates.

## Definition of done for the week
- [ ] Parser corpus of 150+ phrases passes
- [ ] Review screen shows ambiguity instead of guessing
- [ ] Spoken sentence to confirmed event under 15 seconds
- [ ] No duplicates on retry

## Standard gates (every week)
- [ ] `flutter analyze` and all tests pass
- [ ] New or changed schema has a migration and a migration test
- [ ] Works with laptop off, internet off, and AI off where relevant
- [ ] Polish checklist passed for touched screens (`docs/05-ux-and-design-system.md`)
- [ ] Installed on the real device and used for at least one real day
- [ ] `progress/LOG.md`, feature checklist, `progress/ROADMAP.md`, and `docs/` updated
- [ ] Review request written at `progress/reviews/week-12.md`
- [ ] Merged to `main`, tagged `week-12-done`

## What to send Claude
Send the list of phrases it got wrong; they become new tests.
