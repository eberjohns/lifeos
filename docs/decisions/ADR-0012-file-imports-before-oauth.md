# ADR-0012: File-based imports before OAuth connectors

Status: accepted

## Context
Spotify's development mode needs Premium for the app owner, five users, and fewer endpoints; extended access needs a registered business. YouTube cannot read the native Watch Later playlist, and external apps in Testing status get refresh tokens that expire after 7 days.

## Decision
Implement ICS import and account data exports (Spotify data download, Google Takeout) first (F16). OAuth connectors (F17) only where file import falls short.

## Consequences
No token handling or provider approval early. Imports are snapshots, matching the provenance model. Data is only as fresh as the last export.

## Alternatives considered
OAuth first (rejected: fragile for a personal project).
