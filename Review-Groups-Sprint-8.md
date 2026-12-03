# Review groups: Sprint 8

Sprint 8: [Task graph](Task-Graph-Sprint-8) | **Review groups**

Sprint dates: Fri 27 Nov to Fri 4 Dec 2026, 9AM. PRs merged and reviews submitted in this window count for this Sprint.

Each person needs **2 significant PRs** and **2 significant reviews** per Sprint. To make reviewing easy, we split into review groups. Anyone in a group can review any PR from the same group, so the groups are just pools of reviewers. A group can have three or four people, so reviews stay flexible.

Everyone can edit this page (including the Scrum Master). Update your own row when a PR is opened or a review is done.

## Groups

Groups are arranged to close the already-open PRs (`#409`, `#398`, `#418`) with their existing/domain-matched reviewers and pair the non-blocked Sprint 8 tasks with people who know those areas.

```mermaid
graph TB
  subgraph G1["Group 1"]
    direction LR
    Arthur
    Maria
    Steven
    Arthur ~~~ Maria ~~~ Steven
  end
  subgraph G2["Group 2"]
    direction LR
    Daniel
    Loïs
    Tudor
    Yuhan
    Daniel ~~~ Loïs ~~~ Tudor ~~~ Yuhan
  end
  G1 ~~~ G2
```

## Progress

Fill each cell with a link to the PR, then add ✅ when it is done (PR merged, or review submitted). Leave `-` while nothing exists yet. Reviews marked *(suggested)* are a starting point: swap them at the stand-up if it suits you better, but keep one reviewer per PR.

| Person | Group | PR 1 | PR 2 | Review 1 | Review 2 |
|---|---|---|---|---|---|
| Arthur | 1 | [#409](https://github.com/DidYouStudy/App/pull/409) ✅ | [#457](https://github.com/DidYouStudy/App/pull/457) (waiting review) | [#398](https://github.com/DidYouStudy/App/pull/398) (in review) | [#465](https://github.com/DidYouStudy/App/pull/465) (in review) |
| Maria | 1 | [#465](https://github.com/DidYouStudy/App/pull/465) (in review) | [#466](https://github.com/DidYouStudy/App/pull/466) (waiting review) | [#409](https://github.com/DidYouStudy/App/pull/409) ✅ | [#442](https://github.com/DidYouStudy/App/pull/442) ✅ |
| Steven | 1 | [#398](https://github.com/DidYouStudy/App/pull/398) (in review) | [#442](https://github.com/DidYouStudy/App/pull/442) ✅ | [#457](https://github.com/DidYouStudy/App/pull/457) (suggested) | [#466](https://github.com/DidYouStudy/App/pull/466) (suggested) |
| Daniel | 2 | [#418](https://github.com/DidYouStudy/App/pull/418) ✅ | [#462](https://github.com/DidYouStudy/App/pull/462) ✅ | [#446](https://github.com/DidYouStudy/App/pull/446) ✅ | [#460](https://github.com/DidYouStudy/App/pull/460) (suggested) |
| Loïs | 2 | [#450](https://github.com/DidYouStudy/App/pull/450) ✅ | [#467](https://github.com/DidYouStudy/App/pull/467) (in review) | [#445](https://github.com/DidYouStudy/App/pull/445) ✅ | [#464](https://github.com/DidYouStudy/App/pull/464) ✅ |
| Tudor | 2 | [#445](https://github.com/DidYouStudy/App/pull/445) ✅ | [#464](https://github.com/DidYouStudy/App/pull/464) ✅ | [#450](https://github.com/DidYouStudy/App/pull/450) ✅ | [#462](https://github.com/DidYouStudy/App/pull/462) ✅ |
| Yuhan | 2 | [#446](https://github.com/DidYouStudy/App/pull/446) ✅ | [#460](https://github.com/DidYouStudy/App/pull/460) (waiting review) | [#418](https://github.com/DidYouStudy/App/pull/418) ✅ | [#452](https://github.com/DidYouStudy/App/pull/452) (in progress) |

Also: [#468](https://github.com/DidYouStudy/App/pull/468) (Maria, #98 part 3, waiting review), [#447](https://github.com/DidYouStudy/App/pull/447) (Tudor, #77/#474 part 3, waiting review), [#452](https://github.com/DidYouStudy/App/pull/452) (in progress by Yuhan) / [#453](https://github.com/DidYouStudy/App/pull/453) (waiting review) and [#454](https://github.com/DidYouStudy/App/pull/454) / [#456](https://github.com/DidYouStudy/App/pull/456) (draft, Steven, #401), [#404](https://github.com/DidYouStudy/App/pull/404) (Steven, #403 CI check, under 100 lines), [#289](https://github.com/DidYouStudy/App/pull/289) (Yuhan, #173 `AGENTS.md`, under 100 lines), [#280](https://github.com/DidYouStudy/App/pull/280) (Yuhan, map fixes, under 100 lines), [#449](https://github.com/DidYouStudy/App/pull/449) (Yuhan, merged, under 100 lines), [#463](https://github.com/DidYouStudy/App/issues/463) / [#439](https://github.com/DidYouStudy/App/issues/439) (Daniel, planned), [#75](https://github.com/DidYouStudy/App/issues/75) / [#380](https://github.com/DidYouStudy/App/issues/380) (Maria, planned), [#440](https://github.com/DidYouStudy/App/issues/440) (Tudor, planned), and [#392](https://github.com/DidYouStudy/App/issues/392) (Yuhan, planned). *(Tudor is also reviewing [#467](https://github.com/DidYouStudy/App/pull/467) as an extra review.)*

Last updated: 2026-12-03. The Scrum Master keeps this table up to date.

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
