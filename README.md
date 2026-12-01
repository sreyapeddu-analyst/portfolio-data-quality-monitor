# Portfolio Data Quality Monitor
**Data Analyst Portfolio Project | BlackRock / Aladdin-Aligned | Python • SQL • Tableau / Excel**

## Overview
Monitors securities, issuer, and holdings data quality — validating portfolio data against internal records and external reference sources, tracking exceptions to resolution, and reporting completeness by asset class. Mirrors securities data quality operations on the Aladdin platform at BlackRock.

## Business Problem
Portfolio and risk reporting is only as good as security master data. Missing prices, stale identifiers, and mismatched issuer data create downstream breaks. Operations teams handling **~30–40 exceptions per week** need a repeatable monitor, not ad-hoc spreadsheet checks.

## Tools
Python (pandas) for automated daily checks, SQL for completeness / validation queries, Excel & Tableau reporting (specs), data profiling & governance documentation.

## How It Works
1. Load `data/securities_sample.csv` (synthetic holdings/security master extract)
2. Run checks: completeness (price, identifier, asset class), validity (price > 0, date freshness), cross-source match, duplicate security IDs
3. Write exception queue with severity + owner, track resolution turnaround
4. Weekly Tableau/Excel view: exception volume, turnaround, completeness by asset class (Fixed Income / Equity / Derivatives)

## Exception Workflow (30–40 / week pattern)
Intake (daily checks) → Triage (source-data vs modelling gap vs platform config) → Resolve / escalate to vendor or platform team → Close with root-cause code → Weekly trend review. Root-cause codes in `docs/exception_workflow.md`.

## SQL & Python Highlights
- `sql/01_completeness_checks.sql` — completeness % by asset class / field
- `sql/02_stale_price_check.sql` — prices not updated in >3 days
- `sql/03_cross_source_mismatch.sql` — internal vs reference price/identifier mismatches
- `python/validate_securities.py` — full validation suite → `outputs/exceptions.csv`
- `python/automate_daily_checks.py` — scheduled-style daily check + vendor format standardisation
- `python/exception_tracker.py` — turnaround & volume summary by asset class

## Reporting Spec
`reporting/reporting_spec.md`: Tableau — exception trend, completeness heatmap, turnaround box plot; Excel — weekly ops pack with exception queue, aging, SLA.

## Results / Insights (synthetic, illustrative)
Exceptions concentrate in derivatives identifiers and stale fixed-income prices — two different owners (platform config vs vendor feed), so a single 'data quality' average hides the fix. Tracking by root-cause code turns a weekly queue into a prevention backlog.

## How to Run
```bash
pip install -r requirements.txt
python python/validate_securities.py
python python/exception_tracker.py
```

## Skills Demonstrated
Python automation • SQL validation & completeness checks • Data quality monitoring, profiling & governance • Securities / portfolio / Aladdin domain • Exception & reconciliation workflows • Tableau & Excel reporting • Data integrity operations • Stakeholder coordination

---
*Author: Sreya Peddu — Senior Data Analyst | linkedin.com/in/sreyapeddu. All securities/holdings are synthetic — no real portfolio data.*
