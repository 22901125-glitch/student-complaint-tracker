# Test cases

Each test traces to a functional requirement (FR) in the report. Role tests use the Choose Role screen and the editor's *Preview app as*; bot tests use the bot's Run button.

| Test ID | Requirement | Function tested | Input | Expected result | Actual result | Status |
| --- | --- | --- | --- | --- | --- | --- |
| T01 | FR1 | Sign-in | Open the app link in a private window | Google sign-in shown before any data | | |
| T02 | FR2 | Role switching | Tap "I am Staff" on Choose Role | Role becomes Staff; Department Queue opens | | |
| T03 | FR3–FR6 | Submit and route | IT & E-learning complaint | Next reference number; Department = IT Services; Status = In Progress; Priority = Not set | | |
| T04 | FR7 | Set priority | Admin sets the priority to High | Priority = High; row shown in red | | |
| T05 | FR3 | Input validation | Title "Hi", 5-character description | Form refuses to save and shows error messages | | |
| T06 | FR8 | Department e-mail | New complaint from T03 | Department e-mail generated (delivered to the creator in prototype mode) | | |
| T07 | FR8, FR10 | Status workflow | Staff tap Mark Resolved, then Reopen | Buttons only in valid states; Resolved At set, then cleared; Updates row, e-mail and Notification Log row added | | |
| T08 | FR9 | Student restrictions | Use the app as student1 | Only own complaints; no Mark Resolved, Reopen or Delete | | |
| T09 | FR11 | Escalation | Run Bot 3 with a complaint In Progress for over 48 hours | Escalated = YES; Priority = High; admin e-mail sent | | |
| T10 | FR13 | Delete with history | Admin deletes a test complaint | Complaint, its Updates and Notification Log rows removed | Complaint and related rows removed | Pass |
| T11 | FR4 | Unique reference | Submit a complaint after deleting one | New reference is not a duplicate | | |
| T12 | FR12 | Dashboard | Open Dashboard as admin | Two charts with current counts | | |
