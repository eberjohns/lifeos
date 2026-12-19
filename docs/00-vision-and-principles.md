# Vision and principles

**Capture once, organize reliably, find later, reuse anywhere.**

LifeOS is a personal information hub, not just a notes app. It gathers notes, tasks, events, files, and personal records in one searchable, portable store that stays useful without internet, AI, or any single service.

## Who and what
- One user (the developer), daily use. Data model must not block future multi-user but it is not a goal.
- Devices: Android phone (POCO M2 Pro, primary capture device) and a Windows 11 laptop (RTX 3050, 4 GB VRAM). Local Wi-Fi or hotspot only; no cloud.

## Principles (in priority order)
1. **Capture is instant.** Typing a thought and saving it must take seconds and no decisions.
2. **Raw input is preserved.** Structure is added on top; the original text always remains.
3. **Local-first.** Everything core works offline on each device.
4. **AI is optional and humble.** Deterministic code first; ML/LLM only suggests; the user confirms.
5. **Provenance.** The user can always tell where information came from (typed, spoken, imported, inferred).
6. **Portable.** A documented, versioned JSON export can rebuild everything.
7. **Calm and fast UI.** Uncluttered, consistent, quick, pleasant. Looks matter.
8. **Incremental.** Each week ships something that is used for real; feedback drives the next week.

## Non-goals (for now)
Cloud sync, accounts, subscriptions, multi-user collaboration, running large models on the phone, guaranteed import from every third-party service, replacing source apps like Spotify or YouTube.

## Success looks like
- Week 1: the developer captures real notes on the phone daily.
- Week 7: phone and laptop stay in sync without thinking about it.
- Week 12: "Schedule project review next Friday 7 PM" becomes a confirmed calendar event in under 15 seconds.
