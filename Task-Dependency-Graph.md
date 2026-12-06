# Task dependency graph

Two pictures of the current Sprint: one showing dependencies by subject, and one showing each person's tasks in a row, coloured by type. There is one page per Sprint, kept up to date as the Sprint moves.

The Scrum Master role and its tools are described in the [Scrum Master guide](Scrum-Master).

## Sprints

- Sprint 9 (current): [Task graph](Task-Graph-Sprint-9), [Review groups](Review-Groups-Sprint-9)
- Sprint 8: [Task graph](Task-Graph-Sprint-8), [Review groups](Review-Groups-Sprint-8)
- Sprint 7: [Task graph](Task-graph-Sprint-7), [Review groups](Review-groups-sprint-7)
- Sprint 6: [Task graph](Task-Graph-Sprint-6), [Review groups](Review-Groups-Sprint-6)
- Sprint 5: [Task graph](Task-Graph-Sprint-5), [Review groups](Review-Groups-Sprint-5)
- Sprint 4: [Task graph](Task-Graph-Sprint-4), [Review groups](Review-Groups-Sprint-4)

## Team names

The graphs use first names, which do not always match GitHub usernames.

| Name | GitHub |
|---|---|
| Steven | `jisteven-epfl` |
| Daniel | `Dratak99` |
| Yuhan | `MinnaMin31` |
| Tudor | `tudormorenda` |
| Maria | `mariaTip` |
| Loïs | `Roubilo` |
| Arthur | `ArthurR-DD` |

## Assigning tasks

When it makes sense, give a task to someone who already worked on that area, so related work stays with one person. For example, whoever built a model and its in-memory repository is a good fit for its Firestore repository. This is a guide, not a rule: workload still matters.

## Update your own tasks

Anyone can do this on the current Sprint's page:

1. Open the page and click **Edit**.
2. In the **By subject** graph, change the end of your task's line: `:::active` (orange, in progress), `:::ready` (yellow), `:::blocked` (red) or `:::done` (green).
3. In the **By person** graph, the colour shows the task type, so only change it if a task moves to someone else or is added. A new task needs a line in its person's row, and its ID added to that row's `~~~` line.
4. Save.

The Scrum Master also updates the page before each stand-up. To see an earlier state, open the page's history.

## Effort levels

Effort combines time, complexity and uncertainty, and the highest of the three sets the level. Levels are rough guides, so change them if the task turns out differently.

When a task gets an owner, move it from the "Not assigned yet" row to that person's row.

## Calibrating effort with actual time

Actual Time, recorded on the board when a task is done, is used to make estimates better over time and to help the Scrum Master distribute tasks and plan the Sprint. It is **not** used to compare people, and no hours are shown per person.

- **Who:** each person records the Actual Time of their own tasks. For an issue with several PRs, note roughly how long each PR took.
- **When:** when a task or PR is done, check whether its effort level still fits. At the end of each Sprint, the Scrum Master updates the table below.
- **How:** group by task type. Once a type has about five tasks, compare the typical estimate with the typical actual (use the median) and correct the effort reference on the Sprint page if it is off. With fewer tasks, only list them.

| Task type | Tasks with actual time | Estimated, then actual | Reading |
|---|---|---|---|
| Frontend | 2 | #30: 5h, 4h. #156: 1h, 2.5h | Too few to conclude |
| Backend | 0 | | |
| Wiring | 0 | | |
| Design and discussion | 1 | #169: 3h, 3h | Too few to conclude |
| Cleanup, refactor, bug fix, testing | 0 | | |
| Scrum Master, Product Owner, team work | 2 | #178: 4h, 10h. #207: 5h, 2h | Too few to conclude, and the two went in opposite directions |

Last updated: 2026-11-05.

## Start a new Sprint

1. Copy the previous Sprint's page into a new page named `Task-Graph-Sprint-N`.
2. Replace the tasks with the new Sprint's tasks in both graphs, using the Scrum Board and the issues' blocked-by links.
3. Add the new page at the top of the list above, and move "(current)" to it.

Keep older Sprint pages as they are, so the history stays readable.

## Instructions for an AI agent

> Read the Sprint's tasks on the Scrum Board and their blocked-by links with `gh`. Update the current Sprint's `Task-Graph-Sprint-N` page on the wiki, or copy the previous one into a new page for a new Sprint, then update both graphs. In the by-subject graph, use `active` for In Development, `ready` for ready to start, `blocked` for blocked by an open task and `done` for closed tasks, with a solid arrow for a blocked-by link and a dashed arrow for tasks that only need to coordinate. In the by-person graph, use the `small`, `medium` or `large` outline class for low, medium or high effort, combining time, complexity and uncertainty (no hours), list all unassigned tasks in the "Not assigned yet" row, put each person's tasks in one row with no arrows, ordered left to right by suggested working order (the `~~~` line sets the order), keep the invisible `~~~` links that hold the rows in place, and colour each task like its Task Type on the board: `frontend` (blue), `backend` (purple), `wiring` (pink), `design` (yellow, including discussions, architecture and Figma), `quality` (green: config, cleanup, refactor, bug fix, testing) and `team` (grey: Scrum Master, Product Owner and other team work). Include non-code tasks. Use the first names from the Team names table, not GitHub usernames. Check that the Mermaid parses, and show the diff to the Scrum Master before pushing.
