# Architecture

Related ADRs: 0001 to 0006, 0010, 0014, 0015.

## Shape
```
 ANDROID PHONE (Flutter)                 WINDOWS LAPTOP (Flutter desktop)
 +---------------------------+           +----------------------------------+
 | UI (Riverpod, go_router)  |           | UI                               |
 | Repositories + Drift DB   |  HTTPS    | Repositories + Drift DB          |
 | Voice capture + STT       |<--------->| Sync host (shelf, in-process)    |
 | Date parser (Dart)        |  LAN/     | QuickDrop store, blobs           |
 | Sync client, outbox       |  hotspot  | Later: Python worker (F14)       |
 +---------------------------+           +----------------------------------+
```
- Both devices run the same shared Dart packages. The laptop's database is the **hub**; the phone syncs only with it (star topology, ADR-0004).
- The sync host runs **inside the desktop app process** (ADR-0005). Python appears only in F14 as a separate worker process that talks to the hub over the same HTTP API.
- Each device is fully usable alone. Sync adds, never gates.

## Repository layout
```
lifeos/
  AGENTS.md  README.md
  .agents/              rules + skills (agent instructions)
  docs/  progress/  prompts/  templates/
  spikes/               throwaway experiments (S01-S04), never imported by apps
  apps/
    mobile/             Android app: UI, platform glue, wiring
    desktop/            Windows app: UI, tray, hotkey, hosts sync server
  packages/
    lifeos_core/        models, Drift schema + migrations, DAOs, repositories,
                        change log, export/import, date parser, recurrence helpers
    lifeos_sync/        protocol types, sync client, sync host (shelf), pairing, QuickDrop
    lifeos_ui/          theme tokens, shared widgets, note renderers
    lifeos_speech/      STT interface + sherpa-onnx implementation (mobile first)
  worker/               Python processing worker (added in F14; empty until then)
  pubspec.yaml          Dart workspace root (ADR-0015)
```
Rules: apps depend on packages; packages never depend on apps; `lifeos_core` depends on no Flutter UI code (pure Dart plus Drift), so it is testable with plain `dart test`.

## Process model (desktop)
One Flutter desktop process: UI isolate + sync host in a background isolate, binding to the LAN interface only after pairing is enabled. A tray icon keeps it alive when the window is closed, with an autostart option. Windows Firewall rule is requested on first run (see `03-sync-protocol.md`).

## Data flow for a typical capture
1. User types text, taps Save.
2. `NoteRepository.create` writes the note and a `change_log` row in one transaction. UI shows it immediately.
3. If a hub is reachable, the sync client pushes pending changes in the background. If not, the change waits.
4. The hub applies the change idempotently, assigns `server_seq`, and the phone later pulls anything new.

## Tech stack (defaults; versions pinned in `DEPENDENCIES.md`)
| Concern | Choice |
|---|---|
| UI | Flutter stable, Material 3 with custom tokens |
| State | Riverpod |
| Navigation | go_router |
| Database | Drift on SQLite (FTS5 for search) |
| Desktop server | shelf, shelf_router |
| HTTP client | `package:http` or dio (pick one, record in ADR if it matters) |
| STT | sherpa-onnx via the `sherpa_onnx` package (ADR-0010) |
| Recurrence | RFC 5545 RRULE; evaluate packages in F09 |
| Android native glue | Kotlin, only for share target, notifications, and widgets |

## Modes the system must handle
Phone only; laptop only; both on LAN; laptop asleep or app closed; network changes mid-sync; app killed mid-write. Every feature file states how it behaves in each relevant mode.

## Performance budgets (to be measured on the target phone)
- Warm start to capture field focused: under 1.0 s. Cold start: under 2.5 s.
- Save to visible in list: under 100 ms.
- List of 5,000 notes scrolls without dropped frames; search results under 200 ms for 10,000 notes.
