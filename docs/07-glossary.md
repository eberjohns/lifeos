# Glossary

- **Hub**: the laptop's database and sync host; canonical copy that devices sync with.
- **Client**: the phone app (and any other device syncing to the hub).
- **Record**: any stored LifeOS item (note, task, event, and so on).
- **Raw text**: original input exactly as captured; immutable.
- **Capture**: an input event (typed, spoken, shared) before or while it becomes a record.
- **Proposal**: a suggested structure (event, task, link) derived from a capture; needs user confirmation.
- **Renderer**: a view tailored to a note type (chord sheet, checklist, and so on).
- **Change log / outbox**: local list of changes not yet accepted by the hub.
- **server_seq**: hub-assigned increasing number that orders accepted changes.
- **Tombstone**: a soft-deleted row kept so deletion can sync.
- **Conflict copy**: a second note created to keep both versions when edits collide.
- **QuickDrop**: transient phone-laptop transfer area for text, code, and files.
- **Provenance**: where information came from and how it was derived.
- **Spike**: time-boxed experiment answering a technical question.
- **ADR**: architecture decision record.
- **RRULE**: iCalendar recurrence rule (RFC 5545).
- **STT**: speech-to-text.
- **Dogfooding**: using the app for real daily life while building it.
