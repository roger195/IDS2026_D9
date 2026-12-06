# Radar speed signs in Tartu: when and where do drivers speed? (D9)

**Authors:** Sandra Karo, Ain Tamm, Roger Pärtelsohn 

Project for the course LTAT.02.002 Introduction to Data Science, University of Tartu, autumn 2026.

## Motivation

Tartu has radar speed signs ("Sinu kiirus") that show drivers their speed and record every passing vehicle. The Tartu City Government's traffic management department wants to reduce speeding on a limited budget. It has to decide where to add traffic-calming measures and where to move the signs next. The municipal police could use the same information to plan speed checks for high-risk times.

## Goal

1. Find on which days, at which hours, in which months and at which signs speeding is most common.
2. Find which conditions are linked to speeding: the speed limit, the time and the weather.
3. Predict in advance whether the average speed at a sign in a given hour will exceed the speed limit, so that checks can be planned ahead.

## Data

| Dataset | Source | What it contains |
|---|---|---|
| Radar sign measurements, 2025–2026 | Tartu City Government, sent to us on request. Also published on the [Tartu open data portal](https://avaandmed-tartu.hub.arcgis.com/datasets/Tartu::uus-kiirustablood-kuvamine/explore) | About 34 million rows, one row per passing vehicle: date, time, sign label, measured speed |
| Sign information (`TV_kiirustabloo.csv`) | Tartu open data portal | Sign label, location, speed limit, status |
| Hourly weather, 2025–2026 | [Estonian Environment Agency](https://www.ilmateenistus.ee/kliima/ajaloolised-ilmaandmed/) | Air temperature, wind speed, precipitation, sunshine duration |

The raw data is not in this repository because it is too large (see `.gitignore`). We keep it in [MotherDuck](https://motherduck.com/), a cloud DuckDB service, so that no one has to download the full dataset.

## What is in which file

| File | What it does |
|---|---|
| `import_radar_info.ipynb` | Loads the sign information (`TV_kiirustabloo.csv`) into MotherDuck as `radarid_db` and shares it as `radarid_share`. |
| `data_prep.ipynb` | Part 1: builds a DuckDB database from the raw radar CSV files and uploads it to MotherDuck (`idsprojectdb`, shared as `idsproject_share`). Part 2: cleans the weather data and joins it to the hourly table (`hourly_with_weather`, shared as `hourly_with_weather_share`). The section marked OLD is an earlier version, kept for reference. |
| `hourly_aggregation.ipynb` | Aggregates the raw rows into one row per sign per hour (`hourly_db`): passer count, average, median, 85th percentile and maximum speed, and the number and share of speeders. |
| `prediction_and_analysis.ipynb` | Helper code for model analysis (feature importances). |
| `IDS2026_HW07/` | Homework 7: business understanding and data understanding. |
| `IDS2026_HW10/` | Homework 10: final data preparation, train/test split, baseline, decision tree, evaluation and the first versions of the poster graphs. |

## Cleaning rules

- Speeds below 5 km/h or above 150 km/h are dropped as measurement errors or atypical vehicles.
- A vehicle counts as a speeder if its speed is more than 6 km/h over the limit. This allows for 4 km/h of measurement uncertainty and the tolerance that speed cameras use.
- Weather data: decimal commas are converted to decimal points, duplicate hours are merged (keeping the larger value), short gaps are filled by interpolation, and UTC timestamps are converted to Tallinn local time before joining.
- `weekday`: Monday = 0.

## How to repeat the analysis

1. Install Python 3 with `duckdb==1.5.6` (this exact version), `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `xgboost` and `jupyter`.
2. Create a MotherDuck account, generate an access token and save it in the environment variable `MOTHERDUCK_TOKEN`. Team members can join your MotherDuck organisation and use the existing shares, then go straight to step 7.
3. Put the raw data into a local `data/` folder:
   - the radar CSV files in `data/Kiirustablood_arhiiv_2/` (one file per sign; the file name is the sign label),
   - `TV_kiirustabloo.csv`,
   - the weather files `air-temperature-2526.csv`, `wind-speed-2526.csv`, `percipitation-2526.csv` and `sunshine-duration-2526.csv`.
4. Run `import_radar_info.ipynb` to create `radarid_db` and `radarid_share`.
5. Run part 1 of `data_prep.ipynb` ("Creating a database") to create `idsprojectdb` and `idsproject_share`. This code is stored in Markdown cells because it only needed to run once. Change them into code cells to run it again.
6. Run `hourly_aggregation.ipynb` to create `hourly_db`, then part 2 of `data_prep.ipynb` ("Adding weather data") to create `hourly_with_weather` and `hourly_with_weather_share`.
7. Run `IDS2026_HW10/IDS2026_HW10.ipynb`. It loads `hourly_with_weather_share.main.all_data` (153,683 sign-hours after dropping rows with missing values), splits the data by time (training before 1 May 2026, testing from 1 May 2026), and trains and evaluates the models.

## Results so far

About 22% of all measured vehicles drove more than 6 km/h over the limit. Speeding is most common at night and on weekend mornings: about 28–30% of vehicles on Saturdays and Sundays between 4 and 6 am. It is least common in the weekday evening rush hour, at about 18–19% between 4 and 6 pm. It also varies a lot between signs, from about 1% at `1_pollu` to about 42% at `1_vaike_kaar` and `2_pohja_pst`.

The prediction target is whether the hourly average speed at a sign exceeds the speed limit. On the test period, a baseline that always predicts "exceeds" got an F1 score of 0.63. A decision tree (depth 3) using the hour, weekday, month and speed limit got 0.49. The decision tree does not yet beat the baseline.
