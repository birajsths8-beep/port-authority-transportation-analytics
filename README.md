# Port Authority of New York and New Jersey: Tunnels and Bridges Analytics

**University of New Haven — BANL 6900, Section 01, Group 4 (final capstone)**

Thirteen years of traffic across the Port Authority's six Hudson and Staten Island crossings: what drives it, who doesn't pay, when it peaks, how congestion pricing shifted it, and where it goes next.

> **The short version: the system is full, and traffic is moving west.**

## Final deliverables

- [Final project report (PDF)](reports/Port_Authority_Final_Report.pdf) — the full analysis, recommendations, and limitations
- [Final presentation (PowerPoint)](presentation/Port_Authority_Final_Presentation.pptx)
- [Power BI dashboard (.pbix)](dashboard/Port_Authority_Traffic_Dashboard.pbix) — seven pages (Overview plus one page per question, with Question 3 split in two); data is embedded in Import mode, so the file works standalone
- [Final integrated dataset (CSV)](data/traffic_daily_facility.csv) — one row per facility per day, with weather, holidays, events, and monthly speed joined

Earlier phases are kept for the project record:

- [Project Progress Report 1 — Oct 16, 2026](reports/BANL_6900_01_Group4_PPR1.pdf) · [supporting files](supporting-files/PPR1_Supporting_Files.zip)
- [Project Progress Report 2 — Nov 6, 2026](reports/PPR2_Final_Report.pdf) · [supporting files](supporting-files/Supporting_Files_0_5apc.zip) (Python model rebuild notebooks and outputs)

## The data

| | |
|---|---|
| Raw traffic records processed | 5,383,378 (facility × lane × 15 minutes, 668 MB) |
| Final daily table | 27,157 rows × 46 columns |
| Vehicles represented | 1,454,450,250 |
| Facilities | 6 — George Washington Bridge, Lincoln Tunnel, Holland Tunnel, Bayonne Bridge, Goethals Bridge, Outerbridge Crossing |
| Period | January 2013 – May 2025 |

The Port Authority supplied traffic, facility mobility speeds, and Port Authority Bus Terminal bus/passenger files. Because the brief asked how weather and holidays affect traffic but supplied neither, the team added daily NOAA weather records for the New York City area and a federal/state holiday plus major NYC events calendar, both joined on date.

Outliers were investigated and kept, not stripped: the lowest-traffic days in thirteen years are the COVID shutdown and major snowstorms, and deleting them would have erased two of the project's most useful findings.

## Team and contributions

| Member | Contribution |
|---|---|
| Smriti Maharjan | Led data integration across all sources; sourced and built the external weather/events data; trained the three AutoML models and rebuilt them in Python; counting analysis for Questions 2–3; built the Power BI dashboard; wrote the final report and presentation |
| Ranjan Adhikari | Cleaned and profiled the All Recorded Traffic file; collected the H2O model outputs; checked the final figures; presentation support |
| Biraj Malepati | Prepared and documented the PABT Bus dataset; researched how other transport agencies use these algorithms |
| Sanju Shrestha | Prepared and documented the PABT Passenger dataset; checked every number in the report against the underlying output |
| Vishnu | Prepared and documented the Facility Mobility Speeds dataset; reviewed the slides; appendix support |

## Findings by question

**1. What drives usage?** Demand barely flexes. In the first model run, facility (63.89%) and lanes open (31.66%) explained 95.6% of daily volume (R² 0.9916) — accurate but not actionable. Re-running on traffic per lane, with facility and lane count removed, left the long-run trend (year, 69%) on top; setting that aside, the top factors are lowest temperature, wind speed, highest temperature, month, and day of week. Holidays (0.40%) and NYC events (0.12%) barely register, while the congestion-pricing flag (1.21%) outweighs snow, holidays, and events combined. Commuters and freight cross whatever the date — tolls and lanes move traffic, messaging does not.

**2. Toll violators.** 81,105,494 unpaid crossings out of 1,454,450,250 — a 5.58% overall rate. The rate climbed as cash booths closed, peaked in 2020, then fell from 7.9% to 3.44% between 2022 and 2023. The George Washington Bridge carries 42% of traffic but 52% of violations; Bayonne has the fewest violations yet the third-worst rate, so count and rate point enforcement at different places. Overnight drivers are roughly 60% more likely to go unpaid than morning commuters (8.2% at 2 a.m. vs 5.0% at 6 a.m.), yet enforcement follows traffic volume — almost exactly where compliance is already strongest. A risk model (AUC 0.9356 without year) flags high-violation days in advance: inspecting the worst 30% of days reaches 78% of high-violation days, about 2.6× random.

