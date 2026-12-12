# Junior Data Analyst Interview Preparation (`plp-da-career-pack`)

## Part 1: Five Core Technical Questions & Concise Answers

### 1. When would you choose a `LEFT JOIN` over an `INNER JOIN`, and what happens to unmatched rows?
- **Answer:** I use an `INNER JOIN` when I only want records that exist in **both** tables (e.g., matching facility reports to valid county codes). I choose a `LEFT JOIN` when I must preserve **every row from the primary (left) table** even if no matching record exists in the secondary (right) table—for example, listing all 47 Kenyan counties alongside quarterly stockout alerts so counties with zero stockouts still appear in the report rather than silently disappearing.
- **Unmatched Rows:** In a `LEFT JOIN`, columns coming from the right table evaluate to `NULL` whenever there is no match. When aggregating after a `LEFT JOIN`, I always use `COUNT(right_table.id)` instead of `COUNT(*)` and wrap nullable metrics in `COALESCE(..., 0)` so `NULL` values do not distort sums or averages.

### 2. How do you decide whether to drop, impute, or flag missing data?
- **Answer:** I inspect the **missingness mechanism** and business impact first rather than blindly calling `.dropna()`:
  1. **Drop:** Only when a record lacks a mandatory primary key/foreign key or falls outside the valid observation window (e.g., excluding future-dated `2029-01-01` records in my Capstone), and dropping affects `< 1–2%` of rows without introducing selection bias.
  2. **Impute:** When data is Missing at Random within homogeneous operational strata and dropping would bias subgroup sample sizes. In my Track C Capstone, ~2.5% of `anc4_coverage_pct` and `tracer_commodity_avail_pct` entries were missing, so I imputed them using the **County × KEPH Facility Tier group median** (`groupby(["county_code", "keph_level"]).transform("median")`) to preserve county-tier distributions.
  3. **Flag (Missingness Indicator):** When missingness itself carries operational signal (e.g., a clinic failing to submit a monthly commodity report), I create a binary `is_missing_report` flag so stakeholders can audit reporting compliance directly.

### 3. When is the median a better summary metric than the mean?
- **Answer:** The **median** is superior whenever a distribution is **skewed** or contains **extreme outliers**, because the mean is pulled toward the tail while the median reflects the true 50th-percentile middle observation.
- **Practical Example:** In healthcare and fintech datasets, outpatient visit volumes (`opd_visits`), mobile-money transaction values, and essential medicine stockout days are right-skewed—a few large referral hospitals or severe ASAL supply disruptions pull the mean sharply upward. Reporting the median alongside the interquartile range (IQR) gives stakeholders an accurate picture of a typical facility's experience.

### 4. How do you explain a $p$-value of $0.002$ to a non-technical stakeholder without statistical jargon?
- **Answer:** *"If there were truly no real difference between these two groups—meaning everything we see is just normal random day-to-day fluctuation—we would only see a gap this large about 2 times in 1,000 tries. Because that probability (0.2%) is far below our 5% threshold, we can be confident this gap reflects a real operational pattern rather than random luck, and it is worth acting on."*
- I always pair the $p$-value with **practical magnitude (effect size)**—for instance, noting not just $p < 0.0001$, but that ASAL counties trail Non-ASAL counties by **16.5 percentage points** in immunization coverage—because large datasets can yield tiny $p$-values for trivial differences.

### 5. A key KPI (such as weekly Immunization Coverage or Active Users) suddenly drops 18% this week. How do you investigate?
- **Answer:** I follow a structured **4-step root-cause funnel**:
  1. **Verify Data Pipeline & Reporting Completeness First:** Check if the drop is an instrumentation artifact—late batch syncs from specific counties, schema changes, duplicate/null spikes, or a reporting cutoff shift.
  2. **Slice by Key Segments:** Break the KPI down by geography (`region`, `setting_type`), facility/product tier (`KEPH Level 2 vs. Level 4`), and channel to determine whether the drop is **localized** (e.g., 3 ASAL counties) or **system-wide**.
  3. **Check Operational Drivers & Correlated Metrics:** Inspect upstream bottlenecks—such as essential medicine/vaccine stockout days, system downtime, or staffing changes—over the exact same timestamps.
  4. **Quantify & Recommend Action:** Summarize the confirmed root cause, affected volume, and targeted fix for stakeholders (e.g., emergency KEMSA cold-chain replenishment to the affected counties).

---

## Part 2: Two Behavioural Stories (STAR Format)

### Story 1: Diagnosing & Fixing a Broken Data Ingestion Pipeline Under Deadline Pressure
- **Situation:** During my public health M&E work managing KenyaEMR-to-DWAPI warehouse extracts, quarterly facility indicators failed validation right before a county data-review deadline, threatening to exclude several high-volume clinics from the regional dashboard.
- **Task:** Identify why records were failing ingestion, restore clean data integrity without losing valid patient-aggregate counts, and prevent recurrence.
- **Action:** I audited the staging extract across completeness, uniqueness, and schema consistency, discovering that batch retry loops had created duplicate facility-period keys alongside trailing whitespace and casing drift in facility tier labels. I wrote an automated Python/SQL pre-ingestion cleaning script to deduplicate keys, normalize tier strings, and log every remediated row in an audit table before loading.
- **Result:** Restored 100% of affected facility records within four hours, reduced quarterly reconciliation errors to zero in subsequent reporting cycles, and institutionalized the automated audit log as standard practice for the M&E team.

### Story 2: Translating Complex Clinical & Operational Metrics for Non-Technical Decision-Makers
- **Situation:** County Health Management Team (CHMT) coordinators and clinic administrators needed to decide where to allocate limited essential medicine buffer stocks and Community Health Promoter (CHP) outreach budgets across disparate facilities, but raw spreadsheet dumps caused disagreement over priorities.
- **Task:** Distill multi-year service readiness and immunization data into a clear, actionable decision framework that non-technical stakeholders could act on immediately.
- **Action:** I combined SQL cohort aggregations with statistical correlation analysis (`r = -0.94` between stockout days and immunization coverage) and packaged the findings into a single-page executive summary, a filterable Excel stakeholder workbook (`Priority_Tier` flags), and visual trend charts highlighting the exact Tier-1 deficit counties.
- **Result:** Stakeholders aligned around targeting 60-day tracer buffer stocks and CHP defaulter tracing specifically to the Tier-1 high-stockout facilities, creating a transparent, data-backed resource allocation plan.
