# ADR-0002: Flutter and Dart for phone and Windows

Status: accepted

## Context
Need Android and Windows clients from one codebase, with SQLite, background-capable networking, and native glue where needed.

## Decision
Flutter stable for both apps, sharing Dart packages. Small Kotlin glue only for share target, notifications, and widgets.

## Consequences
One language for UI, storage, sync client, and sync host. Native widgets later need Kotlin. Heavy ML stays outside Dart (ADR-0005).

## Alternatives considered
Native Kotlin + separate Windows app (rejected: double the work); React Native or Tauri (rejected: weaker SQLite/Drift story for this team of one).
