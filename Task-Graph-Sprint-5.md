# Task graph: Sprint 5

Sprint 5: **Task graph** | [Review groups](Review-Groups-Sprint-5)

Sprint dates: Fri 6 Nov to Fri 13 Nov 2026, 9AM. [All Sprints and how to update](Task-Dependency-Graph)

This page changes as the Sprint moves. Its history shows earlier states.

Assignees are flexible and can change during the Sprint.

## By subject

```mermaid
graph LR
  subgraph LOC["Location, GPS and Maps"]
    I216["#216 Geodesic Calculator & Domain Models<br/>Tudor"]:::done
    I217["#217 LocationProvider & Fused Implementation<br/>Arthur"]:::active
    I219["#219 Campus Locations JSON & Repository<br/>Steven"]:::active
    I220["#220 ViewModel Proximity & Radius Pipeline<br/>Maria"]:::blocked
    I221["#221 GPS Permission & Filter Bar Controls<br/>Loïs"]:::blocked
    I222["#222 Distance Badge & Navigation Intent<br/>Daniel"]:::blocked
    I223["#223 In-App Campus Map Screen<br/>Yuhan"]:::active
    I213["#213 Searchable Location Picker Dialog<br/>Yuhan"]:::ready
  end
  subgraph EVT["Event Details and Wiring"]
    I215["#215 Event details backend<br/>Tudor"]:::ready
    I214["#214 Event details frontend<br/>Maria"]:::blocked
    I211["#211 Wire Event cards to Details & Edit<br/>Steven"]:::blocked
    I212["#212 Fix time picker landscape UI<br/>Tudor"]:::ready
  end
  subgraph GRP["Group sessions"]
    I139["#139 Add and edit form<br/>Daniel"]:::active
    I166["#166 Wire group sessions<br/>Daniel"]:::blocked
    I165["#165 Host names and time<br/>Loïs"]:::ready
  end
  subgraph TST["Tests and Quality"]
    I168["#168 Firebase emulator test<br/>Arthur"]:::ready
    I181["#181 Second end-to-end test<br/>Arthur"]:::ready
    I172["#172 Sonar and dead code<br/>Steven"]:::ready
  end
  subgraph ORG["Design and Non-code"]
    I171["#171 Update architecture diagram<br/>Maria"]:::active
    I182["#182 Update Figma for M2<br/>Tudor"]:::active
    I173["#173 Review and improve AGENTS.md<br/>Yuhan"]:::ready
    I229["#229 Add app icon<br/>Unassigned"]:::ready
    I183["#183 Review UX<br/>Unassigned"]:::ready
  end
  I216 --> I219
  I216 --> I220
  I217 --> I220
  I219 --> I220
  I220 --> I221
  I220 --> I222
  I215 --> I214
  I214 --> I211
  I215 --> I211
  I139 --> I166
  I219 -.-> I213
  I223 -.-> I219
  I165 -.-> I166
  I202 -.-> I139
  I176 -.-> I165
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
  subgraph P0["Tudor, SM"]
    direction LR
    I216["#216 Geodesic Calculator & Models (planned) ⭐"]:::backend
    I215["#215 Event details backend (planned)"]:::backend
    I212["#212 Landscape time picker fix (planned)"]:::quality
    I182["#182 Update Figma for M2 (planned)"]:::design
    I216 ~~~ I215 ~~~ I212 ~~~ I182
  end
  subgraph P1["Arthur, PO"]
    direction LR
    I217["#217 LocationProvider & Fused Impl (planned) ⭐"]:::backend
    I168["#168 Firebase emulator test (planned)"]:::quality
    I181["#181 Second end-to-end test (planned)"]:::quality
    I217 ~~~ I168 ~~~ I181
  end
  subgraph P2["Steven"]
    direction LR
    I219["#219 Campus Locations Repository (planned) 🚧"]:::backend
    I211["#211 Wire Event cards to Details (planned) ⭐"]:::wiring
    I172["#172 Sonar and dead code (planned)"]:::quality
    I219 ~~~ I211 ~~~ I172
  end
  subgraph P3["Maria"]
    direction LR
    I171["#171 Architecture diagram (planned) 🚧"]:::design
    I220["#220 ViewModel Proximity Filtering (planned) ⭐"]:::backend
    I214["#214 Event details frontend (planned)"]:::frontend
    I171 ~~~ I220 ~~~ I214
  end
  subgraph P4["Daniel"]
    direction LR
    I139["#139 Group session form (planned) ⭐"]:::frontend
    I166["#166 Wire group sessions (planned)"]:::wiring
    I222["#222 Distance Badge & Navigation (planned)"]:::frontend
    I139 ~~~ I166 ~~~ I222
  end
  subgraph P5["Loïs"]
    direction LR
    I165["#165 Host names and time (planned) ⭐"]:::backend
    I221["#221 GPS Permission & Filter Controls (planned)"]:::frontend
    I165 ~~~ I221
  end
  subgraph P6["Yuhan"]
    direction LR
    I223["#223 In-App Campus Map Screen (planned) ⭐"]:::frontend
    I213["#213 Searchable Location Picker (planned)"]:::frontend
    I173["#173 Review and improve AGENTS.md (planned)"]:::team
    I223 ~~~ I213 ~~~ I173
  end
  subgraph P7["Not assigned yet"]
    direction LR
    I229["#229 Add app icon"]:::design
    I183["#183 Review UX"]:::design
    I233["#233 Server-side Firestore queries"]:::quality
    I234["#234 Offline user preferences"]:::backend
    I235["#235 Extract Common Form State"]:::quality
    I229 ~~~ I183 ~~~ I233 ~~~ I234 ~~~ I235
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
  class I171,I172,I173,I182,I212,I229 small
  class I165,I181,I183,I211,I213,I214,I215,I217,I219,I221,I222,I233,I234,I235 medium
  class I139,I166,I168,I216,I220,I223 large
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