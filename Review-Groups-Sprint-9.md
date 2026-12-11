# Review groups: Sprint 9

Sprint 9: [Task graph](Task-Graph-Sprint-9) | **Review groups**

Sprint dates: Fri 4 Dec to Fri 11 Dec 2026, 9AM. PRs merged and reviews submitted in this window count for this Sprint.

Each person needs **2 significant PRs** and **2 significant reviews** per Sprint. To make reviewing easy, we split into review groups. Anyone in a group can review any PR from the same group, so the groups are just pools of reviewers. A group can have three or four people, so reviews stay flexible.

Everyone can edit this page (including the Scrum Master). Update your own row when a PR is opened or a review is done.

## Groups

The groups changed from Sprint 8 to match who has actually been reviewing whose PR this Sprint. Tudor, Loïs and Maria review each other most ([#482](https://github.com/DidYouStudy/App/pull/482), [#485](https://github.com/DidYouStudy/App/pull/485), [#488](https://github.com/DidYouStudy/App/pull/488), [#489](https://github.com/DidYouStudy/App/pull/489), [#497](https://github.com/DidYouStudy/App/pull/497), [#502](https://github.com/DidYouStudy/App/pull/502), [#511](https://github.com/DidYouStudy/App/pull/511)), and Steven, Yuhan, Arthur and Daniel review each other ([#453](https://github.com/DidYouStudy/App/pull/453), [#454](https://github.com/DidYouStudy/App/pull/454), [#456](https://github.com/DidYouStudy/App/pull/456), [#503](https://github.com/DidYouStudy/App/pull/503), [#504](https://github.com/DidYouStudy/App/pull/504), [#513](https://github.com/DidYouStudy/App/pull/513), [#515](https://github.com/DidYouStudy/App/pull/515)). Some reviews cross the groups: Arthur on [#528](https://github.com/DidYouStudy/App/pull/528), Steven on [#509](https://github.com/DidYouStudy/App/pull/509), [#540](https://github.com/DidYouStudy/App/pull/540) and [#541](https://github.com/DidYouStudy/App/pull/541), Tudor on [#524](https://github.com/DidYouStudy/App/pull/524), [#493](https://github.com/DidYouStudy/App/pull/493) and [#508](https://github.com/DidYouStudy/App/pull/508), Maria on [#280](https://github.com/DidYouStudy/App/pull/280) and Loïs on [#548](https://github.com/DidYouStudy/App/pull/548). Cross-group reviews count the same, so we keep them as they are. We checked every other split into groups of 3 and 4, and none has fewer cross-group reviews.

```mermaid
graph TB
  subgraph G1["Group 1"]
    direction LR
    Arthur
    Daniel
    Steven
    Yuhan
    Arthur ~~~ Daniel ~~~ Steven ~~~ Yuhan
  end
  subgraph G2["Group 2"]
    direction LR
    Loïs
    Maria
    Tudor
    Loïs ~~~ Maria ~~~ Tudor
  end
  G1 ~~~ G2
```

## Progress

Fill each cell with a link to the PR, then add ✅ when it is done (PR merged, or review submitted). Leave `-` while nothing exists yet. Reviews marked *(suggested)* are a starting point: swap them at the stand-up if it suits you better, but keep one reviewer per PR.

| Person | Group | PR 1 | PR 2 | Review 1 | Review 2 |
|---|---|---|---|---|---|
| Arthur | 1 | [#515](https://github.com/DidYouStudy/App/pull/515) ✅ | [#503](https://github.com/DidYouStudy/App/pull/503) ✅ | [#453](https://github.com/DidYouStudy/App/pull/453) ✅ | [#504](https://github.com/DidYouStudy/App/pull/504) ✅ |
| Daniel | 1 | [#504](https://github.com/DidYouStudy/App/pull/504) ✅ | [#505](https://github.com/DidYouStudy/App/pull/505) (waiting review) | [#515](https://github.com/DidYouStudy/App/pull/515) ✅ | [#503](https://github.com/DidYouStudy/App/pull/503) ✅ |
| Steven | 1 | [#453](https://github.com/DidYouStudy/App/pull/453) ✅ | [#454](https://github.com/DidYouStudy/App/pull/454) ✅ | [#513](https://github.com/DidYouStudy/App/pull/513) ✅ | [#509](https://github.com/DidYouStudy/App/pull/509) ✅ (other group) |
| Yuhan | 1 | [#513](https://github.com/DidYouStudy/App/pull/513) ✅ | [#524](https://github.com/DidYouStudy/App/pull/524) ✅ | [#454](https://github.com/DidYouStudy/App/pull/454) ✅ | [#456](https://github.com/DidYouStudy/App/pull/456) ✅ |
| Loïs | 2 | [#502](https://github.com/DidYouStudy/App/pull/502) ✅ | [#509](https://github.com/DidYouStudy/App/pull/509) ✅ | [#482](https://github.com/DidYouStudy/App/pull/482) ✅ | [#485](https://github.com/DidYouStudy/App/pull/485) ✅ |
| Maria | 2 | [#488](https://github.com/DidYouStudy/App/pull/488) ✅ | [#511](https://github.com/DidYouStudy/App/pull/511) ✅ | [#489](https://github.com/DidYouStudy/App/pull/489) ✅ | [#497](https://github.com/DidYouStudy/App/pull/497) ✅ |
| Tudor | 2 | [#482](https://github.com/DidYouStudy/App/pull/482) ✅ | [#489](https://github.com/DidYouStudy/App/pull/489) ✅ | [#488](https://github.com/DidYouStudy/App/pull/488) ✅ | [#502](https://github.com/DidYouStudy/App/pull/502) ✅ |

Also (extra PRs and reviews):
- **Merged PRs:** [#456](https://github.com/DidYouStudy/App/pull/456) ✅, [#494](https://github.com/DidYouStudy/App/pull/494) ✅ (130 lines changed, borderline for significance), [#508](https://github.com/DidYouStudy/App/pull/508) ✅, [#493](https://github.com/DidYouStudy/App/pull/493) ✅ and [#404](https://github.com/DidYouStudy/App/pull/404) ✅ (Steven); [#525](https://github.com/DidYouStudy/App/pull/525) ✅, [#530](https://github.com/DidYouStudy/App/pull/530) ✅, [#532](https://github.com/DidYouStudy/App/pull/532) ✅, [#289](https://github.com/DidYouStudy/App/pull/289) ✅ and [#280](https://github.com/DidYouStudy/App/pull/280) ✅ (Yuhan); [#536](https://github.com/DidYouStudy/App/pull/536) ✅ and [#546](https://github.com/DidYouStudy/App/pull/546) ✅ (Maria); [#523](https://github.com/DidYouStudy/App/pull/523) ✅, [#540](https://github.com/DidYouStudy/App/pull/540) ✅, [#541](https://github.com/DidYouStudy/App/pull/541) ✅, [#485](https://github.com/DidYouStudy/App/pull/485) ✅, [#497](https://github.com/DidYouStudy/App/pull/497) ✅ and [#483](https://github.com/DidYouStudy/App/pull/483) ✅ (Tudor); [#528](https://github.com/DidYouStudy/App/pull/528) ✅ (Loïs); [#487](https://github.com/DidYouStudy/App/pull/487) ✅ (Arthur, config only).
- **Extra reviews:** Tudor on [#536](https://github.com/DidYouStudy/App/pull/536), [#546](https://github.com/DidYouStudy/App/pull/546), [#508](https://github.com/DidYouStudy/App/pull/508) and [#493](https://github.com/DidYouStudy/App/pull/493); Steven on [#525](https://github.com/DidYouStudy/App/pull/525), [#530](https://github.com/DidYouStudy/App/pull/530), [#532](https://github.com/DidYouStudy/App/pull/532), [#540](https://github.com/DidYouStudy/App/pull/540) and [#541](https://github.com/DidYouStudy/App/pull/541); Maria on [#523](https://github.com/DidYouStudy/App/pull/523) and [#280](https://github.com/DidYouStudy/App/pull/280); Arthur on [#528](https://github.com/DidYouStudy/App/pull/528); Loïs on [#511](https://github.com/DidYouStudy/App/pull/511); Yuhan on [#507](https://github.com/DidYouStudy/App/pull/507) and [#538](https://github.com/DidYouStudy/App/pull/538).
- **Open, waiting review:** [#505](https://github.com/DidYouStudy/App/pull/505) and [#529](https://github.com/DidYouStudy/App/pull/529) (Daniel, changes requested by Steven), [#538](https://github.com/DidYouStudy/App/pull/538) (Daniel, approved by Yuhan), [#531](https://github.com/DidYouStudy/App/pull/531) (Daniel, under 100 lines), [#543](https://github.com/DidYouStudy/App/pull/543) and [#551](https://github.com/DidYouStudy/App/pull/551) (Arthur), [#549](https://github.com/DidYouStudy/App/pull/549) (Maria), [#548](https://github.com/DidYouStudy/App/pull/548) (Yuhan, changes requested by Loïs), [#550](https://github.com/DidYouStudy/App/pull/550) and [#510](https://github.com/DidYouStudy/App/pull/510) (Yuhan).
- **Closed or superseded:** [#517](https://github.com/DidYouStudy/App/pull/517) was split into [#524](https://github.com/DidYouStudy/App/pull/524) and [#525](https://github.com/DidYouStudy/App/pull/525), and [#542](https://github.com/DidYouStudy/App/pull/542) was closed as a duplicate of [#543](https://github.com/DidYouStudy/App/pull/543).
- **Planned:** [#128](https://github.com/DidYouStudy/App/issues/128) (Yuhan), [#475](https://github.com/DidYouStudy/App/issues/475) (Arthur) and [#501](https://github.com/DidYouStudy/App/issues/501) (Maria).
- **To check:** [#392](https://github.com/DidYouStudy/App/issues/392) is closed but [#548](https://github.com/DidYouStudy/App/pull/548) is still open for it. [#381](https://github.com/DidYouStudy/App/issues/381), [#408](https://github.com/DidYouStudy/App/issues/408) and [#539](https://github.com/DidYouStudy/App/issues/539) are closed and no PR was found for them.

Last updated: 2026-12-11. The Scrum Master keeps this table up to date.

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
