# Task graph: Sunday 1 Nov stand-up

Sprint 4 goal is still to be confirmed at this stand-up. [All versions and how to update](Task-Dependency-Graph)

**Boxes:** blue = in progress, green = ready to start, orange = blocked, grey = done.

**Arrows:** a solid arrow means the first task must finish first. A dashed arrow means the tasks should coordinate, but neither has to wait. A thick arrow (by-person graph only) is a suggested order for that person.

Assignees and roles are flexible and can change during the Sprint.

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

## By person

```mermaid
graph LR
  subgraph STEVEN["Steven: Scrum Master, shared validation, code hygiene"]
    I178["#178 Sprint 4 board cleanup"]:::active
    I179["#179 Dependency graph"]:::active
    I164["#164 Shared validation"]:::active
    I172["#172 Sonar and dead code"]:::ready
  end
  subgraph DANIEL["Daniel: Product Owner, group session UI"]
    I177["#177 Product Backlog"]:::active
    I167["#167 Back navigation bug"]:::active
    I139["#139 Add and edit form"]:::ready
  end
  subgraph MINNA["Minna: Calendar screen"]
    I80["#80 Calendar ViewModel and cards"]:::active
    I173["#173 AGENTS.md"]:::ready
  end
  subgraph TUDOR["Tudor: Add event and calendar wiring"]
    I30["#30 Add event pickers"]:::active
    I79["#79 Wire calendar and forms"]:::blocked
  end
  subgraph MARIA["Maria: Edit event and architecture"]
    I155["#155 Edit event screen"]:::active
    I171["#171 Architecture diagram"]:::ready
  end
  subgraph ROUBILO["Roubilo: Group session backend"]
    I175["#175 Firestore mapper and rules"]:::active
    I176["#176 Firestore repository"]:::blocked
    I165["#165 Host names and time"]:::ready
  end
  subgraph ARTHUR["Arthur: Tests, UI values, sensor discussion"]
    I174["#174 Repository injection"]:::active
    I168["#168 Firebase emulator test"]:::blocked
    I126["#126 Hard-coded UI values"]:::ready
    I169["#169 Choose sensor feature, Tuesday"]:::ready
  end
  subgraph OPEN["No owner yet"]
    I166["#166 Wire group sessions"]:::blocked
  end
  I178 ==> I172
  I164 ==> I172
  I167 ==> I139
  I80 ==> I173
  I155 ==> I171
  I176 ==> I165
  I174 ==> I126
  I30 --> I79
  I80 --> I79
  I155 --> I79
  I175 --> I176
  I174 --> I168
  I139 --> I166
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
