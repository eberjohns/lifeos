---
name: start-task
description: Use at the start of every work session or week. Loads only the context named in progress/CURRENT.md, checks the repo is clean, creates the week branch, and writes a short plan before any code is written.
---

# start-task

1. Read `progress/CURRENT.md`. It names the active week, feature file(s), and the exact context files. Load only those, plus the last 30 lines of `progress/LOG.md`.
2. Run `git status`. If there are uncommitted changes you did not make, stop and ask the developer.
3. Ensure you are on the branch named in `CURRENT.md`. If it does not exist, create it from `main`.
4. Read the active feature file fully: scope, acceptance criteria, tasks, and "Not in this feature".
5. Check `progress/QUESTIONS.md` and `progress/FRICTION.md` for items tagged with this week; fold them into the plan.
6. Append a "Session start" entry to `progress/LOG.md` with a plan of at most 8 bullets, ordered, each mapped to a task checkbox.
7. Begin with the first task. Do not read other docs unless a task needs them; find them via `docs/INDEX.md`.

If anything in the feature file contradicts an ADR or an invariant, stop and write the conflict to `progress/QUESTIONS.md`.
