# ADR-002: Model design (tables, relationships, grain)

- **Status:** Accepted
- **Date:** 2026-11-12

## Context

The report must:
- slice by cohort, track and week without accidental joins
- support an as-of-week flag that cannot see later weeks
- tell each learner's week-by-week story
- keep working when a second intake (with overlapping calendar dates) or a third track arrives

The sources come at three grains:
- learner × class day (Zoom, participation)
- learner × week × assessment type (labs, quizzes)
- learner (status)

## Decision: a star schema with two facts at their natural grain

| Table | Type | Grain | Key / notes |
|---|---|---|---|
| **Learner** | Dimension | one row per intake × track × email (140 rows) | `Learner Key` = intake folder \| track \| email. Holds Learner, Email, Track, Cohort, Cohort Start Date, Graduation Status, Certification Status, Outcome. |
| **Date** | Dimension (marked as date table) | calendar day, whole months around the loaded class dates | Year, Month, Year Month, Day of Week, Week Starting, Is Class Day |
| **Program Week** | Dimension | programme week 1..N | `Program Week` (1 = the cohort's first week), Week Label |
| **Engagement** | Fact | **learner × class day** (7,000 rows) | Minutes In Session, Joined Zoom, Attended (>30 min), Participated |
| **Assessment** | Fact | **learner × programme week × type (Lab/Quiz)** (2,800 rows) | Score (0 kept; blank = not handed in), Submitted, Is Zero, Zero Or Missing |
| **As Of Week** | Disconnected selector | week 1..N | No relationship to anything, by design (ADR-001) |
| **Data Health** | Standalone | one row per refresh check | Files per feed, class days per week, unmatched names, etc. (ADR-005) |
| **Key Measures** | Measure home | none | 63 measures in 8 display folders, each with a description |

**Relationships:** all single-direction, many-to-one, active.
- Engagement → Learner and Assessment → Learner (on Learner Key)
- Engagement → Date (Class Date)
- Engagement → Program Week and Assessment → Program Week

Learner, Date and Program Week never filter each other. There are no bidirectional or many-to-many relationships, so no ambiguous filter paths.

## Why this shape

- **Cohort and Track live on Learner, not in their own tables.** Every learner is in exactly one cohort and one track, so a separate table would add a snowflake hop and nothing else. The Cohort › Track › Learner drill-down is a hierarchy on Learner.
- **Program Week is separate from Date.** Week numbers are relative to each cohort's start. Two overlapping cohorts share calendar dates but sit in different programme weeks, so a programme week cannot be an attribute of a date. Both facts carry Program Week, so attendance, participation and scores line up on one shared week axis.
- **Engagement has explicit absence rows.** The fact is built as *every learner × every class day of their cohort and track*, then joined to Zoom and participation. A learner missing from a Zoom file becomes a row with 0 minutes, not a missing row, so attendance rates have the right denominator.
- **Attendance and participation share one fact.** They have the same grain. Keeping them together makes "joined but did not take part" a single-table comparison.
- **Assessment is long, not wide** (one row per week and type). This lets "a bad quiz week" and "vs programme average" be ordinary filters, and lets the flag count zero/missing work up to any week.
- **Outcomes sit on Learner but are fenced off.** Graduation and certification are learner attributes needed for board rates and the back-test. No flag measure references them; only measures labelled BACK-TEST ONLY do.
- **Text surrogate key.** Intake | track | email is readable and unique, and it keeps two cohorts' learners apart even if an email were ever reused. At 140–1,000 learners its storage cost is negligible.
- **The calculated tables do not feed back into the facts.** Date and Program Week are built in the queries from the class-day list. The relationships therefore have no circular dependency, and both tables grow and shrink on refresh.

## Measures

Implicit measures are switched off; every number on the report comes from a named, described measure. Key patterns:

- **Rates divide by the right denominator.**
  - Outcome rates divide by *learners with a recorded outcome*, so an in-progress intake doesn't drag the graduation rate down.
  - Attendance and participation divide by *scheduled learner-days*.
- **As-of measures** remove the Program Week filter, then apply `Program Week <= Selected As-Of Week`.
  - `Selected As-Of Week` uses, in order: the row's week when a visual is split by week, then the slicer, then the latest loaded week.
  - It is always capped at the latest week actually loaded for the learners in view.
- **Learner-level flags** (`At-Risk Flag`, `Risk Level`, `Risk Reason`) return blank on totals. Counts (`Learners At Risk`, `Newly At Risk This Week`) iterate learners.

## Validation performed

- **Row counts and totals** match an independent calculation: 140 learners; 7,000 learner-days; 6,585 attended; 6,037 participations; 30 zeros; 85.0% graduation; 65.7% certification.
- **Referential integrity:** no fact row without a matching learner, date or week; no duplicate Learner Key; no duplicate learner-day.
- **Back-test** (ADR-001) is identical in the model and in the independent calculation.
- **All 63 measures** evaluate without error at total and learner level.

## Consequences

- **A new intake adds rows, not tables or relationships.** Tested: a second intake loaded with no model changes.
- **A third track** is just new values in Learner[Track].
- **Date slicers don't touch scores.** Assessments are weekly, not daily, so the Date table filters attendance and participation but not scores. Cross-feed slicing uses Program Week. This is intentional and noted in the measure descriptions.
- **Mixed-intake views:** the as-of week means "week N of each learner's own cohort". With two intakes in progress, the Monday page should be filtered to one cohort.
