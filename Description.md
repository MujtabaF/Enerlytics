# Enerlytics (ClimaZoneAI) — Technical Description

## Purpose

**Enerlytics** (product name **ClimaZoneAI** in UI and docs) is a **renewable energy analytics and forecasting** system for **Canadian cities**, built from **NOAA GHCN-style** historical weather data. It computes **normalized indices** for **solar**, **wind**, and **hydro** potential, aggregates a **Renewable_Score**, and forecasts future scores using **Prophet**, **XGBoost**, and an **ensemble**. The project supports:

1. A **Streamlit** interactive app (`app.py`)
2. A **static HTML** dashboard pipeline (`generate_html_dashboard.py`, `web/dashboard.html`) for offline/demo hosting

Use this for **data science**, **time series**, **Python visualization**, and **environmental / energy** domain interviews.

---

## Data pipeline (conceptual)

Described in `README.md`:

1. **Ingest** long-format cleaned CSV (e.g. `data/cleaned_data_with_city_filled.csv` — 100k+ rows)
2. **`src/prepare_data.py`** — reshapes **long → wide** (`processed_wide_format.csv`)
3. **`src/compute_indices.py`** — engineers features and **normalized indices** (`processed_indices.csv`)
4. Supporting modules: `src/data_processing.py`, `src/prepare_data.py`, `src/rank_top_cities.py`, `src/visualization_dashboard.py`, `src/forecast_model.py` (consult each for exact steps)

**Streamlit app** expects at minimum `data/processed_indices.csv` with parsed `date` column and columns such as `province`, `city`, and index columns.

### On-the-fly index computation (`app.py` → `compute_indices_on_the_fly`)

If `Renewable_Score` missing:

- Ensures weather columns `PRCP`, `TAVG`, `AWND`, `WSF2`, `SNOW`, `SNWD` exist (default 0)
- **Raw signals:**  
  - `Solar_raw = TAVG - (PRCP / 10)`  
  - `Wind_raw = (AWND + WSF2) / 2`  
  - `Hydro_raw = PRCP + SNOW + SNWD`
- **MinMaxScaler** per column → `Solar`, `Wind`, `Hydro` in [0,1]
- **`Renewable_Score`** = row-wise **mean** of Solar, Wind, Hydro

(The full offline pipeline in `compute_indices.py` may use richer logic — e.g. percentile scaling, monthly hydro aggregation per README “Learning Highlights”.)

---

## Forecasting models (`models/`)

### `ProphetForecast` (`prophet_model.py`)

- Facebook **Prophet** for **seasonality and trend** in `Renewable_Score` (and per-energy-type forecasts in breakdown chart)
- `predict(days, include_uncertainty=True)` can yield confidence intervals used in Plotly bands for short horizons

### `XGBoostForecast` (`xgboost_model.py`)

- **Gradient boosting** for short-horizon / feature-driven variation
- `predict_future(df, days)` produces aligned future dataframe
- **`get_feature_importance()`** exposed in Streamlit “Model Insights” tab

### `EnsembleForecaster` (`ensemble_model.py`)

- Trains **both** Prophet and XGBoost
- **`predict(df, days_ahead)`** merges forecasts on `date` and applies **normalized weights** (default 0.5 / 0.5) to combined `forecast` column
- Positioned as **recommended** line in charts

---

## Streamlit application (`app.py`) — behavior

### Configuration

- `st.set_page_config` — wide layout, sidebar expanded, title “ClimaZoneAI”
- Injects custom **CSS** for headers and metric cards
- `sys.path` augmented with `src` and `models`

### Caching

- `@st.cache_data` for CSV loads (`load_processed_data`, `load_wide_format_data`)
- `@st.cache_resource` for **`train_models(city_data)`** — fits Prophet, XGBoost, Ensemble **per cached city slice** (performance vs freshness tradeoff)

### Sidebar controls

- **Province** and **City** select boxes (filtered lists)
- **Forecast horizon:** 30 / 120 / 365 days mapped to integer days
- Toggles: show Prophet, XGBoost, Ensemble on charts / metrics

### Tabs

1. **Historical Analysis**  
   - Metrics: row count, mean Solar/Wind/Hydro (last 30 days)  
   - Plotly: Renewable_Score time series; 3-row subplot for indices; bar breakdown; textual summary (date range, max score date)

2. **Forecast**  
   - Trains models on `city_data` (requires ≥30 rows)  
   - **`plot_forecast_comparison`:** last 90 days history + each model’s forecast; **aggregates** long horizons to **monthly averages** for readability; Prophet CI only for ≤30 days  
   - **`plot_energy_breakdown_forecast`:** for Solar/Wind/Hydro, temporarily renames target column to `Renewable_Score`, trains **separate Prophet** per type, aggregates similarly  
   - Download **CSV** of ensemble forecast

3. **Model Insights**  
   - XGBoost feature importance bar chart (Plotly Express)  
   - Static explanation of model strengths  
   - **Data quality:** `%` missing per column

### Plotly aggregation helper (`aggregate_forecast_data`)

- ≤30 days: daily points  
- Longer: group by **month period**, `forecast` mean, first date in month as x

---

## Static HTML path (`generate_html_dashboard.py`, `web/dashboard.html`)

- README positions **Plotly.js** + vanilla JS + responsive CSS
- **No server** required once `dashboard.html` is built — suitable for GitHub Pages / Netlify
- `run_project.sh` / `.bat` orchestrate pipeline end-to-end

---

## Other scripts

- **`src/rank_top_cities.py`** — ranking / leaderboard logic over processed data
- **`src/visualization_dashboard.py`** — auxiliary plotting or export
- **`src/forecast_model.py`** — may wrap or prototype forecasting outside Streamlit
- **Package init files:** note `_init_.py` vs `__init__.py` typo in tree — Python may not treat `_init_.py` as a package marker; rely on `sys.path` as in `app.py`

---

## Dependencies (typical)

- **pandas**, **numpy**, **scikit-learn**
- **plotly** (Python + JS in static build)
- **streamlit**
- **prophet**, **xgboost** (may need **libomp** on macOS per README)
- **openpyxl** or similar if Excel export exists elsewhere

---

## How to summarize by role

- **Data scientist:** Feature engineering from weather → indices; triple-model comparison; horizon-aware aggregation; missing-data transparency
- **ML engineer:** Prophet + XGBoost + weighted ensemble; cached training in Streamlit; optional HTML export pipeline
- **Visualization:** Plotly subplots, dual-axis narrative, downloadable forecasts
- **Domain:** Renewable potential proxy metrics, Canadian geographic coverage (231 cities in marketing copy)

---

## Caveats

- Streamlit **re-trains** models per session/cache key — not the same as a batch-trained production model service
- Ensure you distinguish **README methodology** (percentile scaling, monthly hydro) from **simplified** `compute_indices_on_the_fly` in Streamlit
- Large `web/dashboard.html` artifact may be git-LFS or heavy — check before committing
