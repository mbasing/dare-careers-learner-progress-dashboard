# ADR-005: Improvement beyond the brief: a Data Health page that checks each refresh

- **Status:** Accepted and implemented
- **Date:** 2026-11-12

## Context

Abena's team will refresh the report themselves every Monday, with no analyst on hand. The flag (ADR-001) is driven by missing work, so it is only as good as the files that landed:
- **A missing Zoom file** silently shortens a week.
- **A participation sheet that was not updated** makes everyone look like they did not take part.
- **A misspelled name** drops a learner's participation.
- **A labs workbook left unsaved** turns a whole class into "not handed in" and floods the call list with false alarms.

Today the team would find out from a trainer's hallway comment, the very problem the report exists to solve.

## Decision

Add a **Data Health** table and page, rebuilt on every refresh, plus a one-line status shown at the top of the Monday Briefing:

> "Data OK: newest class files dated 11 Oct 2024 (Aug 2024 intake, week 10)", or "N data warning(s) - check Data Health before acting on this week's flags".

**Checks, per intake and track:**

| Check | Severity |
|---|---|
| Files loaded per feed (Zoom, Participation, Assessment, Status, Unrecognised) | Info (Warning if Unrecognised) |
| Zoom class-day files found per week (5 expected) | OK / Warning |
| Participation name not matched to a learner | Warning |
| Class day with no participation record | Warning |
| Participation day with no Zoom file (not counted yet) | Info |
| Learner never seen in Zoom; learner missing from labs & quizzes | Warning |
| Learner in more than one track in the same intake (the brief allows one): one row per email per track, naming the other track | Warning || Learners without a graduation status yet | Info |
| Duplicate lab/quiz rows; more than one Zoom file for a day | Warning |
| Zoom file name is not a date; week folder disagrees with file date | Warning |
| Zoom rows with unreadable duration | Warning |
| Sessions of 30 min or less, and of exactly 30 min | Info |

The page also carries plain-language instructions for the weekly refresh, adding a new intake, repointing the folder if the files move, and what each common warning means.

## Why this is worth it to Abena

- **It protects the decision she pays for.** One check stops a bad file from turning into 30 wasted trainer afternoons, which is the exact cost she said she cannot afford.
- **It removes the stitching week.** Her team no longer cross-checks spreadsheets by hand to see whether everything arrived. The report does it in the same refresh and names the file, learner or date to fix.
- **It makes the system maintainable without us.** When the Data Engineering track or a differently-named export arrives, problems surface as named warnings, not as quietly wrong numbers (ADR-003).

## Evidence

- On the shipped data: 0 warnings; Info rows confirm 415 short and 19 exactly-30-minute Cloud sessions.
- With weeks 7–10 removed: the 20 participation days per track that had no Zoom file yet were listed as Info, and the status line moved to week 6.
- With a second intake added: its missing status files were listed as Info, and the status line named the new cohort and its week.
- With a copy of the Power BI track added as a third "Data Training" track in the same intake: 200 Warnings (each of the 100 shared emails, once under each track, e.g. "aaronhayes@example.com - also in Power BI"), and the status line read "200 data warning(s) - check Data Health before acting on this week's flags". With the copy removed: back to 0 warnings and 140 learners.

## Consequences

- Adds one table (about 30 rows per intake) and one page. Refresh time impact is negligible.
- The "5 class days expected" check assumes Monday–Friday teaching. A public holiday week shows as a Warning that the team can recognise and ignore.