**3. Busiest times.** There is no midday lull: traffic quadruples between 4 a.m. and 6 a.m. and holds near peak for twelve hours, leaving only an 11 p.m.–4 a.m. maintenance window. August runs 18.7% above January; the whole Friday-to-Tuesday spread is just 5.7%. The six crossings do three different jobs — the George Washington is the freight corridor (63% of large trucks), the Lincoln is the bus corridor (74% of buses, feeding the Bus Terminal), and the Holland carries almost no large trucks (0.03%), confirming its ban holds. One inch or more of snow removes 30.6% of a day's traffic (about 16,500 vehicles per crossing) — larger than any holiday, weekday, or seasonal swing, and the only major disruption that cannot be put on a calendar.

**4. Congestion pricing.** Comparing January–April 2025 with the same months in 2024: the two crossings feeding the Manhattan charging zone fell (Lincoln −7.0%, Holland −5.0%) while crossings outside it were flat or grew. Independently, roadway sensors show the Lincoln, Holland, and George Washington moving 7–9% faster. Toll counts and speed sensors are separate systems, and they agree: traffic did not disappear, it moved west. Four months is consistent with the policy working — it is not proof.

**5. Forecast to 2028.** A stacked ensemble with a GLM metalearner (RMSE 83,490) forecasts system growth of just +1.9% across 2026–2028, to 125.8M vehicles in 2028; an independent GLM cross-check gives +1.6%. The George Washington grows only +0.3% — no headroom left — while the only real growth is at the edges: Bayonne +10.9%, then Outerbridge and Goethals. The forecast and the congestion-pricing analysis, on different data, point at the same Staten Island crossings.

**6. Python rebuild.** All three H2O AutoML models were rebuilt from scratch in Jupyter (pandas, scikit-learn), with settings matched to H2O's defaults rather than library defaults. Variable-importance rankings matched every time, confirming the findings come from the data, not the platform. The rebuild also surfaced the post-2023 lane consolidation (average lanes per facility fell from about 11 to about 5 while volume stayed flat) that explains why year dominates Question 1's second run.

A methodological note the team flagged openly: three column groups each sum exactly to TOTAL (payment type, vehicle type, and vehicle class), so leaving any of them in a model predicting TOTAL is target leakage. All three were excluded from every model. The team also caught AutoML's standalone GLM silently collapsing to a constant prediction, and rebuilt it directly.

## Recommendations

1. **Move toll enforcement to the night shift, starting at the George Washington Bridge** — compliance is worst 11 p.m.–4 a.m., and the risk model targets the worst days.
2. **Staff against the weather forecast, not the calendar** — snow is the largest disruption and the only one that cannot be scheduled.
3. **Stop treating the six crossings as one network** — freight, bus, and neither need separate capacity and revenue planning.
4. **Point capital planning at the Staten Island crossings** — both the pricing shift and the forecast put the growth there.

## Limitations, stated plainly

- 2025 is five months (through May 31), so every comparison uses matched months.
- Congestion pricing has four months of evidence: consistent with working, not proof.
- Speed data is monthly and starts in 2024 — enough to compare crossings and policy periods, not to say how snow affects speed.
- Bus/passenger ridership never joined to facilities (no facility key in those files), so terminals are answered for bridges and tunnels only.
- The violation definition does not say whether tolls later recovered by mail still count, which changes how the 2020 peak reads.
- The brief specified Azure AutoML; the team used H2O AutoML (what the course teaches), with Python rebuilds so the choice does not have to be taken on trust.

## Tools

Python (pandas, NumPy, scikit-learn), H2O AutoML, Jupyter/Anaconda, Microsoft Power BI, matplotlib, NOAA weather data, Python `holidays` package.

## Repository structure

```
README.md — this file
reports/ — final report, PPR1, and PPR2 (PDF)
presentation/ — final presentation (PPTX)
dashboard/ — Power BI dashboard (PBIX, data embedded)
data/ — final integrated dataset (CSV, 27,157 × 46)
supporting-files/ — PPR1/PPR2 scripts, notebooks, and outputs (ZIP)
```
