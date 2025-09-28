# ✈️ Flight Delay Analysis – EDA Report

Data Set - https://www.kaggle.com/datasets/giovamata/airlinedelaycauses

## 1. Introduction
This dataset contains flight delay records.
Goal: Understand the delay patterns and factors contributing to delays.

## 2. Data Cleaning
- Dropped duplicates.
- Filled missing values:
  - Numerical → median
  - Categorical → mode
- Verified with `df.isnull().sum()` → no missing data left.

## 3. Univariate Analysis
- **Departure Delays**: Most flights depart with <15 min delay, but a few extreme outliers exist (300+ minutes).
- **Arrival Delays**: Strongly right-skewed distribution; most flights on time or slightly delayed.

## 4. Bivariate Analysis
- **Departure vs Arrival Delay**: Strong positive correlation (r ~ 0.9). Late departures usually mean late arrivals.
- **Delays by Day of Week**: Sunday show the highest average departure delays.
- **Cancellations**: Cancelled flights zero according to the data set.

## 5. Insights
- Delays cluster on certain days (Sunday/weekend peaks).
- Extreme outliers (300+ min delays) could distort ML models; should be capped/handled.
- Airlines could schedule extra buffer time on peak days.

---
