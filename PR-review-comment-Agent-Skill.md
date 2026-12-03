# PR review comment agent skill

> **Experimental.** This skill is a work in progress. Every suggestion for improvement is welcome: tell Steven, open an issue, or edit the page.
>
> You are **not required** to use it. It is proposed to help, and it might fit you or not. Feel free to work in your own way, and keep, change or drop whatever you like.

This page is the full text of an AI agent skill (`SKILL.md`) that helps you **write a pull request review comment**. It is about the shape and the language of the comment, not about how to find problems or about the review process.

## What it does

- **Gives a template:** a short summary (what is good, how many points, in what order), then numbered points grouped by priority: must fix, good to have, to discuss, and a "What I checked" list at the end. Every group is optional. There is a separate short shape for approvals.
- **Inline or general:** points about specific lines go inline, each with a `blocking:`, `suggestion:` or `nit:` label; the general comment keeps the summary, cross-cutting points and the list of inline points.
- **Makes each point easy to read and answer:** a bold title that states the problem with its location, then why (a concrete scenario or the rule it breaks), then a specific fix. Hard points get a longer explanation in a collapsed section.
- **Keeps the language human:** friendly and direct, no filler, never blaming the author.
- **You submit it, not the agent.** Either copy and paste it, or let the agent create a *pending* review that only you can see, edit it on GitHub and submit it yourself. A review written and submitted by an agent doesn't count as your own review.

It pairs with the [PR description agent skill](PR-description-Agent-Skill).

## Install

This skill lives on the wiki only (not tracked in git), like the [Scrum Master agent skill](Scrum-Master-Agent-Skill).

**For a person:** copy the text in "Skill file" below.

**For an agent:** save that text as `.claude/skills/write-review-comment/SKILL.md` in your local clone (or `.github/skills/write-review-comment/SKILL.md`). Do not commit it. Ask your agent: "draft a review comment for this PR".

## Skill file

````markdown
---
name: write-review-comment
description: "Template and tone for writing a pull request review comment: a friendly opening, numbered points with a bold problem title, the reason and a concrete fix, grouped by priority. Use when asked to write or draft a PR review comment."
---

# Write a PR review comment

This skill is about the **shape and the language** of the comment, not about how to find problems.

**The reviewer submits it, not the agent.** A review submitted by an agent is not the reviewer's own review. Two ways to hand it over:
- **Copy-paste:** one fenced block for the reviewer to paste.
- **Pending review** (when the reviewer wants inline comments): after the reviewer has read the draft in chat and said to post it, create it as a *pending* GitHub review (only they can see it). They edit any comment on GitHub and press **Submit review**, choosing approve, comment or request changes themselves. Never submit, approve or request changes on their behalf.

Tell the reviewer to check each point against the code and make it their own voice.

## General comment or inline comment

- **Inline** (on a line of the diff): a point about specific lines. The author sees the code next to the comment. The line must be inside the diff; a point about unchanged code goes in the general comment. **Prefer inline for every point that has a line:** the author reads it next to the code and can resolve it there. **Every inline comment starts with its label in bold:** `**blocking:**` (must fix before merge), `**suggestion:**` (good to have), or `**nit:**` (style, optional).
- **General comment:** the opening, the verdict-level summary, cross-cutting points (design, missing tests for a whole behavior, scope), "To discuss" choices, and **What I checked**. List the inline points in it by number and title only, followed by `(see inline, file:line)`, so the author sees the whole picture and the priorities in one place.
- Without inline comments, everything goes in the general comment, and the **locations are what tell the author where to look**.

## Template

Use one fenced block, without `>` quoting. **Groups are `##` (H2) sections, never `#` (H1), which renders too big; the numbered points inside stay bold paragraphs.** Every group is optional: leave out any group that has no points, including "To discuss".

```markdown
## Summary
Thanks, <one sentence on what is good, specifically, no list>. <N> things to look at, ordered by priority.

## Must fix

**1. The problem, as a title** (`path/File.kt:66`)

Why it matters, with a concrete scenario or the rule it breaks. Something like `...` would fix it.

## Good to have (not blocking)

**2. ...** (`path/Other.kt:12`)

...

## To discuss

**3. ...**

The options and a recommendation.

## What I checked
- ✅ Read the diff against #<issue> acceptance criteria
- ✅ Tests: <behaviors covered>; ⚠️ <behaviors without a test>
- ✅ CI green (<build, lint, unit, emulator>), or ⏳ pending / ❌ failing: <job>
- ✅ / ⚠️ Ran the app: <emulator / phone with the CI APK / not run>, <which flows>
```

**What I checked** is always last, in both shapes. It tells the author and the team what this review covered and what it did not, so nobody assumes more was checked. Mark each line ✅ checked, ⚠️ not checked or a gap, ⏳ pending, ❌ failing. Only list what was really done; "not run" is a useful line too.

When approving, use this shape instead. **Never approve with a bare LGTM:** say what you checked, and when you raised points before, confirm each one is fixed (commit) or accepted. If commits land after your approval, look at them and approve again; a stale approval does not count.

```markdown
## Summary
Approving. One sentence on what the PR does and why that is good.

## Why I approve
- specific things you checked and found good

## My earlier points
- 1. <title>: fixed in `<commit>` ✅ / answered, author's trade-off accepted

## Nits (not blocking)
1. ...

## Before merging
- anything still pending (for example CI), or what was not run

## What I checked
- ✅ ...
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
- **Alerts give a point its context at a glance.** At most one per point. **Every inline comment gets one**, right under its label and title (the author reads it alone on a line of code); in the general comment, use them only where they add something. Each type has one meaning:

  | Alert | Use for |
  |---|---|
  | `> [!CAUTION]` | a real bug, data loss or crash: must fix |
  | `> [!WARNING]` | a likely risk you could not fully prove |
  | `> [!IMPORTANT]` | a blocking question or decision the author must answer |
  | `> [!NOTE]` | context the author may lack: another PR on the same code, a team decision, an issue criterion |
  | `> [!TIP]` | an optional improvement |

  Put the alert right under the point's bold title, one or two sentences. Alerts render only at the top level, never inside a list item or another quote, which is why points are bold paragraphs, not list items. Write the Markdown directly; the editor's `/` shortcuts give the same result.

## Personal touch

The opening and the closing are deliberately plain. The reviewer will add their own words there (a greeting, a sign-off). Do not invent personal remarks.

## Language

- Human, friendly and plain, like a colleague talking: "Could we...", "I'd suggest...", "What do you think about...".
- Direct, but kind. No filler, no apology, no praise padding, never blame the author.
- Say what is good, briefly and specifically, at the start.
- Ask when you are unsure: "I'm not sure about X, is this intended?"
- Refer to people the way the team does (first names rather than handles); use `@handle` only to notify.
- Use the team's words: a "sprint task" (not "Scrum issue").
````
