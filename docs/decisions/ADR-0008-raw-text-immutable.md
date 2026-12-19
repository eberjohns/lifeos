# ADR-0008: Raw text is immutable; the note is the capture in v1

Status: accepted

## Context
SRS CAP-002 (preserve original) conflicts with CAP-004 (edit original). Traceability must survive editing.

## Decision
`notes.raw_text` is written once; edits change `body`. In v1 a note is its own capture (`capture_method`). A separate `captures` table arrives with voice and processing (F12, F14) where one capture may yield several records.

## Consequences
Original is always recoverable. A small amount of duplicated text per note.

## Alternatives considered
Separate captures table from day one (rejected: needless complexity for typed notes).
