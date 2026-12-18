# NYC Taxi Data Cleaning and Preprocessing

## Project Overview
This phase of the project focuses on the comprehensive cleaning and preprocessing of the NYC Taxi dataset to ensure data integrity and readiness for subsequent analytical modeling.

## Data Cleaning & Transformation Steps

### 1. Initial Data Inspection
- Performed exploratory data analysis (EDA) to identify data types, distribution patterns, and missing values.

### 2. Feature Selection & Dimensionality Reduction
- Based on business objectives, the following columns were dropped as they did not contribute to the analytical goals:
    - `VendorID`
    - `store_and_fwd_flag`

### 3. Handling Missing Values (Imputation)
To maintain dataset size while ensuring consistency, the following imputation strategies were applied:
- **`passenger_count`**: Missing values were imputed with `1`.
- **`congestion_surcharge`** & **`airport_fee`**: Missing values were imputed with `0`.
- **Negative Values**: Any negative values identified in these specific columns were treated as missing and replaced with `0`.

### 4. Data Standardization & Integrity
- **Timestamp Standardization**: Addressed inconsistencies in temporal precision (varying between microseconds and nanoseconds) by converting all timestamp entries into a uniform **millisecond** format.
- **Feature Engineering**: Created a new feature, `total_revenue`, to represent the aggregate earnings.
- **Invalid Record Removal**: Removed all records containing negative values in the `total_revenue` and `trip_distance` columns to ensure physical and economic realism.

### 5. Outlier Detection and Treatment
To manage extreme values without losing significant information, the **Interquartile Range (IQR)** method was employed:
- **Target Columns**: `total_revenue` and `trip_distance`.
- **Methodology**: A multiplier of **3.0** was applied (instead of the standard 1.5) to define outliers. This approach was chosen to preserve a more comprehensive range of the dataset while filtering out only the most extreme, non-representative anomalies.

## Final Output
All preprocessing transformations were applied to a new, integrated dataset. This cleaned version serves as the single source of truth for all upcoming modeling and statistical analysis stages.

## SQL Analysis (NYC_Taxi_SQL)

This phase builds on the cleaned dataset and answers a set of business and operational questions using SQL. All queries and data extraction were executed with **DuckDB** directly against the Parquet files. In a limited number of cases, **Polars** was used to render charts, because its plotting workflow is simpler and more convenient for lightweight visualization.

### Analyses Performed

1. **Top 10 busiest days** — identify the ten calendar days with the highest number of trips.
2. **Monthly revenue** — aggregate total revenue per month to reveal seasonal revenue patterns.
3. **Average fare by hour** — compute the average fare for each hour of the day to expose intra-day pricing and demand patterns.
4. **Top 20 busiest pickup zones** — rank pickup locations (zones) by trip volume.
5. **Top 10 busiest routes** — identify the ten most frequent origin–destination pairs across the city.
6. **Zone revenue vs. city-wide average** — compare each zone's revenue against the city-wide average to highlight high- and low-performing areas.
7. **Payment method share** — compute each payment method's share of total trips.
8. **Zone revenue ranking (window function)** — rank zones by revenue using a SQL window function, preserving a full ordering rather than a truncated top-N list.
9. **7-day moving average of trip counts** — smooth the daily trip series with a rolling 7-day average to reduce day-to-day noise.
10. **Significant revenue deviations** — detect days whose revenue rose or fell significantly relative to their recent weekday-adjusted baseline (methodology described below).

### Why DuckDB

DuckDB performs out-of-core (streaming) aggregation directly on Parquet files, so aggregations over multi-million-row datasets complete without loading the full dataset into RAM or risking memory exhaustion. This makes it well suited to repeated, ad-hoc analytical queries on the cleaned dataset. Polars was reserved for lightweight plotting and visualization, where its API is simpler and the underlying data volumes are small.

### Anomaly Detection Methodology (Item 10)

Detecting unusually high or low revenue days is complicated by the strong temporal structure of taxi demand. The approach used here was designed to account for this structure rather than treat each day in isolation.

- **Why a global threshold is insufficient**: The raw daily revenue series exhibits pronounced weekly and seasonal patterns. A naive global mean/standard-deviation threshold therefore flags an excessive number of days as anomalous simply because demand is routinely higher or lower on certain weekdays — not because anything unusual occurred.
- **Weekday-adjusted rolling baseline**: Each day was compared against a baseline built from the **same weekday in the previous four weeks**. This removes the weekly cycle and yields a like-for-like expectation for each day of the week.
- **Percentage deviation**: For each day, the percentage deviation from its baseline was computed, normalizing across days with different absolute revenue levels.
- **Threshold selection**: The standard deviation of these percentage deviations was computed, and a threshold of **±2 standard deviations** was applied.
- **Flagging**: Days falling beyond the threshold were flagged as anomalies (unusually high or unusually low revenue).

