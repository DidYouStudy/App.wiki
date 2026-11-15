# Review groups: Sprint 6

Sprint 6: [Roadmap](Roadmap-Sprint-6) | [Task graph](Task-Graph-Sprint-6) | **Review groups**

Each person needs **2 significant PRs** and **2 significant reviews** per Sprint. To make reviewing easy, we split into review groups. Anyone in a group can review any PR from the same group, so the groups are just pools of reviewers. A group can have three or four people, so reviews stay flexible.

Everyone can edit this page (including the Scrum Master). Update your own row when a PR is opened or a review is done.

## Groups

The Scrum Master and Product Owner can regroup at the stand-up. Theses group are placeholder, not definitive

```mermaid
graph TB
  subgraph G1["Group 1"]
    direction LR
    Tudor
    Arthur
    Steven
    Maria
    Tudor ~~~ Arthur ~~~ Steven ~~~ Maria
  end
  subgraph G2["Group 2"]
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
| Yuhan | 2 | [#318](https://github.com/DidYouStudy/App/pull/318) (waiting review) | #77 (planned) | - | - |
| Tudor | 1 | [#316](https://github.com/DidYouStudy/App/pull/316)✅ | [#312](https://github.com/DidYouStudy/App/pull/312) (waiting review) | - | - |
| Maria | 1 | #305 (planned) | #306 (planned) | [#317](https://github.com/DidYouStudy/App/pull/317) (in progress) | - |
| Loïs | 2 | #299 (planned) | #321 (planned) | - | - |
| Daniel | 2 | #71 (planned) | #310 (planned) | - | - |
| Arthur | 1 | [#320](https://github.com/DidYouStudy/App/pull/320) (draft) | #322 (planned) | - | - |
| Steven | 1 | [#317](https://github.com/DidYouStudy/App/pull/317) (waiting review) | #319 (planned) | [#316](https://github.com/DidYouStudy/App/pull/316)✅ | - |

Last updated: 2026-11-15. The Scrum Master keeps this table up to date.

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
