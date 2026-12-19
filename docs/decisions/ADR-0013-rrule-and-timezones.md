# ADR-0013: RRULE for recurrence; events store IANA timezone

Status: accepted

## Context
Recurrence must be deterministic and portable; calendar interop (ICS) should be free.

## Decision
Use RFC 5545 RRULE strings for events and checklists. Store UTC time plus IANA tz id for events; checklist occurrences use local dates. Evaluate Dart recurrence packages in F09.

## Consequences
ICS import/export is straightforward. DST edge cases need tests.

## Alternatives considered
Custom recurrence model (rejected: reinvention).
