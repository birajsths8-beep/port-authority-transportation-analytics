# Port Authority of NY & NJ Transportation Analytics

**Biraj Malepati — M.S. in Business Analytics, University of New Haven**

Transportation analytics capstone for the Port Authority of New York & New Jersey.

## Overview

A Python pipeline cleaned and integrated **5.38M traffic records** into **1,158 facility-month observations across 8 facilities**. Data definitions, join coverage, quality gaps, and validation checks were documented as part of the pipeline, so every step from raw records to analysis-ready data can be traced and explained.

## Methods

- Forecasting models were validated with **chronological holdout validation**, so models were tested on later time periods the way they would be used in practice.
- A **seasonal baseline cut RMSE by approx. 50% versus a tree ensemble**, while maximizing stakeholder explainability — a simple, interpretable model that non-technical stakeholders could understand and trust.

## Findings & impact

Congestion, violation, and peak-period findings were translated into **operational planning and monitoring recommendations** for non-technical leadership, connecting the analysis to decisions about how facilities are planned and monitored.

## Tech stack

- Python
- pandas
- Forecasting
- Time-series analysis

## Repository structure

```
README.md — project documentation (this file)
```

This repository documents the project approach and results. No code, datasets, or model files are included yet.

## Note on data

Original traffic datasets are **not included** in this repository; this repo documents the project approach and results from the resume/capstone.
