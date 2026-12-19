# F04: Windows desktop app and global hotkey

**Week(s):** 3  |  **Depends on:** F01, F02, F03  |  **Status:** not started

## Context to load
- `docs/01-architecture.md`
- `docs/05-ux-and-design-system.md` (desktop layout)
- `docs/decisions/ADR-0015-monorepo-dart-workspace.md`

## Goal
The same core on the laptop with a roomy layout, so the laptop is a real second surface even before sync.

## In scope
- apps/desktop Flutter Windows app using the same packages
- Left navigation rail, list + detail layout, keyboard shortcuts
- Global hotkey opens a small quick-capture window that saves instantly
- System tray icon, close-to-tray option, start with Windows option
- Data stored in the user data folder (not the install folder)
- Export/backup and search work on desktop

## Not in this feature
- Sync or QuickDrop (F05+)
- Installer polish (a simple installer/zip is enough until Week 10)

## Behavior and UX
- Hotkey default Ctrl+Alt+Space, configurable; the window appears over other apps, focuses the box, Esc closes
- Window size and position remembered
- Dark/light follow system

## Data
- Same schema and repositories as the phone; separate database file per device

## Offline and failure behavior
- Fully offline
- Hotkey conflict: show a message and let the user rebind

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Hotkey capture saves a note that appears in the main window
- [ ] App restarts into the last view
- [ ] Works with the laptop offline
- [ ] Data survives app update and uninstall (data folder is untouched)
- [ ] Keyboard-only flow: new note, search, open, delete with Undo

## Tasks
- [ ] Create apps/desktop and shared wiring
- [ ] Responsive two-pane layout with `lifeos_ui` tokens
- [ ] Tray, autostart option, single-instance behavior
- [ ] Global hotkey and quick-capture window
- [ ] Settings: hotkey, startup, data folder shown
- [ ] Windows smoke test on the laptop
- [ ] Polish pass

## Tests required
- Widget tests for the two-pane layout
- Smoke test script or checklist for hotkey/tray behavior

## Manual check by the developer
- Capture from the hotkey during real laptop work for a few days

## Risks and watch-outs
- Global hotkeys and tray need native plugins: check maintenance, record choices in `DEPENDENCIES.md`
- Single-instance handling to avoid two apps writing the same database
