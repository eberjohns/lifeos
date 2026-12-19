# Decisions (ADRs)

Accepted ADRs are binding. To change one, write a new ADR that supersedes it (skill `write-adr`).

| ADR | Title | Status |
|---|---|---|
| [0001](ADR-0001-local-first-phone-first.md) | Local-first, phone-first capture | accepted |
| [0002](ADR-0002-flutter-dart.md) | Flutter and Dart for phone and Windows | accepted |
| [0003](ADR-0003-drift-sqlite-fts5.md) | Drift on SQLite, FTS5 for search | accepted |
| [0004](ADR-0004-hub-star-topology.md) | Laptop is the hub; star topology | accepted |
| [0005](ADR-0005-dart-sync-host-python-worker-later.md) | Dart sync host inside the desktop app; Python later as a worker | accepted |
| [0006](ADR-0006-ids-and-soft-delete.md) | UUIDv7 IDs, sync columns, soft deletes, from day one | accepted |
| [0007](ADR-0007-sync-v1-conflicts.md) | Sync v1: row-level conflicts with base_server_seq, conflict_log, and conflict copies for note bodies | accepted |
| [0008](ADR-0008-raw-text-immutable.md) | Raw text is immutable; the note is the capture in v1 | accepted |
| [0009](ADR-0009-pairing-qr-pinned-tls.md) | Pairing by QR code, device tokens, pinned self-signed TLS | accepted |
| [0010](ADR-0010-stt-sherpa-onnx.md) | Speech-to-text runtime: sherpa-onnx | accepted |
| [0011](ADR-0011-parser-on-device.md) | Deterministic date/time parser runs on the phone | accepted |
| [0012](ADR-0012-file-imports-before-oauth.md) | File-based imports before OAuth connectors | accepted |
| [0013](ADR-0013-rrule-and-timezones.md) | RRULE for recurrence; events store IANA timezone | accepted |
| [0014](ADR-0014-flutter-stack-defaults.md) | Flutter stack defaults: Riverpod, go_router, shelf | accepted |
| [0015](ADR-0015-monorepo-dart-workspace.md) | Monorepo with a Dart workspace | accepted |
| [0016](ADR-0016-incremental-weekly-delivery.md) | Incremental weekly delivery with dogfooding and safe migrations | accepted |
