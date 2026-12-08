# Port Authority of NY & NJ Transportation Analytics

**Biraj Malepati — M.S. in Business Analytics, University of New Haven**

Transportation analytics capstone (BANL-6900-01, Group 4) for the Port Authority of New York & New Jersey.

## Team

Group 4 — Smriti, Ranjan, Vishnu, Biraj Malepati, Sanju (University of New Haven).

**Biraj Malepati's contributions:** In PPR1, Biraj cleaned and analyzed the Bus ridership dataset. In PPR2, Biraj researched industry adoption / algorithm justification (Section 9).

## Reports

- [Project Progress Report 1 (PPR1) — Oct 16, 2026](reports/BANL_6900_01_Group4_PPR1.pdf)
- [Project Progress Report 2 (PPR2) — Nov 6, 2026](reports/PPR2_Final_Report.pdf)

## Project Progress Report 1 — Data cleaning & integration (Oct 16, 2026)

- A Python pipeline in 8 steps cleaned and integrated **5,383,378 traffic rows** covering **2013-01-01 to 2025-05-31**.
- The pipeline produced **1,158 facility-month observations across 8 facilities**.
- Data definitions, join coverage, quality gaps, and validation checks were documented as part of the pipeline, so every step from raw records to analysis-ready data can be traced and explained.
- Biraj cleaned and analyzed the **Bus ridership dataset**.

**Supporting files:** [PPR1_Supporting_Files.zip](supporting-files/PPR1_Supporting_Files.zip) (3.2 MB) contains:

- `1_Final_Datasets` — cleaned datasets, including ridership_clean.csv, traffic_enriched_sample.csv, speed_clean.csv, weather_nyc_daily.csv, holidays_events.csv
- `2_Source_Files_Before_and_After`
- `3_Scripts` — examine_data_source.py, load_traffic.py, traffic_analysis.py, merge_bus_passenger.py, holidays_events.py, weather_pull.py, speed_analysis.py, fix_and_union.py
- `4_Charts`
- `5_Run_Logs`
- `README.txt`

## Project Progress Report 2 — Modeling & findings (Nov 6, 2026)

Three H2O AutoML models were rebuilt in Python, on a final daily table of **27,157 rows, 46 columns**, covering **1,454,450,250 vehicles** across **6 facilities, Jan 2013–May 2025**.

### Methods

- Forecasting models were validated with **chronological holdout validation**, so models were tested on later time periods the way they would be used in practice.
- A **seasonal baseline cut RMSE by approx. 50% versus a tree ensemble**, while maximizing stakeholder explainability — a simple, interpretable model that non-technical stakeholders could understand and trust.

### Findings

- **Capacity/lanes explain 96% of daily traffic.**
- Forecast: **125.8M vehicles in 2028**.
- Congestion pricing: inside-zone crossings **fell 5.3% Jan–May 2024 vs 2025**, while outside-zone crossings **rose 1.1%**.
- Violation-risk model: inspecting the worst **30% of days reaches 78% of high-violation days**.
- Congestion, violation, and peak-period findings were translated into **operational planning and monitoring recommendations** for non-technical leadership.

**Supporting files:** [Supporting_Files_0_5apc.zip](supporting-files/Supporting_Files_0_5apc.zip) (24 MB) contains:

- `Model1_Python_Rebuild.ipynb`, `Model2_Python_Rebuild.ipynb`, `Model3_Python_Rebuild.ipynb`
- `output_full/` — model2_forecast_files.py, forecast CSVs, traffic_daily_facility.csv, traffic_hourly_facility.csv, traffic_monthly_facility.csv
- `holidays_events.csv`, `weather_nyc_daily.csv`

## Tech stack

- Python
- pandas
- Forecasting
- Time-series analysis

## Repository structure

```
README.md — project documentation (this file)
reports/ — PPR1 and PPR2 reports (PDF)
supporting-files/ — supporting files for PPR1 and PPR2 (ZIP)
```

## Note on data

Original traffic datasets are **not included** as standalone files in this repository; the reports and supporting files above are the project deliverables as supplied. The zips contain the cleaned/sample datasets, scripts, and model notebooks from the project.
