# Data findings: Dare Careers, Aug–Oct 2024 intake

**Scope:** the trainers' exports for one intake (5 Aug – 11 Oct 2024), two tracks: Power BI (100 learners) and Cloud (40 learners). That is 100 Zoom files, 2 participation workbooks, 2 labs & quizzes workbooks and 2 status workbooks, all read from the folders as shipped.

**Headline:** the files are cleaner than the brief suggests. Every learner and every class day reconciles. The real dangers to Abena's intervention decision are not typos. They are about what the data *can* tell her: the people who did not graduate never left; one track's attendance carries no information; and the one usable warning sign (a lab or quiz scored 0) is exactly the kind of value a well-meaning "clean-up" would delete.

---

## 1. Reconciliation: every learner and every class day accounted for

### Learners (matched on lower-cased, trimmed email; participation matched on name via Zoom)

| Track | Zoom (distinct emails) | Participation (distinct names matched) | Labs sheet | Quizzes sheet | Status | In all five |
|---|---|---|---|---|---|---|
| Cloud | 40 | 40 | 40 | 40 | 40 | **40** |
| Power BI | 100 | 100 | 100 | 100 | 100 | **100** |
| **Total** | 140 | 140 | 140 | 140 | 140 | **140** |

- No duplicate emails in any file. No blank, mis-cased or padded emails or names.
- Each email has exactly one name in Zoom and each name exactly one email, so name-based participation matching is unambiguous: **6,037 of 6,037** participation entries matched a learner (1,784 Cloud, 4,253 Power BI).
- No learner is in both tracks.

### Class days

| Track | Zoom files | Week folders | Files per week folder | Participation rows | Dates in both | Range |
|---|---|---|---|---|---|---|
| Cloud | 50 | 10 | 5 each | 50 | 50 | Mon 5 Aug – Fri 11 Oct 2024 |
| Power BI | 50 | 10 | 5 each | 50 | 50 | Mon 5 Aug – Fri 11 Oct 2024 |

- All 50 weekdays in the range are present in both feeds for both tracks: no gaps, no weekends, no duplicate days.
- Every file sits in the week folder its date implies (Week 1 = 5–9 Aug ... Week 10 = 7–11 Oct).
- Every Zoom file lists every learner of its track (40 rows Cloud, 100 rows Power BI, 7,000 learner-days in total). Absence therefore shows only as short time in the session, never as a missing row.
- Outcomes: 119 graduates (85.0%), of whom 92 certified (65.7% of all learners). 21 non-graduates (15.0%), none certified. No "non-graduate but certified" contradictions.

---

## 2. Problems found, ranked by danger to the intervention decision

### 1. The learners who did not graduate never dropped out (highest danger)
All 21 non-graduates appear in every one of the 50 Zoom files and in the participation records through week 10, at the same rates as graduates:

| | Attendance (>30 min) | Participation | Avg lab | Avg quiz |
|---|---|---|---|---|
| Cloud graduates | 79% | 89% | 51.5 | 53.1 |
| Cloud non-graduates | 81% | 90% | 48.4 | 51.3 |
| Power BI graduates | 100% | 85% | 49.8 | 50.5 |
| Power BI non-graduates | 100% | 88% | 49.4 | 54.4 |

**Effect on the flag:** a "who is disengaging" flag, based on falling attendance or vanishing from class, would catch none of them. There is no dropout to detect, only an end-of-programme outcome. **Decision:** "at risk" means *at risk of not graduating* (see ADR-001).

### 2. Power BI Zoom attendance carries no information
All 5,000 Power BI Zoom rows show the learner present for 90–120 minutes, every learner, every day. That makes 100% attendance. All 50 files are exactly 7,773 bytes. It looks like a scheduled-attendee or roster export rather than a real participant report.

**Effect on the flag:** attendance cannot raise a flag for 100 of the 140 learners (71%). An attendance-led flag would look like it "works" on Cloud and silently never fire on Power BI. **Not fixable from the data.** Attendance is still reported faithfully, but it plays no part in the call decision. **Action for Dare Careers:** ask the Power BI trainer to export Zoom's *participant* report (actual join and leave times).

### 3. Overall, engagement barely separates graduates from non-graduates
- **Scores:** for average score to date at weeks 3, 4, 5 and 10, the chance that a random non-graduate scores below a random graduate is 0.39, 0.46, 0.54 and 0.47. A coin flip is 0.50.
- **Attendance and participation:** these are near-identical between the groups (finding 1).

**Effect on the flag:** this sets a hard ceiling. Any honest flag built on these exports will miss most non-graduates, and the memo says so.

