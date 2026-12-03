# PR description agent skill

> **Experimental.** This skill is a work in progress. Every suggestion for improvement is welcome: tell Steven, open an issue, or edit the page.
>
> You are **not required** to use it. It is proposed to help, and it might fit you or not. Feel free to work in your own way, and keep, change or drop whatever you like.

This page is the full text of an AI agent skill (`SKILL.md`) that helps you **write or improve a pull request description**. A good description helps the reviewer now, and helps whoever reads the code months later, including future agents. Until the project has a docs folder, the PR description is the record of what changed, why, and what was decided.

## What it does

- **Proposes the sections first.** Not every PR needs every section, so the agent suggests which ones fit (summary, scope and out of scope, changes, review guide, tests, screenshots, notes) and you confirm.
- **Makes the Changes section visual:** a table of change categories with files and lines, separating tests from implementation and mechanical changes from the real change, and diagrams or charts when the flow or architecture is hard to review.
- **Keeps it short and readable:** about 60 lines of visible text, bullets and tables instead of long text, colour and callouts used sparingly, functional emojis only. Each section shows its overview and folds its detail in a collapsed block right under it.
- **Adds a Test map** when a PR has many tests: one diagram of the user flow listing which behavior each test proves (see `test-map.md` below).
- **Is honest about checks:** exact commands, test counts, what CI confirmed, and what was not run.
- **Keeps line links true** after a rebase or a test reorder, with a small script (`remap-links.py` below).
- Includes tips for how things render on GitHub (diagram size, table width, page caching).

It works with the [Split PR agent skill](Split-PR-Agent-Skill), which uses it to write the description of each PR in a stack. For review comments, see the [PR review comment agent skill](PR-review-comment-Agent-Skill).

## Install

This skill lives on the wiki only (not tracked in git), like the [Scrum Master agent skill](Scrum-Master-Agent-Skill).

**For a person:** copy the text in "Skill file" below.

**For an agent:** save the three files below in `.claude/skills/write-pr-description/` in your local clone (or `.github/skills/write-pr-description/`): `SKILL.md`, `test-map.md` and `remap-links.py`. Do not commit it. Ask your agent: "write the description for this PR".

## Skill file

````markdown
---
name: write-pr-description
description: "Write or improve a pull request description that reviewers, and people reading the code months later, can scan quickly: proposes the sections that fit the PR, a visual changes section with tests vs implementation, diagrams when the flow is hard to review, a test map (user-flow diagram listing which behaviors each test proves), and honest test results. Use when opening a PR, when the user asks for a clearer description, or after a PR changes."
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

## Test map (in "How was this tested?")

When a PR adds more than a handful of tests, propose a **Test map**: one Mermaid diagram of the user flow where each step is a box listing its tests, so a reader sees which behaviors are covered without opening the code. Template, checklist and a worked example: [`test-map.md`](test-map.md).

- **One `classDiagram`, `direction LR`, all lines visible.** Not top to bottom (takes too much space), not split into an overview plus collapsed details. Small text is fine: readers zoom with GitHub's buttons.
- **Boxes = steps the user goes through**, numbered in flow order (Load → Edit → Save), plus branches (load error, save fails) and changes from outside (data changed elsewhere, another item opened). Wiring tests (factories, providers) get their own unconnected box.
- **One line per test:** `🟢 A20 · edited draft → user's text kept · L382`, i.e. marker, test label, situation → expected result, line number of the test. No test names: the line must say the behavior on its own.
- **Line markers:** 🟢 happy path · 🟠 edge case or guard (not a failure: a cap, a double tap, Save off until a real edit) · 🔴 error. Order inside a box: 🟢, then 🟠, then 🔴. Avoid ⚪, it disappears on light boxes.
- **Box colours (`style`):** 🟦 blue normal step · 🟥 red error · 🟨 amber change from outside · ⬜ grey wiring. Green is kept for happy-path lines only.
- **Arrows:** solid for the happy path, coloured blue and thicker; dotted for the rest; the `fails` and `retry` arrows red. Mermaid cannot style one arrow in a class diagram, so this uses `themeCSS` in the `%%{init}%%` line (selectors in the template). Keep every real arrow, even when it adds a column.
- **Legend above the diagram** (one line), plus links to the test files at the PR's head commit, since line numbers inside Mermaid are not clickable.
- Every new test appears once; say the total ("All 28 new tests"). A behavior tested in another PR of the stack gets a ⏳ line under the diagram.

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
- **Overview visible, detail folded, section by section** (not only at the bottom). Each section shows its overview and folds its detail right under it:

  | Always visible | Folded in place |
  |---|---|
  | Banner and stack table, Summary, Related issue | |
  | Changes: the kind table and the **Reading order** | Changes: the per-file / per-part bullets |
  | How was this tested?: one ✅/⚠️ summary line and the **Test map** | How was this tested?: commands, counts, mutation testing, review, CI details |
  | AI usage, Checklist, Notes for the reviewer | Decisions with rejected alternatives |

