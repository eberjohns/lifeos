---
name: run-spike
description: Use for Week 0 experiments and any time a technical choice needs measuring before committing. Runs a time-boxed experiment from a spike file, records measurements, and gives a recommendation.
---

# run-spike

1. Read the spike file in `docs/spikes/`. It defines the question, procedure, measurements, and decision rule.
2. Put throwaway code in `spikes/<spike-id>/` (not in `packages/` or `apps/`). It may be rough but must be runnable and documented in a `README.md` there.
3. Measure on the **target phone and laptop**, not only emulators. If you cannot (no device access), write exact steps for the developer to run and capture, and mark the spike "waiting for measurements".
4. Record results in a table in the spike file's "Results" section, with date, device, versions, and raw numbers.
5. Apply the decision rule. State the recommendation and what would change it.
6. If a decision follows, use `write-adr`. Then stop for review.
