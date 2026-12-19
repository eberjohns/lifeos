# ADR-0005: Dart sync host inside the desktop app; Python later as a worker

Status: accepted

## Context
The SRS proposed a Python FastAPI backend. Until ML exists, a second language doubles schemas, logic, and packaging (PyInstaller sidecar).

## Decision
The sync host (shelf) runs inside the Flutter desktop app and shares Drift schema and sync code with the phone. Python joins in F14 as a separate worker process that uses the hub's HTTP API.

## Consequences
One schema and one set of sync code. Sync only runs while the desktop app is open: needs tray icon and autostart. A headless Dart executable is possible later if needed.

## Alternatives considered
FastAPI from the start (rejected for now: schema drift, packaging cost before any ML need).
