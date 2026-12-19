---
name: write-adr
description: Use when a technical or product decision is made or must change. Creates a numbered ADR in docs/decisions/ from the template and updates the ADR list.
---

# write-adr

1. Copy `templates/ADR_TEMPLATE.md` to `docs/decisions/ADR-NNNN-short-title.md` using the next free number.
2. Fill: context, decision, alternatives considered, consequences, and what evidence supports it (spike results, docs, measurements).
3. Status is `proposed` until the developer or Claude accepts it. Do not build on a proposed ADR beyond a spike.
4. To change an accepted ADR, create a new one that marks the old as `superseded by ADR-NNNN`. Never edit the history of an accepted ADR except its status line.
5. Add one line to `docs/decisions/README.md`.
6. Add the question or the ADR to `progress/QUESTIONS.md` if review is needed.
