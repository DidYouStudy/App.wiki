# Task graph: Sprint 8

Sprint 8: **Task graph** | [Review groups](Review-Groups-Sprint-8)

Sprint dates: Fri 27 Nov to Fri 4 Dec 2026, 9AM. [All Sprints and how to update](Task-Dependency-Graph)

## By subject
```mermaid
graph LR
  subgraph OFF["Offline"]
    I391["#391 Offline banner wiring<br/>Arthur"]:::done
  end
  subgraph MAP["Map"]
    I377["#377 Filter radius on the map<br/>Daniel"]:::done
  end
  subgraph STA["Statistics"]
    I369["#369 Organize ideas on the statistics<br/>Loïs"]:::done
    I378["#378 Choose subjects to track on Preferences screen<br/>Arthur"]:::done
    I380["#380 Rate tracked subjects<br/>Maria"]:::ready
    I372["#372 Statistics screen<br/>Arthur"]:::blocked
    I76["#76 User statistics backend<br/>Steven"]:::done
    I430["#430 Choose event types to track in Preferences<br/>Daniel"]:::done
    I401["#401 Allow text feedback on past sessions from Event Details<br/>Steven"]:::active
    I429["#429 Add mockups of new features to Figma<br/>Tudor"]:::active
    I435["#435 Close remaining undecided statistics decisions<br/>Loïs, Yuhan, Daniel, Steven, Maria"]:::done
    I432["#432 Update documentation for the statistics<br/>Maria"]:::done
    I438["#438 SM aggregate feature & statistic decisions<br/>Daniel"]:::done
    I440["#440 Prompt to track unseen subjects and cap event tasks at 50<br/>Tudor"]:::ready
  end
  subgraph DSH["Dashboard"]
    I381["#381 Add the session feedback repository<br/>Loïs"]:::active
    I77["#77 Show the current sessions card with a progress ring and a Start/Stop toggle<br/>Tudor"]:::active
    I75["#75 Weekly stats visualisation on Dashboard<br/>Maria"]:::active
    I439["#439 Add Start now button and warning dialog to Your Day card<br/>Daniel"]:::blocked
    I392["#392 Notify user for session starts, breaks, and planned ends<br/>Yuhan"]:::ready
    I443["#443 StudyLog Firestore storage & rules<br/>Loïs"]:::active
    I463["#463 Redesign Dashboard Your Day card<br/>Daniel"]:::active
  end
  subgraph PRF["Profile & Settings"]
    I434["#434 Show profile picture in topBars and Event Details<br/>Yuhan"]:::done
    I436["#436 Delete a profile picture<br/>Yuhan"]:::active
    I98["#98 App Settings screen with theme and device preferences<br/>Maria"]:::active
  end
  subgraph CIQ["CI & Quality"]
    I395["#395 Validate group session values in rules<br/>Steven"]:::active
    I403["#403 Add a CI check for PR milestone and label<br/>Steven"]:::active
    I173["#173 Review and improve AGENTS.md<br/>Yuhan"]:::active
  end
  I369 --> I76
  I378 --> I380
  I378 --> I372
  I378 --> I76
  I381 --> I76
  I381 --> I77
  I430 --> I76
  I430 --> I77
  I381 -.-> I401
  I76 --> I75
  I430 -.-> I378
  I429 -.-> I401
  I429 -.-> I75
  I77 -.-> I75
  I76 --> I372
  I75 --> I372
  I439 -.-> I77
  I98 -.-> I392
  I98 -.-> I77
  I392 -.-> I77
  I434 -.-> I436
  I443 -.-> I77
  I443 -.-> I76
  I443 -.-> I401
  I463 --> I439
  classDef active fill:#ffd9b0,stroke:#d9742b,color:#4a2406
  classDef ready fill:#fff1b8,stroke:#b88a00,color:#3d2e00
  classDef blocked fill:#ffd0d0,stroke:#cf2c2c,color:#5a1010
  classDef done fill:#d0f0d6,stroke:#2da44e,color:#0f3d1e
```

**Boxes:** orange = in progress, yellow = ready to start, red = blocked, green = done.

**Arrows:** a solid arrow means the first task must finish first. A dashed arrow means the tasks should coordinate, but neither has to wait.

## By person

This shows what is assigned **so far**, not final workload. Code work is shown as **PRs** (more than 100 lines of code changed), so a task with two large PRs counts twice; non-code work and code with no PR yet are shown as issues marked *(planned)*. Compare people by effort, not by number of boxes. The boxes do not necessarily take into account participation in group discussions, personal initiatives or autonomy.

**Effort is an estimate and might be inaccurate.** Everyone can update the effort (outline) of their own tasks on this page when they know better.

