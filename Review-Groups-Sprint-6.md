# Review groups: Sprint 6

Sprint 6: [Task graph](Task-Graph-Sprint-6) | **Review groups**

Each person needs **2 significant PRs** and **2 significant reviews** per Sprint. To make reviewing easy, we split into review groups. Anyone in a group can review any PR from the same group, so the groups are just pools of reviewers. A group can have three or four people, so reviews stay flexible.

Everyone can edit this page (including the Scrum Master). Update your own row when a PR is opened or a review is done.

## Groups

Groups follow the code each person changes this Sprint, so reviewers already know the code they read, and people who change the same files review each other (which also helps agree on the merge order). The Scrum Master and Product Owner can regroup at the stand-up.

```mermaid
graph TB
  subgraph G1["Group 1: Group sessions"]
    direction LR
    Loïs
    Maria
    Steven
    Loïs ~~~ Maria ~~~ Steven
  end
  subgraph G2["Group 2: Dashboard, profile and shared code"]
    direction LR
    Tudor
    Daniel
    Yuhan
    Arthur
    Tudor ~~~ Daniel ~~~ Yuhan ~~~ Arthur
  end
  G1 ~~~ G2
```

| Group | Members | Their tasks | Shared code |
|---|---|---|---|
| 1. Group sessions | Loïs, Maria, Steven | #299, #321, #305, #306, #304, #319 | `GroupSessionsViewModel`, group session screen and filter sheet |
| 2. Dashboard, profile and shared code | Tudor, Daniel, Yuhan, Arthur | #303, #311, #71, #310, #234, #77, #300, #322 | Dashboard (#71 then #77, built on #303), profile and preferences, shared components |

Groups are pools, not strict rules: a review across groups still counts.

## Progress

Fill each cell with a link to the PR, then add ✅ when it is done (PR merged, or review submitted). Leave `-` while nothing exists yet. Reviews marked *(suggested)* are a starting point: swap them at the stand-up if it suits you better, but keep one reviewer per PR.

| Person | Group | PR 1 | PR 2 | Review 1 | Review 2 |
|---|---|---|---|---|---|
| Yuhan | 2 | [#318](https://github.com/DidYouStudy/App/pull/318)✅ | [#350](https://github.com/DidYouStudy/App/pull/350) (waiting review) | [#351](https://github.com/DidYouStudy/App/pull/351)✅ | [#336](https://github.com/DidYouStudy/App/pull/336)✅ |
| Tudor | 2 | [#316](https://github.com/DidYouStudy/App/pull/316)✅ | [#312](https://github.com/DidYouStudy/App/pull/312)✅ | [#320](https://github.com/DidYouStudy/App/pull/320)✅ | [#331](https://github.com/DidYouStudy/App/pull/331)✅ |
| Maria | 1 | [#331](https://github.com/DidYouStudy/App/pull/331)✅ | [#332](https://github.com/DidYouStudy/App/pull/332)✅ | [#317](https://github.com/DidYouStudy/App/pull/317)✅ | [#340](https://github.com/DidYouStudy/App/pull/340)✅ |
| Loïs | 1 | [#324](https://github.com/DidYouStudy/App/pull/324)✅ | [#340](https://github.com/DidYouStudy/App/pull/340)✅ | [#352](https://github.com/DidYouStudy/App/pull/352) (changes requested), maybe also [#350](https://github.com/DidYouStudy/App/pull/350) | [#328](https://github.com/DidYouStudy/App/pull/328)✅ |
| Daniel | 2 | [#352](https://github.com/DidYouStudy/App/pull/352) (changes requested) | [#351](https://github.com/DidYouStudy/App/pull/351)✅ | [#312](https://github.com/DidYouStudy/App/pull/312)✅ | [#341](https://github.com/DidYouStudy/App/pull/341) (in progress) |
| Arthur | 2 | [#320](https://github.com/DidYouStudy/App/pull/320)✅ | [#336](https://github.com/DidYouStudy/App/pull/336)✅ | [#318](https://github.com/DidYouStudy/App/pull/318)✅ | [#350](https://github.com/DidYouStudy/App/pull/350) (in progress) |
| Steven | 1 | [#317](https://github.com/DidYouStudy/App/pull/317)✅ | [#328](https://github.com/DidYouStudy/App/pull/328)✅ | [#316](https://github.com/DidYouStudy/App/pull/316)✅ | [#324](https://github.com/DidYouStudy/App/pull/324)✅ |

Also: [#333](https://github.com/DidYouStudy/App/pull/333)✅ (Maria, same task #305), [#334](https://github.com/DidYouStudy/App/pull/334)✅ (Tudor, #323), [#341](https://github.com/DidYouStudy/App/pull/341) (Steven, #325, waiting review), [#360](https://github.com/DidYouStudy/App/pull/360) (Steven, #326, waiting review), [#349](https://github.com/DidYouStudy/App/pull/349) (Arthur, draft, CI report).

Extra reviews (beyond the two per person): Tudor approved [#332](https://github.com/DidYouStudy/App/pull/332) and [#333](https://github.com/DidYouStudy/App/pull/333); Maria approved [#334](https://github.com/DidYouStudy/App/pull/334); Steven requested changes on [#358](https://github.com/DidYouStudy/App/pull/358).

Last updated: 2026-11-20. The Scrum Master keeps this table up to date.

Tags used in the table:
- **(waiting review):** the PR is open, not a draft, and has no approval yet.
- **(planned):** the PR does not exist yet.
- **(draft):** the PR is open as a draft, not ready for review yet.
- **(in progress):** the review has started (comments) but is not submitted yet.
- **(suggested):** the Scrum Master proposed this review and it is not done yet.
- **(to be confirmed):** the entry is not definitive: it may not count for this Sprint, and the team will check.

**What counts as significant:** the Sprint requirement is two significant PRs and two significant reviews per person.
- A significant PR changes **more than 100 lines of code**.
- For reviews, leave at least one substantive comment or a change request; only clicking Approve does not count.
- **Only one reviewer counts per PR:** the person who gave the last approval before the merge. Other commenters on that PR do not get credit.
