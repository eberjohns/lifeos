# ADR-0009: Pairing by QR code, device tokens, pinned self-signed TLS

Status: accepted

## Context
Local network can contain untrusted devices. Android blocks cleartext HTTP by default. mDNS is unreliable on hotspots.

## Decision
Desktop shows a QR with address, port, certificate fingerprint, and a one-time pair code. Phone pins the fingerprint and receives a device token. Manual address entry is the fallback.

## Consequences
Works on hotspot with no internet. Needs certificate generation and a custom pinned client. Tokens are revocable per device.

## Alternatives considered
Plain HTTP on LAN (rejected: insecure, blocked by Android defaults); mDNS-only discovery (deferred).
