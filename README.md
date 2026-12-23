
# ADVANCED STATISTICAL INFERENCE AND ANOMALY DETECTION IN JOHOR, MALAYSIA

Johor Climate Analytics (GA2 — Shiny Dashboard)

An interactive **R Shiny** web application (`app.R`) for exploring daily climate data in the Johor Bahru area (NASA POWER MERRA-2, 2000–2024), fitting distributions via Maximum Likelihood Estimation (MLE), comparing Wald and profile likelihood confidence intervals, and inspecting model diagnostics.

## Repository Contents (GA2)

* `app.R` — Contains the full Shiny app logic (UI, server, data cleaning and preprocessing, distribution definitions, MLE optimization, profile likelihood CIs, and diagnostics).
* `johor_climate.csv` — Daily Johor Bahru climate dataset (loaded with a relative path in `app.R`).
* `renv.lock` — R package dependency lockfile for the GA2 repository.

## Data Cleaning & Data Dictionary (Included in `app.R`)

All data cleaning steps and the core field definitions are **already built directly into `app.R`** (no separate preprocessing script is required to run the dashboard):

* **Cleaning & transformations inside `app.R`:**
  * Reads `johor_climate.csv` with `skip = 12` and `na.strings = '-999'`.
  * Renames columns to `Year`, `Temperature`, `Precipitation`, `WindSpeed`, and `Humidity`.
  * Constructs `Date` from `Year` and `DOY`, derives `Month`, assigns `Season` (`Northeast Monsoon`, `Southwest Monsoon`, `Inter-monsoon`), and sorts by `Date`.
  * Filters finite values and enforces reactive distribution constraints (e.g., excluding non-positive values for `Gamma`/`Weibull`, scaling `Humidity` to `[0, 1]` for `Beta`, and rendering the dataset in the **Overview** tab).

| Field | Source Column | Type / Unit | Description |
| :--- | :--- | :--- | :--- |
| `Date` | `YEAR`, `DOY` | `Date` | Daily observation date (2000–2024) |
| `Year` | `YEAR` | Integer | Calendar year |
| `Month` | Derived from `Date` | Ordered factor | Observation month |
| `Season` | Derived from `Date` | Character | Monsoon season (`Northeast Monsoon`, `Southwest Monsoon`, `Inter-monsoon`) |
| `Temperature` | `T2M` | Numeric | Air temperature at 2m |
| `Precipitation` | `PRECTOTCORR` | Numeric | Bias-corrected precipitation |
| `WindSpeed` | `WS10M` | Numeric | Wind speed at 10m |
| `Humidity` | `RH2M` | Numeric (%) | Relative humidity at 2m (divided by 100 for `Beta` fits) |

## How to Run Locally

1. **Clone or download the GA2 repository** and confirm `app.R`, `johor_climate.csv`, and `renv.lock` are in the same directory.
2. **Open R or RStudio** and set the working directory to the repository root:
   ```r
   setwd("path/to/STS3409_N_Johor_Shiny")
