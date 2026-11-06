# DidYouStudy feature flow

A guided flow from idea to merged PR. It is a default path, not a rigid checklist: skip any step that doesn't apply (a typo fix needs no Figma check, a pure refactor may need no new tests), and say briefly which steps you skipped and why.

Repo conventions live in `AGENTS.md` and `.github/pull_request_template.md`. Read `AGENTS.md` at the start of any task in this repo, since it may have changed since this skill was written. If it conflicts with this skill, `AGENTS.md` wins for architecture and definition of done, and this skill wins for branch and commit format.

## 1. Requirements

Understand the goal before touching code, because rework after a wrong guess is the most expensive kind.

- Find the task: the Scrum board issue and its acceptance criteria. Ask the user for the issue number if it isn't given, since the PR must say `Closes #N`.
- For UI work, look at the Figma frame for the screen up front (file and node IDs are in `references/figma-check.md`), so you build toward the design instead of discovering the gap at review. The PR checklist requires the UI to match Figma.
- Ask clarifying questions when the acceptance criteria leave real ambiguity. Ask only what you cannot infer from the code or README.

**Bug fixes:** confirm the bug exists before fixing it. Locate the code the report describes and check that the described path really exists (a report about "saving X" may describe code that was never written). Reproduce the problem with a failing unit test first, then fix it, so the test proves the fix. If the premise doesn't match the code or you can't reproduce it, stop and tell the user what you found instead of guessing at a fix. A fix that targets the wrong thing hides the real problem.

## 2. Plan

State a short plan before coding and get the user's agreement on anything non-obvious.

- Decide which layer each piece belongs in. `model/` holds data and repositories (Firestore, Location, ...). `ui/` holds screens and ViewModels.
- Define repository **interfaces** first. ViewModels depend on interfaces and never import Firebase or a repository implementation. Firebase appears only in `model/` repositories. This keeps ViewModels unit-testable without emulators.
- Check whether the feature needs new Firestore access. If so, `firestore.rules` changes in the same PR (it is the source of truth; never edit rules in the console).
- Keep the change to one bounded, reviewable PR. If the plan spans unrelated areas, propose splitting it into several PRs before starting.
- For logic-heavy code (validation, error mapping, state changes, ranking), write down the expected behavior before coding: inputs, outputs or errors, edge cases, and what must not change. Get the user's agreement on it. Tests are derived from this spec, so they define correct behavior instead of echoing the code.
- Plan the commit sequence: each commit should be one logical step (see step 6).
- Decide whether to implement with one agent or several. Use several only when the plan splits along the layers into independent pieces (for example repository + rules + screen), or when the user asks for it. Say which you chose and why. For multi-agent, read `references/multi-agent.md` before step 4.

## 3. Branch

Create the branch from an up-to-date `main`, named `type/feature`:

- `type` is one of `feat`, `fix`, `refactor`, `test`, `docs`, `chore`.
- `feature` is a short kebab-case description.
- Examples: `feat/study-session-list`, `fix/profile-save-crash`, `chore/remove-sample-app`.

## 4. Implement

