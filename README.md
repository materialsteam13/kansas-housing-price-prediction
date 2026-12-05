# Predicting Kansas Metropolitan Housing Pricing Changes

## Project Overview
Homeownership is an important financial goal, but shifting housing prices can make it difficult for buyers and policymakers to plan. This project investigates macroeconomic and housing market indicators associated with quarterly single-family housing-price growth across six Kansas-region metropolitan statistical areas (MSAs): **Kansas City, MO-KS**, **Lawrence, KS**, **Manhattan, KS**, **Topeka, KS**, **Wichita, KS**, and **St. Joseph, MO-KS**.

## Data Sources
* **Primary Dataset:** Federal Housing Finance Agency (FHFA) House Price Index (`hpi_at_metro.csv`), tracking historical quarterly single-family home-price changes.
* **Supplementary Data:** Federal Reserve (`MORTGAGE30US.csv`), U.S. Census Bureau, and Bureau of Labor Statistics (BLS) series covering statewide median household income (`KSMedianIncome_MEHOINUSKSA646N.csv`), regional unemployment rates, and residential building permits.

## Methodology & Modeling Approach
* **Target Variable:** Quarterly percentage growth (`quarterly_growth`) derived from the FHFA House Price Index (`pct_change() * 100`) within each metro.
* **Multi-Metro Panel & Lag Engineering:** Features are aligned, sorted, and lagged (`_lag1` and `_lag4`) within each `metro_name` alongside `period_key` (`year + (quarter - 1) / 4.0`) across `kansas_hpi_processed.csv` (`1,071` rows), `kansas_housing_model_master.csv` (`1,071` rows across `11` columns), and `kansas_housing_features_master.csv` (`840` core-feature rows; `140` rows per metro across all six MSAs from 1991–2025, with a smaller subsample where `building_permits_lag1` is available).
* **Train/Test Split:** Strict chronological `75% / 25%` split along unique `period_key` values (`cutoff period_key = 2017.25`: `630` training rows and `210` test rows, or `35` test quarters per metro) for out-of-sample evaluation without future or cross-metro leakage.
* **Models:**
  1. *Baselines:* Lag-1 persistence and training-mean benchmarks evaluated on the test split.
  2. *Multiple Linear Regression (OLS):* Core macroeconomic and lagged predictors (`OLS A`), core predictors with metropolitan fixed effects (`OLS B`, referenced to `Kansas City, MO-KS`), and a permit-lag specification with metro fixed effects (`OLS C`, `N_Train = 235`, `N_Test = 80`).
* **Evaluation Metrics:** Root Mean Squared Error (`RMSE`), Mean Absolute Error (`MAE`), and Coefficient of Determination (`R²`), paired with residual and per-metro diagnostics.

## Current Status & Key Findings
* Completed data cleaning, multi-source alignment, lag engineering (`03_EDA_and_featureEngineering.ipynb`), baseline and OLS modeling (`04_baseline_modeling_and_diagnostics.ipynb`), and per-metro evaluation and plots (`05_multi_metro_forecast_diagnostics.ipynb`), exporting `nb03_correlation_heatmap.png`, `nb04_ols_diagnostics.jpg`, and `nb05_per_metro_actual_vs_pred.jpg`.
* While `unemployment_rate_lag1` and `median_income` show statistically significant in-sample relationships in `OLS B`, all evaluated models record negative out-of-sample `R²` on the post-`2017.25` test window, and the **Training Mean** baseline achieves the lowest out-of-sample error (`RMSE = 2.284993`, `MAE = 1.659998`).
