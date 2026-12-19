# ADR-0004: Laptop is the hub; star topology

Status: accepted

## Context
Two devices, one user. True peer-to-peer sync adds complexity without benefit. Heavy processing lives on the laptop.

## Decision
The laptop database is canonical. The phone syncs only with the laptop. Both remain fully usable alone.

## Consequences
Simple conflict handling and a single ordering (`server_seq`). Phone-to-phone sync is not supported. Laptop must be reachable to sync, never to work.

## Alternatives considered
Peer-to-peer with CRDTs (rejected for v1: complexity); cloud relay (rejected: privacy, offline requirement).