If you chose a multi-agent flow in step 2, follow [multi-agent.md](https://github.com/DidYouStudy/App/wiki/Arthur's-multi-agent-guidelines) for roles, file ownership, briefings, and review; the rules below still apply to every agent. Otherwise implement directly:

- Follow the MVVM separation from step 2.
- Never edit anything under `sigchecks/` or generated code.
- Add clear, appropriate comments to every new class and function.
- Credit AI contributors at the top of each file you create or modify, in the style already used in the repo (a `Co-authored-by:` comment line naming the model that actually wrote the change). This is where AI credit goes; see step 6 for why it stays out of commit messages.
- When you refer to code in conversation, always give the file and line number.

## 5. Test and verify

All new code comes with unit tests. Derive them from the spec (or the acceptance criteria), not from the implementation you just wrote: a test that restates the code passes whether or not the behavior is right. For logic-heavy code, write the tests before the implementation. Assert on results, state and errors rather than on exact internal call sequences, and don't loosen a test just to make it pass. Keep tests with the code they cover so each commit stays green.

Cover the success path as well as the failure and validation paths. A test suite that only checks rejection of bad input leaves the main behaviour unproven.

- Unit tests go under `app/src/test/`, mirroring the `main` package structure (e.g. `ui/profile/` tests in `test/.../ui/profile/`).
- Before opening the PR, run and fix until green:
  1. `./gradlew ktfmtCheck` (formatting)
  2. `./gradlew check` (unit tests + lint)
  3. The emulator tests (`./gradlew connectedDebugAndroidTest`) when the feature is covered by instrumented tests (Firestore repositories, UI under `androidTest/`). Run them yourself as described under "Emulator tests" below; don't leave them for the user or CI to discover.

  CI runs the same checks plus emulator tests and Sonar coverage, so a failure here is a failure there. Read failing tests carefully and iterate; don't weaken a test to make it pass.
- **UI changes also get a Figma check.** Before the PR, compare the screens you built or changed against the design, following `references/figma-check.md`, and keep its result for the PR. This catches missing elements, states, and navigation that unit tests can't see.
- If you can't run Gradle in your environment (for example no `google-services.json`, which is not committed), say so plainly and list which checks the user still has to run. Never claim checks passed that you didn't run.

### Emulator tests

Instrumented tests only prove something when they actually run, and they need two emulators: the Android emulator for the app and the Firebase emulator for Auth and Firestore.

**Who runs them.** The orchestrator does (in a single-agent flow, that is you). The Test agent in a multi-agent flow only writes the instrumented tests; it never starts an emulator or runs Gradle, which keeps the rule in `references/multi-agent.md` intact that only the orchestrator runs Gradle. Run the emulator tests after the pieces are integrated and the other checks pass. If they fail, triage each failure against the spec as described in `references/multi-agent.md` instead of editing the test to pass.

**Procedure.**

1. Check prerequisites: `adb`, `emulator -list-avds` (use the AVD named in `AGENTS.md` or the README, otherwise the first one listed), `firebase --version`, and a local `google-services.json`. If something is missing and can't be installed, stop here and report the emulator tests as not verified. Don't skip silently, and don't claim a pass.
2. Start the Firebase emulator in the background with `firebase emulators:start`, using the repo's `firebase.json`, and wait until its ports answer before moving on.
3. Start the Android emulator headless in the background, for example `emulator -avd <name> -no-window -no-audio -no-snapshot-save &`. Run `adb wait-for-device`, then poll `adb shell getprop sys.boot_completed` until it returns `1`. A booting emulator makes tests fail for reasons unrelated to the code.
4. Run `./gradlew connectedDebugAndroidTest`.
5. Note the command, pass and fail counts, and for each failure the test name and the relevant output. For tests derived from the spec, name the spec item each failure maps to.
6. Tear down: `adb emu kill` and stop the Firebase emulator process, so nothing is left running. Do this even when the tests failed.

## 6. Commits

Start from the real changes, not from the user's description of them. Run `git status` and `git diff` first, and write commit messages and the PR description only for changes you have actually seen. If the working tree is clean and there is nothing on the branch beyond `main`, say so and ask what the user meant, rather than inventing a diff.

Every commit is **atomic**: one logical change that builds and passes tests on its own. This makes review and `git bisect` tractable. If a commit needs "and" to describe it, split it.

Format:

```
type(scope): Imperative subject, max 50 chars

Short description of what changed and why, wrapped at 72
characters. Skip the body only when the subject says it all.
```

- **Type** is the same set as branch types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`. Pick the one that matches this commit, which may differ from the branch type (a `feat/` branch can contain `test` and `docs` commits).
- **Scope** is the area touched, lowercase, usually a package name: `auth`, `profile`, `preferences`, `settings`, `dashboard`, `calendar`, `groupsession`, `navigation`, `theme`, or `firestore`, `ci`, `build` for non-UI work.
- **Subject** is imperative and starts with a capital after the colon, as `AGENTS.md` requires: `feat(auth): Add Google sign-in`, not `added` or `adds`. The whole first line, type and scope included, stays within 50 characters.
- **Body** is a short description, not a changelog of every line.
- **No AI credit in commit messages.** No `Co-authored-by` trailers and no mentions of Claude or other agents. Credit already lives in the header of each modified file, and duplicating it in history is noise.
- Stage files by name (`git add path/to/File.kt`). Never `git add .` or `git add -A`, because they can pull in local config such as `local.properties`.

Examples:

```
feat(profile): Add ProfileRepository interface

Define the contract the ProfileViewModel will depend on, so the
ViewModel stays free of Firebase imports.
```

```
feat(profile): Add Firestore profile repository

Back ProfileRepository with Firestore, keyed by the Auth uid.
```

```
feat(firestore): Allow owners to read profile

Add the profiles/{userId} owner rule to firestore.rules.
```

## 7. Pull request

Fill in every section of `.github/pull_request_template.md`, describing only what `git diff` against `main` shows. Don't tick a checklist box you haven't verified, and tick "UI matches Figma" only after running the Figma check with no unexplained gaps (for example, leave "New code is covered by tests" unticked if known paths are untested, and leave the Definition of done unticked until `ktfmtCheck` and `check` have actually run):

- **Summary:** what and why, with the context a reviewer needs.
- **Related issue:** `Closes #N`.
- **Changes:** a short bullet list.
- **How was this tested:** the unit and instrumented tests added, whether the emulator tests were run and with what result, plus manual emulator steps.
- **Screenshots / recordings:** required for UI changes, delete the section otherwise. You can't capture them without an emulator, so ask the user for them and paste the Figma check summary alongside.
- **Checklist:** tick only what is true. Include that contributors (AI, Stack Overflow, etc.) are acknowledged at the top of the files.
- **Notes for the reviewer:** open questions and known limitations. Flag anything you were unsure about.

Review your own diff before handing it over. The human owns every line they submit, so surface anything surprising rather than burying it. Do not push, open the PR, or merge without the user's explicit go-ahead.

## 8. Rollout

- CI must be fully green: build, lint and unit tests; emulator tests; combined coverage and Sonar.
- A merge to `main` publishes the debug APK as a CI artifact (kept 30 days; manual `workflow_dispatch` builds are kept 90 days for sprint reviews).
- Firestore rule changes are not deployed by merging. After merge, a team member with project access runs `firebase deploy --only firestore:rules --project <project-id>`. Remind the user when the PR touched `firestore.rules`.
- If the feature adds new Firebase config or secrets, note that `google-services.json` is supplied to CI via the `GOOGLE_SERVICES_JSON` secret and must be updated there too.
- Docs: update `README.md` only when the change affects setup, architecture, or a documented feature.

## 9. Hand-off checklist

End every run with a checklist the user can work through to verify what was done. The user owns every line, so this is how they confirm it instead of taking the summary on trust. Fill it in from what actually happened in this run, never from a generic template.

How to fill it:
- Tick `[x]` only for things you verified in this run, and put the evidence in brackets (a command and its result, or a `file:line`). Never tick a box for something you didn't run or read.
- Leave `[ ]` for what the user has to check themselves.
- Mark `⚠` for anything you could not verify (Gradle or the emulator unavailable, Figma unreachable, and so on) and say why.
- Delete sections that don't apply (no UI means no Figma section, no rules change means no Firestore section).
- Start with a one-line summary of what is not verified, so the user sees the gaps first.

Template:

```
Not verified: <one line, or "nothing">

### 1. Diff
- [ ] One bounded change, nothing unrelated: `git diff main...HEAD --stat`
- [ ] No local config staged (`local.properties`, `google-services.json`), nothing under `sigchecks/` or generated code
- [ ] You read every changed line
- [ ] Each changed file's header credits the model that wrote it

### 2. Architecture
- [ ] No ViewModel or screen imports Firebase or a repository implementation: `grep -rn "com.google.firebase" app/src/main/java/com/android/sample/ui`

### 3. Spec and tests
- [ ] The spec matches what you intended, and its open questions are resolved
- [ ] Tests come from the spec: success, failures, edge cases; every spec item has a test
- [ ] No test was loosened to pass. Changed after first failing: <list or none>
- [ ] Mutation spot-check: <result, or not run and why>

### 4. Checks
- [ ] `./gradlew ktfmtCheck`: <result or not run>
- [ ] `./gradlew check`: <result or not run>
- [ ] Emulator tests, if the feature needs them: Android and Firebase emulators started and shut down, `./gradlew connectedDebugAndroidTest`: <pass/fail counts, or not run and why>
- [ ] CI green on the PR (build, emulator tests, Sonar)

### 5. Figma (UI changes only)
- [ ] Element, state and navigation table reviewed. Gaps: <none or list>
- [ ] Each deviation is listed in the PR notes and accepted by you
- [ ] Screenshots or a recording are attached to the PR

### 6. Firestore and security (only if rules, auth or data access changed)
- [ ] `firestore.rules` is no broader than the feature needs, and was tested against the emulator
- [ ] After merge: `firebase deploy --only firestore:rules --project <project-id>`

### 7. Branch and commits
- [ ] Branch is named `type/feature`
- [ ] Each commit is atomic, `type(scope): Imperative subject` (50 characters max), short body, no AI trailer: `git log --format='%h %s' main..HEAD`

### 8. Pull request
- [ ] Every template section is filled, with `Closes #N`
- [ ] Checklist boxes are ticked only where true
- [ ] Reviewer notes list open questions, deviations and anything unverified

### 9. Before merge
- [ ] You pushed the branch and opened the PR (nothing was pushed for you)
- [ ] A teammate approved, and CI is green
```