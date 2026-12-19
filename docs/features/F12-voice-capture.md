# F12: Voice capture and transcript

**Week(s):** 11  |  **Depends on:** F08, S01 results  |  **Status:** not started

## Context to load
- `docs/decisions/ADR-0010-stt-sherpa-onnx.md`
- `docs/spikes/S01-stt-benchmark.md` (results and chosen model)
- `docs/02-data-model.md` (captures)
- `docs/04-security-and-privacy.md`

## Goal
Tap the mic, speak, get an editable transcript saved as a capture, fully offline.

## In scope
- `lifeos_speech` package with a `SpeechRecognizer` interface and the S01 winner behind it
- Mic button on Home, large record/stop control, live text if the chosen model streams
- Model download/management screen (model files are not in git; show size and storage)
- Audio kept until the transcript is confirmed, then per setting (default: delete)
- Transcript edit before save; saved as a note with `capture_method = voice` and a `captures` row
- Microphone permission handling with graceful fallback to typing

## Not in this feature
- Extracting events/tasks (F13)
- Other languages
- Background recording

## Behavior and UX
- One big button; waveform or timer; stop and see text; edit; Save
- Errors keep the audio and offer retry

## Data
- `captures` table; `notes.capture_method = voice`; audio file path local only

## Offline and failure behavior
- Fully offline; app backgrounded during transcription: finish or resume safely

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Offline English transcription works with airplane mode on
- [ ] Transcription failure never loses the recording
- [ ] Transcript is stored as raw text and stays unchanged; edits go to body
- [ ] Battery and RTF match S01 within 20%
- [ ] Permission denied path is friendly

## Tasks
- [ ] Speech interface and implementation
- [ ] Recording service and audio storage
- [ ] Voice UI and model manager
- [ ] Capture row and note creation
- [ ] Retention setting
- [ ] Tests and polish pass

## Tests required
- Fake recognizer tests for flows
- Audio retention and deletion tests
- Manual accuracy log of 20 real captures

## Manual check by the developer
- Dictate real notes for a week and compare transcript quality to S01 expectations

## Risks and watch-outs
- Model size on disk; first-run download
- Do not send audio anywhere
