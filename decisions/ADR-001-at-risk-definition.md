# ADR-001: At-risk definition

- **Status:** Accepted
- **Date:** 2026-11-12
- **Decides:** what "at risk" means, when to act on it, and how far to trust it

## Context

Abena wants to know each Monday who needs a call that week, and she prefers 10 right flags to 40 noisy ones. Every flag costs a trainer an afternoon.

The exports record only graduation and certification; there is no dropout record. In this intake the 21 non-graduates **never left**: they attended and participated to week 10 at the same rates as graduates (`data_findings.md`, finding 1). Power BI attendance is 100% for everyone and carries no information (finding 2).

The constraint: the flag for week *N* may use only data known by the end of week *N*, and never the final outcome.

## Decision

**"Dropping out" means not graduating.** That is the only outcome recorded, and here non-graduation did not show up as leaving.

**At risk (call this week):** the learner has **at least one lab or quiz scored 0 or not handed in, in weeks 1 to N.**
- Once raised, the flag stays on: the evidence does not disappear, and the call list shows who is *newly* at risk each week.
- **Act from the end of week 5,** i.e. the Monday of week 6. Flags raised in weeks 1–4 are shown, but the back-test gives no reason to spend calls on them.

**Watch (no call):** 2-week average score below 30, **or** attendance under 40% of classes over the last 2 weeks. Watch is shown for context only and does not count as a call.

**How it is implemented:**
- The as-of week is chosen with a slicer that has no relationship to the data.
- Every flag measure filters to `Program Week <= as-of week`.
- When a visual is split by week (Learner Story), each row uses its own week.
- The as-of week is capped at the latest week whose Zoom files have arrived.
- Graduation status appears only in back-test measures, which are labelled "BACK-TEST ONLY" and are never inputs to the flag.

**Why this rule:**
- A zero next to a normal partner score reads as work not handed in, which is concrete and fixable on a call.
- It is about 3 times as common among non-graduates (4.8% of their scores, against 1.7% for graduates).
- It is available every week for both tracks.
- It does not depend on Power BI attendance.

## Back-test against this intake (all 140 learners; 21 non-graduates; random calling would be right 15% of the time)

| End of week | Flagged | Of whom did not graduate (right calls) | False alarms | Non-graduates missed | Hit rate | 95% range of hit rate | Chance of doing this well by luck |
|---|---|---|---|---|---|---|---|
| 1 | 2 | 0 | 2 | 21 | 0% | | |
| 2 | 3 | 0 | 3 | 21 | 0% | | |
| 3 | 5 | 0 | 5 | 21 | 0% | | |
| 4 | 7 | 1 | 6 | 20 | 14% | 3–51% | 68% |
| **5 (first action week)** | **10** | **4** | **6** | **17** | **40%** | **17–69%** | **5%** |
| 6 | 11 | 5 | 6 | 16 | 45% | 21–72% | 1.6% |
| 7 | 17 | 8 | 9 | 13 | 47% | 26–69% | 0.2% |
| 8 | 19 | 8 | 11 | 13 | 42% | 23–64% | 0.4% |
| 9 | 23 | 9 | 14 | 12 | 39% | 22–59% | 0.4% |
| 10 | 26 | 9 | 17 | 12 | 35% | 19–54% | 1.1% |

**For the week we would first act on (end of week 5):** the flag raises **10** learners. **4** of them did not graduate and 6 did. It **misses 17 of the 21** non-graduates.

New calls after that are 1 (week 6), 6 (week 7), 2, 4 and 3 a week: manageable trainer time.

These figures are reproduced inside the report (Flag Back-test page) and matched an independent calculation exactly.

## How far to trust it

- **It is a weak flag, and it should be presented as one.**
  - **Better than random:** from week 5 about 4 in 10 calls reach someone who would not have graduated, against 1.5 in 10 at random.
  - **But it misses most of them:** by week 10 it has still found fewer than half (9 of 21).
- **Small numbers:** with 10–17 flagged learners, the true hit rate could plausibly be anywhere from about 1 in 5 to 7 in 10.
- **Chosen with hindsight:** about a dozen candidate rules were tried on this same intake before choosing this one. The "chance of doing this well by luck" figures are therefore optimistic.
- **Re-check after the next intake** using the Flag Back-test page, which updates itself when that intake's outcomes arrive.

**Cost if wrong:**
- **False alarms:** about 6 of 10 calls at week 5 reach someone who would have been fine; 17 wasted afternoons over the whole course.
- **Misses:** most non-graduates will not be flagged. The flag adds to trainers' judgement; it does not replace it.

## Alternatives considered (same back-test, same intake)

| Rule | End of week 5: flagged / did not graduate | Why rejected |
|---|---|---|
| Average score to date < 40 | 21 / 2 (10%) | Worse than random. Low scorers mostly graduated. |
| Average score to date < 45 | 37 / 6 (16%) | No better than random, and 37 calls. |
| 2-week average score < 35 | 19 / 7 (37%) | Looked good at week 5, but week 6 gave 18 / 2 (11%). Unstable week to week, so trainers would see a different list every Monday. Kept, at a stricter < 30, as "Watch". |
| Both lab and quiz < 40 in the same week | 24 / 5 (21%) | Barely above random. Too many calls. |
| Attendance to date < 70% | 6 / 1 | Can never fire for Power BI (finding 2). Cloud-only and tiny. |
| Attendance < 60% over the last 2 weeks | 0 / 0 | Same problem. Kept, at < 40%, as "Watch" for Cloud. |
| Participation to date < 80% | 15 / 2 (13%) | No better than random. |
| Zero/missing **or** 2-week average < 35 **or** low attendance | 25 / 7 (28%) | Finds 3 more non-graduates for 15 more calls. Fails "10 right flags beat 40 noisy ones". |

## Consequences

- The Monday list is short, about 10–20 learners in the second half of the course, and every name comes with a concrete reason ("1 lab/quiz scored 0, latest: week 5").
- The rule needs labs/quizzes to be entered weekly. If a trainer leaves a whole week blank, every learner in it becomes "not handed in" at once. The Data Health page and the size of the list make that obvious, but trainers must know a blank means "not handed in".
- **Next intake:** the rule and back-test carry over unchanged, and the next intake's outcomes become a second, honest test.
- **Data Engineering track:** the rule carries over if that track exports weekly labs/quizzes like the others.
