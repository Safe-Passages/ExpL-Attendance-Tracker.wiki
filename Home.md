# Expanded Learning Attendance Tracker Wiki

## Purpose of this wiki

The ExpL Attendance Tracker is a multi-software system split across Tableau, GitHub, Zoho Analytics, and Zoho Creator. Due to the complexity of the system, it is necessary to provide proficient documentation on each facet of the system.

This wiki is written for whoever maintains the system next. It explains what each piece does, how the pieces connect, and what to do when something breaks. The code itself is documented in the repo's [README](https://github.com/SafePassages/ExpL-Attendance-Tracker#readme); this wiki links to it rather than repeating it.

## How the system fits together

```
OUSD Tableau (Daily Attendance dashboards)
   |  GitHub Actions "ETL" workflow, daily 7am PST / 8am PDT
   |  downloads, cleans, and reshapes the data (Python pipeline)
   v
GitHub release `data` (4 CSV files at fixed URLs)
   |                                   |
   |  daily 9am Pacific                |  weekly, Monday 9am Pacific
   v                                   v
Zoho Analytics                      Zoho Creator
 sessions + attendance by            zero_attendance_days.csv
 grade / race -> dashboard           -> one email per school site
   |                                   |
   v                                   v
Weekly meeting (CEO, supervisor,    Site coordinators (+ CC'd staff):
site coordinators) via public link  dashboard link + dates with zero attendance
```

All data is aggregate counts per session, date, and grade or race. No student-level data leaves Tableau.

## Navigating the wiki

**How it works**
- [Tableau](Tableau): where the data comes from, the reporting lag, and the saved views the pipeline depends on
- [Pipeline](Pipeline): what the Python pipeline does, step by step, in plain words
- [GitHub](GitHub): the repo, the scheduled workflow, and the `data` release
- [Data Dictionary](Data-Dictionary): the output tables, their columns, and how to read them
- [Zoho Analytics](Zoho-Analytics): the import, query tables, and dashboard
- [Zoho Creator](Zoho-Creator): the weekly zero-attendance emails

**When you need to do something**
- [Runbook](Runbook): troubleshooting, known problem schools, and handing the system over
- [Yearly Rollover](Yearly-Rollover): checklist for starting a new school year

## People and access

| System | Owner / admin | Developers |
|---|---|---|
| GitHub (`SafePassages` account, `ExpL-Attendance-Tracker` repo) | Brandon Miner | Brandon Miner |
| Tableau (`dashboards.ousd.org`) | OUSD; the pipeline uses Brandon's personal OUSD login | |
| Zoho account (Analytics and Creator) | Katie Brym | Brandon Miner, Andrea Levan |

Juan Hurtado supervises Brandon and Andrea and is CC'd on the weekly zero-attendance emails.

If the people listed here change, see [Handing the system over](Runbook#handing-the-system-over).
