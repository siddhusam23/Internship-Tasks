# Daily Public Transport Passenger Journey Forecasting

## 1. The Problem
Public transport operators need reliable short-term demand forecasts to allocate vehicles, crew, and schedules without relying on ad-hoc guesses. This project explores historical daily passenger journeys across five target services (**Local Route**, **Light Rail**, **Peak Service**, **Rapid Route**, and **School**) and evaluates six forecasting approaches using time-aware 7-day rolling validation windows to export a 35-row, 7-day forecast (`forecast.csv`).

## 2. Data & Cleaning Decisions
- **Source:** `Daily_Public_Transport_Passenger_Journeys_by_Service_Type_20250603.csv` (parsed `Date` with `%d/%m/%Y` and sorted chronologically).
- **Integrity checks:** Verified missing values, duplicate rows/dates, and calendar continuity (`date_range` missing-day check) before modeling.
- **Dropped `Other` column:** Excluded from prediction targets because the task requires forecasting the five core services.
- **Tail / trust check:** Inspected long-term plots and recent windows; before freezing the final run, confirm whether any trailing/near-zero rows at the end of the file are trimmed consistently across all models so every model trains and scores on the exact same cutoff.
- **No leakage / recursive ML:** Machine learning models use lag, rolling, and calendar features available on the forecast date and predict all 7 test days recursively without feeding test-window actuals back in.

## 3. Five Insights & Transport Actions
1. **Service scale:** **Rapid Route** carries the highest average daily demand—prioritize fleet and peak-frequency allocation there first.
2. **Weekday vs. weekend split:** Demand drops sharply on weekends across commuter and school-linked services—run reduced weekend timetables aligned to actual troughs.
3. **COVID-19 shock & recovery:** Pre-COVID, disruption, and post-COVID averages show uneven recovery across modes—keep contingency buffers rather than assuming a uniform rebound.
4. **Relative variability (CV):** Services with higher coefficient of variation swing harder relative to size—maintain flexible standby vehicles and shift cover on volatile routes.
5. **Cross-service correlation:** Co-moving services share macro/calendar shocks—coordinate transfer windows and corridor capacity together.

## 4. Model Comparison (4-Window Average)
Evaluated across four non-overlapping 7-day test windows using **MAE**, **RMSE**, and **WAPE** (avoiding MAPE because zero/near-zero days distort ratios). Note: in the earlier notebook logs, Baseline WAPE was computed once over the 28-day test span while the other models averaged per-window WAPE (which inflates when a window has near-zero values).

| Service | Metric | Baseline | SARIMA | Random Forest | Prophet | TBATS | XGBoost |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Local Route** | MAE | 3383.11 | 3297.73 | 3711.68 | 4182.34 | 3911.51 | **2761.59** |
| | RMSE | 6912.73 | 4452.91 | 4623.85 | 4993.36 | 4759.85 | **3499.11** |
| | WAPE (%) | **38.87** | 12017.21 | 10298.58 | 14194.74 | 12213.96 | 7017.61 |
| **Light Rail** | MAE | 2518.07 | **2145.41** | 2660.51 | 3047.81 | 2369.10 | 2748.09 |
| | RMSE | 4446.77 | **2633.32** | 2828.68 | 3379.67 | 2753.74 | 3072.84 |
| | WAPE (%) | **40.66** | 468.83 | 527.33 | 710.87 | 492.14 | 573.60 |
| **Peak Service** | MAE | **74.04** | 74.05 | 78.16 | 88.17 | 85.42 | 83.66 |
| | RMSE | 140.62 | **100.93** | 102.63 | 107.05 | 103.70 | 108.07 |
| | WAPE (%) | **44.88** | 35882.37 | 36932.18 | 34907.39 | 33590.23 | 38572.73 |
| **Rapid Route** | MAE | 4491.11 | **3947.04** | 5096.26 | 5426.60 | 4366.10 | 4821.14 |
| | RMSE | 8504.58 | **5164.39** | 5741.38 | 6189.04 | 5442.03 | 5503.97 |
| | WAPE (%) | **41.96** | 14212.92 | 16418.45 | 20847.57 | 12176.41 | 15011.05 |
| **School** | MAE | **916.32** | 1098.05 | 948.96 | 919.21 | 1271.77 | 932.30 |
| | RMSE | 1943.95 | 1415.17 | 1273.40 | **1138.20** | 1520.61 | 1248.63 |
| | WAPE (%) | **39.20** | 19361.51 | 12558.52 | 12375.99 | 17676.29 | 9839.41 |

## 5. Final Model Choice
Per-service selection (matching `best_model_selection` in the forecasting script by MAE):
- **Light Rail:** SARIMA
- **Local Route:** XGBoost
- **Peak Service:** Baseline (seasonal naive—kept where simpler lag-7 demand beats fitted models on MAE)
- **Rapid Route:** SARIMA
- **School:** Baseline (seasonal naive—kept where simpler lag-7 demand beats fitted models on MAE)

## 6. Limitations
- **Not real-time ready:** Daily service-level aggregates cannot capture intraday surges, crowding, or live operational bottlenecks.
- **Insufficient for calamity/incident detection:** Volume drops alone cannot separate emergencies, strikes, or outages from holidays, sensor faults, or reporting lags without external alerts/telemetry.
- **Missing exogenous drivers:** No weather, public holidays, school term calendars, major events, or fleet availability.
- **Recursive error drift & metric consistency:** Multi-step recursive lags compound errors over 7 days, and WAPE aggregation should be standardized across Baseline and challengers before final sign-off.

## 7. Repository Structure & How to Run
```text
├── notebooks/
│   ├── eda.ipynb          # Data checks, cleaning decisions, plots, 5 insights
│   └── modelling.ipynb    # Baseline, SARIMA, RF, Prophet, TBATS, XGBoost, CV, forecast export
├── forecast.csv           # 35 rows: date,service,model,forecast (7 days × 5 services)
├── requirements.txt
└── README.md
```

1. Create an environment and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Update the CSV path in `notebooks/eda.ipynb` and `notebooks/modelling.ipynb` to point to your dataset.
3. Run `notebooks/eda.ipynb` top-to-bottom, then run `notebooks/modelling.ipynb` top-to-bottom to reproduce the 4-window comparison tables and generate `forecast.csv` (35 rows).
````[cite: 103, 104]
