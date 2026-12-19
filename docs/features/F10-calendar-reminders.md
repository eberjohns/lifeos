# F10: Calendar and reminders

**Week(s):** 9  |  **Depends on:** F08, F09  |  **Status:** not started

## Context to load
- `docs/02-data-model.md` (events)
- `docs/decisions/ADR-0013-rrule-and-timezones.md`
- `docs/01-architecture.md`

## Goal
A trustworthy calendar: create, edit, and view events, with reliable reminders on the phone.

## In scope
- Month, week, day/agenda views
- Create/edit/delete events with the fields in the data model; all-day events; recurrence via RRULE
- Reminders for events and tasks via local notifications, with exact-alarm permission handling and the battery/autostart guidance for MIUI
- ICS export of events
- Today's agenda on Home
- Sync wiring

## Not in this feature
- Speech or text to event (F13)
- Calendar provider sync (F17)

## Behavior and UX
- Tap a day to add; long-press to drag times (optional); a visible confirmation after save with the event shown at the right time
- Settings page for notification reliability on the POCO phone

## Data
- `events` table with tz and rrule; reminder offsets

## Offline and failure behavior
- Offline: all works
- If notifications are blocked, show a clear warning, never fail silently

## Acceptance criteria (record evidence for each in `progress/LOG.md`)
- [ ] An event appears at the right local time, including across time zones and DST
- [ ] Reminders fire on time with the app closed, after reboot, and with battery saver (document exact MIUI steps)
- [ ] Editing a recurring event offers this/following/all
- [ ] Events sync both ways
- [ ] ICS export opens in another calendar app

## Tasks
- [ ] Event schema + migration + sync registry
- [ ] Calendar views
- [ ] Notification scheduling service with reboot re-scheduling
- [ ] MIUI/Android permission onboarding
- [ ] ICS export
- [ ] Tests and polish pass

## Tests required
- Time zone and DST unit tests
- Reminder scheduler tests with a fake clock
- Manual reminder test matrix recorded in the review request

## Manual check by the developer
- Create real events and rely on the reminders for a week; report any missed ones

## Risks and watch-outs
- Notification reliability on Xiaomi devices is the main risk: test early in the week
- Floating vs fixed times: events are fixed in their stored time zone unless marked all-day
