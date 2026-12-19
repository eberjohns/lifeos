# LifeOS --- Software Requirements Specification (SRS)

**Document version:** 0.1 --- Consolidated discussion baseline\
**Date:** 12 December 2026\
**Status:** Draft for review\
**Working product name:** LifeOS\
**Document purpose:** Consolidate the product intention, agreed
requirements, user experience, workflows, architecture, technical
choices, constraints, and unresolved decisions discussed so far.

------------------------------------------------------------------------

## 1. Introduction

### 1.1 Purpose

LifeOS is a personal information management system (PIMS) intended to
bring a person's useful information into one organized, searchable,
portable environment. It should support both day-to-day activities and
long-term personal knowledge retention.

The system is not simply a notes app, calendar, task manager, or AI
assistant. It is a unified personal information hub that can capture
information from manual input, speech, files, connected services, and
other applications; organize it into useful structures; preserve its
origin; and make it available for later retrieval, reuse, analysis, and
export.

This SRS records the current product direction. It distinguishes
requirements that have been discussed as core decisions from
implementation suggestions and decisions that still need validation.

### 1.2 Product vision

**Capture once, organize reliably, find later, and reuse anywhere.**

LifeOS should make it easy to put information into the system without
forcing the user to decide every field or category at capture time. The
system should preserve the original input, derive useful structure where
possible, and let the user correct or confirm the result.

The system should also make it possible to see where information
originally came from. Imported Spotify data, a YouTube video, a
document, a manually written note, and a voice transcription should
remain distinguishable even when they are represented using common
LifeOS data structures.

### 1.3 Core intentions and rationale

  -----------------------------------------------------------------------
  Intention                           Why it matters
  ----------------------------------- -----------------------------------
  One personal information hub        Personal information is scattered
                                      across apps, files, services, and
                                      devices.

  Low-friction capture                Requiring many fields during
                                      capture discourages recording
                                      useful information.

  Structured information without      Derived structure is useful, but
  losing raw input                    the original wording must remain
                                      available for correction and
                                      traceability.

  Long-term retention                 Information should remain useful
                                      beyond the lifespan of one device,
                                      application, or AI model.

  Source attribution                  The user should be able to identify
                                      where an item came from and where
                                      the original copy is stored.

  Local-first operation               Core functionality should remain
                                      available without an internet
                                      connection or cloud account.

  Cross-device continuity             The phone and Windows laptop should
                                      work together and synchronize over
                                      a local network.

  Optional intelligence               ML and LLM features can reduce
                                      manual organization, but must not
                                      be required for core operation.

  Portable data                       The user should be able to export
                                      and reuse personal data in a
                                      documented, versioned format.
  -----------------------------------------------------------------------

### 1.4 Scope

LifeOS is expected to cover:

-   Notes and structured note types.
-   Tasks, checklists, recurring checklists, and reminders.
-   Calendar events and event creation from speech or text.
-   Links between events, notes, projects, and other entities.
-   Personal Vault records, including education, skills, achievements,
    projects, experience, research, goals, and reflections.
-   QuickDrop for transferring text, code, and files between phone and
    laptop.
-   Offline speech-to-text on the phone.
-   Local synchronization between Android and Windows.
-   Laptop-side processing of captured information using deterministic
    rules, task-specific ML, and optionally a local LLM.
-   External service integrations, subject to official API availability
    and account permissions.
-   Source/provenance tracking.
-   Search, export, import, backup, and restore.
-   Optional widgets and quick-access interfaces.

### 1.5 Out of scope for the initial core

The following are not prerequisites for the core system:

-   Cloud hosting or mandatory cloud synchronization.
-   A mandatory subscription or external AI service.
-   Running a large generative model on the phone.
-   Automatic acceptance of AI-generated events, tasks, or
    classifications without user review where the result has meaningful
    consequences.
-   Guaranteed access to every item in every third-party application.
    Integrations are limited by official APIs, authorization, service
    policies, and technical availability.
-   Replacing the original services (Spotify, YouTube, Google Drive,
    GitHub, calendar providers, etc.). LifeOS is an information hub, not
    necessarily the authoritative editor for every imported item.

------------------------------------------------------------------------

## 2. Users, devices, and operating context

### 2.1 Primary user

The initial product is designed for an individual user managing
personal, academic, technical, creative, and project-related
information. The data model should not prevent future multi-user
support, but multi-user collaboration is not a current core requirement.

### 2.2 Target devices

-   **Mobile:** Android phone, initially a POCO M2 Pro.
-   **Desktop:** Windows 11 laptop.
-   **Local network:** Wi-Fi or a phone/laptop hotspot. Internet access
    must not be required for local synchronization.
-   **Desktop compute:** The target laptop has an NVIDIA RTX 3050 with 4
    GB VRAM. Laptop-side model selection must account for limited VRAM
    and available system RAM.

### 2.3 Operating modes

1.  **Phone-only/offline:** Capture notes, text, voice
    recordings/transcriptions, and other supported data into the phone's
    local database.
2.  **Laptop-only/offline:** Use desktop features and local processing
    without internet.
3.  **Local-network connected:** Synchronize phone and laptop over Wi-Fi
    or hotspot, with no internet requirement.
4.  **Internet connected:** Use optional external integrations and
    online APIs when authorized.
5.  **Laptop processing available:** The laptop processes queued items
    and returns structured results to the phone.
6.  **Laptop unavailable:** Phone capture continues; processing and
    synchronization wait until the laptop is reachable.

------------------------------------------------------------------------

## 3. Product principles and user experience

### 3.1 Experience goals

The interface should feel:

-   Fast and frictionless for capture.
-   Calm, uncluttered, and information-focused.
-   Consistent across phone and desktop while respecting each platform.
-   Structured when viewing information, but permissive when entering
    it.
-   Transparent about what was manually entered, imported, inferred, or
    processed.
-   Predictable: no silent destructive changes and no hidden automatic
    acceptance of uncertain results.

### 3.2 Capture first, organize second

The user should be able to enter raw text without first selecting a
complex form. LifeOS may infer a likely category, date, task, event,
project, or entity in the background.

The original text must be retained. Extracted fields and classifications
are additional metadata, not replacements for the original input.

For example, a user may type:

> Project review next Friday at 7 PM. Link this to the field-worker
> tracker.

LifeOS can identify a possible event, date, time, and project link, then
show a review screen. The user can correct the fields before creating
the event.

### 3.3 Progressive structure

The system should support both:

-   **Quick capture:** Minimal input, with categorization and processing
    deferred.
-   **Structured editing:** Explicit fields and controls when the user
    wants precision.

A record should not become unusable merely because some optional
metadata is missing.

### 3.4 Consistent information presentation

Different kinds of information should have suitable views rather than
being displayed as undifferentiated text. A song note, movie entry,
checklist, research note, and generic note should each have an
appropriate renderer while retaining a common underlying record
structure.

### 3.5 User control

