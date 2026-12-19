# ADR-0014: Flutter stack defaults: Riverpod, go_router, shelf

Status: accepted

## Context
Need a small, mainstream set of libraries the coding agent knows well.

## Decision
Riverpod for state and dependency injection, go_router for navigation, shelf + shelf_router for the desktop server. Pin current stable versions in `docs/DEPENDENCIES.md`.

## Consequences
Common choices, good agent familiarity. Revisit only through a new ADR if a spike shows a real problem.

## Alternatives considered
Bloc, GetX, Provider (not chosen; any is workable).
