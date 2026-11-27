# Task graph: Sprint 7

Sprint 7: **Task graph**

Sprint dates: Fri 20 Nov to Fri 27 Nov 2026, 9AM. [All Sprints and how to update](Task-Dependency-Graph)


## Pending decisions (high priority)


| # | Decision | Needed by | Depends on | Current Idea | Round |
|---|---|---|---|---|---|
| D1 | Which event types can be recorded, and which show a card | #382, #77, #76 | none | Let the user set themselves. Make it editable in the preferences. | 1 |
| D2 | How study time is entered (toggle, stepper, confirm at end) | #381, #77 | none | Start/Stop toggle. | 1 |
| D3 | Record shape for actual studying time: once, so two timestamps for start and finish, or allow intervals in the middle, and whether a started session survives an app close | #381, #77 | D2 (hard) | One session, whole seconds, with a stored start | 1 |
| D4 | Ring: one that switches mode, or two | #382, #77 | none | One ring (As already drafted on Figma on Figma) | 2 |
| D5 | Overlapping events: expose all, one card each, record separately | #382, #77, #76 | D1 (hard), D3 (hard, recording part only) | Expose all, one card each, merge in statistics | 2 |
| D6 | Which scores on subjects to collect | #379, #380, shape of the #371 record | none | Priority to be set by user. (?) | 2 |

```mermaid
graph LR
  subgraph R1["Round 1"]
    D1{{"D1 Which event types are recorded, which show a card"}}:::done
    D2{{"D2 How study time is entered"}}:::done
    D3{{"D3 Record shape: start and finish, or intervals, survives app close"}}:::done
  end
  subgraph R2["Round 2"]
    D4{{"D4 One ring or two"}}:::done
    D5{{"D5 Overlapping events"}}:::done
    D6{{"D6 Which scores on subjects"}}:::done
  end
  D2 --> D3
  D1 --> D5
  D3 --> D5
  classDef ready fill:#fff1b8,stroke:#b88a00,color:#3d2e00
  classDef blocked fill:#ffd0d0,stroke:#cf2c2c,color:#5a1010
```

## By subject
```mermaid
graph LR
  subgraph FIX["Calendar Screen"]
    I326["#326 Open group sessions from the Calendar<br/>Steven"]:::done
    I327["#327 Calendar loading indicator<br/>Steven"]:::done
  end
  subgraph OFF["Offline"]
    I306["#306 Block group session actions offline<br/>Maria"]:::done
  end
  subgraph PRF["Profile"]
    I365["#365 Allow updating of the profile picture from Settings<br/>Yuhan"]:::done
    I365["#405 Show profile picture for the group sessions<br/>Yuhan"]:::done
    I366["#366 Implement offline behavior for the profile<br/>Arthur"]:::done
  end
  subgraph MAP["Map"]
    I374["#374 Fix map view and mapCenter<br/>Daniel"]:::done
    I377["#377 Filter radius on the map<br/>Daniel"]:::ready
    I421["#421 Precise location state machine and fine-only provider<br/>Daniel"]:::done
    I394["#394 Share the filter switch row<br/>Steven"]:::done
  end
  subgraph STA["Statistics"]
    I369["#369 Organize ideas on the statistics<br/>Loïs"]:::ready
    I371["#371 Implement the repository for subjects tracked<br/>Tudor"]:::done
    I378["#378 Subject confirmation dialog<br/>Unassigned"]:::blocked
    I379["#379 Priority level per subject<br/>Maria"]:::done
    I380["#380 Rate tracked subjects<br/>Unassigned"]:::blocked
    I372["#372 Statistics screen<br/>Unassigned"]:::blocked
    I76["#76 User statistics backend<br/>Unassigned"]:::blocked
    I402["#402 Refactor the subject picker<br/>Tudor"]:::done
  end
  subgraph DSH["Dashboard"]
    I381["#381 Add the session feedback repository<br/>Unassigned"]:::ready
    I382["#382 Compute and expose current sessions<br/>Roubilo"]:::done
    I77["#77 Show the current sessions card with a progress ring and a Start/Stop toggle<br/>Unassigned"]:::blocked
  end
  subgraph CIQ["CI & Quality"]
    I412["#412 Improve CI speed and reliability<br/>Arthur"]:::done
    P358["PR #358 Manual Firebase rules deploy workflow<br/>Arthur (no issue)"]:::done
    I426["#426 Test coverage of EventPlanningViewModel >= 95%<br/>Tudor"]:::done
  end
  I369 --> I371
  I369 --> I76
  I371 --> I378
  I371 --> I379
  I371 --> I77
  I378 --> I380
  I379 --> I380
  I378 --> I372
  I378 --> I76
  I381 --> I76
  I381 --> I77
  I382 --> I77
  I374 -.-> I377
  I365 -.-> I371
  I379 -.-> I381
  classDef active fill:#ffd9b0,stroke:#d9742b,color:#4a2406
  classDef ready fill:#fff1b8,stroke:#b88a00,color:#3d2e00
  classDef blocked fill:#ffd0d0,stroke:#cf2c2c,color:#5a1010
  classDef done fill:#d0f0d6,stroke:#2da44e,color:#0f3d1e
```

**Boxes:** orange = in progress, yellow = ready to start, red = blocked, green = done.

**Arrows:** a solid arrow means the first task must finish first. A dashed arrow means the tasks should coordinate, but neither has to wait.

## Graph combining the decisions and tasks, to show dependencies

```mermaid
graph LR
  subgraph STA["Statistics"]
    I369["#369 Organize ideas on the statistics<br/>Loïs"]:::ready
    I371["#371 Repository for tracked subjects<br/>Tudor"]:::done
    I378["#378 Subject confirmation dialog<br/>Unassigned"]:::ready
    I379["#379 Priority and confidence per subject<br/>Maria"]:::done
    I380["#380 Rate tracked subjects<br/>Unassigned"]:::blocked
    I372["#372 Statistics screen<br/>Unassigned"]:::blocked
    I76["#76 User statistics backend<br/>Unassigned"]:::blocked
  end
  subgraph DSH["Dashboard"]
    I381["#381 Session feedback repository<br/>Loïs"]:::ready
    I382["#382 Compute and expose current sessions<br/>Loïs"]:::done
    I77["#77 Current session card on the dashboard<br/>Unassigned"]:::blocked
  end
  D1{{"D1 Which event types are recorded, which show a card"}}:::done
  D2{{"D2 How study time is entered"}}:::done
  D3{{"D3 Record shape: start and finish, or intervals, survives app close"}}:::done
  D4{{"D4 One ring or two"}}:::done
  D5{{"D5 Overlapping events"}}:::done
  D6{{"D6 Which scores on subjects"}}:::done
  I369 --> I371
  I369 --> I76
  I371 --> I378
  I371 --> I379
  I371 --> I77
  I378 --> I380
  I379 --> I380
  I378 --> I372
  I378 --> I76
  I381 --> I76
  I381 --> I77
  I382 --> I77
  D2 --> D3
  D1 --> D5
  D3 --> D5
  D1 --> I382
  D1 --> I77
  D1 --> I76
  D2 --> I381
  D2 --> I77
  D3 --> I381
  D3 --> I77
  D4 --> I382
  D4 --> I77
  D5 --> I382
  D5 --> I77
  D5 --> I76
  D6 --> I379
  D6 --> I380
  D6 --> I371
  classDef ready fill:#fff1b8,stroke:#b88a00,color:#3d2e00
  classDef blocked fill:#ffd0d0,stroke:#cf2c2c,color:#5a1010
  classDef done fill:#d0f0d6,stroke:#2da44e,color:#0f3d1e
```