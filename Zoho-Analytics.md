# Zoho Analytics

## What is it

Zoho Analytics is a SaaS that allows us to ingest, transform, and visualize data through reports and dashboards. It allows us to easily make the data important to us — ExpL Attendance data — available to all of our site coordinators and other interested staff.

**Access:** the Safe Passages Zoho account is owned by Katie Brym. Brandon Miner and Andrea Levan are developers in the workspace.

## Ingest

We ingest our data via URL import, **daily at 9:00am Pacific**, about an hour or more after the GitHub workflow publishes new files. Three tables are imported, one per file on the `data` release (see [GitHub](GitHub)):

| Zoho table | File | Match columns (upsert key) |
|---|---|---|
| sessions | `sessions.csv` | `session_id` |
| attendance by grade | `attendance_by_grade.csv` | `session_id, date, grade` |
| attendance by race | `attendance_by_race.csv` | `session_id, date, race` |

Each import is an **upsert**: rows whose key already exists are updated, new rows are added, and nothing is deleted. So past data stays in Zoho even after it drops out of Tableau's view (for example, last school year).

What the columns mean is in the [Data Dictionary](Data-Dictionary).

### Date format setting

When setting up (or recreating) an import, set the `date` column's format by choosing **`yyyy-MM-dd`** from Zoho's preset list of date formats. Letting Zoho guess the format caused a big error with the dates, and picking the matching preset fixed it.

## Prepare

The ingested data is used for query tables, which are generated from SQL queries. These tables are the data that is turned into graphs and pivot tables.

| Query table | Built from | What it does |
|---|---|---|
| Attendance by Grade | sessions + attendance by grade | Joins each attendance row to its session details (school, session type, program, year) on `session_id`. |
| Attendance by Race | sessions + attendance by race | Same, for race. |
| Attendance by Session Type (grade) | Attendance by Grade | Adds up each school's sessions per date, separately for `before_school` and `after_school`. |

Keep in mind that the session-type roll-up counts student-sessions: a student enrolled in two after-school sessions at the same school is counted twice (see [Data Dictionary](Data-Dictionary#key-ideas)).

## Visualize

There are three main types of reports:
1. Data Plots — For our use-case, these are mostly all time plots
2. Pivot Tables — tables of attendance broken down by rows and columns (e.g. school by date)
3. Summary Views — summary tables of the data

## Who uses it

The dashboard is reviewed **weekly in a meeting** with the CEO, Juan Hurtado (supervisor), and all the site coordinators. Site coordinators also get the link every week in the [Zoho Creator](Zoho-Creator) email.

The dashboard is shared by a **public link**, mostly for cost reasons (named Zoho users cost money). This is acceptable because all of the data is aggregated and can't identify students. The link is intentionally not written in this wiki; find it in the weekly email or in Zoho Analytics' sharing settings for the dashboard.
