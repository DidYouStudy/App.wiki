# Task dependency graph

Two pictures of the current Sprint: one showing dependencies by task area, and one showing each person's tasks in a row, coloured by type. There is one version per stand-up, so the team can see how the Sprint moves.

## Versions

- [Sunday 1 Nov stand-up, Sprint 4](Task-Graph-2026-11-01) (latest)

## Update your own tasks

Anyone can do this on the latest page:

1. Open the latest version and click **Edit**.
2. In the **By task** graph, change the end of your task's line: `:::active` (in progress), `:::ready`, `:::blocked` or `:::done`.
3. In the **By person** graph, the colour shows the task type, so only change it if a task moves to someone else or is added. A new task needs a line in its person's row, and its ID added to that row's `~~~` line.
4. Save.

The Scrum Master also updates the graphs before each stand-up.

## Start a new version

1. Copy the latest version into a new page named `Task-Graph-YYYY-MM-DD`.
2. Update each task's colour, owner and arrows in both graphs from the Scrum Board and the issues' blocked-by links.
3. Add the new page at the top of the list above and move "(latest)" to it.

Keep older pages as they are, so the history stays readable.

## Instructions for an AI agent

> Read the Sprint's tasks on the Scrum Board and their blocked-by links with `gh`. Copy the latest `Task-Graph-*` page from the wiki into a new dated page, then update both graphs. In the by-task graph, use `active` for In Development, `ready` for ready to start, `blocked` for blocked by an open task and `done` for closed tasks, with a solid arrow for a blocked-by link and a dashed arrow for tasks that only need to coordinate. In the by-person graph, show each task's board estimate in its label and each person's total in the row title, use the `small`, `medium` or `large` outline class for the estimate, put each person's tasks in one row with no arrows, ordered left to right by suggested working order (the `~~~` line sets the order), keep the invisible `~~~` links that hold the rows in place, and colour each task like its Task Type on the board: `frontend` (blue), `backend` (purple), `wiring` (pink), `design` (yellow, including discussions, architecture and Figma), `quality` (green: config, cleanup, refactor, bug fix, testing) and `team` (grey: Scrum Master, Product Owner and other team work). Include non-code tasks. Check that the Mermaid parses, and show the diff to the Scrum Master before pushing.
