# S04: Design tokens and the first look

**Context to load:** `../05-ux-and-design-system.md`, `../../.agents/rules/30-ui-standards.md`. Skill: `run-spike`.
**Time box:** 1 day. **Output type:** a small themed Flutter gallery, not a feature.

## Question
What accent color, typography, and component look make LifeOS feel calm and good on the phone, in light and dark?

## Procedure
1. In `packages/lifeos_ui` create the theme with tokens from the UX doc: color scheme from one seed, type scale, spacing constants, radii, motion durations.
2. Create a gallery screen showing: capture box, note card, tag chips, empty state, snackbar with Undo, bottom sheet, status pill, list tile, buttons, and a dark/light toggle.
3. Produce two or three candidate seeds/fonts (the developer picks one). Capture screenshots into `progress/screenshots/week-00/`.
4. Check contrast (AA), 130% font scale, and one-handed reach on the real phone.
5. Name candidates (the product name is still open) and show them in the app bar for the developer to react to.

## Decision rule
The developer chooses the look; the agent only presents options and records the choice.

## Output
Final seed color, font family, and the product name decision recorded in `docs/05-ux-and-design-system.md` and the ROADMAP.
