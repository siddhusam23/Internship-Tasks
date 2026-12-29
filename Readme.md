# Daily Public Transport Passenger Journey Forecasting

> A time-series forecasting project that analyses daily public transport passenger journeys and compares six forecasting models to predict demand across five service types.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Environment-Jupyter%20Notebook-orange?logo=jupyter)
![Forecast](https://img.shields.io/badge/Forecast-7%20Days-success)

---

## Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Dataset](#-dataset)
- [Data Cleaning and Preparation](#-data-cleaning-and-preparation)
- [Exploratory Data Analysis and Key Insights](#-exploratory-data-analysis-and-key-insights)
- [Forecasting Models](#-forecasting-models)
- [Model Evaluation](#-model-evaluation)
- [Final Model Selection](#-final-model-selection)
- [Forecast Output](#-forecast-output)
- [Limitations](#%EF%B8%8F-limitations)
- [Repository Structure](#%EF%B8%8F-repository-structure)
- [Installation and Execution](#%EF%B8%8F-installation-and-execution)
- [Important Implementation Notes](#-important-implementation-notes)

---

## 📌 Project Overview

Public transport operators need reliable short-term passenger demand forecasts to allocate vehicles, manage staff, and plan service schedules efficiently.

This project analyses historical daily passenger journeys across five public transport service types:

- **Local Route**
- **Light Rail**
- **Peak Service**
- **Rapid Route**
- **School**

Six forecasting approaches are evaluated using four non-overlapping 7-day validation windows. The project compares model performance, selects the best-performing model for each service, and generates a seven-day passenger journey forecast.

---

## 🎯 Objectives

- Analyse historical passenger journey patterns across five transport services.
- Identify weekday and weekend demand differences.
- Examine the impact of COVID-19 on passenger demand.
- Measure service-level variability and correlations.
- Implement and compare six time-series forecasting models.
- Select the best-performing forecasting model for each service.
- Generate a seven-day forecast containing 35 predictions.

---

## 📊 Dataset

**Dataset file:** `Daily_Public_Transport_Passenger_Journeys_by_Service_Type_20250603.csv`

| Dataset Detail | Description |
| :--- | :--- |
| Number of records | 1,918 daily records |
| Start date | 1 July 2019 |
| End date | 29 September 2024 |
| Frequency | Daily |
| Target services | 5 |
| Forecast horizon | 7 days |

The `Other` column was excluded because the forecasting task focuses on the five core service types listed above.

---

## 🧹 Data Cleaning and Preparation

The following preprocessing and integrity checks were performed:

- Parsed the `Date` column using the `%d/%m/%Y` date format.
- Sorted the dataset chronologically.
- Checked missing values across all columns.
- Checked duplicate rows and duplicate dates; both checks returned zero.
- Checked calendar continuity using a complete daily date range; no missing calendar dates were identified.
- Removed the `Other` column from the forecasting targets.
- Created weekday and weekend classifications for demand analysis.
- Classified historical observations into **Pre-COVID**, **COVID**, and **Post-COVID** periods for comparison.

> The five target service columns contained no missing values. The `Other` column contained 20 missing values.

---

## 🔍 Exploratory Data Analysis and Key Insights

### 1. Service Demand Scale
**Rapid Route** has the highest average daily passenger demand at approximately **12,597 passengers**, followed by **Local Route** at approximately **9,891 passengers**.

- **Transport action:** Prioritise fleet allocation and service frequency for Rapid Route, followed by Local Route.

### 2. Weekday vs. Weekend Demand
Passenger demand is significantly higher on weekdays than on weekends.

| Service | Weekday Average | Weekend Average |
| :--- | :---: | :---: |
| Local Route | 12,755 | 2,732 |
| Rapid Route | 15,297 | 5,847 |
| School | 3,294 | Almost zero |

- **Transport action:** Consider reduced weekend schedules and allocate additional vehicles during weekday demand peaks.

### 3. COVID-19 Impact
The comparison between Pre-COVID and COVID periods shows a significant decline in passenger journeys across all five services.

| Service | COVID-Period Change |
| :--- | :---: |
| Local Route | -38.01% |
| Light Rail | -46.16% |
| Peak Service | -54.06% |
| Rapid Route | -48.51% |
| School | -20.81% |

- **Transport action:** Maintain contingency capacity and use service-specific recovery patterns when planning schedules.

### 4. Passenger Demand Variability
The coefficient of variation (CV) measures demand variability relative to average demand:

- **School:** approximately `106.04%`
- **Peak Service:** approximately `87.17%`
- **Light Rail:** approximately `46.50%`

- **Transport action:** Maintain flexible vehicle and staffing arrangements for services with higher demand variability.

### 5. Cross-Service Correlation
The strongest observed relationship is between **Light Rail** and **Rapid Route**, with a Pearson correlation of approximately **0.968**.

- **Transport action:** Coordinate capacity planning and passenger transfer arrangements between services with strongly correlated demand.

---

## 🤖 Forecasting Models

Six forecasting approaches were implemented and compared:

| Model | Description |
| :--- | :--- |
| **Baseline** | Seasonal naive forecasting |
| **SARIMA** | Seasonal Autoregressive Integrated Moving Average |
| **Random Forest** | Tree-based machine learning model |
| **Prophet** | Time-series forecasting model |
| **TBATS** | Exponential smoothing model for complex seasonality |
| **XGBoost** | Gradient-boosted tree-based machine learning model |

- The evaluation uses **four consecutive, non-overlapping 7-day test windows**, covering the final 28 historical days.
- Machine-learning forecasts use **lag, rolling, and calendar features**.
- Multi-step predictions are generated **recursively** so that test-window actual values are not fed back into subsequent predictions.

---

## 📈 Model Evaluation

The models were evaluated using:

- **MAE:** Mean Absolute Error
- **RMSE:** Root Mean Squared Error
- **WAPE:** Weighted Absolute Percentage Error
- **F1 Score:** Used separately to evaluate the direction of passenger-demand movement

### Per-Service Model Comparison

| Service | Metric | Baseline | SARIMA | Random Forest | Prophet | TBATS | XGBoost |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Local Route** | MAE | 3383.11 | 3297.73 | 3711.68 | 4182.34 | 3911.51 | **2761.59** |
| | RMSE | 4837.22 | 4452.91 | 4623.85 | 4993.36 | 4756.29 | **3499.11** |
| | WAPE (%) | 12685.23 | 12017.21 | 10298.58 | 14194.74 | 12362.64 | **7017.61** |
| **Light Rail** | MAE | 2518.07 | **2145.41** | 2660.51 | 3047.81 | 2369.10 | 2748.09 |
| | RMSE | 3197.33 | **2633.32** | 2828.68 | 3379.67 | 2753.74 | 3072.84 |
| | WAPE (%) | 575.51 | **468.83** | 527.33 | 710.87 | 492.14 | 573.60 |
| **Peak Service** | MAE | **74.04** | 74.05 | 78.16 | 88.17 | 85.42 | 83.66 |
| | RMSE | 107.50 | **100.93** | 102.63 | 107.05 | 103.70 | 108.07 |
| | WAPE (%) | **33412.74** | 35882.37 | 36932.18 | 34907.39 | 33590.23 | 38572.73 |
| **Rapid Route** | MAE | 4491.11 | **3947.04** | 5096.26 | 5426.60 | 4366.09 | 4821.14 |
| | RMSE | 6117.24 | **5164.39** | 5741.38 | 6189.04 | 5410.87 | 5503.97 |
| | WAPE (%) | 16895.44 | **14212.92** | 16418.45 | 20847.57 | 15312.18 | 15011.05 |
| **School** | MAE | **916.32** | 1098.05 | 948.96 | 919.21 | 1271.77 | 932.30 |
| | RMSE | 1398.38 | 1415.17 | 1273.40 | **1138.20** | 1520.61 | 1248.63 |
| | WAPE (%) | 20200.27 | 19361.51 | 12558.52 | 12375.99 | 17676.29 | **9839.41** |

### Overall Model Comparison

| Model | MAE | RMSE | WAPE (%) | F1 Score |
| :--- | :---: | :---: | :---: | :---: |
| **SARIMA** | **2112.459** | 2753.343 | 16388.566 | 0.477 |
| **XGBoost** | 2269.355 | **2686.522** | **14202.879** | 0.473 |
| **Baseline** | 2276.529 | 3131.534 | 16753.837 | 0.492 |
| **TBATS** | 2400.778 | 2909.041 | 15886.697 | **0.500** |
| **Random Forest** | 2499.113 | 2913.990 | 15347.011 | 0.432 |
| **Prophet** | 2732.825 | 3161.463 | 16607.312 | 0.408 |

**Overall best model:** **SARIMA**, based on the lowest overall MAE.

> **Metric note:** Some WAPE values are unusually high, especially for services with very low or near-zero passenger counts.

---

## 🏆 Final Model Selection

The best model for each service was selected using the lowest MAE across the four validation windows.

| Service | Selected Model | Validation MAE |
| :--- | :--- | :---: |
| Light Rail | SARIMA | 2145.41 |
| Local Route | XGBoost | 2761.59 |
| Peak Service | Baseline | 74.04 |
| Rapid Route | SARIMA | 3947.04 |
| School | Baseline | 916.32 |

The final per-service forecasting configuration is:

- **SARIMA:** Light Rail and Rapid Route
- **XGBoost:** Local Route
- **Seasonal naive Baseline:** Peak Service and School

SARIMA achieved the lowest overall MAE, while the per-service selection uses the best-performing model for each individual service. Forecasts are constrained to non-negative passenger counts.

---

## 📁 Forecast Output

The seven-day forecast starts on **30 September 2024** and ends on **6 October 2024**.

| Output Detail | Value |
| :--- | :--- |
| Historical cutoff | 29 September 2024 |
| Forecast start | 30 September 2024 |
| Forecast end | 6 October 2024 |
| Number of services | 5 |
| Forecast horizon | 7 days |
| Total predictions | 35 |

The expected `forecast.csv` structure is:

```csv
date,service,model,forecast
2024-09-30,Local Route,XGBoost,<forecast_value>
2024-09-30,Light Rail,SARIMA,<forecast_value>
```

> The values above illustrate the expected column structure; actual forecast values are generated by running the notebook.

---

## ⚠️ Limitations

- **Daily aggregation:** Daily passenger totals cannot capture intraday demand, crowding, or live operational bottlenecks.
- **Missing external variables:** Weather, public holidays, school calendars, major events, and fleet availability are not included.
- **COVID-related disruption:** Historical disruptions may affect the forecasting behaviour of statistical and machine-learning models.
- **Low-volume services:** Zero and near-zero passenger observations make percentage-based evaluation metrics less reliable.
- **Recursive forecasting errors:** Multi-step machine-learning forecasts may accumulate errors when previous predictions are used to generate subsequent predictions.

---

## 🗂️ Repository Structure

```text
Daily-Public-Transport-Forecasting/
│
├── Task_1.ipynb
│   └── Complete EDA, preprocessing, modelling,
│       validation, comparison, and forecasting workflow
│
├── forecast.csv
│   └── Seven-day forecasts for five services (35 rows)
│
├── overall_six_model_comparison.csv
│   └── Overall model evaluation results
│
├── six_model_window_comparison.csv
│   └── Individual validation-window results
│
├── requirements.txt
│   └── Python dependencies (if maintained in the repository)
│
└── README.md
    └── Project documentation
```

The uploaded notebook contains the workflow in a single notebook. The CSV output files are generated by running the relevant notebook cells.

---

## ⚙️ Installation and Execution

### 1. Clone the repository
```bash
git clone <your-repository-url>
cd Daily-Public-Transport-Forecasting
```

### 2. Create a virtual environment (recommended)
```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### 3. Install dependencies
If `requirements.txt` is available:
```bash
pip install -r requirements.txt
```

Otherwise, install the required libraries directly:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels prophet tbats xgboost jupyter
```

### 4. Open the notebook
```bash
jupyter notebook
```

Open `Task_1.ipynb` in Jupyter Notebook or upload it to Google Colab.

### 5. Configure the dataset path
Update the CSV file path in the notebook to point to:
```text
Daily_Public_Transport_Passenger_Journeys_by_Service_Type_20250603.csv
```

### 6. Run the notebook
Execute the notebook cells in order:
1. Load the dataset.
2. Clean and validate the data.
3. Perform exploratory data analysis.
4. Generate the five key insights.
5. Train the six forecasting models.
6. Evaluate models using the four 7-day validation windows.
7. Select the best model for each service.
8. Generate and export the seven-day forecast.

---

## 📌 Important Implementation Notes

The notebook creates two forecast outputs:
- `forecast_df`: uses the **best model per service**.
- `forecast_best_df`: uses **SARIMA for every service**.

Use `forecast_df` when the objective is to forecast using the best-performing model for each individual service.

## Sources and Tools

- W3Schools
- GitHub repos
- Google Gemini AI
- ChatGPT

---

**Project focus:** Time-series forecasting | Public Transport Analytics | Machine Learning | Demand Prediction
