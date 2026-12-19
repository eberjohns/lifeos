---
name: finish-task
description: Use when a work session or week is complete. Runs analysis and tests, verifies acceptance criteria with evidence, updates checklists and the log, commits, pushes, and tags the week when done.
---

# finish-task

1. Run the commands in `progress/COMMANDS.md`: format, analyze, all tests. Fix failures. Do not skip or weaken tests to make them pass.
2. Walk the acceptance criteria in the feature file one by one. For each, record evidence in `progress/LOG.md` (test name, command output, or path to a screenshot or recording).
3. Tick the task boxes in the feature file and the week checklist only for items with evidence. Leave unfinished items unticked and say why.
4. Run the polish checklist from `docs/05-ux-and-design-system.md` for every screen touched.
5. Update docs that drifted: `docs/02-data-model.md` if the schema changed, `docs/DEPENDENCIES.md` if packages changed, `progress/COMMANDS.md` if commands changed.
6. Ideas that came up but were out of scope go to `docs/BACKLOG.md`.
7. Commit with a clear message and push the branch.
8. If the whole week is done: run the `request-review` skill, update `progress/ROADMAP.md` and `progress/CURRENT.md` to point to the next week, merge to `main`, and tag `week-NN-done`.
9. Tell the developer: what works now, how to install or run it, what to try first, and what to report back.