## Format

- **Bullets and tables over paragraphs.** Short lines, one idea each.
- **Use colour and callouts sparingly.** If everything is highlighted, nothing is. One callout per description, two at most, kept for what must not be missed. Coloured squares only to label the categories of one table, ⚠️ only for what was not done.
- **Emojis: functional only.** Use a small fixed set for status or severity (✅ done, ⚠️ not done or risk, ❌ failing, ⏳ later) and, if it helps, coloured squares to label the categories of one table. No decorative emojis, and none in headings: they make anchor links awkward and add noise.
- No padding, no repeated information between sections.
- **Keep the visible part short:** about 60 lines of visible text (the Test map diagram not counted) is a good budget, even for a large PR. When it grows past that, fold detail into `<details>` or cut it; do not add sections. Recheck the length after each update, since descriptions grow with every round of review.

## Rendering on GitHub (check on the real page)

- **Diagram text shrinks to unreadable when a node is wide.** Short labels, two or three lines per box; put detail in a table below. Exception: the Test map, where small text is accepted (see above).
- Mermaid CSS works on GitHub through `themeCSS` in the `%%{init}%%` line. The diagram is drawn in an iframe, so check colours by eye on the real page; edge classes are `relation edge-pattern-solid` / `edge-pattern-dotted`, and edge ids contain the box names.
- **A table with three wide columns scrolls sideways.** Use two columns.
- Custom pie colours work with `%%{init: {"theme":"base","themeVariables":{"pie1":"#2e9e5b",...}}}%%`. Darken light slices so white labels stay readable.
- Check index anchor links (`[Changes](#changes)`) on the rendered page.
- GitHub caches the page. After `gh pr edit --body-file`, reload with a new query string (`?v=2`) before judging the result. Recheck numbers after every push.

## Keep line links true after a rebase or a reorder

Links point to `blob/<sha>/...#L<n>` and the Test map lists bare `L<n>`. A rebase, a force-push or regrouping tests makes them point at the wrong lines, and a stack rebase breaks them in every PR at once.

- Run [`remap-links.py`](remap-links.py) on each body: `python3 -I remap-links.py <repo> body.md <old_sha> <new_sha> new.md`. It matches a test by its function name (tests move when regrouped) and other code through the diff, moves the links to the new head, and updates the line range written in the link text so text and anchor agree.
- Fix by hand what it prints as `UNMAPPED` or `APPROX` (a deleted file, a changed line), then diff old and new bodies before `gh pr edit`.
- Also refresh what a script cannot know: test counts, the stack table's line counts (`git diff --numstat`), and the CI line ("⏳ re-running" until CI finishes, then the real result, including any job rerun for a flake).

## Rules

- Save the old description to a local file before replacing it.
- Do not add "generated by" footers or attribution lines unless the project asks. Follow the project's rules for crediting AI.
- Name people the way the team does (first names rather than handles); `@handle` only to notify.
- Be honest about uncertainty ("nothing is final", "not run locally"). Do not write "safe" without saying what was checked.
- Title: short and imperative, with the position when part of a stack: `Extract shared details (3/3)`.

## Tools

`gh pr edit N --body-file FILE` to update, `gh pr view N --json body -q .body` to read, `git diff --numstat BASE...HEAD` for counts.
````

## test-map.md

