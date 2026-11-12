# Review groups: Sprint 5

Sprint 5: [Task graph](Task-Graph-Sprint-5) | **Review groups**

Every sprint each person needs **2 significant PRs** and **2 significant reviews**. To make reviewing easy, we split into review groups. Anyone in a group can review any PR from the same group, so the groups are just pools of reviewers. A group can have three or four people, so reviews stay flexible.

Everyone can edit this page (including the Scrum Master). Update your own row when a PR is opened or a review is done.

## Groups

The Scrum Master and Product Owner can regroup at the stand-up.

```mermaid
graph TB
  subgraph G1["Group 1 (Core Location Pipeline & Tests)"]
    direction LR
    Tudor
    Arthur
    Steven
    Maria
    Tudor ~~~ Arthur ~~~ Steven ~~~ Maria
  end
  subgraph G2["Group 2 (UI, Controls & Group Integration)"]
    direction LR
    Daniel
    Loïs
    Yuhan
    Daniel ~~~ Loïs ~~~ Yuhan
  end
  G1 ~~~ G2
```

## Progress

Fill each cell with a link to the PR, then add ✅ when it is done (PR merged, or review submitted). Leave `-` while nothing exists yet.

| Person | Group | PR 1 | PR 2 | Review 1 | Review 2 |
|---|---|---|---|---|---|
| Yuhan | 2 | [#253](https://github.com/DidYouStudy/App/pull/253)✅| [#258](https://github.com/DidYouStudy/App/pull/258) (waiting review)| [#256](https://github.com/DidYouStudy/App/pull/256)✅|[#251](https://github.com/DidYouStudy/App/pull/251)✅|
| Tudor | 1 | [#236](https://github.com/DidYouStudy/App/pull/236)✅| [#247](https://github.com/DidYouStudy/App/pull/247)✅| [#232](https://github.com/DidYouStudy/App/pull/232)✅| [#237](https://github.com/DidYouStudy/App/pull/237)✅|
| Maria | 1 | [#259](https://github.com/DidYouStudy/App/pull/259)✅| [#271](https://github.com/DidYouStudy/App/pull/271) (in review)| [#247](https://github.com/DidYouStudy/App/pull/247)✅| [#240](https://github.com/DidYouStudy/App/pull/240)✅|
| Loïs | 2 | [#248](https://github.com/DidYouStudy/App/pull/248)✅| [#251](https://github.com/DidYouStudy/App/pull/251)✅| [#245](https://github.com/DidYouStudy/App/pull/245)✅| [#253](https://github.com/DidYouStudy/App/pull/253)✅|
| Daniel | 2 | [#240](https://github.com/DidYouStudy/App/pull/240)✅| [#241](https://github.com/DidYouStudy/App/pull/241)✅| [#248](https://github.com/DidYouStudy/App/pull/248)✅| |
| Arthur | 1 | [#244](https://github.com/DidYouStudy/App/pull/244)✅ | [#263](https://github.com/DidYouStudy/App/pull/263)✅|[#271](https://github.com/DidYouStudy/App/pull/271)✅| |
| Steven | 1 | [#232](https://github.com/DidYouStudy/App/pull/232)✅| [#237](https://github.com/DidYouStudy/App/pull/237)✅| [#236](https://github.com/DidYouStudy/App/pull/236)✅| [#246](https://github.com/DidYouStudy/App/pull/246) (in progress)|

Last updated: 2026-11-09 19:48 CET. The Scrum Master keeps this table up to date.

Tags used in the table:
- **(waiting review):** the PR is open, not a draft, and has no approval yet.
- **(planned):** the PR does not exist yet.
- **(suggested):** the Scrum Master proposed this review and it is not done yet.
- **(to be confirmed):** the entry is not definitive: it may not count for this Sprint, and the team will check.

**What counts as significant:** the Sprint requirement is two significant PRs and two significant reviews per person.
- A significant PR changes **more than 100 lines of code**.
- For reviews, leave at least one substantive comment or a change request; only clicking Approve does not count.
- **Only one reviewer counts per PR:** the person who gave the last approval before the merge. Other commenters on that PR do not get credit.
