# Prompt 07: Stuck, or a decision is needed

Paste into Antigravity:

---
Stop coding. I need a decision on: <topic>.

Write a short decision brief in `progress/QUESTIONS.md`: the question, the options (max 3), what each costs, what you recommend and why, and what the relevant ADRs/invariants say. Do not change code until the answer is recorded. If I answer "ask Claude", also produce `progress/reviews/question-<short-name>.md` containing the brief plus the 3 most relevant file paths and line ranges.
---

After the decision is made (by me or Claude), paste:

---
Decision made: <decision>. Record it with the `write-adr` skill (new ADR, supersede the old one if needed), update affected docs and checklists, then continue.
---
