# Pipeline

## What is it

The pipeline is the Python code in the repo that turns Tableau's downloads into the CSV files Zoho imports. It runs every day on GitHub Actions (see [GitHub](GitHub)), and can also be run on a laptop with `make etl`.

The technical details (setup, commands, every error message and its fix) are in the repo [README](https://github.com/SafePassages/ExpL-Attendance-Tracker#readme). This page explains the steps in plain words.

## How it is organized

Each step is a folder in the repo with the same layout:

```
<step>/
  input/     the files this step reads (links to earlier steps' outputs, plus hand-kept lookup files)
  output/    the files this step writes
  src/main.py   the code
```

A step only ever writes to its own `output/`. A `Makefile` runs the steps in order; if any step fails, the steps after it don't run and the files on the `data` release stay as they were from the last good run.

## The steps

| # | Step | What it does |
|---|---|---|
| 1 | `download-tableau` | Logs in to Tableau and downloads 6 Excel files: Elementary/Middle and High School, each by program, grade, and race. |
| 2 | `clean-downloads` | Tidies each file row by row: keeps and renames the useful columns, fills in the blank cells Tableau leaves under group headings, turns dates into `YYYY-MM-DD`, and adds the school code and `session_id`. Stops if anything is still blank. |
| 3 | `generate-session-uid` | Builds `sessions.csv`: one row per session, with its program and school year from Tableau, the school name from `schools.csv`, and before/after school from `session_types.csv`. Stops if a session is missing from (or duplicated in) either lookup file. |
| 4 | `aggregate-schools` | Builds `attendance_by_grade.csv` and `attendance_by_race.csv` by combining Elementary/Middle and High School and renaming columns to what Zoho expects. Stops if a session, date, and grade/race appears twice. |
| 5 | `identify-zeros` | Builds `zero_attendance_days.csv`: every session-day where total attendance was 0. |
| 6 | `compile-output-files` | Copies the four finished files into one folder, which the workflow publishes to the `data` release. |

What each output file contains is in the [Data Dictionary](Data-Dictionary).

## The two lookup files (kept by hand)

These are the only files a maintainer normally edits. Both are in `generate-session-uid/input/`.

**`schools.csv`**: one row per school code. Columns `School_Name, OUSD_Code`. `School_Name` is the name that shows up in Zoho.

```
School_Name, OUSD_Code
Chabot, 106
CCPA, 232
MLA TK-5, 152
MLA 6-8, 235
...
```

**`session_types.csv`**: one row per session. Columns `school_code, session_number, session_type, note, human_check`. `session_type` must be `after_school` or `before_school`. The `note` and `human_check` columns are for people; the code ignores them.

Which sessions are before-school care is decided by a person, not by the code. A hint: at a school with several sessions, the before-school one usually has the lowest attendance compared to its enrollment.

If Tableau shows a school or session that isn't in these files, step 3 stops and names it. Add the row and rerun. This happens every new school year (see [Yearly Rollover](Yearly-Rollover)).

## Not built yet

A **validate** step that stops the pipeline if the tables disagree with each other: for every session and date, the grade totals and the race totals must equal Tableau's program totals exactly, and every `session_id` in the attendance tables must be in `sessions.csv`.