### 4. Zero scores are the one usable signal, and they look like errors
There are 30 scores of exactly 0 (out of 2,800). A 0 often sits next to a high partner score (lab 0 and quiz 99 in the same week), which reads as work not handed in, not work marked zero.
- **Non-graduates:** 10 zeros out of 210 scores (4.8%).
- **Graduates:** 20 zeros out of 1,190 scores (1.7%).

**Effect on the flag:** a zero is about 3 times as common among non-graduates, and it is the basis of the flag (ADR-001). Treating zeros as blanks, or dropping them as outliers, would remove the best predictor in the data. **Decision:** zeros are kept as real values, and a blank cell (none in this intake) is treated the same as a zero: no work recorded.

### 5. The two tracks export Zoom time in different formats
- **Cloud:** 24-hour join/leave (`18:09`) and duration in whole minutes (`66`).
- **Power BI:** 12-hour join/leave (`06:02 PM`) and duration as `h:mm:ss` (`1:46:00`).

**Effect on the flag:** read with one format, `1:46:00` becomes 1 minute or an error, and every Power BI learner fails the 30-minute rule. Alternatively, `66` is mis-read as a time. Either way, attendance is silently wrong for a whole track. **Handled:** both formats are parsed, with leave-minus-join as a fallback. The parsed minutes agree with leave-minus-join on all 7,000 rows.

### 6. The 30-minute rule boundary decides 19 learner-days
Cloud has 415 sessions of 30 minutes or less (20.8% of Cloud learner-days), including 116 of 10 minutes or less. 19 sessions are *exactly* 30 minutes.

**Effect on the flag:** using "30 or more" instead of "more than 30" would mark 19 extra days as attended. **Decision:** the brief says *more than 30*, so exactly 30 counts as not attended, everywhere. Minutes from repeated joins on the same day are added up *before* the rule is applied. There are none in this intake, but Zoom produces them routinely.

### 7. In Cloud, participation and attendance disagree
- **Participation without attendance:** 373 of the 415 short (30 minutes or less) Cloud sessions still have participation recorded, 104 of them under 10 minutes.
- **Attendance without participation:** 174 attended sessions have no participation recorded.

**Effect on the flag:** "fixing" either feed to match the other would invent or erase engagement. **Decision:** not an error. A participation activity can be completed in a short session, and a learner can sit through class without contributing. The two are reported side by side and neither overrides the other.

### 8. Participation identifies learners by name only
Today every name matches exactly one Zoom name. A future misspelling ("Jon" for "John"), or two learners with the same name in one track, would silently drop or misattribute participation.

**Effect on the flag:** small today, as participation is not in the call rule, but it would corrupt the participation figures the board sees. **Handled:** names are matched within the same intake and track, using names learned from Zoom. Ambiguous or unmatched names are listed on the report's Data Health page, never guessed.

### 9. Folder, file and sheet names are inconsistent, and there is no cohort field
- **Names differ between tracks:** `labs_and_quizzes.xlsx` vs `Labs & Quizes.xlsx`; `participation.xlsx` vs `Participation records.xlsx`; `participant_status.xlsx` vs `Status of Participanat.xlsx`; sheet `Participation` vs `Sheet1`. The feed folder is spelled `Labs & Quizes`.
- **No cohort field:** the intake folder is simply `Data`.

**Effect on the flag:** none, provided ingestion does not depend on exact names. Hard-coding them would break on the next export. **Handled:**
- **Feeds** are recognised by folder keyword (zoom/attendance, particip, lab/quiz, status).
- **Sheets** are recognised by name (lab, quiz) or position.
- **Columns** are recognised by keyword (mail, grad, cert, week).
- **Cohort** is derived from the intake folder's first class date ("Aug 2024 intake").
- **Track** is derived from the track folder name ("PowerBI Training" becomes "Power BI").

### Looks wrong, but isn't (no action taken)
- **Power BI Labs and Quizzes sheets list learners in different orders.** Harmless when joined by email; it would only matter if someone matched rows by position.
- **The tracks use different email styles** (`first.last@msc.com` vs `firstlast@example.com`). Each email is consistent within its track.
- **The 7,773-byte identical file sizes** are a symptom of finding 2, not a separate fault.
- **Every Zoom file lists every learner,** even on days some Cloud learners stayed only a few minutes. This is how the export was taken, and it is why absence must be judged on minutes, not on presence.

---

## 3. What this means for the at-risk flag

1. Define risk as *not graduating*, not as disappearing (finding 1).
2. Do not lean on attendance: it is uninformative for Power BI (finding 2) and does not separate outcomes for Cloud (finding 1).
3. Build on missing work, meaning a lab or quiz scored 0 or not handed in (finding 4). It is about 3 times more common among non-graduates and is available every week.
4. Expect a weak flag: about 4 in 10 calls right from week 5, against 1.5 in 10 at random, while still missing most non-graduates (finding 3). The back-test is in `decisions/ADR-001-at-risk-definition.md`.
