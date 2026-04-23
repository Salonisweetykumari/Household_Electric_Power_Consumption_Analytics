<div align="center">

# HOUSEHOLD ELECTRIC POWER CONSUMPTION

### A Comprehensive Data Mining, Time-Series Analytics, and Machine Learning Investigation

<br>

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Viz-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical-4C72B0?style=for-the-badge)
![Statsmodels](https://img.shields.io/badge/Statsmodels-TimeSeries-4B8BBE?style=for-the-badge)
![License](https://img.shields.io/badge/License-Educational-green?style=for-the-badge)

<br>

**Author** | Saloni Sweety Kumari
:--- | :---
**Domain** | Energy Analytics, Time-Series Analysis, Machine Learning, Data Mining
**Dataset** | [UCI ML Repository -- Individual Household Electric Power Consumption](https://www.kaggle.com/datasets/uciml/electric-power-consumption-data-set)
**Date** | April 2026

<br>

---

*A portfolio-grade, end-to-end data science investigation transforming 2+ million minute-level*
*electrical measurements into actionable business, statistical, operational, and predictive insights.*

---

</div>

<br>

## I. Executive Summary

This project delivers a **rigorous, industry-standard analytical investigation** of residential electricity consumption using one of the most granular publicly available energy datasets in the world. Spanning nearly four years of minute-by-minute electrical readings from a household in Sceaux, France, the analysis covers every major stage of the modern data science lifecycle:

<div align="center">

```
Data Ingestion --> Quality Audit --> Cleaning --> EDA --> Feature Engineering
       |                                                        |
       v                                                        v
  Statistical Analysis --> Anomaly Detection --> Clustering --> ML Modeling
       |                                                        |
       v                                                        v
  Model Evaluation -----------> Executive Dashboard ----------> Insights
```

</div>

The notebook is structured as a **complete analytical report** -- not a tutorial -- with professional narrative, 74+ visualizations, five machine learning models, and a multi-panel executive dashboard designed for presentation and publication.

<br>

---

## II. Project at a Glance

<div align="center">

| Metric | Value |
|:-------|:------|
| Total Observations | **2,075,259** minute-level records |
| Time Span | **47 months** (Dec 2006 -- Nov 2010) |
| Variables Analyzed | **9** columns (7 electrical measurements) |
| Notebook Cells | **87** (32 markdown + 55 code) |
| Visualizations | **74+** charts, plots, and dashboard panels |
| ML Models Trained | **5** supervised regression models |
| Baseline Models | **2** reference benchmarks |
| Anomaly Detection | Z-score threshold-based identification |
| Clustering | K-Means with silhouette validation (K=3) |
| Dashboard Panels | **3 multi-panel** executive layouts + KPI cards |

</div>

<br>

---

## III. Dataset Profile

<div align="center">

| Attribute | Detail |
|:----------|:-------|
| **Source** | UCI Machine Learning Repository / Kaggle |
| **Contributors** | Georges Hebrail & Alice Berard, EDF R&D |
| **Geography** | Sceaux, Paris region, France |
| **Sampling Rate** | 1-minute intervals |
| **File Format** | Semicolon-delimited text (`.txt`) |
| **File Size** | ~133 MB |
| **Missing Marker** | `?` character |

</div>

### Variable Dictionary

| Variable | Unit | Circuit / Scope | Description |
|:---------|:-----|:----------------|:------------|
| `Date` | dd/mm/yyyy | -- | Calendar date of measurement |
| `Time` | hh:mm:ss | -- | Minute-level timestamp |
| `Global_active_power` | kW | Whole house | Real power consumed for useful work |
| `Global_reactive_power` | kW | Whole house | Power for inductive loads (motors, transformers) |
| `Voltage` | V | Whole house | Delivery voltage (~230V nominal, France) |
| `Global_intensity` | A | Whole house | Current draw; related via P = V x I |
| `Sub_metering_1` | Wh | Kitchen | Dishwasher, oven, microwave |
| `Sub_metering_2` | Wh | Laundry | Washing machine, dryer, refrigerator, light |
| `Sub_metering_3` | Wh | Climate | Electric water heater, air conditioner |

> **Note:** The three sub-meters do not account for all household consumption. The gap between total active energy and sub-metered energy represents unmonitored circuits (lighting, entertainment, computing, etc.).

<br>

---

## IV. Analytical Framework -- 30 Sections

The notebook is organized into **30 carefully structured sections**, progressing from foundational understanding to advanced modeling and executive presentation. Each section builds upon the previous, creating a cohesive analytical narrative.

<br>

### Phase A: Foundation and Context (Sections 1--7)

These sections establish the analytical foundation, domain context, and data semantics before any computation begins.

<details>
<summary><strong>Section 1: Title Page and Project Introduction</strong></summary>
<br>

Opens the investigation with a professional title page, author attribution, and a comprehensive introduction explaining why household electricity analysis matters in the context of energy sustainability, smart-grid development, cost optimization, and climate policy. Establishes the tone for a rigorous, publication-quality analytical report.
</details>

<details>
<summary><strong>Section 2: Problem Statement</strong></summary>
<br>

Frames the core analytical challenge as a formal research question: *Given minute-level multivariate electrical data spanning multiple years, how do we systematically uncover consumption patterns, detect anomalies, and build predictive models?* Decomposes this into six specific sub-questions: behavioral understanding, peak/trough identification, anomaly detection, sub-metering decomposition, predictive modeling, and consumption segmentation.
</details>

<details>
<summary><strong>Section 3: Project Objectives</strong></summary>
<br>

Enumerates goals across eight structured categories: (A) Data Understanding & Quality Assurance, (B) Exploratory Data Analysis, (C) Feature Engineering, (D) Statistical Analysis, (E) Anomaly Detection, (F) Clustering, (G) Predictive Modeling, and (H) Executive Dashboard. Each category specifies concrete, measurable deliverables.
</details>

<details>
<summary><strong>Section 4: Dataset Overview</strong></summary>
<br>

Provides a structured summary of the dataset's provenance, geographic context, temporal coverage, sampling frequency, size, and format. Highlights the dataset's exceptional granularity -- over two million one-minute readings -- making it one of the most detailed publicly available household energy datasets.
</details>

<details>
<summary><strong>Section 5: Domain Importance</strong></summary>
<br>

Explains the real-world significance of household energy analytics across seven impact areas: energy conservation, utility grid management, household expense optimization, smart home & IoT integration, demand response programs, appliance-level disaggregation research (NILM), and climate policy support with carbon accounting.
</details>

<details>
<summary><strong>Section 6: Data Dictionary and Variable Explanation</strong></summary>
<br>

Delivers a complete, plain-language explanation of every variable. Clarifies the distinction between active and reactive power, explains the physical relationship between voltage and intensity, and describes what each sub-metering circuit monitors. Notes critical data semantics including measurement units and coverage gaps.
</details>

<details>
<summary><strong>Section 7: Importance of Time-Series Structure</strong></summary>
<br>

Establishes that this is not ordinary tabular data but a high-frequency time series. Explains six critical implications: temporal ordering, autocorrelation, trend-seasonality decomposition, non-stationarity, chronological train-test splitting, and temporal feature engineering. Every subsequent analytical decision respects these properties.
</details>

<br>

---

### Phase B: Data Engineering (Sections 8--10)

Raw data is loaded, audited, and transformed into a clean, analysis-ready format.

<details>
<summary><strong>Section 8: Data Loading and Initial Inspection</strong></summary>
<br>

Loads the raw dataset and performs first-contact diagnostics: shape, column names, data types, first/last rows, and summary statistics. Imports all required libraries (NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, Statsmodels) and configures a consistent visual theme with a curated 10-color palette.
</details>

<details>
<summary><strong>Section 9: Data Quality Assessment</strong></summary>
<br>

Conducts a comprehensive quality audit: per-column missing value percentages, total incomplete row count, duplicate detection, and data type consistency checks. Produces **Chart 1: Missing Value Heatmap** -- a sampled visualization revealing that gaps occur simultaneously across all numeric columns, indicating complete measurement interval losses rather than individual sensor failures.
</details>

<details>
<summary><strong>Section 10: Data Cleaning Strategy</strong></summary>
<br>

Executes a six-step cleaning pipeline: (1) parse Date+Time into a datetime index, (2) convert all columns to numeric, (3) sort chronologically, (4) remove duplicate timestamps, (5) forward-fill then back-fill missing values, and (6) validate cleaned ranges. Produces **Chart 2: Post-Cleaning Variable Distributions** confirming plausible value ranges across all seven measurement columns.
</details>

<br>

---

### Phase C: Exploratory Data Analysis (Sections 11--20)

The heart of the investigation -- systematic exploration of distributions, outliers, temporal patterns, correlations, and circuit-level behavior.

<details>
<summary><strong>Section 11: EDA Introduction</strong></summary>
<br>

A transitional section that sets up the purpose and scope of exploratory analysis. Explains that the following sections will systematically uncover structure, behavior, distribution, seasonality, and hidden relationships before any model building begins.
</details>

<details>
<summary><strong>Section 12: Univariate Analysis</strong></summary>
<br>

Computes a 12-metric statistical profile for every numeric variable: mean, median, mode, standard deviation, variance, skewness, kurtosis, min, Q1, Q3, max, and IQR. Produces **Charts 3--5: KDE + Histogram Overlays** for active power, voltage, and intensity, revealing right-skewed power distributions and approximately normal voltage.
</details>

<details>
<summary><strong>Section 13: Distribution Visualization</strong></summary>
<br>

Deepens distributional analysis with **Charts 6--9: Density Plots** for sub-metering and reactive power and **Chart 10: Normalized Violin Plot** comparing all variables on a common scale. Reveals that sub-metering variables are heavily zero-inflated, reflecting that specific appliance circuits are inactive most of the time.
</details>

<details>
<summary><strong>Section 14: Outlier Detection</strong></summary>
<br>

Identifies extreme values using **Charts 11--13: Box Plots** for key variables and **Charts 14--16: Violin Plots** for sub-metering circuits. Confirms substantial upper outliers in active power and intensity (high-demand events) and a bimodal pattern in Sub_metering_3 (water heater either off or at a fixed operational level).
</details>

<details>
<summary><strong>Section 15: Time-Based Trend Analysis</strong></summary>
<br>

Extracts time features (hour, day, month, year, weekday, weekend flag, quarter) and analyzes consumption across multiple resolutions:
- **Chart 17:** Daily average active power timeline -- reveals clear seasonal oscillation
- **Chart 18:** Monthly average bar chart -- confirms winter peaks, summer troughs
- **Chart 19:** Hourly consumption profile -- dual-peak pattern (morning 7--9 AM, evening 18--21 PM)
</details>

<details>
<summary><strong>Section 16: Peak and Low Usage Pattern Analysis</strong></summary>
<br>

- **Chart 20:** Weekday vs. weekend hourly comparison -- weekends show delayed but higher morning peaks
- **Chart 21:** Day-of-week average bar chart -- Sunday has the highest consumption, consistent with full-day household occupancy

These patterns map directly to household routines: wake-up times, meal preparation, evening activities, and sleeping hours.
</details>

<details>
<summary><strong>Section 17: Seasonality Analysis</strong></summary>
<br>

Three complementary views of seasonal behavior:
- **Chart 22:** Monthly heatmap by year -- consistent Jan-Feb peaks across all years
- **Chart 23:** Hour-of-day vs. day-of-week heatmap -- evening weekday concentration vs. distributed weekend usage
- **Chart 24 (4 panels):** Full seasonal decomposition -- observed, trend, seasonal, and residual components with a 365-day period, revealing a slightly declining long-term trend
</details>

<details>
<summary><strong>Section 18: Rolling Statistics and Smoothed Trends</strong></summary>
<br>

- **Chart 25:** 30-day and 90-day rolling means overlaid on daily consumption -- smooths short-term noise to reveal underlying seasonal oscillation
- **Chart 26:** 30-day rolling standard deviation -- demonstrates higher volatility during winter months when heating demand introduces greater consumption variability
</details>

<details>
<summary><strong>Section 19: Correlation and Dependency Analysis</strong></summary>
<br>

- **Chart 27:** Lower-triangle correlation heatmap with coefficient annotations
- **Chart 28 (4 panels):** Scatter matrix -- Power vs. Intensity (near-perfect linear), Power vs. Voltage (negative correlation under load), Sub1 vs. Sub2 (independent), Power vs. Sub3

Key finding: Global_active_power and Global_intensity are near-perfectly correlated (P = V x I relationship). Voltage shows slight negative correlation with power draw, indicating minor grid voltage depression during high-demand periods.
</details>

<details>
<summary><strong>Section 20: Sub-Metering Analysis</strong></summary>
<br>

Circuit-level decomposition:
- **Chart 29:** Hourly sub-metering profiles -- Sub3 (water heater/AC) dominates evening hours; kitchen peaks at mealtimes; laundry concentrates midday
- **Chart 30:** Stacked area chart -- visualizes the proportional contribution of each circuit across the 24-hour cycle
</details>

<br>

---

### Phase D: Feature Engineering and Statistics (Sections 21--24)

Derived metrics, engineered features, statistical testing, and anomaly identification.

<details>
<summary><strong>Section 21: Energy Balance and Derived Metrics</strong></summary>
<br>

Computes: total sub-metered energy, estimated active energy per minute (Wh), unmetered energy (gap between total and sub-metered), and metered ratio. **Chart 31: Daily Metered vs. Unmetered Energy** reveals that a significant portion of household energy is consumed by circuits not covered by the three sub-meters -- an important finding for appliance-level monitoring research.
</details>

<details>
<summary><strong>Section 22: Feature Engineering</strong></summary>
<br>

Constructs a comprehensive hourly feature matrix for machine learning:

| Category | Features | Count |
|:---------|:---------|:------|
| Lag Features | 1h, 24h, 168h (1 week) | 3 |
| Rolling Statistics | 6h mean, 24h mean, 168h mean, 24h std | 4 |
| Calendar Features | hour, weekday, month, is_weekend | 4 |
| Cyclical Encodings | sin/cos for hour, sin/cos for month | 4 |
| **Total** | | **15** |

**Charts 32--34: Lag Correlation Scatter Plots** confirm strong autocorrelation at 1-hour (r ~ 0.9+) and 24-hour lags, validating these as powerful predictive features.
</details>

<details>
<summary><strong>Section 23: Statistical Analysis</strong></summary>
<br>

Descriptive statistics grouped by month and weekend status. **Chart 35: Monthly Box Plots** shows higher medians and wider interquartile ranges in winter months, statistically confirming greater and more variable consumption during cold-weather periods. Weekday vs. weekend comparison reveals statistically meaningful differences in average consumption levels.
</details>

<details>
<summary><strong>Section 24: Anomaly Detection</strong></summary>
<br>

Applies z-score-based detection to daily averages (threshold |z| > 2.5). **Chart 36: Anomaly Timeline** overlays detected events on the consumption series with upper/lower threshold bands. Key finding: most anomalies are low-consumption days, likely corresponding to extended household absence rather than equipment malfunction -- an operationally important distinction.
</details>

<br>

---

### Phase E: Machine Learning (Sections 25--29)

Unsupervised segmentation, formal problem definition, baseline establishment, advanced modeling, and rigorous evaluation.

<details>
<summary><strong>Section 25: Clustering and Consumption Segmentation</strong></summary>
<br>

Segments hourly consumption profiles using K-Means:
- **Chart 37 (2 panels):** Elbow curve and silhouette score analysis -- optimal K=3
- **Chart 38:** Hour-of-day cluster scatter plot
- **Chart 39:** Silhouette coefficient visualization per sample

Three natural behavioral clusters emerge:
| Cluster | Hours | Behavior |
|:--------|:------|:---------|
| Cluster 0 | ~23:00--06:00 | Overnight low-activity (sleep, standby loads) |
| Cluster 1 | ~07:00--17:00 | Daytime moderate-activity (routine household tasks) |
| Cluster 2 | ~18:00--22:00 | Evening peak-activity (cooking, heating, entertainment) |
</details>

<details>
<summary><strong>Section 26: Machine Learning Problem Formulation</strong></summary>
<br>

Formally defines the supervised learning task with comprehensive documentation:

| Component | Specification |
|:----------|:-------------|
| **Task Type** | Supervised Regression (Time-Series Forecasting) |
| **Target** | Global_active_power (hourly average, kW) |
| **Features** | 15 engineered features across 4 categories |
| **Validation** | Temporal 80/20 split (no data leakage) |
| **Metrics** | MAE, RMSE, R-squared |

Includes a seven-model evaluation pipeline from naive baselines through gradient boosting ensembles.
</details>

<details>
<summary><strong>Section 27: Baseline Modeling</strong></summary>
<br>

Establishes two reference benchmarks that any advanced model must surpass:

| Baseline | Method | Rationale |
|:---------|:-------|:----------|
| Naive Forecast | Use 1-hour lag value | Tests if the simplest possible predictor is sufficient |
| Moving Average | 24-hour rolling mean | Tests if local trend smoothing alone captures the signal |
</details>

<details>
<summary><strong>Section 28: Advanced Machine Learning / Forecasting Models</strong></summary>
<br>

Trains and evaluates five supervised regression models:

| Model | Type | Key Characteristic |
|:------|:-----|:-------------------|
| Linear Regression | Parametric | Assumes linear feature-target relationship |
| Ridge Regression | Regularized | L2 penalty handles multicollinearity |
| Decision Tree | Non-parametric | Captures non-linear splits |
| Random Forest | Ensemble (bagging) | Variance reduction via tree aggregation |
| **Gradient Boosting** | **Ensemble (boosting)** | **Sequential error correction -- top performer** |

Visualizations produced:
- **Chart 40 (3 panels):** Model comparison bar charts (MAE, RMSE, R2)
- **Chart 41:** Actual vs. predicted time-series overlay (first 500 test hours)
- **Chart 42:** Prediction scatter plot with perfect-prediction reference line
</details>

<details>
<summary><strong>Section 29: Model Evaluation and Interpretation</strong></summary>
<br>

Comprehensive model diagnostics:
- **Chart 43 (2 panels):** Residual histogram and residual-vs-predicted scatter -- confirms zero-centered, unbiased predictions
- **Chart 44:** Feature importance ranking -- lag_1h dominates, confirming strong short-term autocorrelation
- **Charts 45--46:** ACF and PACF of residuals -- minimal remaining autocorrelation validates model adequacy
- **Chart 47 (2 panels):** Lag-1 and lag-7 scatter plots of the original daily series
- **Chart 48:** Augmented Dickey-Fuller stationarity test results
</details>

<br>

---

### Phase F: Executive Dashboard (Section 30)

The capstone section consolidates the entire investigation into a presentation-ready visual product.

<details>
<summary><strong>Section 30: Professional Executive Dashboard</strong></summary>
<br>

A three-part, multi-panel dashboard designed for stakeholder presentation:

**Dashboard Panel 1 -- Strategic Overview (13 panels)**

| Panel | Content |
|:------|:--------|
| 1 | Overall active power trend with 30-day moving average |
| 2 | Voltage trend over time |
| 3 | Reactive power trend over time |
| 4 | Current intensity trend over time |
| 5 | Hourly consumption profile (24-hour cycle) |
| 6 | Day-of-week usage summary |
| 7 | Monthly usage summary |
| 8 | Sub-metering circuit comparison |
| 9 | Correlation heatmap (key variables) |
| 10 | Active power distribution |
| 11 | Peak usage heatmap (day x hour) |
| 12 | Model R-squared comparison |
| 13 | Forecast vs. actual overlay |

**Dashboard Panel 2 -- Detailed Analytics (12 panels)**

| Panel | Content |
|:------|:--------|
| 14 | Rolling average trend (7-day and 30-day) |
| 15 | Anomaly timeline with detection markers |
| 16 | Box plot summary (power, reactive, intensity) |
| 17 | Power consumption violin plot |
| 18 | Energy balance pie (metered vs. unmetered) |
| 19 | Top feature importances |
| 20 | Seasonal comparison bar chart |
| 21 | Residual scatter plot |
| 22 | Cluster overview scatter |
| 23 | Weekly usage summary trend |
| 24 | Cumulative power consumption |
| 25 | Autocorrelation view |

**Dashboard Panel 3 -- KPIs and Executive Summary**

Eight key performance indicator cards:

| KPI | Description |
|:----|:------------|
| Total Records | Number of cleaned observations |
| Date Range | Duration in days |
| Avg Active Power | Mean consumption in kW |
| Peak Active Power | Maximum recorded power |
| Avg Voltage | Mean delivery voltage |
| Best Model R2 | Highest achieved R-squared |
| Anomalous Days | Count of z-score flagged days |
| Optimal Clusters | Validated cluster count |

Plus: missing value summary bar, outlier count summary bar, and a written executive insights panel with nine key conclusions.
</details>

<br>

---

## V. Key Findings

| # | Finding | Significance |
|:--|:--------|:-------------|
| 1 | **Seasonal Dominance:** Winter months show 40--60% higher consumption than summer | Driven by heating requirements; critical for utility capacity planning |
| 2 | **Daily Rhythm:** Two distinct peaks at 7--9 AM and 18--21 PM | Reflects household wake-up, cooking, and evening activity routines |
| 3 | **Weekend Effect:** Delayed but higher morning peaks on weekends | Later wake-up times and extended home occupancy shift demand profiles |
| 4 | **Sub-Metering Gap:** Water heater/AC dominates metered load; significant energy is unmetered | Opportunity for more comprehensive monitoring and NILM research |
| 5 | **Voltage-Load Coupling:** Negative correlation between voltage and power draw | Minor grid voltage depression under load -- a power quality indicator |
| 6 | **Absence Anomalies:** Most detected anomalies are low-consumption days | Likely household absence, not equipment failure -- different operational response required |
| 7 | **Ensemble Superiority:** Gradient Boosting and Random Forest outperform linear models | Non-linear temporal patterns require flexible model architectures |
| 8 | **Lag Dominance:** 1-hour lag is the most important predictive feature | Confirms strong short-term autocorrelation; consumption is highly persistent |
| 9 | **Three Behavioral States:** Clustering reveals overnight, daytime, and evening consumption regimes | Natural segmentation that maps to human activity cycles |

<br>

---

## VI. Technology Stack

<div align="center">

| Layer | Technology | Purpose |
|:------|:-----------|:--------|
| **Language** | Python 3.11 | Core programming environment |
| **Data Manipulation** | Pandas, NumPy | Dataframe operations, numerical computation |
| **Visualization** | Matplotlib, Seaborn | Charts, plots, dashboards |
| **Statistical Analysis** | SciPy | Distributions, z-scores, statistical tests |
| **Time-Series** | Statsmodels | Seasonal decomposition, ACF/PACF, ADF test |
| **Machine Learning** | Scikit-learn | Regression, clustering, evaluation metrics |
| **Environment** | Jupyter Notebook | Interactive computation and reporting |

</div>

<br>

---

## VII. Project Structure

```
Sweety/
|
|-- Household_Electric_Power_Consumption_Analysis.ipynb    # Main analysis notebook (87 cells)
|                                                           # 32 markdown + 55 code cells
|                                                           # 74+ visualizations across 30 sections
|
|-- household_power_consumption.txt                         # Raw dataset (~133 MB, 2M+ rows)
|                                                           # Semicolon-delimited, minute-level data
|
|-- README.md                                               # Project documentation (this file)
```

<br>

---

## VIII. Getting Started

### Prerequisites

Ensure Python 3.8 or higher is installed, then install the required packages:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn statsmodels scipy
```

### Dataset

Download `household_power_consumption.txt` from the [Kaggle dataset page](https://www.kaggle.com/datasets/uciml/electric-power-consumption-data-set) and place it in the same directory as the notebook.

### Execution

```bash
jupyter notebook Household_Electric_Power_Consumption_Analysis.ipynb
```

Run all cells sequentially from top to bottom. The notebook is designed for linear execution -- each section depends on variables and transformations from previous sections.

### Runtime Notes

- **Initial load time:** The dataset contains 2+ million rows; loading and initial transformations may take 1--2 minutes.
- **Memory:** Recommend at least 4 GB of available RAM.
- **Model training:** Random Forest and Gradient Boosting training may take 2--5 minutes depending on hardware.

<br>

---

## IX. Future Research Directions

| Direction | Description |
|:----------|:------------|
| **Appliance Disaggregation (NILM)** | Apply non-intrusive load monitoring algorithms to decompose aggregate consumption into individual appliance signatures |
| **Deep Learning Forecasting** | Extend prediction horizons using LSTM, GRU, or Transformer architectures |
| **Real-Time Anomaly Detection** | Build streaming detection pipelines for smart home energy management systems |
| **Multi-Household Analysis** | Compare consumption archetypes across multiple residential properties |
| **Cost Optimization** | Incorporate time-of-use pricing data to recommend optimal consumption scheduling |
| **Renewable Integration** | Model the impact of solar panels and battery storage on consumption profiles |

<br>

---

## X. License and Acknowledgments

### Dataset

This project uses the [Individual Household Electric Power Consumption](https://archive.ics.uci.edu/ml/datasets/individual+household+electric+power+consumption) dataset from the UCI Machine Learning Repository, publicly available for research and educational purposes.

### Acknowledgments

- **Dataset Contributors:** Georges Hebrail and Alice Berard, Electricite de France (EDF) Research & Development
- **Data Host:** UCI Machine Learning Repository, mirrored on Kaggle
- **Analytical Tools:** The open-source Python data science ecosystem

<br>

---

<div align="center">

### About the Author

**Saloni Sweety Kumari**

*Data Science | Machine Learning | Time-Series Analytics | Energy Informatics*

---

*This notebook represents a complete, portfolio-grade data science investigation.*
*Every analytical decision is documented, every visualization is interpreted,*
*and every model is evaluated with the rigor expected of professional-quality work.*

---

**Household Electric Power Consumption -- A Complete Data Science Investigation**

*April 2026*

</div>
