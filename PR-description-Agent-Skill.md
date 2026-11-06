# PR description agent skill

> **Experimental.** This skill is a work in progress. Every suggestion for improvement is welcome: tell Steven, open an issue, or edit the page.
>
> You are **not required** to use it. It is proposed to help, and it might fit you or not. Feel free to work in your own way, and keep, change or drop whatever you like.

This page is the full text of an AI agent skill (`SKILL.md`) that helps you **write or improve a pull request description**. A good description helps the reviewer now, and helps whoever reads the code months later, including future agents. Until the project has a docs folder, the PR description is the record of what changed, why, and what was decided.

## What it does

- **Proposes the sections first.** Not every PR needs every section, so the agent suggests which ones fit (summary, scope and out of scope, changes, review guide, tests, screenshots, notes) and you confirm.
- **Makes the Changes section visual:** a table of change categories with files and lines, separating tests from implementation and mechanical changes from the real change, and diagrams or charts when the flow or architecture is hard to review.
- **Keeps it readable:** bullets and tables instead of long text, colour and callouts used sparingly, and functional emojis only. Full detail goes in collapsed sections for agents and careful reviewers.
- **Is honest about checks:** exact commands, test counts, what CI confirmed, and what was not run.
- Includes tips for how things render on GitHub (diagram size, table width, page caching).

It works with the [Split PR agent skill](Split-PR-Agent-Skill), which uses it to write the description of each PR in a stack. For review comments, see the [PR review comment agent skill](PR-review-comment-Agent-Skill).

## Install

This skill lives on the wiki only (not tracked in git), like the [Scrum Master agent skill](Scrum-Master-Agent-Skill).

**For a person:** copy the text in "Skill file" below.

**For an agent:** save that text as `.claude/skills/write-pr-description/SKILL.md` in your local clone (or `.github/skills/write-pr-description/SKILL.md`). Do not commit it. Ask your agent: "write the description for this PR".

## Skill file

````markdown
---
name: write-pr-description
description: Write or improve a pull request description that reviewers, and people reading the code months later, can scan quickly: proposes the sections that fit the PR, a visual changes section with tests vs implementation, diagrams when the flow is hard to review, and honest test results. Use when opening a PR, when the user asks for a clearer description, or after a PR changes.
---

# Write a PR description

The description is for the reviewer now and for the reader later: someone investigating old code, or a future agent. With a lot of code being generated, it is the place that explains **what changed, why, and what was decided and rejected**, which the code does not show. Until the project has a docs folder, it is also the record.

## Start: propose the sections

Not every PR needs every section. Before writing, read the diff and propose which sections to include, one line each on why, and ask the user to confirm or change. If the user says "just write it", skip the proposal.

> I'd write: **Summary**, **Scope** (new feature, easy to over-reach), **Changes** (table by kind of change, plus a flow diagram because the retry logic is hard to follow), **How was this tested?**, **Notes for the reviewer**. I'd skip: Screenshots (no UI), Review guide (small PR). OK?

Rules of thumb for choosing:
- **Scope and out of scope:** a new task, an exploration, or any PR whose scope is big or unclear. Saying what is *not* included keeps it from being too ambitious.
- **Review guide:** large or multi-part PRs.
- **Screenshots or recordings:** UI changes only.
- **Index:** only when the description is long.
- **Collapsed details:** when the full detail is long.
- **A tiny fix:** Summary and How was this tested?, nothing more.

## Sections to choose from

