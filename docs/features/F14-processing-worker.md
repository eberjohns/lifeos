# F14: Laptop processing worker (queue, rules, optional ML/LLM)

**Week(s):** 13+  |  **Depends on:** F13, F08  |  **Status:** not started

## Context to load
- `docs/01-architecture.md`
- `docs/03-sync-protocol.md`
- `docs/decisions/ADR-0005-dart-sync-host-python-worker-later.md`
- `docs/02-data-model.md` (processing_jobs, proposals)
- `.agents/rules/00-invariants.md`

## Goal
A separate Python worker on the laptop enriches captures (classification, project/link suggestions, summaries) and returns proposals for review. Entirely optional.

## In scope
- `worker/` Python project run by the desktop app as a child process; talks to the hub HTTP API with its own token
- Job queue with status model (`pending`, `processing`, `needs_review`, `confirmed`, `failed`, `dismissed`), idempotent retries
- Task-specific classifiers and rules first; optional local LLM (Ollama or llama.cpp) behind a toggle, sized for 4 GB VRAM with CPU fallback
- Review inbox UI on both devices
- Model/version recorded on every proposal

## Not in this feature
- Cloud AI APIs
- Auto-accepting any proposal

## Behavior and UX
- Processing status always visible; AI off switch in Settings; everything keeps working when the worker is not running

## Data
- `processing_jobs`, `proposals`

## Offline and failure behavior
- Laptop off: captures wait; phone proposals from F13 still work

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Disabling the worker changes nothing about core features
- [ ] A failed job keeps the capture and can be retried
- [ ] No duplicate records from retries
- [ ] Memory/VRAM stay within limits on the RTX 3050 4 GB

## Tasks
- [ ] Plan in detail at the start of the phase with Claude: choose models after measuring
- [ ] Worker packaging decision (ADR) once it exists
- [ ] Queue, status UI, review inbox

## Tests required
- Worker unit tests with fake models
- Idempotency tests

## Manual check by the developer
- Decide scope with Claude before starting

## Risks and watch-outs
- Packaging Python for Windows; model storage size
