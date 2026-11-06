### Page 2: `Review-Groups-Sprint-5.md`

```markdown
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