**Markers:** ✅ done, 🚧 in development / in review (close these first), ⭐ the logical next non-blocked task for that person once open PRs and in-development work are finished.

```mermaid
graph TB
  subgraph P0["Daniel, SM"]
    direction LR
    B435["#435 Close undecided stats decisions (team) ✅"]:::design
    B438["#438 SM aggregate feature & stat decisions ✅"]:::team
    B418["#418 Filter radius on map (for #377) ✅"]:::frontend
    B462["#462 Choose event types to track (for #430) ✅"]:::frontend
    B463["#463 Redesign Your Day card 🚧"]:::frontend
    B439["#439 Start now button on Your Day card (planned) ⭐"]:::frontend
    B435 ~~~ B438 ~~~ B418 ~~~ B462 ~~~ B463 ~~~ B439
  end
  subgraph P1["Arthur, PO"]
    direction LR
    B409["#409 Offline banner wiring (for #391) ✅"]:::wiring
    B457["#457 Choose subjects to track (for #378) ✅"]:::frontend
    B372["#372 Subject Detail statistics screen (planned) ⭐"]:::frontend
    B409 ~~~ B457 ~~~ B372
  end
  subgraph P2["Maria"]
    direction LR
    B432["#432 Update documentation for statistics ✅"]:::design
    B465["#465 App Settings data layer (for #98/#476, 1/3) ✅"]:::frontend
    B466["#466 App Settings ViewModel (for #98/#477, 2/3) ✅"]:::frontend
    B468["#468 App Settings screen (for #98/#478, 3/3) 🚧"]:::frontend
    B75["#75 Weekly stats on Dashboard 🚧"]:::wiring
    B380["#380 Rate tracked subjects on Preferences (planned) ⭐"]:::frontend
    B432 ~~~ B465 ~~~ B466 ~~~ B468 ~~~ B75 ~~~ B380
  end
  subgraph P3["Steven"]
    direction LR
    B442["#442 Dashboard study statistics (for #76) ✅"]:::backend
    B398["#398 Validate group session rules (for #395) 🚧"]:::backend
    B404["#404 CI PR milestone & label check (for #403, <100 lines) 🚧"]:::quality
    B452["#452 Session comment VM (for #401, 1/4) 🚧"]:::frontend
    B453["#453 Session comment screen (for #401, 2/4) 🚧"]:::frontend
    B454["#454 Session comment dictation (for #401, 3/4, draft) 🚧"]:::frontend
    B456["#456 Event Details comment (for #401, 4/4, draft) 🚧"]:::frontend
    B442 ~~~ B398 ~~~ B404 ~~~ B452 ~~~ B453 ~~~ B454 ~~~ B456
  end
  subgraph P4["Loïs"]
    direction LR
    B369["#369 Organize stats decisions ✅"]:::design
    B450["#450 StudyLog Firestore rules (for #443) ✅"]:::backend
    B381["#381 Session feedback repository 🚧"]:::backend
    B467["#467 StudyLog Firestore storage (for #443) 🚧"]:::backend
    B369 ~~~ B450 ~~~ B381 ~~~ B467
  end
  subgraph P5["Tudor"]
    direction LR
    B445["#445 Current event card VM (for #77/#473, 1/3) ✅"]:::frontend
    B464["#464 Current event card ring (for #77/#474, 2/3) ✅"]:::frontend
    B429["#429 Add mockups of new features to Figma 🚧"]:::design
    B447["#447 Current event card carousel (for #77/#474, 3/3) 🚧"]:::frontend
    B440["#440 Prompt unseen subjects & cap tasks at 50 (planned) ⭐"]:::frontend
    B445 ~~~ B464 ~~~ B429 ~~~ B447 ~~~ B440
  end
  subgraph P6["Yuhan"]
    direction LR
    B446["#446 Profile picture in topBars & Event Details (for #434) ✅"]:::frontend
    B289["#289 Review & improve AGENTS.md (for #173, <100 lines) 🚧"]:::team
    B460["#460 Remove profile picture (for #436) 🚧"]:::frontend
    B392["#392 Session start, break & end notifications (planned) ⭐"]:::backend
    B446 ~~~ B289 ~~~ B460 ~~~ B392
  end
  P0 ~~~ P1 ~~~ P2 ~~~ P3 ~~~ P4 ~~~ P5 ~~~ P6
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
  class B435,B418,B462,B463,B439,B432,B380,B404,B369,B381,B440,B289 small
  class B438,B392,B450,B467,B409,B457,B372,B465,B466,B468,B398,B442,B452,B453,B454,B456,B75,B464,B446,B460 medium
  class B429,B445,B447 large
```

**Order:** each row reads left to right in suggested working order: done, already open PRs and in-development tasks to close first, then the next non-blocked task (⭐), then the remaining tasks.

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
