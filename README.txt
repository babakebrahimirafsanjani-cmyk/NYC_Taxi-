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
