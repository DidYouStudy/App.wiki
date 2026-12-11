# Task graph: Sprint 9

Sprint 9: **Task graph** | [Review groups](Review-Groups-Sprint-9)

Sprint dates: Fri 4 Dec to Fri 11 Dec 2026, 9AM. [All Sprints and how to update](Task-Dependency-Graph)

## By subject
```mermaid
graph LR
  subgraph OFF["Offline"]
    I408["#408 Improve offline profile picture behavior<br/>Loïs"]:::done
  end
  subgraph MAP["Map"]
    I496["#496 Button to center the map on EPFL<br/>Not assigned"]:::ready
    I498["#498 Allow adding preferred study locations<br/>Loïs"]:::done
    I433["#433 Fix the group sessions filter bounce<br/>Tudor"]:::done
    I491["#491 Move host profile picture to the leading avatar slot<br/>Daniel"]:::active
  end
  subgraph STA["Statistics"]
    I380["#380 Rate tracked subjects<br/>Maria"]:::done
    I372["#372 Statistics screen<br/>Arthur"]:::done
    I401["#401 Allow text feedback on past sessions from Event Details<br/>Steven"]:::done
    I539["#539 Wire session text feedback on the Subject Detail screen<br/>Arthur"]:::done
    I440["#440 Prompt to track unseen subjects<br/>Tudor"]:::done
    I486["#486 Cap event form tasks at 50<br/>Tudor"]:::done
  end
  subgraph DSH["Dashboard"]
    I381["#381 Add the session feedback repository<br/>Loïs"]:::done
    I75["#75 Weekly stats visualisation on Dashboard<br/>Maria"]:::done
    I439["#439 Add Start now button and warning dialog to Your Day card<br/>Daniel"]:::active
    I392["#392 Notify user for session starts, breaks, and planned ends<br/>Yuhan"]:::done
    I463["#463 Redesign Dashboard Your Day card<br/>Daniel"]:::active
    I471["#471 Refactor the StudyRingCalculator logic<br/>Tudor"]:::done
    I481["#481 Fix error when ending an active session after under 1 min<br/>Tudor"]:::done
    I484["#484 Enforce 45/15 focus and break periods for COURSE events<br/>Tudor"]:::done
    I519["#519 Make the + button in the task pill clickable<br/>Maria"]:::done
    I522["#522 Allow creating events starting at the current time<br/>Tudor"]:::done
    I537["#537 Enforce tracked event types filter on the dashboard<br/>Tudor"]:::done
    I359["#359 Confirm before deleting an event<br/>Maria"]:::active
    I492["#492 Rename event type labels to Study Session and Lecture<br/>Daniel"]:::active
  end
  subgraph PRF["Profile & Settings"]
    I499["#499 Delete a user account<br/>Not assigned"]:::ready
    I472["#472 Remove unused UserAccount.photoUrl field<br/>Yuhan"]:::active
    I128["#128 Show the profile error message<br/>Yuhan"]:::ready
    I390["#390 Add explanations for the calendar import<br/>Loïs"]:::active
    I490["#490 Keep the disabled Save button opaque on Preferences<br/>Maria"]:::done
  end
  subgraph CIQ["CI & Quality"]
    I403["#403 Add a CI check for PR milestone and label<br/>Steven"]:::done
    I173["#173 Review and improve AGENTS.md<br/>Yuhan"]:::done
    I110["#110 Change applicationId and Firebase app<br/>Arthur"]:::done
    I495["#495 Share Firestore event date fields<br/>Steven"]:::done
    I451["#451 Move the subject key out of the Firestore mapper<br/>Steven"]:::done
    I376["#376 Replace inline keys with constants<br/>Steven"]:::done
    I475["#475 Update README.md for M3 submission<br/>Arthur"]:::active
    I501["#501 Update the architecture diagram<br/>Maria"]:::active
    I520["#520 Add E2E tests for the new flows<br/>Arthur"]:::active
    I544["#544 Add extra contribution acknowledgements<br/>Maria"]:::done
    I521["#521 Improve the readme<br/>Arthur"]:::active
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
    B504["#504 Share participants pill and controller (refactor) ✅"]:::quality
    B505["#505 Redesign Your Day card (for #463) 🚧"]:::frontend
    B529["#529 Start now button on Your Day card (for #439) 🚧"]:::frontend
    B538["#538 Host avatar in leading slot (for #491) 🚧"]:::quality
    B504 ~~~ B505 ~~~ B529 ~~~ B538
  end
  subgraph P1["Arthur, PO"]
    direction LR
    B487["#487 Change applicationId (for #110, <100 lines) ✅"]:::quality
    B503["#503 Subject stats detail ViewModel (for #372) ✅"]:::backend
    B515["#515 Subject stats detail screen (for #372) ✅"]:::frontend
    B543["#543 Dashboard E2E tests (for #520) 🚧"]:::quality
    B551["#551 README badges and contributing guide (for #521) 🚧"]:::team
    B475["#475 Update README.md for M3 submission (planned) 🚧"]:::team
    B487 ~~~ B503 ~~~ B515 ~~~ B543 ~~~ B551 ~~~ B475
  end
  subgraph P2["Maria"]
    direction LR
    B488["#488 Weekly stats on Dashboard (for #75) ✅"]:::wiring
    B511["#511 Priority selection for tracked subjects (for #380) ✅"]:::frontend
    B536["#536 Make the + button in the task pill clickable (for #519) ✅"]:::frontend
    B546["#546 Opaque disabled Save button (for #490) ✅"]:::quality
    B549["#549 Delete event confirmation dialog (for #359) 🚧"]:::frontend
    B501["#501 Update the architecture diagram (planned) 🚧"]:::design
    B488 ~~~ B511 ~~~ B536 ~~~ B546 ~~~ B549 ~~~ B501
  end
  subgraph P3["Steven"]
    direction LR
    B404["#404 CI PR milestone & label check (for #403, <100 lines) ✅"]:::quality
    B494["#494 Extract subject key normalization (for #451) ✅"]:::quality
    B453["#453 Session comment screen (for #401, 2/4) ✅"]:::frontend
    B454["#454 Session comment dictation (for #401, 3/4) ✅"]:::frontend
    B456["#456 Event Details comment (for #401, 4/4) ✅"]:::frontend
    B493["#493 Share Firestore event date fields (for #495, <100 lines) ✅"]:::quality
    B508["#508 Name Firestore keys as constants (for #376) ✅"]:::quality
    B404 ~~~ B494 ~~~ B453 ~~~ B454 ~~~ B456 ~~~ B493 ~~~ B508
  end
  subgraph P4["Loïs"]
    direction LR
    B502["#502 Favorite locations in Preferences (for #498, part A) ✅"]:::frontend
    B509["#509 Show favorite locations (for #498, part B) ✅"]:::frontend
    B528["#528 Schedule import help in Preferences (for #390) ✅"]:::frontend
    B381["#381 Session feedback repository ✅"]:::backend
    B408["#408 Offline profile picture behavior ✅"]:::frontend
    B502 ~~~ B509 ~~~ B528 ~~~ B381 ~~~ B408
  end
  subgraph P5["Tudor"]
    direction LR
    B482["#482 Consolidate ring calculation (for #471) ✅"]:::quality
    B489["#489 Prompt to track unseen subjects (for #440) ✅"]:::frontend
    B497["#497 Cap event form tasks at 50 (for #486) ✅"]:::backend
    B483["#483 Fix ending an event under 1 min (for #481, <100 lines) ✅"]:::quality
    B485["#485 Fixed 45/15 schedule for COURSE (for #484) ✅"]:::backend
    B523["#523 Fix group sessions filter bounce (for #433) ✅"]:::quality
    B540["#540 Event type tracking filter on the dashboard (for #537) ✅"]:::quality
    B541["#541 Allow creating events from the current time (for #522) ✅"]:::quality
    B482 ~~~ B489 ~~~ B497 ~~~ B483 ~~~ B485 ~~~ B523 ~~~ B540 ~~~ B541
  end
  subgraph P6["Yuhan"]
    direction LR
    B513["#513 Notification logic and hook (for #392) ✅"]:::backend
    B524["#524 Notification payload and content (for #392) ✅"]:::backend
    B289["#289 Review & improve AGENTS.md (for #173, <100 lines) ✅"]:::team
    B525["#525 Session notifications with alarms (for #392) ✅"]:::backend
    B530["#530 Refactor notification settings switches (for #392) ✅"]:::backend
    B532["#532 Notification permission dialog (for #392) ✅"]:::backend
    B548["#548 Re-sync notification alarms (for #392) 🚧"]:::backend
    B550["#550 Remove unused UserAccount.photoUrl (for #472) 🚧"]:::quality
    B128["#128 Show the profile error message (planned) ⭐"]:::frontend
    B513 ~~~ B524 ~~~ B289 ~~~ B525 ~~~ B530 ~~~ B532 ~~~ B548 ~~~ B550 ~~~ B128
  end
  subgraph P7["Not assigned yet"]
    direction LR
    B499["#499 Delete a user account (planned)"]:::backend
    B496["#496 Button to center the map on EPFL (planned)"]:::frontend
    B499 ~~~ B496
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
  class B487,B501,B404,B494,B493,B508,B381,B408,B497,B483,B485,B523,B289,B128,B496,B538,B541,B546,B550 small
  class B504,B505,B529,B503,B515,B543,B551,B488,B511,B536,B549,B453,B454,B456,B502,B509,B528,B482,B489,B540,B513,B524,B525,B530,B548 medium
  class B499,B532 large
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
