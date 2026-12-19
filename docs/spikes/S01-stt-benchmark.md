# S01: Speech-to-text benchmark on the target phone

**Context to load:** `../decisions/ADR-0010-stt-sherpa-onnx.md`, Skill: `run-spike`.
**Time box:** 1 day. **Needs:** the real POCO M2 Pro, the developer's voice.

## Question
Which sherpa-onnx English model gives the best mix of accuracy (especially names, dates, times), speed, memory, and battery on this phone? Is live (streaming) text worth it?

## Candidates (check the sherpa-onnx model list for current names; download only these)
A. Streaming Zipformer English (small/int8 variant)
B. Whisper tiny.en (int8) via sherpa-onnx
C. Whisper base.en (int8) via sherpa-onnx
D. Vosk small English (fallback, only if A to C all fail the rule below)

## Test set
The developer records 30 clips (5 to 20 s each) in normal conditions, plus 5 in noise. Include:
- 10 event phrases: "Schedule the project review next Friday at 7 PM", "Dentist on the 14th at half past three", "Remind me tomorrow morning to call Anita"
- 8 notes with technical words, code terms, and names
- 6 tasks with deadlines
- 6 free-form thoughts (30+ words)
Store audio and reference transcripts **outside git** (private); commit only the scripts and aggregate results.

## Procedure
1. Create `spikes/S01/` with a minimal Flutter app: pick a model, record or load a clip, show transcript, time, and memory.
2. For each model and clip record: transcript, real-time factor (processing time / audio time), peak RAM, model size on disk.
3. Compute word error rate overall, and separately for date/time tokens and proper names (count as exact match or not).
4. Battery: transcribe 5 minutes of audio continuously per model; record battery drop and temperature feel.
5. Streaming only: note time to first partial text.

## Results (fill in)
| Model | WER | Date/time exact | Names exact | RTF | Peak RAM | Size | Battery (5 min) | Notes |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

## Decision rule
Choose the model with date/time exactness at least 90% and RTF under 1.0 on the phone; among those, prefer lowest WER. If streaming is within 5 points of the best non-streaming WER, prefer streaming for live feel. If none reach 90% date/time exactness, keep the best, plan for the review screen to catch errors, and flag a decision for Claude.

## Output
Recommendation, an update to ADR-0010 (new ADR if the runtime changes), and the chosen model name + download size in `docs/DEPENDENCIES.md`.
