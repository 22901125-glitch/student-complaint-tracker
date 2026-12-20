# Changelog

Main changes to the AppSheet app, oldest first. AppSheet keeps every saved version under Manage → Versions, so each change can be rolled back.

1. Created the app from the Google Sheet; set keys, column types and references for all tables.
2. Added automatic routing (`[Category].[Department ID]`) and the reference number.
3. Added the Current User slice and role-based views for Student, Staff and Admin.
4. Added validation rules (title at least 5 characters, description at least 20).
5. Added actions for the status lifecycle and the status-change bot with the Notification Log.
6. Added the new-complaint bot and the daily 48-hour escalation bot.
7. Added the Choose Role start screen and role switching for demo accounts.
8. Removed the anonymous option, the satisfaction rating (Feedback table), staff responses and the weekly report bot to keep the prototype focused.
9. Replaced keyword-based priority with priority set by staff, starting as "Not set".
10. Simplified the lifecycle to In Progress and Resolved; new complaints start In Progress.
11. Limited delete to admins, with the complaint's history deleted with it.
12. Fixed Resolved At being set on new complaints, and changed the reference number to use the highest existing reference so it never repeats.
13. Testing (T07) found that Reopen failed with "Resolved At is required"; removed the Require setting from Resolved At (app version 1.000164) and retested successfully.
