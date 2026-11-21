## Notice
For the new statistics user flow we have many decisions to make, some of them interconnected. Having a plan could help us to avoiding nuances. 

## Data/Feedback collection: the starting point
**Currently in place:** Nothing. 

**Decisions**:
- For which subjects to collect: confirm at calendar import. 
- Which sessions to collect: only individual & group study sessions (suggested)? Or also for lab/exam/other etc.?
- What to collect: confidence, difficulty and priority level in a scale 1-10, actual studying time (as recorded by Loïs). (*Perhaps confidence and difficulty is the same thing here, can only keep confidence?)
- Also: to collect the number of completed tasks v.s total tasks for a session. 
- How to collect: numeric scores for the subjects-possibility for user to modify at any point (perhaps prompt to update level every week?). Actual studying time-through setting on the current studying session card on the Dashboard. 

**Frontend:**
- Have the dialog that allows a user to confirm, at the import of the calendar, the set of subjects for which they want to record the statistics. 
- Have a dialog/column for setting confidence/difficult/priority levels for subjects. Blocked by the subject confirmation at calendar import. 
- Allow the user to record their actual studying time during a session by pressing buttons/toggles on the current studying session card. 

**Backend:**
- Have a dedicated feedback repository, with fields for the eventId, subject, and then the studying time. 
- Have a repository to store per-user score given to each subject (since the subjects need to be confirmed, could make sense to have a repo for it)

## Rendering of statistics on the Dashboard
**Currently in place:** a placeholder stats card

**Decisions**:
- Create a statistics screen with graphs, opened on clicking the stats card, or have the graph on the Dashboard already. 
- Which values to show for the fields "study time" and "focus duration". 

**Frontend:**
- Fully functional stats card. With a more detailed graph. 

**Backend:**
- Computations of statistics, making use of the session lengths stored in the events repository and the validated studying time in feedback repository. 

## Rendering of current session on the Dashboard
**Currently in place:** Nothing on the frontend. Backend event retrieval is in place. 

**Decisions**: 
- How to let the the user sets their effective studying time. 
- How to show the progression of the current session and progression of the break. Idea: to have circular progress indicators, like a circle that fills. 

**Frontend:**
- The current session card with components mentioned above. 

**Backend:**
- Retrieval of events data from the repository, then the user's preferred break frequency and duration. 
- To store recorded effective studying time to the feedback repository. 

## Analyzing user data
**Currently in place:** nothing

**Decisions**:
- Decide on which model to use for the analysis. 

**Frontend:**
- Probably nothing. 

**Backend:**
- API key, how to create calls and repo for storing results. 

## Proposal of new sessions
**Currently in place:** nothing

**Decisions**:
- How to render the proposed sessions: directly on the calendar (with a distinct visual that sets it apart from user created sessions), or somewhere else?

**Frontend:**
- To be decided. 

**Backend:**
- Connected to the analytics backend. Retrieve the user's preferred study session duration, break length and frequency from preferences repository. 
