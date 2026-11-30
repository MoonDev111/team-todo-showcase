# 📋 Team ToDo — team task manager

> Internal task-tracking tool built during my apprenticeship and used daily by a team of about fifteen people.
> **The source code is private**: this repository presents the project, its features and its technical choices.

![App preview](screenshots/98373374-04c8-42f1-8816-2f307dd54c4f.png)

## 🎯 The problem

The team tracked its tasks in a scattered way (emails, word of mouth, shared files). We needed a simple tool to:
- assign a task to someone, or take it yourself in one click,
- see at a glance what is to do, in progress, overdue or done,
- keep a history without cluttering the main view.

## ✨ Features (V2 — web app)

- **Kanban board** with 3 columns: *To take* / *In progress* / *Done*, with a *Cards* view and a *Table* view
- **Quick actions** on each card: "I'll take it", "Done", assignment, prioritization
- **Header indicators**: tasks to do, overdue, unassigned
- **Overdue alerts** computed from deadlines (e.g. "Overdue (-6)")
- **Priority** (low / medium / high) and **difficulty** rated with stars
- **Sorting** by number, deadline, priority, difficulty or date
- **Archives**, **Stats**, **Team** and **Log** pages (action history)
- **Wall display** for a screen in the open space
- Authentication and user roles

## 🛠️ Project history

### V1 — Google Sheets + Apps Script
- Task sheet with drop-down lists (priority, status, difficulty, assignee)
- Email notifications when a task is assigned or closed, with delayed sending and the option to cancel
- Archiving and deletion via checkboxes
- Wall-display Web App with split-flap style counters, refresh aligned with business hours
- Robustness: `LockService` against concurrent executions, cleanup of orphan triggers, log and stats sheets
- Limit reached: **Gmail sending quotas** → the reason to move to a real application

### V2 — Next.js web app
Full rewrite of the spreadsheet as a dedicated web application: smoother interface, structured data in a database, and no more dependency on Google quotas.

## 🧰 Stack

`Next.js` · `React` · `Prisma` — *V1: Google Apps Script, Google Sheets*

## 📈 What I learned

- Designing a tool for real, non-technical users and iterating on their feedback
- Handling a platform's limits (quotas, triggers, concurrency), then knowing when to move on
- Growing a spreadsheet prototype into a full application

---

*Project carried out in a professional context. Code not public.*