The Test map template and its worked example (PR #452).

````markdown
# Test map: template and worked example

Used by the "Test map" part of `SKILL.md`. The example is the test map of PR #452 (session comment ViewModel), which the user approved on 2026-12-01. Copy its structure and its `%%{init}%%` line, then replace the boxes and lines.

## Checklist before publishing

- Every new test appears exactly once (count the 🟢🟠🔴 lines against the `@Test` count).
- Each line reads `marker label · situation → expected result · line`, about 40 characters at most.
- Line numbers point at the `fun` line of the test at the PR's head commit. After a rebase or a reorder, refresh them with `remap-links.py` (see `SKILL.md`).
- The test file follows the same steps in the same order, with a `// --- 1. Load ---` comment per step and a sentence after each label (see the `test-scenarios` skill), so the map and the file read alike.
- Inside each box: 🟢 first, then 🟠, then 🔴.
- Box colours (`style` lines) and arrow colours (`themeCSS`) match the legend above the diagram.
- Opened on GitHub with a fresh `?v=N`: arrows coloured, nothing missing, the last box may sit under the zoom buttons (fine).

## Example (PR #452)

### Test map

Boxes: 🟦 normal step · 🟥 error · 🟨 change from outside · ⬜ wiring. Lines: 🟢 happy path · 🟠 edge case or guard · 🔴 error, each **test · situation → expected result · line**. All 28 new tests.
Lines are in [`SessionCommentViewModelTest.kt`](https://github.com/DidYouStudy/App/blob/d2555a365c5090659c9b65eeb0c2699b083d64d5/app/src/test/java/com/android/sample/ui/sessioncomment/SessionCommentViewModelTest.kt), except *Helpers* ([`SessionCommentHelpersTest.kt`](https://github.com/DidYouStudy/App/blob/d2555a365c5090659c9b65eeb0c2699b083d64d5/app/src/test/java/com/android/sample/ui/sessioncomment/SessionCommentHelpersTest.kt)) and *Wiring* ([`SessionCommentViewModelFactoryTest.kt`](https://github.com/DidYouStudy/App/blob/d2555a365c5090659c9b65eeb0c2699b083d64d5/app/src/test/java/com/android/sample/ui/sessioncomment/SessionCommentViewModelFactoryTest.kt)).

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px"}, "class": {"padding": 4}, "themeCSS": ".relation.edge-pattern-solid { stroke: #2563eb !important; stroke-width: 3px !important; } path.relation[id*=LoadError], path.relation[id*=SaveFails] { stroke: #dc2626 !important; stroke-width: 2px !important; }"}}%%
classDiagram
  direction LR
  class Load["1. Load"] {
    🟢 A1 · log saved → focus + comment shown · L143
    🟢 A2 · no log → empty, no focus time · L163
    🟢 A22 · 4800 s → 1h 20m · Helpers L12
    🟠 A3 · unfinished interval → ignored · L232
    🟠 A21 · same event → not reloaded · L404
    🟠 A22 · under 1 min → 0m · Helpers L20
  }
  class LoadError["2. Load error"] {
    🟠 A38 · still loading → Save off · L416
    🔴 A14 · signed out → error, nothing read · L288
    🔴 A15 · event read fails → error, Save off · L303
    🔴 A16 · log read fails → error, no save · L318
  }
  class Edit["3. Edit the draft"] {
    🟢 A4 · user types → Save on · L175
    🟠 A13 · just loaded → Save off · L280
    🟠 A13 · only spaces changed → Save off · L268
    🟠 A5 · 501 chars typed → 500 kept · L188
  }
  class Save["4. Save"] {
    🟢 A6 · save → comment + metadata stored · L198
    🟢 A7 · empty draft → comment deleted · L242
    🟠 A6 · saved message → shown once · L220
    🟠 A8 · spaces around → trimmed · L256
    🟠 A18 · double tap → saved once · L352
  }
  class SaveFails["5. Save fails"] {
    🔴 A17 · fails → draft kept, retry ok · L335
    🔴 A19 · typing after fail → error hidden · L369
  }
  class LogChanged["6. Log changed elsewhere"] {
    🟢 A40 · untouched draft → follows comment · L453
    🟢 A20 · new interval → focus updates · L394
    🟠 A20 · edited draft → user's text kept · L382
  }
  class OtherEvent["7. Another event opened"] {
    🟢 A39 · other id → reset, old log ignored · L434
  }
  class Wiring["Wiring"] {
    🟢 factory → builds the ViewModel · L44
    🟠 recomposition → same instance · L61
    🔴 wrong type → clear error · L51
  }
  Load --> Edit : ok
  Load ..> LoadError : fails
  Edit --> Save
  Save ..> SaveFails : fails
  SaveFails ..> Edit : retry
  LogChanged ..> Edit
  OtherEvent ..> Load : reset
  style Load fill:#dbeafe,stroke:#2563eb,color:#111
  style Edit fill:#dbeafe,stroke:#2563eb,color:#111
  style Save fill:#dbeafe,stroke:#2563eb,color:#111
  style LoadError fill:#fee2e2,stroke:#dc2626,color:#111
  style SaveFails fill:#fee2e2,stroke:#dc2626,color:#111
  style LogChanged fill:#fef3c7,stroke:#d97706,color:#111
  style OtherEvent fill:#fef3c7,stroke:#d97706,color:#111
  style Wiring fill:#f3f4f6,stroke:#6b7280,color:#111
```
````

## remap-links.py

Remaps the line links of a description after a rebase or a test reorder (Python 3, no dependencies).

````python
"""Remap line references in a PR body from an old commit to a new one.

Usage: python3 -I remap-links.py <repo> <body.md> <old_sha> <new_sha> <out.md>

Run after a rebase, a force-push or a test reorder, once per PR: <old_sha> is the
commit the body links to now, <new_sha> the PR's new head. Prints every reference
it could not map exactly; fix those by hand.

- Blob links `blob/<old>/<path>#Lx[-Ly]`: the SHA becomes <new>, lines are remapped,
  and a line range in the link text (`[`load()` L113-L154](...)`) is updated to match.
- Bare `Lx` in test-map lines (`· ... · [Prefix] Lx`): the file comes from the
  "Lines are in [`File`](url), except *Prefix* ([`File`](url))" sentence.
- A line that is a `fun` declaration is matched by function name (tests may move);
  any other line is matched through a difflib alignment of the two versions.
"""

import difflib
import re
import subprocess
import sys

repo, body_path, old, new, out_path = sys.argv[1:]
# Files renamed between the two commits, old name -> new name (edit per use).
RENAMES = {}
cache = {}
report = []


def show(sha, path):
    """Returns the lines of path at sha, or None when it does not exist."""
    key = (sha, path)
    if key not in cache:
        try:
            out = subprocess.check_output(
                ["git", "-C", repo, "show", f"{sha}:{path}"], text=True, stderr=subprocess.DEVNULL
            )
            cache[key] = out.split("\n")
        except subprocess.CalledProcessError:
            cache[key] = None
    return cache[key]


def new_path(path):
    """Applies the file renames of the stack."""
    for a, b in RENAMES.items():
        path = path.replace(a, b)
    return path


def map_line(path, n):
    """Maps 1-based line n of path at old to the matching line at new."""
    a, b = show(old, path), show(new, new_path(path))
    if a is None or b is None or n > len(a):
        report.append(f"UNMAPPED {path}#L{n}")
        return n
    m = re.search(r"\bfun\s+(?:[\w.<>]+\.)?(`[^`]+`|\w+)\s*\(", a[n - 1])
    if m:
        name = re.escape(m.group(1))
        hits = [i for i, l in enumerate(b, 1) if re.search(rf"\bfun\s+(?:[\w.<>]+\.)?{name}\s*\(", l)]
        if len(hits) == 1:
            return hits[0]
    sm = difflib.SequenceMatcher(None, a, b, autojunk=False)
    best = None
    for i, j, size in sm.get_matching_blocks():
        if i <= n - 1 < i + size:
            return j + (n - 1 - i) + 1
        if i <= n - 1:
            best = (i, j, size)
    if best:
        i, j, size = best
        report.append(f"APPROX {path}#L{n} (changed line)")
        return j + size + (n - 1 - (i + size)) + 1
    report.append(f"UNMAPPED {path}#L{n}")
    return n


body = open(body_path).read()
url = rf"https://github\.com/DidYouStudy/App/blob/{old}/([^\s)#]+)"


def fix_link(m):
    """Rewrites one blob link with remapped lines."""
    path, frag = m.group(1), m.group(2) or ""
    lines = re.findall(r"L(\d+)", frag)
    mapped = [map_line(path, int(x)) for x in lines]
    frag2 = "#" + "-".join(f"L{x}" for x in mapped) if mapped else ""
    return f"https://github.com/DidYouStudy/App/blob/{new}/{new_path(path)}{frag2}"


# Default file and prefixes from the "Lines are in" sentence.
files = {}
sent = re.search(r"Lines are in .*", body)
if sent:
    s = sent.group(0)
    first = re.search(url, s)
    if first:
        files[""] = first.group(1)
    for p, f in re.findall(rf"\*(\w+)\* \(\[`[^`]+`\]\({url}\)", s):
        files[p] = f


def fix_map_line(line):
    """Remaps the bare `[Prefix] Lx` at the end of a test-map entry."""
    m = re.search(r"· (?:(\w+) )?L(\d+)\s*$", line)
    if not m or "github.com" in line:
        return line
    prefix = m.group(1) or ""
    path = files.get(prefix)
    if path is None:
        report.append(f"NO FILE for prefix '{prefix}': {line.strip()}")
        return line
    n = map_line(path, int(m.group(2)))
    return line[: m.start(2)] + str(n) + line[m.end(2) :]


body = "\n".join(fix_map_line(l) for l in body.split("\n"))
body = re.sub(url + r"(#L\d+(?:-L\d+)?)?", fix_link, body)
# Keep the visible line range of a link in step with its (remapped) anchor.
link = re.compile(
    r"\[([^\]\n]*?)\bL\d+(?:-L\d+)?([^\]\n]*)\]"
    r"\((https://github\.com/DidYouStudy/App/blob/[0-9a-f]{40}/[^)#\s]+#(L\d+(?:-L\d+)?))\)"
)
body = link.sub(lambda m: f"[{m.group(1)}{m.group(4)}{m.group(2)}]({m.group(3)})", body)
body = body.replace(old, new)
for a, b in RENAMES.items():
    body = body.replace(a, b)
open(out_path, "w").write(body)
print("\n".join(report) or "all references mapped exactly")
````
