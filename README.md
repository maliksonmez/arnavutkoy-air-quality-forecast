# Localised Next-Day Air Quality Forecasting for Arnavutköy, Istanbul

**MTH4800 Innovation Campus AI Applications — Capstone Project, Group 9**

Harun Bazancir · Ata Ali Sarımaden · Ömer Malik Sönmez · Khadıja Huseynova · Aykut Coşkun

---

## Overview

Air pollution is one of the most important environmental health risks in large cities. This project builds a machine-learning tool that forecasts **tomorrow's daily concentrations of PM10, PM2.5, SO2 and NO2** at the Arnavutköy (Istanbul) monitoring station by **correcting the Copernicus (CAMS) air-quality forecast with local measurements and weather**, and compares the forecast with the **WHO 24-hour guideline levels**.

- **SDG link:** SDG 11.6 — urban air quality (indicator 11.6.2) — primary; SDG 3.9 — illness and death from air pollution (indicator 3.9.1) — secondary [1, 7]
- **Target users:** residents of Arnavutköy/Istanbul and sensitive groups (children, older adults, people with respiratory or heart conditions), and local decision-makers
- **Output:** a next-day forecast for each pollutant and a yes/no WHO alert for PM10, PM2.5 and NO2, re-trained every month
- **Assignment 3 (final):** notebook [`09`](notebooks/09_a3_improvements_final_test.ipynb) · figures and tables [`docs/figures_a3/`](docs/figures_a3/)
- **Assignment 2 report:** [`docs/bazancir_sarimaden_sonmez_huseynova_coskun_assignment2.pdf`](docs/bazancir_sarimaden_sonmez_huseynova_coskun_assignment2.pdf) · notebooks [`06`](notebooks/06_cams_dayahead_download.ipynb), [`07`](notebooks/07_model_comparison_alerts.ipynb)
- **Project proposal:** [updated after feedback](docs/updated_bazancir_sarimaden_sonmez_huseynova_coskun.pdf) · [original submission](docs/bazancir_sarimaden_sonmez_huseynova_coskun.pdf) (its flowchart: [`docs/flowchart_v1.png`](docs/flowchart_v1.png))

## Assignment 3 — Improvements after A2 feedback and final test on unseen data

### Final test: 17.09–19.12.2026, data the model had never seen

The final model (Ridge correcting the real day-ahead CAMS forecast with station data and weather, **re-trained at the start of every month**) was fixed before this period was downloaded.

| Pollutant | Days | MAE persistence | MAE raw CAMS | **MAE final model** | Gain vs persistence |
|---|---|---:|---:|---:|---:|
| NO2 | 85/88 | 13.68 | 20.03 | **9.61** | **−30 %** |
| PM2.5 | 66/73 | 4.39 | 7.75 | **2.66** | **−39 %** |
| PM10 | 84/88 | 6.74 | 7.22 | 6.50 | −4 % |
| SO2 | 83/86 | 1.38 | 5.44 | 1.35 | −2 % |

