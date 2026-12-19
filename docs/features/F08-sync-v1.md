# F08: Sync v1 (notes, tags, attachments metadata)

**Week(s):** 6-7  |  **Depends on:** F05, F06  |  **Status:** not started

## Context to load
- `docs/03-sync-protocol.md`
- `docs/02-data-model.md`
- `docs/decisions/ADR-0007-sync-v1-conflicts.md`, `ADR-0006`
- Skills: `add-synced-entity`, `write-migration`

## Goal
Phone and laptop converge automatically and safely. Edit on either side, offline or not, and nothing is lost.

## In scope
- Week 6: protocol types, client outbox push, hub apply (idempotent), pull with cursor, notes + tags + record_tags, sync status pill, manual Sync now
- Week 7: tombstones end to end, conflict handling (conflict copy for note bodies, conflict_log), attachment metadata + blob link, hub epoch and resync, conflict review screen, retry/backoff, background trigger when the app opens
- Contract fixtures shared by client and hub
- Sync settings: auto on open and on reachable, manual, last sync, errors

## Not in this feature
- Tasks, events, and other entities (added with their features through `add-synced-entity`)
- mDNS, push notifications, multi-hub

## Behavior and UX
- Quiet status pill: synced / syncing / laptop not reachable / needs attention
- Conflict screen shows both versions side by side with 'keep this' and 'keep both'

## Data
- `change_log`, `server_seq`, `hub_cursor`, `conflict_log`, hub `hub_epoch`

## Offline and failure behavior
- Laptop closed: phone unaffected
- Clock skew between devices must not break ordering

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Create on phone, appears on laptop; edit on laptop, appears on phone
- [ ] Offline edits on both sides to the same note produce a conflict copy, nothing lost
- [ ] Delete on one side propagates as a tombstone; restore propagates
- [ ] Repeating a sync produces no changes and no duplicates
- [ ] Interrupted sync resumes correctly
- [ ] 1,000 notes initial sync completes in under 30 seconds on hotspot
- [ ] Restoring the hub from backup triggers a safe resync prompt, not silent overwrite
- [ ] Firsthand 3-day dogfood without a data discrepancy

## Tasks
- [ ] Contract fixtures and hub apply logic with tests
- [ ] Client outbox/pull logic with a fake hub
- [ ] Integration tests: two devices, offline edits, conflicts, tombstones, retries
- [ ] Sync status UI and conflict screen
- [ ] Settings and diagnostics ('copy safe diagnostics')
- [ ] Polish pass and migration for any new columns

## Tests required
- Property-style tests: random interleavings converge
- Idempotency test for every entity
- Failure-injection tests (drop connection at each step)

## Manual check by the developer
- Edit the same note on both devices offline, then sync; delete and restore things; run for a few days

## Risks and watch-outs
- Never advance a cursor before the batch is applied
- Do not write to synced tables outside repositories
- Test with deliberately wrong device clocks
