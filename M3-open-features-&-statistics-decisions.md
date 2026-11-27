# M3 Open Features & Statistics Decisions

> **Last updated:** 2026-11-27  
> **Sources cross-checked:**
> - [PR #386](https://github.com/DidYouStudy/App/pull/386) `docs/statistics/decisions.md` (commit `8561af8`) + all 70 inline review comments, reactions & issue comments (through 2026-11-27 19:37 UTC)
> - Wiki [M3 Statistics flow plan](M3-Statistics-flow-plan) (last updated 2026-11-27 11:42 CET)
> - `main` codebase: `app/src/main/java/com/android/sample/model/studylog/StudyLog.kt#L10-L41` (from PR #407)
> - PO / Team resolutions provided on 2026-11-27

---

## Feature Categories Overview

| Category | What needs to be done | What the user can do once implemented |
|---|---|---|
| **1. User Data Collection** | Split schedule import to confirm tracked subjects; store priority (1–5) & global tracked event types; implement `StudyLogRepository` (`users/{uid}/studyLogs/{eventId}`) with typed timestamps, 50-item cap, 2h overshoot auto-close, and 500-char session comments. | Choose which subjects and event types to track, rate subject priority (1–5), track focus/break time on personal sessions, and leave editable written/dictated comments on past sessions. |
| **2. Statistics Backend & UI** | Compute actual focus time & percentage focus score (`actual / (planned - suggested breaks)`, capped at 100%) on the fly from `EventsRepository` + `StudyLogRepository`; build Dashboard stats & per-subject cards plus the Subject Detail screen with weekly rings. | View overall and per-subject study statistics on the dashboard, inspect weekly focus rings per course via selectable week chips, and compare actual vs. planned time on past events. |
| **3. Dashboard & Preferences UI** | Build the Current Session card (Figma single ring, countdown, Start/Pause with cooldown, End event confirmation, top-3 scrollable tasks, left/right swipeable overlapping cards with mutual exclusion), Your Day `Start now` (with warning popup), and Preferences tracking UI. | Start sessions early, track/pause focus time live with visual study/break rings, manage overlapping sessions cleanly, and customize tracked subjects, priorities, and event types in Preferences. |
| **4. AI-Generated Feedback** | Pick AI backend & model (open); build algorithmic preprocessing + on-demand LLM personal coach triggered from `EventDetailsScreen`, storing feedback + perceived difficulty for 1 year. *(Optional: output 2–3 suggested future sessions in the calendar.)* | Request personalized AI coaching feedback after at least one tracked session, see LLM-estimated perceived difficulty per subject, and *(if scoped)* visually accept/dismiss suggested next study sessions. |
| **5. Notifications (Optional M3)** | Add Android notification permission/channel, pure notification schedule calculator, and `AlarmManager`/`WorkManager` receiver hooked into event lifecycle (`Start now`, `End event`, edits). | Receive timely reminders 5 minutes before an event, when suggested breaks start/end, and at the planned end time to close the session before auto-close. |

### Category Dependencies

```mermaid
flowchart LR
  C1["1. User Data Collection\n(Tracked subjects, Types, StudyLog)"]
  C3["3. Dashboard & Preferences UI\n(Preferences, Current Session, Your Day)"]
  C2["2. Statistics Backend & UI\n(Focus %, Dashboard & Subject Details)"]
  C4["4. AI Feedback (On-Demand)\n(Algo Prep + LLM Coach + Difficulty)"]
  C4b["4b. Proposed Sessions (Optional)\n(2-3 Suggested Calendar Events)"]
  C5["5. Notifications (Optional M3)\n(Start -5m, Breaks, Planned End)"]

  C1 -->|"config & StudyLog API"| C3
  C1 -->|"events & study logs"| C2
  C3 -->|"recorded timestamps"| C2
  C2 -->|"aggregated stats & comments"| C4
  C4 -.->|"perceived difficulty & feedback"| C2
  C4 -.->|"optional follow-up"| C4b
  C1 -.->|"events & break prefs"| C5
  C3 -.->|"Start now / End event hooks"| C5
```

*Solid arrows = required dependencies. Dotted arrows = optional / feedback-loop connections.*

---

## Summary of `D1`–`D12` Status

| ID | Topic | Status | Summary |
|---|---|---|---|
| **D1** | Event types concerned | **Decided** | Personal events only; global row of event types on `PreferencesScreen` (all except `EXAM` and `OTHER` ticked by default); no study/exercise split. |
| **D2** | How studied time is entered | **Decided** | `Start tracking time` / `Pause tracking time` (with short cooldown) + `End event` (with confirmation dialog) + `Start now` on Your Day (with irreversible-change popup + "Never again"). |
| **D3** | Shape of a record | **Decided** | Stored at `users/{uid}/studyLogs/{eventId}` with typed/separated timestamps (`start`, `break`, `end break`, `end event`). Auto-closes **2h** after planned end time (+ planned-end notification if implemented). |
| **D4** | One ring or two | **Decided** | Single ring per card, color-coded by event type; full color = focus, dashed interior = breaks; matches Figma. |
| **D5** | Overlapping sessions | **Decided** | UI: highest-priority card first (arbitrary tie-break), left/right swipeable, top 3 tasks scrollable. Tracking: mutual exclusion (only one event actively tracked at a time), each event keeps its own study log keyed by `eventId`. |
| **D6** | Scores per subject | **Decided** | Priority only (**1–5**), no confidence, no manual difficulty (perceived difficulty comes from LLM feedback). |
| **D7** | Meaning of "study time" | **Decided** | Recorded focus time; dashboard card shows decreasing countdown from planned time; past tracked events show actual time next to planned time in `EventDetails`. |
| **D8** | Focus score | **Decided** | Percentage: `actual focus time / ideal focus time`, where `ideal focus time = planned duration - suggested break time`, capped at 100% (timestamps still reveal skipped/short/long breaks); unstarted tracked sessions = 0%; short sessions (< 1 focus period) subtract 0 breaks. |
| **D9** | Non-imported subjects | **Decided** | Popup on unseen subject; subject picker includes `TrackedSubjectsRepository` (at end of list); Preferences allows tracking/untracking anytime. |
| **D10** | Group sessions | **Decided** | Not tracked for now; keep `eventKind` for future additions. |
| **D11** | Study log schema & storage | **Decided** | `StudyLogRepository` at `users/{uid}/studyLogs/{eventId}`; typed timestamps (`start`, `break`, `end break`, `end event`); **50-item cap** (against malicious inputs) on study log tasks, event form tasks, and Preferences screen subjects; optional 500-char user comment; deleted events ignored in stats. |
| **D12** | Stats window & placement | **Decided** | Dashboard: current event card, Your Day card, stats card, and per-subject tracked cards (LLM perceived difficulty + avg focus duration). Clicking a subject card opens a subject detail screen with selectable week chips, rings per week, overall perceived difficulty, and AI feedback. |

> **Only remaining open decisions:** Sections **4.1** (AI backend architecture & Firebase plan) and **4.2** (AI model selection), plus final go/no-go on **4.4** (Proposed future sessions) and **5.1** (Notifications) based on the effort estimates at the end of this page.

---

## 1. User Data Collection

### 1.1 Tracked Subjects at Schedule Import & Repository
- **Status:** **Decided (ready for issues)**
- **Decision:** Split `ScheduleImporter.import` into parse (returns events + distinct subjects) and commit; add `AwaitingSubjectConfirmation(subjects)` to `ScheduleImportViewModel`. Store tracked subjects in `TrackedSubjectsRepository` at `users/{uid}/meta/trackedSubjects`, keyed by normalised subject key (separate from subject catalog). Update `firestore.rules`. *(Backend repo already marked `[DONE]` on Wiki.)*
- **Sources:** Wiki `M3-Statistics-flow-plan.md` L5–L6, L28, L30–L32.

### 1.2 Subjects Not Coming From an Import & Subject Picker (`D9`)
- **Status:** **Decided (ready for issues)**
- **Decision:**
  1. When an event is created for an unseen subject, prompt the user with a popup asking whether to track it.
  2. Update the event form's subject picker to also include subjects from `TrackedSubjectsRepository` (shown at the end of the scrollable list).
  3. Allow tracking/untracking subjects anytime on the Preferences screen.
- **Sources:** `decisions.md` v2 L90–L94; PR #386 comments L96 & L122 (`@MinnaMin31`); Wiki L18–L19, L24; PO confirmation (2026-11-27).

### 1.3 Which Event Types Are Tracked (`D1`)
- **Status:** **Decided (ready for issues)**
- **Decision:**
  - Only **personal events** count.
  - **Global selection on `PreferencesScreen`:** A row with the event types where everything except `EXAM` and `OTHER` (`STUDY_SESSION`, `COURSE`, `EXERCISE_SESSION`, `LAB`, `PROJECT`) is ticked by default, and the user can customize it anytime.
  - `STUDY_SESSION` and `EXERCISE_SESSION` are **not** separated in statistics (User Story #5 will be updated).
  - Every event gets a Current Session card; `Start now` and `End event` appear for **every** type; `Start tracking time` and `Pause tracking time` appear only for tracked subjects & types.
- **Sources:** `decisions.md` v2 L32–L39; Wiki L16, L25; PO decision (2026-11-27).

### 1.4 Group Sessions (`D10`)
- **Status:** **Decided (ready for issues)**
- **Decision:** Group sessions are **not tracked** for now (they have no tasks or explicit feedback). Keep `eventKind` for future additions since it is already used by other features.
- **Sources:** `decisions.md` v2 L96–L100; PR #386 comment L143 (`@Dratak99`); Wiki L16; PO decision (2026-11-27).

### 1.5 Subject Scores (`D6`)
- **Status:** **Decided (ready for issues)**
- **Decision:**
  - **Confidence is dropped.**
  - Collect only a user-set **priority level on a 1–5 scale**, editable on `PreferencesScreen` (Figma design) and stored in `TrackedSubjectsRepository`.
  - **Perceived difficulty** is **not** manually entered; it is an arbitrary score assigned by the **LLM** after requesting feedback from past sessions.
- **Sources:** `decisions.md` v2 L68–L70, L136; PR #386 comments L133 (`@mariaTip` 18:48Z, `@Dratak99` 19:34Z); Wiki L17, L20, L24, L28; PO decision (2026-11-27).

### 1.6 Study Log Schema, Time Recording & Early Start (`D3`, `D11`)
- **Status:** **Decided (ready for issues)**
- **Decision:**
  - **Repository & Firestore path:** `StudyLogRepository` at `users/{uid}/studyLogs/{eventId}` (renamed from `feedback`). *"Feedback"* is reserved exclusively for AI feedback; user session comments live in `StudyLog`.
  - **Typed timestamps:** Inside each event's study log (`users/{uid}/studyLogs/{eventId}`), store separated/typed timestamps distinguishing **`start`**, **`break`** (pause), **`end break`** (resume), and **`end event`**. This yields exact focus and break durations using only two buttons (`Start tracking time` / `Pause tracking time`). *(Note: update `app/src/main/java/com/android/sample/model/studylog/StudyLog.kt#L25` accordingly if its current `List<StudyInterval>` needs explicit event-type tags.)*
  - **Starting early (`Start now`):** Mutates the event's planned times via edit-event functions (shifting **both** start and end time to preserve original duration, per `@mariaTip` 18:41Z + `@Dratak99` `+1`). Trying to start early displays a **warning popup** about this irreversible behavior with options **OK** and **Never again**. `Start now` does **not** start focus tracking automatically; the user must still tap `Start tracking time`.
  - **Time overshoot & auto-close:** Final snapshot is ended by the user so time overshoot can be measured. Auto-close **2 hours** after planned end time, plus send a **notification at planned end time** reminding the user to end the session (if notifications are implemented).
  - **Task & subject limit:** Keep the **50-item cap** against malicious inputs — apply consistently to `StudyLogLimits`, the **event form tasks**, and **Preferences screen subjects**.
  - **Deleted events:** Ignore their study logs in statistics (keep in storage).
- **Sources:** `decisions.md` v2 L44–L45, L49–L51, L102–L104, L134, L139–L140; PR #386 comments (`@mariaTip` 18:21Z, 18:41Z + `@Dratak99` `+1`, 18:50Z; `@Dratak99` 19:37Z); `app/src/main/java/com/android/sample/model/studylog/StudyLog.kt#L10-L41`; Wiki L21, L29; PO decisions (2026-11-27).

### 1.7 Textual / Written User Comment on Sessions
- **Status:** **Decided (ready for issues)**
- **Decision:**
  - Triggered after a session ends (either when ending early via `End event` or as a text field on `EventDetails` when selecting a past personal event).
  - Popup text field limited to **500 characters**.
  - Must allow the **keyboard's microphone** for easier completion.
  - Visible and **editable** on `EventDetails` for past personal events.
  - Stored in `StudyLog.comment` (`app/src/main/java/com/android/sample/model/studylog/StudyLog.kt#L29`) and used for user statistics and AI analysis.
- **Sources:** `decisions.md` v2 L126; PR #386 issue comment (`@MinnaMin31`); `app/src/main/java/com/android/sample/model/studylog/StudyLog.kt#L29`; PO decision (2026-11-27).

---

## 2. Applied User Data to Form Statistics + UI Statistics

### 2.1 Statistics Backend Architecture
- **Status:** **Decided (ready for issue)**
- **Decision:** No new repository; compute statistics on the fly from `EventsRepository` and `StudyLogRepository` (`observeLogs(ownerId, from, to)`).
- **Sources:** `decisions.md` v2 L104; Wiki L61–L62.

### 2.2 Definition of "Study Time" & Display (`D7`)
- **Status:** **Decided (ready for issues)**
- **Decision:**
  - "Study time" = **recorded focus time**.
  - Dashboard Current Event card shows a **decreasing countdown from planned time**.
  - Once a tracked event is done, `EventDetails` displays **actual time next to planned time**.
  - Unstarted tracked sessions count as 0 / not done.
- **Sources:** `decisions.md` v2 L72–L78; Wiki L54; PO decision (2026-11-27).

### 2.3 Focus Score / Percentage Focus Duration (`D8`)
- **Status:** **Decided (ready for issues)**
- **Decision:**
  - Keep current implementation of planned time and suggest breaks after the configured focus interval (`breakFrequencyMinutes`).
  - Formula: `actual focus time / ideal focus time`, where `ideal focus time = planned duration (fully focused) - suggested break time` (so users taking suggested breaks are not penalized).
  - **Short-session edge case (`@mariaTip` 18:46Z):** Only subtract suggested breaks if they could have appeared naturally in the schedule (if event duration < 1 focus period, 0 breaks subtracted).
  - **Unstarted sessions:** Tracked sessions that were never started count as **0% focus time** and are included in the average.
  - **Cap at 100%:** If no breaks are taken and `actual > ideal`, cap the displayed focus percentage at **100%**, while preserving the typed timestamps so stats and LLM feedback can still detect skipped, shorter, or longer-than-suggested breaks.
- **Sources:** `decisions.md` v2 L80–L88, L135; PR #386 comments L114 (`@Dratak99`) & L132 (`@mariaTip` 18:46Z, `@Dratak99` 19:33Z); Wiki L55; PO decisions (2026-11-27).

### 2.4 Overlapping Sessions in Statistics Calculation (`D5` — backend)
- **Status:** **Decided (ready for issue)**
- **Decision:**
  - Each tracked event has its own dedicated study log at `users/{uid}/studyLogs/{eventId}` with separated/typed timestamps (`start`, `break`, `end break`, `end event`).
  - Mutual exclusion on tracking (`@mariaTip` 18:38Z + `@Dratak99` `+1`): clicking `Start tracking time` on one card disables tracking on other overlapping cards until paused or ended, so overlapping focus time does not occur.
- **Sources:** `decisions.md` v2 L133; PR #386 comment L130 (`@mariaTip` 18:38Z + `@Dratak99` `+1`); PO decisions (2026-11-27).

### 2.5 Statistics Placement, Windows & Course Detail Screen (`D12`)
- **Status:** **Decided (ready for issues)**
- **Decision:**
  - **Dashboard:** Shows Current Event card, Your Day card, Stats card, and **cards for each tracked subject** (each displaying a summary of **LLM perceived difficulty** and **average focus duration**).
  - **Subject / Course Detail Screen:** Clicking a tracked subject card (or via "See more") opens a dedicated screen for that course with **selectable week chips** showing **all rings for the selected week**, **overall perceived difficulty**, and **AI-generated feedback**.
- **Sources:** `decisions.md` v2 L106–L112; PR #386 comment L159 (`@Dratak99`); PO decisions (2026-11-27).

---

## 3. Dashboard UI Decisions

### 3.1 Current Session Card Visibility & Untracked Helper (`D1` — UI)
- **Status:** **Decided (ready for issue)**
- **Decision:** Every active event gets a Current Session card. For untracked subjects/types, **hide the tracking toggles** and display a helper message: `"Untracked course. Allow time tracking in preferences..."`. `Start now` and `End event` remain available for all event types.
- **Sources:** `decisions.md` v2 L37; PR #386 comment L60 (`@Dratak99`); PO decision (2026-11-27).

### 3.2 Session Controls & Card Designs (`D2`, `D3` — UI)
- **Status:** **Decided (ready for issues)**
- **Decision:**
  - Card designs ("Your Day", "Current Session", etc.) follow **Figma**.
  - **Current Session card:** Decreasing countdown from planned time + `Start tracking time` / `Pause tracking time` (with **short cooldown** to prevent spam) + `End event` (with confirmation dialog).
  - **"Your Day" card:** `Start now` button on personal events (triggers irreversible-change warning popup with `OK` / `Never again`; does not start tracking automatically).
- **Sources:** `decisions.md` v2 L41–L47, L58; PR #386 comments L66 & L76 (`@mariaTip`, `@Dratak99`); Wiki L37; PO decisions (2026-11-27).

### 3.3 Progress Ring & Break Schedule (`D4`)
- **Status:** **Decided (ready for issue)**
- **Decision:**
  - **Single ring** per Current Session card, color-coded per event type, matching **Figma**.
  - **Full color** = tracked focus periods; **dashed interior** = breaks.
  - Keep current planned-time implementation; suggested breaks alternate with study periods from `UserPreferences` (`breakFrequencyMinutes`, `breakLengthMinutes`) via a pure break-schedule calculator (inject `PreferencesRepository` into `DashboardViewModel`). During a suggested break, the ring restarts from the top and shows remaining break time; breaks are never mandatory.
- **Sources:** `decisions.md` v2 L53–L60; PR #386 comments L76 & L82 (`@mariaTip`); Wiki L9, L38, L45–L46; PO decisions (2026-11-27).

### 3.4 Overlapping Sessions & Tasks on Current Session Card (`D5` — UI)
- **Status:** **Decided (ready for issue)**
- **Decision:**
  - Every overlapping event gets its own card, ordered by highest subject priority first (**tie-breaking order is not important** — whatever order is fetched).
  - **Left/right swipeable** card carousel.
  - Show only the **top 3 tasks** in a scrollable list (`decisions.md` v2 L64).
  - Mutual exclusion on tracking buttons (`@mariaTip` 18:38Z): when one overlapping card is actively tracking, `Start tracking time` is unavailable on the other overlapping cards until paused or ended.
- **Sources:** `decisions.md` v2 L62–L66; PR #386 comments L88 (`@MinnaMin31`) & L130 (`@mariaTip` 18:38Z); Wiki L39; PO decision (2026-11-27).

### 3.5 Preferences Screen UI for Tracking & Scores
- **Status:** **Decided (ready for issue)**
- **Decision:** `PreferencesScreen` (matching Figma) includes:
  1. Subject tracking & priority level (**1–5**), with a **50-subject cap** against malicious inputs (`@Dratak99` 19:37Z).
  2. A global row of event types with everything except `EXAM` and `OTHER` ticked by default.
- **Sources:** `decisions.md` v2 L70; PR #386 comment L137 (`@Dratak99` 19:37Z); Wiki L20, L24–L25; PO decisions (2026-11-27).

---

## 4. AI Generated Feedback From Statistics

### 4.1 Backend Architecture & API Key Security
- **Status:** **Unclear / Open**
- **Decided:** No API key in the APK; calls go through a backend/proxy holding the key.
- **What is unclear:** Which option to adopt — **Firebase AI Logic (Gemini)** (Spark plan possible, Gemini-only) vs. **Cloud Functions for Firebase** (any provider, Blaze plan + TS/Python `functions/`) vs. **self-hosted open-source model**. Firebase billing plan (Spark vs. Blaze) is also undecided.
- **Sources:** `decisions.md` v2 L137; PR #386 comment L176 (`@jisteven-epfl` part 1/2, `@Dratak99`); Wiki L68, L75.

### 4.2 Model Selection
- **Status:** **Unclear / Open** *(coupled with 4.1)*
- **What is unclear:** Which model to use (Gemini free tier, Claude Haiku 5.5, DeepSeek Flash, Gemini Flash-Lite, or cycling free tiers). Gemini free-tier daily limits and auth verification still to check.
- **Sources:** `decisions.md` v2 L137; PR #386 comment L176 (`@jisteven-epfl` parts 1–2, `@Dratak99`); Wiki L67.

### 4.3 Habit Feedback Design (Pipeline, Consent, Cadence, UI)
- **Status:** **Decided (ready for issues once 4.1/4.2 are picked)**
- **Decision:**
  - **Pipeline:** **Algorithmic preprocessing + LLM as a personal coach** (processes aggregated stats, break compliance, and written session comments; outputs coaching feedback + subject **perceived difficulty**).
  - **Consent / Privacy:** Not an issue for now (app will not be commercialised).
  - **Trigger & Retention:** Generated **only on demand** via a new **"Ask review" / "Ask for AI feedback"** button in `EventDetailsScreen` (design on Figma). Available after **at least 1 tracked session**. Results are stored for **1 year**.
- **Sources:** `decisions.md` v2 L127, L137; PO decisions (2026-11-27).

### 4.4 Proposed Future Sessions (2–3 Suggested Next Study Sessions)
- **Status:** **Open / Scope decision pending (see Effort Estimates at end of page)**
- **Goal:** After AI feedback, the LLM outputs **2–3 suggested next study sessions** shown visually in the calendar (stored separately from `PersonalEvent`) and confirmed/dismissed by the user.
- **What is still unclear if we build it:** Time horizon covered (e.g., next 7 days), whether proposals expire automatically, and whether users can edit times before accepting.
- **Sources:** `decisions.md` v2 L138; Wiki L77–L90.

---

## 5. Other Decisions

### 5.1 Notifications for Sessions & Breaks (Task `#392`)
- **Status:** **Decided if lightweight for M3 (see Effort Estimates at end of page)**
- **Decision / Scope:**
  - Notify the user:
    1. **5 minutes before** an event starts;
    2. Whenever a **suggested break starts** (never mandatory);
    3. Whenever a **suggested break ends** and study time resumes (*"It's time to study again"*);
    4. At the **planned end of the event** (reminding the user to end the session before the 2h auto-close).
- **Sources:** `decisions.md` v2 L114–L122, L147; PR #386 comment L76 (`@mariaTip` 17:40Z); PO decisions (2026-11-27).

### 5.2 Rescheduling by Dragging & Alternative Non-Stats AI Features
- **Status:** **Dropped / Ignored**
- **Decision:** Ignore rescheduling by dragging, sentence-to-event AI creation, and group session suggestions.
- **Sources:** PO decision (2026-11-27).

### 5.3 Issue & Documentation Cleanup Actions (To Apply Later)
- **Status:** **Ready to apply**
- **Checklist:**
  1. **`#77` (Current session card):** Use `StudyLogRepository` (`#407` / `#381`) instead of `PersonalEvent.studyRecord`; implement decreasing countdown, `Start tracking time` / `Pause tracking time` (with short cooldown), `End event` (with confirmation dialog), `Start now` on Your Day (with irreversible-change popup + "Never again", shifting both start & end time), 2h overshoot auto-close, Figma ring (D4: full color focus, dashed breaks), untracked helper message, left/right swipeable overlapping cards (highest priority first, arbitrary tie-break, top 3 tasks scrollable, mutual exclusion on tracking). Fix size mismatch (480 vs. 120).
  2. **`#76` (Statistics backend):** Personal events only; D7 (actual focus time) & D8 (`actual / (planned - suggested breaks)`, capped at 100%, unstarted = 0%, short sessions subtract 0 breaks); ignore deleted events; respect global tracked event types (D1).
  3. **`#75` & `#373` (Dashboard stats cards) & `#372` (Statistics screen):** Deduplicate `#75`/`#373`; add tracked subject cards (LLM perceived difficulty + avg focus duration) and clickable subject detail screen with selectable week chips, rings per week, overall perceived difficulty, and AI feedback (D12).
  4. **`#381` part 2 (`StudyLogRepository` Firestore storage):** Use path `users/{uid}/studyLogs/{eventId}`, separate/typed timestamps (`start`, `break`, `end break`, `end event`), keep `eventKind`, keep **50-item cap** (in `StudyLogLimits`, event form, and Preferences screen subjects), replace old codes (`C1, C5, C6, C7, R1`).
  5. **`#392` (Notifications):** Update for the 4 notification triggers (5 min before start, suggested break start, suggested break end, planned event end).
  6. **`#401` / `EventDetailsScreen`:** Add 500-char session comment popup/field (keyboard mic enabled, editable for past personal events), show actual time next to planned time, and add "Ask review" button (Figma) for on-demand AI feedback.
  7. **Preferences & Event form (`#378`, `#379`, `#380`):** Priority scale **1–5** (drop confidence); subject picker includes `TrackedSubjectsRepository` at end; unseen-subject tracking popup; global row of tracked event types (all except `EXAM`/`OTHER` ticked by default); **50-item cap** on event form tasks and Preferences screen subjects.
  8. **User Story #5 & Docs:** Update User Story #5 (no study/exercise split); sync PR #386 `decisions.md` and the Wiki (`StudyLogRepository` naming, path, and all decisions above).

---

## Effort Estimates

### A. Proposed Future Sessions (Section 4.4 — 2–3 LLM-Suggested Next Study Sessions)
*Assumes the shared AI backend/repository base from Sections 4.1 & 4.2 is already in place.*

| Component | Required Changes | Est. Time |
|---|---|---|
| **1. LLM prompt & structured JSON schema** | Extend AI feedback prompt/output to include `proposedSessions` (subject, type, start/end, optional tasks/rationale) using user's schedule + `UserPreferences` (preferred duration, break length/frequency). | **2–4 h** |
| **2. Model & Repository** | New `ProposedSession` model + `ProposedSessionsRepository` interface, Firestore impl (`users/{uid}/proposedSessions/{id}`), in-memory fake, `firestore.rules`, unit + emulator tests. *(Separate from `PersonalEvent` so unaccepted proposals never pollute stats.)* | **4–6 h** |
| **3. Calendar UI rendering** | Render `ProposedSession` items on the Calendar screen with a distinct visual style (e.g., dashed border / ghost card) alongside `PersonalEvent` & `GroupSession`. | **4–6 h** |
| **4. Visual confirmation / Accept & Dismiss flow** | Tap proposal → preview/edit dialog → **Accept** converts to `PersonalEvent` via `EventsRepository` and removes proposal; **Dismiss** deletes proposal. Add ViewModel + UI tests. | **3–5 h** |
| **5. Validation & edge cases** | Prevent past-date proposals, detect conflicts/overlaps with existing events, handle offline state gracefully. | **2–3 h** |
| **Total** | **2–3 PRs (1 Medium–Large Sprint task)** | **~15–24 h** |

### B. Notifications for Sessions & Breaks (Section 5.1 — Task `#392`)
*Currently no notification/alarm/WorkManager code exists on `main`.*

| Component | Required Changes | Est. Time |
|---|---|---|
| **1. Permissions & Notification Channel** | Add `POST_NOTIFICATIONS` (Android 13+ runtime request) + `NotificationChannel` setup in `Application`/Activity. | **1–2 h** |
| **2. Scheduler & Receiver** | Pure notification time calculator (event start − 5 min, break starts/ends from `UserPreferences`, planned event end) + `AlarmManager` (or `WorkManager`) scheduling/cancellation + `BroadcastReceiver` posting notifications. | **4–6 h** |
| **3. Lifecycle hooks** | Reschedule/cancel notifications when events are created, edited (`Start now` / `End event`), deleted, or preferences change; handle boot completed if needed. | **2–3 h** |
| **4. Unit tests** | Unit tests for the pure schedule calculator & scheduler interface (fake scheduler in ViewModel tests). | **2–3 h** |
| **Total** | **1 Small–Medium PR (lightweight enough for M3)** | **~9–14 h** |
