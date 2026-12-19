# ADR-0001: Local-first, phone-first capture

Status: accepted

## Context
The developer captures most information on the phone, often offline. The SRS requires core use without internet, laptop, or AI.

## Decision
Each device keeps a full local SQLite database. Saves never wait on network. The first weeks build a complete phone app before any networking.

## Consequences
Single-device app is useful from Week 1. Sync must be designed in from day one (ADR-0006) but is built later. More client logic lives on-device.

## Alternatives considered
Cloud-first backend (rejected: privacy, offline, cost); laptop-first (rejected: capture happens on the phone).
