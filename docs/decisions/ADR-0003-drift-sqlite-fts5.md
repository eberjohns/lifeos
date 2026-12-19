# ADR-0003: Drift on SQLite, FTS5 for search

Status: accepted

## Context
Need typed local storage, migrations, reactive queries, and fast full-text search without any service.

## Decision
Drift over SQLite on both devices. Full-text search via FTS5. Week 0 spike S03 confirms FTS5 availability on the target phone and Windows.

## Consequences
Good migration tooling and testability. FTS tables are local-only and rebuilt on import and sync apply. If FTS5 is unavailable on a platform, ADR-0003 must be revisited before Week 2.

## Alternatives considered
Isar/Hive (rejected: weaker relational and migration story); raw sqflite (rejected: no typed queries).
