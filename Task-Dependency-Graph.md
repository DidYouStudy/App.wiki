# Task dependency graph

Two pictures of the current Sprint: one grouped by task area, and one grouped by person with their role. There is one version per stand-up, so the team can see how the Sprint moves.

## Versions

- [Sunday 1 Nov stand-up, Sprint 4](Task-Graph-2026-11-01) (latest)

## Update your own tasks

Anyone can do this, in both graphs on the latest page:

1. Open the latest version and click **Edit**.
2. Find your task and change the end of its line: `:::active` (in progress), `:::ready`, `:::blocked` or `:::done`.
3. Save.

The Scrum Master also updates the graphs before each stand-up.

## Start a new version

1. Copy the latest version into a new page named `Task-Graph-YYYY-MM-DD`.
2. Update each task's colour, owner and arrows in both graphs from the Scrum Board and the issues' blocked-by links.
3. Add the new page at the top of the list above and move "(latest)" to it.

Keep older pages as they are, so the history stays readable.

## Instructions for an AI agent

> Read the Sprint's tasks on the Scrum Board and their blocked-by links with `gh`. Copy the latest `Task-Graph-*` page from the wiki into a new dated page, then update both graphs: `active` for In Development, `ready` for ready to start, `blocked` for blocked by an open task, `done` for closed tasks. In the by-person graph, group tasks by assignee and show each person's role. Use a solid arrow for a blocked-by link and a dashed arrow for tasks that only need to coordinate. Include non-code tasks. Check that the Mermaid parses, and show the diff to the Scrum Master before pushing.
