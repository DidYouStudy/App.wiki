# Task graph: Sprint 8

Sprint 8: **Task graph** | [Review groups](Review-Groups-Sprint-8)

Sprint dates: Fri 27 Nov to Fri 4 Dec 2026, 9AM. [All Sprints and how to update](Task-Dependency-Graph)

## By subject
```mermaid
graph LR
  subgraph OFF["Offline"]
    I391["#391 Offline banner wiring<br/>Arthur"]:::active
  end
  subgraph MAP["Map"]
    I377["#377 Filter radius on the map<br/>Daniel"]:::active
  end
  subgraph STA["Statistics"]
    I369["#369 Organize ideas on the statistics<br/>Loïs"]:::active
    I378["#378 Choose subjects to track on Preferences screen<br/>Arthur"]:::ready
    I380["#380 Rate tracked subjects<br/>Maria"]:::blocked
    I372["#372 Statistics screen<br/>Arthur"]:::blocked
    I76["#76 User statistics backend<br/>Steven"]:::blocked
    I430["#430 Choose event types to track in Preferences<br/>Daniel"]:::ready
    I401["#401 Allow text feedback on past sessions from Event Details<br/>Steven"]:::ready
    I429["#429 Add mockups of new features to Figma<br/>Tudor"]:::active
    I435["#435 Close remaining undecided statistics decisions<br/>Loïs, Yuhan, Daniel, Steven, Maria"]:::done
    I432["#432 Update documentation for the statistics<br/>Maria"]:::active
    I438["#438 SM aggregate feature & statistic decisions<br/>Daniel"]:::active
    I440["#440 Prompt to track unseen subjects and cap event tasks at 50<br/>Tudor"]:::ready
  end
  subgraph DSH["Dashboard"]
    I381["#381 Add the session feedback repository<br/>Loïs"]:::active
    I77["#77 Show the current sessions card with a progress ring and a Start/Stop toggle<br/>Tudor"]:::blocked
    I75["#75 Weekly stats visualisation on Dashboard<br/>Loïs"]:::blocked
    I439["#439 Add Start now button and warning dialog to Your Day card<br/>Loïs"]:::ready
    I392["#392 Notify user for session starts, breaks, and planned ends<br/>Daniel"]:::ready
  end
  subgraph PRF["Profile & Settings"]
    I434["#434 Show profile picture in topBars and Event Details<br/>Yuhan"]:::ready
    I436["#436 Delete a profile picture<br/>Yuhan"]:::ready
    I98["#98 App Settings screen with theme and device preferences<br/>Maria"]:::ready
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
  classDef active fill:#ffd9b0,stroke:#d9742b,color:#4a2406
  classDef ready fill:#fff1b8,stroke:#b88a00,color:#3d2e00
  classDef blocked fill:#ffd0d0,stroke:#cf2c2c,color:#5a1010
  classDef done fill:#d0f0d6,stroke:#2da44e,color:#0f3d1e
```

**Boxes:** orange = in progress, yellow = ready to start, red = blocked, green = done.

**Arrows:** a solid arrow means the first task must finish first. A dashed arrow means the tasks should coordinate, but neither has to wait.
