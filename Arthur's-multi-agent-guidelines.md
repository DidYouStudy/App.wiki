# Multi-agent implementation

How to implement a DidYouStudy feature with several agents working in parallel. Read this when the user asks for a multi-agent, parallel, or subagent flow, or when the plan from step 2 splits into two or more pieces that don't depend on each other's code.

## Contents
- When to use it (and when not to)
- Roles and file ownership
- Choosing models
- Writing the spec
- Phases
- Keeping tests independent of the code
- Briefing templates
- Verification and review
- Mapping the result to commits
- Fallback without subagents
- Worked example

## When to use it

Multi-agent pays off when the work divides cleanly along the app's layers: for example a new repository plus Firestore rules plus a screen. It costs more than it saves when the change is small, when the pieces share most of their files, or when the design is still unclear. For a one-file fix or a change that touches a single layer, use a single agent and skip this document.

Use 2 to 4 working agents at a time; the reviewer runs afterwards and doesn't count. Every extra agent adds integration work for the orchestrator, and past four the coordination cost usually exceeds the speedup.

**The independent Test agent is for logic-heavy code:** validation, error mapping, state transitions, ranking and sorting, anything where "what is correct" is a real question. For pure layout composables or trivial wiring, the implementing agent may write the tests, and the reviewer checks them against the spec.

## Roles and file ownership

Each agent owns a disjoint set of files. Disjoint ownership is what makes parallel work safe: two agents never edit the same file, so there is nothing to merge.

| Role | Owns (may edit) | Must not touch |
|---|---|---|
| **Orchestrator** (the main agent) | The spec, contracts, shared files, git, the PR | Nothing is off-limits, but delegates implementation and tests |
| **Model agent** | `model/<feature>/` implementations, `firestore.rules` | Every test file, `ui/`, contracts |
| **UI agent** | `ui/<feature>/` (ViewModel and composables); reads the Figma frame it is building | Every test file, `model/` implementations, `firestore.rules`, contracts |
| **Test agent** | Every test file for the feature: unit tests under `test/`, instrumented tests under `androidTest/`, and hand-written fakes | Everything under `main/`. It reads the contracts only, never the implementations |
| **Reviewer** | Nothing: read-only | Everything (reports findings, never edits) |

Only include the roles the plan needs. A feature with no new data access has no Model agent. If the test workload is large, split the Test agent by layer (model tests, UI tests), still with the same spec-only rule.

**Why tests are separate:** an agent that writes the code and its tests together tends to write tests that restate the code. They pass because they mirror what was written, not because the behavior is right. Tests derived from a spec, by an agent that hasn't seen the implementation, can disagree with the code, and that disagreement is exactly the signal you want.

**Shared files belong to the orchestrator:** navigation (`Screen`, `Tab`, `NavigationActions`), repository providers, `build.gradle.kts`, `libs.versions.toml`, `README.md`, `AGENTS.md`. Agents report the change they need; the orchestrator makes it. This prevents the most common parallel conflicts.

**Contracts** are the interfaces and types the agents agree on: repository interfaces and their KDoc, data classes, error enums, ViewModel UI-state classes, navigation routes, and the `testTag` constants that UI tests will use. They are the seam between the layers, and between the implementers and the Test agent.

## Choosing models

Choose by how costly a mistake is and how clear the finish line is, not by how important a role sounds. Work with an ambiguous goal or an expensive failure (the spec, test design, complex code review) gets a stronger model. Work with a clear finish line (implementing against an agreed spec and contracts) uses a faster, cheaper one.

**Allowed tiers: Haiku, Sonnet, Opus. The Fable tier is never used, for any role, even when a task seems to call for it.** The top of the escalation ladder is Opus. If Opus can't solve something, bring it to the user instead of reaching for a higher tier.

| Role | Default | Escalate to Opus when |
|---|---|---|
| **Orchestrator** (spec, contracts, triage) | Opus | n/a, already at the top |
| **Model agent** | Sonnet | The task involves Firestore transactions, concurrency, or `firestore.rules` changes (a wrong rule is a security bug) |
| **UI agent** | Sonnet | Intricate state handling, or the Figma frame needs careful interpretation |
| **Test agent** | Opus for logic-heavy code, Sonnet for routine tests | n/a; keep it different from the implementers (see below) |
| **Reviewer** | **Sonnet only** | **Only when the code under review is complex** (see below) |
| **Mechanical helpers** (summarize Gradle output, check commit-title length, format checks) | Haiku | Never use for the spec, tests, or review |

