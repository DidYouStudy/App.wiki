# Review groups: Sprint 4

Sprint 4: [Task graph](Task-Graph-Sprint-4) | **Review groups**

Every sprint each person needs **2 significant PRs** and **2 significant reviews**. To make reviewing easy, we split into review groups. Anyone in a group can review any PR from the same group, so the groups are just pools of reviewers. A group can have three or four people, so reviews stay flexible.

Everyone can edit this page (including the Scrum Master). Update your own row when a PR is opened or a review is done.

## Groups

The Scrum Master and Product Owner can regroup at the stand-up.

```mermaid
graph TB
  subgraph G1["Group 1"]
    direction LR
    Yuhan
    Tudor
    Maria
    Yuhan ~~~ Tudor ~~~ Maria
  end
  subgraph G2["Group 2"]
    direction LR
    Loïs
    Daniel
    Arthur
    Steven
    Loïs ~~~ Daniel ~~~ Arthur ~~~ Steven
  end
  G1 ~~~ G2
```

## Progress

Fill each cell with a link to the PR, then add ✅ when it is done (PR merged, or review submitted). Leave `-` while nothing exists yet.

| Person | Group | PR 1 | PR 2 | Review 1 | Review 2 |
|---|---|---|---|---|---|
| Yuhan | 1 | [#190](https://github.com/DidYouStudy/App/pull/190) | - | - | - |
| Tudor | 1 | [#188](https://github.com/DidYouStudy/App/pull/188) | - | - | - |
| Maria | 1 | - | - | - | - |
| Loïs | 2 | [#191](https://github.com/DidYouStudy/App/pull/191) (draft) | - | [#157](https://github.com/DidYouStudy/App/pull/157) ✅ | - |
| Daniel | 2 | [#157](https://github.com/DidYouStudy/App/pull/157) ✅ | - | - | - |
| Arthur | 2 | [#192](https://github.com/DidYouStudy/App/pull/192) (draft) | - | - | - |
| Steven | 2 | [#185](https://github.com/DidYouStudy/App/pull/185) | - | - | - |

Last updated: 2026-11-03. The Scrum Master keeps this table up to date.

(to be confirmed) means the entry is not definitive: it may not count for this Sprint, and the team will check.

**What counts as significant:** the Sprint requirement is two significant PRs and two significant reviews per person.
- A significant PR changes **more than 100 lines of code**.
- For reviews, leave at least one substantive comment or a change request; only clicking Approve does not count.

Example of a finished cell: `[#185](https://github.com/DidYouStudy/App/pull/185) ✅`.
