# ADR-004: Attendance, score and participation rules

- **Status:** Accepted
- **Date:** 2026-11-12

## Context

The brief sets one hard rule: a learner has "attended" only if they spent **more than 30 minutes** in the Zoom session, applied everywhere attendance shows up. The data also raises judgement calls the brief does not settle (`data_findings.md`, findings 4–7):
- zero scores
- two duration formats
- participation recorded for short sessions
- Power BI attendance that is always 100%

## Decisions

1. **Attended = total minutes that day > 30.**
   - Minutes from repeated joins on the same day are summed first: Zoom writes one row per join, and a learner who drops and rejoins has really been there for the total.
   - **Exactly 30 minutes is not attended**: 19 Cloud sessions in this intake.
   - A learner missing from a day's Zoom file has 0 minutes.
   - The rule is computed once, in the Engagement table (`Attended` = 1/0). Every attendance figure on every page uses that column, so the rule cannot be applied differently in different places.

2. **Durations are parsed from both export styles.** Whole minutes (Cloud) or `h:mm:ss` (Power BI), falling back to leave minus join. All 7,000 parsed durations agree with leave minus join in this intake. A duration that cannot be read counts as 0 minutes and is listed on the Data Health page.

3. **A score of 0 is a real score.**
   - It is not cleaned, not treated as blank, and not excluded from averages.
   - A **blank** score, for a week whose Zoom files have arrived, means **not handed in**. It is excluded from averages, but counts the same as a 0 for the at-risk flag (ADR-001).
   - **Rejected alternative:** treating 0 as "missing" and excluding it. That would raise averages slightly and delete the strongest warning sign in the data.

4. **Participation is independent of attendance.**
   - A learner can be credited with participation on a day they stayed 30 minutes or less, and vice versa. 373 and 174 such days in Cloud.
   - **Rejected alternatives:** forcing participation to require attendance, or treating participation as proof of attendance. Each would rewrite one trainer's record to match another's, with no evidence of which is wrong.

5. **Power BI attendance is reported as recorded, but not used to decide calls.**
   - It shows 100% for every learner, which is accurate to the export but uninformative.
   - Attendance appears in the "Watch" level (useful for Cloud), never in the "At risk / call" rule.
   - **Rejected alternative:** dropping Power BI attendance from the report. The board would then see no attendance figure for 71% of learners, and the real issue (the export type) would be hidden rather than fixed.

6. **Outcome rates exclude learners without a recorded outcome.** Graduation, certification and non-graduation rates use *learners with a recorded outcome* as the denominator. An intake still in progress therefore doesn't show as 0% graduation.

## Consequences

- Attendance figures are consistent across all pages: 79.3% Cloud, 100% Power BI, 94.1% overall.
- If the Power BI trainer switches to Zoom's participant report, the new files load unchanged. Attendance then becomes meaningful for that track, and the Watch level starts working for it with no rebuild.
- Trainers must leave a cell **blank** when work isn't handed in, rather than typing 0 or a note. Both count the same for the flag. A note such as "absent" is read as blank, which is also safe.
