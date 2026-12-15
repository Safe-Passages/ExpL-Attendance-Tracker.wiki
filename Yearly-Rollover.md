# Yearly Rollover

Checklist for switching the system to a new school year. The pipeline has no school-year logic of its own, so these steps are done by hand.

## 1. Tableau: change the saved default views

On the Tableau account the workflow uses (see [Tableau](Tableau#the-saved-default-view-important)):

- [ ] Open the **Elementary/Middle** Daily Attendance dashboard, select the new school year and the Safe Passages schools, and save it as the default view.
- [ ] Do the same on the **High Schools** dashboard.

Wait until the new year has some attendance entered (remember the 2-3 week lag), or the downloads may be empty.

## 2. Run the pipeline and add the new sessions

- [ ] Run the workflow by hand (Actions -> ETL -> "Run workflow").
- [ ] Expect it to stop at `generate-session-uid` and list the new sessions (and any new schools). This is normal for a new year.
- [ ] Add a row to `generate-session-uid/input/session_types.csv` for each new session, choosing `after_school` or `before_school`. Use `note` and `human_check` to record how you decided.
- [ ] Add a row to `schools.csv` for any new school.
- [ ] Check **CCPA** still has separate session numbers for its 6-8 and 9-12 sites, and **MLA** still has separate school codes (see [Runbook](Runbook#schools-to-watch)).
- [ ] Commit, merge into the SafePassages repo, and run the workflow again until it succeeds.

## 3. Check session IDs didn't collide with last year

- [ ] Compare the new year's `session_id`s with last year's in Zoho's sessions table. If any new session has the **same `session_id`** as a session from a past year, stop: Zoho's upsert will overwrite last year's session details with this year's. Raise this before going further (the likely fix is adding the year to `session_id`, a code change).

## 4. Zoho

- [ ] Zoho Analytics: confirm the 9am import picked up the new year's rows. Old years stay in Zoho (the import never deletes). Check the dashboard filters show the year you want.
- [ ] Zoho Creator: update the **Email List** form with this year's site coordinators.
- [ ] After the first Monday, confirm the zero-attendance emails went to the right people.
