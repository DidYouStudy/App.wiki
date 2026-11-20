## Notice
For the new statistics user flow we have many decisions to make, some of them interconnected. Having a plan could help us to avoiding nuances. 

## Data/Feedback collection: the starting point
**Currently in place:** Preferred break duration selected in preferences. 

**Decisions**:
- What to collect: confidence, difficulty and priority level in a scale 1-10, actual studying time (as recorded by Loïs).  

**Frontend:**
- Have the possibility to set confidence/difficult/priority levels for subjects. Blocked by the subject confirmation. 
- Allow the user to record their actual studying time during a session by pressing buttons/toggles on the current studying session card. 

**Backend:**
- Have a dedicated feedback repository, with fields for the eventId, subject, and then the studying time. 
- Have a repository to store per-user score given to each subject (since the subjects need to be confirmed, could make sense to have a repo for it)

## Rendering of statistics on the Dashboard
**Currently in place:** a placeholder stats card

**Decisions**:
- Create a statistics screen with graphs. 

**Frontend:**
- Fully functional stats card. 

**Backend:**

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
- How to render the proposed sessions. 

**Frontend:**
- To be decided. 

**Backend:**
- Connected to the analytics backend. 
