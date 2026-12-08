# Data Analytics Interview Preparation

## Part 1: Five Technical Questions

### 1. Explain a `LEFT JOIN` and when you would use it over an `INNER JOIN`.
A `LEFT JOIN` returns **all rows from the left (primary) table** and the matching rows from the right (lookup) table; where there is no match, columns from the right table contain `NULL`. An `INNER JOIN` returns **only rows with matching keys in both tables**.
* **When to use `LEFT JOIN`:** When you must preserve every record in your base table—such as keeping all 5,200 facility records when joining county metadata or all registered users when checking purchase activity—so unmatched records are not silently dropped during analysis.

### 2. How do you handle missing data in a dataset?
1. **Inspect before acting:** Check missingness counts, percentages, data types, and whether values are Missing Completely at Random (MCAR), Missing at Random (MAR), or Missing Not at Random (MNAR).
2. **Choose the right treatment:**
   * **Drop** rows/columns only when missingness is tiny or a required primary key/identifier is missing and cannot be recovered.
   * **Impute** using the **median** for skewed numeric distributions (like stockout days or revenue), the **mean** for roughly symmetric numeric variables without strong outliers, or the **mode / `"Unknown"`** for categorical fields.
   * **Flag or preserve:** Add a missingness indicator when "missing" itself carries operational meaning, and document every rule in a reproducible cleaning script (`src/cleaning.py`).

### 3. Mean versus median: when do you prefer each?
* **Mean** is the arithmetic average of all values. It uses every observation and works well for symmetric distributions without extreme outliers, or when computing weighted/rate averages (like mean coverage rate).
* **Median** is the middle value when data is sorted. It is **resistant to outliers and skew**, making it the better summary of a "typical" case for skewed metrics such as transaction amounts, visit spikes, or stockout durations.

### 4. What does a p-value mean (and what does it *not* mean)?
Under a null hypothesis (for example, "there is no difference between Variant A and Variant B"), the **p-value** is the probability of observing a test statistic at least as extreme as the one calculated **assuming the null hypothesis is true**.
* A small p-value (commonly `< 0.05`) suggests the observed difference is unlikely to be pure random noise under the null model, giving evidence to reject the null hypothesis.
* **What it does NOT mean:** It is **not** the probability that the null hypothesis is true, and statistical significance (`p < 0.05`) does **not** automatically mean **practical or business significance**—always check effect size and sample context.

### 5. How would you investigate a sudden drop in sales?
1. **Validate data integrity first:** Check tracking pipelines, ingestion logs, duplicate/missing records, timezone/date filters, and payment or checkout errors to rule out a reporting bug.
2. **Segment the drop:** Break performance down by time (exact hour/day), region/channel, product/category, customer cohort, and device/platform to see if the drop is isolated or broad.
3. **Check external & operational drivers:** Look for promotions ending, pricing/UX changes, stockouts/fulfilment delays, competitor actions, or seasonality/holidays.
4. **Form hypotheses & recommend action:** Quantify the revenue/volume gap per segment, test suspected causes against historical baselines, and share clear next steps with product/operations stakeholders.

---

## Part 2: Behavioural Questions (STAR Method)

### STAR Story 1: Turning Messy Data into Reliable Insights Under Constraints
* **Situation:** While building my capstone analytics pipeline on a 5,200-row public health dataset, raw records contained inconsistent formatting, potential duplicates, and multi-table relationships that could distort coverage and stockout metrics.
* **Task:** My goal was to create a clean, reproducible dataset and SQLite database so downstream queries, Excel summaries, and Looker Studio charts reported accurate, trustworthy numbers.
* **Action:** I built a modular Python cleaning pipeline (`src/cleaning.py` and `01_cleaning.ipynb`) to standardize fields, remove duplicates, validate data types, persist clean tables into `data/capstone_health.db`, and verify rate aggregations (using averages rather than summing percentages) before building dashboards.
* **Result:** The pipeline produced a consistent, repeatable analytical foundation across SQL queries, an interactive Looker Studio report, and a filterable Excel summary for stakeholders.

### STAR Story 2: Communicating Findings Clearly to Non-Technical Stakeholders
* **Situation:** Stakeholders and reviewers often need quick answers on performance gaps and operational priorities without reading Python code or raw SQL outputs.
* **Task:** I needed to translate technical analytical outputs from notebooks and SQL queries into clear, actionable summaries that non-technical readers could filter and explore easily.
* **Action:** I structured a multi-tab Excel workbook (`stakeholder_summary.xlsx`) with clear column names, benchmark comparisons, and filterable views alongside a visual dashboard and presentation deck, highlighting priority areas where coverage lagged or supply disruptions were highest.
* **Result:** Non-technical reviewers could filter by county, region, and indicator in seconds and immediately spot priority gaps without needing technical setup.