-   The user can edit extracted fields.
-   The user can accept, reject, or retry processing results.
-   The user can disconnect integrations.
-   The user can inspect source information.
-   The user can export and back up data.
-   The user should be able to use core features with all AI/ML features
    disabled.

------------------------------------------------------------------------

## 4. Functional requirements

Priority terminology:

-   **Must:** Required for the intended core product.
-   **Should:** Important, but can be delivered after the first working
    core.
-   **Could:** Optional enhancement or later iteration.

### 4.1 Capture and notes

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  CAP-001                 Must                    The system shall
                                                  provide a quick
                                                  text-capture interface
                                                  on mobile and desktop.

  CAP-002                 Must                    The system shall
                                                  preserve the original
                                                  raw text entered by the
                                                  user.

  CAP-003                 Must                    The system shall allow
                                                  a captured item to be
                                                  saved before
                                                  categorization is
                                                  complete.

  CAP-004                 Must                    The system shall allow
                                                  users to edit the
                                                  original text and any
                                                  derived metadata.

  CAP-005                 Must                    The system shall
                                                  support tags and links
                                                  between notes and other
                                                  LifeOS records.

  CAP-006                 Should                  The system should
                                                  suggest a note type or
                                                  category using
                                                  deterministic rules or
                                                  optional local
                                                  processing.

  CAP-007                 Should                  The system should
                                                  provide full-text
                                                  search across notes and
                                                  supported imported
                                                  content.

  CAP-008                 Should                  The system should
                                                  support attachments and
                                                  references to local
                                                  files.
  -----------------------------------------------------------------------

#### 4.1.1 Note types and renderers

Initial note types discussed:

-   Generic note.
-   Song/music note, including song title, artist, key, capo, chords,
    lyrics or lyric references, and transposition information where
    entered.
-   Movie or media entry, including title, status, rating or personal
    notes if the user chooses to record them.
-   Watchlist or media collection.
-   Checklist.
-   Research note.
-   Project note.
-   Personal reference or knowledge note.

The list is extensible. A note type should determine its presentation
and optional structured fields, not create a separate isolated storage
system.

**Raw content must remain available** even when a specialized renderer
is used. For example, a song note may show a chord-sheet view while
retaining the original text.

### 4.2 Tasks, checklists, and reminders

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  TSK-001                 Must                    The system shall
                                                  support standalone
                                                  tasks with title,
                                                  status, optional due
                                                  date, priority, notes,
                                                  and links.

  TSK-002                 Must                    The system shall
                                                  support checklists with
                                                  individually
                                                  completable items.

  TSK-003                 Should                  The system should
                                                  support recurring
                                                  checklists and preserve
                                                  completion history for
                                                  each occurrence.

  TSK-004                 Should                  The system should
                                                  support reminders
                                                  associated with tasks
                                                  and events.

  TSK-005                 Should                  The system should allow
                                                  tasks to link to notes,
                                                  projects, events, and
                                                  other entities.

  TSK-006                 Should                  The system should allow
                                                  tasks to be created
                                                  from manually entered
                                                  text or speech after
                                                  review.
  -----------------------------------------------------------------------

Tasks and checklist items are distinct concepts. A task represents an
actionable item that may have a due date, priority, and links. A
checklist is a collection of items, potentially with recurrence and
per-occurrence history.

Recurrence should be implemented using deterministic rules. For a
recurring checklist, each scheduled occurrence should have its own
completion state and history rather than overwriting the previous
occurrence.

### 4.3 Calendar and event management

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  CAL-001                 Must                    The system shall
                                                  provide calendar views
                                                  for stored events.

  CAL-002                 Must                    The system shall allow
                                                  manual creation,
                                                  editing, and deletion
                                                  of events.

  CAL-003                 Must                    An event shall support
                                                  title, date, start
                                                  time, optional end
                                                  time, event type,
                                                  description, and
                                                  status.

  CAL-004                 Must                    An event shall be
                                                  linkable to notes,
                                                  projects, tasks, and
                                                  other entities.

  CAL-005                 Must                    The system shall
                                                  provide a
                                                  review/confirmation
                                                  step for events
                                                  extracted from speech
                                                  or free text.

  CAL-006                 Should                  The system should
                                                  support event types
                                                  such as meeting,
                                                  academic, personal,
                                                  deadline, appointment,
                                                  and project activity.

  CAL-007                 Should                  The system should
                                                  support reminders and
                                                  notification
                                                  preferences.

  CAL-008                 Could                   The system could
                                                  synchronize with
                                                  external calendar
                                                  providers through
                                                  authorized
                                                  integrations.
  -----------------------------------------------------------------------

#### 4.3.1 Speech-to-event workflow

Example input:

> "Schedule the project review next Friday at 7 PM and link it to the
> field-worker tracker project."

Expected workflow:

1.  The user taps a dedicated microphone control.
2.  The phone records speech and performs offline speech-to-text.
3.  The transcript is saved locally as a raw capture.
4.  When synchronization is available, the transcript is sent to the
    laptop.
5.  The laptop processing pipeline extracts:
    -   Event title.
    -   Date, including resolution of relative dates.
    -   Start time and optional end time.
    -   Event type.
    -   Description.
    -   Possible linked project or note.
6.  LifeOS displays a confirmation screen.
7.  The user reviews and edits the extracted values.
8.  Only after confirmation is the event created in the calendar.
9.  The source transcript and processing history remain linked to the
    event.

Relative dates must be resolved using the correct local date, time zone,
and locale. Ambiguous dates or times should be highlighted rather than
guessed silently.

#### 4.3.2 Calendar confirmation screen

The review screen should show:

-   Event title.
-   Resolved date and weekday.
-   Start and end time, if available.
-   Event type.
-   Description.
-   Proposed linked LifeOS records.
-   Source transcript or typed input.
-   Confidence or uncertainty indicators where supported.
-   Confirm, edit, and discard actions.

The calendar should make it easy to verify that the event was actually
created and appears at the intended date and time.

### 4.4 Speech-to-text

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  STT-001                 Must                    The mobile app shall
                                                  provide a dedicated,
                                                  button-driven speech
                                                  capture experience.

  STT-002                 Must                    Speech-to-text shall be
                                                  designed to work
                                                  offline in English.

  STT-003                 Must                    The transcription shall
                                                  be retained as text and
                                                  associated with its
                                                  original capture.

  STT-004                 Should                  The user should be able
                                                  to inspect and edit the
                                                  transcript before or
                                                  after processing.

  STT-005                 Should                  The system should
                                                  support conversion of a
                                                  transcript into a note,
                                                  task, or event through
                                                  a review workflow.

  STT-006                 Could                   Additional languages
                                                  may be supported after
                                                  the English workflow is
                                                  validated.
  -----------------------------------------------------------------------

Speech-to-text is considered a high-value feature because it reduces the
friction of capturing information. The first implementation should
prioritize reliable offline English transcription rather than adding
many languages or complex voice-assistant behavior.

