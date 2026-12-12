# LinkedIn Capstone Post Draft (Copy & Paste + Attach `capstone_linkedin_chart.png`)

## Suggested LinkedIn Headline
`Junior Data Analyst | Palliative Care Specialist | Python • SQL • Looker Studio • Health Informatics`

## Capstone Showcase Post (Copy & Paste to LinkedIn)
Over the past few weeks in the Power Learn Project (PLP Academy) Data Analytics program, I built an end-to-end public health analytics capstone examining a critical question for Kenya's primary healthcare system:

**Why do Arid and Semi-Arid Land (ASAL) counties trail Non-ASAL counties by 16.5 percentage points in Full Immunization Coverage?**

Using Python (`pandas`, `SciPy`, `Matplotlib/Seaborn`) and SQLite/SQL (`CTEs`, `JOINs`, `HAVING`, `RANK`, `LAG`), I audited and analyzed **5,640 quarterly facility-cluster records** across **all 47 Kenyan counties (`2024–2026`)**:

- **Six-Dimension Data Quality Pipeline:** Built a reusable Python cleaning module (`src/cleaning.py`) that audited and logged 383 completeness, duplicate, validity (`>100%` rates), accuracy (`<0` stockouts), consistency, and timeliness anomalies before loading clean normalized tables into SQLite.
- **Supply Chain Reliability Is the #1 Bottleneck:** County mean essential medicine stockout days strongly and negatively correlate with full immunization coverage (**$r = -0.94$, $p < 0.0001$**).
- **Targeted Action Over Blanket Spending:** Using SQL `GROUP BY ... HAVING`, I isolated **8 Tier-1 Priority Counties** (`<80%` immunization and `>=12` stockout days/quarter). Stabilizing 60-day tracer buffer stocks in KEPH Level 2–3 clinics alongside Community Health Promoter (CHP) defaulter tracing is projected to lift coverage by **+8–12 percentage points** (+45,000 infants annually).

Explore the full reproducible repository, SQL queries, Jupyter notebooks, executive summary, and visual report on GitHub:
https://github.com/oloo2/plp-capstone-c-oloo-otieno

#DataAnalytics #PublicHealth #Python #SQL #KenyaHealth #HealthInformatics #PowerLearnProject #DataScience
