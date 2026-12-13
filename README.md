# Polar Ice Mass Loss and Ocean Mass Change: Analysis, Modelling and Forecasting

A data science project that looks at how ice mass loss from **Greenland** and **Antarctica** relates to changes in **global ocean mass** from 2002 to 2024. It covers exploratory analysis, time-series decomposition, regression, clustering, prediction and forecasting to 2030.

---

## Contents

- [Overview](#overview)
- [Data](#data)
- [Methods](#methods)
- [Results](#results)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Limitations and future work](#limitations-and-future-work)

---

## Overview

The project asks three questions:

1. **How have Greenland and Antarctica lost ice mass over time**, and how do the two ice sheets compare?
2. **How strongly does polar ice loss relate to global ocean mass change?**
3. **How well can ocean mass be predicted** from ice loss, and **forecast** forward to 2030?

## Data

Three monthly time series (232 observations each, April 2002 to April 2024), from satellite gravimetry measurements (GRACE / GRACE-FO):

| File | Variables | Units |
|---|---|---|
| `Antartica ice mass loss.csv` | `Time`, `Mass`, `mass 1-sigma uncertainity` | Gigatons (Gt) |
| `greenland ice mass loss.csv` | `Time`, `mass`, `mass 1-sigma uncertainity` | Gigatons (Gt) |
| `ocean mass.csv` | `Time`, `mass`, `mass 1-sigma`, `mass deseasoned` | Ocean mass change |

- `Time` is given as a decimal year (e.g. `2002.29`). The notebook converts it to a datetime when merging the series.
- Mass values are anomalies relative to the first observation (April 2002 = 0).
- None of the datasets have missing values. Forward fill and linear interpolation are applied as safeguards after merging.

> **Source:** <!-- TODO: add the exact source and link, e.g. NASA Vital Signs / JPL GRACE Tellus --> Please cite the original data provider when reusing these files.

## Methods

### 1. Exploratory data analysis
- Descriptive statistics and missing-value checks
- Time-series plots of mass change and of 1-σ measurement uncertainty for all three series
- Additive seasonal decomposition (`period=12`) of the Greenland and Antarctica series into trend, seasonal and residual parts
- Hexbin joint plots with marginal histograms to show how mass anomalies are spread over time

### 2. Comparing ice-loss trends (Greenland vs Antarctica)
Mass is regressed on time with four models (80/20 split):
- Linear Regression
- Polynomial Regression (degree 2)
- Random Forest Regressor
- Decision Tree Regressor

Evaluated with MAE, MSE and R².

### 3. Correlation between ice loss and ocean mass
The standardised Greenland and Antarctica series are merged with ocean mass on date, and the relationship is measured with:
- Simple linear regression (each ice sheet against ocean mass)
- Multivariate linear regression (both ice sheets together), shown as a 3D regression plane
- Ridge (α = 1.0) and Lasso (α = 0.1) regression
- Cross-correlation across lags
- Pearson correlation and a full correlation-matrix heatmap

### 4. Clustering
Standardised ice-mass values from both regions are clustered (k = 3) with:
- K-Means
- Gaussian Mixture Model
- Agglomerative (hierarchical) clustering

Evaluated with the Silhouette score, Calinski–Harabasz index and Davies–Bouldin index.

### 5. Predictive modelling
Ocean mass is predicted from Greenland and Antarctica ice mass (185 train / 47 test) with:
- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

### 6. Time-series forecasting
Ocean mass is forecast to **January 2030** (80/20 chronological split) with:
- ARIMA (5, 1, 0)
- SARIMA (1, 1, 1) × (1, 1, 1, 12)
- Prophet

Evaluated with MAPE, RMSE and R².

## Results

### Ice-loss trend models (R², mass regressed on time)

| Model | Greenland | Antarctica |
|---|---|---|
| Linear Regression | 0.982 | 0.930 |
| Polynomial Regression (deg 2) | 0.987 | 0.930 |
| Random Forest | **0.997** | **0.992** |
| Decision Tree | 0.995 | 0.988 |

Greenland's ice loss follows a smoother, more nearly linear trend than Antarctica's. Over the record, Greenland's cumulative mass change reaches about −5,580 Gt.

### Ice loss vs ocean mass

| Model | Pearson r | MSE | R² |
|---|---|---|---|
| Linear (Greenland only) | −0.914 | 35.21 | 0.835 |
| Linear (Antarctica only) | −0.867 | 52.90 | 0.751 |
| Multivariate (both) | 0.919 | 32.92 | **0.845** |
| Ridge | 0.919 | 33.11 | 0.844 |
| Lasso | 0.917 | 33.71 | 0.842 |

Both ice sheets correlate strongly and negatively with ocean mass: as ice mass falls, ocean mass rises. Greenland is the stronger single predictor, and using both regions gives the best fit. For the single-region models the correlation is between the predictor and ocean mass. For the multivariate, Ridge and Lasso models it is between predicted and observed values, so it is positive.

### Clustering

| Model | Silhouette ↑ | Calinski–Harabasz ↑ | Davies–Bouldin ↓ |
|---|---|---|---|
| K-Means | 0.629 | **2445.5** | 0.475 |
| GMM | 0.630 | 2231.1 | 0.458 |
| Hierarchical | **0.632** | 1850.1 | **0.420** |

All three methods find similarly well-separated clusters. Hierarchical clustering scores best on Silhouette and Davies–Bouldin, and K-Means scores best on Calinski–Harabasz.

### Predicting ocean mass from ice loss (test set)

| Model | MAE | R² |
|---|---|---|
| Linear Regression | 4.96 | 0.786 |
| Random Forest | **4.05** | **0.877** |
| XGBoost | 4.44 | 0.821 |

### Forecasting ocean mass (test set)

| Model | MAPE | RMSE | R² |
|---|---|---|---|
| ARIMA | 0.156 | 9.31 | −0.906 |
| SARIMA | **0.120** | **6.85** | **−0.032** |
| Prophet | 0.145 | 7.17 | −0.131 |

SARIMA does best because it models the seasonal cycle. All three models have R² below zero on the held-out period, so none of them beats a constant-mean baseline there. Treat the 2030 forecasts as illustrative, not reliable projections.

## Repository structure

```
.
├── DS_Project_Final.ipynb      # Main analysis notebook
├── data/
│   ├── Antartica ice mass loss.csv
│   ├── greenland ice mass loss.csv
│   └── ocean mass.csv
└── README.md
```

The notebook creates an intermediate file, `combined_antarctica_greenland_ice_loss.csv` (the standardised, merged ice-loss series).

## Getting started

The notebook was written in **Google Colab** with Python 3.10.

### Run on Colab
1. Open `DS_Project_Final.ipynb` in Colab.
2. Upload the three CSV files to `/content/`.
3. Run all cells.

### Run locally
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy xgboost prophet jupyter
jupyter notebook DS_Project_Final.ipynb
```
The data paths in the notebook point to `/content/...` (Colab). When running locally, change them to `data/...`.

### Dependencies
`pandas` · `numpy` · `matplotlib` · `seaborn` · `scikit-learn` · `statsmodels` · `scipy` · `xgboost` · `prophet`

## Limitations and future work

- **Random train/test splits on time-series data.** The trend and predictive models split the data randomly, not by time. Neighbouring months then appear in both the training and test sets, which inflates scores (especially for the tree-based models). A chronological split or `TimeSeriesSplit` would give more honest estimates.
- **In-sample correlation metrics.** The ice-vs-ocean regression metrics are computed on the same data the models were fitted on.
- **Forecast evaluation.** Prophet is fitted on the full series, and its test predictions fall after the end of the data, not on the held-out window. This makes its metrics hard to compare with ARIMA and SARIMA. The negative R² values also show that the forecasting models need tuning (e.g. order selection by AIC, or the deseasoned ocean series).
- **Uncertainty not propagated.** The 1-σ measurement uncertainties are plotted but not used in model fitting (e.g. as weights).
- **Deprecated APIs.** Some calls (`fillna(method=...)`, `mean_squared_error(squared=False)`, `freq='M'`) produce deprecation warnings in newer library versions.

Possible extensions: drivers such as temperature or sea-surface data, sea-level rise contributions in mm, and LSTM or other deep-learning forecasting models.

## License

<!-- TODO: choose a license, e.g. MIT -->

## Author

Aayushi Rajput
