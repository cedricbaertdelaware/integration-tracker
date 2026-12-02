# PMT — Project Management Tool

A single-file project management app for consulting teams. Plan **tasks** with **subtasks** underneath, follow them in a list, Gantt, board and timeline, manage budgets and team access, and move data in and out with Excel.

Everything lives in one file, `index.html`. It is hosted on GitHub Pages and keeps its data in Firebase Firestore. There is no build step.

- Live app: https://cedricbaertdelaware.github.io/integration-tracker/
- The tool is not tied to SAP. The project phases follow the SAP Activate names (Discover, Prepare, Explore, Realize, Deploy, Run), which you can ignore for other kinds of projects.

---

## Contents

1. [Concepts](#concepts)
2. [Pages](#pages)
3. [Working with tasks and subtasks](#working-with-tasks-and-subtasks)
4. [Budgets](#budgets)
5. [Team, roles and project access](#team-roles-and-project-access)
6. [My schedule](#my-schedule)
7. [Excel export and import](#excel-export-and-import)
8. [Look and feel](#look-and-feel)
9. [Setup and deployment](#setup-and-deployment)
10. [Data model](#data-model)
11. [Security](#security)
12. [Troubleshooting](#troubleshooting)
13. [Known limitations](#known-limitations)

---

## Concepts

| Term | Meaning |
|---|---|
| **Project** | A customer or engagement. Has a name, code, colour, links, members and phase dates. |
| **Task** | One level of work inside a project (for example an interface, a deliverable or a work package). There is a single kind of task. It has an owner, optional source and target system, tags and a budget. |
| **Subtask** | A piece of work under a task, with status, priority, assignee, dates, phase, type, links and attachments. A subtask can have nested subtasks. |
| **Type** | Standard, Bug, CR or Cutover. |
| **Phase** | The SAP Activate phase a subtask belongs to. |

Older data that distinguished "iFlows" from "work items" is not migrated or changed; the old marker is simply ignored.

---

## Pages

| Page | What it is for |
|---|---|
| **Dashboard** | Completion percentage and key figures, project links, total budget, who is in today, and progress per phase. |
| **Tasks** | Four views of the same data: **List**, **Gantt**, **Board** and **Timeline**. |
| **Today** | Your open subtasks as cards, grouped into overdue, today, this week, later and no date. |
| **My schedule** | How many days you work for which customer, per month. |
| **Architecture** | Upload and view draw.io diagrams per project. |
| **Team** | Admins manage users, roles, page permissions and project access. |

### Task views

- **List**: tasks as groups with their subtasks. Group by task, phase, status, assignee or date. Drag subtasks to reorder, or onto another task to move them.
- **Gantt**: planning with dependencies. Edit start date, end date and assignee in place. Zoom by day, week or month; collapse and expand phases.
- **Board**: columns by status or by phase. Drag cards between columns.
- **Timeline**: swimlanes per phase.

### Filters (List and Board)

- **Type**: Standard, Bug, CR, Cutover. Choose one or more.
- **System**: the source or target system of the task.
- Combine with "Assigned to me", "Overdue" and search. The type and system filters are shared between List and Board and reset when you reload the page.

---

## Working with tasks and subtasks

- **Create**: use **＋ Task** and **＋ Subtask** in the top bar.
- **Open a subtask**: click it for the side panel (status, priority, dates, progress, links, attachments, comments with @mentions, activity). The expand button opens a full-page detail view.
- **Move a subtask to another task**: drag it in the List (By task) onto a subtask or the header of another task, or change **Task** in the side panel. Nested subtasks move with it.
- **Progress**: derived from status unless set by hand. 100% is reserved for Done, so reopening a finished subtask sets it back to 90%.
- **Links**: add the web address of the document a subtask relates to (SharePoint, Teams, Confluence, ...). A link chip appears in the list.
- **Cutover**: choosing this type fills the phase with Deploy when it is still empty. You can change it afterwards.
- **Prerequisites**: a subtask can wait for another one in the same task; the Gantt warns when dates conflict.

---

## Budgets

Budgets are set **per task**, in days (1 day = 8 hours) and in euro.

- Enter them in the **Edit task** / **New task** form.
- A subtask of type **CR** has its own budget (days and euro), entered in the New subtask form or in the side panel. This is **added to the budget of its task**.
- The task header in the List shows the total, with the CR part spelled out ("incl. 5 d · € 4.000 from 1 CR"). A CR row shows its own "+ 5 d · € 4.000" chip.
- The task form shows a breakdown: task budget, each CR, total.
- The Dashboard shows the total of all tasks and how much of that comes from CRs.
- Numbers can be typed as `16000`, `16.000`, `7,5` or `€ 4.000`.

This tracks the **available** budget only; consumed budget is not calculated.

---

## Team, roles and project access

Roles: admin, architect, developer, viewer and custom. Each user has read and write permissions per page (Dashboard, Tasks, Today, My schedule, Architecture, Team). Pages added after an account was created are filled in from the role when data loads; settings an admin made explicitly are never overwritten.

**Project access** is set per user in **Team → Edit user → Project access**, or per project with the **Members** button on the Dashboard. Users only see the projects they have access to, and Today and notifications follow the same rule.

- The person who creates a project gets access automatically.
- **Cédric Baert (`cedric.baert@delaware.pro`) always has access to every project.** This cannot be removed in Team or in the project's Members list, and his email address cannot be changed.
- The first time this feature loads, everybody keeps access to every existing project. Restrict from there.
- Access is stored by user name; renaming a user keeps their access.

---

## My schedule

For each month, fill in how many days you work for each customer. Half days are fine.

- Month navigation, "Copy previous month" and "Clear this month".
- Shows days filled in against the working days of the month (Monday to Friday; public holidays are not subtracted).
- Charts: **Days per customer** for the month in view, and **Month by month**, a stacked chart for six months where the grey column behind each month is its working days. Click a month to open it.
- Data is saved per user. The customer list is shared.

---

## Excel export and import

Both use ExcelJS, loaded from a CDN the first time it is needed (an internet connection is required once per session).

### Export

The **Export** button (List, Gantt, Board, Timeline) downloads the whole project, regardless of filters:

| Sheet | Contents |
|---|---|
| Overview | Counts per phase and status (formulas), planned dates, links to all sheets |
| Tasks | One row per task with details, subtask counts, and budget columns (task, CR, total) |
| One per phase | One row per subtask, 23 columns, nested subtasks under their parent |
| No phase | Only present when subtasks without a phase exist |
| Links & files | Every link and attachment name |
| Comments | Every comment |
| Activity log | Who changed what, and when |

### Import

The **Import** button guides you through three steps: download a template made for the project, fill it in, upload it. You get a preview of what will be created and of any row that needs fixing before anything is saved, and you can undo right after.

- The template has a "Tasks" sheet and a "Subtasks" sheet with dropdowns for team members, phases, statuses, priorities, types and the project's tasks. Grey rows starting with `EXAMPLE:` are ignored.
- Existing tasks and subtasks with the same name are skipped, so uploading a file twice creates no duplicates.
- A subtask that points at an unknown task creates that task with just its name.
- Subtasks of subtasks and budgets are not part of the import.
- A Cutover row without a phase gets Deploy.