**WHO alert (tomorrow's daily mean above the 24-h guideline):** NO2 — **37 of 42 exceedance days caught, 6 false alarms** (precision 0.86, recall 0.88, F1 0.87; persistence F1 0.80; raw CAMS caught only 6). PM2.5 — 29 of 36 caught, 8 false alarms (F1 0.79; persistence 0.77; raw CAMS 0.50). PM10 exceeded its guideline on only 3 days.

![Final test](docs/figures_a3/fig_final_timeseries.png)

The summer NO2 drop seen in A2 was temporary: station NO2 rose from ≈ 15 µg/m³ in September to ≈ 42 µg/m³ in December 2026 and the model followed it, while raw CAMS stayed at ≈ 10–12 µg/m³.

### What we did with the A2 feedback

| Feedback | What we did | Result |
|---|---|---|
| Neighbouring SİM stations | Added Sultangazi-MTHM (south-east, towards the "dirty" ESE–S wind sector) as input, also combined with wind direction | No gain on validation → not selected |
| LightGBM | Tuned with `TimeSeriesSplit` | Worse than Ridge on validation (NO2 6.72 vs 5.65) → not selected |
| Time-series models (LSTM), multi-output model | LSTM on the last 14 days, single-output and one network for all four pollutants (PyTorch) | Clearly worse than Ridge; ~600 training days are too few → not selected |
| NO2 summer drift, moving window | Monthly walk-forward re-training: expanding vs. last 365 / 180 days | Expanding window best (NO2 July 2026 MAE 5.82 → 4.39) → **final model** |
| İBB traffic data | İBB *Hourly Traffic Density* for the 7 geohash cells within 2 km of the station (09.2023–01.2025) | **The İBB data set ends in January 2025**; in the overlap, traffic counts do not explain station NO2 (daily r ≈ −0.1) |
| Saharan dust days, wind from airport/road | Error by day type | Largest gain with wind from the road (NO2 MAE 7.9 vs 15.3 for persistence); dust days (7) remain hard |
| (A2 plan) alert threshold | Chosen on validation, applied unchanged | No clear gain → alert stays at the WHO guideline |
| (independence assumption) | Ljung-Box test on the errors of the unseen period | No significant autocorrelation left in the final model's errors |

Why we never shuffle the data: consecutive days are not independent, so random K-fold cross-validation would leak information from the future into training. The autocorrelation in the data is the signal the model uses (yesterday's level); what must not remain is autocorrelation in the model's errors.

**Why traffic did not help:** the 7 cells are fast roads (mean speed ≈ 62 km/h, no congested hours) and the İBB counts come from navigation devices, so they do not represent the local street next to the station; counts are highest at weekends when NO2 is lowest, and NO2 is highest at night, following the mixing height rather than these counts. The vehicle level also jumps in early 2024 (probable change in method). Because the data stop in January 2025, traffic could not be an input to a 2025–2026 forecast anyway. The wind-from-the-road share already in the model is the stronger traffic signal.

## What changed after feedback (Assignment 1, revised)

The instructor's feedback was that the model only saw the station's own history and needed outside data to become original. In response:

| Feedback | What we did | Where |
|---|---|---|
| Add weather data (Open-Meteo) | Hourly wind speed/direction, temperature, humidity, precipitation, pressure, gusts for the station point | [`03_external_data`](notebooks/03_external_data.ipynb) |
| Use CAMS forecasts, incl. Saharan dust | CAMS European forecast (~11 km) for PM10, PM2.5, NO2, SO2 and dust | [`03_external_data`](notebooks/03_external_data.ipynb) |
| Correct CAMS instead of forecasting from scratch | Ridge models that correct CAMS with station data and weather; compared with persistence **and** raw CAMS | [`05_cams_correction`](notebooks/05_cams_correction.ipynb) |
| Localise: airport, wind direction | Wind-sector analysis by speed class and season | [`04_external_eda`](notebooks/04_external_eda.ipynb) |
| Study Saharan dust days | Dust-event analysis with CAMS dust | [`04_external_eda`](notebooks/04_external_eda.ipynb) |
| *Planned (A2):* neighbouring stations, İBB traffic density, Sentinel-5P NO2 | — | Roadmap |

Two data issues were also resolved along the way: SİM timestamps end in `:00:56` and are now floored to the hour before merging, and the **time zone is verified** (station–CAMS correlation peaks at a 0-hour shift).

## Assignment 2 — Model exploration and results

- **Models:** persistence and raw CAMS (baselines) vs. **Ridge, Random Forest and XGBoost** that correct CAMS with station data and weather. Hyper-parameters by 5-fold `TimeSeriesSplit` on training data; model type chosen on validation; the **test period (18.12.2025–16.09.2026) was used once**, after re-fitting on train + validation.
- **Real day-ahead CAMS:** on all validation/test days the CAMS value for the target day is the forecast actually issued the day before (Copernicus ADS, run 00 UTC, lead 21–44 h; [`06`](notebooks/06_cams_dayahead_download.ipynb)). Test MAE changed by < 0.1 µg/m³ compared with the Open-Meteo archive.
- **Alerts:** "tomorrow's daily mean > WHO 24-h guideline" evaluated with precision, recall, F1 and confusion matrices (SO2 never exceeds its guideline and is skipped).

Test period (selected model = Ridge for all pollutants):

| Pollutant | MAE persistence | MAE raw CAMS | MAE Ridge | MAE RF | MAE XGBoost | Alert P / R / F1 (Ridge) | Alert F1 persistence |
|---|---|---|---|---|---|---|---|
| PM10 | 9.56 | 13.02 | **6.42** | 6.41 | 6.42 | 0.77 / 0.57 / 0.66 | 0.52 |
| PM2.5 | 2.58 | 4.79 | **1.94** | 1.92 | 1.97 | 0.70 / 0.70 / 0.70 | 0.61 |
| NO2 | 7.50 | 10.02 | **6.63** | 8.00 | 7.79 | 0.67 / 0.83 / 0.74 | 0.66 |
| SO2 | 1.15 | 4.86 | **1.11** | 1.18 | 1.21 | – | – |

Unexpected finding: in May–August 2026 station NO2 fell to ~9 µg/m³, far below earlier years, and the NO2 model over-predicts (distribution shift → rolling re-training in A3). Figures: [`docs/figures_a2/`](docs/figures_a2/).

## Key findings (Assignment 1, revised)

**1. CAMS follows the day-to-day changes but underestimates local levels.** Daily means, study period:

| Pollutant | Station mean (µg/m³) | CAMS mean | CAMS / station | Correlation (r) |
|---|---:|---:|---:|---:|
| PM10 | 27.3 | 16.5 | 0.61 | 0.70 |
| PM2.5 | 14.9 | 11.2 | 0.75 | 0.55 |
| SO2 | 5.6 | 5.4 | 0.98 | 0.27 |
| NO2 | 24.3 | 7.9 | 0.32 | 0.63 |

CAMS also misses the 07–09 rush-hour NO2 peak, which is the local signal the station adds.

**2. The airport sector brings the cleanest air.** Wind blows from N–NE (towards Istanbul Airport, ~7 km at 32°) in 50% of hours, with a median NO2 of 14.8 µg/m³. Winds from ESE–S (the adjacent multi-lane road and the urban area) occur in 11% of hours but bring 46.7 µg/m³ NO2 and about twice the PM10. The pattern holds in every season and wind-speed class.

**3. Saharan dust drives PM10 episodes.** On the 20 days (10 episodes, mostly March–May) with a CAMS daily dust mean above 20 µg/m³, median PM10 is 64 vs. 23 µg/m³, the PM2.5/PM10 ratio drops from 0.61 to 0.44, and 65% of days exceed the WHO PM10 guideline (other days: 11.5%).

![External-data EDA](docs/fig2_external_eda.png)

## Forecasting results (validation period, 07.07–17.12.2025)

Target: next day's daily median per pollutant. Chronological split unchanged from the first submission; **the test period (from 18.12.2025) is still unused.** Alpha is chosen by 5-fold `TimeSeriesSplit` within the training period. All models are evaluated on the same days.

| Model (MAE, µg/m³) | PM10 | PM2.5 | SO2 | NO2 |
|---|---:|---:|---:|---:|
| Persistence ("tomorrow = today") | 7.62 | 2.23 | **1.39** | 9.89 |
| Raw CAMS forecast | 8.72 | 3.26 | 5.20 | 13.14 |
| CAMS with linear bias correction only | 8.14 | 7.00 | 5.32 | 7.88 |
| E1: Ridge, station + weather + today's CAMS | 7.12 | 2.44 | 1.58 | 8.68 |
| **E2: Ridge, station + weather + CAMS for tomorrow** | **5.04** | **1.96** | 1.65 | **5.48** |
| Days evaluated (of 164) | 144 | 147 | 111 | 129 |

- E2 reduces MAE by **34% (PM10), 12% (PM2.5) and 45% (NO2)** compared with persistence and by 40–58% compared with raw CAMS. It is the best model in four to five of the six validation months; the largest gains come in autumn and winter.
- E1 uses only information available at the end of today and beats persistence for PM10 and NO2.
- No model beats persistence for SO2, which is low and never exceeds the WHO guideline.
- The CAMS-only bias correction fails for PM2.5 because the station's PM2.5 level dropped in the validation period while CAMS did not; models that also use the latest station value adapt.
- Using each pollutant's own history raised the evaluated days from 48–49 to 111–147.

<details>
<summary>First submission (A1): Ridge with 28 lag features</summary>

| Pollutant | Baseline MAE | Ridge MAE |
|---|---:|---:|
| PM10 | **7.57** | 7.67 |
| PM2.5 | **2.63** | 3.40 |
| SO2 | **1.19** | 1.51 |
| NO2 | **9.58** | 11.42 |

Ridge did not beat the baseline for any pollutant; only 48–49 of the 164 validation days could be evaluated because all 28 inputs had to be present. These numbers are reproduced exactly in [`05_cams_correction`](notebooks/05_cams_correction.ipynb).
</details>

### WHO 2021 24-hour guideline levels [1]

| Pollutant | PM2.5 | PM10 | NO2 | SO2 |
|---|---:|---:|---:|---:|
| Guideline (µg/m³, 24-hour mean) | 15 | 45 | 25 | 40 |
| Valid days above the guideline at Arnavutköy | 36% | 13% | 36% | 0% |

## Data

| Source | Content | File |
|---|---|---|
| Ministry SİM portal [6] | İstanbul – Arnavutköy station (operated by İBB), 41.2209° N, 28.7075° E; hourly PM10, PM2.5, SO2, NO2; 16.09.2023–16.09.2026 (26,305 hours) | [`data/arnavutkoy_hourly_2023-09-16_2026-09-16.xlsx`](data/) |
| Open-Meteo Historical Weather API (ERA5-based) [9, 10] | Hourly weather at the station point | [`data/processed/`](data/processed/) |
| Open-Meteo Air Quality API — CAMS European forecast [8, 9] | Hourly PM10, PM2.5, NO2, SO2, dust at the station point | [`data/processed/`](data/processed/) |
| Copernicus ADS — CAMS forecasts really issued the day before [8] | Daily mean/median for each target day, 2025–2026 | `data/processed/cams_dayahead_daily*.csv` |
| SİM portal [6] — **new, unseen period** | Arnavutköy, 16.09–19.12.2026 (hourly) | [`data/arnavutkoy_hourly_2026-09-16_2026-12-19.xlsx`](data/) |
| SİM portal [6] — neighbouring station | Sultangazi-MTHM, 16.09.2023–19.12.2026 (hourly) | [`data/sultangazi_hourly_*.xlsx`](data/) |
| İBB Open Data Portal [11] | Hourly traffic density, 7 geohash cells within 2 km of the station, 09.2023–01.2025 | `data/processed/ibb_traffic_*_near_station.csv` |

See [`data/README.md`](data/README.md) for column descriptions.

## Methodology

![Project flowchart](docs/flowchart.png)

## Limitations

- **CAMS lead time (resolved in A2/A3):** validation, test and the unseen period use the CAMS forecasts really issued the day before (ADS). Training days before July 2025 use the Open-Meteo archive (ADS keeps only three years); the difference was < 0.1 µg/m³ where both exist.
- **Weather:** ERA5 is observed (reanalysis) weather, so only today's weather is used as input.
- **Single station:** results cannot be generalised to all of Istanbul.
- **No clear gain for PM10 and SO2** on the unseen period; SO2 never exceeds its guideline.
- **Dust days are hard:** on the 7 dust days the error is about three times the usual one.
- **Traffic data are not current:** İBB hourly traffic density ends in January 2025.
- **Short unseen period:** 3 months (autumn/early winter); exceedance days come in multi-day episodes, so precision/recall rest on fewer independent events than the day counts suggest.
- **Data quality:** `985` readings and hours with PM2.5 > PM10 could not be confirmed as sensor errors without device information.
- **Ethics:** the alert is information, not medical advice; a missed exceedance is worse for sensitive groups than a false alarm, so the threshold is a policy choice that should be made with health authorities.

## Roadmap

- **Assignment 2 (done):** genuine day-ahead CAMS evaluation; Random Forest and XGBoost vs. Ridge; RMSE; WHO alert evaluation; one-time test-period evaluation.
- **Assignment 3 (done):** final evaluation on unseen data (17.09–19.12.2026); monthly re-training; neighbouring station (Sultangazi); LightGBM; LSTM (single and multi-output); İBB traffic analysis; dust and wind-direction analysis; alert-threshold check; residual autocorrelation test.
- **Next steps:** more stations (a city-wide version), current traffic data if İBB resumes publishing, hourly forecasts, and a public interface with WHO-based alerts.

## Repository structure

```
├── data/
│   ├── arnavutkoy_hourly_*.xlsx    raw station data (2023–2026 and the unseen period)
│   ├── sultangazi_hourly_*.xlsx    raw data of the neighbouring station
│   └── processed/                  station + weather + CAMS, day-ahead CAMS, İBB traffic near the station
├── docs/        flowchart, figures (A2: figures_a2, A3: figures_a3), reports
├── notebooks/   Colab notebooks 01–09
├── requirements.txt
└── LICENSE
```

## Notebooks

| Notebook | Content | Open |
|---|---|---|
| [`01_eda`](notebooks/01_eda.ipynb) | Cleaning, quality control and exploratory data analysis | [Colab](https://colab.research.google.com/github/maliksonmez/arnavutkoy-air-quality-forecast/blob/main/notebooks/01_eda.ipynb) |
| [`02_forecast_baseline_ridge`](notebooks/02_forecast_baseline_ridge.ipynb) | First experiment: baseline vs. Ridge with 28 lags | [Colab](https://colab.research.google.com/github/maliksonmez/arnavutkoy-air-quality-forecast/blob/main/notebooks/02_forecast_baseline_ridge.ipynb) |
| [`03_external_data`](notebooks/03_external_data.ipynb) | Downloads weather and CAMS from Open-Meteo, merges with station data, builds `data/processed/` | [Colab](https://colab.research.google.com/github/maliksonmez/arnavutkoy-air-quality-forecast/blob/main/notebooks/03_external_data.ipynb) |
| [`04_external_eda`](notebooks/04_external_eda.ipynb) | CAMS vs. station, time-zone check, wind sectors and airport, Saharan dust | [Colab](https://colab.research.google.com/github/maliksonmez/arnavutkoy-air-quality-forecast/blob/main/notebooks/04_external_eda.ipynb) |
| [`05_cams_correction`](notebooks/05_cams_correction.ipynb) | CAMS correction experiment (E1, E2) vs. persistence and raw CAMS | [Colab](https://colab.research.google.com/github/maliksonmez/arnavutkoy-air-quality-forecast/blob/main/notebooks/05_cams_correction.ipynb) |
| [`06_cams_dayahead_download`](notebooks/06_cams_dayahead_download.ipynb) | Downloads the CAMS forecasts really issued the day before from Copernicus ADS (needs a free ADS key) → `data/processed/cams_dayahead_daily.csv` | [Colab](https://colab.research.google.com/github/maliksonmez/arnavutkoy-air-quality-forecast/blob/main/notebooks/06_cams_dayahead_download.ipynb) |
| [`07_model_comparison_alerts`](notebooks/07_model_comparison_alerts.ipynb) | Assignment 2: Ridge vs. Random Forest vs. XGBoost, MAE/RMSE, one-time test evaluation, WHO alert precision/recall/F1 | [Colab](https://colab.research.google.com/github/maliksonmez/arnavutkoy-air-quality-forecast/blob/main/notebooks/07_model_comparison_alerts.ipynb) |
| [`08_new_period_external_data`](notebooks/08_new_period_external_data.ipynb) | Weather, CAMS archive and real day-ahead CAMS for the unseen period 16.09–19.12.2026 (part 2 needs an ADS key) | [Colab](https://colab.research.google.com/github/maliksonmez/arnavutkoy-air-quality-forecast/blob/main/notebooks/08_new_period_external_data.ipynb) |
| [`09_a3_improvements_final_test`](notebooks/09_a3_improvements_final_test.ipynb) | **Assignment 3:** Sultangazi, LightGBM, LSTM, monthly re-training, İBB traffic, final test on unseen data, alerts, dust/wind days, residual autocorrelation | [Colab](https://colab.research.google.com/github/maliksonmez/arnavutkoy-air-quality-forecast/blob/main/notebooks/09_a3_improvements_final_test.ipynb) |

## How to run

Open a notebook in Google Colab with the links above and choose *Runtime → Run all*. Notebooks 03–05, 07 and 09 read their data directly from this repository; no upload or API key is needed (09 takes about 3 minutes). Notebooks 06 and 08 (part 2) need a free Copernicus ADS API key. Notebooks 01–02 ask you to upload the raw Excel file from `data/`.

The İBB traffic files were filtered in a browser in Istanbul, because the İBB Open Data Portal did not answer requests from Colab's servers; the method (7 geohash cells within 2 km) is described in notebook 09.

## License

The code in this repository is released under the [MIT License](LICENSE). The data are not covered by this license: they remain subject to the terms of their sources (SİM, Copernicus CAMS, Open-Meteo under CC BY 4.0, İBB Open Data); see the attribution at the end of this README.

## References

1. World Health Organization (2021). *WHO global air quality guidelines: particulate matter (PM2.5 and PM10), ozone, nitrogen dioxide, sulfur dioxide and carbon monoxide.* Geneva: WHO. https://iris.who.int/handle/10665/345329
2. Jalali, M. W., Saidi, B., Farahmand, H., Rezvan Panah, M. A., & Saruhan, E. N. (2025). Scalable AI-driven air quality forecasting and classification for public health applications. *Discover Atmosphere, 3*, 25. https://doi.org/10.1007/s44292-025-00052-8
3. Yavuz, E., Balkanlı, N. G. N., Saral, A., & Kuzu, S. L. High-resolution CFD modelling of traffic-related air pollutant dispersion in an urban area of Istanbul, Türkiye.
4. Kuzu, S. L., Yavuz, E., Akyüz, E., Saral, A., Akkoyunlu, B. O., Özdemir, H., Demir, G., & Ünal, A. Black carbon and size-segregated elemental carbon, organic carbon compositions in a megacity: a case study for Istanbul. *Air Quality, Atmosphere & Health.*
5. Kuzu, S. L., & Saral, A. (2017). The effect of meteorological conditions on aerosol size distribution in Istanbul. *Air Quality, Atmosphere & Health, 10*(8), 1029–1038.
6. Republic of Türkiye Ministry of Environment, Urbanisation and Climate Change, Continuous Monitoring Centre (SİM). Station data download, İstanbul–Arnavutköy, 16.09.2023–16.09.2026 (accessed 16 October 2026). https://sim.csb.gov.tr/STN/STN_Report/StationDataDownloadNew
7. World Health Organization. Air quality, energy and health — SDG indicators 3.9.1 and 11.6.2. https://www.who.int/teams/environment-climate-change-and-health/air-quality-energy-and-health/policy-progress/sustainable-development-goals-air-pollution
8. Copernicus Atmosphere Monitoring Service (CAMS). CAMS European air quality forecasts. Atmosphere Data Store. https://ads.atmosphere.copernicus.eu/datasets/cams-europe-air-quality-forecasts
9. Open-Meteo. Air Quality API and Historical Weather API (CC BY 4.0). https://open-meteo.com
10. Hersbach, H., Bell, B., Berrisford, P., et al. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society, 146*(730), 1999–2049. https://doi.org/10.1002/qj.3803
11. İstanbul Metropolitan Municipality (İBB) Open Data Portal. Hourly Traffic Density Data Set (monthly files January 2020 – January 2025; accessed 19 December 2026). https://data.ibb.gov.tr/dataset/hourly-traffic-density-data-set

*Data attribution: contains modified Copernicus Atmosphere Monitoring Service information; weather and air-quality data via Open-Meteo (CC BY 4.0).*
