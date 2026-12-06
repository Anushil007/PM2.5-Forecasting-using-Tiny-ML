# Nepal Air Quality Monitoring and Forecasting Station

## Overview

This repository contains the datasets, data acquisition code, exploratory data analysis (EDA), reconstruction of missing PM2.5 observations, and six-hour PM2.5 forecasting for an MSc project on a local air-quality monitoring and forecasting station for Nepal.

The project uses ground-based observations from OpenAQ monitoring locations, supplemented by meteorological data from Open-Meteo and atmospheric estimates from the Copernicus Atmosphere Monitoring Service (CAMS). Hadigaun, Kathmandu, is the primary monitoring location. Observations from Lalitpur and Pokhara are used for spatial comparison and spatial-transfer tests, and historical PM2.5 from Embassy Kathmandu and Phora Durbar for supplementary analysis.

**Current repository scope:** data acquisition, dataset preparation, data quality assessment, exploratory analysis, reconstruction of the missing Hadigaun PM2.5 hours (bidirectional deep-learning models), and forecasting of hourly PM2.5 six hours ahead (random forest, gradient boosting and a multilayer perceptron) with a spatial-transfer test to Lalitpur and Pokhara. Embedded (edge) deployment is the next stage.

## Repository Structure

```text
Nepal-Air-Quality-Monitoring/
│
├── dataset/                         raw and intermediate source data
│   ├── raw_cams_hadigaun.csv
│   ├── raw_data_durbar.csv
│   ├── raw_data_embassy.csv
│   ├── raw_data_hadigaun.csv
│   ├── raw_data_lalitpur.csv
│   ├── raw_data_pokhara.csv
│   ├── raw_master_hadigaun_merged.csv
│   └── raw_weather_data_hadigaun.csv
│
├── curated/                         processed datasets
│   ├── cams_curated.csv
│   ├── durbar_curated.csv
│   ├── embassy_curated.csv
│   ├── hadigaun_curated.csv
│   ├── hadigaun_complete_hourly.csv
│   ├── lalitpur_curated.csv
│   ├── master_hadigaun_curated.csv
│   └── pokhara_curated.csv
│
├── reconstructed/                   reconstructed Hadigaun PM2.5
│   ├── hadigaun_pm25_reconstructed.csv
│   ├── hadigaun_pm25_recon_linear.csv
│   ├── hadigaun_pm25_recon_arima_kalman.csv
│   ├── hadigaun_pm25_recon_bigru.csv
│   ├── hadigaun_pm25_recon_bilstm.csv
│   ├── hadigaun_pm25_recon_brits.csv
│   └── hadigaun_pm25_recon_ensemble.csv
│
├── forecasting/                     forecasting datasets and outputs
│   ├── task6_hadigaun_hourly.csv
│   ├── task6_lalitpur_hourly.csv
│   ├── task6_pokhara_hourly.csv
│   ├── task6_weather_grid_cells.csv
│   ├── task6_data_dictionary.csv
│   ├── task6_final_inputs.csv
│   ├── task6_final_configs.csv
│   ├── task6_heldout_predictions.csv
│   └── results/
│       ├── task6_seed_results.csv
│       ├── task6_spatial_transfer_direct.csv
│       └── task6_spatial_transfer_weather_seeds.csv
│
├── notebooks/
│   ├── Data_Acquisition.ipynb
│   ├── EDA.ipynb
│   ├── reconstruction.ipynb
│   └── forecasting.ipynb
│
├── data_dictionary.xlsx
├── requirements.txt
└── README.md
```

## Data Sources

### 1. Ground-Based Air Quality Data

