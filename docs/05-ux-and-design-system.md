# UX and design system

Goal: calm, fast, nice to look at, and obvious. Defined once, reused everywhere. Implemented in `packages/lifeos_ui`. Week 0 spike S04 produces the first tokens.

## Product feel
Quiet and focused, like a good notebook. Generous whitespace, one accent color, clear hierarchy, soft motion. Capture beats everything: the home screen is a capture box plus today.

## Design tokens (spec; concrete values come from S04)
- **Color:** Material 3 color scheme from one seed (accent). Semantic roles: surface, surface-variant, primary, on-primary, error, success, warning. Light and dark both complete. Contrast at least WCAG AA for text.
- **Type:** one UI family, one monospace for code. Scale: display, title, body, label, mono. Support system font scaling up to 130% without clipping.
- **Spacing:** 4 dp base scale: 4, 8, 12, 16, 24, 32, 48. No other values.
- **Shape:** two radii: small (8) and large (16 to 24). Cards use large.
- **Elevation/borders:** prefer tonal surfaces and hairline borders over heavy shadows.
- **Motion:** 150 ms for state changes, 250 ms for page and sheet transitions, standard easing. Respect the system "reduce motion" setting.
- **Icons:** one icon set, outlined style, 24 dp.

## Navigation (phone)
Bottom navigation with four destinations: **Home** (capture + today), **Notes**, **Plan** (tasks, checklists, calendar; appears Week 8+), **More** (QuickDrop, Vault, Sources, Settings). A prominent capture action is reachable from everywhere. Search is a top-bar action on Home and Notes. Destinations appear only when their feature exists; do not ship empty tabs.

## Navigation (desktop)
Left rail with the same destinations, a wider two-pane layout (list and detail), and a global capture hotkey.

## Core components
Capture box, note card, note editor (plain text first, renderer slot), tag chip and tag picker, empty state, snackbar with Undo, bottom sheet for secondary actions, confirmation dialog (rare), status pill (sync, processing), section header, settings tile. Build each once, in `lifeos_ui`, with a small preview or widget test.

## Interaction rules
- Save is automatic where possible (drafts autosave every few seconds and on leaving).
- Swipe or overflow for secondary actions; the primary action is always visible.
- Every destructive action has Undo for at least 5 seconds; trash is visible and restorable.
- Never show a raw error. Say what happened, what is safe, what to do.
- Show sync and processing status quietly (a small pill), never as a blocking modal.

## Empty, loading, error
Each list screen defines all three. Empty states teach the next action in one line with a button.

## Accessibility
Labels on icon buttons, 48 dp targets, logical focus order, no color-only meaning, works with TalkBack basics and keyboard navigation on desktop.

## Polish checklist (run at the end of every week)
- [ ] Light and dark mode both look right on every touched screen
- [ ] Font scale 130% does not clip or overlap
- [ ] Empty, loading, and error states exist and look intentional
- [ ] Spacing, type, color all come from tokens (grep for hard-coded values)
- [ ] Transitions are smooth, no jank on the target phone
- [ ] Back button and gestures behave as expected
- [ ] Keyboard does not cover the focused field
- [ ] Undo exists for destructive actions
- [ ] One-handed use works for the main flow
- [ ] A screenshot of each touched screen (light + dark) is saved in `progress/screenshots/week-NN/`
