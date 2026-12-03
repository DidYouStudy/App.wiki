# Split PR agent skill

> **Experimental.** This skill is a work in progress. Every suggestion for improvement is welcome: tell Steven, open an issue, or edit the page.
>
> You are **not required** to use it. It is proposed to help, and it might fit you or not. Feel free to work in your own way, and keep, change or drop whatever you like.

This page is the full text of an AI agent skill (`SKILL.md`) that helps you **split one large change into a stack of small PRs**, where each PR has one idea and passes CI on its own. It follows the [Code review process](Code-review-process): small PRs, focused on one issue.

## What it does

- **Starts with a friendly proposal, before building anything:** how many PRs, what each one does, why it helps, what it costs, and a ★ to ★★★★★ score for the trade-off. A low score means "don't split". You approve or change the plan first.
- Helps you **decide how to split**: by concern (rename, new structure, real change, mechanical updates) when the change breaks an API, or by layer when each part only adds code and ships its own tests. It depends, and the agent says why. Each PR builds and passes its checks alone.
- **Builds the stack** of branches, one per PR, each on the previous one, with the checks run before every push.
- **Handles review fixes in a stack:** merge forward by default once reviews have started, rebase only when it fits better (code moving between PRs, nothing reviewed yet), and then force-push safely with a lease.
- **Suggests** who is affected and who could review, and drafts a short heads-up for people whose open PR conflicts.
- **The human decides:** the agent never requests reviewers, posts to teammates, marks a PR ready, or merges. It opens PRs only when you ask, as drafts, linked as a GitHub stack. Review and merging are yours.
- A prototype, if used, is only a measuring tool. The final result is shaped by reviews and new ideas.

It works with the [PR description agent skill](PR-description-Agent-Skill), which writes the description of each PR in the stack.

## Install

This skill lives on the wiki only (not tracked in git), like the [Scrum Master agent skill](Scrum-Master-Agent-Skill).

**For a person:** copy the text in "Skill file" below.

**For an agent:** save that text as `.claude/skills/split-pr/SKILL.md` in your local clone (or `.github/skills/split-pr/SKILL.md`). Do not commit it. Ask your agent: "split this change into stacked PRs".

## Skill file

````markdown
---
name: split-pr
description: Propose, and if the user agrees build, a stack of small draft PRs from one large refactor or feature, so each PR has one idea and passes CI on its own. Use when a change touches many files, when the user asks to split a PR, or wants to know whether a change is worth splitting.
---

# Split a large change into stacked PRs

**The human decides.** Propose the split, the descriptions, the reviewers and the messages to teammates, and let the user choose. Open a PR only when the user asks (always as a draft). Never request reviewers, assign people, mark a PR ready for review, or post to teammates on your own.

## Start of a conversation

When the skill starts without a specific request (just its name, or a "hi"), greet the user briefly in a friendly, plain tone, for example "Hi! Want to split a change into smaller PRs? Tell me which one we're looking at." Then offer:

1. **Look at a change and propose a split.** Investigate only; no branches are created.
2. **Build a stack we already agreed on.**
3. **Check or update a stack that is already open.**

If the user already said what they want ("let's split this", "I'm just investigating"), skip the menu and start. Ask one short question at a time.

## 1. Propose the split first

Before creating any branch, read the diff and give the user one overall proposal to approve or change:

| | PR | What it does | Size |
|---|---|---|---|
| 1/3 | Rename `X` → `Y` | IDE rename, no logic | 27 files |
| 2/3 | ... | ... | ... |

Then three short parts:
- **Why it helps:** what gets easier (reading, CI, conflicts with open PRs).
- **What it costs:** extra CI runs, notifications, rebases, and which open PRs are affected.
- **Score, ★ to ★★★★★,** for the trade-off, with one sentence why:
  ★ not worth it (recommend not splitting) · ★★ marginal · ★★★ reasonable · ★★★★ clearly better · ★★★★★ large diff with clean seams, big win.

Wait for the answer. Build only after the user agrees, and adjust the plan if they ask.

## 2. How to decide the split

- **Check that a split is worth it.** Three PRs mean three CI runs, three sets of notifications and more rebases. Do not split a change under a few hundred lines, or one that is already a single idea. Split when the diff is large *and* separable.
- **Pick the seam that lets each PR stand alone. It depends.**
  - **By concern** (rename or move, new structure, the real change, mechanical call-site updates) when the change breaks an API: whoever breaks it must update every caller in the same PR so the build stays green.
  - **By layer** (data, then logic, then UI) is fine when each part only adds code and ships its own tests. Teammates often work that way already, and one person can build several layers as separate PRs.
  - Propose the one that fits and say why.
