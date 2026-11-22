## Notice
For the new statistics user flow we have many decisions to make, some of them interconnected. Having a plan could help us to avoiding nuances. 

## What the code already gives us
- ScheduleImporter.import (model/event/ScheduleImporter.kt:43) parses the file and saves the events in one step. There is no point where the user could confirm subjects.
- Subjects exist only as a side-effect catalog at users/{uid}/meta/subjects. It is written on every event save (EventsRepositoryFirestore.kt:126, :223-225), and its key normaliser is SubjectCatalogFirestoreMapper.key (SubjectCatalogFirestoreMapper.kt:11).
- PersonalEvent says it describes planned time, not actual study time or feedback (PersonalEvent.kt:11-12). Feedback therefore belongs in its own repository, as your plan says.
- Task completion already exists on personal events: EventTask.completedAt (EventTask.kt:14) and updateEventTasks (EventsRepository.kt:82). GroupSession has no tasks (GroupSession.kt:21).
- Break length and frequency already exist in UserPreferences (UserPreferences.kt:44-45) and are readable through PreferencesRepository.getPreferences (PreferencesRepository.kt:15).
- DashboardViewModel only observes today's sessions (DashboardViewModel.kt:147), and DashboardUiState has no "current session" (:39-44).
- DashboardStats holds preformatted strings (DashboardContent.kt:70), so it is a placeholder, not a domain model.

## Data/Feedback collection: the starting point

**Decisions**:
- Which session types are tracked. Individual and group STUDY_SESSION only, or also EXERCISE_SESSION, LAB, EXAM (EventType.kt:11)? Suggestion: start with STUDY_SESSION only.
- Which scores to collect. Whether confidence and difficulty merge, and the final field list (confidence, difficulty, priority, each 1-10). I'd keep confidence and priority only. This blocks the score fields and the score dialog.
- Subjects that appear outside an import (manual form, later imports). Ask for subjects not seen before?
- Weekly prompt to update scores: yes or no, and how it is delivered. (Probably no)
- Group-session task counts. GroupSession has no checklist. Either skip task counts for group sessions (suggested) or add tasks to them.
- Where the completed/total task counts live. Suggestion: derive them from PersonalEvent.tasks and not store them in feedback, so there is one source of truth.
- **Minor-**Unit and granularity of recorded study time. Total seconds per session or intervals. It depends on R1 below.

**Frontend:**
- - A dialog shown after the user picks a calendar file. It lists the detected subjects as checkboxes, all pre-selected, with Confirm and Cancel. It is wired into the import flow (ScheduleImportLauncher.kt, ScheduleImportViewModel.kt). 
- Have a dialog/column for setting confidence/difficult/priority levels for subjects. Blocked by the subject confirmation at calendar import. Suggestion: let it be on the Preferences screen.  

**Backend:**
- New TrackedSubjectsRepository. It stores which subjects the user tracks, keyed by the normalised subject key, at users/{uid}/meta/trackedSubjects. It follows the existing interface, Firestore, in-memory and provider pattern. I'd keep it separate from the catalog document because the catalog is rewritten by every event save and mixing user-set flags in would risk conflicts. Its record is designed so score fields can be added later (C2).
- New SessionFeedbackRepository. It stores eventId, subject and studied time per user, at users/{uid}/feedback/{eventId}. Saving with the same ID replaces the record, like saveEvent, so retries are safe.
- Refactor ScheduleImporter. Split import (ScheduleImporter.kt:43) into a parse step that returns events plus the distinct subjects, and a commit step that saves the events and the tracked subjects.
- Refactor ScheduleImportViewModel. Add an AwaitingSubjectConfirmation(subjects) state next to ScheduleImportState.Success (ScheduleImportViewModel.kt:32). Change importSchedule (:52) to stop at that state and add confirm and cancel.
- Update firestore.rules for the two new paths.

## Rendering of current session on the Dashboard

**Decisions**: 
- How the user sets effective study time. Start/stop toggle, +/- stepper, or a confirm-at-end prompt? Whichever is chosen must derive elapsed time from stored timestamps, not an in-memory counter, so it survives the app being closed.
- How progress is shown. One ring for the session and one for the break, or a single ring that switches mode.
- Which event counts as "current". What happens with overlapping events.
- Tick rate of the progress display (every second or every minute).

**Frontend:**
- The current session card with components mentioned above. 

**Backend:**
- Break schedule calculator. A pure function that turns session start, session end and the user's break frequency and length into work and break segments, and says which one is active at a given time.
- Preferences retrieval. PreferencesRepository.getPreferences already exists (PreferencesRepository.kt:15). DashboardViewModel (:56) needs it injected.
- Storing studied time. Saving effective time goes through SessionFeedbackRepository from section 1.
- Event retrieval. Event retrieval is already in place via GetUserScheduleUseCase (GetUserScheduleUseCase.kt:53).

## Rendering of statistics on the Dashboard

**Decisions**:
- Separate statistics screen opened from the card, or the graph directly on the Dashboard?
- Definition of "study time". Recorded time, planned time, or recorded with planned as a fallback when nothing was recorded? (What should be done if session was never started?)
- Definition of "focus duration". Perhaps just the recorded time, judging from when the user triggers the toggle?
- Time window for the stats (week, month, all time).

**Frontend:**
- Fully functional stats card. With a more detailed graph. Decisions to be made. 

**Backend:**
- No new repository. Stats read from EventsRepository and SessionFeedbackRepository.

## Analyzing user data

**Decisions**:
- Which model to use.
- Where the call runs. An API key shipped in the APK can be extracted, so the call should go through a backend (for example a Cloud Function that holds the key).
- When analysis runs (on demand, nightly, after N sessions) and how long results are kept.

**Frontend:**
- Probably nothing. 

**Backend:**
- API key, how to create calls and repo for storing results. 

## Proposal of new sessions
**Currently in place:** nothing

**Decisions**:
- Where proposed sessions are rendered. On the calendar with a distinct style, or in a separate list?
- Where proposals are stored. I'd keep them out of PersonalEvent, because they would otherwise show up in the calendar and in statistics. That means a separate model and repository.
- How a proposal is accepted. Probably by converting it into a PersonalEvent. Also whether it can be dismissed.

**Frontend:**
- To be decided. 

**Backend:**
- Connected to the analytics backend. Retrieve the user's preferred study session duration, break length and frequency from preferences repository. 
- Everything else waiting on decisions. 
