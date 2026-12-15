# Data Dictionary

The four files the pipeline publishes to the `data` release (see [GitHub](GitHub)). All column names are lowercase with underscores, except in `zero_attendance_days.csv`.

## Key ideas

- **Session**: one program at one school, Tableau's `Sess Num`. Most schools have 1-3 sessions. Each session has exactly one program (funding source) and one school year.
- **`session_id`** = `{school_code}-{session_number}`, e.g. `106-2627`. Session numbers repeat across schools, so the school code is needed to make the ID unique. `session_id` is what links the tables together.
- **Session type**: each session is either `after_school` or `before_school` (before-school care). Set by hand in `session_types.csv`.
- **Don't add sessions together to count students.** A student can be enrolled in more than one session at a school. Adding a school's sessions together counts *student-sessions*, not students. The pipeline never adds sessions together; any roll-up to school level happens in Zoho, split by session type.
- **Missing days are just missing.** If there is no row for a session on a date, either the session didn't run or the attendance hasn't been entered in Tableau yet (2-3 week lag). The data can't tell these apart.

## `sessions.csv`

One row per session. Key: `session_id`.

| Column | Meaning | Example |
|---|---|---|
| `session_id` | School code + session number | `106-2627` |
| `school_code` | OUSD school code | `106` |
| `school_name` | Name from `schools.csv` | `Chabot` |
| `session_number` | Tableau's `Sess Num` | `2627` |
| `session_type` | `after_school` or `before_school` | `after_school` |
| `program` | Funding program | `ASES22`, `ELOP22`, `21CCLC`, `ASSETS` |
| `school_year` | School year | `2026-27` |

## `attendance_by_grade.csv` and `attendance_by_race.csv`

One row per session, date, and grade (or race). Keys: `session_id, date, grade` and `session_id, date, race`.

| Column | Meaning | Example |
|---|---|---|
| `session_id` | Links to `sessions.csv` | `106-2627` |
| `date` | Date, `YYYY-MM-DD` | `2026-08-10` |
| `grade` / `race` | Tableau's label, unchanged | `Grade 1`, `Grade TK`; `African American`, `Not Reported` |
| `attendance_count` | Students present (Tableau's Present Total) | `42` |
| `enrollment` | Students enrolled in the session that day (Tableau's Session Enrollment; always present + absent). Changes day to day. | `50` |
| `source` | Always `tableau` | `tableau` |
| `pulled_at` | When the pipeline built the file, Pacific time | `2026-12-14 07:12:03` |

For a given session and date, the grade rows and the race rows each add up to the same total (the whole session's attendance). So pick one of the two tables for totals; never add them together.

## `zero_attendance_days.csv`

One row per session-day where total attendance (all grades) was 0. Used by [Zoho Creator](Zoho-Creator) for the weekly emails. A zero day is either un-entered data or a day that is checked as a program day but isn't one.

| Column | Meaning | Example |
|---|---|---|
| `Session_id` | School code + session number | `106-2629` |
| `Session_number` | Tableau's `Sess Num` | `2629` |
| `session_type` | `after_school` or `before_school` | `before_school` |
| `school_name` | Name from `schools.csv` | `Chabot` |
| `Date` | Date, `YYYY-MM-DD` | `2026-08-20` |

Only days that have rows in Tableau can show up here. A day with no attendance entered at all doesn't appear.

## Special schools

- **CCPA** (code `232`) has a middle school and a high school under one school code. They are told apart by session number: `232-2627` is grades 6-8 (Elementary/Middle dashboard) and `232-2628` is grades 9-12 (High School dashboard).
- **MLA** has two sites, and Tableau gives them different school codes: `152` (TK-5) and `235` (6-8). They are separate rows in `schools.csv`.
