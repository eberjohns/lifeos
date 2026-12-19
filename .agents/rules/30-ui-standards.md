# UI standards

Full detail: `docs/05-ux-and-design-system.md`. Short version for every screen:

- Use only theme tokens (colors, type, spacing, radii) from `packages/lifeos_ui`. No hard-coded colors, font sizes, or magic spacing numbers.
- Primary actions sit within thumb reach on phone (bottom area). Capture is always one tap away.
- Every list has an empty state, a loading state, and an error state.
- Dark and light themes both work. Check both before calling a screen done.
- Touch targets at least 48 dp. Text scales with the system font size without clipping.
- Destructive action: confirm or offer Undo (snackbar). Prefer Undo.
- Animations are short (under 300 ms), purposeful, and never block input.
- Speed budget is part of the UI: cold start to capture field ready, and save to confirmation, must feel immediate. Measure on the target phone and record in `progress/LOG.md`.
- Before finishing a screen run the polish checklist in `docs/05-ux-and-design-system.md`.