Potential implementation candidates include Whisper.cpp Tiny/Base
English models, Vosk, or Android on-device speech recognition where
genuinely available offline. The final choice is open and must be
benchmarked on the target phone.

Evaluation should consider:

-   Word error rate on real user speech.
-   Recognition of names, technical vocabulary, dates, and times.
-   Model download/storage size.
-   Runtime latency.
-   RAM use.
-   Battery impact.
-   Offline reliability.

No specific model performance should be assumed before testing on the
target device.

### 4.5 QuickDrop: phone-to-laptop transfer

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  QD-001                  Must                    The system shall
                                                  provide a quick
                                                  transfer area for text,
                                                  code snippets, and
                                                  files.

  QD-002                  Must                    QuickDrop shall work
                                                  over the local network
                                                  without requiring
                                                  internet access.

  QD-003                  Must                    The receiving device
                                                  shall display received
                                                  items in a QuickDrop
                                                  inbox.

  QD-004                  Should                  QuickDrop items should
                                                  include sender/device,
                                                  creation time, item
                                                  type, and transfer
                                                  status.

  QD-005                  Should                  The system should
                                                  support download, copy,
                                                  delete, and optional
                                                  expiry of transferred
                                                  items.

  QD-006                  Could                   QuickDrop could support
                                                  configurable automatic
                                                  cleanup policies.
  -----------------------------------------------------------------------

QuickDrop is intended as a frictionless dumping area, not a replacement
for the structured notes system. The user should be able to send a code
snippet or file from one device and retrieve it on the other without
manually setting up a cloud service.

Suggested API shape for the laptop-hosted service:

-   `POST /api/drop/text`
-   `POST /api/drop/file`
-   `GET /api/drop/items`
-   `GET /api/drop/{id}/download`
-   `DELETE /api/drop/{id}`

These are proposed internal endpoints, not external public APIs.
Authentication, upload limits, file validation, and LAN access controls
must be implemented before real use.

### 4.6 Personal Vault

The Personal Vault stores long-lived personal records that may later be
used for resumes, applications, research context, portfolio generation,
and personal reflection.

Initial record categories:

-   Education.
-   Skills and competencies.
-   Achievements and awards.
-   Projects.
-   Work and volunteer experience.
-   Research activities and publications.
-   Courses and certifications.
-   Goals.
-   Failures, lessons learned, and reflections.
-   Other meaningful milestones.

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  PV-001                  Must                    The system shall
                                                  support structured
                                                  Personal Vault records.

  PV-002                  Must                    Vault records shall
                                                  support dates,
                                                  descriptions, tags, and
                                                  links to related
                                                  records where relevant.

  PV-003                  Must                    The system shall
                                                  preserve the source and
                                                  verification status of
                                                  claims.

  PV-004                  Should                  The system should
                                                  support export of
                                                  selected records as
                                                  reusable context packs.

  PV-005                  Should                  The system should
                                                  support generation of
                                                  structured resume or
                                                  portfolio source data.

  PV-006                  Could                   The system could
                                                  provide templates for
                                                  academic CVs, project
                                                  portfolios, and
                                                  experience summaries.
  -----------------------------------------------------------------------

A key distinction is between a user's claim and a verified fact. Records
should be able to indicate whether information is user-entered,
imported, inferred, or supported by an attached source.

### 4.7 Laptop-side processing and intelligence

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  INT-001                 Must                    Captured items shall be
                                                  usable without AI/ML
                                                  processing.

  INT-002                 Must                    The system shall
                                                  support a processing
                                                  queue for items
                                                  awaiting laptop-side
                                                  processing.

  INT-003                 Must                    Processing status shall
                                                  be visible to the user.

  INT-004                 Must                    The system shall
                                                  preserve the original
                                                  input alongside
                                                  extracted or predicted
                                                  data.

  INT-005                 Should                  The laptop should run
                                                  task-specific ML models
                                                  for supported
                                                  classification or
                                                  extraction tasks.

  INT-006                 Should                  An optional local LLM
                                                  may assist with
                                                  flexible
                                                  classification,
                                                  grouping, relationship
                                                  discovery, or
                                                  structuring.

  INT-007                 Must                    The user shall be able
                                                  to review, edit,
                                                  accept, or reject
                                                  processing results.

  INT-008                 Should                  Failed processing
                                                  should be retryable
                                                  without losing the
                                                  original capture.
  -----------------------------------------------------------------------

#### 4.7.1 Processing principle

The phone should handle capture and lightweight functions. More
computationally demanding classification and structuring should normally
happen on the laptop after synchronization.

The intended pipeline is:

1.  Capture on phone or desktop.
2.  Store raw input locally.
3.  Mark the item as requiring processing, where applicable.
4.  Synchronize it to the laptop.
5.  Add it to the laptop processing queue.
6.  Run deterministic parsing and validation first.
7.  Run task-specific ML when useful.
8.  Optionally invoke a local LLM for tasks that benefit from flexible
    language understanding.
9.  Save proposed structured fields and relationships.
10. Present results for review.
11. Apply confirmed changes to the main record.

#### 4.7.2 Processing status model

Suggested statuses:

-   `pending`
-   `processing`
-   `needs_review`
-   `confirmed`
-   `failed`
-   `dismissed`

Processing should be idempotent where practical: retrying a job should
not create duplicate events, tasks, or records.

#### 4.7.3 Deterministic logic versus AI

AI should not be used where ordinary software logic is more reliable.

Examples:

-   Recurrence calculation: deterministic rules.
-   Date validation: deterministic date/time library plus user
    confirmation for ambiguity.
-   Required-field validation: deterministic logic.
-   Duplicate detection: deterministic identifiers and similarity
    assistance.
-   Flexible note classification: task-specific ML or optional LLM.
-   Suggested relationships between notes: optional ML/LLM.
-   Summarizing a large group of notes: optional local LLM.

Generative AI is not a core dependency and should not be required for
normal application use.

#### 4.7.4 Device constraints

The target phone is a POCO M2 Pro. It should not be expected to run a
large LLM continuously or in the background. The mobile app should focus
on capture, local persistence, synchronization, and offline
speech-to-text.

The Windows laptop is the preferred location for heavier local
processing. Its RTX 3050 has 4 GB VRAM, so model selection must account
for GPU memory, system RAM, model quantization, and CPU fallback. No
specific large model is guaranteed to fit or run well.

### 4.8 External integrations and APIs

  -----------------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------------
  API-001                 Must                    Integrations shall be modular
                                                  and independently
                                                  connectable/disconnectable.

  API-002                 Must                    Each imported item shall
                                                  retain source application and
                                                  source identifier when
                                                  available.

  API-003                 Must                    The system shall only access
                                                  third-party data through
                                                  authorized methods and
                                                  user-granted permissions.

  API-004                 Should                  Integrations should support
                                                  manual synchronization.

  API-005                 Should                  Integrations should expose
                                                  last-sync time, status, and
                                                  errors.

  API-006                 Should                  The system should support
                                                  scheduled synchronization
                                                  where technically and legally
                                                  permitted.

  API-007                 Must                    Disconnecting an integration
                                                  shall stop future access; the
                                                  user should be able to choose
                                                  what happens to previously
                                                  imported data.
  -----------------------------------------------------------------------------

