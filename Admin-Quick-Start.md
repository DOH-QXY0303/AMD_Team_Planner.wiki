_Admin walk-through and quick start for the WAPHL AMD Team Planner. Last updated: Nov 20, 2026._

## Quick start (about 10 minutes)

You can have the team planning in one sitting: put the file on the shared drive, connect it, make yourself the first administrator, then add people.

- [ ] Copy `waphl-amd-team-planner.html` into the team's shared folder on the network drive.
- [ ] Open it in Microsoft Edge or Google Chrome (other browsers can't save to a shared folder).
- [ ] Click **Choose shared folder…**, pick that same folder, and allow the browser to edit files there.
- [ ] On the first-time setup screen, enter your name and a 6-digit PIN twice. You are now the first administrator.
- [ ] On **Weekly calendar**, click **Staff** and add every team member. Make at least one other person an **Administrator**.
- [ ] Click **Projects** and add colour categories such as Wastewater, Flu WGS and Validation.
- [ ] Add the year's holidays in the **Daily joint tasks** row (see [Weekly calendar](#weekly-calendar) below).
- [ ] Add standing work under **Task list → + Recurring task**, and any open tasks with **+ New task**.
- [ ] If a validation is under way, create it under **Validations → + New validation project**.
- [ ] Tell the team where the file is. Each person picks their name at the login screen and creates their own PIN.

## Before you begin

The planner is one HTML file with no server or install. Everyone opens the same file from the shared drive, and it keeps the team's plan in a data file beside it.

It saves your changes within about a second and picks up colleagues' changes every 4 seconds. Two people editing different things never overwrite each other. If two people edit the same item at the same moment, the later save wins.

| File in the shared folder | What it is | Who should touch it |
| --- | --- | --- |
| `waphl-amd-team-planner.html` | The planner itself | Nobody edits it; everyone opens it |
| `team-planner-data.json` | The live plan, one record per line | The planner only |
| `backups/team-planner-YYYY-MM-DD.json` | One automatic copy per day | Admins, to restore |
| `team-planner-archive-YYYY.json` | Completed work older than 24 months, one file per year | The planner only |

**Browser:** use Microsoft Edge or Google Chrome. Each browser asks once per session for permission to edit files in the folder; click Allow or Edit files.

**Roles:** an **Administrator** can do everything. A **User** can schedule and move tasks on the calendar, tick tasks complete, add notes and update progress on their own validation tasks. A project's named lead can also edit that project's Gantt chart (see [Who can do what](#who-can-do-what)).

## First-time setup

The first person to open a brand-new planner becomes its administrator, so do this step yourself before sharing the file.

1. Double-click `waphl-amd-team-planner.html` on the shared drive. If it opens in another browser, right-click it and choose **Open with → Microsoft Edge**.
2. On the start screen, click **Choose shared folder…** and select the folder the HTML file is in.
3. When the browser asks, allow it to view and edit files in that folder. The planner creates `team-planner-data.json` there.
4. On the setup screen, type your name and a 6-digit PIN twice, then click **Create account & log in**. Repeated or sequential PINs (such as 111111 or 123456) are refused.
5. You are now logged in as **Administrator**, shown next to your name in the top bar.

Next time, the start screen offers **Reconnect to “\<folder>”**; click it and allow editing again.

**Trying it out first?** **Try it in this browser only** keeps data on your own computer. It's useful for practice, but nobody else sees it. To carry practice data over, use **⋯ → Download data (JSON)**, then **⋯ → Switch data folder…** to the shared folder, then **⋯ → Import / merge JSON…**.

**Logging out:** **Log out** is in the top bar. The planner also logs people out after 30 minutes without activity, which matters on shared lab PCs.

![The login screen: each person picks their name and enters their 6-digit PIN](images/planner-login.png)

## Staff, roles and PINs

Admins add people and set roles. Each person creates their own PIN the first time they log in, so you never need to know anyone's PIN.

Open **Weekly calendar → Staff** (the dialog is titled **Staff & access**).

- **Add someone:** type their name, choose **User** or **Administrator**, click **Add**.
- **Change a role:** use the dropdown on their row. The planner won't let you demote or remove the last administrator.
- **Rename, recolour or reorder:** edit the name, click the colour swatch, or use ↑ ↓. The order is the row order on the calendar.
- **Forgotten PIN:** click **Reset PIN**. They create a new one at their next login. Use **My account** (click your own name) to change your own.
- **Remove someone:** click **Remove**. Their past work stays in the Summary; their unfinished future half-days go back to the To-schedule panel.

![Staff & access: role dropdown, PIN status, Reset PIN and Remove on each row (sample names)](images/planner-staff.png)

**PIN status** on each row shows **🔒 PIN set**, **○ No PIN yet**, or **⚠ Damaged** (see [Security and access](#security-and-access)).

**Keep at least two administrators.** If the only admin's record is lost or damaged, the only fix is restoring the data file from the backups folder.

**Claim accounts promptly.** Until someone creates their PIN, anyone at the login screen could pick that name and set one. Ask new staff to log in the same day you add them, especially new administrators.

**Lockout:** five wrong PINs in a row locks that name for 30 seconds.

## Weekly calendar

The calendar shows one row per person with an AM and a PM slot per day. Admins build the week here. Everyone can schedule and move tasks and tick off their half-days.

**Layout, left to right:** names, then **Weekly tasks** (things someone covers all week), then one column per day. The **Daily joint tasks** row sits under the dates. Use ◀ **This week** ▶ or the date box to move between weeks, and **Weekends** to show Saturday and Sunday.

![A sample week: weekly tasks beside the names, a lab meeting in the joint row, ticked half-days, a joint task (👥2), validation runs, an out-of-office day, and the To-schedule panel](images/planner-calendar.png)

| To do this | Do this |
| --- | --- |
| Add a task to a half-day | Hover the slot, click **+**, then pick an existing task or type a new one. Tick several people to make it a joint task (👥). |
| Schedule a waiting task | Open the **To-schedule panel** and drag the task onto a person's half-day. Longer tasks fill the following half-days, skipping weekends and time out of office. |
| Move or reassign | Drag the task to another half-day or another person's row. |
| Unschedule a half-day | Drag it back onto the **To-schedule panel**. Completed half-days and validation half-days can't be moved there. |
| Change details | Click the task: change date, half-day or people, **Remove from calendar**, or **Edit task**. |
| Mark a half-day done | Tick the box on the task. A task is complete when all its half-days are. |
| Weekly task (e.g. room PM) | Click **+ add** in the person's Weekly tasks cell. **⧉ last week** copies last week's weekly tasks forward. |
| Lab meeting or training | Click **+ add** in the Daily joint tasks row. Leave everyone unticked for the whole team; optionally repeat it weekly. |
| Holiday or closure | Click **+ add** in the Daily joint tasks row and tick **Holiday / closure**. Choose full day, AM or PM, and an optional last day for a range. |
| Out of office | Click **✈ Out of office** (or ✈ on a person's row) for a date range. Double-click an empty half-day to mark just that slot. |
| Colour by project | **Projects** adds colour categories; the dropdown filters the calendar by one. |
| Share the week | **Export week** downloads a CSV of the week, including weekly tasks, joint tasks and absences. |

**Flex days (4-day weeks, 9/80 schedules).** Click **✈ Out of office**, choose **Repeats**, tick the weekday(s), and pick **Every week** or **Every 2 weeks**, with an optional end date and AM/PM only if needed. The person's calendar shows “Out · Flex day ↻” on those days, ↻ plus the day appears next to their name, and longer tasks skip those days. If they swap a flex day, double-click that half-day to keep them in on just that date; to stop a pattern, click × next to it in the Out of office dialog.

**Priority at a glance.** Each task shows ▲ High, ◆ Medium or ▼ Low. Tasks in a half-day, and the To-schedule panel, list highest priority first, then soonest due. To unschedule an unfinished half-day, anyone can drag it back onto the To-schedule panel; joint tasks ask first, and completed or validation half-days stay put. Each person's row is tinted in their colour, set under **Staff**.

**Holidays mark everyone out.** Their slots show red hatching and long tasks skip them. Tasks already on that day stay put, so check the day after adding a holiday.

**Validation tasks appear here automatically** as half-days titled task-first, such as “Validation Run 1 · MiSeq i100 validation”. Moving them here also updates the Gantt chart (see [Validation projects](#validation-projects-gantt)).

## Task list and recurring tasks

The Task list is the backlog: create tasks here, then put them on the calendar. Validation-project tasks have their own table further down.

1. Click **+ New task**. Give it a title, project, priority (High, Medium, Low), duration in half-days, a deadline, and a description.
2. To schedule it, drag its row onto the **Weekly calendar** tab name; the calendar opens, and you drop it on a person's half-day. Or drag it from the calendar's To-schedule panel.
3. Use the search box and filters (project, priority, status, sort) to find work. **Needs scheduling** and **Overdue** are the most useful status filters.
4. **Export CSV** downloads the task list for reporting.

**Recurring tasks** cover routine work such as weekly wastewater extraction or monthly QC.

1. Click **+ Recurring task**. Set how often (weekly, every 2 weeks, or monthly on the same week of the month), the weekday, AM or PM, the start and optional end dates, and default people.
2. Recurring tasks are **not** added automatically. Each week, open the calendar's **To-schedule panel** and click **↻ Add N recurring tasks to this week**.
3. Editing a recurring task updates its future, unfinished occurrences; occurrences already on the calendar stay where they are.

**Users** can see the Task list, tick tasks complete and open them to add notes, but can't create, edit or delete tasks.

## Validation projects (Gantt)

Each validation gets a Gantt chart built from the lab template, and its dated, assigned tasks land on the calendar automatically. The **Validations** tab holds every project, plus **★ My tasks** for each person's own items.

![A sample Gantt chart: phases with progress, DONE checkboxes, assignees including an outside reviewer (BINFX), today's marker, and overdue tasks outlined in red](images/planner-gantt.png)

**Create a project**

1. **Validations → + New validation project.** Enter the name, supervisor, start date, **Project lead** and bench lead.
2. Keep **Start from the standard template** ticked (6 phases, R&D through Review and Submission) and set the **Number of validation runs**.
3. Choose a colour category, or let it create one named after the project.
4. Click **Auto-fill dates…** to lay the undated tasks out one after another from a start date, then adjust.

**Assign and schedule**

- **Assigned to** on each row is a dropdown: tick team members, BINFX, QA or Director. The template's role code (M3, M2/3/4…) shows as a hint until someone is assigned.
- **Date blocks are whole days.** Drag across empty space in a row to add one; a task can have several. Drag a block to move it, or its ends to resize. Weekends and holidays are shaded and don't count.
- **Calendar sync:** each working day of a task with team members becomes an AM and a PM half-day on their calendar rows. Moving, removing or reassigning those half-days on the calendar updates the chart, and **Undo** reverses both together.
- **Outside reviewers** (BINFX, QA, Director) never appear on the calendar or in the Summary's project status.

**Track progress**

- Tick the box in the **DONE** column, or open the task and click **✓ Mark as complete**. This also ticks its remaining half-days on the calendar. **↺ Reopen** reverses it.
- People can also set a percentage with the slider. Ticking or unticking a half-day on the calendar recalculates it.
- The header shows % complete against a marker for where the project should be by today, plus overdue tasks and the current phase.

**Other tools:** **Export to Excel** (the template's layout, one column per day), **Save as default template** (admins; turns this project's tasks and lengths into the starting point for new projects), **Mark complete**, and **Delete**.

**Delegation:** the named **Project lead** can edit that project's chart even with a User role. Anyone can move a project's half-days on the calendar, and the chart follows.

## Summary tab and exports

The Summary tab, visible to administrators only, reports who finished what, how projects are tracking, and what's still open.

**Pick the period first.** The dropdown offers This week, Last week, This month, Last 30 or 90 days, This year, All time, or a custom range. The dates in use show beside it.

![The Summary tab with sample data](images/planner-summary.png)

| Part of the Summary | What it counts |
| --- | --- |
| Cards marked **· period** | Tasks completed, average days from creation to completion, and % done by deadline, for work scheduled in the period |
| Cards marked **· now** | Open tasks, past deadline and not scheduled, as of today |
| **By person** | Tasks completed, half-days done, on-time %, open tasks and missed half-days, all by the calendar date of the work |
| **Validation projects** | Status, current phase, % complete against expected, overdue tasks and planned finish (team tasks only) |
| **Incomplete tasks** | Everything still open, worst first |
| **Change log** | Who changed what, newest first |

Joint tasks count for every person on them. A task counts as completed in the period its last half-day falls in.

**Exports:** **Export summary** (this page as CSV), **Export change log**, plus **Export week** on the calendar, **Export CSV** on the Task list, and **Export to Excel** on each validation project. Ranges that reach back more than 24 months read the yearly archive files automatically.

## Undo, backups and archives

Mistakes are recoverable at three levels: undo for your own recent changes, the change log to see who did what, and daily backups for anything bigger.

**Undo and Redo** (top bar, or Ctrl+Z and Ctrl+Y) reverse your own changes only, up to 20 back, kept for 7 days and across PCs. Hover the button to see which change it affects. If a colleague has edited the same item since, the planner names them and asks before overwriting their edit. Logins and PIN changes can't be undone.

**Change log:** at the bottom of the Summary tab, and downloadable with **Export change log**. Edits made directly to the data file outside the planner don't appear in it.

**Daily backups:** the first save each day copies the data file to `backups/team-planner-YYYY-MM-DD.json`. To restore one:

1. Ask everyone to close the planner.
2. In the shared folder, rename `team-planner-data.json` to something like `team-planner-data-broken.json`.
3. Copy the backup you want into the folder and rename it `team-planner-data.json`.
4. Reopen the planner and check the calendar and Staff.

You can also download a copy at any time with **⋯ → Download data (JSON)**.

**Yearly archives:** completed work older than 24 months moves automatically into `team-planner-archive-YYYY.json` to keep the main file small and fast. Open tasks are never archived. An admin can run it any time with **⋯ → Archive old records now…**.

## Security and access

The PIN login and roles stop people from changing things they shouldn't through the planner, and sealed records stop anyone editing roles or PINs in the data file by hand.

- **PINs** are never stored, only a salted hash of each one. Nobody, including admins, can look up a PIN.
- **Names, roles and PINs are sealed** in the data file as codes. Typing `"role": "admin"` into the file is ignored, and copying or changing a code breaks it.
- **A damaged record** (one changed outside the planner) can't log in and shows **⚠ Damaged** in Staff. Fix the name there, click **Reset PIN**, and the person creates a new PIN at their next login.
- **No automatic administrator.** If every admin record is deleted, nobody is promoted; the login screen warns you and the fix is a backup.

**Limits to be aware of**

- The seal's key is inside the HTML file, so someone who can read code could work around it. It stops casual editing, not a determined programmer.
- Six-digit PINs are short. They protect day-to-day use, not against someone running a script on a copy of the file.
- Task data, notes and the change log are readable in the data file by anyone with folder access. Don't put confidential information in task names or notes.
- Backups made before the sealed version (before Nov 12, 2026) contain readable roles and PIN hashes. Move them out of the shared folder once you're happy with the current version.

**For stronger protection,** ask IT to make the `.html` file read-only for non-admins. Moving the planner to a server or SharePoint is the only way to fully enforce roles.

## Who can do what

Administrators can do everything. A project lead is a User who can also edit their own project's Gantt chart.

| Action | Administrator | Project lead (User role) | User |
| --- | --- | --- | --- |
| View the calendar, Task list and Validations; schedule and move tasks (To-schedule panel included) | Yes | Yes | Yes |
| Tick half-days and tasks complete | Yes | Yes | Yes |
| Add notes to tasks | Yes | Yes | Yes |
| Update progress on validation tasks | All projects | Their project, plus tasks assigned to them | Tasks assigned to them |
| Edit a Gantt chart (dates, assignees, phases, auto-fill) | All projects | Their project | No |
| Export a project to Excel | Yes | Yes | Yes |
| Undo and Redo their own changes | Yes | Yes | Yes |
| Create tasks on the calendar or remove them | Yes | No | No |
| Weekly tasks, joint tasks, holidays, out of office | Yes | No | No |
| Create and edit tasks and recurring tasks | Yes | No | No |
| Create, complete or delete validation projects; save the template | Yes | No | No |
| Summary tab and change log | Yes | No | No |
| Staff, roles and PIN resets | Yes | No | No |
| Download, import or archive data | Yes | No | No |

## Troubleshooting

| Problem | What to do |
| --- | --- |
| “This browser can't write to shared folders” | Open the file in Microsoft Edge or Google Chrome. |
| The browser won't let me pick the network folder | Agency settings may block it. Try another folder on the same drive; if that fails, ask IT whether Edge's file-access feature is allowed. |
| Status says **Save failed** | The drive may be disconnected. Reconnect to the network, then click **Sync now**. Don't close the page until it says Saved. |
| A colleague's changes aren't showing | Wait about 5 seconds, or click **Sync now**. Check you're both connected to the same folder. |
| Someone forgot their PIN | **Staff → Reset PIN**; they create a new one at next login. |
| A name shows **⚠ Damaged** or can't log in | The record was edited outside the planner. Fix the name in Staff and click **Reset PIN**. |
| “No administrator was found” at login | An admin record was deleted. Restore the latest good backup (see [Undo, backups and archives](#undo-backups-and-archives)). |
| A user can't see the Summary tab | Expected: it's admin-only. Change their role in Staff if they need it. |
| A user can't create or delete a task | Expected: users can schedule and move tasks, but only admins create, edit or delete them. |
| Recurring tasks didn't appear this week | Click **↻ Add N recurring tasks to this week** in the calendar's To-schedule panel. |
| Deleted something by mistake | Click **↶ Undo** if it was your change; otherwise restore a backup. |
| The planner feels slow after years of use | Run **⋯ → Archive old records now…**. |

**How to use** in the ⋯ menu has a short in-app guide for everyone.
