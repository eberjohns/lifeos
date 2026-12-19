# Git and progress tracking

- **Branch per week:** `week-NN-short-name` from `main`. Merge to `main` at week end after the review request is written. Tag the merge `week-NN-done`.
- **Commits:** small, imperative, conventional prefix: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`. One logical change per commit. Never commit generated build output or secrets.
- **Push** at least at the end of every working session so the developer and Claude can see progress.
- **Progress files you must keep current:**
  - `progress/LOG.md`: append-only dev log. One entry per session: date, what changed, evidence, next step.
  - `progress/checklists/week-NN.md` and the feature file's task list: tick boxes only with evidence recorded in the log.
  - `progress/QUESTIONS.md`: open questions for the developer or Claude.
  - `progress/FRICTION.md`: usability problems the developer reports.
  - `progress/CURRENT.md`: always points to the active week and the files to load.
- **Review requests:** at the end of each week, create `progress/reviews/week-NN.md` from `templates/REVIEW_REQUEST_TEMPLATE.md`.
- **Never rewrite history** on pushed branches. Never force-push `main`.
