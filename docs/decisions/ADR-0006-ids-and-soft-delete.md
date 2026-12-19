# ADR-0006: UUIDv7 IDs, sync columns, soft deletes, from day one

Status: accepted

## Context
Retrofitting IDs and tombstones means migrating real data later.

## Decision
Every synced table uses UUIDv7 text IDs, the standard sync columns, and soft delete (see `docs/02-data-model.md`). All writes go through repositories that also write the change log.

## Consequences
Slight overhead from Week 1, large savings at sync time. Disk use grows until retention cleanup exists.

## Alternatives considered
Auto-increment IDs (rejected: collide across devices); sync columns added later (rejected: migration risk).
