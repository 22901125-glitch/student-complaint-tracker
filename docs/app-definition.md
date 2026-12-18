# App definition

Everything below is configured in the AppSheet editor. No programming code is used; the logic is held in AppSheet expressions.

## Tables

| Table | Key | Purpose | Who may change it |
| --- | --- | --- | --- |
| Departments | Department ID | The five departments and their e-mail addresses | Admin |
| Categories | Category | Routing rule: each category points to one department | Admin |
| Users | Email | Every account, its role and department | Admin (and demo accounts, for role switching) |
| Complaints | Complaint ID (`UNIQUEID()`) | One row per complaint | Students add; staff and admins update; only admins delete |
| Updates | Update ID (`UNIQUEID()`) | Status history of each complaint | Added by the app; admins may delete |
| Notification Log | Log ID (`UNIQUEID()`) | Record of each status-change e-mail | Added by the app; admins may delete |

Updates and Notification Log refer to their complaint with **Is a part of = ON**, so deleting a complaint deletes its history too.

### Table permissions (Are updates allowed?)

```
Complaints:        IF(ANY(Current User[Role]) = "Admin", "ALL_CHANGES", "ADDS_AND_UPDATES")
Updates:           IF(ANY(Current User[Role]) = "Admin", "ADDS_AND_DELETES", "ADDS_ONLY")
Notification Log:  IF(ANY(Current User[Role]) = "Admin", "ADDS_AND_DELETES", "ADDS_ONLY")
Users:             IF(OR(ANY(Current User[Role]) = "Admin", ANY(Current User[Can Switch])), "ALL_CHANGES", "READ_ONLY")
```

## Complaints columns

| Column | Type | Rule |
| --- | --- | --- |
| Reference | Text | Initial value: next number after the highest reference (see below) |
| Student Email | Ref → Users | Initial value `USEREMAIL()` |
| Category | Ref → Categories | Dropdown on the form |
| Department ID | Ref → Departments | App formula `[Category].[Department ID]` (automatic routing) |
| Title | Text | Valid if `LEN([_THIS]) >= 5`; Editable if `AND(ANY(Current User[Role]) = "Student", [Status] = "In Progress")` |
| Description | LongText | Valid if `LEN([_THIS]) >= 20`; same Editable if as Title |
| Priority | Enum: High, Medium, Low, Not set | Initial value `"Not set"`; Editable if `ANY(Current User[Role]) <> "Student"` |
| Status | Enum: In Progress, Resolved | Initial value `"In Progress"`; hidden on the form |
| Escalated | Yes/No (shown as YES/NO) | Initial value FALSE; set by the escalation bot |
| Created At | DateTime | Initial value `NOW()` |
| Updated At | ChangeTimestamp | Updated automatically on every change |
| Resolved At | DateTime | Blank until Mark Resolved sets it; Reopen clears it |
| Submitted By (virtual) | Name | `[Student Email].[Full Name]` |
| Hours Open (virtual) | Text | `FLOOR(TOTALHOURS(IF(ISBLANK([Resolved At]), NOW(), [Resolved At]) - [Created At])) & " hours"` |
| Overdue (virtual) | Yes/No | `AND([Status] = "In Progress", TOTALHOURS(NOW() - [Created At]) > 48)` |

Reference number:

```
CONCATENATE("CMP-", YEAR(TODAY()), "-",
  RIGHT(CONCATENATE("0000",
    NUMBER(RIGHT(ANY(TOP(SORT(Complaints[Reference], TRUE), 1)), 4)) + 1), 4))
```

Users table virtual column **Can Switch** (accounts allowed to switch roles for the demo):

```
IN([Email], LIST("22901125@majancollege.edu.om", "22901154@majancollege.edu.om",
  "alyazin2017@gmail.com", "alrawahi.mazen@gmail.com",
  "ghalia.nassereddine@majancollege.edu.om"))
```

## Slices

| Slice | Table | Row filter |
| --- | --- | --- |
| Current User | Users | `[Email] = USEREMAIL()` |
| My Complaints | Complaints | `[Student Email] = USEREMAIL()` |
| Department Queue | Complaints | `AND([Department ID] = ANY(Current User[Department ID]), [Status] = "In Progress")` |

`ANY(Current User[Role])` is used everywhere the app depends on the user's role.

## Views

| View | Shown to | Type |
| --- | --- | --- |
| Choose Role | Everyone (start view) | Detail of Current User |
| My Complaints | Student | Deck |
| New Complaint | Student | Form (Category, Title, Description) |
| Department Queue | Staff | Table |
| All Complaints | Admin | Table |
| Dashboard | Admin | Dashboard: Complaints by Status, Complaints by Department |
| Manage Users | Admin | Table |
| Notification Log | Admin | Table |

Each view has a **Show if** condition such as `ANY(Current User[Role]) = "Admin"`.

## Actions

| Action | Table | Does | Shown when |
| --- | --- | --- | --- |
| Mark Resolved | Complaints | Status = "Resolved", Resolved At = `NOW()` | `AND(ANY(Current User[Role]) <> "Student", [Status] = "In Progress")` |
| Reopen | Complaints | Status = "In Progress", Resolved At = blank | `AND(ANY(Current User[Role]) <> "Student", [Status] = "Resolved")` |
| Delete (system) | Complaints | Deletes the complaint and its history | Admin only, through table permissions |
| Escalate | Complaints | Escalated = TRUE, Priority = "High" | Hidden; run by Bot 3 |
| Log Status Change | Complaints | Adds a row to Updates | Hidden; run by Bot 2 |
| Log Notification | Complaints | Adds a row to Notification Log (Subject `[Reference] & " is now " & [Status]`) | Hidden; run by Bot 2 |
| I am a Student / I am Staff / I am an Admin | Users | Sets Role, then opens that role's home view | Accounts in Can Switch |

## Automation bots

| Bot | Event | Process |
| --- | --- | --- |
| 1. New complaint | Complaints: row added | E-mail the department: "New complaint <<[Reference]>> (<<[Priority]>> priority)" |
| 2. Status changed | Complaints: row updated, condition `[_THISROW_BEFORE].[Status] <> [_THISROW_AFTER].[Status]` | E-mail the student "Complaint <<[Reference]>> is now <<[Status]>>"; run Log Status Change; run Log Notification |
| 3. Daily 48h escalation | Schedule: daily at 12:00, for each Complaints row where `AND([Status] = "In Progress", NOT([Escalated]), TOTALHOURS(NOW() - [Created At]) > 48)` | Run Escalate; e-mail the admins `SELECT(Users[Email], [Role] = "Admin")` |

On the free prototype plan every automation e-mail is delivered to the app creator, and scheduled bots run only after deployment; Bot 3 is tested with the editor's Run button.

## Format rules

| Rule | Condition | Effect |
| --- | --- | --- |
| High priority | `[Priority] = "High"` | Red |
| Medium priority | `[Priority] = "Medium"` | Orange |
| Escalated | `[Escalated] = TRUE` | Red |
| Overdue | `[Overdue] = TRUE` | Red |
| Resolved | `[Status] = "Resolved"` | Green |
