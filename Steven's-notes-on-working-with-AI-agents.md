# Steven's Notes on Working with AI Agents

> **Personal log & still evolving.** I keep these notes mainly to track my own experience, habits, and skills while working with AI agents—feel free to read along, take what helps, ignore what doesn't, and tell me what to improve. _Last updated: December 2026._
## My skills

I did not have explicit skills at first. Then I realized I might be repeating the same things to the agent over and over. Thanks to my teammates' feedback, I took the time to write them down as explicit files, so they can be reused and shared.

| Skill | What it helps with |
|---|---|
| [Split PR agent skill](Split-PR-Agent-Skill) | Propose, and then build, a stack of small PRs from a large change |
| [PR description agent skill](PR-description-Agent-Skill) | Clear, visual PR descriptions |
| [PR review comment agent skill](PR-review-comment-Agent-Skill) | A readable template for review comments |
| [Test scenarios agent skill](Test-Scenarios-Agent-Skill) | Design test scenarios before writing tests, and check what tests prove |
| [Android PR review agent skill](Android-PR-Review-Agent-Skill) | Review a PR for correctness, MVVM boundaries and test coverage |
| [Scrum Master agent skill](Scrum-Master-Agent-Skill) | Help the Scrum Master with task assignment, the task graph and the review groups |

## Models & Agents choice

