# PR review comment agent skill

> **Experimental.** This skill is a work in progress. Every suggestion for improvement is welcome: tell Steven, open an issue, or edit the page.
>
> You are **not required** to use it. It is proposed to help, and it might fit you or not. Feel free to work in your own way, and keep, change or drop whatever you like.

This page is the full text of an AI agent skill (`SKILL.md`) that helps you **write a pull request review comment**. It is about the shape and the language of the comment, not about how to find problems or about the review process.

## What it does

- **Gives a template:** a friendly opening (what is good, how many points, in what order), then numbered points grouped by priority: must fix, good to have, to discuss. Every group is optional, so a group with no points is left out. There is a separate short shape for approvals.
- **Makes each point easy to read and answer:** a bold title that states the problem with its location, then why (a concrete scenario or the rule it breaks), then a specific fix. The numbering lets the author reply point by point. Hard points get a longer explanation in a collapsed section.
- **Always gives the location** (`file:line`), and quotes code or sketches the fix when it helps, because this is one general comment and not inline comments.
- **Keeps the language human:** friendly and direct, no filler, never blaming the author.
- **You post it, not the agent.** Copy and paste it yourself, check each point, and add your own touch at the top and the end. A review written by an agent doesn't count as your own review.

It pairs with the [PR description agent skill](PR-description-Agent-Skill).

## Install

This skill lives on the wiki only (not tracked in git), like the [Scrum Master agent skill](Scrum-Master-Agent-Skill).

**For a person:** copy the text in "Skill file" below.

**For an agent:** save that text as `.claude/skills/write-review-comment/SKILL.md` in your local clone (or `.github/skills/write-review-comment/SKILL.md`). Do not commit it. Ask your agent: "draft a review comment for this PR".

## Skill file

````markdown
---
name: write-review-comment
description: Template and tone for writing a pull request review comment: a friendly opening, numbered points with a bold problem title, the reason and a concrete fix, grouped by priority. Use when asked to write or draft a PR review comment.
---

# Write a PR review comment

This skill is about the **shape and the language** of the comment, not about how to find problems.

**The reviewer posts it, not the agent.** Give the comment in one fenced block to copy and paste. Never post it yourself, even if the tooling allows it: a review written and posted by an agent is not the reviewer's own review. Tell the reviewer to read it, check each point against the code, edit it in their own voice, and choose approve, comment or request changes themselves.

This is one general comment, not inline comments, so the **locations are what tell the author where to look**.

## Template

Use one fenced block, without `>` quoting. **Every group is optional:** leave out any group that has no points, including "To discuss".

```markdown
Thanks, <what is good, specifically>. <N> things to look at, ordered by priority.

**Must fix**

**1. The problem, as a title** (`path/File.kt:66`)

Why it matters, with a concrete scenario or the rule it breaks. Something like `...` would fix it.

**Good to have** (not blocking)

**2. ...** (`path/Other.kt:12`)

...

**To discuss**

**3. ...**

The options and a recommendation.
```

When approving, use this shape instead:

```markdown
Approving. One sentence on what the PR does and why that is good.

**Why I approve**
- specific things you checked and found good

**Nits** (not blocking)
1. ...

**Before merging**
- anything still pending (for example CI), or what was not run
```

## The points

- **Short bullets, not paragraphs.** One thing per point.
- **Number them**, so the author can answer point by point ("done 1 and 3, let's talk about 2").
- **A bold title that states the problem**, with the location in parentheses. Then **why** (a concrete scenario, or the contract or rule it breaks), then a specific **fix**, then the tests it affects.
- **Always give the location** (`file:line`) so the author knows where to go. A GitHub permalink to the line (with the commit hash) also shows the code in the comment.
- **Show code when it helps:** quote the few relevant lines in a fenced block with a language, so the author sees the problem without opening the file, and sketch the fix in 2 to 4 lines.
- **For a complex point, label the parts:** Problem, Fix, Tests, and "Later (not this PR)" for what belongs in a follow-up.
- **When a point is hard to explain, develop it, do not squeeze it.** Keep the title visible, then put the longer explanation (reasoning, an example, a diagram, a table) in a collapsed block under the point: `<details><summary>Why, with an example</summary>...</details>`. Never hide the only statement of what is needed.
- **A real choice goes under "To discuss":** a small table (option, pros, cons) and your recommendation.
- **Size the request to the PR.** Ideas outside its scope become a follow-up, not a demand.
- **Say what you did not do:** "I read the diff and did not run the tests". Keep what CI confirmed apart from what the author reports.

## GitHub formatting

- Numbered lists for the points, fenced code blocks with a language for sketches, tables for options, `<details>` for long explanations.
- An alert (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) only for something that must not be missed, and at most one. Write the Markdown directly; the editor's `/` shortcuts give the same result.

## Personal touch

The opening and the closing are deliberately plain. The reviewer will add their own words there (a greeting, a joke, a sign-off). Do not invent jokes or personal remarks.

## Language

- Human, friendly and plain, like a colleague talking: "Could we...", "I'd suggest...", "What do you think about...".
- Direct, but kind. No filler, no apology, no praise padding, never blame the author.
- Say what is good, briefly and specifically, at the start.
- Ask when you are unsure: "I'm not sure about X, is this intended?"
- Refer to people the way the team does (first names rather than handles); use `@handle` only to notify.
````
