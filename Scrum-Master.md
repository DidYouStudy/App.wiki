# Scrum Master guide

> **Experimental.** This skill and the Scrum Master workflow are a work in progress. Every suggestion for improvement is welcome: tell the Scrum Master, open an issue, or edit the page.
>
> You are **not required** to follow this page or use the skill. It is proposed to help, and it might fit you or not. Feel free to work in your own way. You can try it, see if it helps, and keep, change or drop whatever you like.

The Scrum Master (SM) role rotates, so this page explains what the role does, the tools we use, a simple working rhythm, and ideas to improve how we work. The full instructions for the AI agent that can help the SM are on [Scrum Master agent skill](Scrum-Master-Agent-Skill).

Related pages: [Task dependency graph](Task-Dependency-Graph) (hub, team names, effort calibration), [Task graph: Sprint 4](Task-Graph-Sprint-4), [Review groups: Sprint 4](Review-Groups-Sprint-4).

## The role in short

The SM makes sure the team's work is arranged well: tasks are assigned, ordered and not blocked, and everyone can see the state of the Sprint.

| The SM does | The SM does not |
|---|---|
| Proposes rough tasks, assigns them and rebalances the load | Decide what to build or how a feature works (the [Product Owner](Product-Owner) decides) |
| Keeps the Scrum Board, task graph and review groups up to date | Open PRs for others or follow every PR (authors add their own PR boxes) |
| Spots blocked or unassigned work and coordinates the people involved | Compare people by hours or call a distribution "fair" |
| Discusses flags and suggestions from teammates, updates the tasks and informs everyone when needed | Reassign or edit someone's task without telling them |
| Proposes tools and experiments to improve teamwork | Impose them: the team decides |

Teammates are expected to flag any problem (a blocked task, an uneven load, a wrong estimate, a graph error) and to suggest changes. The SM answers each one and says what was done, or why not.

## Working rhythm

**Start of a Sprint**
1. Create `Task-Graph-Sprint-N` and `Review-Groups-Sprint-N` by copying the previous pages and removing the finished tasks.
2. Move "(current)" in the hub list and update the sidebar.
3. Check that every Sprint task has an owner (or is in "Not assigned yet") and an Estimated Time.
4. Ask whether the review groups should change.

**Before each stand-up (about 10 minutes)**
1. Read the board, open PRs and the review table (see "Tools").
2. Find gaps: who has no ready, unblocked task, and what is blocked and by whom.
3. Update the task graph and the review table.
4. Prepare one or two points for the stand-up (a blocker, an unassigned task, a proposed move).

**During the Sprint**
- Whenever a Sprint task is added or edited, update the task graph (and the review table if a PR is involved) in the same go.
- Answer flags and suggestions from teammates, and inform the team of changes that concern everyone.
- Re-rate effort when a task or PR is done, and ask for its Actual Time.

**End of a Sprint**
- Set finished tasks to Done, confirm the Actual Time, update the calibration table on the [hub page](Task-Dependency-Graph), finish the review table, and keep the pages as history.
- Optionally run a short retrospective (see "Ideas").

## Working with the AI agent

An AI agent (Claude Code with the scrum-master skill) can fetch the board, issues and PRs, and draft the updates. It always **reads first, proposes, and only acts after a yes**. When a chat starts without a specific request, the agent greets the SM and offers a short menu. Setup and learning about the role are only options among the others: (1) one-off setup for a new SM, (2) learn about the SM role, (3) update the task graph and review groups, (4) start a new Sprint, (5) brainstorm or experiment with new tools and workflows. A good session then goes step by step:

1. **Ask for the state.** "Check the current dev state and propose an update of the task graph. Don't push anything yet." The agent reads the board, issues, PRs and wiki and reports what changed and where the gaps are.
2. **Add what the board does not know.** The board is often stale. Tell the agent what you know (a PR merged, a task merged into another, the review table is up to date). The agent trusts you and the wiki first, then GitHub, and the board last.
3. **Get a draft.** The agent drafts the graph, the review table and any reassignment, with one reason per move. Nothing is pushed.
4. **Decide the open points one by one.** For example who takes an unassigned task, or whether a task is still in the Sprint.
5. **Review the diff.** The agent shows the diff of each wiki page and the exact board or issue edits. Approve, adjust, or skip.
6. **Apply.** The agent pushes to the wiki and edits the board and issues, then lists the people to tell. The SM sends the message.

Useful prompts:
- "Check the current dev state and propose a task graph update."
- "Check the review table against merged and open PRs and suggest who reviews what."
- "Who has no unblocked task? Propose moves with one reason each."
- "Check that every task in Sprint Backlog, In Development, In Review and Done has an estimate."
- "Close the Sprint: Actual Time, calibration table and review table."

## Tools

| Tool | Use |
|---|---|
| Scrum Board (GitHub Projects, org `DidYouStudy`, project 2) | Status, Sprint, Task Type, Estimated and Actual Time, assignees |
| `gh` CLI | `gh project item-list 2 --owner DidYouStudy --format json` for the board, `gh issue view N --json state,blockedBy` for blockers, `gh pr list --state all --json number,title,author,additions,deletions,mergedAt,reviews` for PRs |
| Wiki (git repository `App.wiki.git`, branch `master`) | Task graphs, review groups, guides. Clone it into a scratch folder to edit pages |
| Mermaid | The two graphs. Check that they parse (for example with `mermaid.parse` in Node, or render the page) before pushing |
| AI agent + scrum-master skill | Fetch, draft and apply updates. See [Scrum Master agent skill](Scrum-Master-Agent-Skill) |

## Ideas to improve (to propose and experiment)

These are suggestions, not rules. The SM proposes, the team decides, and each idea is tried for one Sprint before keeping or dropping it.

**Tools and automation**
- **Daily digest.** A scheduled agent or GitHub Action that lists open PRs waiting for a reviewer, blocked tasks, and tasks with no PR for several days.
- **Graph script.** A script in `scripts/` that reads the board and prints both Mermaid graphs, instead of redrawing them by hand.
- **PR template.** Fields for "Closes #issue", time spent and effort, which would feed Actual Time and the by-person graph.
- **Board automation.** Move a task to In Review when its PR opens and to Done when it merges.
- **Review reminder.** Flag PRs that have waited more than a day without a review.

**Teamwork**
- **Short retrospective** at Sprint close with three questions: what helped, what slowed us down, one thing to try.
- **Unblock buddy.** A rotating person who helps whoever is blocked.
- **Review hour.** A fixed slot each week to clear the review queue together.
- **Short demo** of what was merged, to share knowledge across areas.

**How to run an experiment:** write the idea and what we expect, try it for one Sprint, note the result in the table below, then keep or drop it with the team.

| Experiment | Started | Result | Decision |
|---|---|---|---|
| (none yet) | | | |

## Handover notes

The outgoing SM updates this list at the end of a rotation. State as of 2026-11-05:
- Actual Time is still missing on a few finished tasks; ask their owners.
- The calibration table has too little data to conclude anything yet.
- A Sprint ends on the following Friday at 9AM (Sprint 4: Fri 30 Oct to Fri 6 Nov); the board's iteration length (7 days) is not reliable. On the board, In Review counts as in progress.
- The agent skill lives on the wiki only, not in AGENTS.md or git: each Scrum Master reads the guide and creates the skill locally if they want.
