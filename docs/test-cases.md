# Test cases

Each test traces to a functional requirement (FR) in the report. Role tests use the Choose Role screen and the editor's *Preview app as*; bot tests use the bot's Run button. Tests were run in the live app on 20 December 2026. All 12 tests pass; T07 failed first and passed after the fix.

| Test ID | Requirement | Function tested | Input | Expected result | Actual result | Status |
| --- | --- | --- | --- | --- | --- | --- |
| T01 | FR1 | Sign-in | Open the app link in a private window | Google sign-in shown before any data | Google sign-in page shown | Pass |
| T02 | FR2 | Role switching | Tap "I am a Student" on Choose Role | Role becomes Student; My Complaints opens | Role changed; My Complaints opened | Pass |
| T03 | FR3–FR6 | Submit and route | Academic complaint "Exam timetable clash" | Next reference number; Department = Academic Affairs; Status = In Progress; Priority = Not set | CMP-2026-0007; Academic Affairs; In Progress; Not set | Pass |
| T04 | FR7 | Set priority | Staff set the priority to High | Priority = High; shown in red | Priority High, red | Pass |
| T05 | FR3 | Input validation | Title "Hi", description "short" | Form refuses to save and shows error messages | Both messages shown; not saved | Pass |
| T06 | FR8 | Department e-mail | New complaint from T03 | Department e-mail generated (delivered to the creator in prototype mode) | E-mail "New complaint CMP-2026-0007" received at 04:14, addressed to academic@ | Pass |
| T07 | FR8, FR10 | Status workflow | Staff tap Mark Resolved, then Reopen | Buttons only in valid states; Resolved At set, then cleared; Updates row, e-mail and Notification Log row added | First run: Reopen failed ("Resolved At is required"). Fixed; retest: set, cleared, two log rows | Fail → Pass |
| T08 | FR9 | Student restrictions | Use the app as Student | Only own complaints; no Mark Resolved, Reopen or Delete | 3 of 6 complaints; only Edit shown | Pass |
| T09 | FR11 | Escalation | Run Bot 3 | Complaint open over 48 h escalated; others unchanged | CMP-2026-0002 (55 h) escalated to High; CMP-2026-0006 (31 h) unchanged | Pass |
| T10 | FR13 | Delete with history | Admin deletes a test complaint | Complaint, its Updates and Notification Log rows removed | Complaint and related rows removed | Pass |
| T11 | FR4 | Unique reference | Submit a complaint after deleting one | New reference is not a duplicate | CMP-2026-0007 after highest 0006 | Pass |
| T12 | FR12 | Dashboard | Open Dashboard as admin | Two charts with current counts | 4 Resolved / 2 In Progress; IT 3, Academic 2, Student Services 1 | Pass |
