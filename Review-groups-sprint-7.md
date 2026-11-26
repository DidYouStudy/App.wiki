# Review groups: Sprint 7

Sprint 7: [Task graph](Task-Graph-Sprint-7) | **Review groups**

Sprint dates: Fri 20 Nov to Fri 27 Nov 2026, 9AM. PRs merged and reviews submitted in this window count for this Sprint.

Each person needs **2 significant PRs** and **2 significant reviews** per Sprint. To make reviewing easy, we split into review groups. Anyone in a group can review any PR from the same group, so the groups are just pools of reviewers. A group can have three or four people, so reviews stay flexible.

Everyone can edit this page (including the Scrum Master). Update your own row when a PR is opened or a review is done.

## Groups

Groups are identical with last week and arbitrary, since a lot of tasks are still unassigned. 

```mermaid
graph TB
  subgraph G1["Group 1"]
    direction LR
    Loïs
    Maria
    Steven
    Loïs ~~~ Maria ~~~ Steven
  end
  subgraph G2["Group 2"]
    direction LR
    Tudor
    Daniel
    Yuhan
    Arthur
    Tudor ~~~ Daniel ~~~ Yuhan ~~~ Arthur
  end
  G1 ~~~ G2
```

## Progress

Fill each cell with a link to the PR, then add ✅ when it is done (PR merged, or review submitted). Leave `-` while nothing exists yet. Reviews marked *(suggested)* are a starting point (here, the reviewers already requested on the PRs): swap them at the stand-up if it suits you better, but keep one reviewer per PR.

| Person | Group | PR 1 | PR 2 | Review 1 | Review 2 |
|---|--- |---|---|---|---|
| Steven | 1 | [#360](https://github.com/DidYouStudy/App/pull/360) (in review) | [#375](https://github.com/DidYouStudy/App/pull/375) ✅ | [#415](https://github.com/DidYouStudy/App/pull/415) (in review) | [#407](https://github.com/DidYouStudy/App/pull/407) (in progress) |
| Maria | 1 | [#399](https://github.com/DidYouStudy/App/pull/399) ✅ | [#420](https://github.com/DidYouStudy/App/pull/420) (waiting review) | [#393](https://github.com/DidYouStudy/App/pull/393) (in review) | - |
| Daniel | 2 | [#423](https://github.com/DidYouStudy/App/pull/400) (in progress) | [#424](https://github.com/DidYouStudy/App/pull/424) (in progress) | [#355](https://github.com/DidYouStudy/App/pull/355) (in review) | [#360](https://github.com/DidYouStudy/App/pull/360) (in review) |
| Yuhan | 2 | [#355](https://github.com/DidYouStudy/App/pull/355) (in review) | [#419](https://github.com/DidYouStudy/App/pull/419) (waiting review) | [#375](https://github.com/DidYouStudy/App/pull/375) ✅ | [#423](https://github.com/DidYouStudy/App/pull/423) (in progress) |
| Arthur | 2 | [#383](https://github.com/DidYouStudy/App/pull/383) ✅ | [#409](https://github.com/DidYouStudy/App/pull/409) (draft) | [#398](https://github.com/DidYouStudy/App/pull/398) (in review)| [#417](https://github.com/DidYouStudy/App/pull/417) (in review) |
| Tudor | 2 | [#387](https://github.com/DidYouStudy/App/pull/387) ✅ | [#388](https://github.com/DidYouStudy/App/pull/388) ✅ | [#383](https://github.com/DidYouStudy/App/pull/383) ✅ | [#399](https://github.com/DidYouStudy/App/pull/399) ✅ |
| Loïs | 1 | [#393](https://github.com/DidYouStudy/App/pull/393) (in review) | [#407](https://github.com/DidYouStudy/App/pull/407) (in progress) | [#387](https://github.com/DidYouStudy/App/pull/387) ✅ | [#388](https://github.com/DidYouStudy/App/pull/388) ✅ |

Also: [#289](https://github.com/DidYouStudy/App/pull/289) (Yuhan, #173 from Sprint 5, waiting review, under 100 lines), [#349](https://github.com/DidYouStudy/App/pull/349) (Arthur, draft, CI report, no Sprint task), and the small CI drafts [#342](https://github.com/DidYouStudy/App/pull/342), [#343](https://github.com/DidYouStudy/App/pull/343), [#344](https://github.com/DidYouStudy/App/pull/344), [#345](https://github.com/DidYouStudy/App/pull/345), [#346](https://github.com/DidYouStudy/App/pull/346) and [#348](https://github.com/DidYouStudy/App/pull/348) (Arthur, each under 100 lines).

Last updated: 2026-11-26. The Scrum Master keeps this table up to date.

Tags used in the table:
- **(waiting review):** the PR is open, not a draft, and has no approval yet.
- **(planned):** the PR does not exist yet.
- **(draft):** the PR is open as a draft, not ready for review yet.
- **(in progress):** the review has started (comments) but is not submitted yet.
- **(in review):** the review was submitted but the PR is not yet merged. 
- **(suggested):** the Scrum Master proposed this review and it is not done yet.
- **(to be confirmed):** the entry is not definitive: it may not count for this Sprint, and the team will check.

**What counts as significant:** the Sprint requirement is two significant PRs and two significant reviews per person.
- A significant PR changes **more than 100 lines of code**.
- For reviews, leave at least one substantive comment or a change request; only clicking Approve does not count. Comments by review bots do not count.
- **Only one reviewer counts per PR:** the person who gave the last approval before the merge. Other commenters on that PR do not get credit.