#### 4.8.1 Candidate integrations

  -----------------------------------------------------------------------
  Service                 Potential data          Important qualification
  ----------------------- ----------------------- -----------------------
  Spotify                 User playlists,         Requires OAuth scopes
                          playlist tracks,        and is subject to
                          saved/liked tracks,     Spotify API policies
                          track metadata          and access limits.

  YouTube                 Playlists, video        Requires Google
                          metadata, liked videos  authorization; not
                          or other accessible     every YouTube
                          collections             collection or private
                                                  item is guaranteed to
                                                  be exposed through the
                                                  API.

  Google Drive            File metadata and       Scope should be
                          authorized              limited; imported
                          document/file content   content and file
                                                  references should be
                                                  distinguishable.

  GitHub                  Repositories, commits,  Requires authorization
                          issues, project         for private resources;
                          information,            public and private
                          contributions where     access differ.
                          available               

  Calendar providers      Events and calendar     Import/export and
                          metadata                synchronization
                                                  behavior depends on
                                                  provider API and
                                                  conflict rules.

  Local file system       PDFs, text, Markdown,   Requires explicit
                          documents, code, images folder/file access and
                          and other supported     local indexing rules.
                          files                   

  Other services          Data exposed through    Added through the
                          official APIs or user   modular integration
                          exports                 framework.
  -----------------------------------------------------------------------

The product goal is broad personal-data consolidation, but it must not
promise to retrieve every piece of data from every service. API
availability, account authorization, service policies, rate limits, and
provider changes determine what can be imported.

#### 4.8.2 Integration Manager screen

Each integration should expose:

-   Service name and connection status.
-   Account identity or a safe account label.
-   Permissions/scopes granted.
-   Connect and disconnect controls.
-   Manual sync control.
-   Last successful synchronization.
-   Synchronization history and errors.
-   Imported item count.
-   Data retention and deletion options.
-   Link to the original service or item where available.

#### 4.8.3 Source/provenance model

Imported records should retain, where available:

-   Source application/service.
-   Connected account reference (avoid storing unnecessary sensitive
    account details).
-   Original source item ID.
-   Original URL or deep link.
-   Source collection, playlist, folder, repository, or other location.
-   Import timestamp.
-   Last synchronization timestamp.
-   Source modification timestamp, if supplied.
-   Import method and integration version.
-   Whether the item is a snapshot, a live reference, or a synchronized
    record.

The source should be visible from the imported item. The user should be
able to answer: "Where did this information come from, and where is the
original stored?"

### 4.9 Search and retrieval

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  SRC-001                 Must                    The system shall
                                                  support searching
                                                  across core LifeOS
                                                  records.

  SRC-002                 Should                  Search should support
                                                  filtering by type, tag,
                                                  date, project, and
                                                  source.

  SRC-003                 Should                  Search should include
                                                  imported records and
                                                  supported file
                                                  metadata.

  SRC-004                 Could                   Optional semantic
                                                  search may be added
                                                  using local embeddings
                                                  or a local model.

  SRC-005                 Must                    Search results should
                                                  expose
                                                  source/provenance
                                                  information.
  -----------------------------------------------------------------------

The initial search should work without an LLM. Full-text indexing and
structured filters are sufficient for the first implementation. Semantic
search is an optional enhancement.

### 4.10 Import, export, backup, and portability

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  DAT-001                 Must                    The system shall
                                                  provide a documented,
                                                  versioned JSON export
                                                  format.

  DAT-002                 Must                    The user shall be able
                                                  to export all core
                                                  personal data.

  DAT-003                 Should                  The user should be able
                                                  to export selected
                                                  projects, categories,
                                                  or records.

  DAT-004                 Must                    The system shall
                                                  support restoration
                                                  from a valid LifeOS
                                                  export.

  DAT-005                 Should                  The export should
                                                  include relationships,
                                                  tags, source metadata,
                                                  and record identifiers.

  DAT-006                 Should                  Attachments should be
                                                  exportable with
                                                  references preserved.

  DAT-007                 Should                  The system should
                                                  support merge and
                                                  replace restore modes
                                                  with clear previews.

  DAT-008                 Could                   The system could
                                                  generate Markdown and
                                                  resume-oriented exports
                                                  in addition to JSON.
  -----------------------------------------------------------------------

#### 4.10.1 Proposed export package

A portable archive could use a `.lifeos` extension and contain:

-   A versioned JSON manifest.
-   Notes, tasks, events, projects, tags, and relationships.
-   Personal Vault records.
-   Provenance/source records.
-   Attachment files, where included.
-   Export metadata and checksums.

The exact package format and schema are open design decisions. JSON is
the required interchange representation; the `.lifeos` archive is a
proposed packaging convention.

The data must not depend on a particular AI model, local database
engine, or client application. Schema migrations should be versioned and
documented.

------------------------------------------------------------------------

## 5. Screens and navigation

The following is the proposed information architecture. Exact visual
styling, colors, typography, and final navigation layout remain to be
designed.

### 5.1 Mobile application

1.  **Home / Capture**
    -   Quick text input.
    -   Prominent microphone action.
    -   QuickDrop shortcut.
    -   Recent captures.
    -   Processing/sync status.
    -   Shortcuts to tasks and calendar.
2.  **Voice Capture**
    -   Large record/stop control.
    -   Recording duration and state.
    -   Live or post-recording transcript.
    -   Edit transcript.
    -   Save raw capture.
    -   Optional action to request event/task/note extraction.
3.  **Inbox / Processing**
    -   New and unprocessed captures.
    -   Processing status.
    -   Proposed classification.
    -   Review-required items.
    -   Retry or dismiss actions.
4.  **Notes**
    -   Note list.
    -   Search and filters.
    -   Note-type renderers.
    -   Raw text and structured fields.
    -   Tags, attachments, and linked records.
5.  **Calendar**
    -   Month/week/day or agenda presentation.
    -   Event detail view.
    -   Create/edit event.
    -   Link related notes, tasks, and projects.
    -   Review extracted event before saving.
6.  **Tasks**
    -   Task list and filters.
    -   Due dates and status.
    -   Linked project/note/event.
    -   Task detail and editing.
7.  **Checklists**
    -   Checklist collections.
    -   Completion controls.
    -   Recurrence settings.
    -   Occurrence history.
8.  **Personal Vault**
    -   Education, skills, achievements, projects, experience, research,
        goals, and reflections.
    -   Detail pages and source/verification information.
9.  **QuickDrop**
    -   Received and sent items.
    -   Text/code preview.
    -   File download/open/share.
    -   Delete and expiry information.
10. **Sources / Integrations**
    -   Connected services.
    -   Permissions and sync state.
    -   Imported content and source links.
    -   Disconnect and data-retention controls.
