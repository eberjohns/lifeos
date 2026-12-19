# Security and privacy

Related ADRs: 0001, 0009. Scope: one user, two devices, trusted home or hotspot network that may still contain other devices.

## Principles
- Data stays on the user's devices. No cloud service and no external AI API receives personal data unless the user explicitly enables a specific workflow.
- Defense in depth for the LAN: pairing, per-device token, pinned TLS, rate limits.

## Network
- Server uses HTTPS with a self-signed cert (generated once, private key in the OS secure store or a protected file in the app data folder). Client pins the SHA-256 fingerprint from the pairing QR. Do not disable certificate checks globally; use a scoped custom `SecurityContext` or a callback that compares the pinned fingerprint.
- Bind and accept connections only when pairing/sync is enabled in the desktop app. Show a clear "Sync server: on/off" state.
- Pair codes: single use, expire in 2 minutes, limited to 5 failed attempts then lockout for 60 s.
- Device tokens: 256-bit random, stored hashed on the hub, stored in Android Keystore-backed secure storage on the phone. Revocation in Settings, effective immediately.
- Upload limits: configurable max file size (default 500 MB), MIME sniffing, filename sanitization (strip paths), store blobs by hash, never execute or auto-open received files.
- Request size limits and rate limits per device on all endpoints.

## At rest
- v1: rely on OS protections (Android app sandbox, Windows user profile). Backups can be password-encrypted (F03). Full database encryption is a backlog item decided after real use; keep the DB layer swappable.
- Tokens, OAuth credentials, and keys never go in SQLite plaintext, logs, exports, or git. Use the platform secure store.

## Logging
- Log events and IDs, never content (no note text, transcripts, file names if sensitive). Provide a "copy diagnostics" action that is safe to paste to Claude.
- Debug logging is off in release builds.

## Exports and backups
Exports contain everything personal. Name files clearly, warn on share, offer password encryption, and exclude secrets (tokens) always.

## Integrations (later)
Minimum scopes, user-initiated connect, visible permissions, a disconnect that stops access immediately, and an explicit choice for imported data. Prefer file import over OAuth (ADR-0012).

## Threats to keep in mind
Another device on the same Wi-Fi probing the port; stolen phone (app lock, F-backlog); malicious file received via QuickDrop; accidental sharing of an export; logs leaking content; a stale paired device staying trusted.
