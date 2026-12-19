# LifeOS: Agent Entry Point

LifeOS is a local-first personal information hub: a Flutter Android app (phone-first capture) plus a Flutter Windows app that also hosts the sync server. One developer, built in small weekly increments and used daily. The developer uses Claude for research and review, and you (the coding agent) for building.

## Read order (always, in this order)
1. `progress/CURRENT.md`: what to do now, and the exact files to load.
2. Only the files `CURRENT.md` lists. **Do not bulk-read `docs/`.**
3. Need something not listed? Find the one file in `docs/INDEX.md`. The SRS in `docs/reference/` is background only; `docs/` supersedes it.

## Hard invariants (full list: `.agents/rules/00-invariants.md`)
- Saving locally never depends on network, laptop, or AI. Core features work with all three off.
- `raw_text` of a note is written once and never updated.
- Every synced table carries the sync columns. Deletes are soft (`deleted_at`). IDs are UUIDv7.
- Every schema change ships with a tested migration and an automatic pre-migration backup.
- Model/ML output is always a *suggestion* until the user confirms it.
- No secrets, tokens, or personal data in the repo, logs, or test fixtures.

## Working loop
`start-task` skill, then build, then `finish-task` skill, then `request-review` skill, then **stop** and tell the developer what to do next.

## Rules of engagement
- Build only what the current feature file lists. Anything else goes to `docs/BACKLOG.md`.
- Never invent package APIs. Check the official docs or pub.dev for the *current* version and pin it in `docs/DEPENDENCIES.md`.
- Accepted ADRs in `docs/decisions/` are binding. To change one, write a new ADR (skill `write-adr`) and stop for review.
- When unsure: write the question in `progress/QUESTIONS.md`, continue with the safest assumption, and flag it in the review request.
- Keep commits small. Tick checklist boxes only with evidence (test name, command output, or screenshot path) in `progress/LOG.md`.

## Repo layout (code lives here once bootstrapped)
See `docs/01-architecture.md` section "Repository layout". Commands for build/test/run are in `progress/COMMANDS.md` (created in Week 0).
