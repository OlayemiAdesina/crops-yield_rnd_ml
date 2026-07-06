# Evaluating the Predictive Value of Agricultural R&D Funding for U.S. Crop Yields

## Overview

This project investigates whether **national agricultural research and development (R&D) expenditures** provide additional predictive information for **state-level U.S. crop yields** beyond basic structural variables. A series of statistical and machine learning models was developed to evaluate the incremental contribution of public and private R&D investments to crop yield prediction.

Unlike causal inference studies that estimate the effect of R&D on agricultural productivity, this project addresses a predictive modeling question:

> **To what extent can historical public and private agricultural R&D investments predict state-level crop yields across major U.S. crops?**

---

## Research Question

**How much predictive information does agricultural R&D contain?**

Specifically,

> **Do national public and private agricultural R&D expenditures improve prediction of state-level crop yields beyond temporal, geographic, and crop-specific characteristics?**

---

## Datasets

### 1. U.S. Crop Yield Dataset

[Source: National Agricultural Statistics Service (NASS)](https://quickstats.nass.usda.gov)

**Period:** 1970–2022

**Variables**

* Year
* State
* Crop
* Yield (bushels/acre)

**Crops**

* Corn
* Soybeans
* Wheat
* Barley
* Oats

---

### 2. Agricultural R&D Expenditure Dataset

[Source: USDA Economic Research Service (ERS)](https://www.ers.usda.gov/data-products/agricultural-and-food-research-and-development-expenditures-in-the-united-states?utm_source=chatgpt.com)

**Period:** 1970–2022

**Variables**

* Year
* Public_RnD: *Public agricultural and food R&D*
* Private_RnD: *Private agriculture input industries R&D + Private food industry R&D*

Public and Private expenditures, adjusted to constant 2022 US dollars - millions. The R&D expenditures are reported at the **national level** and merged with the crop yield dataset by year.

---

## Project Workflow

```text
Raw Data
    │
    ▼
Data Cleaning
    │
    ▼
Exploratory Data Analysis
    │
    ▼
Feature Engineering
    │
    ├── State Target Encoding
    ├── Crop One-Hot Encoding
    ├── Lagged R&D Features
    └── Rolling Average Features
    │
    ▼
Predictive Modeling
    │
    ├── Linear Regression
    ├── Lagged Models
    ├── Random Forest
    └── XGBoost
    │
    ▼
Model Evaluation
    │
    ▼
Interpretation & Conclusions
```
---

## Data Preprocessing

The following preprocessing steps were performed:

* Data cleaning and consistency checks
* Merge crop yield and R&D datasets by Year
* Target encoding of State
* One-hot encoding of Crop
* Creation of lagged R&D variables (1-, 3-, and 5-year lags)
* Creation of 5-year rolling-average R&D variables
* Time-based train/test split to avoid temporal leakage

---

## Exploratory Data Analysis (EDA)

EDA included:

* Distribution of crop yields
* Crop-specific yield trends
* State-level yield variation
* National R&D expenditure trends
* Correlation analysis
* Missing value assessment
* Feature summaries

---

## Interactive Dashboard

An interactive Tableau dashboard accompanies this project and provides an exploratory view of crop yields and agricultural R&D trends.

The dashboard includes:

* State-level crop yield trends (1970–2022)
* Yield comparisons across Corn, Soybeans, Wheat, Barley, and Oats
* National public and private agricultural R&D expenditure trends
* Interactive filters by crop, state, and year
* Summary statistics and temporal trends

**View the interactive dashboard:**

**Tableau Public:** *(https://public.tableau.com/app/profile/olayemi.adesina8218/viz/US_crop_yield_vs_RnD/Dashboard)*

If the interactive dashboard does not load, static screenshots are available in the `figures/` directory.


---

## Modeling Strategy

Eight predictive models were evaluated.

Performance was evaluated using:

* R²
* RMSE
* MAE

---

## Results Summary

| Model       | Method                        |        R² |      RMSE | Rank |
| ----------- | ----------------------------- | --------: | --------: | :--: |
| **Model 1** | Baseline Linear Regression    | **0.783** | **26.17** |   1  |
| Model 2     | Linear + Current R&D          |     0.782 |     26.26 |   2  |
| Model 3a    | Linear + 1-Year Lag           |     0.777 |     26.59 |   3  |
| Model 3c    | Linear + 5-Year Lag           |     0.776 |     26.65 |   4  |
| Model 3b    | Linear + 3-Year Lag           |     0.765 |     27.29 |   5  |
| Model 4     | Random Forest                 |     0.742 |     28.58 |   6  |
| Model 3d    | Rolling Average               |     0.741 |     28.61 |   7  |
| Model 5     | XGBoost                       |     0.698 |     30.89 |   8  |         

---

## Key Findings

* The baseline linear regression model achieved the best predictive performance.
* Adding contemporaneous national R&D expenditures did not improve prediction.
* Lagged and rolling-average R&D variables also failed to improve model performance.
* Random Forest and XGBoost did not outperform the baseline model.
* Feature importance analyses consistently identified **Crop**, **State**, and **Year** as the dominant predictors.
* Public and Private R&D variables contributed little incremental predictive information across both linear and nonlinear models.

---

## Interpretation

The findings suggest that national agricultural R&D expenditures, as represented in the available dataset, do not substantially improve prediction of state-level crop yields beyond temporal trends, geographic variation, and crop-specific characteristics.

One important limitation is the difference in spatial resolution between the datasets. Crop yields are measured at the **state level**, whereas R&D expenditures are reported only at the **national level**. Consequently, every state receives the same annual R&D values, preventing the models from capturing regional differences in agricultural investment. In addition, important determinants of crop productivity—such as weather, soil characteristics, irrigation, fertilizer use, pest pressure, and technology adoption—were not available for inclusion.

These results should therefore be interpreted as a **predictive assessment** of the available data rather than evidence regarding the causal impact of agricultural R&D on crop productivity.

---

## Repository Structure

```text
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Data_Preprocessing.ipynb
│   ├── 03_Baseline_Model.ipynb
│   ├── 04_RnD_Models.ipynb
│   ├── 05_Random_Forest.ipynb
│   └── 06_XGBoost.ipynb
│
├── figures/
│
├── interactive-dashboard/
│
├── results/
│
└── README.md
```

---

## Technologies

* Python
* pandas
* NumPy
* scikit-learn
* XGBoost
* Matplotlib
* Jupyter Notebook

---

## Future Work

Potential extensions include:

* Incorporating state-level or crop-specific R&D expenditures.
* Adding weather, climate, soil, irrigation, and economic variables.
* Evaluating panel data and mixed-effects models to account for repeated observations across states and years.
* Exploring causal inference approaches to estimate the long-term effects of agricultural R&D investments.
* Applying explainable AI techniques, such as SHAP, to further investigate feature contributions.

---

## License

This repository is intended for educational and research purposes. Please cite the original data providers when using the datasets or adapting the analysis.
