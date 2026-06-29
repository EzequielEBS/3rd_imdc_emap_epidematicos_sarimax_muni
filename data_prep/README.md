# Data Preparation Pipeline

Scripts in this folder turn the raw Mosqlimate/DATASUS extracts in `raw_data/` into the city-level, modeling-ready tables in `processed_data/` that `sarimax/src/model_sel.r`, `sarimax/src/fit.r`, and `sarimax/src/sub_pred.r` read directly. **Run them in order** from the repository root (each step writes the input the next step expects):

| Order | Script | Reads | Writes | Purpose |
|---|---|---|---|---|
| 1 | `prep_climate.r` | `raw_data/climate.csv.gz` | `processed_data/climate/climate.csv.gz` | Gap-fills climate series for island municipalities (no weather coverage of their own) by copying their nearest mainland neighbor's series under the island's geocode (`sf`/`geobr` centroid distance). |
| 2a | `merge_dengue.r` | `raw_data/dengue.csv.gz`, `processed_data/climate/...`, `raw_data/environ_vars.csv.gz`, `raw_data/ocean_climate_oscillations.csv.gz`, `raw_data/datasus_population_2001_2025.csv.gz`, `raw_data/map_regional_health.csv` | `processed_data/dengue/dengue_merged.csv.gz` | Left-joins dengue cases with climate (by geocode+epiweek), environmental attributes (by geocode+uf_code), ocean-climate indices (by epiweek), and population (by geocode+year, extrapolated to 2026). |
| 2b | `merge_chikungunya.r` | same as 2a, chikungunya | `processed_data/chikungunya/chikungunya_merged.csv.gz` | Identical procedure to `merge_dengue.r`, for chikungunya. |
| 3 | `handle_na.r` | the two `*_merged.csv.gz` files | overwrites them in place | Linearly interpolates remaining gaps in ENSO/IOD/PDO (`zoo::na.approx`); these are the only systematic missing values left after the merge step. |
| 4 | `agg_data_uf.r` | the two `*_merged.csv.gz` files | `processed_data/<disease>/<disease>_<UF>_agg.csv.gz` (one per state, both diseases) | Legacy/optional: aggregates city-level rows up to state (UF) level (sums cases, averages weather, takes the modal Köppen/biome), then engineers 4/8/12/16-week lagged and 3/6/9/12-month rolling-mean versions of every weather covariate. Espírito Santo (`ES`) is excluded. **Not read by this repository's city-level pipeline** — its output is only used if `run_model_selection()` is called with the optional `state` argument. |
| 5 | `sel_cities.r` | the two `*_merged.csv.gz` files | `processed_data/<disease>/sel_cities/<disease>_<geocode>.csv.gz` (one per focal city) | Extracts the fixed list of focal cities — `cities_dengue` (15 geocodes) and `cities_chikungunya` (10 geocodes) — that this repository actually models and submits. |
| 6 | `summarise_sel_cities.r` | the per-city `*.csv.gz` files from step 5 | `processed_data/<disease>/sel_cities/<disease>_<geocode>_agg.csv.gz` | Renames `casos`→`cases` and `population`→`pop`, then engineers the same 4/8/12/16-week lagged and 3/6/9/12-month rolling-mean covariates as `agg_data_uf.r`, computed directly on each city's own series (no cross-city aggregation needed — one city, one row per epiweek). **This is the final modeling input** read by `model_sel.r`, `fit.r`, and `sub_pred.r`. |

## Key columns produced

The city-level files (`processed_data/<disease>/sel_cities/<disease>_<geocode>_agg.csv.gz`, from step 6 above) carry:

- `cases`: weekly probable case count (response variable) for that single city (`casos` renamed).
- `temp_min`, `temp_med`, `temp_max`, `precip_min`, `precip_med`, `precip_max`, `pressure_min`, `pressure_med`, `pressure_max`, `rel_humid_min`, `rel_humid_med`, `rel_humid_max`, `thermal_range`, `rainy_days`: the city's own weekly climate values (no `_mean` suffix — there is nothing to average across, unlike the state-level path).
- `<var>_lag{4,8,12,16}`: the same climate variables lagged by 4–16 weeks.
- `<var>_mean_{3,6,9,12}mo`: rolling means of the same variables over 3–12 months, lagged by one period so no current-week information leaks in.
- `enso`, `iod`, `pdo`: ocean-climate oscillation indices (national scale).
- `koppen`, `biome`: climate classification / biome of that city (categorical; not currently used as model regressors, only carried through for reference).
- `pop`: city population (`population` renamed).
- `train_1..4`, `target_1..4`: boolean indicators defining the four train/forecast splits used throughout `sarimax/`. See the root `README.md`, Section 6 ("Data Usage Restriction"), for exactly how these map to the EW25→EW41/EW40 challenge rule.

The legacy state-level files from `agg_data_uf.r` (`processed_data/<disease>/<disease>_<UF>_agg.csv.gz`) use the `_mean`/`_mean_lag*`/`_mean_mean_*mo` naming instead, since those columns really are averages across a state's cities — see that script's source for the exact list.

## Re-running the pipeline

```r
source("data_prep/prep_climate.r")
source("data_prep/merge_dengue.r")
source("data_prep/merge_chikungunya.r")
source("data_prep/handle_na.r")
source("data_prep/agg_data_uf.r")        # legacy/optional, state-level only
source("data_prep/sel_cities.r")         # city-level extraction (required)
source("data_prep/summarise_sel_cities.r")  # city-level feature engineering (required)
```

Required R packages: `tidyverse`, `lubridate`, `aweek`, `zoo`, `runner`, `sf`, `geobr` (see the root README's "Libraries and Dependencies" section).
