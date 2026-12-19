# LifeOS Build Pack

A ready-to-use project folder for building LifeOS with Antigravity, reviewing with Claude, and tracking everything through GitHub.

## How it works
- **Claude (research, decisions, review):** wrote this pack and reviews your repo each week.
- **Antigravity (building):** reads `AGENTS.md`, then `progress/CURRENT.md`, then only the files that week needs.
- **GitHub:** the shared memory. Antigravity commits code *and* progress notes; Claude reads both.

## First-time setup (about 15 minutes)
1. Create an empty GitHub repo named `lifeos` (private).
2. Copy the contents of this pack into a local folder, then run: `git init`, `git add .`, `git commit -m "Add LifeOS build pack"`, then add the remote and push to `main`.
3. Open the folder in Antigravity.
4. Check that Antigravity sees `AGENTS.md`, the rules in `.agents/rules/`, and the skills in `.agents/skills/`. If the skills do not appear, your version may use the older `.agent/` folder name: rename `.agents` to `.agent`. If the rules UI asks for an activation mode, set `00-invariants` to Always On.
5. Open `prompts/00-bootstrap.md`, paste it into Antigravity, and let it run. Review what it did.
6. Push. Open `prompts/claude-weekly-review.md`, fill in the blanks, and send it to Claude.

## The weekly loop
1. Paste `prompts/01-start-week.md` (set the week number).
2. Build and use the app daily. Log annoyances in `progress/FRICTION.md` (or tell the agent with `prompts/05-friction-fix.md`).
3. Paste `prompts/03-finish-week.md`. It runs checks, updates checklists, tags the week, and writes a review request.
4. Push. Send `prompts/claude-weekly-review.md` to Claude with the repo link. Claude replies with fixes and the next week's adjustments.
5. Apply Claude's notes with `prompts/07-stuck-or-decision.md` or the next start-week prompt.

## Folder map
| Path | Purpose |
|---|---|
| `AGENTS.md` | Tiny entry point for any coding agent |
| `.agents/rules/` | Always-on rules (invariants, standards) |
| `.agents/skills/` | Repeatable procedures: start, finish, review, migrations, ADRs, spikes |
| `docs/INDEX.md` | Routing table: "working on X, read Y" |
| `docs/0*.md` | Architecture, data model, sync, security, UX, testing, glossary |
| `docs/decisions/` | ADRs: decisions already made, with reasons |
| `docs/features/` | One file per feature: scope, acceptance criteria, task checklist |
| `docs/spikes/` | Week 0 experiments with pass/fail criteria |
| `docs/reference/` | The original SRS (background only) |
| `progress/` | ROADMAP, CURRENT, per-week checklists, LOG, FRICTION, QUESTIONS, review requests |
| `prompts/` | Copy-paste prompts for Antigravity and for Claude |
| `templates/` | Templates for features, ADRs, checklists, review requests |

## Why files are small and flat
Antigravity scans rules and skills only one folder level deep, and agents work best when they load one small file instead of the whole spec. Every feature and week file starts with a **Context** list naming exactly what to read.
