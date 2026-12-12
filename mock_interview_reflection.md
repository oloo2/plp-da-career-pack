# Mock Interview Reflection (`plp-da-career-pack`)

## Session Details
- **Candidate:** Fredrick Oloo Otieno (Oloo Otieno)
- **Interviewer (Peer / Mentor):** *[Enter Peer/Mentor Name — e.g., PLP Cohort Peer / Clinical M&E Mentor]*
- **Date & Duration:** December 12, 2026 — 20 minutes (12 min technical & SQL/Python walkthrough + 8 min STAR behavioural Q&A)
- **Focus Areas Covered:** `LEFT JOIN` vs. `INNER JOIN`, missing-data imputation trade-offs, explaining $p$-values and correlation ($r = -0.94$) to non-technical stakeholders, and walking through `src/cleaning.py` + `sql/queries.sql`.

## What Went Well
1. **Structured Root-Cause Framing:** When asked how I would investigate a sudden 18% drop in a KPI, starting with *data-pipeline completeness checks* before jumping to business hypotheses resonated strongly with the interviewer and mirrored real-world analytics workflows.
2. **Connecting Metrics to Real Decisions:** Framing my Track C Capstone around a concrete decision (*allocating 60-day KEMSA buffer stocks and CHP stipends across 8 Tier-1 ASAL deficit counties*) kept my answers executive-focused rather than overly academic.
3. **Clear SQL & Python Code Explanation:** Walking through how `clean_health_indicators()` returns `(clean_df, cleaning_log)` and how `GROUP BY ... HAVING` isolates deficit counties was concise and easy to follow.

## What I Will Improve
1. **Tightening Initial Answers to 60–90 Seconds:** On the missing-data question, I spent ~2.5 minutes covering all six data quality dimensions before answering directly. I need to lead with a 2-sentence headline answer first, then offer to dive deeper if asked.
2. **Separating Statistical Significance from Practical Impact Earlier:** When explaining hypothesis test results, I should state the **real-world gap in percentage points** first (`+16.5 pp gap`) before citing the test statistic (`Welch's t, p < 0.0001`).
3. **Writing SQL Window Functions Out Loud Smoothly:** Narrating `PARTITION BY` vs. `ORDER BY` inside `RANK()` and `LAG()` while screen-sharing can be even sharper with deliberate pausing between CTE steps.

## Concrete Practice Plan (Next 14 Days)
1. **Daily 15-Minute SQL Whiteboard Drill (Days 1–7):** Complete 2 timed SQL problems daily (StrataScratch / LeetCode SQL 50) focusing on `LEFT JOIN` + `COALESCE`, `HAVING`, and `RANK()`/`LAG()` window functions while explaining my logic aloud.
2. **60-Second Headline Rule Practice (Days 4–10):** Record 3-minute voice/video answers to all 5 questions in `interview_prep.md`, verifying that every answer delivers the core takeaway within the first 30 seconds.
3. **Second 20-Minute Peer Mock Session (Day 12):** Run a follow-up live screen-share mock interview focused specifically on live SQL coding and a 3-minute code walkthrough of `notebooks/03_analysis.ipynb`.
