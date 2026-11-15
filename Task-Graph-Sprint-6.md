# Task graph: Sprint 6

Sprint 6: [Roadmap](Roadmap-Sprint-6) | **Task graph** | [Review groups](Review-Groups-Sprint-6)

Sprint dates: Fri 13 Nov to Fri 20 Nov 2026, 9AM. [All Sprints and how to update](Task-Dependency-Graph)

This page changes as the Sprint moves. Its history shows earlier states.

Assignees are flexible and can change during the Sprint.

## By subject

```mermaid
graph LR
  subgraph GRP["Group sessions"]
    I299["#299 Missing filter rows<br/>Loïs"]:::ready
    I300["#300 Unique username<br/>Arthur"]:::ready
  end
  subgraph CAL["Calendar and Dashboard"]
    I303["#303 Combine events and joined sessions<br/>Tudor"]:::ready
    I304["#304 Group sessions in the Calendar<br/>Steven"]:::blocked
    I71["#71 Weekly sessions on the dashboard<br/>Daniel"]:::blocked
    I77["#77 Current session on the dashboard<br/>Yuhan"]:::blocked
  end
  subgraph OFF["Offline"]
    I305["#305 Cached group sessions offline<br/>Maria"]:::ready
    I306["#306 Block group session actions offline<br/>Unassigned"]:::blocked
    I234["#234 Preferences offline<br/>Yuhan"]:::ready
  end
  subgraph PRF["Profile and Settings"]
    I97["#97 Profile picture cloud storage<br/>Unassigned"]:::ready
  end
  subgraph TST["Tests and Quality"]
    I111["#111 Fix CI flakiness<br/>Unassigned"]:::ready
  end
  I303 --> I304
  I303 --> I71
  I71 --> I77
  I305 --> I306
  I299 -.-> I305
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
    I299["#299 Missing filter rows (planned) ⭐"]:::frontend
    I299
  end
  subgraph P1["Tudor"]
    direction LR
    I303["#303 Combine events and joined sessions (planned) ⭐"]:::backend
    I303
  end
  subgraph P2["Arthur"]
    direction LR
    I300["#300 Unique username (planned) ⭐"]:::backend
    I300
  end
  subgraph P3["Steven, PO"]
    direction LR
    I304["#304 Group sessions in the Calendar (planned) ⭐"]:::frontend
    I304
  end
  subgraph P4["Maria"]
    direction LR
    I305["#305 Cached group sessions offline (planned) ⭐"]:::backend
    I305
  end
  subgraph P5["Daniel"]
    direction LR
    I71["#71 Weekly sessions on the dashboard (planned) ⭐"]:::frontend
    I71
  end
  subgraph P6["Yuhan"]
    direction LR
    I234["#234 Preferences offline (planned) ⭐"]:::backend
    I77["#77 Current session on the dashboard (planned)"]:::frontend
    I234 ~~~ I77
  end
  subgraph P7["Not assigned yet"]
    direction LR
    I306["#306 Block group session actions offline"]:::frontend
    I97["#97 Profile picture cloud storage"]:::frontend
    I111["#111 Fix CI flakiness"]:::quality
    I306 ~~~ I97 ~~~ I111
  end
  P0 ~~~ P1 ~~~ P2 ~~~ P3 ~~~ P4 ~~~ P5 ~~~ P6 ~~~ P7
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
  class I299,I303,I300,I305,I77,I306,I97,I111 small
  class I304,I71,I234 medium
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