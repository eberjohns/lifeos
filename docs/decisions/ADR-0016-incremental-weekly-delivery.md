# ADR-0016: Incremental weekly delivery with dogfooding and safe migrations

Status: accepted

## Context
The SRS had six large phases. The developer wants small weekly steps, real use, and feedback driving direction.

## Decision
Each week ends with an installed build, a review request, and a friction log review. Every fourth week is polish and debt. Migrations always back up first.

## Consequences
Faster feedback, less waste. Requires discipline in checklists and reviews. Scope is cut to fit the week, never the quality.

## Alternatives considered
Phase-based big-bang delivery (rejected).
