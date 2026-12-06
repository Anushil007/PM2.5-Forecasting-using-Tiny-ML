# Nepal Air Quality Monitoring and Forecasting Station

## Overview

This repository contains the datasets, data acquisition code, exploratory data analysis (EDA), and reconstruction of missing PM2.5 observations for an MSc project focused on developing a local air-quality monitoring and forecasting station for Nepal.

The project uses ground-based air-quality observations from OpenAQ monitoring locations, supplemented by meteorological data from Open-Meteo and atmospheric estimates from the Copernicus Atmosphere Monitoring Service (CAMS).

Hadigaun, Kathmandu, is the primary monitoring location. The project also uses observations from Lalitpur and Pokhara for spatial comparison, and historical PM2.5 observations from Embassy Kathmandu and Phora Durbar for supplementary analysis.

The broader project aims to integrate air-quality monitoring, meteorological information, machine-learning-based forecasting, and deployment on a resource-constrained edge device.

**Current repository scope:** data acquisition, dataset preparation, data quality assessment, exploratory analysis, and reconstruction of the missing Hadigaun PM2.5 hours with bidirectional deep-learning models. Forecasting model development and edge deployment are subsequent project stages.

## Repository Structure

```text
Nepal-Air-Quality-Monitoring/
│
├── dataset/
│   ├── raw_cams_hadigaun.csv
│   ├── raw_data_durbar.csv
│   ├── raw_data_embassy.csv
│   ├── raw_data_hadigaun.csv
│   ├── raw_data_lalitpur.csv
│   ├── raw_data_pokhara.csv
│   ├── raw_master_hadigaun_merged.csv
│   └── raw_weather_data_hadigaun.csv
│
├── curated/
│   ├── cams_curated.csv
│   ├── durbar_curated.csv
│   ├── embassy_curated.csv
│   ├── hadigaun_curated.csv
│   ├── hadigaun_complete_hourly.csv
│   ├── lalitpur_curated.csv
│   ├── master_hadigaun_curated.csv
│   └── pokhara_curated.csv
│
├── reconstructed/
│   ├── hadigaun_pm25_reconstructed.csv
│   ├── hadigaun_pm25_recon_linear.csv
│   ├── hadigaun_pm25_recon_arima_kalman.csv
│   ├── hadigaun_pm25_recon_bigru.csv
│   ├── hadigaun_pm25_recon_bilstm.csv
│   ├── hadigaun_pm25_recon_brits.csv
│   └── hadigaun_pm25_recon_ensemble.csv
│
├── notebooks/
│   ├── Data_Acquisition.ipynb
│   ├── EDA.ipynb
│   └── reconstruction.ipynb
│
├── data_dictionary.xlsx
├── requirements.txt
└── README.md
```

## Data Sources

### 1. Ground-Based Air Quality Data

