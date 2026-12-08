# Task graph: Sprint 9

Sprint 9: **Task graph** | [Review groups](Review-Groups-Sprint-9)

Sprint dates: Fri 4 Dec to Fri 11 Dec 2026, 9AM. [All Sprints and how to update](Task-Dependency-Graph)

## By subject
```mermaid
graph LR
  subgraph OFF["Offline"]
    I408["#408 Improve offline profile picture behavior<br/>Loïs"]:::ready
  end
  subgraph MAP["Map"]
    I496["#496 Button to center the map on EPFL<br/>Not assigned"]:::ready
    I498["#498 Allow adding preferred study locations<br/>Loïs"]:::active
  end
  subgraph STA["Statistics"]
    I380["#380 Rate tracked subjects<br/>Maria"]:::active
    I372["#372 Statistics screen<br/>Arthur"]:::ready
    I401["#401 Allow text feedback on past sessions from Event Details<br/>Steven"]:::active
    I440["#440 Prompt to track unseen subjects<br/>Tudor"]:::done
    I486["#486 Cap event form tasks at 50<br/>Tudor"]:::done
  end
  subgraph DSH["Dashboard"]
    I381["#381 Add the session feedback repository<br/>Loïs"]:::active
    I75["#75 Weekly stats visualisation on Dashboard<br/>Maria"]:::done
    I439["#439 Add Start now button and warning dialog to Your Day card<br/>Daniel"]:::blocked
    I392["#392 Notify user for session starts, breaks, and planned ends<br/>Yuhan"]:::active
    I463["#463 Redesign Dashboard Your Day card<br/>Daniel"]:::active
    I471["#471 Refactor the StudyRingCalculator logic<br/>Tudor"]:::done
    I481["#481 Fix error when ending an active session after under 1 min<br/>Tudor"]:::done
    I484["#484 Enforce 45/15 focus and break periods for COURSE events<br/>Tudor"]:::active
  end
  subgraph PRF["Profile & Settings"]
    I499["#499 Delete a user account<br/>Not assigned"]:::ready
    I472["#472 Remove unused UserAccount.photoUrl field<br/>Not assigned"]:::ready
    I128["#128 Show the profile error message<br/>Yuhan"]:::ready
  end
  subgraph CIQ["CI & Quality"]
    I403["#403 Add a CI check for PR milestone and label<br/>Steven"]:::done
    I173["#173 Review and improve AGENTS.md<br/>Yuhan"]:::active
    I110["#110 Change applicationId and Firebase app<br/>Arthur"]:::active
    I495["#495 Share Firestore event date fields<br/>Steven"]:::active
    I451["#451 Move the subject key out of the Firestore mapper<br/>Steven"]:::active
    I376["#376 Replace inline keys with constants<br/>Steven"]:::ready
    I475["#475 Update README.md for M3 submission<br/>Not assigned"]:::ready
  end
  I75 --> I372
  I463 --> I439
  I381 -.-> I401
  I471 -.-> I481
  I471 -.-> I484
  I440 -.-> I486
  I495 -.-> I451
  I451 -.-> I376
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
    B463["#463 Redesign Your Day card 🚧"]:::frontend
    B439["#439 Start now button on Your Day card (planned) ⭐"]:::frontend
    B463 ~~~ B439
  end
  subgraph P1["Arthur, PO"]
    direction LR
    B487["#487 Change applicationId (for #110, draft, <100 lines) 🚧"]:::quality
    B372["#372 Subject Detail statistics screen (planned) ⭐"]:::frontend
    B487 ~~~ B372
  end
  subgraph P2["Maria"]
    direction LR
    B488["#488 Weekly stats on Dashboard (for #75) ✅"]:::wiring
    B380["#380 Rate tracked subjects on Preferences 🚧"]:::frontend
    B488 ~~~ B380
  end
  subgraph P3["Steven"]
    direction LR
    B404["#404 CI PR milestone & label check (for #403, <100 lines) ✅"]:::quality
    B453["#453 Session comment screen (for #401, 2/4) 🚧"]:::frontend
    B454["#454 Session comment dictation (for #401, 3/4) 🚧"]:::frontend
    B456["#456 Event Details comment (for #401, 4/4) 🚧"]:::frontend
    B493["#493 Share Firestore event date fields (for #495, draft, <100 lines) 🚧"]:::quality
    B494["#494 Extract subject key normalization (for #451, draft, <100 lines) 🚧"]:::quality
    B376["#376 Replace inline keys with constants (planned) ⭐"]:::quality
    B404 ~~~ B453 ~~~ B454 ~~~ B456 ~~~ B493 ~~~ B494 ~~~ B376
  end
  subgraph P4["Loïs"]
    direction LR
    B502["#502 Favorite locations in Preferences (for #498, part A) ✅"]:::frontend
    B381["#381 Session feedback repository 🚧"]:::backend
    B498["#498 Preferred study locations in event picker (part B, planned)"]:::frontend
    B408["#408 Offline profile picture behavior (planned) ⭐"]:::frontend
    B502 ~~~ B381 ~~~ B498 ~~~ B408
  end
  subgraph P5["Tudor"]
    direction LR
    B482["#482 Consolidate ring calculation (for #471) ✅"]:::quality
    B489["#489 Prompt to track unseen subjects (for #440) ✅"]:::frontend
    B497["#497 Cap event form tasks at 50 (for #486) ✅"]:::backend
    B483["#483 Fix ending an event under 1 min (for #481, <100 lines) ✅"]:::quality
    B485["#485 Fixed 45/15 schedule for COURSE (for #484, draft) 🚧"]:::backend
    B482 ~~~ B489 ~~~ B497 ~~~ B483 ~~~ B485
  end
  subgraph P6["Yuhan"]
    direction LR
    B289["#289 Review & improve AGENTS.md (for #173, <100 lines) 🚧"]:::team
    B392["#392 Session start, break & end notifications 🚧"]:::backend
    B128["#128 Show the profile error message (planned) ⭐"]:::frontend
    B289 ~~~ B392 ~~~ B128
  end
  subgraph P7["Not assigned yet"]
    direction LR
    B499["#499 Delete a user account (planned)"]:::backend
    B496["#496 Button to center the map on EPFL (planned)"]:::frontend
    B472["#472 Remove unused UserAccount.photoUrl field (planned)"]:::quality
    B475["#475 Update README.md for M3 submission (planned)"]:::team
    B499 ~~~ B496 ~~~ B472 ~~~ B475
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
  class B463,B439,B487,B380,B404,B493,B494,B376,B381,B408,B497,B483,B485,B289,B128,B472,B475,B496 small
  class B372,B488,B453,B454,B456,B482,B489,B392,B502,B498 medium
  class B499 large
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
