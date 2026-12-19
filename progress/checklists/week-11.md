# Week 11: Voice capture

**Branch:** `week-11-voice`  |  **Tag when done:** `week-11-done`  |  **Features:** F12

## Context to load (only these)
- `docs/features/F12-voice-capture.md`
- `docs/spikes/S01-stt-benchmark.md`
- `docs/decisions/ADR-0010-stt-sherpa-onnx.md`
- Tasks and acceptance criteria live in the feature file(s). This checklist adds the gates.

## Definition of done for the week
- [ ] Offline transcription works in airplane mode
- [ ] Failures never lose the recording
- [ ] Audio retention behavior matches the setting
- [ ] Real-world accuracy log of 20 captures

## Standard gates (every week)
- [ ] `flutter analyze` and all tests pass
- [ ] New or changed schema has a migration and a migration test
- [ ] Works with laptop off, internet off, and AI off where relevant
- [ ] Polish checklist passed for touched screens (`docs/05-ux-and-design-system.md`)
- [ ] Installed on the real device and used for at least one real day
- [ ] `progress/LOG.md`, feature checklist, `progress/ROADMAP.md`, and `docs/` updated
- [ ] Review request written at `progress/reviews/week-11.md`
- [ ] Merged to `main`, tagged `week-11-done`

## What to send Claude
Send the accuracy log and battery observations.
