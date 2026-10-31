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
  subgraph P0["Steven: Scrum Master"]
    direction LR
    I178["#178 Sprint 4 board cleanup"]:::sm
    I179["#179 Dependency graph"]:::sm
    I164["#164 Shared validation"]:::backend
    I172["#172 Sonar and dead code"]:::cleanup
    I178 ~~~ I179 ~~~ I164 ~~~ I172
  end
  subgraph P1["Daniel: Product Owner"]
    direction LR
    I177["#177 Product Backlog"]:::po
    I167["#167 Back navigation bug"]:::bugfix
    I139["#139 Group session form"]:::frontend
    I177 ~~~ I167 ~~~ I139
  end
  subgraph P2["Minna"]
    direction LR
    I80["#80 Calendar ViewModel and cards"]:::frontend
    I173["#173 AGENTS.md"]:::docs
    I80 ~~~ I173
  end
  subgraph P3["Tudor"]
    direction LR
    I30["#30 Add event pickers"]:::frontend
    I79["#79 Wire calendar and forms"]:::wiring
    I30 ~~~ I79
  end
  subgraph P4["Maria"]
    direction LR
    I155["#155 Edit event screen"]:::frontend
    I171["#171 Architecture diagram"]:::design
    I155 ~~~ I171
  end
  subgraph P5["Roubilo"]
    direction LR
    I175["#175 Firestore mapper and rules"]:::backend
    I176["#176 Firestore repository"]:::backend
    I165["#165 Host names and time"]:::backend
    I175 ~~~ I176 ~~~ I165
  end
  subgraph P6["Arthur"]
    direction LR
    I174["#174 Repository injection"]:::refactor
    I168["#168 Firebase emulator test"]:::testing
    I126["#126 Hard-coded UI values"]:::cleanup
    I169["#169 Choose sensor feature"]:::design
    I174 ~~~ I168 ~~~ I126 ~~~ I169
  end
  subgraph P7["No owner yet"]
    direction LR
    I166["#166 Wire group sessions"]:::wiring
  end
  P0 ~~~ P1 ~~~ P2 ~~~ P3 ~~~ P4 ~~~ P5 ~~~ P6 ~~~ P7
  classDef frontend fill:#cfe2ff,stroke:#1f6feb,color:#1f2328
  classDef backend fill:#e4d7ff,stroke:#7a42d6,color:#1f2328
  classDef wiring fill:#c9f0ec,stroke:#159a8c,color:#1f2328
  classDef testing fill:#fff1b8,stroke:#b88a00,color:#1f2328
  classDef refactor fill:#ffdcb8,stroke:#d9742b,color:#1f2328
  classDef cleanup fill:#e8ddcf,stroke:#8a6d4b,color:#1f2328
  classDef bugfix fill:#ffd0d0,stroke:#cf2c2c,color:#1f2328
  classDef design fill:#ffd6ec,stroke:#c93a8c,color:#1f2328
  classDef docs fill:#e6e6e6,stroke:#6e7781,color:#1f2328
  classDef sm fill:#b7ebc0,stroke:#1f8a3b,color:#1f2328
  classDef po fill:#e2f5a8,stroke:#7f9a12,color:#1f2328
```

**Colours show the type of task:**

```mermaid
graph LR
  K0["Frontend"]:::frontend
  K1["Backend"]:::backend
  K2["Wiring"]:::wiring
  K3["Testing"]:::testing
  K4["Refactor"]:::refactor
  K5["Cleanup"]:::cleanup
  K6["Bug fix"]:::bugfix
  K7["Design"]:::design
  K8["Documentation"]:::docs
  K9["Scrum Master"]:::sm
  K10["Product Owner"]:::po
  K0 ~~~ K1 ~~~ K2 ~~~ K3 ~~~ K4 ~~~ K5 ~~~ K6 ~~~ K7 ~~~ K8 ~~~ K9 ~~~ K10
  classDef frontend fill:#cfe2ff,stroke:#1f6feb,color:#1f2328
  classDef backend fill:#e4d7ff,stroke:#7a42d6,color:#1f2328
  classDef wiring fill:#c9f0ec,stroke:#159a8c,color:#1f2328
  classDef testing fill:#fff1b8,stroke:#b88a00,color:#1f2328
  classDef refactor fill:#ffdcb8,stroke:#d9742b,color:#1f2328
  classDef cleanup fill:#e8ddcf,stroke:#8a6d4b,color:#1f2328
  classDef bugfix fill:#ffd0d0,stroke:#cf2c2c,color:#1f2328
  classDef design fill:#ffd6ec,stroke:#c93a8c,color:#1f2328
  classDef docs fill:#e6e6e6,stroke:#6e7781,color:#1f2328
  classDef sm fill:#b7ebc0,stroke:#1f8a3b,color:#1f2328
  classDef po fill:#e2f5a8,stroke:#7f9a12,color:#1f2328
```
