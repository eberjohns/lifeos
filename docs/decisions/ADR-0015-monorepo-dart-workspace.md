# ADR-0015: Monorepo with a Dart workspace

Status: accepted

## Context
Shared packages must be edited together with both apps, and one repo is easiest for review.

## Decision
One repository with `apps/` and `packages/` managed as a Dart pub workspace (or melos if the workspace feature proves limiting; record in a new ADR).

## Consequences
Single clone, atomic changes across packages. Slightly more tooling setup in Week 0.

## Alternatives considered
Multiple repos (rejected: overhead for one developer).
