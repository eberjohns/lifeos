# ADR-0007: Sync v1: row-level conflicts with base_server_seq, conflict_log, and conflict copies for note bodies

Status: accepted

## Context
Conflicts will be rare (one user, two devices) but must never lose data. Field-level merging needs per-field metadata that is not worth building first.

## Decision
Clients send `base_server_seq` with each change. The hub fast-forwards when it matches; otherwise newer `client_updated_at` wins, the loser goes to `conflict_log`, and `notes.body` conflicts keep both as a conflict copy. Order is by hub `server_seq`, never device clocks.

## Consequences
Simple and safe. Field-level merge can be added later if friction appears. This refines the earlier lean of field-level last-write-wins.

## Alternatives considered
Field-level LWW (deferred); CRDT text (rejected: overkill); pure last-write-wins (rejected: silent loss).
