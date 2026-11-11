# Task graph: Sprint 6

Sprint 6: **Task graph** | [Review groups](Review-Groups-Sprint-6)

Sprint dates: Fri 13 Nov to Fri 20 Nov 2026, 9AM. [All Sprints and how to update](Task-Dependency-Graph)

This page changes as the Sprint moves. Its history shows earlier states.

Assignees are flexible and can change during the Sprint.

## By subject

```mermaid
graph LR
  subgraph LOC["Location, GPS and Maps"]
    LOC0["(no task yet)"]:::ready
  end
  subgraph EVT["Event Details and Wiring"]
    EVT0["(no task yet)"]:::ready
  end
  subgraph GRP["Group sessions"]
    GRP0["(no task yet)"]:::ready
  end
  subgraph TST["Tests and Quality"]
    TST0["(no task yet)"]:::ready
  end
  subgraph ORG["Design and Non-code"]
    ORG0["(no task yet)"]:::ready
  end
  %% Replace each placeholder with tasks, e.g. I123["#123 Task title<br/>Name"]:::ready
  %% Solid arrow: I123 --> I124 (blocked by). Dashed arrow: I123 -.-> I124 (coordinate).
  classDef active fill:#ffd9b0,stroke:#d9742b,color:#4a2406
  classDef ready fill:#fff1b8,stroke:#b88a00,color:#3d2e00
  classDef blocked fill:#ffd0d0,stroke:#cf2c2c,color:#5a1010
  classDef done fill:#d0f0d6,stroke:#2da44e,color:#0f3d1e
```

**Boxes:** orange = in progress, yellow = ready to start, red = blocked, green = done.

**Arrows:** a solid arrow means the first task must finish first. A dashed arrow means the tasks should coordinate, but neither has to wait.

## By person

This shows what is assigned **so far**, not final workload. Code work is shown as **PRs** (more than 100 lines of code changed), so a task with two large PRs counts twice; non-code work and code with no PR yet are shown as issues marked *(planned)*. The last row lists work with no owner yet. Compare people by effort, not by number of boxes. The boxes do not necessarily take into account participation in group discussions, personal initiatives or autonomy.

**Effort is an estimate and might be inaccurate.** Everyone can update the effort (outline) of their own tasks on this page when they know better.

**Markers:** ✅ done, 🚧 in development, ⭐ the logical next task for that person, once what is in development is finished (it may still be blocked today).

```mermaid
graph TB
  subgraph P0["Loïs, SM"]
    direction LR
    P0T0["(tasks to add)"]:::later
  end
  subgraph P1["Tudor"]
    direction LR
    P1T0["(tasks to add)"]:::later
  end
  subgraph P2["Arthur"]
    direction LR
    P2T0["(tasks to add)"]:::later
  end
  subgraph P3["Steven"]
    direction LR
    P3T0["(tasks to add)"]:::later
  end
  subgraph P4["Maria"]
    direction LR
    P4T0["(tasks to add)"]:::later
  end
  subgraph P5["Daniel"]
    direction LR
    P5T0["(tasks to add)"]:::later
  end
  subgraph P6["Yuhan"]
    direction LR
    P6T0["(tasks to add)"]:::later
  end
  subgraph P7["Not assigned yet"]
    direction LR
    P7T0["(tasks to add)"]:::later
  end
  P0 ~~~ P1 ~~~ P2 ~~~ P3 ~~~ P4 ~~~ P5 ~~~ P6 ~~~ P7
  %% Add the Product Owner role next to their name, e.g. "Arthur, PO".
  %% Replace each placeholder with tasks, e.g. I123["#123 Task title (planned)"]:::frontend, then order them with I123 ~~~ I124
  classDef frontend fill:#cfe2ff,stroke:#1f6feb,color:#1f2328
  classDef backend fill:#e4d7ff,stroke:#7a42d6,color:#1f2328
  classDef wiring fill:#ffd6ec,stroke:#c93a8c,color:#1f2328
  classDef design fill:#fff1b8,stroke:#b88a00,color:#1f2328
  classDef quality fill:#d0f0d6,stroke:#2da44e,color:#1f2328
  classDef team fill:#e6e6e6,stroke:#6e7781,color:#1f2328
  classDef small stroke-width:1px
  classDef medium stroke-width:3px
  classDef large stroke-width:6px
  classDef later fill:#ffffff,stroke:#6e7781,stroke-dasharray:5 5,color:#1f2328
  %% class I123,I124 small
  %% class I125 medium
  %% class I126 large
```

**Order:** each row reads left to right in suggested working order: what is already started, then what the next tasks depend on, then the rest.

**Colours show the type of task, matching the Scrum Board:**

```mermaid
graph LR
  K0["Frontend"]:::frontend
  K1["Backend"]:::backend
  K2["Wiring"]:::wiring
  K3["Design and discussion"]:::design
  K4["Cleanup, refactor, bug fix, testing"]:::quality
  K5["Scrum Master, Product Owner, team work"]:::team
  K0 ~~~ K1 ~~~ K2 ~~~ K3 ~~~ K4 ~~~ K5
  classDef frontend fill:#cfe2ff,stroke:#1f6feb,color:#1f2328
  classDef backend fill:#e4d7ff,stroke:#7a42d6,color:#1f2328
  classDef wiring fill:#ffd6ec,stroke:#c93a8c,color:#1f2328
  classDef design fill:#fff1b8,stroke:#b88a00,color:#1f2328
  classDef quality fill:#d0f0d6,stroke:#2da44e,color:#1f2328
  classDef team fill:#e6e6e6,stroke:#6e7781,color:#1f2328
```

**Outline shows the effort,** which combines time, complexity and uncertainty. The highest of the three sets the level:

- **Low:** small or repetitive, with a clear path and little risk.
- **Medium:** some design choices or several files, with a few unknowns.
- **High:** complex or uncertain, crosses layers, or depends on others.

```mermaid
graph LR
  Z0["Low effort"]:::small
  Z1["Medium effort"]:::medium
  Z2["High effort"]:::large
  Z0 ~~~ Z1 ~~~ Z2
  classDef small fill:#ffffff,stroke:#57606a,stroke-width:1px,color:#1f2328
  classDef medium fill:#ffffff,stroke:#57606a,stroke-width:3px,color:#1f2328
  classDef large fill:#ffffff,stroke:#57606a,stroke-width:6px,color:#1f2328
```
## Time reference

A rough guide for estimating, not a rule. Estimates on the board have been too low, so use these as a starting point and correct them with your own experience.

| Effort | Typical time | Estimate on the board |
|---|---|---|
| Low | 2 to 3 hours | 3 hours |
| Medium | 4 to 6 hours | 5 hours |
| High | 7 to 10 hours | 8 hours |