11. **Search**
    -   Global search.
    -   Filters by category, date, tag, project, and source.
    -   Source-aware result details.
12. **Settings**
    -   Device and sync settings.
    -   Local network discovery.
    -   Speech-to-text model and language settings.
    -   Processing preferences.
    -   Data export/restore.
    -   Privacy and security controls.

### 5.2 Windows desktop application

The desktop application should provide the same core data capabilities,
with layouts suited to a larger screen.

Proposed areas:

-   Dashboard / Home.
-   Global capture.
-   Notes and structured note editors.
-   Calendar.
-   Tasks and checklists.
-   Personal Vault.
-   QuickDrop inbox.
-   Processing queue and review workspace.
-   Integrations and source browser.
-   Global search.
-   Export/backup and settings.
-   Local processing/model configuration.

The laptop should additionally expose processing status and queue
controls because it is the preferred host for heavier local ML/LLM
processing.

### 5.3 Widgets and quick access

Desired enhancements:

-   Android home-screen widget for quick capture and/or task visibility.
-   Windows desktop widget or wallpaper-style information surface for
    selected information such as tasks, calendar, or quick capture.

These are convenience interfaces, not separate sources of truth. They
should use the same application data and permission model.

Flutter is preferred for the primary application. Android home-screen
widgets may require a small native Android integration, potentially
using Kotlin/Jetpack Glance, even if the main application is written in
Flutter. This is an implementation consideration, not a decision to
rewrite the app in Kotlin.

------------------------------------------------------------------------

## 6. Core workflows

### 6.1 Quick text capture

1.  Open LifeOS.
2.  Enter text in the quick-capture field.
3.  Save without completing a form.
4.  Store the raw text locally.
5.  Optionally mark for laptop processing.
6.  After synchronization, show any proposed classification or extracted
    fields.
7.  User reviews and confirms where required.
8.  The item becomes a structured note, task, event, or remains a
    generic note.

### 6.2 Voice capture to calendar event

1.  Tap the microphone button.
2.  Record speech.
3.  Run offline English transcription on the phone.
4.  Save transcript and capture metadata.
5.  Synchronize to laptop.
6.  Run deterministic date/time parsing and optional ML/LLM extraction.
7.  Resolve relative dates using local time zone and current date.
8.  Suggest event type and related LifeOS entities.
9.  Display the event confirmation screen.
10. User corrects and confirms.
11. Save the event and show it in the calendar.
12. Preserve links to the original transcript and processing record.

### 6.3 QuickDrop transfer

1.  Open QuickDrop on the sending device.
2.  Paste text/code or select a file.
3.  Send over the local network.
4.  Receiving device obtains the item.
5.  Item appears in the recipient's QuickDrop inbox.
6.  User copies, downloads, opens, or deletes it.
7.  Optional expiry policy cleans up old transfer items.

### 6.4 Phone-to-laptop synchronization

1.  Both devices join the same Wi-Fi network or hotspot.
2.  Phone discovers or connects to the laptop sync service.
3.  Devices authenticate.
4.  Each device exchanges pending changes and synchronization metadata.
5.  Laptop receives new captures and files.
6.  Eligible records enter the processing queue.
7.  Laptop returns processed results and updates.
8.  Phone receives changes on the next synchronization.
9.  Conflicts are surfaced or resolved using documented rules.

Synchronization must not require internet connectivity. Both devices
should remain usable when disconnected.

### 6.5 External data import

1.  User opens Sources / Integrations.
2.  User chooses a service.
3.  LifeOS explains the requested permissions.
4.  User authorizes access through the provider's supported flow.
5.  LifeOS retrieves permitted data.
6.  Imported records retain source IDs, URLs, collection context, and
    timestamps where available.
7.  User can inspect imported records and their origins.
8.  Later synchronization updates supported fields according to the
    integration's policy.
9.  Disconnecting stops future retrieval and offers clear choices for
    retaining or deleting imported copies.

### 6.6 Personal Vault and context export

1.  User records education, skills, projects, achievements, experience,
    research, goals, or reflections.
2.  Records can link to evidence such as documents, project notes,
    repositories, or source URLs.
3.  User marks verification status where appropriate.
4.  User selects records for a context pack.
5.  LifeOS exports structured JSON and optionally readable Markdown or
    resume-oriented data.
6.  Export preserves source and relationship information.

------------------------------------------------------------------------

## 7. Data model

The following is a conceptual model. Exact database tables and field
types will be finalized during implementation.

### 7.1 Core entities

  -----------------------------------------------------------------------
  Entity                  Purpose                 Representative fields
  ----------------------- ----------------------- -----------------------
  `Record`                Common identity and     ID, type, title,
                          metadata for a LifeOS   created_at, updated_at,
                          item                    status

  `Note`                  Raw and structured note Record ID, raw_text,
                          content                 note_type,
                                                  structured_data

  `Task`                  Actionable item         Record ID, due_at,
                                                  priority,
                                                  completion_status

  `Checklist`             Collection of checklist Record ID,
                          items                   recurrence_rule, title

  `ChecklistItem`         Individual checklist    Checklist ID, text,
                          entry                   position, completion

  `ChecklistOccurrence`   One scheduled instance  Checklist ID,
                          of a recurring          scheduled_at,
                          checklist               completion_state

  `Event`                 Calendar event          Record ID, start_at,
                                                  end_at, timezone,
                                                  event_type

  `Project`               Project grouping and    Record ID, description,
                          context                 status

  `VaultEntry`            Long-term personal      Record ID, category,
                          record                  date_range,
                                                  verification_status

  `Tag`                   User-defined            ID, name
                          classification          

  `Relation`              Link between records    source_record_id,
                                                  target_record_id,
                                                  relation_type

  `Attachment`            File or media reference ID, storage_path, MIME
                                                  type, checksum

  `Source`                Origin of information   source_type, service,
                                                  source_item_id, URL,
                                                  collection

  `ImportJob`             External import/sync    source_id, status,
                          history                 timestamps, error

  `Capture`               Original text or speech raw_content,
                          capture                 capture_method, device,
                                                  captured_at

  `ProcessingJob`         Laptop-side processing  capture_id, job_type,
                          task                    status, result,
                                                  model/version

  `SyncChange`            Change-log entry for    entity_id, operation,
                          synchronization         revision, device_id

  `QuickDropItem`         Cross-device transfer   item_type, content/file
                          item                    reference, sender,
                                                  timestamps
  -----------------------------------------------------------------------

### 7.2 Common record metadata

Where appropriate, records should support:

-   Stable unique ID.
-   Record type.
-   Created and updated timestamps.
-   Original raw content.
-   Structured fields.
-   Tags.
-   Attachments.
-   Relationships to other records.
-   Source/provenance reference.
-   Capture method.
-   Processing status.
-   Verification status.
-   Deletion/archive state.
-   Revision or synchronization metadata.

### 7.3 Relationships

Examples:

