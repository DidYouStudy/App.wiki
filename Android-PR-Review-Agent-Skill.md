# Android PR review agent skill

> **Experimental.** This skill is a work in progress. Every suggestion for improvement is welcome: tell Steven, open an issue, or edit the page.
>
> You are **not required** to use it. It is proposed to help, and it might fit you or not. Feel free to work in your own way, and keep, change or drop whatever you like.

This page is the full text of an AI agent skill (`SKILL.md`) that helps you **review a DidYouStudy pull request**: correctness, Kotlin and Compose conventions, MVVM boundaries, and whether the tests prove the acceptance criteria.

## What it does

- **Traces each change** from the Compose screen through the ViewModel and the repository interface to what the user sees, and checks that reused components still work for their old callers.
- **Checks test coverage per acceptance criterion:** which test, fixture and assertion prove it, and the smallest missing scenario that could catch a plausible regression.
- **Only raises scenarios a real user can reach,** and considers rotation, process death and account switches where they matter.
- **Returns findings by priority,** each with a trigger, its consequence, a fix and the file and line.

To turn the findings into a comment, use the [PR review comment agent skill](PR-review-comment-Agent-Skill).

## Install

This skill lives on the wiki only (not tracked in git), like the [Scrum Master agent skill](Scrum-Master-Agent-Skill).

**For a person:** copy the text in "Skill file" below.

**For an agent:** save that text as `.claude/skills/review-android-pr/SKILL.md` in your local clone (or `.github/skills/review-android-pr/SKILL.md`). Do not commit it. Ask your agent: "review this PR".

## Skill file

````markdown
---
name: review-android-pr
description: Review a DidYouStudy Android pull request for correctness, Kotlin and Compose conventions, MVVM boundaries, and test scenario coverage. Use for finding defects or reviewing what a PR's tests prove.
---

<!-- Co-authored-by: OpenAI Codex -->

# Review a DidYouStudy Android PR

Read `AGENTS.md`, the PR, and its linked acceptance criteria. Identify the PR head and review its diff against the merge base. Inspect unchanged callers and tests on that revision as needed. If the current workspace has unrelated changes, use Git objects or an isolated snapshot.

Trace changed behavior through the Compose entry point, ViewModel, and repository interface to the user-visible outcome. Check that reused components still serve their existing callers. For Compose changes, inspect semantics and whether different screen widths and font settings affect reachability or readability. Distinguish regressions from existing behavior the PR makes reachable for the first time.

## Assess scenario coverage

- For each material acceptance criterion, identify the test action, fixture, and assertion. Count existing tests that already prove the behavior. Mark criteria the PR explicitly defers separately.
- Separate component interaction tests, screen wiring tests, ViewModel rule tests, and tests for the rendered result. For a filter, checking a selected chip or a ViewModel field proves the selection changed. A screen test with matching and nonmatching data can prove that the results and count actually change.
- Only raise scenarios a real user can reach. Before proposing a missing test or an edge case, trace how the app gets into that state (navigation, where the triggering button lives, what the UI can actually send). If no path exists today, drop it; a future caller is not a reason.
- Look for the smallest missing scenario that could catch a plausible regression. Consider defaults, reversing and resetting actions, filters used together, empty results, and boundaries only where relevant to the change.
- For changes that affect screen state, navigation, or in-progress actions, consider rotating the device, returning from the background, and restarting the app after process death or a cold launch. Check which state should survive each transition and which should reset. A rotation can retain the ViewModel, so a rotation test alone does not prove state is restored after process death.
- For changes involving user data, permissions, or account state, consider signing in, signing out, and switching accounts. Check that the visible data follows the current account and that pending work from a previous account cannot update the new account's screen.
- Treat coverage percentages and CI status as separate questions. Check them when requested. State whether the assessment comes from reading assertions, executing tests, or both.

Return findings in priority order with a concrete trigger, consequence, suggested fix, and verified PR file and line. Call out material coverage gaps even when implementation looks correct. Use the repository's `write-review-comment` skill when asked for a paste-ready GitHub comment.
````
