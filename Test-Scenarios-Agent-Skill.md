# Test scenarios agent skill

> **Experimental.** This skill is a work in progress. Every suggestion for improvement is welcome: tell Steven, open an issue, or edit the page.
>
> You are **not required** to use it. It is proposed to help, and it might fit you or not. Feel free to work in your own way, and keep, change or drop whatever you like.

This page is the full text of an AI agent skill (`SKILL.md`) that helps you **design the test scenarios of a feature before writing the tests** (TDD), and judge whether existing tests really prove a behavior.

## What it does

- **Starts from a scenario table** (layer, given, when, then, why it matters), one row per behavior, before any test is written.
- **Walks a checklist** of what is easy to forget: empty data, boundaries and time zones, failures, account switches, rotation and process death, double taps and slow responses, regressions of existing callers.
- **Makes each test prove something:** user-visible results, expected values taken from the spec rather than recomputed, behavior rather than internals.
- **Keeps tests readable:** each scenario label says what it checks (`// A1: ...`), and tests are ordered by the user flow, like the PR's Test map.

It pairs with the [PR description agent skill](PR-description-Agent-Skill), whose Test map shows the same scenarios in the PR.

## Install

This skill lives on the wiki only (not tracked in git), like the [Scrum Master agent skill](Scrum-Master-Agent-Skill).

**For a person:** copy the text in "Skill file" below.

**For an agent:** save that text as `.claude/skills/test-scenarios/SKILL.md` in your local clone (or `.github/skills/test-scenarios/SKILL.md`). Do not commit it. Ask your agent: "design the test scenarios for this feature".

## Skill file

````markdown
---
name: test-scenarios
description: Checklist for designing the test scenario table of a DidYouStudy feature before writing tests (TDD), and for judging whether existing tests prove a behavior. Use when planning tests, writing tests first, or reviewing test coverage.
---

# Design test scenarios for DidYouStudy

Tests are the spec. Whoever implements (you or an agent) makes them pass without changing them, so a missing scenario becomes a missing behavior. Design the table first, then write the tests.

## The scenario table (goes in the plan file)

| # | Layer | Given | When | Then | Why it matters |
|---|---|---|---|---|---|

- **Layer:** `repo` (repository + fake/emulator), `vm` (ViewModel rules), `screen` (Compose wiring: the UI really changes), `e2e` (androidTest, CI only).
- One row = one behavior. Name the test after the row: `givenX_whenY_thenZ` or the style already used in the same test file.
- Mark rows that need the emulator (androidTest). They run on GitHub CI only, never locally.

## Walk these categories, keep only what applies

1. **Happy path** for each acceptance criterion.
2. **Empty and missing:** no data, empty list, null field, first launch, deleted item.
3. **Boundaries:** limits, exactly-on-the-edge values; time: midnight crossing, week change, time zones, DST (see `CalendarViewModelTest` for the existing style).
4. **Failures:** repository throws (network down, permission denied, `FirebaseFirestoreException`), timeout. Check the visible outcome: error state shown, no crash, no half-saved data, retry possible.
5. **Account state:** signed out, sign in, sign out, switch account. Visible data follows the current user; pending work from the old account must not update the new account's screen.
6. **Lifecycle:** rotation (ViewModel retained), returning from background, process death / cold start (rotation alone does not prove restore). Decide which state survives which transition.
7. **Concurrency and ordering:** double tap, two quick updates, slow response arriving after a newer one, cancellation when the screen leaves.
8. **Undo / reset:** toggling back, clearing a filter, filters combined.
9. **Regression of existing callers:** reused components and shared repositories still serve their old users.

## Label and order the tests in code

The scenario labels (A1, A2, ...) link a test to its table row and to the PR's Test map, but a maintainer reading the file has neither.

- **Every label says what it checks:** `// A1: a saved log shows the event, the focus time and the comment`, never a bare `// A1`. Origin tags stay after the sentence when useful: `// A40 (review F1): ...`.
- **Order the tests by the user flow,** the same steps as the Test map, with a section comment per step: `// --- 1. Load ---`, `// --- 2. Load error ---`. Not by label number: rows get added late (mutation testing, review) and the numbers stop meaning an order.
- **Labels are shared across a PR stack:** keep the numbers stable, never renumber in one PR only, and give a new row the next free number of the whole feature.

## Seams and slices

- Tests live at **seams**: the public boundary where behavior is observable (ViewModel UI state and public functions, repository interfaces, screen semantics). Agree the seams in the plan before writing tests.
- Group rows into 2–3 **vertical slices** (happy path; failures and edges; lifecycle/account/concurrency). Write and implement one slice at a time, so later tests benefit from what the first slice taught. Writing every test up front tests imagined behavior.

## Make each test prove something

- Assert the user-visible result or the state the UI reads, not that a method was called (use verify only for side effects that matter, like "saved once").
- **Independent expected values:** take them from the spec, a worked example or a literal, never recomputed the way the code computes them. A tautological test (`assertEquals(a + b, add(a, b))`) passes by construction and proves nothing.
- **Behavior, not internals:** a test should keep passing when only the internals change and fail when behavior breaks. Mocking private collaborators, testing private functions or checking Firestore directly instead of the interface couples the test to the implementation.
- For screens: include both matching and non-matching data so the test fails if the filter or logic does nothing.
- One reason to fail per test. Fakes over mocks where a fake already exists (`FakeLocationProvider`, existing fake repositories).
- Use the conventions already in the repo: Robolectric + `createComposeRule` for screen tests in `test/`, coroutines-test for ViewModels, Firestore tests in `androidTest/` against the emulator.

## Strength check

After the implementation passes, run mutation testing on the changed classes if you can (for example with PIT). A surviving mutant means a scenario that no test pins down: add a row, or explain why it does not matter (for example, no real navigation or UI path reaches that state).
````