-   An event belongs to or relates to a project.
-   A task relates to a project and a note.
-   A song note belongs to a music collection.
-   A Personal Vault achievement is supported by a project or document.
-   A YouTube video belongs to an imported playlist.
-   A record is derived from a capture.
-   An imported record points to its original service item.
-   A processing job proposes structured fields for a capture.

Relations should be explicit records or otherwise represented in a way
that supports multiple relationship types and portable export.

### 7.4 Provenance and derived data

The system must distinguish:

-   User-entered original information.
-   Imported source information.
-   Machine-transcribed information.
-   Deterministically extracted fields.
-   ML predictions.
-   LLM-generated suggestions.
-   User-confirmed structured data.

A derived field should, where practical, retain the processing
method/model version and confirmation state. A model-generated
suggestion must not be presented as a verified fact merely because it
was generated successfully.

------------------------------------------------------------------------

## 8. Technical architecture

### 8.1 Selected direction

The current preferred architecture is:

-   **Client applications:** Flutter and Dart for Android and Windows.
-   **Local persistence:** SQLite, accessed through Drift in Flutter.
-   **Laptop service:** Python FastAPI.
-   **Laptop database:** SQLite initially.
-   **Synchronization:** REST API over local Wi-Fi/hotspot, with change
    tracking.
-   **Speech-to-text:** Offline model/runtime on Android, selected after
    benchmarking.
-   **Laptop intelligence:** Python-based deterministic processing and
    task-specific ML; optional local LLM runtime such as Ollama or
    llama.cpp.
-   **Data exchange:** Versioned JSON format with attachment packaging.
-   **Packaging:** Windows desktop app plus bundled backend service.

The architecture should remain a modular monolith initially.
Microservices are unnecessary for the first product version.

### 8.2 High-level architecture

``` text
                 ANDROID PHONE
        +-----------------------------+
        | Flutter Mobile Application  |
        | - Capture / Notes           |
        | - Voice recording + STT     |
        | - Calendar / Tasks          |
        | - QuickDrop                 |
        | - Local SQLite (Drift)      |
        +--------------+--------------+
                       |
              Local Wi-Fi / Hotspot
                       |
                       v
                 WINDOWS LAPTOP
        +-----------------------------+
        | Flutter Desktop Application|
        | - Full LifeOS interface     |
        | - Review / Processing UI    |
        +--------------+--------------+
                       |
                Local REST API
                       |
                       v
        +-----------------------------+
        | FastAPI Backend             |
        | - Sync                      |
        | - QuickDrop                 |
        | - Processing queue          |
        | - Integrations              |
        | - Import/export             |
        +--------------+--------------+
                       |
             +---------+----------+
             |                    |
             v                    v
        +------------+     +------------------+
        | SQLite     |     | Local Processing |
        | Laptop DB  |     | Rules / ML / LLM |
        +------------+     +------------------+
```

### 8.3 Mobile application

Responsibilities:

-   Capture text and voice.
-   Run offline speech-to-text.
-   Store data locally.
-   Display notes, tasks, checklists, calendar, and Personal Vault.
-   Send and receive QuickDrop items.
-   Synchronize with the laptop.
-   Display processing results and confirmation interfaces.
-   Work without the laptop or internet.

The mobile application should not depend on a continuously running large
model.

### 8.4 Windows desktop application and backend

Responsibilities:

-   Provide the full desktop user interface.
-   Host the local FastAPI service.
-   Store the laptop-side database.
-   Receive synchronization changes.
-   Process queued captures.
-   Run local ML/LLM tasks when enabled.
-   Manage integrations and external API access.
-   Handle export, import, backup, and restore.
-   Serve QuickDrop transfers.

The desktop UI and backend should be separate processes with a clearly
defined API. The Flutter desktop application can launch the bundled
backend, check its health endpoint, and communicate with it through
localhost.

### 8.5 Local synchronization

The laptop acts as the primary processing host and normally hosts the
local sync API. The phone retains its own local database and must remain
functional when the laptop is offline.

Suggested synchronization approach:

-   Stable IDs generated independently of device.
-   Per-record revisions or version numbers.
-   A change log or outbox on each device.
-   Incremental synchronization rather than full-database replacement.
-   Acknowledgment of changes received by the other device.
-   Idempotent application of changes.
-   Attachment transfer separated from metadata synchronization.
-   Conflict detection and visible conflict resolution for important
    concurrent edits.

A static laptop hotspot address may be used initially. Later, local
discovery through mDNS or a similar mechanism can reduce manual
configuration.

**Conflict policy is not yet finalized.** Last-write-wins alone should
not be assumed safe for every record. The implementation should preserve
enough revision/history information to detect conflicts and avoid silent
data loss.

### 8.6 Local API examples

Potential internal endpoints:

``` text
GET    /api/health
POST   /api/sync/push
GET    /api/sync/pull
POST   /api/drop/text
POST   /api/drop/file
GET    /api/drop/items
GET    /api/drop/{id}/download
DELETE /api/drop/{id}
GET    /api/processing/jobs
POST   /api/processing/jobs/{id}/retry
GET    /api/integrations
POST   /api/integrations/{provider}/sync
GET    /api/export
POST   /api/import
```

The final endpoint contracts, authentication scheme, pagination, error
model, and API versioning must be specified during implementation.

### 8.7 Laptop packaging and installation

Proposed Windows packaging:

1.  Flutter builds the Windows desktop application.
2.  FastAPI backend is packaged as a separate executable using
    PyInstaller.
3.  The installer places both application components in the installation
    directory.
4.  The Flutter application launches the backend process.
5.  The desktop application checks backend health before enabling
    backend-dependent features.
6.  Persistent databases, attachments, logs, and configuration are
    stored in a user data directory, not inside the installation
    directory.
7.  The installer may be created using Inno Setup or WiX.

Updating or uninstalling the application must not silently delete user
data. Data removal should be an explicit operation with clear warnings.

### 8.8 Modular backend structure

Suggested logical modules:

``` text
lifeos/
  clients/
    mobile/
    desktop/
  backend/
    api/
    core/
    database/
    sync/
    capture/
    speech/
    processing/
    intelligence/
    notes/
    tasks/
    calendar/
    vault/
    quickdrop/
    integrations/
      spotify/
      youtube/
      google_drive/
      github/
      calendar_providers/
    search/
    export_import/
    security/
  shared/
    schemas/
    contracts/
  docs/
  tests/
```

This is a proposed logical layout, not a requirement to create every
module as a separate deployable service.

------------------------------------------------------------------------

## 9. Non-functional requirements

### 9.1 Offline capability

-   Core capture, browsing, editing, and local search should work
    offline.
-   Speech-to-text should work offline in English using the selected
    local model.
-   Phone-to-laptop synchronization should work without internet.
-   External integrations naturally require network access to their
    providers.
-   AI/ML features should be optional and should not block core
    operations.

### 9.2 Reliability and data integrity

-   A successful local save must not depend on network availability.
-   Synchronization must be retryable.
-   Failed processing must not discard raw captures.
-   Imports should avoid creating duplicates where stable source IDs are
    available.
