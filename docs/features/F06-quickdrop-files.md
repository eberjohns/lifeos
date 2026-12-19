# F06: QuickDrop files

**Week(s):** 5  |  **Depends on:** F05  |  **Status:** not started

## Context to load
- `docs/03-sync-protocol.md` (blobs)
- `docs/04-security-and-privacy.md` (uploads)
- `docs/02-data-model.md` (attachments)

## Goal
Move files between phone and laptop reliably, including large ones, with progress and retry.

## In scope
- Pick files on phone and laptop; send via blob upload by sha256, resumable by byte range
- Receive: list, progress, open/save/share, verify hash
- Size limit setting, MIME sniffing, filename sanitization
- Transfer states and retry after interruption
- Streaming reads/writes (never load whole files in memory)

## Not in this feature
- Syncing attachments attached to notes (comes with F08)
- Folder sync

## Behavior and UX
- Progress and cancel for each transfer; failed transfers show Retry
- Received files saved in an app folder with a 'Save to...' action

## Data
- `attachments` table with `transfer_state`
- Blobs stored by hash on the hub

## Offline and failure behavior
- Laptop unreachable: queued; phone storage low: clear message

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] A 500 MB file transfers without exceeding about 150 MB RAM growth and survives a Wi-Fi drop and resume
- [ ] Hash verified after download; mismatch marks failed and deletes the partial
- [ ] Duplicate file (same hash) is not stored twice
- [ ] Dangerous file types are never auto-opened

## Tasks
- [ ] Blob endpoints with range support
- [ ] Client chunked upload/download with resume
- [ ] Transfer manager UI and notifications
- [ ] Limits and validation
- [ ] Tests incl. interruption
- [ ] Polish pass

## Tests required
- Resume tests with injected failures
- Hash mismatch test
- Memory test with a large file

## Manual check by the developer
- Send a photo, a PDF, and one large file both ways; switch Wi-Fi off mid-transfer and resume

## Risks and watch-outs
- Android scoped storage and large file picking quirks
- Background transfers may be killed on MIUI; document the limitation, keep transfers foreground-visible