- **Order.** For a concern split, mechanical and breaking changes first and the real change last, so the reviewer reads it without rename noise. For a layer split, the lowest layer first.
- **Not sure it splits? Prototype on a local branch to measure.** The prototype is only a measuring tool for the size and the impact on open branches. It says nothing about the final result: the code keeps evolving with reviews and new ideas, so never treat it as the source of truth and never check the stack against it.
- **Only publish a prototype as a PR if the user wants the team to see it.** It is an extra PR that can be mistaken for the real one, gets reviewed by mistake and adds CI runs. If published: a warning banner ("experimental, do not merge"), a link to the real stack once it exists, and **close it** when the stack is open.
- **Keep unrelated fixes out.** A flaky test, a typo sweep or a formatter change gets its own PR off the default branch.
- **Do not split further** when the pieces cannot build alone, or when the reviewer would need the next PR to understand this one.

## 3. Build it

- Work in a **worktree** so the main checkout stays untouched. Copy the untracked local files the build needs (here `local.properties` and `app/google-services.json`); never commit them. Each worktree starts its own Gradle daemon: build one at a time and `./gradlew --stop` when done.
- One branch per PR, each created from the previous one (`git switch -c next previous`). PR 1 targets the default branch, PR 2 targets PR 1's branch, and so on. **All drafts** when opened, linked as a GitHub stack. Branches can stay local until the user asks to open the PRs.
- Before each push run the project's formatter and its checks (build, lint, tests). Chain with `&&` before `git push`, never `;`, so a failed check cannot push.
- Follow the project's rules for commit messages and for crediting AI (for example in `AGENTS.md` or `CONTRIBUTING`).
- Write the descriptions with the `write-pr-description` skill. Every description carries the same **stack table** (PR, change, diff size) with the current PR marked.

## 4. Check who is affected

- Compare open branches: `comm -12 <(git diff --name-only origin/main...origin/BRANCH | sort) <(git diff --name-only origin/main...origin/PR | sort)`, then `git merge-tree --write-tree` to see if they merge cleanly.
- Find owners with `git log origin/main --format=%an -- FILE`.
- **Suggest reviewers, never request them.** Propose who and why, for example the owners of the code that changes most, one or two per PR, and a "who looks at what" list if the user wants to ask many people. The user decides whom to ask and when. Keep the later PRs of the stack as drafts until the user says otherwise.
- **Draft a short heads-up** for people whose open PR conflicts: the small conflict, what changes for them, and the "adapt your branch" prompt. Give it to the user; do not post it.

## 5. Fix review comments and CI

- **Default once reviews have started: merge forward.** Push fixes as new commits on the base PR, then `git switch next && git merge previous`. No force-push, so reviewers keep "changes since your last review", their comments stay anchored, and each conflict is resolved once.
- **Rebase instead when merging forward does not fit,** and say why:
  - code moves *between* PRs (a helper leaving PR 1 for PR 2): history must change for PR 1's diff to stop showing it;
  - nobody has reviewed the later PRs yet, so there is no context to lose;
  - the stack has drifted far from `main` and merges would bury the diff.
  Then replay only each PR's own commits: `git rebase --onto <new-base> <old-base>`, from the lowest PR up.
- **Force-push only with a lease pinned to the SHA you started from:** `git push --force-with-lease=<branch>:<sha> origin HEAD:refs/heads/<branch>`. Fetch first; someone (or GitHub's "Update branch") may have rebased the branch meanwhile. If the lease fails, compare with `git patch-id` or `git diff` before rebuilding on top of it.
- **After resolving a conflict, prove nothing was lost:** count `@Test` in each conflicted test file before and after, and grep for the old names after a rename (git usually detects a renamed file and replays the edits into it).
- After the push, a clean checkout of the branch is moved with `git checkout -B <branch> origin/<branch>` (it refuses to overwrite local changes), not `reset --hard`.
- **A red check on a PR that cannot have caused it:** read the log, check whether the same test fails on other branches (`gh run list`), re-run only the failed job (`gh run rerun RUN --failed`). If it fails again, fix the test in its own PR.
- After changes, refresh the line counts and the test results of each description.

## Where this skill stops

When the user asks, open the PRs as drafts, linked as a GitHub stack, and tell them the stack is ready with the suggested reviewers. GitHub handles the stack from there. Requesting reviewers, code review and merging are done by humans and are out of scope.
````
