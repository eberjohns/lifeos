# S02: Phone to laptop connectivity on hotspot and Wi-Fi

**Context to load:** `../03-sync-protocol.md`, `../04-security-and-privacy.md`, `../decisions/ADR-0009-pairing-qr-pinned-tls.md`. Skill: `run-spike`.
**Time box:** 1 day. **Needs:** phone and Windows laptop.

## Question
Can the phone reliably reach a small HTTPS server in the desktop app, over home Wi-Fi and over the phone's own hotspot, with a pinned self-signed certificate?

## Procedure
1. `spikes/S02/server`: a Dart shelf server over HTTPS with a generated self-signed cert, `GET /api/v1/health`, and `POST /echo`.
2. `spikes/S02/client`: a Flutter app that scans (or accepts typed) address and fingerprint, then calls the server with the pinned fingerprint check. Test that a wrong fingerprint is rejected.
3. Run tests in each setup and record results: (a) both on home Wi-Fi; (b) laptop joined to the phone's hotspot; (c) phone joined to the laptop's mobile hotspot; (d) airplane mode with Wi-Fi only (no internet).
4. Record: Windows Firewall prompt behavior, how the laptop's IP is discovered, whether client isolation blocks access, round-trip time, and uploading a 50 MB file.
5. Test the app being backgrounded and the phone screen off: does a request in flight survive? (Document only; no workaround yet.)
6. Optional: test mDNS name resolution from Android; record yes/no only.

## Results (fill in)
| Setup | Reachable | Cert pin works | Firewall steps | RTT | 50 MB upload | Notes |
|---|---|---|---|---|---|---|
| | | | | | | |

## Decision rule
Pairing QR + pinned TLS is accepted (ADR-0009 stays) if reachable in at least Wi-Fi and one hotspot setup. If the pinned-cert approach fails on Android, write a new ADR with the measured failure and the alternative.

## Output
Working snippet of the pinned-cert client and server cert generation, copied into notes for F05. A short "network setup guide for the developer" in the results.
