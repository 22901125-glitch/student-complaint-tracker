# Diagrams

## Architecture

```mermaid
flowchart LR
  subgraph Users["Users (Google sign-in)"]
    S[Student]
    T[Department staff]
    A[Administrator]
  end
  subgraph App["AppSheet app (no-code)"]
    SEC[Access control<br/>Google sign-in, Users table roles,<br/>Show if / Valid if / Editable if]
    V[Views<br/>Choose Role, My Complaints, New Complaint,<br/>Department Queue, All Complaints, Dashboard]
    AC[Actions<br/>Mark Resolved, Reopen,<br/>Delete - admin only]
    F[Formulas<br/>routing, reference, Overdue,<br/>Hours Open, Submitted By]
  end
  subgraph Auto["AppSheet Automation"]
    B1[New complaint bot<br/>row added]
    B2[Status changed bot<br/>row updated]
    B3[48h escalation bot<br/>scheduled daily]
  end
  GS[(Google Sheets<br/>6 tables)]
  MAIL[[E-mail]]
  S & T & A --> SEC --> V --> AC
  V & AC --> F
  F --> GS
  AC --> GS
  GS --> B1 & B2 & B3
  B1 & B2 & B3 --> MAIL
  B2 & B3 --> GS
```

## Data model

```mermaid
erDiagram
  DEPARTMENTS ||--o{ CATEGORIES : "handles (routing rule)"
  DEPARTMENTS ||--o{ USERS : "employs (staff)"
  DEPARTMENTS ||--o{ COMPLAINTS : "is assigned"
  CATEGORIES ||--o{ COMPLAINTS : classifies
  USERS ||--o{ COMPLAINTS : submits
  COMPLAINTS ||--o{ UPDATES : "status history"
  COMPLAINTS ||--o{ NOTIFICATION_LOG : "logged e-mails"
  DEPARTMENTS {
    text Department_ID PK
    text Department_Name
    email Department_Email
  }
  CATEGORIES {
    text Category PK
    ref Department_ID FK
  }
  USERS {
    email Email PK
    name Full_Name
    enum Role
    ref Department_ID FK
  }
  COMPLAINTS {
    text Complaint_ID PK
    text Reference
    ref Student_Email FK
    ref Category FK
    ref Department_ID "app formula"
    text Title
    longtext Description
    enum Priority "set by staff"
    enum Status
    yesno Escalated
    datetime Created_At
    changetimestamp Updated_At
    datetime Resolved_At
  }
  UPDATES {
    text Update_ID PK
    ref Complaint_ID FK
    longtext Message
    enum New_Status
    ref Author_Email FK
    datetime Created_At
  }
  NOTIFICATION_LOG {
    text Log_ID PK
    ref Complaint_ID FK
    email Recipient
    text Subject
    text Bot
    datetime Sent_At
  }
```

## Complaint status lifecycle

```mermaid
stateDiagram-v2
  direction LR
  state "In Progress" as InProgress
  [*] --> InProgress : student submits
  InProgress --> InProgress : 48 h without resolution - escalated to High
  InProgress --> Resolved : Mark Resolved
  Resolved --> InProgress : Reopen
  Resolved --> [*]
```
