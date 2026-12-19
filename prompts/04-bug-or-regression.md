# Prompt 04: Fix a bug or regression

Paste into Antigravity, filling the blanks:

---
Bug: <what happened, what I expected, steps to reproduce, device>.

First reproduce it with a failing test (or write exact manual steps if it cannot be tested). Read only the files related to the failing area (find them via `docs/INDEX.md` and the feature file). Fix the root cause, not the symptom. Check that no invariant in `.agents/rules/00-invariants.md` is affected, especially data safety. Add the test, run all checks, commit with a `fix:` message, and log it in `progress/LOG.md`. If the cause was a design flaw, propose an ADR instead of patching around it.
---
