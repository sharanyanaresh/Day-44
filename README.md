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