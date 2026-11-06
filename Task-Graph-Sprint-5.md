# Task graph: Sprint 5

Sprint 5: **Task graph** | [Review groups](Review-Groups-Sprint-5)

Sprint dates: Fri 6 Nov to Fri 13 Nov 2026, 9AM. [All Sprints and how to update](Task-Dependency-Graph)

This page changes as the Sprint moves. Its history shows earlier states.

Assignees are flexible and can change during the Sprint.

## By subject

```mermaid
graph LR
  subgraph LOC["Location, GPS and Maps"]
    I216["#216 Geodesic Calculator & Domain Models<br/>Tudor"]:::ready
    I217["#217 LocationProvider & Fused Implementation<br/>Arthur"]:::ready
    I219["#219 Campus Locations JSON & Repository<br/>Steven"]:::active
    I220["#220 ViewModel Proximity & Radius Pipeline<br/>Maria"]:::blocked
    I221["#221 GPS Permission & Filter Bar Controls<br/>Loïs"]:::blocked
    I222["#222 Distance Badge & Navigation Intent<br/>Daniel"]:::blocked
    I223["#223 In-App Campus Map Screen<br/>Yuhan"]:::ready
    I213["#213 Searchable Location Picker Dialog<br/>Yuhan"]:::ready
  end
  subgraph EVT["Event Details and Wiring"]
    I215["#215 Event details backend<br/>Tudor"]:::ready
    I214["#214 Event details frontend<br/>Maria"]:::blocked
    I211["#211 Wire Event cards to Details & Edit<br/>Steven"]:::blocked
    I212["#212 Fix time picker landscape UI<br/>Tudor"]:::ready
  end
  subgraph GRP["Group sessions"]
    I139["#139 Add and edit form<br/>Daniel"]:::ready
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
    I182["#182 Update Figma for M2<br/>Tudor"]:::ready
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


Boxes: orange = in progress, yellow = ready to start, red = blocked, green = done.

Arrows: a solid arrow means the first task must finish first. A dashed arrow means the tasks should coordinate, but neither has to wait.