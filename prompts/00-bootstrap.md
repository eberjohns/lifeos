# Prompt 00: Bootstrap (run once, Week 0)

Paste into Antigravity:

---
You are building LifeOS with me. Start by reading, in order: `AGENTS.md`, everything in `.agents/rules/`, `docs/INDEX.md`, `progress/CURRENT.md`, and `progress/checklists/week-00.md`. Do not read other docs yet.

Task: bootstrap the repository for Week 0. Do NOT build any product features.

1. Run `flutter doctor` and report problems before changing anything.
2. Create the monorepo skeleton exactly as in `docs/01-architecture.md` section "Repository layout": Dart workspace root, `apps/mobile`, `apps/desktop`, `packages/lifeos_core`, `packages/lifeos_sync`, `packages/lifeos_ui`, `packages/lifeos_speech`, `spikes/`. Empty but building and analyzable.
3. Use current stable Flutter and Dart. Pin exact versions of every dependency and record them in `docs/DEPENDENCIES.md` with a one-line reason each. Verify package APIs from official docs; do not guess.
4. Fill in `progress/COMMANDS.md` with the real commands (install, format, analyze, test, run mobile, run desktop, codegen).
5. Add a minimal CI-free local check script if useful, plus a `.gitignore` that excludes build output, model files, audio, and any `private/` folder.
6. Commit in small steps on branch `week-00-spikes`, push, and append a session entry to `progress/LOG.md`.
7. Stop and tell me: what exists, how to run it, and what I should do next (the spikes in `docs/spikes/`).

If anything is unclear or conflicts with an ADR, write it in `progress/QUESTIONS.md` and continue with the safest assumption.
---
