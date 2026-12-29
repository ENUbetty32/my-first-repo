# Lab 2: SDLC, UML and Tools

## SDLC phases
1. Planning: set goals and schedule
2. Requirements: list what the system must do
3. Design: draw diagrams
4. Implementation: write code
5. Testing: fix errors
6. Deployment: release to users
7. Maintenance: improve later

## Project: Library Management System
**Requirements:** search books, borrow books, return books, add books. Only authorized users can change records.

**Plan:** Week 1 requirements, Week 2 design, Weeks 3-4 coding, Week 5 testing, Week 6 deployment.

**Why UML:** it helps a team agree on the design before coding.

## Use case diagram
```mermaid
flowchart LR
  M[Actor: Member]
  L[Actor: Librarian]
  subgraph Library Management System
    U1([Search Catalog])
    U2([Borrow Book])
    U3([Return Book])
    U4([Add Book])
  end
  M --- U1
  M --- U2
  M --- U3
  L --- U2
  L --- U3
  L --- U4
```

## Class diagram
```mermaid
classDiagram
  class User {
    +id
    +name
    +email
    +addTask()
    +removeTask()
  }
  class Task {
    +id
    +description
    +isCompleted
    +markComplete()
  }
  User "1" o-- "0..*" Task
```

## Activity diagram
```mermaid
flowchart TD
  A((Start)) --> B[Enter credentials]
  B --> C[Validate credentials]
  C --> D{Valid?}
  D -->|Yes| E[Access dashboard]
  D -->|No| F[Show error]
  E --> G((End))
  F --> G
```

## Code editors and linters
