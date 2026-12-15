# Runbook

What to do when something breaks, and what to watch out for. Error messages from the code are listed with their fixes in the repo [README](https://github.com/SafePassages/ExpL-Attendance-Tracker#troubleshooting); this page covers the whole system.

## Where to look first

1. **GitHub:** the repo's Actions tab -> ETL. A red run shows which step failed; click the step to see the error. If the workflow fails, the files on the `data` release are simply yesterday's, so Zoho keeps working with slightly old data. Nothing is lost.
2. **Zoho Analytics:** the import history for each table shows whether the 9am import worked.
3. **Zoho Creator:** the scheduled workflow's history shows whether Monday's import and emails worked.

After fixing a pipeline problem, rerun it with Actions -> ETL -> "Run workflow". You don't need to wait for the next day.

## Common problems

### The pipeline stops at `generate-session-uid` naming a school or session

Tableau has a school or session that isn't in `schools.csv` or `session_types.csv` (or is in it twice). Most common at the start of a school year. Add the missing row (see [Pipeline](Pipeline#the-two-lookup-files-kept-by-hand)), commit, merge to the SafePassages repo, and rerun.

### The pipeline fails at `download-tableau`

- **Login fails:** the Tableau password changed or the account was disabled. Update the `TABLEAU_PASSWORD` secret (GitHub -> Settings -> Secrets and variables -> Actions).
- **Timeout on a High School page:** the High School dashboard is slow and sometimes hangs. Rerun. If it keeps happening, raise `HIGH_TIMEOUT` in `download-tableau/src/main.py`.
- **Something about a button or element not found:** OUSD changed the Tableau site. Run `make download-tableau` on a laptop and compare the pages with the notes in `CLAUDE.md` ("Tableau site facts").

### The data in Zoho stopped updating, but nothing failed

- GitHub turns off scheduled workflows in public repos after 60 days without a commit. Check the Actions tab for a banner and re-enable it.
- The data is wrong but not broken: the dashboard's saved default view in Tableau may have changed (see [Tableau](Tableau#the-saved-default-view-important)).
- Remember Tableau lags 2-3 weeks. Recent dates being low is normal.

### Zoho Analytics import fails or dates look wrong

Check the `date` column's format in the import settings is the preset **`yyyy-MM-dd`** (see [Zoho Analytics](Zoho-Analytics#date-format-setting)). This caused a big error before.

Also check the import URL is the `github.com/.../releases/download/data/...` one, not a `release-assets.githubusercontent.com` link (those expire).

### Zoho Creator workflow crashes

Creator workflows have a record limit. If `zero_attendance_days.csv` grows very large (e.g. lots of zero days across a long school year), the workflow could hit it again. Don't import the big attendance tables into Creator; see [Zoho Creator](Zoho-Creator#why-only-the-zeros-go-to-creator).

### A coordinator didn't get (or shouldn't get) the email

Update the Email List form in Creator by hand.

## Schools to watch

Two schools have more than one site under one school, because they have grades beyond middle school:

- **CCPA** (`232`): one school code for both sites. The middle school (6-8) and high school (9-12) are told apart by **session number**: `232-2627` (6-8, Elementary/Middle dashboard) and `232-2628` (9-12, High School dashboard). If CCPA's session numbers change in a new year, check that the two sites still get separate session numbers.
- **MLA**: the two sites have **different school codes** in Tableau, `152` (TK-5) and `235` (6-8), so they're two rows in `schools.csv`.

If a new school like these shows up, the rule is: every site must end up with its own `session_id`.

## Known open questions

These aren't problems yet, but could become ones:

- **Session numbers across years.** It isn't known whether Tableau reuses a session number at the same school in a later year. If it did, the new year's session would have the same `session_id` as last year's, and Zoho's upsert would overwrite the old session's details. Check this during the [Yearly Rollover](Yearly-Rollover).
- **Tableau refresh time.** Believed to be overnight, not confirmed.
- **Logins from GitHub.** OUSD could block logins from GitHub's servers. If `download-tableau` works on a laptop but not on GitHub, this is the likely cause.

## Handing the system over

When the maintainer changes, the new person needs:

1. **GitHub:** ownership of (or admin rights on) the `SafePassages` GitHub account and the `ExpL-Attendance-Tracker` repo, currently Brandon Miner's. Without admin rights they can't change the Tableau secrets.
2. **Tableau:** the workflow logs in with **Brandon's personal OUSD Tableau account**. The new maintainer needs their own OUSD Tableau login, then:
   - set up the **saved default view** on both dashboards (Elementary/Middle and High Schools) with the current school year and the Safe Passages schools selected, matching what the old account had;
   - replace the `TABLEAU_USERNAME` and `TABLEAU_PASSWORD` repo secrets with theirs;
   - run the workflow by hand and check the results match the previous day's data.
3. **Zoho:** developer access to Zoho Analytics and to the ExpL Attendance Tracker Creator app, from Katie Brym (account owner).
4. **Emails:** update the CC list in the Creator workflow if the CC'd staff change.
5. **Local setup** (only if they'll change code): follow the repo [README](https://github.com/SafePassages/ExpL-Attendance-Tracker#setup).
