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
| Yuhan | 1 | [#190](https://github.com/DidYouStudy/App/pull/190) ✅ | [#205](https://github.com/DidYouStudy/App/pull/205) (waiting review) | [#206](https://github.com/DidYouStudy/App/pull/206) (suggested) | [#155](https://github.com/DidYouStudy/App/issues/155) (suggested) |
| Tudor | 1 | [#188](https://github.com/DidYouStudy/App/pull/188) ✅ | [#206](https://github.com/DidYouStudy/App/pull/206) (draft) (planned) | [#190](https://github.com/DidYouStudy/App/pull/190) ✅ | [#195](https://github.com/DidYouStudy/App/pull/195) ✅ |
| Maria | 1 | [#204](https://github.com/DidYouStudy/App/pull/204) ✅ | [#155](https://github.com/DidYouStudy/App/issues/155) (planned) | [#188](https://github.com/DidYouStudy/App/pull/188) ✅ | [#200](https://github.com/DidYouStudy/App/pull/200) ✅ |
| Loïs | 2 | [#191](https://github.com/DidYouStudy/App/pull/191) ✅ | [#193](https://github.com/DidYouStudy/App/pull/193) (waiting review) | [#157](https://github.com/DidYouStudy/App/pull/157) ✅ | [#205](https://github.com/DidYouStudy/App/pull/205) (suggested) |
| Daniel | 2 | [#157](https://github.com/DidYouStudy/App/pull/157) ✅ | [#200](https://github.com/DidYouStudy/App/pull/200) ✅ | [#204](https://github.com/DidYouStudy/App/pull/204) ✅ | [#197](https://github.com/DidYouStudy/App/pull/197) (suggested) |
| Arthur | 2 | [#192](https://github.com/DidYouStudy/App/pull/192) (waiting review) | [#174](https://github.com/DidYouStudy/App/issues/174) (planned) | [#203](https://github.com/DidYouStudy/App/pull/203) (to be confirmed) | [#193](https://github.com/DidYouStudy/App/pull/193) (suggested) |
| Steven | 2 | [#195](https://github.com/DidYouStudy/App/pull/195) ✅ | [#197](https://github.com/DidYouStudy/App/pull/197) (draft) | [#191](https://github.com/DidYouStudy/App/pull/191) ✅ | [#192](https://github.com/DidYouStudy/App/pull/192) (suggested) |

Last updated: 2026-11-05. The Scrum Master keeps this table up to date.

Tags used in the table:
- **(waiting review):** the PR is open, not a draft, and has no approval yet.
- **(planned):** the PR does not exist yet.
- **(suggested):** the Scrum Master proposed this review and it is not done yet.
- **(to be confirmed):** the entry is not definitive: it may not count for this Sprint, and the team will check.

**What counts as significant:** the Sprint requirement is two significant PRs and two significant reviews per person.
- A significant PR changes **more than 100 lines of code**.
- For reviews, leave at least one substantive comment or a change request; only clicking Approve does not count.
- **Only one reviewer counts per PR:** the person who gave the last approval before the merge. Other commenters on that PR do not get credit.

Example of a finished cell: `[#185](https://github.com/DidYouStudy/App/pull/185) ✅`.
