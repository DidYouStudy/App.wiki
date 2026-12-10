# Review groups: Sprint 9

Sprint 9: [Task graph](Task-Graph-Sprint-9) | **Review groups**

Sprint dates: Fri 4 Dec to Fri 11 Dec 2026, 9AM. PRs merged and reviews submitted in this window count for this Sprint.

Each person needs **2 significant PRs** and **2 significant reviews** per Sprint. To make reviewing easy, we split into review groups. Anyone in a group can review any PR from the same group, so the groups are just pools of reviewers. A group can have three or four people, so reviews stay flexible.

Everyone can edit this page (including the Scrum Master). Update your own row when a PR is opened or a review is done.

## Groups

The groups changed from Sprint 8 to match who has actually been reviewing whose PR this Sprint (merged reviews, review requests and comments on open PRs). Tudor, Loïs and Maria review each other most ([#482](https://github.com/DidYouStudy/App/pull/482), [#485](https://github.com/DidYouStudy/App/pull/485), [#488](https://github.com/DidYouStudy/App/pull/488), [#489](https://github.com/DidYouStudy/App/pull/489), [#497](https://github.com/DidYouStudy/App/pull/497), [#502](https://github.com/DidYouStudy/App/pull/502), [#511](https://github.com/DidYouStudy/App/pull/511)), and Steven, Yuhan, Arthur and Daniel review each other ([#453](https://github.com/DidYouStudy/App/pull/453), [#513](https://github.com/DidYouStudy/App/pull/513), [#503](https://github.com/DidYouStudy/App/pull/503), [#515](https://github.com/DidYouStudy/App/pull/515)). Only three reviews cross the groups: Arthur on [#528](https://github.com/DidYouStudy/App/pull/528), Steven on [#509](https://github.com/DidYouStudy/App/pull/509) and Tudor on [#524](https://github.com/DidYouStudy/App/pull/524). Cross-group reviews count the same, so we keep them as they are.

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
| Arthur | 1 | [#515](https://github.com/DidYouStudy/App/pull/515) (waiting review) | [#503](https://github.com/DidYouStudy/App/pull/503) (waiting review) | [#453](https://github.com/DidYouStudy/App/pull/453) ✅ | [#528](https://github.com/DidYouStudy/App/pull/528) (in review, other group) |
| Daniel | 1 | [#505](https://github.com/DidYouStudy/App/pull/505) (waiting review) | [#529](https://github.com/DidYouStudy/App/pull/529) (waiting review) | [#515](https://github.com/DidYouStudy/App/pull/515) (requested) | [#503](https://github.com/DidYouStudy/App/pull/503) (in review) |
| Steven | 1 | [#453](https://github.com/DidYouStudy/App/pull/453) ✅ | [#454](https://github.com/DidYouStudy/App/pull/454) (waiting review) | [#513](https://github.com/DidYouStudy/App/pull/513) ✅ | [#509](https://github.com/DidYouStudy/App/pull/509) ✅ (other group) |
| Yuhan | 1 | [#513](https://github.com/DidYouStudy/App/pull/513) ✅ | [#524](https://github.com/DidYouStudy/App/pull/524) ✅ | [#454](https://github.com/DidYouStudy/App/pull/454) (requested) | [#456](https://github.com/DidYouStudy/App/pull/456) (requested) |
| Loïs | 2 | [#502](https://github.com/DidYouStudy/App/pull/502) ✅ | [#509](https://github.com/DidYouStudy/App/pull/509) ✅ | [#482](https://github.com/DidYouStudy/App/pull/482) ✅ | [#485](https://github.com/DidYouStudy/App/pull/485) ✅ |
| Maria | 2 | [#488](https://github.com/DidYouStudy/App/pull/488) ✅ | [#511](https://github.com/DidYouStudy/App/pull/511) ✅ | [#489](https://github.com/DidYouStudy/App/pull/489) ✅ | [#497](https://github.com/DidYouStudy/App/pull/497) ✅ |
| Tudor | 2 | [#482](https://github.com/DidYouStudy/App/pull/482) ✅ | [#489](https://github.com/DidYouStudy/App/pull/489) ✅ | [#488](https://github.com/DidYouStudy/App/pull/488) ✅ | [#502](https://github.com/DidYouStudy/App/pull/502) ✅ |

Also (extra PRs and reviews):
- **Merged:** [#494](https://github.com/DidYouStudy/App/pull/494) ✅ (Steven, #451, 130 lines changed, borderline for significance, reviewed by Maria), [#485](https://github.com/DidYouStudy/App/pull/485) ✅, [#497](https://github.com/DidYouStudy/App/pull/497) ✅, [#483](https://github.com/DidYouStudy/App/pull/483) ✅ (Tudor, under 100 lines), [#404](https://github.com/DidYouStudy/App/pull/404) ✅ and [#507](https://github.com/DidYouStudy/App/pull/507) ✅ (Steven, under 100 lines, [#507](https://github.com/DidYouStudy/App/pull/507) reviewed by Yuhan), [#487](https://github.com/DidYouStudy/App/pull/487) ✅ (Arthur, #110 config only), [#524](https://github.com/DidYouStudy/App/pull/524) ✅ (Yuhan, reviewed by Tudor, other group) and [#511](https://github.com/DidYouStudy/App/pull/511) ✅ (Maria, reviewed by Loïs, other group).
- **Waiting review:** [#456](https://github.com/DidYouStudy/App/pull/456) (Steven, #401 part 4/4), [#493](https://github.com/DidYouStudy/App/pull/493) (Steven, #495, under 100 lines, requested Arthur), [#523](https://github.com/DidYouStudy/App/pull/523) (Tudor, #433, requested Maria), [#540](https://github.com/DidYouStudy/App/pull/540) (Tudor, #537), [#541](https://github.com/DidYouStudy/App/pull/541) (Tudor, #522, under 100 lines), [#525](https://github.com/DidYouStudy/App/pull/525) and [#530](https://github.com/DidYouStudy/App/pull/530) (Yuhan, #392), [#510](https://github.com/DidYouStudy/App/pull/510) (Yuhan, under 100 lines), [#504](https://github.com/DidYouStudy/App/pull/504) (Daniel, requested Arthur), [#538](https://github.com/DidYouStudy/App/pull/538) (Daniel, #491), [#531](https://github.com/DidYouStudy/App/pull/531) (Daniel, #492, under 100 lines), [#528](https://github.com/DidYouStudy/App/pull/528) (Loïs, #390, reviewed by Arthur), [#289](https://github.com/DidYouStudy/App/pull/289) and [#280](https://github.com/DidYouStudy/App/pull/280) (Yuhan, under 100 lines; [#289](https://github.com/DidYouStudy/App/pull/289) reviewed by Steven and Arthur).
- **Drafts:** [#508](https://github.com/DidYouStudy/App/pull/508) (Steven, #376), [#532](https://github.com/DidYouStudy/App/pull/532) (Yuhan, #392), [#536](https://github.com/DidYouStudy/App/pull/536) (Maria, #519) and [#543](https://github.com/DidYouStudy/App/pull/543) (Arthur, #520; [#542](https://github.com/DidYouStudy/App/pull/542) was closed as a duplicate). [#505](https://github.com/DidYouStudy/App/pull/505) (Daniel, #463/#439) is requested from Steven.
- **Closed or superseded:** [#517](https://github.com/DidYouStudy/App/pull/517) was closed and split into [#524](https://github.com/DidYouStudy/App/pull/524) and [#525](https://github.com/DidYouStudy/App/pull/525).
- **Planned:** [#381](https://github.com/DidYouStudy/App/issues/381) / [#408](https://github.com/DidYouStudy/App/issues/408) (Loïs), [#376](https://github.com/DidYouStudy/App/issues/376) (Steven), [#128](https://github.com/DidYouStudy/App/issues/128) (Yuhan) and [#501](https://github.com/DidYouStudy/App/issues/501) (Maria).
- **To check:** issue #392 is closed, but [#525](https://github.com/DidYouStudy/App/pull/525), [#530](https://github.com/DidYouStudy/App/pull/530) and [#532](https://github.com/DidYouStudy/App/pull/532) are still open for it.

Last updated: 2026-12-10. The Scrum Master keeps this table up to date.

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
