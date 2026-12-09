# Review groups: Sprint 9

Sprint 9: [Task graph](Task-Graph-Sprint-9) | **Review groups**

Sprint dates: Fri 4 Dec to Fri 11 Dec 2026, 9AM. PRs merged and reviews submitted in this window count for this Sprint.

Each person needs **2 significant PRs** and **2 significant reviews** per Sprint. To make reviewing easy, we split into review groups. Anyone in a group can review any PR from the same group, so the groups are just pools of reviewers. A group can have three or four people, so reviews stay flexible.

Everyone can edit this page (including the Scrum Master). Update your own row when a PR is opened or a review is done.

## Groups

The groups changed from Sprint 8 to match who is already reviewing whose PR on GitHub (review requests and comments on the open PRs): Yuhan joins Group 1 because Steven, Arthur and Yuhan are already reviewing each other's PRs, and Tudor moves to Group 2. One pair still crosses groups: Maria and Tudor are reviewing each other's PRs ([#488](https://github.com/DidYouStudy/App/pull/488), [#489](https://github.com/DidYouStudy/App/pull/489)). Cross-group reviews count the same, so we keep them as they are.

```mermaid
graph TB
  subgraph G1["Group 1"]
    direction LR
    Arthur
    Maria
    Steven
    Yuhan
    Arthur ~~~ Maria ~~~ Steven ~~~ Yuhan
  end
  subgraph G2["Group 2"]
    direction LR
    Daniel
    Loïs
    Tudor
    Daniel ~~~ Loïs ~~~ Tudor
  end
  G1 ~~~ G2
```

## Progress

Fill each cell with a link to the PR, then add ✅ when it is done (PR merged, or review submitted). Leave `-` while nothing exists yet. Reviews marked *(suggested)* are a starting point: swap them at the stand-up if it suits you better, but keep one reviewer per PR.

| Person | Group | PR 1 | PR 2 | Review 1 | Review 2 |
|---|---|---|---|---|---|
| Arthur | 1 | [#515](https://github.com/DidYouStudy/App/pull/515) (draft) | [#503](https://github.com/DidYouStudy/App/pull/503) (waiting review) | [#453](https://github.com/DidYouStudy/App/pull/453) (in review) | - |
| Maria | 1 | [#488](https://github.com/DidYouStudy/App/pull/488) ✅ | [#511](https://github.com/DidYouStudy/App/pull/511) (waiting review) | [#489](https://github.com/DidYouStudy/App/pull/489) ✅ (other group) | [#497](https://github.com/DidYouStudy/App/pull/497) ✅ (other group) |
| Steven | 1 | [#453](https://github.com/DidYouStudy/App/pull/453) (in review) | [#454](https://github.com/DidYouStudy/App/pull/454) (waiting review) | [#509](https://github.com/DidYouStudy/App/pull/509) (requested) | [#513](https://github.com/DidYouStudy/App/pull/513) (in review) |
| Yuhan | 1 | [#513](https://github.com/DidYouStudy/App/pull/513) (in review) | [#524](https://github.com/DidYouStudy/App/pull/524) (waiting review) | [#454](https://github.com/DidYouStudy/App/pull/454) (requested) | [#456](https://github.com/DidYouStudy/App/pull/456) (requested) |
| Daniel | 2 | [#505](https://github.com/DidYouStudy/App/pull/505) (waiting review) | [#529](https://github.com/DidYouStudy/App/pull/529) (waiting review) | [#515](https://github.com/DidYouStudy/App/pull/515) (requested) | [#503](https://github.com/DidYouStudy/App/pull/503) (requested) |
| Loïs | 2 | [#502](https://github.com/DidYouStudy/App/pull/502) ✅ | [#509](https://github.com/DidYouStudy/App/pull/509) (waiting review) | [#482](https://github.com/DidYouStudy/App/pull/482) ✅ | [#485](https://github.com/DidYouStudy/App/pull/485) ✅ |
| Tudor | 2 | [#482](https://github.com/DidYouStudy/App/pull/482) ✅ | [#489](https://github.com/DidYouStudy/App/pull/489) ✅ | [#488](https://github.com/DidYouStudy/App/pull/488) ✅ (other group) | [#502](https://github.com/DidYouStudy/App/pull/502) ✅ |

Also (extra PRs): [#456](https://github.com/DidYouStudy/App/pull/456) (Steven, #401 part 4/4, waiting review), [#494](https://github.com/DidYouStudy/App/pull/494) (Steven, #451, merged ✅, 130 lines, reviewed by Maria), [#508](https://github.com/DidYouStudy/App/pull/508) (Steven, #376, draft), [#485](https://github.com/DidYouStudy/App/pull/485) (Tudor, #484, merged ✅, reviewed by Loïs), [#523](https://github.com/DidYouStudy/App/pull/523) (Tudor, group sessions filter bounce, waiting review), [#510](https://github.com/DidYouStudy/App/pull/510) (Yuhan, preferences read timeout, waiting review), [#525](https://github.com/DidYouStudy/App/pull/525) (Yuhan, session notifications with alarms, waiting review; [#517](https://github.com/DidYouStudy/App/pull/517) was closed and split into [#524](https://github.com/DidYouStudy/App/pull/524) and this one), [#504](https://github.com/DidYouStudy/App/pull/504) (Daniel, participants pill and controller, waiting review), [#528](https://github.com/DidYouStudy/App/pull/528) (Loïs, preferences schedule, draft), [#511](https://github.com/DidYouStudy/App/pull/511) (Maria, also requested from Loïs as reviewer), [#497](https://github.com/DidYouStudy/App/pull/497) (Tudor, #486, merged ✅, reviewed by Maria), [#404](https://github.com/DidYouStudy/App/pull/404) (Steven, #403 CI check, merged, under 100 lines), [#289](https://github.com/DidYouStudy/App/pull/289) (Yuhan, #173 `AGENTS.md`, under 100 lines, reviewed by Steven and Arthur), [#280](https://github.com/DidYouStudy/App/pull/280) (Yuhan, map fixes, under 100 lines), [#487](https://github.com/DidYouStudy/App/pull/487) (Arthur, #110 application ID, config only), [#483](https://github.com/DidYouStudy/App/pull/483) (Tudor, #481, merged, under 100 lines), [#493](https://github.com/DidYouStudy/App/pull/493) (Steven, #495, under 100 lines) and [#507](https://github.com/DidYouStudy/App/pull/507) (Steven, participants sheet, under 100 lines). Planned: [#381](https://github.com/DidYouStudy/App/issues/381) / [#408](https://github.com/DidYouStudy/App/issues/408) (Loïs), [#376](https://github.com/DidYouStudy/App/issues/376) (Steven) and [#128](https://github.com/DidYouStudy/App/issues/128) (Yuhan).

Last updated: 2026-12-09. The Scrum Master keeps this table up to date.

Tags used in the table:
- **(waiting review):** the PR is open, not a draft, and has no approval yet.
- **(planned):** the PR does not exist yet.
- **(draft):** the PR is open as a draft, not ready for review yet.
- **(in progress):** the review has started (comments) but is not submitted yet.
- **(in review):** the review was submitted but the PR is not yet merged.
- **(requested):** the person was asked as reviewer on GitHub, and has not started.
- **(suggested):** the Scrum Master proposed this review and it is not done yet.
- **(to be confirmed):** the entry is not definitive: it may not count for this Sprint, and the team will check.

**What counts as significant:** the Sprint requirement is two significant PRs and two significant reviews per person.
- A significant PR changes **more than 100 lines of code**.
- For reviews, leave at least one substantive comment or a change request; only clicking Approve does not count. Comments by review bots do not count.
- **Only one reviewer counts per PR:** the person who gave the last approval before the merge. Other commenters on that PR do not get credit.
