# Docs Index (routing table)

Load the single file you need. Each feature and week file also lists its own context.

| If you are working on... | Read |
|---|---|
| What the product is, principles | `00-vision-and-principles.md` |
| Folder layout, processes, tech stack, what runs where | `01-architecture.md` |
| Any table, column, enum, migration | `02-data-model.md` |
| Pairing, push/pull, conflicts, QuickDrop transport | `03-sync-protocol.md` |
| Auth, TLS, secrets, privacy, logging | `04-security-and-privacy.md` |
| Screens, theme, components, polish | `05-ux-and-design-system.md` |
| Tests, benchmarks, definition of done | `06-testing-strategy.md` |
| A term you do not know | `07-glossary.md` |
| Why something was decided | `decisions/ADR-XXXX-*.md` (list in `decisions/README.md`) |
| A specific feature | `features/F##-*.md` |
| Week 0 experiments | `spikes/S0#-*.md` |
| Ideas not in scope yet | `BACKLOG.md` |
| Pinned package versions | `DEPENDENCIES.md` (created in Week 0) |

## Feature map
| ID | Feature | Week |
|---|---|---|
| F01 | Quick capture and notes (phone) | 1 |
| F02 | Search and tags | 2 |
| F03 | Export, backup, migrations | 2 |
| F04 | Windows desktop app and global hotkey | 3 |
| F05 | Pairing and QuickDrop (text, code) | 4 |
| F06 | QuickDrop files | 5 |
| F07 | Android share target | 5 |
| F08 | Sync v1 | 6-7 |
| F09 | Tasks and checklists | 8 |
| F10 | Calendar and reminders | 9 |
| F11 | Projects, relations, links | 10 |
| F12 | Voice capture | 11 |
| F13 | Text/voice to event | 12 |
| F14 | Laptop processing worker | 13+ |
| F15 | Personal Vault | 13+ |
| F16 | File-based imports (ICS, exports) | 13+ |
| F17 | OAuth integrations | 13+ |

## Source-of-truth rules
- Tasks and acceptance criteria live in the **feature file** only. Week checklists link to them and add gates.
- Decisions live in **ADRs** only. Other files link to them.
- Schema lives in `02-data-model.md` and in code migrations; if they disagree, fix the doc in the same commit.
