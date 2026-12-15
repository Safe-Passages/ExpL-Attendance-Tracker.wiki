# Tableau

## What is it

Tableau is OUSD's dashboard tool, at `https://dashboards.ousd.org`. Site supervisors enter attendance into OUSD's systems, and the Tableau **Daily Attendance** dashboards show it. Tableau is the **single source of truth** for this system: everything in Zoho comes from it. (Aeries, OUSD's student information system, was used by the old pipeline and is on hold.)

We don't own Tableau; OUSD does. We log in with an ordinary username and password (no single sign-on).

## The dashboards we use

| Dashboard (workbook) | Covers | Pipeline code |
|---|---|---|
| `AfterSchool_Attendance_2425_ElementaryMiddle` | Elementary and middle school sites | `elem_midd` |
| `AfterSchool_Attendance_2425_HighSchools` | High school sites | `high` |

The "2425" in the names is historical; every school year's data is inside both dashboards.

From each dashboard the pipeline downloads the `WS - Daily Atten` sheet three times, changing the **View by Group** setting: `All Students`, `Grade`, and `Ethnicity`. That makes 6 downloads per run. The before-care dashboard (`AfterSchool_Attendance_BeforeCare`) is not used.

## The saved default view (important)

The pipeline has **no school-year or school logic of its own**. It downloads whatever the dashboard shows when it first opens, which is the **saved default view** of the Tableau account it logs in with. That view selects:

- the school year, and
- the Safe Passages schools.

Both dashboards need their own saved default view. They currently live on **Brandon's personal OUSD Tableau account** (the one in the GitHub secrets). This means:

- To move to a new school year, someone changes the saved default view by hand in both dashboards. See [Yearly Rollover](Yearly-Rollover).
- If the account changes (for example, a new maintainer uses their own login), the new account must have the same saved default views set up, or the pipeline downloads the wrong data. See [Handing the system over](Runbook#handing-the-system-over).

## Timing

- **Data entry lags real life by about 2-3 weeks**, because site supervisors submit attendance late. This is expected and accepted. A recent date with low or zero attendance often just hasn't been entered yet.
- Tableau refreshes about once every 24 hours, believed to be overnight (not confirmed).

## Things Tableau does that the pipeline works around

- **The High School dashboard is slow and sometimes hangs** while loading. The pipeline clicks Tableau's "Pause auto updates" button after the first High School page loads (this fixed the hangs) and allows each High School page up to 5 minutes.
- **The download is Excel, not CSV.** Tableau's CSV export uses an unusual text encoding that broke the reading step.
- **School names are not consistent** in Tableau. Schools are always identified by their OUSD **school code** (e.g. Chabot is `106`), which Tableau puts at the end of the name (`Chabot - 106`).
- **Sessions:** Tableau's `Sess Num` is one program at one school. Session numbers repeat across schools (`2627` is used at many schools), so a session is always identified by school code + session number, e.g. `106-2627`. See [Data Dictionary](Data-Dictionary).
