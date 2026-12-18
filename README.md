# Student Complaint & Feedback Tracker

A no-code mobile and web app that lets Majan College students submit complaints, routes each one to the right department automatically, and tracks it until it is resolved. Built with **Google AppSheet** on top of **Google Sheets** for the module *Emerging Software Techniques (IT06-6)*, Assessment 2.

- **App link:** https://www.appsheet.com/start/87d8dde0-3231-47a1-8984-71c9e5243ed7 (Google sign-in; access only for invited accounts)
- **Platform:** Google AppSheet (free prototype plan, up to 10 users)
- **Database:** Google Sheets workbook "Complaint Tracker Data" (6 tables)

AppSheet stores the app itself on Google's servers and cannot export it as source code. This repository therefore holds everything around the app: the data, a full written definition of every formula, action and bot, the diagrams and the test cases.

## What the app does

| Role | Can do |
| --- | --- |
| Student | Submit a complaint (category, title, description), get a reference number, follow its status, edit it while In Progress |
| Staff | See the open complaints of their department, set the priority, mark complaints Resolved or Reopen them |
| Admin | Everything staff can do, plus the dashboard, all complaints, the Notification Log, managing users and deleting complaints |

A complaint has two states: **In Progress** (from the moment it is submitted) and **Resolved**. Three automation bots e-mail the department on a new complaint, e-mail the student on every status change, and escalate complaints not resolved within 48 hours.

## Repository contents

| Path | Contents |
| --- | --- |
| `data/` | CSV export of the six tables in the Google Sheet |
| `docs/app-definition.md` | Every table, column type, formula, slice, view, action, bot and format rule in the app |
| `docs/diagrams.md` | Architecture, data model and status lifecycle (Mermaid, rendered by GitHub) |
| `docs/test-cases.md` | Test cases T01–T12 traced to the requirements |
| `CHANGELOG.md` | Main changes to the app, in order |

## Try it

1. Ask the app owner to invite your Google account.
2. Open the app link and sign in with Google.
3. On the **Choose Role** screen, demo accounts can switch between Student, Staff and Admin.

## Team

- [Name] – 22901125
- [Name] – 22901154

Module coordinator: Dr Ghalia Nassreddine
