# Task graph: Sunday 1 Nov stand-up

Sprint 4 goal is still to be confirmed at this stand-up. [All versions and how to update](Task-Dependency-Graph)

Assignees are flexible and can change during the Sprint.

## By task

```mermaid
graph LR
  subgraph CAL["Calendar: create and view events"]
    I80["#80 Calendar ViewModel and cards<br/>Minna"]:::active
    I30["#30 Add event pickers<br/>Tudor"]:::active
    I155["#155 Edit event screen<br/>Maria"]:::active
    I79["#79 Wire calendar and forms<br/>Tudor"]:::blocked
  end
  subgraph GRP["Group sessions"]
    I175["#175 Firestore mapper and rules<br/>Roubilo"]:::active
    I176["#176 Firestore repository<br/>Roubilo"]:::blocked
    I139["#139 Add and edit form<br/>Daniel"]:::ready
    I166["#166 Wire group sessions<br/>Unassigned"]:::blocked
    I165["#165 Host names and time<br/>Roubilo"]:::ready
    I169["#169 Choose sensor feature<br/>Arthur, Tuesday stand-up"]:::ready
  end
  subgraph TST["Tests"]
    I174["#174 Repository injection<br/>Arthur"]:::active
    I168["#168 Firebase emulator test<br/>Arthur"]:::blocked
  end
  subgraph LEG["Legacy cleanup"]
    I167["#167 Back navigation bug<br/>Daniel"]:::active
    I126["#126 Hard-coded UI values<br/>Arthur"]:::ready
    I172["#172 Sonar and dead code<br/>Steven"]:::ready
    I164["#164 Shared validation<br/>Steven"]:::active
    I173["#173 AGENTS.md<br/>Minna"]:::ready
  end
  subgraph ORG["Non-code"]
    I177["#177 Product Backlog<br/>Daniel"]:::active
    I178["#178 Sprint 4 board cleanup<br/>Steven"]:::active
    I179["#179 Dependency graph<br/>Steven"]:::active
    I171["#171 Architecture diagram<br/>Maria"]:::ready
  end
  I80 --> I79
  I30 --> I79
  I155 --> I79
  I175 --> I176
  I139 --> I166
  I174 --> I168
  I30 -.-> I139
  I167 -.-> I79
  I174 -.-> I176
  I176 -.-> I169
  I177 -.-> I169
  classDef active fill:#cfe8ff,stroke:#1f6feb,color:#0b2545
  classDef ready fill:#d8f5dc,stroke:#2da44e,color:#0f3d1e
  classDef blocked fill:#ffe1cc,stroke:#d9742b,color:#4a2406
  classDef done fill:#e6e6e6,stroke:#6e7781,color:#333333
```

**Boxes:** blue = in progress, green = ready to start, orange = blocked, grey = done.

**Arrows:** a solid arrow means the first task must finish first. A dashed arrow means the tasks should coordinate, but neither has to wait.

## By person

```mermaid
graph TB
  subgraph P0["Steven, SM — 6h"]
    direction LR
    I178["#178 Sprint 4 board cleanup<br/>1h"]:::team
    I179["#179 Dependency graph<br/>1h"]:::team
    I164["#164 Shared validation<br/>2h"]:::backend
    I172["#172 Sonar and dead code<br/>2h"]:::quality
    I178 ~~~ I179 ~~~ I164 ~~~ I172
  end
  subgraph P1["Daniel, PO — 7.5h"]
    direction LR
    I177["#177 Product Backlog<br/>1.5h"]:::team
    I167["#167 Back navigation bug<br/>2h"]:::quality
    I139["#139 Group session form<br/>4h"]:::frontend
    I167 ~~~ I177 ~~~ I139
  end
  subgraph P2["Minna — 4h"]
    direction LR
    I80["#80 Calendar ViewModel and cards<br/>3h"]:::frontend
    I173["#173 AGENTS.md<br/>1h"]:::team
    I80 ~~~ I173
  end
  subgraph P3["Tudor — 6h"]
    direction LR
    I30["#30 Add event pickers<br/>3h"]:::frontend
    I79["#79 Wire calendar and forms<br/>3h"]:::wiring
    I30 ~~~ I79
  end
  subgraph P4["Maria — 4h"]
    direction LR
    I155["#155 Edit event screen<br/>3h"]:::frontend
    I171["#171 Architecture diagram<br/>1h"]:::design
    I155 ~~~ I171
  end
  subgraph P5["Roubilo — 9h"]
    direction LR
    I175["#175 Firestore mapper and rules<br/>3h"]:::backend
    I176["#176 Firestore repository<br/>4h"]:::backend
    I165["#165 Host names and time<br/>2h"]:::backend
    I175 ~~~ I176 ~~~ I165
  end
  subgraph P6["Arthur — 12h"]
    direction LR
    I174["#174 Repository injection<br/>3h"]:::quality
    I168["#168 Firebase emulator test<br/>5h"]:::quality
    I126["#126 Hard-coded UI values<br/>3h"]:::quality
    I169["#169 Choose sensor feature<br/>1h"]:::design
    I174 ~~~ I169 ~~~ I168 ~~~ I126
  end
  subgraph P7["No owner yet — 3h"]
    direction LR
    I166["#166 Wire group sessions<br/>3h"]:::wiring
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
  class I178,I179,I173,I171,I169 small
  class I164,I172,I177,I167,I165 medium
  class I139,I80,I30,I79,I155,I175,I176,I174,I168,I126,I166 large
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

**Outline shows the effort:** thin = 1h or less, medium = up to 2h, thick = 3h or more. Each row's title shows that person's total. Hours are the estimates on the Scrum Board.

```mermaid
graph LR
  Z0["Small: up to 1h"]:::small
  Z1["Medium: up to 2h"]:::medium
  Z2["Large: 3h or more"]:::large
  Z0 ~~~ Z1 ~~~ Z2
  classDef small fill:#ffffff,stroke:#57606a,stroke-width:1px,color:#1f2328
  classDef medium fill:#ffffff,stroke:#57606a,stroke-width:3px,color:#1f2328
  classDef large fill:#ffffff,stroke:#57606a,stroke-width:6px,color:#1f2328
```