- **From what I heard on web and my own experience, models do behave differently** between companies (GPT, Gemini, Claude) and inside one company (Sonnet and Opus, for example). The reasoning effort changes the result too of course. 
- **Each one has its own characteristics**. 
  - **GPT (OpenAI)**: Always very efficient: if you define the task carefully, it accomplishes it really well, which is why it's praised for well-defined backend tasks, deep scientific knowledge, and strong Computer Use on macOS. With **GPT 6.3 Astra**, it has caught up on front-end design and pretty much everything else: it's strong *and* cheap, and it now speaks much more naturally than earlier GPT models. Some people still find it over-defensive, but that has always been the GPT family's style, and I'm not sure it's a bad thing for work that needs careful behavior or has safety requirements.
  - **Gemini (Google)**: Stands out for its strong multimodal capabilities, generous usage limits (plus a great student discount), and a remarkably natural, human-friendly writing style—consistently ranking at the top of Text Arena. Their latest frontier lineup (Carbon, Argon, Hydrogen) has also become fiercely competitive. In my own workflow, though, I didn't find it that useful (see the cold reader below).
  - **Claude (Anthropic):** Widely praised among developers for both back-end logic and front-end visuals. A big part of the appeal is the harness (Claude Code, especially the CLI)—it feels very mature, communicates clearly, and has powerful features like subagents and dynamic workflows (I'm still learning my way around them, though). For me personally, it's the ecosystem I enjoy working in the most.

I think everyone can find the assistant that fits their needs and tastes.

* Personally, I still start from Claude out of habit: Opus is my orchestrator, and its formatting, diagrams, and natural phrasing read really well. I'm not sticking to one though: I mix models in one workflow, giving each the part it's best at (see below). Outside the project, I now use GPT 6.3 Astra for a lot of my personal work, since it's cost-efficient, natural, and good at almost everything.

* My rule of thumb on the project: Opus 5.5 at medium or high effort for usual tasks (discussions, coding, and reviewing), and Sonnet 5.5 (medium/high) only for small fixes. This hasn't changed since the project ended, simply because I haven't worked on anything big since then.

* Agents/Harnesses also feel different across IDEs and workspaces. At the beginning, I only used the built-in Gemini chat in Android Studio. I'm not sure about all the details, but it felt like it gave me fewer choices and a less convenient experience—for example, it didn't offer the latest Gemini models. Antigravity is clearly a better choice if you're working with Gemini.

* My setup: I moved from Claude Desktop to the CLI. With Ghostty I keep up to five named sessions side by side and talk to them with voice input. It's simpler to manage and has less overhead than the desktop app, and honestly it also just feels more geeky and fun. Just a personal preference.

## Working habits

- **Finding the balance on upfront discussion:** There's no clear boundary for how deep to discuss before coding, and I'm still experimenting with it. Discussing every detail in the abstract is tough without code in front of you—and for routine plumbing (like wiring or standard repository implementations), talking through every line takes longer than just writing it. For those clear tasks, I let the agent read the sprint ticket, give a short summary, and implement while I review the code at the end. I save the deeper upfront discussions for core design decisions—like shaping our calendar Event data class or figuring out offline behavior—where I'll investigate with the agent and open PRs to align with teammates first.
- **Dictate messy thoughts, read clean output (highest I/O throughput):** Whenever possible, I use speech-to-text (not live voice chat). Speaking unstructured thoughts and quickly reading the model's organized response gives me the highest input/output throughput—especially when my idea is already clear. I don't have to waste time structuring my sentences beforehand, which saves a ton of effort. (Edit: Yoo is xqc's viral clips prooving that dictation is really more efficient ?)
- **Let AI handle PR descriptions & team communication:** Instead of writing or editing PR descriptions manually, I let the agent draft them using our PR description skill (linked on this page) and just tell it what to tweak—like adding more visuals or clarifying a point.
- **Keep Figma in sync as part of the task:** every new UI state gets a frame on both the Mockup page (light and dark) and the Testing page (with its test tags). When the code and the design differ slightly, I usually update the design to match the code rather than the other way around.
- **Run tasks in parallel:** while one feature runs (Codex implementing, CI on the emulator), I open a second session on another task, ideally an orthogonal one that touches different files.
- **Dig deeper into unfamiliar mechanics:** Whenever I hit something I don't fully understand under the hood—like Firestore's offline behavior—I keep asking follow-up questions until I actually grasp how it works.
- **Code review, ownership & testing:**
  - _Fresh-context review:_ Since I already implement with Opus, I spin up a fresh session with Opus (high effort) to review without bias—I tried two smaller subagents once and the results weren't great. I have it sort findings by priority so I can cherry-pick what actually matters (usually P0, P1, and a few P2s), and I use the PR review comment skill on this page when reviewing teammates' PRs.
  - _Balancing ownership:_ When we aren't pressed for time, I actually enjoy digging into detailed code reviews. Lately, though, with heavier sprints and less time and energy to dissect everything, I've caught myself skimming over complex logic more than I'd like—something I want to be more intentional about going forward.
  - _How I own a change now:_ I read the diff on GitHub once the draft PR is up (I find it much easier than Android Studio's diff view), guided by 2–4 "hotspots" and three "check yourself" questions the agent prepares (e.g. "why doesn't the spinner block the week arrows, and which change would break that?"). If I can't answer one, that's the part I read closely. I then write **What I verified** in my own words, including when I only skimmed part of it—honest beats impressive there.
  - _When a teammate reviews my PR:_ I let the agent sort each comment into worth it / partly / decline, and check the reviewer's *reasoning*, not only the conclusion. On #452 a reviewer said an `ensureActive()` was redundant because `first()` is cancellable. Digging in, I learned the check actually comes from the upstream flow, and since our repository interfaces only promise a `Flow`, I kept it as a guard. We both ended up with a more precise answer than my first instinct ("it's harmless").
  - _Testing & next experiments:_ I used to let the same agent write tests after the implementation, though recently I've started having it write tests before coding—especially when the interfaces are already defined. That said, applying TDD blindly isn't great, so I still need to refine how I use it. Right now, I don't closely track every edge case the agent covers, and I realize I'm missing a clear mental model or checklist of common Android edge cases (e.g., offline/online transitions, screen rotation, spamming buttons). We didn't have a team-wide edge-case checklist, so I wrote one and shared it as the [Test scenarios agent skill](Test-Scenarios-Agent-Skill). Beyond that, I wanted stronger verification, so I now run mutation testing (PIT) locally on the classes I change. Two things I learned: on Compose screens, most surviving mutants are compiler plumbing, and a rule of thumb that helps me is "a *negated conditional* on a line with no `if`/`when`/`&&`/`||`/`?:` is generated code, not a test gap". And it needed a fix to run on Robolectric screen tests at all (see below).


## No Silver Bullet

- Even with a model as capable as Opus, I still can't get everything I want in a single prompt or one-shot chat—iteration and human steering are still essential. **For now**: these models are really impressive and keep getting better, so this is temporary. Once a model is really good, many of these problems simply stop existing (see the takeaways below).
- I ended up pouring a ton of time into all of this. I genuinely love software engineering and get really into it, but spending 25 to 30 hours a week on it was way too much—I definitely need to dial it back since I've been neglecting my other courses 😭.

## General Takeaways

- **Trying the best models at least once is worth it** just to see what they are actually capable of. A lot of roadblocks I ran into disappeared simply by switching to a stronger model, which ended up saving me hours of frustration.
- **Models and harnesses are absorbing the tricks we used to rely on.** Agents are smart enough now to infer your intent and plan on their own, so a lot of early prompt engineering, manual context tricks, and even popular custom skills/plugins are gradually becoming obsolete—providers naturally bake common workflows straight into the harness to make the tool easier for everyone. As the saying goes: "If you learn slowly enough, you don't have to learn." Many of the problems I worked around simply don't exist anymore with a better model.
- **The best model changes very quickly.** A few months ago I'd have said GPT writes mechanically and Claude is clearly ahead on front-end; GPT 6.3 Astra changed that. A new model can change how you work, or even which subscription is worth paying for, so I try to stay aware of that and not treat my current choice as fixed.

## My Feature Procedure (Sprint 6–7, November 2026)

> **Still personal.** I tried this on my own tasks first (#326, #327). Nothing here is a team rule. What held up and what didn't is right after the description.

I'm building one standard procedure for a feature, from the issue to the PR. Each model does what it's good (and cheap) at, and I stay the owner of the code.

```mermaid
flowchart TD
  A["Issue"] --> B["Plan and discuss<br/>Opus + me"]
  B --> C["Tests first, per slice<br/>Opus"]
  C --> D["Implement<br/>Codex"]
  D --> E["Format, lint, unit tests<br/>Haiku runs them"]
  E -- "fail" --> D
  E -- "pass" --> F["Review<br/>fresh Opus, high effort"]
  F --> G["Ownership brief<br/>+ PR description"]
  G --> H["Draft PR<br/>emulator tests on CI"]
```

I approve three times: the plan, the test scenarios, and the final change before it is pushed.

**Why this mix of models?** Mostly from my own feeling and what I've read, not a benchmark:
- **Claude Code + Opus as the coordinator:** the harness is very well suited to workflows: subagents, hooks, and even calling other CLIs like Codex. Opus also communicates clearly, better than GPT models in my experience, which matters most for planning, reviewing and explaining.
- **Codex CLI (GPT models) for implementation:** GPT models are known to be strong at backend work, and once the plan and tests are fixed, implementation is a well-defined task where that shows. Opus still writes the tests, so the model that implements is not the one that defines "done".
- **Gemini as a reader:** in Text Arena and in feedback from other users, Gemini reads as more natural and human, with strong multimodal skills and broad world knowledge. So I tried it as a "cold reader" of the summaries meant for humans. It's still technically in the workflow, but in my experience it isn't that useful (see the table below).
- **Haiku for running checks:** cheap and fast for reading long test logs and reporting only the failures.

**What I'm trying in each step:**
- **Planning:** the agent looks up the facts itself and only asks me for decisions, in rounds of numbered questions with a recommended answer for each, so I can often just say "yes".
- **Testing:** tests come before the code, in 2–3 small slices (happy path first, then failures and edge cases) instead of all at once. I wrote a personal Android edge-case checklist (failures and offline, sign-out and account switch, rotation vs. process death, double taps, time boundaries like midnight). I also run mutation testing locally on the changed classes, to see whether the tests really catch bugs.
- **Implementation:** once the plan and tests are fixed, Codex implements and is not allowed to change the tests. Formatting, lint and unit tests run locally; emulator tests only run on CI.
- **Reviewing my own change:** a fresh Opus session at high effort checks it against the issue (missing or extra behavior) and our standards, and has to find the one fact that makes the change safe, then prove it by running code.
- **Ownership and PR description:** instead of reading every line, I get an "ownership brief": what changed for the user, architecture changes, the data flow, every condition with the test that proves it, 2–4 places worth actually reading, and the impact on other branches plus follow-up ideas. The PR description keeps our template, with the long parts collapsed. Gemini also reads it as a "cold reader" to check whether someone without our context understands it.
- **Reviewing teammates' PRs:** a short brief first so I understand the PR, then a list of findings where I choose what to raise, a "What I checked" section at the end (tests, CI, whether I ran the app), and inline comments drafted as a pending GitHub review that I edit and submit myself.
- **Guardrails:** small scripts and hooks instead of more instructions. For example, the agent cannot run `git add .` and has to ask before pushing.

**Skills I'm trying from other people:**

| From | Skills | How I use them |
|---|---|---|
| [pstack](https://github.com/backnotprop/pstack) | `teach`, `how`, `why`, `ketchup`, `unslop`, `bro` | Installed as they are: explain a PR or subsystem step by step, catch me up after a long run, cut AI-sounding prose |
| [pstack](https://github.com/backnotprop/pstack) | `blast-radius`, `correct` | Ideas folded into my reviewer: find and prove the one fact a change is safe because of; turn repeated mistakes into checks |
| [Matt Pocock's skills](https://github.com/mattpocock/skills) | `tdd`, `grilling`, `code-review`, `pr`, `retro`, `git-guardrails-claude-code` | Ideas folded into my procedure: tests in vertical slices, decision rounds with recommended answers, review against the spec and the standards, "one-way or two-way door" merge risk, retros, git safety hooks |
| [Matt Pocock's skills](https://github.com/mattpocock/skills) | `writing-for-agents` | Reading: how to write skills and AGENTS.md that agents follow reliably |

### What held up after the first real runs

| Part | What happened |
|---|---|
| ✅ Decision rounds with a recommended answer | Fast: most rounds were a "yes" plus one or two questions back from me |
| ✅ Tests first, red for the right reason | Codex couldn't touch them, and the "already passing" tests guarded behaviour I would otherwise have broken |
| ✅ Fresh reviewer that runs code | It found the one real gap in #327: nothing proved that touches go *through* the loading spinner. It made the spinner swallow touches and showed all 26 screen tests still passed, so we added the missing test |
| ✅ Mutation testing | Kills every behaviour mutant on the lines I changed. It works on Compose screens too, after a Robolectric classpath fix: PIT was missing AGP's `test_config.properties` |
| ⚠️ Cold reader (Gemini) | Not that useful: a few unclear sentences caught per run, but 2–3 of every 6–7 findings were wrong (#326, #327, #76). Since it's a low-impact step anyway, I didn't bother replacing it before the project ended |
| ⚠️ Slices | For a small change one slice was enough; I expect slices to pay off on bigger features |
| ⚠️ Scope | A small related fix (a retry race in the same ViewModel) crept into #327's PR. I kept it, but as a decision written in the PR, not as an accident |

## What the M2 Feedback Taught Me (and What I Automated)

The M2 grading feedback on my PRs and reviews was fair: most points were things I knew but skipped in heavy weeks. Instead of promising myself to "be more careful", I tried to turn each one into something that doesn't rely on my memory, preferring structure, then a script, and a written rule last.

| Feedback (M2) | What I do now |
|---|---|
| Labels and milestones missing on my PRs | The agent copies them from the linked issue when it opens the PR |
| AI usage said what the agent wrote, never what *I* checked; a draft note left in a merged description | **What I verified** stays a ⏳ placeholder until I write it myself, and a check refuses "ready" while any placeholder is left |
| A SonarCloud issue left at merge | The same check reads SonarCloud's open issues for the PR |
| Merged after commits that followed the approval; threads left unresolved | The same check requires an approval on the latest commit and zero unresolved threads before merge. I'm also proposing to the team to let GitHub enforce both on `main` |
| Keys written inline (Firestore fields, a navigation argument) | A guard warns on every *added* line that types a key as a string. The existing ones on `main` became a task (#376) |
| Scope creep (backup policy, an unused data file) | A guard warns when the diff touches files that aren't in the plan, so it's a decision, not a surprise |
| Review points as a numbered list in the body | Every point with a line goes inline and starts with **blocking:**, **suggestion:** or **nit:** |
| Bare LGTM, including once without checking my points were fixed | My approval template lists what I checked and each earlier point (fixed in which commit, or trade-off accepted) |
| Two of my reviews didn't count (later pushes dismissed them) | A small Telegram bot pings me when a PR I approved gets new commits, so I re-approve |

The "check" is one script, `pr-hygiene.sh <PR number>`. It prints ✅/⚠️/❌ for labels, milestone, linked issue, "What I verified", leftover placeholders, a screenshot when UI files changed, approval on the latest commit, unresolved threads, CI and SonarCloud. I run it on my own PRs before "ready" and on the PRs I review (its ❌ lines become review points). Happy to share it if it helps anyone.

## Where I Ended Up (December 2026)

The course project ended on December 11, 2026, and what to explore next is honestly out of its scope, so I'll stop here. A few closing thoughts:

- **Shared with the team:** the Android edge-case checklist ([Test scenarios agent skill](Test-Scenarios-Agent-Skill)) and the "What I checked" section ([PR review comment agent skill](PR-review-comment-Agent-Skill)). Branch protection on `main` was partly adopted.
- **What still blows my mind:** how fast models improve, and how cheap they've become while getting better. Low cost *and* efficient is the part I didn't see coming.
- **What worries me:** the software engineering job itself. I'm not following the market closely, but from what I read online, teams need fewer people, it's hard for juniors right now, and seniors keep their jobs but are more exhausted, often taking over the work of colleagues who were laid off. I haven't seen much positive news on that side yet.

Thanks for reading—feedback and ideas are always welcome!
