# Task dependency graph

A picture of the current Sprint's tasks and how they depend on each other. There is one version per stand-up, so the team can see how the Sprint moves.

## Versions

- [Sunday 1 Nov stand-up, Sprint 4](Task-Graph-2026-11-01) (latest)

## How to update it

1. Copy the latest version into a new page named `Task-Graph-YYYY-MM-DD`.
2. Update each task's colour, assignee and arrows from the Scrum Board and the issues' blocked-by links.
3. Add the new page at the top of the list above and move "(latest)" to it.

Keep older pages as they are, so the history stays readable.

## Instructions for an AI agent

> Read the Sprint's tasks on the Scrum Board and their blocked-by links with `gh`. Copy the latest `Task-Graph-*` page from the wiki into a new dated page, then update it: blue for In Development, green for ready to start, orange for blocked by an open task. Use a solid arrow for a blocked-by link and a dashed arrow for tasks that only need to coordinate. Include non-code tasks. Check that the Mermaid parses, and show the diff to the Scrum Master before pushing.