Two implementation details matter for correctness:

- **Shift by one**: The baseline excludes the current day (a one-day shift), so a spike cannot inflate its own baseline and thereby mask itself.
- **Minimum history requirement**: Because the baseline needs four prior same-weekday observations, the first weeks of the year yield `NaN` baselines and are not evaluated.

### Known Limitations / Notes

- **No baseline at year start**: The first ~4 weeks of the year have no valid baseline (insufficient same-weekday history) and are therefore excluded from anomaly evaluation.
- **Threshold sensitivity**: A 2σ threshold flags roughly 5% of days by construction under a normal approximation. Depending on how many anomalies are desired, the threshold may need tuning (e.g., 2.5σ or 3σ).
- **History requirement**: The weekday baseline requires at least 2–3 weeks of history before it produces meaningful comparisons.
- **Upstream dependency**: Results depend on the IQR-based filtering applied during preprocessing; changes to that filtering will shift which days are flagged.

## Next Steps

- **Validate detected anomalies against the 2024 calendar**: Cross-check flagged days against holidays, major events, and weather conditions to confirm whether the statistical anomalies correspond to real-world causes and to distinguish genuine events from noise.
- **Replace the manual weekday baseline with STL decomposition**: As a more formal approach, use STL (seasonal-trend decomposition via `statsmodels`) to separate trend, weekly seasonality, and residual components, then detect anomalies on the residuals. This provides a principled alternative to the hand-built weekday baseline.


## Exploratory Data Analysis (Level 3)

This phase answers seven core analytical questions about the cleaned dataset using Python (Polars for aggregation, Matplotlib for visualization). Each question is paired with the chart that best exposes the underlying pattern.

### Questions Addressed

1. **Trip distance distribution** — how are trip distances distributed across the dataset?
2. **Fare amount normality** — is the fare amount normally distributed?
3. **Duration vs. distance relationship** — how does trip duration relate to trip distance?
4. **Passenger count effect on fare** — does the number of passengers influence the fare amount?
5. **Correlation with total amount** — which variables correlate most strongly with the total fare?
6. **Hourly revenue variation** — does average revenue differ across hours of the day?
7. **Airport trip behavior** — do airport trips behave differently from regular trips?

### Visualizations Produced

For each question, the appropriate chart was generated:

| # | Question | Chart Type |
|---|---|---|
| 1 | Distance distribution | Histogram (log-scaled x-axis) |
| 2 | Fare normality | Histogram + Q-Q plot |
| 3 | Duration vs. distance | Scatter plot (sampled) + trend line |
| 4 | Passenger count effect | Box plot by passenger count |
| 5 | Correlation with total | Correlation heatmap |
| 6 | Hourly revenue | Dual-axis bar + line chart |
| 7 | Airport vs. regular | Grouped comparison (hourly volume + income) |

### Key Observations

- **Distance distribution is right-skewed**: most trips are short (1–3 miles), with a long tail of longer trips. A log scale makes the shape readable.
- **Fare amount is not normal**: it is heavily right-skewed with a pronounced mode around the base fare, plus a secondary bump from flat-rate airport fares. Normality tests (Shapiro-Wilk / Anderson-Darling) reject the normal hypothesis.
- **Duration and distance are positively correlated but not linearly**: short trips show high variance in duration (traffic), while long trips converge toward highway speeds.
- **Passenger count has weak effect on fare**: the median fare is nearly flat across passenger counts 1–4, confirming that fare is driven by distance and time, not occupancy.
- **Total amount correlates most with fare amount and distance**; tip amount correlates with fare but with high dispersion.
- **Hourly revenue is not uniform**: airport trips peak in early morning (5–7) and evening (18–23), with a deep trough between 2 and 4 AM.
- **Airport trips differ measurably from regular trips** in volume distribution, average income, and trip duration, which justifies treating them as a separate segment in modeling.

### Why This Matters for Modeling

The EDA results directly inform downstream decisions:

- The **non-normality of fare** argues against linear models assuming Gaussian errors; robust or tree-based methods are preferable.
- The **airport segment's distinct behavior** supports either a separate model or an explicit `is_airport` feature.
- The **hourly pattern** justifies including hour-of-day (and possibly cyclical encoding) as a feature.
- The **weak passenger-count effect** suggests it can be dropped or kept only as a low-importance control variable.
