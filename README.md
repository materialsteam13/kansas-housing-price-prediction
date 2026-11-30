# Predicting Kansas Metropolitan Housing Pricing Changes

## Project Overview
Homeownership is an important financial goal, but shifting housing prices can make it difficult for buyers and policymakers to plan. This project investigates macroeconomic and housing market indicators associated with quarterly single-family housing-price growth across five Kansas-region metropolitan statistical areas (MSAs): **Kansas City, MO-KS**, **Lawrence, KS**, **Manhattan, KS**, **Topeka, KS**, and **Wichita, KS**.

## Data Sources
- **Primary Dataset:** Federal Housing Finance Agency (FHFA) House Price Index (HPI), tracking historical quarterly single-family home-price changes.
- **Supplementary Data:** U.S. Census Bureau, Bureau of Labor Statistics (BLS), and Federal Reserve data covering median income, unemployment rates, building permits, and mortgage rates.

## Methodology & Modeling Approach
- **Target Variable:** Quarterly percentage growth (`quarterly_growth`) derived from the FHFA House Price Index.
- **Multi-Metro Panel & Lag Engineering:** Features are sorted and lagged within each `metro_name` (`lag1` and `lag4` series) and exported to `data/processed/kansas_housing_features_master.csv` (`700` core-feature rows across all five metros; `280` rows where `building_permits_lag1` is non-null due to shorter permit series outside Kansas City).
- **Train/Test Split:** Strict chronological split along `period_key` using the earliest **75%** of quarters for training and the most recent **25%** (`35` test quarters per metro) for out-of-sample evaluation without cross-metro leakage.
- **Models:**
  1. *Baselines:* Naive lag-1 persistence (`lag1_growth`) and training-mean (`train_df` mean) benchmarks evaluated within each metro.
  2. *Multiple Linear Regression (OLS):* Core macro and lagged predictors (`median_income`, `mortgage_rate_lag1`, `unemployment_rate_lag1`, `unemployment_rate_lag4`), metro fixed effects (`metro_name` dummy variables), and a permit-lag specification (`building_permits_lag1` + metro fixed effects).
- **Evaluation Metrics:** Root Mean Squared Error (RMSE), Mean Absolute Error (MAE), and $R^2$ Score—evaluated both across the test panel and broken down per metro.

## Current Status
- Expanded feature engineering (Notebook 03) to construct per-metro lags and `period_key` across all five metros, saving the processed panel to `data/processed/kansas_housing_features_master.csv`.
- Completed chronological train/test evaluation, pooled OLS specifications, and per-metro diagnostic plots and error tables (Notebooks 04 and 05), finding that simple baselines outperform linear macro OLS out of sample across the test window.
