# Task graph: Sprint 4

Sprint 4: **Task graph** | [Review groups](Review-Groups-Sprint-4)

Sprint goal: to be confirmed at the Sunday 1 Nov stand-up. [All Sprints and how to update](Task-Dependency-Graph)

This page changes as the Sprint moves. Its history shows earlier states.

Assignees are flexible and can change during the Sprint.

## By subject

```mermaid
graph LR
  subgraph CAL["Calendar and Dashboard: create and view events"]
    I80["#80 Calendar ViewModel and cards<br/>Yuhan"]:::active
    I30["#30 Add event pickers<br/>Tudor"]:::done
    I155["#155 Edit event screen<br/>Maria"]:::active
    I79["#79 Wire calendar, dashboard and forms<br/>Tudor"]:::active
    I189["#189 Dashboard add button options<br/>Tudor"]:::ready
    I186["#186 Event detail card design<br/>Tudor"]:::done
  end
  subgraph GRP["Group sessions"]
    I175["#175 Firestore mapper and rules<br/>Loïs"]:::done
    I176["#176 Firestore repository<br/>Loïs"]:::active
    I199["#199 Shared form components<br/>Daniel"]:::done
    I202["#202 Group session form ViewModel<br/>Daniel"]:::active
    I139["#139 Add and edit form<br/>Daniel"]:::active
    I166["#166 Wire group sessions<br/>Daniel"]:::blocked
    I165["#165 Host names and time<br/>Loïs"]:::ready
    I169["#169 Choose sensor feature<br/>Daniel"]:::done
  end
  subgraph TST["Tests"]
    I174["#174 Repository injection<br/>Arthur"]:::active
    I168["#168 Firebase emulator test<br/>Arthur"]:::blocked
  end
  subgraph LEG["Legacy cleanup"]
    I167["#167 Back navigation bug<br/>Maria"]:::done
    I126["#126 Hard-coded UI values<br/>Arthur"]:::active
    I172["#172 Sonar and dead code<br/>Steven"]:::ready
    I180["#180 Common model core<br/>Steven"]:::active
    I173["#173 AGENTS.md<br/>Yuhan"]:::ready
  end
  subgraph ORG["Non-code"]
    I177["#177 Product Backlog<br/>Daniel"]:::active
    I178["#178 Board, task graph and review groups<br/>Steven"]:::done
    I171["#171 Architecture diagram<br/>Maria"]:::active
    I207["#207 Scrum Master guide and process wiki<br/>Steven"]:::done
  end
  I30 --> I155
  I155 --> I79
  I80 --> I79
  I30 --> I79
  I186 --> I80
  I139 --> I166
  I174 --> I168
  I175 --> I176
  I30 -.-> I139
  I167 -.-> I79
  I189 -.-> I79
  I202 -.-> I139
  I202 -.-> I166
  I176 -.-> I180
  I174 -.-> I176
  I176 -.-> I169
  I177 -.-> I169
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
  subgraph P0["Steven, SM"]
    direction LR
    I178["#178 Board, task graph and review groups ✅"]:::team
    I207["#207 Scrum Master guide and process wiki ✅"]:::team
    PR195["#195 Rename to PersonalEvent (for #180) ✅"]:::quality
    PR197["#197 Shared EventDetails (for #180) 🚧"]:::quality
    I172["#172 Sonar and dead code (planned) ⭐"]:::quality
    I178 ~~~ I207 ~~~ PR195 ~~~ PR197 ~~~ I172
  end
  subgraph P1["Daniel, PO"]
    direction LR
    I169["#169 Choose sensor feature ✅"]:::design
    PR157["#157 Shared add button (for #156) ✅"]:::frontend
    PR200["#200 Shared form components (for #199) ✅"]:::quality
    I177["#177 Product Backlog 🚧"]:::team
    PR203["#203 Group session ViewModel (for #202) 🚧"]:::backend
    I139["#139 Group session form (planned) 🚧"]:::frontend
    I166["#166 Wire group sessions (planned) ⭐"]:::wiring
    I169 ~~~ PR157 ~~~ PR200 ~~~ I177 ~~~ PR203 ~~~ I139 ~~~ I166
  end
  subgraph P2["Yuhan"]
    direction LR
    PR190["#190 Calendar ViewModel (for #80) ✅"]:::frontend
    PR205["#205 Calendar event cards (for #80) 🚧"]:::frontend
    I173["#173 AGENTS.md (planned) ⭐"]:::team
    PR190 ~~~ PR205 ~~~ I173
  end
  subgraph P3["Tudor"]
    direction LR
    I186["#186 Event detail card design ✅"]:::design
    PR188["#188 Add event screen (for #30) ✅"]:::frontend
    PR206["#206 Wire calendar and dashboard (for #79) 🚧"]:::wiring
    I189["#189 Dashboard add button options (planned) ⭐"]:::frontend
    I186 ~~~ PR188 ~~~ PR206 ~~~ I189
  end
  subgraph P4["Maria"]
    direction LR
    PR204["#204 Back navigation fix (for #167) ✅"]:::quality
    I171["#171 Architecture diagram 🚧"]:::design
    I155["#155 Edit event screen (planned) 🚧"]:::frontend
    PR204 ~~~ I171 ~~~ I155
  end
  subgraph P5["Loïs"]
    direction LR
    PR191["#191 Group session rules (for #175) ✅"]:::backend
    PR193["#193 Group session repository (for #176) 🚧"]:::backend
    I165["#165 Host names and time (planned) ⭐"]:::backend
    PR191 ~~~ PR193 ~~~ I165
  end
  subgraph P6["Arthur"]
    direction LR
    PR192["#192 UI values to resources (for #126) 🚧"]:::quality
    I174["#174 Repository injection (planned) 🚧"]:::quality
    I168["#168 Firebase emulator test (planned) ⭐"]:::quality
    PR192 ~~~ I174 ~~~ I168
  end
  subgraph P7["Not assigned yet"]
    direction LR
    I181["#181 Second end-to-end test"]:::quality
    I183["#183 UX review"]:::design
    I182["#182 Figma for M2"]:::design
    N1["Location tasks: to be created after #169"]:::later
    I181 ~~~ I183 ~~~ I182 ~~~ N1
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
  class I172,I177,I169,I173,I186,I171,I207,PR195,PR157,PR204 small
  class I166,I155,I165,I174,I183,I189,I182,PR200,PR203,PR192,PR205,PR206,PR188 medium
  class I178,I139,I168,I181,PR197,PR190,PR191,PR193 large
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

**Where this comes from.** Few tasks have recorded actual time, so these are only four examples: #156 was estimated at 1 hour and took 2.5 hours, #178 (board cleanup, task graph and review groups) was estimated at 4 hours and took about 10, #30 (add event screen) was estimated at 5 hours and took 4, and #169 (location discussion) was estimated at 3 hours and took 3. So estimates were too low for two tasks, right for one and a little high for one. Time varies a lot between people for similar tasks, and a large PR is not always a long one: #188 changed about 1,450 lines (many of them tests) as part of #30, which took 4 hours, so we rated it Medium.

Please record the **Actual Time** on the board when you finish a task, so this table can be corrected with real numbers.
