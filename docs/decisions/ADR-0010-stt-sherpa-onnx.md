# ADR-0010: Speech-to-text runtime: sherpa-onnx

Status: accepted

## Context
Need offline English STT on a mid-range phone, ideally the same runtime on the laptop, with live text if possible.

## Decision
Use the `sherpa_onnx` Flutter package behind a `SpeechRecognizer` interface in `lifeos_speech`. Spike S01 picks the model (streaming Zipformer vs Whisper tiny/base.en) by measuring on the target phone. Vosk is the fallback.

## Consequences
One runtime for phone and desktop; streaming and Whisper both available. No independent benchmark existed for the target phone, so model choice waits for S01.

## Alternatives considered
whisper.cpp Flutter plugin (Android/iOS only, no live partials); Vosk alone (fallback); Android system recognizer (not guaranteed offline).
