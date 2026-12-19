# F17: OAuth integrations (only where file import falls short)

**Week(s):** 13+  |  **Depends on:** F16  |  **Status:** not started

## Context to load
- `docs/decisions/ADR-0012-file-imports-before-oauth.md`
- `docs/04-security-and-privacy.md`

## Goal
Optional live connectors, added one at a time with minimal scopes and a clean disconnect.

## In scope
- Integration Manager screen (status, scopes, last sync, errors, disconnect with data choice)
- One connector at a time, chosen after a fresh check of current provider terms

## Not in this feature
- Anything not requested by the user

## Behavior and UX
- Clear permission explanations before connecting

## Data
- `sources`, `import_jobs`; tokens only in secure storage

## Offline and failure behavior
- Offline: existing imported data stays; sync fails visibly

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] Disconnect stops access immediately and offers keep/delete of imported data
- [ ] Tokens never appear in DB, logs, exports, or git

## Tasks
- [ ] Re-verify API terms and token lifetime rules at the start; decide scope with Claude

## Tests required
- Mock provider tests

## Manual check by the developer
- Connect, sync, disconnect, confirm access revoked

## Risks and watch-outs
- Provider policy changes (Spotify development mode limits, Google testing-mode token expiry)
