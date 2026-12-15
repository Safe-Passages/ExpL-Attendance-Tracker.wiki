# Zoho Creator

## What is it

Zoho Creator is a form builder and manager. It allows us to make forms, reports, and more. The primary use-case of Zoho Creator for us is to automate the process of emailing the site coordinators the dates (per session number) which have zero attendance on Tableau.

**Access:** the app is called **ExpL Attendance Tracker**, in the Safe Passages Zoho account (owner: Katie Brym). Brandon Miner and Andrea Levan are developers in the app.

## Why only the zeros go to Creator

Creator workflows have a limit on how many records they can work with. When Creator handled all of the attendance data, its workflows hit that limit and crashed. So the data is split:

- the full attendance data goes straight into [Zoho Analytics](Zoho-Analytics), and
- only `zero_attendance_days.csv` (a small file) goes into Creator.

Keep it this way. Don't move large tables into Creator.

## The weekly workflow

A single scheduled workflow runs **every Monday at 9:00am Pacific**. It has two actions:

1. **Import** `zero_attendance_days.csv` from the `data` release:
   `https://github.com/SafePassages/ExpL-Attendance-Tracker/releases/download/data/zero_attendance_days.csv`
   (what the columns mean is in the [Data Dictionary](Data-Dictionary#zero_attendance_dayscsv)).
2. **Email** each school site's coordinator(s).

### The email

- One email per school site.
- To: the coordinator(s) for that site, from the Email List (below).
- CC: a fixed list of staff: Brandon Miner, Andrea Levan, and Juan Hurtado.
- Contains: the dashboard link, and for each session number at the site, the dates with zero attendance, written like `Nov 14`.

A day with zero attendance is almost never real. The email asks the coordinator to check each date, which is one of two things:

1. **Un-entered data:** the session ran that day, but attendance hasn't been entered yet. The coordinator needs to enter it.
2. **Not an actual program day:** the session didn't run that day (e.g. a holiday or a day off), but the day is still checked as a program day. The coordinator needs to uncheck it so it stops counting as a program day.

## The Email List form

The **Email List** form holds the name, email, and site of each site coordinator. The workflow uses it to decide who gets which school's email.

It is **not updated automatically**. When a coordinator joins, leaves, or changes sites, a developer has to update their entry by hand through the Email List report in Creator. Check it at the start of each school year (see [Yearly Rollover](Yearly-Rollover)).