**What counts as complex code for the reviewer.** The orchestrator decides before launching the review, and escalates the reviewer to Opus if the diff touches any of these:
- `firestore.rules`, authentication, or anything that decides who can read or write data;
- Firestore transactions, concurrency, offline synchronization, or data migrations;
- non-trivial algorithms or business logic, such as ranking, urgency scoring, sorting, or scheduling;
- state machines or flows with several interacting states;
- a large or cross-layer diff, roughly more than ten files or changes in `model/` and `ui/` together.

Everything else (straightforward repositories, screens, ViewModels with simple state, small fixes) is reviewed by Sonnet, and the escalation stays off. When in doubt about whether code is complex, say which criterion applies rather than escalating by feel.

Rules behind the table:

1. **Keep the checker independent of the maker.** A model tends to share its own blind spots. The Test agent is the main lever: it is Opus on logic-heavy code while the implementers are Sonnet, and it never reads the implementation. A Sonnet reviewer is the same tier as the Sonnet implementers, so its independence comes from its fresh context and from judging the diff against the spec, not from being a different model. Escalating to Opus for complex code gives a stronger and a different checker exactly where that matters most. A different model family would add more independence still (the repo's file headers already credit Gemini, Codex and Copilot), but that is a judgment call this skill has not measured.
2. **Lean on the other safety nets for simple code.** Because the reviewer is Sonnet by default, a simple change gets a lighter second opinion. The spec, the independent Test agent, the mutation spot-check, and CI carry more of the load there.
3. **Escalate on evidence.** Start implementers at their default. Move a task up to Opus after a failed attempt, or when a second review round still finds problems. If that doesn't resolve it, stop and bring it to the user.

The table uses tiers, not version numbers, because versions change often. Use the newest model in each allowed tier and check Anthropic's models overview for current IDs. Whether you can pick a model per agent depends on your tooling; in a plain chat session you get one model for everything, so apply rule 3 and let the user switch models between passes. Each file's `Co-authored-by:` header names the model that actually wrote it, so mixed-model runs stay visible.

## Writing the spec

The spec says what correct behavior is, without saying how to achieve it. It is the one input the implementers and the Test agent share, so everything depends on it being right. The orchestrator writes it in the plan step, as acceptance criteria plus the KDoc on the contracts, and **gets the user's agreement on it before any agent starts**. A wrong spec produces wrong tests and wrong code that agree with each other, which is the worst outcome.

For each contract function or behavior, state:
- inputs and the output or error each produces, including the error category;
- edge cases (blank, whitespace, missing, duplicate, already exists);
- invariants (what must not change);
- what happens on cancellation or storage failure.

Writing a spec often exposes a gap in the design. For example, a spec for `ProfileRepository.updateUsername(userId, username)`:

- Blank `userId` fails with `INVALID_USER_ID` and never reaches storage.
- Blank or whitespace-only `username` fails with `INVALID_USERNAME` and never reaches storage.
- On success the returned profile's `username` is the trimmed input, and its `uid` and `profilePictureUrl` are unchanged.
- Inner spaces are preserved ("Ada  Lovelace" stays as typed after trimming the ends).
- A storage failure returns a failure with `FIRESTORE_FAILURE`.
- Coroutine cancellation propagates and is not turned into a failed `Result`.
- **Open question:** what happens when the profile doesn't exist? There is no "not found" error category, so the spec forces a decision before anyone writes code: add one, or document that it surfaces as `FIRESTORE_FAILURE`.

## Phases

1. **Plan, spec and contracts (sequential, orchestrator).** Write the step 2 plan and the spec, get the user's agreement, then write and commit the contracts. Agents build against these, so they must be stable before anyone starts. A UI agent can then code against the repository interface with a fake, without waiting for the Firestore implementation. This also enforces the rule that ViewModels depend on interfaces and never on Firebase.
2. **Build (parallel).** The Model and UI agents implement; the Test agent writes tests from the spec at the same time. Neither side sees the other's files while building. Each works only inside its owned files, from its briefing.
3. **Integrate (sequential, orchestrator).** Collect the agents' results, wire up the shared files (navigation, provider), and read the combined diff.
4. **Verify (single run, orchestrator).** Run `./gradlew ktfmtCheck` and `./gradlew check`, plus `connectedDebugAndroidTest` when the feature is covered by instrumented tests. Only the orchestrator runs Gradle: concurrent Gradle runs in one checkout fight over the build directory and daemon locks. Then triage every failing test (see below) instead of reflexively fixing it.
5. **Review (independent, reviewer).** See below. Fix findings, then re-verify. Stop after two review rounds and bring anything still open to the user.
6. **Commit, PR and hand-off (orchestrator).** Follow steps 6 and 7 of the main skill, then finish with the hand-off checklist from step 9. In a multi-agent run, fill it from what the orchestrator verified itself, not from the agents' reports.

## Keeping tests independent of the code

- **Spec in, tests out.** The Test agent gets the spec and the contracts, and must not open implementation files under `main/`. It may read existing tests and test utilities to match the repo's style.
- **No test edits by implementers.** The Model and UI agents never create or edit test files. If they think a test or the spec is wrong, they say so in their report and change nothing.
- **Triage failures instead of bending tests.** A failing test is a signal about the code, the test, or the spec. The orchestrator compares the test with the spec:
  - the test matches the spec: the code is wrong, so the owning implementer fixes the code (given the failing output, not permission to edit the test);
  - the test contradicts the spec: the test is wrong, so the Test agent or orchestrator fixes it;
  - the spec is ambiguous: ask the user, update the spec, and let both sides follow.
  Never loosen, delete, or skip a test just to turn it green. If a test changes after it first failed, list the change and the reason under "Notes for the reviewer" in the PR.
- **Test the behavior, not the call sequence.** Prefer assertions on returned values, resulting state, and errors. Good seams are ViewModels against a hand-written fake repository, repositories against the Firebase emulator (`androidTest/`), and Compose UI tests derived from the Figma frame. Mocked-Firestore unit tests are fine for behavior the contract defines (validation, error mapping, "never touches storage when input is blank"), but a `verify` on exact internal calls just restates the implementation. Use `verify` only when the call is itself the specified behavior.
- **Traceability.** Each test maps back to a spec item, so the reviewer can see which spec items have no test and which tests answer to nothing in the spec.
- **Mutation spot-check (logic-heavy code).** After tests pass, pick two or three key behaviors from the spec. For each, temporarily break the implementation (remove the validation, drop the trim, swallow the cancellation), run the relevant tests, and confirm one fails. Revert every change and never commit them. A test suite that stays green when the behavior is broken proves nothing. Skip this if Gradle can't run here, and say so.

## Briefing templates

Agents start with no memory of this conversation, so a briefing has to carry everything they need.

**Implementer (Model or UI agent):**

```
Goal: <one sentence: what this agent produces>
Spec: <the behavior spec for this agent's part>
Acceptance criteria: <from the issue, narrowed to this agent's part>
Files you own (may create/edit): <explicit paths or directories>
Files off-limits: <everything else: contracts, shared files, ALL test files>
Contracts to build against: <paths to the interfaces/types, already committed>
Design reference (UI agent only): <Figma node ID or URL for each screen; see
  references/figma-check.md>. Read-only: never modify the Figma file.
Conventions:
  - MVVM: ViewModels depend on repository interfaces, never import Firebase.
  - Add clear comments to every new class and function.
  - Put a `Co-authored-by:` comment at the top of each file you create or
    modify, naming the model you are.
  - Do not create or edit any test file. If you think a test or the spec is
    wrong, report it; do not change it.
  - Do not run git commands and do not commit. The orchestrator handles git.
  - Do not run Gradle. The orchestrator runs all builds and tests.
  - Do not edit sigchecks/ or generated code.
Deliverable: a short report listing (1) files changed, (2) anything you were
unsure about or could not do, (3) any change you need outside your files.
```

**Test agent:**

```
Goal: write tests that define correct behavior for <feature>, from the spec.
Spec: <the behavior spec: inputs -> outputs/errors, edge cases, invariants>
Contracts: <paths to the interfaces, KDoc, UI-state classes, testTag constants>
Files you own (may create/edit): <test paths, including fakes>
Do NOT open implementation files under main/ other than the contracts above.
Write the tests as if the implementation does not exist yet.
Cover: the success path, every failure and validation path, each edge case and
invariant in the spec.
Prefer behavior-level assertions (returned values, state, errors). Avoid
verifying internal call sequences unless the call is itself the specified
behavior.
If the spec is ambiguous or looks wrong, do not guess: list the question.
Conventions: comments on every test, `Co-authored-by:` header naming the model
you are, no git, no Gradle, don't edit sigchecks/ or generated code.
Deliverable: (1) files written, (2) a map from each test to the spec item it
covers, (3) spec items you could not test, (4) spec questions.
```

If any agent needs a contract changed, it stops and reports rather than editing the contract. The orchestrator updates the contract, then informs any agent whose work depends on it.

## Verification and review

**Treat each agent's report as a claim, not evidence.** An agent saying "tests pass" or "done" proves nothing, because agents were told not to run Gradle and can be wrong about code they wrote. The orchestrator reads the actual diff and runs the real checks. If checks can't run in this environment (no `google-services.json`, no Android SDK, no emulator), say so plainly and list what the user still has to run.

**The reviewer works from a fresh context, on Sonnet unless the code is complex (see Choosing models).** Give it the diff, `AGENTS.md`, the spec and acceptance criteria, the Figma node IDs for UI work, and nothing about how the implementers reasoned, so it isn't anchored on their assumptions. Ask it to check specifically:
- Layering: no Firebase import in any ViewModel or screen, no repository implementation referenced from `ui/`.
- Test quality: tests derive from the spec (use the Test agent's traceability map) and cover success, failure, edge cases and invariants. Flag spec items with no test, tests tied to implementation details (exact call sequences, internal names), and any test that changed after its first failure. Instrumented tests exist where the feature touches Firestore or UI.
- Test independence: no test file was edited by an implementer, and no test was loosened to pass.
- Firestore rules: any new collection or access pattern has a matching rule, and the rule isn't broader than the feature needs.
- Conventions: comments on new classes and functions, credit headers on every changed file, no edits under `sigchecks/` or generated code.
- Figma: for any UI change, run the check in `references/figma-check.md` against the frame for each changed screen and report the element/state/navigation table. The reviewer needs the Figma node IDs in its briefing. It reads the design and the code only, never edits either, and says plainly what it could not verify visually.
- Scope: the diff does one bounded thing and nothing unrelated slipped in.

The reviewer returns findings only. The orchestrator decides which to act on and makes the fixes (or delegates a fix to the owning agent).

## Mapping the result to commits

Commits follow the logical change, not the agent that wrote it, and each stays atomic and green. Tests are written independently but committed with the code they cover:

1. Contracts: `feat(<scope>): Add <Thing> repository interface`
2. Model implementation with its tests, plus rules if needed
3. ViewModel and UI with their tests
4. Instrumented tests (when they can't ride along with the code they cover)

The orchestrator stages files by name, never `git add .`. Commit messages carry no AI credit; credit lives in the file headers each agent added.

## Fallback without subagents

If the environment has no way to spawn agents (plain chat, for example), you cannot get real independence inside one context, so be honest about that and get as close as you can:

- Run the roles one after another in this order: spec (agreed with the user), contracts, **tests**, then implementation, then a separate review pass. Writing the tests before the implementation is the next best thing to a separate author.
- Write the tests without looking at or planning the implementation, and don't edit them to pass. If one fails, triage it against the spec as above.
- For real independence, the user can open a second, separate chat session: give one session only the spec and contracts to write tests, and the other the spec and contracts to implement, then bring both back together for integration and the failure triage.

## Worked example

Feature: persisting group study sessions (the model PR from a larger group-sessions feature).

- **Orchestrator:** writes the spec (who can read, who can write, what "open" means, error for blank host id), gets the user's agreement, then commits `GroupSession`, `GroupSessionRepository` (with KDoc) and `GroupSessionError`.
- **Model agent:** `GroupSessionRepositoryFirestore`, and `firestore.rules` for `groupSessions/{id}` (signed-in users read, only the host writes). Writes no tests.
- **Test agent:** from the spec and the interface only, writes unit tests for validation and error mapping, plus `androidTest/` repository tests against the Firebase emulator, including a rules test that a non-host write is denied.
- **UI agent:** not needed in this PR.
- **Orchestrator verifies:** runs the checks, triages any failure against the spec, then breaks the host-only rule and the "open sessions only" filter in turn to confirm a test fails each time, and reverts.
- **Reviewer:** checks that the rule is no broader than "read if signed in, write if host", that every spec item has a test, that no test was weakened, and that the repository never leaks Firebase types through the interface.
- **After merge:** remind the user that `firestore.rules` must be deployed manually with `firebase deploy --only firestore:rules`.
