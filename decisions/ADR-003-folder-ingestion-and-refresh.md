# ADR-003: Folder-driven ingestion, cohort derivation and refresh

- **Status:** Accepted
- **Date:** 2026-11-12

## Context

- **The folder structure is the interface.** Each intake arrives as a folder containing one folder per track, each holding four feeds.
- **Names are inconsistent and there is no cohort field.** File, sheet and folder names differ between tracks and contain typos, and the intake folder name is the only clue to which intake a file belongs to (`data_findings.md`, finding 9).
- **Refreshes must survive change.** They must cope with weeks being added or removed and with a new intake folder landing beside the first. A Data Engineering track arrives next quarter.
- **No query editing.** The team is non-technical.

## Decision

**One setting.** A single text parameter, `RootFolder`, points at the folder that *contains* the intake folders. It is the only thing anyone changes, and only if the files move: Home > Transform data > Edit parameters.

**Paths are read, not names.**
- Every `.csv`/`.xlsx` at `RootFolder\<Intake>\<Track folder>\<Feed folder>\...` is read with the folder connector. Anything shallower (the brief PDF, the report's own files) is ignored, and Excel lock files (`~$...`) are skipped.
- **Intake** is the first folder below the root.
- **Track** is the second folder, with the word "Training" removed and CamelCase split: `PowerBI Training` → "Power BI", `Data Engineering Training` → "Data Engineering".
- **Feed** is recognised by keyword in the third folder: zoom/attendance → Zoom; particip → Participation; lab/quiz/assess → Assessment; status → Status. Anything else is listed as "Unrecognised" on the Data Health page.

**Inside the files, match by keyword or position, never exact names.**
- **Zoom:** the class date comes from the file name (`DD-Mon-YYYY`). Column headers are lower-cased and trimmed. Duration is read as whole minutes *or* `h:mm:ss`, with leave-minus-join as a fallback. Host rows and exact duplicate rows are dropped, and minutes are summed per learner per day before the 30-minute rule (ADR-004).
- **Participation:** first sheet, first column = date (text or Excel date), second column = names split on `,` `;` or line breaks.
- **Labs & quizzes:** sheets whose name contains "lab" / "quiz"; email column = header containing "mail"; week columns = headers containing "week" (the number is taken from the header). Built without dropping blanks, so a blank cell stays a "not handed in" row.
- **Status:** first sheet; columns found by "mail", "grad" and "cert". Values standardised to Graduate / Non-Graduate and Certified / Not Certified.

**Learner matching.**
- Email, lower-cased and trimmed, within the same intake and track.
- Participation names are matched to emails using the names seen in Zoom for that intake and track.
- A name shared by two emails is treated as unmatched rather than guessed. Unmatched names are listed on the Data Health page.

**Cohort is derived, not typed.**
- Cohort start = Monday of the intake's first Zoom class date.
- Cohort name = "MMM yyyy intake" (e.g. "Aug 2024 intake"). The folder name is appended only if two intakes start in the same month.

**Programme week** comes from the class date relative to the cohort start, not from the "Week N" folder name. If a file sits in the wrong week folder, the date wins and the disagreement is reported.

**A week has "arrived" when its Zoom files have landed.**
- The class-day list is built from Zoom files only.
- Lab/quiz scores and participation for weeks beyond the last Zoom week are held back, even if the workbook already contains them.
- This keeps every feed on the same week boundary and makes "remove the later weeks" an honest rewind.

## Refresh tests performed

Each test ran on a copy of the folder tree, by repointing `RootFolder`. The real files were not touched.

| Test | Result |
|---|---|
| A. Exact copy of the shipped folders | Identical to the original: 140 learners; flags 7 / 11 / 26 at weeks 4 / 6 / 10 |
| B. Remove Zoom weeks 7–10 in both tracks | Refreshed without error. Latest week 6; 4,200 learner-days; lab/quiz rows for weeks 7–10 held back; date and week tables shrank; slicer capped at week 6. **Flags for weeks 4 and 6 unchanged (7 and 11): no later data leaks into earlier weeks.** Data Health listed the 20 participation days per track with no Zoom file yet. |
| C. Restore weeks 7–10 | Back to baseline exactly |
| D. Add a second intake folder ("Intake Jan 2025": weeks 1–4, no status files yet, plus a third track "Data Engineering Training") | Refreshed with no query changes. "Jan 2025 intake" derived from its dates; "Data Engineering" from its folder; 320 learners across 2 cohorts and 3 tracks. The new intake's 180 learners show "Not yet recorded" and are excluded from outcome rates (graduation stays 85.0%). The new cohort stops at its own week 4. Original intake's figures unchanged. |

Test D exposed a status line that mixed one cohort's latest week with another's latest date. It was fixed and re-tested: it now reports the newest files' own cohort and week.

## What survives the third track and the next intake, and what doesn't

**Keeps working with no changes:**
- **A new intake folder beside the existing one.** It becomes a new cohort automatically, and its in-progress learners are excluded from outcome rates until the status file arrives.
- **A new track folder** named "<Something> Training" with the same four feed folders, Zoom CSVs named `DD-Mon-YYYY.csv`, and the same kinds of columns. Different file names, sheet names, folder spellings or column order within those rules are fine.
- **Either Zoom time format,** blank cells, repeated Zoom joins, extra columns, learners in a different row order.
- **Weekly refresh:** a new Week folder plus updated workbooks.

**Would need attention (each is surfaced on the Data Health page rather than failing silently):**
- **Zoom email column under a different name** (e.g. "User Email"). The track loads no attendance and every learner shows "never seen in Zoom". Fix: one keyword in the Zoom query.
- **Zoom file names that are not dates** (e.g. `Week1_Mon.csv`). The files are ignored and listed as "Zoom file name is not a date".
- **Lab/quiz sheets not named "lab"/"quiz"**, or week headers without the word "week". No scores load for that track, and learners are listed as "missing from labs & quizzes".
- **Participation names that differ from Zoom names** (nicknames, initials). Those entries are listed as unmatched and excluded.
- **The same learner in two tracks of one intake** (for example, a track folder copied from another). The brief rules this out. Each copy still loads as a separate learner, so each track's own figures stay right, but totals across tracks count those people twice. This is detected: the Data Health page lists every shared email under each track as a Warning, and the Monday status line switches to "data warning(s)". The report does not drop either copy, because it cannot tell which enrolment is real. Fix: correct the files.
- **A learner returning in a later intake** appears as a separate learner in each intake. This is intended: each enrolment has its own weeks, flag and outcome.
- **Classes on weekends or holidays.** These work, but the "5 class days expected" check would flag weeks with fewer or more days as warnings.