Observations were obtained from [OpenAQ](https://openaq.org/), which aggregates measurements provided by monitoring operators.

| Monitoring location | OpenAQ Location ID | Role |
|---|---:|---|
| Hadigaun, Kathmandu | 2848864 | Primary monitoring location |
| Lalitpur | 6128821 | Spatial comparison and transfer test |
| Pokhara | 6118806 | Spatial comparison and transfer test |
| Embassy Kathmandu | 3459 | Historical comparison |
| Phora Durbar | 3460 | Historical comparison |

The contemporary Hadigaun, Lalitpur and Pokhara datasets contain PM2.5, PM1, temperature, relative humidity and particle count (0.3 µm channel). The historical Embassy and Phora Durbar datasets contain PM2.5 only.

### 2. Meteorological Data

Meteorological data come from the [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) (ECMWF IFS model, nearest grid cell). For Hadigaun, 20 hourly variables were downloaded (temperature, humidity, dew point, precipitation, wind, pressure, cloud cover, boundary layer height, radiation, sunshine duration) and are retained in `dataset/raw_weather_data_hadigaun.csv` and in the Hadigaun master datasets. For the forecasting stage, the five variables used by the final models (temperature, mean sea-level pressure, cloud cover, precipitation, boundary layer height) were also downloaded for Lalitpur and Pokhara at their own nearest grid cells, with the same request as for Hadigaun (`forecasting/task6_weather_grid_cells.csv`).

The weather data are model-derived estimates, not instrument measurements at the stations, and they are historical estimates, not archived forecasts.

### 3. CAMS Atmospheric Data

Supplementary data come from the [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api) (CAMS global): PM2.5, PM10, NO₂, SO₂, CO and aerosol optical depth at 550 nm. CAMS has a coarse spatial representation, and aerosol optical depth is a column measure that does not equal surface PM2.5. CAMS is used for comparison and context and as a regional input in the reconstruction models. It is not a replacement for ground-based observations, and it was not retained as a forecasting input.

## Dataset Organisation

### `dataset/`

Acquired source datasets and the intermediate merged Hadigaun dataset. `raw_master_hadigaun_merged.csv` combines Hadigaun sensor observations with meteorological data and is not an untouched download.

### `curated/`

| Dataset | Rows | Columns | Description |
|---|---:|---:|---|
| Hadigaun | 10,981 | 6 | Primary station observations |
| Hadigaun master | 10,981 | 26 | Sensor observations with meteorological variables, retaining sensor timestamps |
| Hadigaun complete hourly | 11,409 | 25 | Complete hourly weather timeline with sensor observations left-joined; missing readings stay blank |
| Lalitpur | 6,000 | 6 | Spatial comparison |
| Pokhara | 7,783 | 6 | Spatial comparison |
| Embassy Kathmandu | 19,305 | 2 | Historical PM2.5 |
| Phora Durbar | 17,797 | 2 | Historical PM2.5 |
| CAMS | 37,200 | 7 | Supplementary atmospheric estimates |

`master_hadigaun_curated.csv` keeps only timestamps with sensor observations. `hadigaun_complete_hourly.csv` keeps the complete hourly timeline (11,409 stamps, no missing timestamps), so unavailable sensor readings remain visible as missing values.

### `reconstructed/`

The Hadigaun hourly PM2.5 series with the 428 missing hours (3.75%, 84 gaps) reconstructed. These files are derived from `curated/hadigaun_complete_hourly.csv`, which is not modified.

| Dataset | Rows | Columns | Reconstruction method |
|---|---:|---:|---|
| `hadigaun_pm25_reconstructed.csv` | 11,409 | 7 | Combined product: linear interpolation for gaps of 1-2 h, BiGRU + BiLSTM ensemble for 3 h and longer |
| `hadigaun_pm25_recon_linear.csv` | 11,409 | 8 | Linear interpolation (reference) |
| `hadigaun_pm25_recon_arima_kalman.csv` | 11,409 | 8 | ARIMA(2,1,1) with Kalman smoothing |
| `hadigaun_pm25_recon_bigru.csv` | 11,409 | 9 | BiGRU (two seeds averaged) |
| `hadigaun_pm25_recon_bilstm.csv` | 11,409 | 8 | BiLSTM (two seeds averaged) |
| `hadigaun_pm25_recon_brits.csv` | 11,409 | 8 | BRITS (single run, literature reference) |
| `hadigaun_pm25_recon_ensemble.csv` | 11,409 | 8 | Average of the BiGRU and BiLSTM models |

Column counts include the `datetime_utc` index (complete hourly UTC timeline, 1 July 2025 to 19 October 2026).

| Column | Present in | Description |
|---|---|---|
| `pm25_original` | all | Sensor PM2.5 (µg/m³), never altered; blank at the 428 missing hours |
| `pm25_filled` | all | PM2.5 with missing hours reconstructed; identical to `pm25_original` at the 10,981 observed hours |
| `status` | all | Combined file: `observed`, `reconstructed_linear`, `reconstructed_network`, `reconstructed_long`. Method files: `observed`, `reconstructed`, `reconstructed_long` |
| `gap_length` | method files | Length (h) of the real gap containing the hour; 0 for observed hours |
| `thin_context` | all | `True` if another real gap lies within 48 h (combined file: network-filled gaps only) |
| `floor_applied` | BiGRU file | `True` for one hour (26 Sep 2026, 21:00 UTC) where a negative estimate was set to the lowest observed value (0.31 µg/m³) |
| `season` | all | Nepal-time season |
| `split` | all | Partition used in the reconstruction experiments (`train`, `val`, `test`, `buffer`) |

Reconstructed values are model estimates, not measurements. Use `pm25_original` and `status` to keep observed and reconstructed values distinguishable. The 81 h outage in September 2026 exceeds the gap lengths tested (72 h) and is flagged `reconstructed_long`, with no accuracy claim.

### `forecasting/`

Datasets and outputs of the six-hour forecasting stage. The reconstructed series in `reconstructed/` and the curated files are inputs of this stage and are not copied here.

| File | Rows | Columns | Description |
|---|---:|---:|---|
| `task6_hadigaun_hourly.csv` | 11,409 | 9 | Hadigaun hourly PM2.5 (missing hours blank), status flag and five Open-Meteo variables, on the complete UTC timeline |
| `task6_lalitpur_hourly.csv` | 7,715 | 9 | Lalitpur hourly PM2.5 (1,715 missing hours) with five weather variables at its own grid cell; 13 Nov 2025 to 30 Sep 2026 |
| `task6_pokhara_hourly.csv` | 7,932 | 9 | Pokhara hourly PM2.5 (149 missing hours) with five weather variables at its own grid cell; 4 Nov 2025 to 30 Sep 2026 |
| `task6_weather_grid_cells.csv` | 3 | 4 | Returned Open-Meteo grid cell (latitude, longitude, elevation) of each station |
| `task6_data_dictionary.csv` | 9 | 4 | Column dictionary of the three station files |
| `task6_final_inputs.csv` | 43 | 1 | The 43 model input columns at the 24 h window |
| `task6_final_configs.csv` | 5 | 2 | Final model configurations |
| `task6_heldout_predictions.csv` | 5,305 | 37 | Observed targets and forecasts (1-6 h) of the final models at every held-out origin |
| `results/task6_seed_results.csv` | 90 | 6 | Development ratio and test-block MAE/RMSE for 15 seeds, three algorithms, two training datasets |
| `results/task6_spatial_transfer_direct.csv` | 75 | 10 | Direct transfer to Lalitpur and Pokhara by block and model |
| `results/task6_spatial_transfer_weather_seeds.csv` | 120 | 6 | Spatial transfer with PM2.5-only or local-weather inputs, direct and adapted, five seeds |

The station files are hourly UTC series (`datetime_utc` index, `datetime_npt` column; :00 UTC = :45 Nepal time). PM2.5 values are never filled. Windows, targets and splits of the forecasting notebook are rebuilt from these files, the reconstructed series and the split dates in the notebook.

### `data_dictionary.xlsx`

Dataset inventory and variable-level reference (descriptions, units, data types, sources and notes) in three sheets: `Raw_Datasets`, `Curated_Datasets` and `Variable_Reference`. The reconstructed and forecasting datasets are included.

### Data Preparation

- OpenAQ long-format observations are converted to wide format, and column names are standardised across the curated datasets.
- Timestamps keep their original time-zone conventions. Nepal Time (NPT, UTC+05:45) is used for station observations and UTC for weather and CAMS. UTC is the alignment key when station data are joined with weather.
- Invalid negative PM2.5 observations in the Embassy and Phora Durbar datasets are treated as missing. Zero readings in the Lalitpur and Pokhara datasets are retained.
- The 72 leading CAMS records that are missing in all six variables are excluded from the curated CAMS dataset.
- Missing observations are not filled in the curated datasets. Reconstructed values exist only in `reconstructed/` and are flagged. Boundary layer height gaps stay missing.
- `master_hadigaun_curated.csv` is formed by joining weather onto sensor timestamps. `hadigaun_complete_hourly.csv` left-joins sensor observations onto the full weather timeline.

Further details are in `data_dictionary.xlsx` and the EDA notebook.

## Reconstruction of Missing PM2.5

Reconstruction fills the 428 missing hourly PM2.5 values at Hadigaun and identifies inputs worth carrying to the forecasting stage. It is retrospective: observations on both sides of a gap may be used.

**Design.**
- The record was split into TRAIN, VALIDATION and TEST inside each Nepal-time season block (70/15/15 with 120 h buffers) before any artificial gap was created. All four seasons are in TEST.
- Artificial gaps of 1, 3, 6, 12, 24, 48 and 72 h were created in genuine observations (534 fixed TEST gaps). PM2.5 is visible only within 48 h on each side of a gap; weather and CAMS are visible throughout.
- Baselines: linear interpolation, PCHIP and ARIMA(2,1,1) with Kalman smoothing. Models: BiGRU, BiLSTM (one bidirectional layer, 64 units per direction, predicting a gated correction to linear interpolation) and BRITS.
- Input configurations: A (PM2.5 and mask), B (+ weather), C (+ hourly CAMS), D (+ CAMS indicators and local CAMS-sensor difference) and a lean selected set E.

**Headline results (TEST MAE, µg/m³).** Pooled over 534 gaps: linear interpolation 8.0, ARIMA/Kalman 7.8, BiGRU and BiLSTM (configuration E) 5.8, BRITS 7.1. For 12 to 48 h gaps the E networks reach 6.7 to 7.9 against 10.8 to 11.6 for linear interpolation. For 1 h gaps linear interpolation is as accurate as the networks. The benefit of weather and CAMS is concentrated in winter. Reconstructions are smoothed and underestimate high-pollution episodes.

**Limitations.** About one annual cycle (each season is one realisation), few independent long gaps (13 at 72 h), design choices made on validation gaps, and BRITS is a compact single-run reference.

## Forecasting of PM2.5 (Six Hours Ahead)

**Task.** At each forecast hour t, predict Hadigaun PM2.5 at t+1 to t+6 h (six direct outputs) using only information available at t. Persistence (the latest observed value carried forward) is the control. Recurrent networks are deliberately not used, because they produced the reconstructions.

**Models.**
- Random forest (20 trees, depth 9).
- XGBoost (six models, 100 trees, depth 6).
- Multilayer perceptron (two hidden layers of 128 and 64 units, dropout 0.1, Huber loss), also as an ensemble of five networks.
- Each model predicts the change from the current value. Each algorithm was trained with 15 random seeds. The reported model is the median seed, not the best one.
- A one-configuration 1D-CNN and smaller model variants were tested for comparison.

**Inputs (43 columns).** 24 h of PM2.5 lags, trend features of the same window, sine/cosine of the hour of day, five weather variables (temperature, mean sea-level pressure, cloud cover, precipitation, boundary layer height; entered as hourly values, 7-day means of temperature and cloud cover, a 24 h precipitation sum, and the boundary-layer height with a gap flag), and a count of reconstructed hours in the window. CAMS PM2.5, the day-of-year terms, humidity, wind, the PM1 and particle-count channels and the other tested variables did not pass the adoption rule and are not used.

**Protocol.**
- Four expanding development folds (validation December 2025 to July 2026) and a final test block (1 August to 19 October 2026). Training always uses all earlier data, and samples whose targets cross a block boundary are removed.
- Evaluation origins have a fully observed 48 h input window and six observed targets, so reconstructed values are never scored. Reconstructed data is used in training only, and training rows containing reconstructed hours in the 48 h before a validation start are dropped.
- Scalers and imputation constants are fitted on training rows only. A programmatic audit confirmed that no overlap or future information enters the evaluation chain.

**Headline results.**

| Result | Value |
|---|---|
| Final test block (1,341 origins), RMSE in µg/m³ | Persistence 9.07; XGBoost 6.07 ± 0.01 and MLP 6.07 ± 0.07 (15-seed means, statistically tied); MLP ensemble 5.96; random forest 6.62 ± 0.04 |
| Lead 1 h / 6 h RMSE on the test block | 4.1–4.3 / 6.8–7.0 µg/m³ (persistence 4.9 / 11.3) |
| Error as a share of the PM2.5 level (MAE, mean of five chronological blocks) | Persistence 30%; random forest 20.5%; XGBoost 19.2%; MLP 18.4% |
| Winter (December–February) RMSE | MLP 21.6; XGBoost 26.1; persistence 44.7 µg/m³ |
| Training on reconstructed data | About 1% better than observed-only in every family; no reconstruction method is better than another |
| Extremes | All models underpredict concentrations above 150 µg/m³ (by 51 to 64 µg/m³) and capture rapid rises only partly |
| Spatial transfer | Hadigaun-trained models beat persistence at Lalitpur and Pokhara without retraining. A weight update with 20% of a station's data and local weather gives a ratio to persistence of 0.55 (Lalitpur) and 0.52 (Pokhara) |

**Limitations.** The record covers about one annual cycle and the test block has no winter. The development folds were used for design decisions. Weather inputs are historical estimates, not archived forecasts. Only fully observed input windows are scored, and the stations' records are about 11 months long. Memory, latency and energy on the target hardware are not assessed here.

## Notebooks

1. **`Data_Acquisition.ipynb`**: retrieval of air-quality, meteorological and atmospheric datasets.
2. **`EDA.ipynb`**: data quality, descriptive statistics, spatial comparison, seasonal and diurnal patterns, weather relationships, lag, persistence and CAMS comparisons, and high-pollution episodes.
3. **`reconstruction.ipynb`**: season-wise partitioning and artificial gaps, baselines, feature construction, BiGRU/BiLSTM/BRITS training, input-configuration comparison and ablations, evaluation by gap length and season, and export of the files in `reconstructed/`.
4. **`forecasting.ipynb`**: data checks and splits with a leakage audit, features, design decisions, configuration search, 15-seed protocol, evaluation by lead, season, hour, weekday, weather and concentration level, abrupt-change analysis, spatial transfer to Lalitpur and Pokhara, and figures. A Markdown cell precedes each step.

## Environment Setup

Python dependencies are listed in `requirements.txt` (the forecasting notebook adds scikit-learn, xgboost, lightgbm, tensorflow, requests and matplotlib).

```bash
git clone <repository-url>
cd Nepal-Air-Quality-Monitoring
pip install -r requirements.txt
jupyter notebook
```

Open the notebooks from the `notebooks/` directory.

## Important Notes

- Ground-based observations, weather estimates and CAMS estimates differ in source, measurement characteristics and spatial representation and are not interchangeable.
- Particle counts are retained as reported by the source; consider the source metadata when interpreting them.
- Missing values are preserved in the curated datasets. `hadigaun_complete_hourly.csv` has complete hourly timestamps, which does not imply that sensor observations exist for every hour.
- Reconstructed values are model estimates, must be identified with the `status` column, and must not be used to quantify peaks. A reconstructed value uses observations up to 48 h after its gap, so it contains information from after the gap.
- Forecasts are evaluated only against observed values. The forecasting results rest on about one annual cycle of data and use historical weather estimates, so real-time performance may be lower.
- Correlations and relationships in the exploratory analysis do not establish causation.
- The forecasting models are evaluated offline. This repository does not contain a deployed edge system.
