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

**Decisions made**:
- Which session types are tracked: **Let the users select among all individual session types on the preferences screen. The default choices are every type except exam and others. Group sessions are not tracked.**
- Which scores to collect: **A user-set priority score.**
- Event created for subject that hasn't been seen: **Prompt the user to track it or not**
- Subject added to tracked subject list, no events exist yet: **Make subject picker check the tracked subject repository also**
- How to update scores: **On the preferences screen (design available on Figma)**
- How to record task completion state: **Store a snapshot containing task names as strings and time at which task was completed**

**Frontend:**
- Have a column for tracking/untracking subjects and setting priority levels on the preferences screen. 
- Have a column for tracking/untracking types of sessions. 

**Backend:**
- **[DONE]** New TrackedSubjectsRepository. It stores which subjects the user tracks, keyed by the normalised subject key, at users/{uid}/meta/trackedSubjects. It follows the existing interface, Firestore, in-memory and provider pattern. Its record contains score field for the priority level. 
- **[STARTED]** (outdated, now called StudyLogRepository) New SessionFeedbackRepository. It stores eventId, subject, eventType, studying intervals per user, at users/{uid}/feedback/{eventId}. Saving with the same ID replaces the record, like saveEvent, so retries are safe.
- Refactor ScheduleImporter. Split import (ScheduleImporter.kt:43) into a parse step that returns events plus the distinct subjects, and a commit step that saves the events and the tracked subjects.
- Refactor ScheduleImportViewModel. Add an AwaitingSubjectConfirmation(subjects) state next to ScheduleImportState.Success (ScheduleImportViewModel.kt:32). Change importSchedule (:52) to stop at that state and add confirm and cancel.
- Update firestore.rules for the two new paths.

## Rendering of current session on the Dashboard

**Decisions**: 
- How the user sets effective study time: **Possible to start early, end early and Toggle for focused/not, button for early start on the Your Day card and for early end on the Current Session Card**
- How progress is shown: **A single ring, different shades for focus time and break time. Color of ring is color coded per sessions type. **
- What happens with overlapping events: **Every event gets its own card. The event for which the subject priority is the highest is shown first by default. Swipe right to switch to the other cards. ** 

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
