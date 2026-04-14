## Findings

1. The daily e-commerce sales series contains meaningful temporal ordering and must not be randomly shuffled before modeling.

2. The Augmented Dickey-Fuller test returned a p-value of **0.0454**, which is below the 0.05 threshold. This suggests the series is **stationary at the 5% significance level**, meaning the average level is relatively stable over time.

3. Although statistically stationary, visual inspection may still reveal short-term fluctuations, spikes, promotional surges, or weak seasonal patterns that should be explored further.

4. No duplicate dates were detected, and any missing dates should be filled with zero or interpolated carefully depending on business interpretation.

5. Since the series is close to the threshold (0.0454), comparing a simple ARIMA baseline with a seasonal model in later steps is still justified.

## Sensor Data Cleaning Summary

1. Removed fully empty columns that provide no signal.

2. Replaced missing numeric sensor readings using median imputation to preserve robustness against outliers.

3. Checked duplicate rows and column structure.

4. Saved cleaned dataset as `sensor_data_clean.csv`.

This step is essential because sequence and forecasting models fail when timestamps or sensor values contain unresolved nulls.


## Sensor Data Cleaning Summary

1. Removed accidental index column `Unnamed: 0`.

2. Converted `timestamp` to datetime format for chronological modeling.

3. Removed rows with invalid timestamps.

4. Sorted records by time to preserve sequential integrity.

5. Filled missing numeric sensor readings using median imputation.

6. Saved final cleaned dataset as `sensor_data_clean.csv`.

These steps are essential because time-order corruption, null values, or junk columns can break forecasting and failure prediction models.

## Sub-step 3 Model Choice

An ARIMA baseline was selected because the sales series was approximately stationary (ADF p-value = 0.0454).

A chronological hold-out split was used to preserve time ordering.

Mean Absolute Error (MAE) was chosen because it is directly interpretable by the inventory team:

If MAE = 12, forecasts are off by around 12 units per day on average.

## Sub-step 4 Comparison

The ARIMA baseline does not explicitly model repeating weekly demand cycles.

SARIMA was introduced with weekly seasonality (period = 7).

If SARIMA achieves lower MAE, it indicates recurring weekly patterns were not fully captured by ARIMA.

The added complexity is justified only if the reduction in forecast error is meaningful enough to improve inventory planning decisions.


If SARIMA MAE < ARIMA MAE noticeably:

Say:

Improvement justifies added complexity.

If almost same:

Say:

Simpler ARIMA preferred operationally.


## Sub-step 5 Maintenance Model

A Random Forest classifier was trained to predict failure risk in the next 24 hours using all sensor signals.

Recall was prioritised because missing a real equipment failure can cause emergency downtime and repair cost.

Recommended maintenance dashboard output:

- Red: High risk sensor
- Amber: Moderate risk
- Green: Normal

This is more usable than raw probability scores for operations teams.

## Hard Step 6 — Rule vs Model

A simple threshold rule on sensor_00 was compared with the ML model.

The rule may outperform when:

- Failures are directly tied to one sensor
- Relationships are simple
- Fast deployment is required

The ML model outperforms when:

- Multiple sensors interact
- Early warning patterns are subtle
- Cost of missed failures is high

Recommendation should be based on total business cost, not raw accuracy.