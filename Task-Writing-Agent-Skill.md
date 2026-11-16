# Task writing agent skill

> **Experimental.** A proposed standard for writing Sprint tasks. Suggestions are welcome: tell the Scrum Master or edit this page. You are not required to use the skill, but please use the six sections when you write a task by hand.

This page is the full text of an AI agent skill (`SKILL.md`) that writes Sprint tasks (GitHub issues) in the team standard. For the Scrum Master role, see the [Scrum Master guide](Scrum-Master) and the [Scrum Master agent skill](Scrum-Master-Agent-Skill).

## Why

Until Sprint 6, tasks had a Goal and Acceptance criteria, sometimes Coordination. Agents then had to guess the context, reused the wrong code or did more than asked. The aim is that an agent, even with a weaker model, can implement a task from the issue alone.

## The standard

Every task has six sections, in this order, plus a short warning block at the top when needed:

| Section | What goes in it |
|---|---|
| **Before you start** (only when needed) | Two or three lines on open `Decision (PO)` items and blockers, so nobody misses them. |
| **Goal** | What the user cannot do or sees wrong today, and what changes. Feat or fix. |
| **Context** | Files and exact function, composable and test tag names (no line numbers: they move), what already exists and must be reused, the PRs and decisions that built it, the Figma frame, the tests to copy, the team rules that apply. Copied in, not only linked. |
| **Size** | Low (180), Medium (300) or High (480); the functions and composables to create or change; files that must not change; production and test lines as a range (a PR counts above 100 lines, stays under 1,000). |
| **Out of scope** | What the task must not do, and where it belongs instead. |
| **Acceptance criteria** | Numbered, testable checkboxes with real values; open product questions as `Decision (PO): ...` with the default the task ships with if nobody answers. |
| **Coordination and blockers** | Blocked by, blocks, open PRs on the same files and the merge order. |

## Install

This skill lives on the wiki only (not in `AGENTS.md`, not tracked in git), like the Scrum Master skill.

**For a person:** use the six sections above and the example at the end of the skill file.

**For an agent:** save the text below as `.claude/skills/write-sprint-task/SKILL.md` (or `.github/skills/write-sprint-task/SKILL.md`) in your local clone. Do not commit it. Then ask the agent to "write a Sprint task for ...".

## Skill file

````markdown
---
name: write-sprint-task
description: Writes or rewrites a DidYouStudy Sprint task (GitHub issue) in the team standard (Goal, Context, Size, Out of scope, Acceptance criteria, Coordination and blockers) with its Scrum Board fields, so that any agent, even a weak model, can implement it from the issue alone. Use when the Scrum Master or a teammate creates a task, splits one, turns a PR follow-up or review comment into a task, or asks to improve an existing issue.
---
<!-- Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> -->

# Write a Sprint task

The issue is the only thing an implementing agent is guaranteed to read. Write it so that
an agent with no memory of our discussions, and a weaker model than you, can build the
feature and its tests from the issue and the repository alone.

The Product Owner decides what to build; the Scrum Master arranges the work. Never invent
a product rule: write it as an open decision for the PO.

## Before writing: check the code

Do this first, on current `origin/main` (`git fetch origin main`):

1. **Is it really missing?** Search the code. Half of a "new" feature often exists already
   (a ViewModel function with no UI, a placeholder toast). Describe what exists.
2. **Does the data exist?** A screen that shows usernames needs usernames to be stored
   somewhere. If a piece is missing, it is either in scope or a blocker.
3. **Who else touches these files?** List open PRs and Sprint tasks that change the same
   files (`gh pr list`, `gh pr diff <n> --name-only`).
4. **What does the design say?** Find the Figma frame (name and node id). When the team
   says "follow Figma", Figma wins over earlier issue text.
5. **Is it the right size?** Over about 300 minutes or 1,000 changed lines, split it
   (see "Splitting").

## The standard

Every task issue uses these six sections, in this order. Write in English, in plain
words, with short sentences.

### 0. Before you start (only when needed)

If the task has an open `Decision (PO)` or a blocker, start the issue with a short block,
two or three lines at most, so a reviewer skimming the issue cannot miss them:

```markdown
> [!IMPORTANT]
> **Before you start:** blocked by #317 (not merged). Open decision: which actions the
> screen offers; this task ships with none.
```

Leave it out when there is nothing to flag. Do not repeat the rest of the issue in it.

### 1. Goal

Two or three sentences: what the user cannot do or sees wrong today, and what changes
after this task. Say whether it is a new ability (feat) or a fix of wrong behaviour (fix).

### 2. Context

Everything the implementer needs, copied into the issue rather than only linked,
because an agent may not open links:

- **Where the code is:** file paths and the exact names of the functions (with their
  parameters), classes, composables, state fields and test tags involved, so they can be
  found with a search. **No line numbers:** they change with every merge while the issue
  stays open for days. (Line numbers are fine in a PR review, which is tied to a commit.)
- **What already exists and must be reused:** helpers, shared components, ViewModel
  functions, string resources, test fakes. Name them exactly.
- **History:** the PRs and issues that built this part, each with one line on what it
  did, and any review comments or decisions that still apply (who decided, when).
- **Design:** the Figma frame name and node id, and the exact texts, order and sizes
  that matter (for example "chips 85dp wide, horizontal scroll").
- **Tests to copy:** the closest existing test files and the pattern to follow (fakes,
  Robolectric or emulator, which helper sets up the screen).
- **Team rules that apply here:** for example no hard-coded dp/sp/colours, strings in
  strings.xml, ViewModels never import Firebase, rules deployed before merge.

### 3. Size

- Effort: **Low** (about 3 h, board value 180), **Medium** (about 5 h, 300) or
  **High** (about 8 h, 480). The highest of time, complexity and uncertainty sets it.