1. **Banner.** A GitHub alert (callout), one or two sentences: `> [!WARNING]` for experimental, do-not-merge or a real risk; `> [!IMPORTANT]` for what every reviewer must read (a behavior change, breaking for other branches); `> [!NOTE]` for context such as "part 2 of 3" or "draft, comments welcome". `[!TIP]` and `[!CAUTION]` also exist and are rarely needed.
2. **Index.** One line of links to the sections. Only when the description is long.
3. **Summary.** What and why, in 1 to 3 bullets, and what it deliberately does not change.
4. **Related issue.** The task, the other parts if it is one of several PRs, the original large PR if this replaces it (as a reference only).
5. **Scope.** What is in, what is out and where it goes instead.
6. **Changes.** See below.
7. **Review guide.** Where to start and in what order ("the contract first, then the implementation next to its test"). How to read, not what to watch for.
8. **How was this tested?** The exact commands, test counts, what CI confirmed, and what was **not run** (⚠️). Update it when CI finishes.
9. **Screenshots or recordings.**
10. **Checklist.** The project's own, ticked only for what is true.
11. **Notes for the reviewer.** Open questions with alternatives and a recommendation, limitations, risks, what to look at closely.

## The Changes section

- **Say what kind of change it is, when that helps.** A table of categories with files and lines (`git diff --numstat`; the rows must add up):
  - separate **tests** from **implementation**, and show the share ("tests are 40% of the lines");
  - separate **mechanical** changes (renames, imports, formatting) from the real change;
  - skip the table when there is nothing useful to distinguish.
- **Propose diagrams and charts when they make review easier,** especially when the flow or the architecture is obscure: before/after structure, a sequence for a hard flow, the layers touched. A chart of proportions only if it adds something. Say in the proposal which diagram you suggest.
- For an API change: a table of **what this means for each area** (impact, what to do, what is not affected), an **old → new** table, and a collapsed `<details>` prompt people can paste into their coding agent ("change only what the compiler requires, no behavior change").

## Collapsed details for agents and deep readers

Humans scan the top; agents and careful reviewers want the complete picture. Keep the top short and put the full detail in collapsed blocks at the bottom:

```markdown
<details>
<summary>Details for reviewers and agents: file-by-file changes, decisions, commands</summary>

...
</details>
```

- Good candidates: the file-by-file list grouped by category, the design decisions with the alternatives that were rejected, the exact commands and outputs, the old → new table and the agent prompt.
- Make each summary say what is inside, so nobody has to open it to find out.
- **Never put the only copy of something a reviewer must see inside a collapsed block** (a warning, an open question, the scope). Those stay visible.

## Format

- **Bullets and tables over paragraphs.** Short lines, one idea each.
- **Use colour and callouts sparingly.** If everything is highlighted, nothing is. One callout per description, two at most, kept for what must not be missed. Coloured squares only to label the categories of one table, ⚠️ only for what was not done.
- **Emojis: functional only.** Use a small fixed set for status or severity (✅ done, ⚠️ not done or risk, ❌ failing, ⏳ later) and, if it helps, coloured squares to label the categories of one table. No decorative emojis, and none in headings: they make anchor links awkward and add noise.
- No padding, no repeated information between sections.

## Rendering on GitHub (check on the real page)

- **Diagram text shrinks to unreadable when a node is wide.** Short labels, two or three lines per box; put detail in a table below.
- **A table with three wide columns scrolls sideways.** Use two columns.
- Custom pie colours work with `%%{init: {"theme":"base","themeVariables":{"pie1":"#2e9e5b",...}}}%%`. Darken light slices so white labels stay readable.
- Check index anchor links (`[Changes](#changes)`) on the rendered page.
- GitHub caches the page. After `gh pr edit --body-file`, reload with a new query string (`?v=2`) before judging the result. Recheck numbers after every push.

## Rules

- Save the old description to a local file before replacing it.
- Do not add "generated by" footers or attribution lines unless the project asks. Follow the project's rules for crediting AI.
- Name people the way the team does (first names rather than handles); `@handle` only to notify.
- Be honest about uncertainty ("nothing is final", "not run locally"). Do not write "safe" without saying what was checked.
- Title: short and imperative, with the position when part of a stack: `Extract shared details (3/3)`.

## Tools

`gh pr edit N --body-file FILE` to update, `gh pr view N --json body -q .body` to read, `git diff --numstat BASE...HEAD` for counts.
````
