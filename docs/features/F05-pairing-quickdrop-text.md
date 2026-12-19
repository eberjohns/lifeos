# F05: Pairing and QuickDrop (text and code)

**Week(s):** 4  |  **Depends on:** F04, S02 results  |  **Status:** not started

## Context to load
- `docs/03-sync-protocol.md`
- `docs/04-security-and-privacy.md`
- `docs/spikes/S02-lan-connectivity.md` (results)
- `docs/decisions/ADR-0009-pairing-qr-pinned-tls.md`

## Goal
Pair the phone with the laptop once, then send text and code snippets between them in seconds. This builds the transport that sync reuses.

## In scope
- Hub: HTTPS shelf server in the desktop app with generated self-signed cert, on/off toggle, firewall guidance
- Pairing flow: QR on desktop, scan on phone, one-time code, device token, fingerprint pinning, manual address fallback
- Device list with revoke on desktop; connection status pill on phone
- QuickDrop text/code: send from either side, inbox on both, copy, delete, optional expiry, code shown in monospace
- `/health`, `/pair`, `/drop` endpoints per the protocol doc, with rate limits

## Not in this feature
- Files (F06)
- Data sync of notes (F08)
- mDNS discovery

## Behavior and UX
- QuickDrop is a top-level destination: big paste/send box, list of items with sender device and time
- Phone sending is available from the share sheet in F07
- Revoked devices see a clear 're-pair' message

## Data
- `devices` table; `quickdrop_items` hub-owned
- Device token stored hashed on hub; in secure storage on phone

## Offline and failure behavior
- Laptop off or app closed: phone shows 'Laptop not reachable'; items stay queued locally and send later
- Network change mid-send: retry with backoff, no duplicates (idempotency key)

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Pairing completes in under 30 seconds on hotspot with internet off
- [ ] A wrong fingerprint or expired code is rejected with a clear message
- [ ] A revoked device gets 401 and cannot read or send
- [ ] Text sent from the phone appears on the laptop within 2 seconds and vice versa (on next refresh or poll)
- [ ] Server is off by default until enabled; status clearly visible
- [ ] No note text or QuickDrop content in logs

## Tasks
- [ ] Cert generation, secure storage of keys
- [ ] Server with auth, rate limits, size limits
- [ ] Pairing UI both sides (QR generate/scan)
- [ ] Pinned HTTP client
- [ ] QuickDrop UI both sides and expiry cleanup
- [ ] Revoke and re-pair flow
- [ ] Contract fixtures for envelopes used so far
- [ ] Network setup guide for the developer in docs/
- [ ] Polish pass

## Tests required
- Server tests: auth, pairing code expiry/lockout, rate limit, size limit
- Client tests with a fake hub
- Integration test: two in-process devices pair and drop text

## Manual check by the developer
- Pair for real; send a code snippet both ways; revoke and re-pair; try on hotspot with mobile data off

## Risks and watch-outs
- Android blocks cleartext; cert pinning must be scoped, not global
- Windows Firewall prompt must be explained before it appears
- Do not store tokens in SQLite
