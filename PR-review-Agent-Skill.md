# PR review agent skill

> **Experimental.** This skill is a work in progress. Every suggestion for improvement is welcome: tell Steven, open an issue, or edit the page.
>
> You are **not required** to use it. It is proposed to help, and it might fit you or not. Feel free to work in your own way, and keep, change or drop whatever you like.

This page is the full text of an AI agent skill (`SKILL.md`) that helps you **write a pull request review comment**. It is about the shape and the language of the comment, not about how to find problems.

## What it does

- **Gives a template:** a verdict, what was checked, and numbered points grouped as must fix, nice to have and to discuss.
- **Keeps points short and actionable:** one thing per point, with the location, the problem, a suggested fix and the tests affected. Hard points get a longer explanation in a collapsed section.
- **Keeps the language human:** friendly and direct, no filler, never blaming the author.
- **The human posts it:** the agent gives you the comment to copy and does not post it unless you ask.

It pairs with the [PR description agent skill](PR-description-Agent-Skill).

## Install

This skill lives on the wiki only (not tracked in git), like the [Scrum Master agent skill](Scrum-Master-Agent-Skill).

**For a person:** copy the text in "Skill file" below.

**For an agent:** save that text as `.claude/skills/review-pr/SKILL.md` in your local clone (or `.github/skills/review-pr/SKILL.md`). Do not commit it. Ask your agent: "draft a review comment for this PR".

## Skill file

````markdown
---
name: review-pr
description: Template and tone for writing a pull request review comment: verdict, what was checked, numbered points grouped by must-fix, nice-to-have and to-discuss, in short, friendly bullets. Use when asked to write or draft a PR review comment.
---

# Write a PR review comment

This skill is about the **shape and the language** of the comment, not about how to find problems. Give the comment to the user to post; do not post it unless they ask.

## Template

Give it in one fenced block the user can copy, without `>` quoting. Keep only the groups that have points.

```markdown
**Verdict:** Approving / Requesting changes / Comment: one sentence why.

**What I checked**
- short bullets on what is good and verified

**Must fix**
1. `path/File.kt:66`: the problem in one line.
   - Fix: what to do, with a 2 to 4 line sketch if it helps.
   - Tests: what to update.

**Nice to have** (not blocking)
2. ...

**To discuss**
3. A question or decision, with the options and a recommendation.
```

A PR with nothing to fix needs only the verdict and what was checked.

## The points

- **Short bullets, not paragraphs.** One thing per point.
- **Number them**, so people can answer "done 1 and 3, let's talk about 2".
- **Each point has** a location (`file:line`), the problem, a suggested fix, and the tests it affects.
- **A real choice goes under "To discuss":** a small table (option, pros, cons) and your recommendation.
- **When a point is hard to explain, develop it, do not squeeze it.** Keep a one-line headline visible, then put the longer explanation (reasoning, an example, a diagram, a table) in a collapsed block right under the point: `<details><summary>Why, with an example</summary>...</details>`. Never hide the only statement of what is needed.
- **Size the request to the PR.** Ideas outside its scope become a "follow-up", not a demand.
- **Say what you did not do:** "I read the diff and did not run the tests". Keep what CI confirmed apart from what the author reports.

## GitHub formatting

- Numbered lists for the points, fenced code blocks with a language for sketches, tables for options, `<details>` for long explanations.
- An alert (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) only for something that must not be missed, and at most one. Write the Markdown directly; the editor's `/` shortcuts give the same result.

## Language

- Human, friendly and plain, like a colleague talking: "Could we...", "I'd suggest...", "What do you think about...".
- Direct, but kind. No filler, no apology, no praise padding, never blame the author.
- Say what is good, briefly and specifically.
- Ask when you are unsure: "I'm not sure about X, is this intended?"
- Refer to people the way the team does (first names rather than handles); use `@handle` only to notify.
````
