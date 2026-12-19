# ADR-0011: Deterministic date/time parser runs on the phone

Status: accepted

## Context
Routing speech through the laptop makes the headline feature fail whenever the laptop is off.

## Decision
A rule-based parser for common English date/time phrases lives in `lifeos_core` and runs on-device, producing a review screen immediately. The laptop later enriches (project links, classification).

## Consequences
Instant, offline event review. Parser covers common phrases only; ambiguity is flagged, never guessed. Needs a good test corpus.

## Alternatives considered
Laptop-only extraction (rejected: dependency); LLM extraction (rejected for core: not deterministic).
