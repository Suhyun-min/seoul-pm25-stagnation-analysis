# Atmospheric stagnation and PM2.5 change rates in Seoul, 2024

Suhyun Min, Ewha Womans University. Individual course project (2025); code revised and re-run in 2026.

## Overview

Weak near-surface wind is often linked to the build-up of fine particulate matter. This study examines that link at one urban monitoring station in central Seoul. It asks how PM2.5 changes during periods of sustained low wind speed, and whether the change depends on the duration of the period, the season, or the time of day at which the period begins.

## Data

PM2.5 concentrations are hourly measurements for 2024 from the City Hall Seosomun Annex station in Jung-gu, Seoul, downloaded from [AirKorea](https://www.airkorea.or.kr) (Korea Environment Corporation) as twelve monthly Excel files (8,508 rows). Wind speed at 2 m (WS2M) and air temperature at 2 m (T2M) come from the [NASA POWER](https://power.larc.nasa.gov) hourly API for 37.5665° N, 126.9780° E. Temperature was retrieved with the wind data but is not used in the tests below.

The two sources were merged on the hour label. Of the 8,784 hours in 2024, 8,343 had both PM2.5 and weather values. The raw files are not redistributed here.

## Methods

A stagnation period is a run of at least four consecutive hours with WS2M ≤ 2.0 m/s. A missing hour ends the run. For each period the change rate is

    r = (C_end − C_start) / Δt

where C is the PM2.5 concentration and Δt is the elapsed time in hours.

Four analyses were carried out.

1. Duration and change rate: linear regression with Pearson and Spearman correlation, after removing rates outside 1.5 × IQR.
2. Before and after: change rates in the six hours preceding each period and in the six-hour window starting at its final hour, compared with a paired t-test, a Wilcoxon signed-rank test and a bootstrap confidence interval (10,000 resamples).
3. Group comparisons with Kruskal-Wallis tests: duration classes (≤ 8 h, 8 to 16 h, > 16 h; after-period rate), season, and day (06:00 to 17:59 start) versus night (during-period rate).
4. Multiple linear regression of the during-period rate on season and day or night start.

## Results

The procedure identified 226 stagnation periods. PM2.5 increased during 56.6% of them and decreased during 38.1%. The mean and median change rates were both 0.15 µg/m³ per hour.

| Analysis | Sample | Result |
|---|---|---|
| Duration vs. change rate | 209 periods | Pearson r = −0.04 (p = 0.57); Spearman ρ = −0.02 (p = 0.82) |
| After minus before | 217 pairs | mean −0.13, 95% CI [−0.47, 0.20]; t-test p = 0.46; Wilcoxon p = 0.75 |
| Duration classes | 217 periods | H = 1.26, p = 0.53 |
| Season | 226 periods | H = 0.27, p = 0.97 |
| Day vs. night | 126 day, 100 night | mean 0.23 vs. 0.05; H = 4.02, p = 0.045 |
| Multiple regression | 226 periods | R² = 0.009; night coefficient −0.18 (p = 0.25) |

![PM2.5 change rate by season and time of day](figures/season_and_time_of_day.png)

## Interpretation

At this station, sustained low wind speed was accompanied by only a small average increase in PM2.5, with wide variation between periods. Neither longer duration nor season was associated with a detectably different change rate, and the rates before and after the periods did not differ significantly.

Periods beginning in the daytime showed a higher change rate than those beginning at night. The evidence for this is weak. It comes from one of seven hypothesis tests, it would not pass a Bonferroni threshold of 0.05/7, and the corresponding term was not significant in the multiple regression. The analysis does not identify a cause.

## Limitations

- The results describe one station in one year.
- Each monthly source file ends at 01:00 on the last day of the month, so the rest of that day is missing.
- AirKorea times are in Korea Standard Time, whereas NASA POWER uses local solar time. The offset of roughly half an hour was not adjusted.
- NASA POWER wind speed is a gridded reanalysis product and not a measurement at the station.
- The wind speed and duration thresholds were not varied.
- Outliers were removed only in the duration analysis, and normality of its regression residuals was rejected (p = 0.031).
- Emissions, boundary layer height, humidity and precipitation were not considered.

## Reproducing the analysis

1. Install the dependencies with `pip install -r requirements.txt` (tested with Python 3.13). Jupyter is needed to open the notebook.
2. Download the twelve monthly files for 2024 from AirKorea into `data/`, named `last_amb_hour_time*.xls`.
3. Run `pm25_stagnation_analysis.ipynb` from top to bottom. The NASA POWER file is downloaded automatically if it is not in `data/`.