- **What to create or change:** the functions, composables, state fields and test files,
  by exact name ("add `EventDetailsViewModel.loadGroupSession`", "change
  `CalendarEventCard`"). This is the most useful part for the implementer.
- **Files that must not change**, when it matters.
- **Lines, as a range:** production and tests separately, for example "100-200 production
  lines, 200-300 test lines". It only checks the team rules: a PR counts as significant
  above 100 changed lines, and stays under 1,000.
- Over 1,000 lines, or High with unknowns: split instead. Do not split on the number of
  files: an Android feature touches the screen, the ViewModel, strings.xml, Dimens and
  tests even when it is small.

### 4. Out of scope

A bullet list of what this task must **not** do, each with where it belongs instead:
"the distance rule for unknown rooms (needs a PO decision, separate task)", "the map
view (#224)". Agents tend to do more than asked; this list stops them.

### 5. Acceptance criteria

Numbered checkboxes. Each one is testable and concrete:

- Real values, not vague words: "Study, Course, Exercise, Lab, Project, Exam, Other, in
  this order", not "all session types".
- Normal path, empty and error states, signed-out, offline if relevant, boundaries.
- Open product questions as their own line: `Decision (PO): ...`, with the options and
  **the default this task ships with if nobody answers** ("This task ships with none"),
  so an implementer never waits or guesses. A decision that changes the work itself (what
  to build, which data to store) must be answered before the task moves to the Sprint
  Backlog; keep the task in Tasks planned until then.
- Always a line for tests (what kind, which states) and one for the team rules
  (strings, tokens, previews, MVVM).

### 6. Coordination and blockers

- **Blocked by:** tasks that must merge first, and what this task can do meanwhile
  (usually: start on a fake).
- **Blocks:** tasks waiting for this one.
- **Shared files:** open PRs and tasks touching the same files, and the agreed merge
  order.
- **Owner questions:** if the task belongs to someone else, ask them before changing it.

## Board fields

Give these with the issue text, ready to fill in:

| Field | Values |
|---|---|
| Title | `Sprint Task - <Imperative description>` |
| Status | Sprint Backlog (this Sprint) or Tasks planned (later) |
| Sprint | the Sprint, or empty if planned |
| Nature | Sprint Task |
| Priority | P0 (Sprint goal depends on it), P1, P2 |
| Task Type | Frontend, Backend, Wiring (connect existing UI to existing backend), Design, Config, Refactor, Testing, Cleanup, Bug fix, Other |
| Estimated Time | minutes: 180, 300 or 480 |
| Parent | the user story (one parent only) |
| Relationships | Blocked by / Blocking, set on both issues |
| Assignee | only if agreed with the person |

## Splitting

- Split by layer (model and ViewModel, then UI and wiring) or by independent part.
- Each part is a sibling under the same user story, linked with "Blocked by".
- A superseded task is closed as "not planned", with "Split into #A and #B".
- Each part must still be useful and testable alone (a ViewModel with tests, a screen on
  fakes).

## Quality check before handing it over

Read the issue as a weak agent seeing the repository for the first time, and answer:

- Can I find every file and function named in Context?
- Would I know which existing helper to reuse instead of writing a new one?
- Is every criterion testable with the values given?
- Is anything I might be tempted to add listed in Out of scope?
- Is any product rule invented rather than marked `Decision (PO)`? Does every
  `Decision (PO)` give the default this task ships with?
- Are open decisions and blockers in the "Before you start" block?
- Is there any line number left? Replace it with a name.
- Does the size match the criteria? If not, split or adjust.

## Example

```markdown
## Goal
Joining or leaving a group session gives no feedback until the server answers, so
users tap again on a slow network, and a failure only offers "Dismiss". Show
progress on the button and offer "Retry" (fix of a confusing behaviour).

## Context
- Join and leave are Firestore transactions in `GroupSessionsRepositoryFirestore`
  (`joinSession`, `leaveSession`): they wait for the server and never update the
  screen early.
- `GroupSessionsViewModel.join(sessionId: String)` and `leave(sessionId: String)` launch
  the request and record nothing while it runs.
- `GroupSessionScreen` shows errors in a snackbar with only "Dismiss" (the
  `ERROR_DISMISS` test tag); a TODO above its `Scaffold` asks for a retry state.
- The cards are shared by the list view and the map view (`GroupSessionMapContent`).
- Tests to copy: `GroupSessionsViewModelTest` (fakes), `GroupSessionScreenTest`
  (Robolectric with fakes).
- Rules: strings in strings.xml, no hard-coded dp/sp/colours, ViewModel without
  Firebase.

## Size
Low (180). 100-150 production lines, 150-250 test lines.
- Change: `GroupSessionsUiState` (sessions with an action in progress),
  `GroupSessionsViewModel.join`, `leave` and a retry function, the card's join/leave
  button, the error snackbar in `GroupSessionScreen`.
- Must not change: `GroupSessionsRepository` and its Firestore implementation.

## Out of scope
- Blocking actions while offline (#306, builds on this task).
- Changing the transactions or the repository.

## Acceptance criteria
- [ ] While a join or leave runs, that card's button shows a loading indicator and
      ignores taps; other cards stay usable.
- [ ] The ViewModel exposes which sessions have an action in progress and ignores a
      second action on the same session.
- [ ] After a failure, the snackbar offers "Retry", which repeats the same action.
- [ ] Works in the list and the map view.
- [ ] ViewModel tests (in progress, repeated tap ignored, cleared on success and
      failure, retry) and UI tests (loading button, Retry).

## Coordination and blockers
- Blocks #306 (offline blocking uses these button states): open the PR early.
- `GroupSessionsViewModel` is also changed by #299, #305, #306 and #319: merge order
  #305, #299, this task, #306.
```
````