-   Export and restore must validate archive/schema versions.
-   Destructive actions should require clear user intent.
-   Backups should be restorable, not merely downloadable.

### 9.3 Performance

-   Quick capture should feel immediate.
-   Calendar and common lists should load without waiting for AI
    processing.
-   Background synchronization and processing should not make the UI
    unresponsive.
-   Speech-to-text performance must be measured on the target phone.
-   Laptop model selection must account for 4 GB GPU VRAM and available
    system memory.
-   Large file imports and attachments should be handled without loading
    entire files into memory unnecessarily.

### 9.4 Privacy and security

-   Personal data should be stored locally by default.
-   No external AI API should receive personal data unless the user
    explicitly enables such a workflow.
-   OAuth tokens and API credentials must be stored securely.
-   Local network endpoints must not be exposed indiscriminately to
    untrusted networks.
-   The sync service should use device authentication and protected
    sessions.
-   File uploads must be validated and constrained.
-   Logs should avoid recording sensitive content unnecessarily.
-   Integration permissions should be limited to the data required.
-   Disconnecting a service must stop future access.
-   Export files may contain sensitive personal data and should be
    handled accordingly.

### 9.5 Maintainability and extensibility

-   Integrations should be modular.
-   Note types and renderers should be extensible.
-   Data schemas should be versioned.
-   Backend modules should have clear responsibilities.
-   The system should not tie personal data to a specific AI provider or
    model.
-   APIs between clients and backend should be versioned and documented.

### 9.6 Portability

-   The user must be able to export personal data in a documented
    format.
-   Attachments should be included or referenced clearly.
-   Stable IDs and relationships should survive export/import.
-   A future client should be able to read the exported data without
    needing the original LifeOS installation.

------------------------------------------------------------------------

## 10. Permissions, failure handling, and edge cases

### 10.1 Speech and extraction

-   Microphone permission denied: offer manual text capture.
-   No speech model installed: explain that offline transcription is
    unavailable until the model is installed.
-   Poor transcription: allow transcript correction.
-   Ambiguous date/time: require review; do not silently select an
    arbitrary date.
-   Laptop unavailable: retain the transcript and mark it pending.
-   Processing failure: retain raw input and offer retry.

### 10.2 Synchronization

-   Laptop not discoverable: allow retry and manual connection
    configuration.
-   Network changes during sync: retain unsent changes and resume later.
-   Duplicate delivery: use stable IDs and idempotent processing.
-   Concurrent edits: detect and surface conflicts.
-   Partial attachment transfer: retain transfer state and retry.
-   Device removed/reinstalled: provide a documented re-pairing and
    recovery procedure.

### 10.3 Integrations

-   Authorization revoked: mark the integration disconnected or
    requiring reauthorization.
-   API rate limit: back off and retry according to provider guidance.
-   API unavailable: preserve existing imported data and report sync
    failure.
-   Source item deleted: define whether LifeOS marks it unavailable,
    archives it, or deletes the local copy; this policy remains to be
    decided.
-   Provider changes: isolate provider-specific code in the connector
    module.
-   Unsupported/private content: explain the limitation rather than
    implying a complete import.

------------------------------------------------------------------------

## 11. Testing and acceptance criteria

### 11.1 Core capture

-   A user can save raw text on the phone without internet.
-   The saved text remains available after closing and reopening the
    app.
-   A user can edit the text and its metadata.
-   A record can exist without a category.

### 11.2 Calendar

-   A user can manually create and edit an event.
-   An event appears on the correct date and time in the calendar.
-   An event can link to a note or project.
-   Speech-derived events are not committed until the user confirms
    them.
-   Relative dates are resolved against the correct local date and time
    zone.

### 11.3 Speech-to-text

-   English speech can be transcribed with no internet connection after
    model installation.
-   The transcript is retained as raw capture data.
-   The user can edit the transcript.
-   Transcription failure does not lose the recording or capture
    metadata.
-   Quality and resource use are benchmarked on the target phone.

### 11.4 Synchronization and QuickDrop

-   Phone and laptop can exchange changes over a hotspot with internet
    disabled.
-   Both devices remain usable when disconnected.
-   QuickDrop can transfer text, code, and files.
-   Repeated synchronization does not create duplicate records.
-   Failed transfers can be retried.
-   Concurrent edits are not silently discarded.

### 11.5 Processing

-   A captured item can be queued for laptop-side processing.
-   Processing status is visible.
-   Processing failure preserves the original capture.
-   Extracted fields can be reviewed and corrected.
-   AI/ML can be disabled without breaking core application functions.

### 11.6 Integrations and provenance

-   A connected integration displays its connection and sync status.
-   Imported items retain source metadata where provided by the service.
-   The user can open the original source when a valid URL/deep link
    exists.
-   Disconnecting an integration prevents further synchronization.
-   API limitations and unavailable collections are reported accurately.

### 11.7 Export and restore

-   A full export contains the supported records and relationships.
-   The export identifies its schema version.
-   A valid export can be restored.
-   Invalid or unsupported archives fail safely with a useful error.
-   Exported data can be inspected independently of the LifeOS
    application.

------------------------------------------------------------------------

## 12. Delivery plan and implementation priorities

The following phases are a proposed order based on the dependencies
discussed. They are not fixed calendar deadlines.

### Phase 1 --- Foundation

-   Flutter Android and Windows applications.
-   Shared data contracts.
-   SQLite/Drift local persistence.
-   Laptop FastAPI service and SQLite database.
-   Device pairing and local-network synchronization.
-   QuickDrop for text, code, and files.
-   Basic backup/export.

**Outcome:** Two usable clients with reliable local data and
device-to-device transfer.

### Phase 2 --- Personal information core

-   Notes and raw capture.
-   Typed note renderers.
-   Tasks and checklists.
-   Calendar and event management.
-   Record relationships and tags.
-   Personal Vault foundation.
-   Search and source metadata model.

**Outcome:** A useful PIMS before AI is introduced.

### Phase 3 --- Voice capture and event extraction

-   Offline English speech-to-text on Android.
-   Transcript editing and persistence.
-   Sync of transcripts to laptop.
-   Date/time and event extraction.
-   Event review and confirmation.
-   Linking to notes and projects.

**Outcome:** A low-friction voice-to-calendar workflow.

### Phase 4 --- Laptop-side processing

-   Processing queue and status model.
-   Deterministic parsers.
-   Task-specific ML.
-   Optional local LLM integration.
-   Review and correction UI.
-   Processing logs and retry handling.

**Outcome:** Laptop-assisted organization without making AI mandatory.

### Phase 5 --- External integrations

Prioritize integrations based on usefulness, API access, and
implementation effort. Candidate order can be evaluated between Spotify,
YouTube, Google Drive, GitHub, and calendar providers.

-   OAuth and secure credential storage.
-   Integration Manager.
-   Import history and provenance.
-   Manual synchronization.
-   Scheduled synchronization where supported.

**Outcome:** LifeOS begins consolidating information from external
services.