Air-quality observations were obtained from [OpenAQ](https://openaq.org/), which aggregates measurements provided by monitoring operators.

| Monitoring location | OpenAQ Location ID | Role |
|---|---:|---|
| Hadigaun, Kathmandu | 2848864 | Primary monitoring location |
| Lalitpur | 6128821 | Contemporary spatial comparison |
| Pokhara | 6118806 | Contemporary spatial comparison |
| Embassy Kathmandu | 3459 | Historical comparison |
| Phora Durbar | 3460 | Historical comparison |

The contemporary Hadigaun, Lalitpur, and Pokhara datasets contain the following variables:

- PM2.5
- PM1
- Temperature
- Relative humidity
- Particle count (0.3 µm channel)

The historical Embassy Kathmandu and Phora Durbar datasets provide PM2.5 observations.

### 2. Meteorological Data

Meteorological data were obtained from the [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api), using the Hadigaun monitoring location coordinates.

The selected weather model was ECMWF IFS, with nearest-grid-cell selection.

The dataset contains 20 hourly meteorological variables, including:

- Temperature, relative humidity, and dew point
- Precipitation and rain
- Wind speed, direction, and gusts
- Surface pressure and mean sea-level pressure
- Total, low, mid, and high cloud cover
- Boundary layer height
- Shortwave, direct, diffuse, and terrestrial radiation
- Sunshine duration

The weather data are model-derived estimates rather than measurements from an instrument located at the monitoring station.

The original weather dataset is retained in `dataset/raw_weather_data_hadigaun.csv` and is used directly in the analysis. Its observations are also incorporated into the Hadigaun master datasets.

### 3. CAMS Atmospheric Data

Supplementary atmospheric data were obtained through the [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api), using the CAMS global domain.

The dataset contains:

- PM2.5
- PM10
- Nitrogen dioxide (NO₂)
- Sulphur dioxide (SO₂)
- Carbon monoxide (CO)
- Aerosol optical depth at 550 nm

CAMS provides model-derived atmospheric estimates and has a substantially coarser spatial representation than the local monitoring stations. Aerosol optical depth is a column-integrated measure and is not directly equivalent to surface PM2.5 concentration.

CAMS is used for supplementary comparison and atmospheric context, and as a complementary regional input in the reconstruction models. It is not a replacement for ground-based observations.

## Dataset Organisation

The repository separates source data, processed datasets, reconstructed datasets, and analysis notebooks.

### `dataset/`

Contains the acquired datasets and the intermediate merged Hadigaun dataset.

The original OpenAQ, weather, and CAMS source files are retained separately. The file `raw_master_hadigaun_merged.csv` is an intermediate dataset combining Hadigaun sensor observations with meteorological data; it is not an untouched source download.

### `curated/`

Contains the processed datasets prepared for analysis.

| Dataset | Rows | Columns | Description |
|---|---:|---:|---|
| Hadigaun | 10,981 | 6 | Primary station observations |
| Hadigaun master | 10,981 | 26 | Hadigaun sensor observations integrated with meteorological variables, retaining sensor timestamps |
| Hadigaun complete hourly | 11,409 | 25 | Complete hourly weather timeline with Hadigaun sensor observations left-joined; missing sensor readings remain blank |
| Lalitpur | 6,000 | 6 | Contemporary spatial comparison |
| Pokhara | 7,783 | 6 | Contemporary spatial comparison |
| Embassy Kathmandu | 19,305 | 2 | Historical PM2.5 observations |
| Phora Durbar | 17,797 | 2 | Historical PM2.5 observations |
| CAMS | 37,200 | 7 | Supplementary atmospheric estimates |

The weather dataset does not have a separate curated CSV. The original weather file is used directly, while the meteorological variables are also included in the curated Hadigaun master datasets.

The two Hadigaun master datasets serve different purposes:

- `master_hadigaun_curated.csv` retains only timestamps with Hadigaun sensor observations. Meteorological variables are joined onto these sensor timestamps.
- `hadigaun_complete_hourly.csv` retains the complete hourly timeline from the weather dataset. Hadigaun sensor observations are left-joined onto this timeline, so hours without corresponding sensor observations remain present with the sensor variables left blank.

The complete hourly dataset contains 11,409 records with no missing hourly timestamps. It provides a continuous meteorological time axis while preserving unavailable sensor observations as missing values rather than artificially filling them.

### `reconstructed/`

Contains the Hadigaun hourly PM2.5 series in which the 428 missing hours (3.75%, 84 gaps) have been reconstructed. These files are derived from `curated/hadigaun_complete_hourly.csv`. The curated files are not modified.

| Dataset | Rows | Columns | Reconstruction method |
|---|---:|---:|---|
| `hadigaun_pm25_reconstructed.csv` | 11,409 | 7 | Combined product: linear interpolation for gaps of 1-2 h, BiGRU + BiLSTM ensemble for gaps of 3 h and longer |
| `hadigaun_pm25_recon_linear.csv` | 11,409 | 8 | Linear interpolation for all gaps (reference) |
| `hadigaun_pm25_recon_arima_kalman.csv` | 11,409 | 8 | ARIMA(2,1,1) with Kalman smoothing for all gaps |
| `hadigaun_pm25_recon_bigru.csv` | 11,409 | 9 | BiGRU for all gaps (two seeds averaged) |
| `hadigaun_pm25_recon_bilstm.csv` | 11,409 | 8 | BiLSTM for all gaps (two seeds averaged) |
| `hadigaun_pm25_recon_brits.csv` | 11,409 | 8 | BRITS for all gaps (single run, literature reference) |
| `hadigaun_pm25_recon_ensemble.csv` | 11,409 | 8 | Average of the BiGRU and BiLSTM models for all gaps |

Column counts include the `datetime_utc` index column. The index is a complete hourly UTC timeline (1 July 2025 to 19 October 2026).

| Column | Present in | Description |
|---|---|---|
| `pm25_original` | all | Original sensor PM2.5 (µg/m³); never altered; blank at the 428 missing hours |
| `pm25_filled` | all | PM2.5 with missing hours reconstructed; identical to `pm25_original` at the 10,981 observed hours |
| `status` | all | Combined file: `observed`, `reconstructed_linear`, `reconstructed_network`, `reconstructed_long`. Method files: `observed`, `reconstructed`, `reconstructed_long` |
| `gap_length` | method files | Length (h) of the real gap containing the hour; 0 for observed hours |
| `thin_context` | all | `True` if another real gap lies within 48 h of the gap, so less observed context was available (combined file: set only for network-filled gaps) |
| `floor_applied` | BiGRU file | `True` for the one hour (26 Sep 2026, 21:00 UTC) where a negative BiGRU estimate was set to the lowest observed value (0.31 µg/m³) |
| `season` | all | Nepal-time season (Winter, Pre-monsoon, Monsoon, Post-monsoon) |
| `split` | all | Partition used in the reconstruction experiments (`train`, `val`, `test`, `buffer`) |

Reconstructed values are model estimates, not measurements. `pm25_original` and `status` must be used to keep observed and reconstructed values distinguishable. The 81 h outage in September 2026 exceeds the gap lengths tested (72 h) and is flagged `reconstructed_long`, with no accuracy claim.

### `data_dictionary.xlsx`

Provides the dataset inventory and variable-level reference information, including descriptions, units, data types, sources, and relevant processing notes.

It contains three sheets:

- `Raw_Datasets`: Inventory and descriptions of the acquired and intermediate raw datasets.
- `Curated_Datasets`: Inventory and descriptions of the processed datasets.
- `Variable_Reference`: Variable-level definitions, units, data types, sources, and processing notes.

The reconstructed datasets are also described in the data dictionary.

### `Data Preparation`

The preparation workflow applies source-specific cleaning and standardisation while retaining the original source datasets.

Key processing decisions include:

- OpenAQ long-format observations are converted into wide-format datasets.
- Column names are standardised across the curated datasets.
- Timestamps retain their original time-zone conventions and are not arbitrarily shifted or rounded.
- Nepal Time (NPT, UTC+05:45) is used for local station observations; UTC timestamps are retained for weather and CAMS data.
- UTC timestamps are used as the alignment key when integrating Hadigaun observations with meteorological data.
- Invalid negative PM2.5 observations in the historical Embassy and Phora Durbar datasets are treated as missing values.
- Zero readings in the Lalitpur and Pokhara datasets are retained.
- The 72 leading CAMS records with missing values across all six atmospheric variables are excluded from the curated CAMS dataset.
- Missing observations in the curated datasets are not artificially filled through imputation or interpolation. Reconstructed values exist only in the separate `reconstructed/` datasets and are flagged.
- Boundary layer height gaps are retained as missing values.
- `master_hadigaun_curated.csv` is formed by joining meteorological observations onto Hadigaun sensor timestamps. Weather-only timestamps do not create additional station records.
- `hadigaun_complete_hourly.csv` uses the complete hourly weather timeline as its reference and left-joins Hadigaun sensor observations. Sensor variables remain blank where observations are unavailable.

Further details about transformations and variable definitions are provided in `data_dictionary.xlsx` and the EDA notebook.

## Reconstruction of Missing PM2.5

The reconstruction stage fills the 428 missing hourly PM2.5 values at Hadigaun and identifies which inputs are worth carrying to the forecasting stage. Reconstruction is retrospective: observations on both sides of a gap may be used.

**Design.**
- The record was split into TRAIN, VALIDATION and TEST inside each Nepal-time season block (70/15/15, with 120 h buffers), before any artificial gap was created. All four seasons are represented in TEST.
- Artificial gaps of 1, 3, 6, 12, 24, 48 and 72 h were created in genuine observations (534 fixed TEST gaps). PM2.5 is visible to every method only within 48 h on each side of the gap; weather and CAMS are visible throughout.
- Baselines: linear interpolation, PCHIP, and ARIMA(2,1,1) with Kalman smoothing. Models: BiGRU, BiLSTM (one bidirectional layer, 64 units per direction, predicting a gated correction to linear interpolation) and BRITS.
- Input configurations: A (PM2.5 and mask), B (+ Open-Meteo weather), C (+ hourly CAMS PM2.5), D (+ CAMS indicators and local CAMS-sensor difference), and a lean selected set E.

**Headline results (TEST MAE, µg/m³).** Pooled over 534 gaps: linear interpolation 8.0, ARIMA/Kalman 7.8, BiGRU and BiLSTM with configuration E 5.8, BRITS 7.1. For 12 to 48 h gaps, the E networks reach 6.7 to 7.9 against 10.8 to 11.6 for linear interpolation. For 1 h gaps, linear interpolation is as accurate as the networks. The benefit of weather and CAMS is concentrated in winter. Reconstructions are smoothed, and high-pollution episodes are underestimated.

**Selected inputs (configuration E).** PM2.5 with its observation mask; hourly CAMS PM2.5; hourly temperature, relative humidity, precipitation, cloud cover, wind gusts and mean sea-level pressure; precipitation sums over 3 and 7 days, 7-day cloud cover and temperature means, 3-day gust mean, and CAMS 24 h and 7-day means. These were selected for reconstruction and are to be re-evaluated against a lagged-PM2.5 baseline in the forecasting stage.

**Limitations.** The record covers about one annual cycle, so each season is a single realisation. Few independent long gaps are available (13 at 72 h). Design choices were made on validation gaps. BRITS is a compact single-run reference implementation. Further details are in the notebook and the project report.

## Notebooks

### 1. `Data_Acquisition.ipynb`

Contains the data acquisition workflow for retrieving the required air-quality, meteorological, and atmospheric datasets.

### 2. `EDA.ipynb`

Contains the exploratory data analysis and dataset assessment, including:

- Data quality and completeness assessment
- Descriptive statistics
- Spatial comparisons between monitoring locations
- Temporal and seasonal pollution patterns
- Daily and weekly variation
- Relationships between air quality and meteorological variables
- Lag, persistence, and CAMS comparisons
- High-pollution episode identification and analysis

### 3. `reconstruction.ipynb`

Contains the reconstruction of missing PM2.5 observations, including:

- Season-wise TRAIN / VALIDATION / TEST partitioning and artificial-gap generation
- Baselines (linear, PCHIP, ARIMA with Kalman smoothing)
- Weather and CAMS feature construction (trailing windows, TRAIN-only scaling)
- BiGRU, BiLSTM and BRITS training, input-configuration comparison (A to E) and ablation experiments
- Evaluation by gap length and season (MAE, RMSE, relative error, bootstrap intervals), preservation of rapid changes and high-pollution episodes
- Reconstruction of the real gaps and export of the files in `reconstructed/`

## Environment Setup

Python dependencies are listed in `requirements.txt`.

To set up the environment:

```bash
git clone <repository-url>
cd Nepal-Air-Quality-Monitoring

pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebooks from the `notebooks/` directory.

## Important Notes

- Ground-based observations, meteorological estimates, and CAMS estimates have different sources, measurement characteristics, and spatial representations. They should not be treated as interchangeable.
- Particle-count measurements are retained as reported by the source; their magnitude and precise size interpretation should be considered alongside the source metadata.
- Missing values are preserved in the curated datasets where observations are unavailable rather than replaced with fabricated measurements.
- `hadigaun_complete_hourly.csv` provides complete hourly coverage across its recorded period. Missing sensor observations are preserved as blank values rather than imputed or interpolated.
- The complete hourly dataset contains 11,409 hourly timestamps; this does not imply that sensor observations are available for every hour.
- Reconstructed values in `reconstructed/` are model estimates and must not be treated as measurements. Forecasts should be evaluated only against observed values, and reconstructed hours should be identified with the `status` column.
- A reconstructed value uses observations on both sides of its gap (up to 48 h after it), so it contains information from after the gap. This is acceptable for retrospective reconstruction but must be handled explicitly when the series is used for forecasting.
- Reconstructions are smoothed and underestimate high-pollution episodes; they should not be used to quantify peak concentrations.
- Exploratory relationships and correlations do not establish causation.
- The current analysis does not constitute a validated forecasting model or a completed edge-deployment system.
