# Task graph: Sprint 6

Sprint 6: **Task graph** | [Review groups](Review-Groups-Sprint-6)

Sprint dates: Fri 13 Nov to Fri 20 Nov 2026, 9AM. [All Sprints and how to update](Task-Dependency-Graph)

This page changes as the Sprint moves. Its history shows earlier states.

Assignees are flexible and can change during the Sprint.

## By subject

```mermaid
graph LR
  subgraph FIX["Fix and polish"]
    I303["#303 Combine events and joined sessions<br/>Tudor"]:::done
    I304["#304 Group sessions in the Calendar<br/>Steven"]:::done
    I300["#300 Unique username<br/>Arthur"]:::done
    I322["#322 Edit username in Settings<br/>Arthur"]:::done
    I319["#319 Who joined a group session<br/>Steven"]:::done
    I299["#299 Missing filter rows<br/>Loïs"]:::done
    I321["#321 Join and leave progress<br/>Loïs"]:::done
    I71["#71 Sessions on the dashboard<br/>Daniel"]:::done
    I77["#77 Current session on the dashboard<br/>Unassigned"]:::ready
    I310["#310 My location on the map<br/>Daniel"]:::done
    I311["#311 Extract the top app bars<br/>Tudor"]:::done
    I325["#325 Group sessions in Event Details<br/>Steven"]:::done
    I326["#326 Open group sessions from the Calendar<br/>Steven"]:::active
    I327["#327 Calendar loading indicator<br/>Steven"]:::ready
  end
  subgraph OFF["Offline"]
    I234["#234 Preferences offline<br/>Yuhan"]:::done
    I305["#305 Cached group sessions offline<br/>Maria"]:::done
    I306["#306 Block group session actions offline<br/>Maria"]:::ready
    I323["#323 Offline banner in the top bars<br/>Tudor"]:::done
  end
  subgraph PRF["Profile"]
    I97["#97 Profile picture<br/>Yuhan"]:::done
  end
  I303 --> I304
  I303 --> I71
  I71 --> I77
  I304 --> I327
  I300 --> I322
  I300 -.-> I319
  I319 -.-> I325
  I325 --> I326
  I305 --> I306
  I321 --> I306
  I299 -.-> I321
  I311 -.-> I323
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
    I299["#299 Missing filter rows, PR #324 ✅"]:::frontend
    I321["#321 Join and leave progress, PR #340 ✅"]:::frontend
    I299 ~~~ I321
  end
  subgraph P1["Tudor"]
    direction LR
    I303["#303 Combine events and sessions, PR #316 ✅"]:::backend
    I311["#311 Extract top app bars, PR #312 ✅"]:::quality
    I323["#323 Offline banner, PR #334 ✅"]:::frontend
    I303 ~~~ I311 ~~~ I323
  end
  subgraph P2["Arthur"]
    direction LR
    I300["#300 Unique username, PR #320 ✅"]:::backend
    I322["#322 Edit username in Settings, PR #336 ✅"]:::wiring
    I300 ~~~ I322
  end
  subgraph P3["Steven, PO"]
    direction LR
    I304["#304 Group sessions in the Calendar, PR #317 ✅"]:::frontend
    I319["#319 Who joined a group session, PR #328 ✅"]:::frontend
    I325["#325 Group sessions in Event Details, PR #341 ✅"]:::backend
    I326["#326 Open group sessions from the Calendar, PR #360 (waiting review)"]:::wiring
    I327["#327 Calendar loading indicator (planned)"]:::frontend
    I304 ~~~ I319 ~~~ I325 ~~~ I326 ~~~ I327
  end
  subgraph P4["Maria"]
    direction LR
    I305["#305 Cached group sessions offline, PRs #331 #332 #333 ✅"]:::backend
    I306["#306 Block group session actions offline (planned) ⭐"]:::frontend
    I305 ~~~ I306
  end
  subgraph P5["Daniel"]
    direction LR
    I313["#313 CI emulator size, PR #314 ✅ (under 100 lines)"]:::quality
    I71["#71 Sessions on the dashboard, PR #352 ✅"]:::frontend
    I310["#310 My location on the map, PR #351 ✅"]:::frontend
    I313 ~~~ I71 ~~~ I310
  end
  subgraph P6["Yuhan"]
    direction LR
    I234["#234 Preferences offline, PR #318 ✅"]:::backend
    I97["#97 Profile picture, PR #350 ✅ (screen part in #355)"]:::frontend
        I173["#173 AGENTS.md, PR #289 (Sprint 5, waiting review)"]:::team
    I234 ~~~ I97 ~~~ I173
  end
  subgraph P7["Not assigned yet"]
    direction LR
    I77["#77 Current session on the dashboard"]:::frontend
    I111["#111 Fix CI flakiness (small fix)"]:::quality
    I77 ~~~ I111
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
  class I299,I303,I311,I323,I300,I322,I319,I305,I306,I313,I310,I77,I173,I327,I111,I97 small
  class I321,I304,I71,I234,I325,I326 medium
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