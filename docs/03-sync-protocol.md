# Sync protocol (hub and phone)

Related ADRs: 0004, 0005, 0007, 0009. Implemented in `packages/lifeos_sync`. Built in F05 (transport and pairing), F08 (sync).

## Roles
The laptop is the **hub** and runs the HTTP(S) server inside the desktop app. The phone is a **client**. Laptop-originated changes reach the phone on its next pull; the hub does not push.

## Transport and discovery
- HTTPS with a self-signed certificate generated on first run. The phone pins the certificate fingerprint learned during pairing.
- Discovery v1: pairing QR contains the laptop address(es), port, and fingerprint. A manual "enter address" fallback is required. mDNS discovery is a later improvement.
- The phone remembers the last working address and retries it; on failure it shows "Laptop not reachable" without blocking anything.

## Pairing (F05)
1. Desktop shows a QR with: `v` (protocol version), `hub_id`, `addrs[]`, `port`, `cert_sha256`, `pair_code` (6 to 8 chars, one use, expires in 2 minutes).
2. Phone scans, connects, verifies the fingerprint, and calls `POST /api/v1/pair` with `pair_code`, its `device_id`, and its name.
3. Hub issues a random 256-bit device token (stored hashed) and returns it once. The phone stores it in secure storage.
4. Every later request sends `Authorization: Bearer <token>`. The hub can revoke a device; revoked tokens get 401.

## Endpoints (all under `/api/v1`)
| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Version, hub id, time. No auth needed, no data returned. |
| POST | `/pair` | Exchange pair code for a device token |
| POST | `/sync/push` | Send a batch of changes (max 200 per request) |
| GET | `/sync/pull?since=<server_seq>&limit=200` | Get changes after a cursor |
| POST | `/blobs/{sha256}` | Upload a file by hash (resumable by byte range) |
| GET | `/blobs/{sha256}` | Download a file (range requests) |
| POST | `/drop` | Create a QuickDrop item (text, code, or file ref) |
| GET | `/drop` | List QuickDrop items |
| DELETE | `/drop/{id}` | Delete an item |

Error model: JSON `{ "error": "<code>", "message": "<human text>", "retry_after_s"?: n }`. Version mismatch returns `426` with the supported versions.

## Change envelope
```json
{
  "change_id": "uuidv7",
  "entity": "notes",
  "entity_id": "uuidv7",
  "op": "upsert",
  "base_server_seq": 41,
  "device_id": "uuidv7",
  "client_updated_at": 1790000000000,
  "data": { "...row fields..." }
}
```
`delete` is an upsert with `deleted_at` set (tombstone). Blobs are never inside envelopes.

## Hub apply rules (idempotent)
1. If `change_id` was already applied: return the stored result, change nothing.
2. If the hub row's `server_seq == base_server_seq` (or the row is new): accept; assign the next `server_seq`.
3. Otherwise it is a **conflict**:
   - `notes.body`: keep both. The newer `client_updated_at` stays as the main note; the other becomes a new note titled "Conflict copy of ..." linked by a `derived_from` relation.
   - Any other entity: the newer `client_updated_at` wins; the loser's payload is saved to `conflict_log` on the hub and reported to the client.
4. Response lists per-change: `accepted`, `conflict`, or `rejected` with the assigned `server_seq`.

## Client rules
- Push `change_log` rows where `pushed_at IS NULL`, oldest first. Mark pushed only after an accepted response. Retry with backoff; keep going offline.
- Pull until `has_more` is false. Apply each change in a transaction; update the stored cursor (`hub_cursor`) only after the batch applies.
- Local edits to a row whose hub version changed are detected by `base_server_seq` and handled by the hub as above, then the client pulls the result.
- Never trust device clocks for ordering; `server_seq` is the only order. Clocks only break ties in conflicts.
- Attachments: sync metadata first, transfer blobs separately by `sha256`, verify the hash after download.

## Failure behavior
Network drop mid-sync: partial progress is safe because applies are idempotent and cursors advance per batch. Hub app closed: client shows "Laptop not reachable" and keeps working. Phone reinstalled: re-pair, then full pull from cursor 0. Hub database restored from backup: bump `hub_epoch`; clients detect the epoch change and offer a safe full resync.

## Windows specifics
Request a Windows Firewall rule for the app's port on first run (private networks only). Hotspot IPs change; always show the current address(es) in the pairing screen.