### Phase 6 --- Advanced retrieval and convenience

-   Android widget.
-   Windows desktop/widget surface.
-   Advanced search and filters.
-   Optional semantic search.
-   Context packs and resume-oriented exports.
-   More integrations and import formats.

**Outcome:** A more convenient long-term personal information
environment.

------------------------------------------------------------------------

## 13. Decisions already established

The following reflect the current direction discussed:

1.  The product is a personal information management system, not merely
    a notes app.
2.  AI is optional and must not be a dependency for core functionality.
3.  The phone is primarily for capture, local access, and lightweight
    processing.
4.  The laptop is the preferred host for heavier ML/LLM processing.
5.  Offline English speech-to-text on the phone is a high-priority
    feature.
6.  The user must be able to capture information through either speech
    or manual text.
7.  Captured information can be queued for laptop-side processing after
    synchronization.
8.  Extracted calendar events must be reviewable and confirmed before
    creation.
9.  Events should be linkable to notes, projects, and other entities.
10. Phone and laptop should synchronize over a local network/hotspot
    without requiring internet.
11. Flutter is preferred for the primary mobile and desktop clients.
12. SQLite/Drift and a laptop-hosted FastAPI service are the current
    preferred technical direction.
13. QuickDrop should transfer text, code, and files between devices.
14. Notes should support specialized renderers while preserving raw
    content.
15. The system should support a Personal Vault for long-term personal
    information.
16. External integrations should be modular and preserve source
    attribution.
17. Spotify and YouTube are desired integration candidates; Google Drive
    and GitHub are also candidates.
18. The system should provide a portable, versioned JSON export.
19. The system should preserve the origin of imported, captured, and
    derived information.
20. Core functionality should continue when the laptop, internet, or AI
    processing is unavailable.

------------------------------------------------------------------------

## 14. Open decisions requiring design or validation

These topics have not yet been finalized and should not be treated as
settled implementation requirements.

### 14.1 Product and UX

-   Final product name and visual identity.
-   Final mobile navigation structure and desktop layout.
-   Whether the home screen prioritizes capture, today's agenda, or a
    configurable dashboard.
-   Exact Android widget contents and Windows widget implementation.
-   Whether the user can define custom note types and fields in the
    first release.

### 14.2 Speech-to-text

-   Whisper.cpp, Vosk, Android on-device recognition, or another offline
    engine.
-   Whether audio recordings are retained by default or only
    transcripts.
-   Whether transcription runs immediately or can be deferred to
    conserve battery.
-   Exact handling of multiple languages and mixed-language speech.

### 14.3 Synchronization

-   Final pairing and authentication design.
-   Automatic discovery versus manual laptop address configuration.
-   Conflict-resolution policy.
-   Whether the laptop database is the primary canonical database or
    both device databases are equal peers.
-   Whether sync is automatic on network detection, user-triggered, or
    configurable.

### 14.4 Data and export

-   Final `.lifeos` archive layout.
-   Exact JSON schema and migration strategy.
-   Attachment storage and backup policy.
-   Merge semantics for imports and restore.
-   Deletion, archive, and retention rules.

### 14.5 Intelligence

-   Which tasks receive deterministic parsers versus task-specific ML.
-   Which local LLM runtime and model are appropriate for the laptop.
-   Whether semantic search is worth the storage and processing
    overhead.
-   How confidence and uncertainty should be represented.
-   Which operations may be automatically applied and which always
    require confirmation.

### 14.6 Integrations

-   Which integration should be implemented first.
-   Exact OAuth scopes and provider verification requirements.
-   How often each service should synchronize.
-   Whether imported records are snapshots or continuously synchronized
    copies.
-   How deletions and changes at the source should affect LifeOS
    records.
-   Which YouTube collections are accessible through the authorized API
    for the user's account.

### 14.7 Security and notifications

-   Local network authentication and device revocation.
-   Encryption at rest and backup encryption requirements.
-   Notification and reminder behavior across Android and Windows.
-   File upload limits and QuickDrop expiry defaults.

------------------------------------------------------------------------

## 15. Risks and mitigations

  -----------------------------------------------------------------------
  Risk                    Potential impact        Mitigation
  ----------------------- ----------------------- -----------------------
  Third-party API         Some desired data       Use official APIs, test
  restrictions            cannot be imported      access early, support
                                                  user exports and manual
                                                  imports.

  Phone resource          Slow transcription or   Benchmark lightweight
  limitations             battery drain           offline models and make
                                                  transcription behavior
                                                  configurable.

  Laptop GPU memory       Some local models may   Use quantized/smaller
  constraints             not fit                 models, CPU fallback,
                                                  and task-specific
                                                  models.

  Sync conflicts          Lost or inconsistent    Stable IDs, revisions,
                          data                    change logs, conflict
                                                  detection, and
                                                  recoverable history.

  Overly broad initial    Delayed delivery and    Build the PIMS core
  scope                   difficult debugging     before adding many
                                                  integrations and AI
                                                  features.

  Incorrect extraction    Wrong event dates, task Preserve raw input and
                          details, or             require review for
                          classifications         consequential changes.

  Provider API changes    Integrations stop       Isolate connectors and
                          working                 version integration
                                                  logic.

  Data lock-in            Personal data becomes   Versioned JSON export,
                          difficult to reuse      documented schema,
                                                  stable IDs, and
                                                  attachment export.

  Sensitive data exposure Privacy compromise      Local-first defaults,
                                                  scoped permissions,
                                                  secure credentials, and
                                                  protected LAN access.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 16. Glossary

-   **PIMS:** Personal Information Management System.
-   **LifeOS record:** A structured item stored by LifeOS.
-   **Raw capture:** Original text, transcript, or imported content
    before derived processing.
-   **Renderer:** A user interface tailored to a record type, such as a
    chord sheet or checklist.
-   **Personal Vault:** Long-lived personal records such as education,
    skills, achievements, projects, and experience.
-   **QuickDrop:** Temporary or semi-temporary cross-device transfer
    area for text, code, and files.
-   **Provenance:** Information describing the origin and history of a
    record.
-   **Processing queue:** Laptop-side queue of captures awaiting
    extraction or classification.
-   **Local-first:** Core data and functionality remain available
    locally without requiring cloud services.
-   **Integration:** A connector to an external service or data source.
-   **Context pack:** A selected, portable collection of personal
    information for reuse in another workflow or AI tool.

------------------------------------------------------------------------

## 17. Closing product definition

LifeOS is intended to become a reliable, local-first personal
information hub. It should make capturing information effortless,
organize that information into useful forms, connect related records,
and preserve the origin of every imported or derived item.

The phone provides convenient capture and access. The Windows laptop
provides the larger workspace, synchronization host, and optional
processing environment. External APIs expand the system's reach, while a
portable data format ensures that the user's information remains
accessible outside LifeOS.

The most important product constraint is that **the user's information
must remain useful and under the user's control even when AI, internet
access, external services, or one of the devices is unavailable.**
