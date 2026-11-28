# Telecom Network Analytics
## Data Quality Report

### 1. Project Overview

This report documents the initial data exploration and quality assessment of the three datasets used in the Telecom Network Analytics project.

The datasets are:
1. `subscriber_profile.csv`
2. `network_sessions.csv`
3. `subscriber_interactions.csv`

### 2. Dataset Summary

| Dataset | Total Records | Total Columns |
|---|---:|---:|
| Subscriber Profile | 6 | 10 |
| Network Sessions | 18 | 15 |
| Subscriber Interactions | 17 | 12 |
| **Total** | **41** | **37** |

### 3. Schema and Data Type Analysis

The schemas were inspected using PySpark's `printSchema()` function.

**Observations:**

- `imsi_number` is inferred as `double`, but it should be stored as `string` because it is an identification number.
- `msisdn` is inferred as `long`, but it should preferably be stored as `string` because it represents a mobile number.
- Timestamp columns are currently stored as `string` and require conversion into proper timestamp types.
- Boolean columns such as `roaming_flag`, `churn_flag`, and `session_drop_flag` are correctly inferred.
- Numeric columns such as `download_mb`, `upload_mb`, `latency_ms`, and `recharge_amount` have appropriate numeric data types.

### 4. Missing Value Analysis

Missing values were checked using PySpark's `isNull()` and `count()` functions.

| Dataset | Missing Value Observation |
|---|---|
| Subscriber Profile | No missing values |
| Network Sessions | No missing values |
| Subscriber Interactions | Missing values in recharge and complaint-related columns |

**Detailed observations for `subscriber_interactions.csv`:**

| Column | Null Count |
|---|---:|
| recharge_amount | 3 |
| recharge_channel | 3 |
| recharge_status | 3 |
| validity_days | 3 |
| complaint_priority | 14 |
| resolution_timestamp | 15 |
| resolution_status | 14 |

**Findings:**

- Recharge records contain null values in complaint-related columns.
- Complaint records contain null values in recharge-related columns.
- One complaint has no resolution timestamp because it is unresolved/escalated.
- These null values are meaningful and should not be removed blindly.

### 5. Duplicate Record Analysis

Duplicate records were checked using `dropDuplicates()`.

| Dataset | Duplicate Records |
|---|---:|
| Subscriber Profile | 0 |
| Network Sessions | 0 |
| Subscriber Interactions | 0 |

**Finding:** No completely duplicated rows were found in any of the three datasets.

### 6. Descriptive Statistics

The `describe()` function was used to examine numeric columns and understand their basic statistical properties.

**Network Sessions observations:**

- Download consumption ranges from 10 MB to 1350 MB.
- Upload consumption ranges from 1 MB to 150 MB.
- Handover count ranges from 0 to 5.
- Latency ranges from 18 ms to 98 ms.
- Congestion index ranges from 0.25 to 0.94.

These statistics provide an initial understanding of network usage and performance.

### 7. Data Quality Issues Identified

The following issues require attention during preprocessing:

1. Correct the data types of `imsi_number` and `msisdn`.
2. Convert string-based timestamp columns into proper timestamp types.
3. Validate numeric values and boolean fields.
4. Preserve meaningful null values in recharge and complaint records.
5. Verify identifier uniqueness and relationships between datasets.

### 8. Preprocessing Plan

The following activities will be performed in the next stage:

1. Load the original CSV files using PySpark.
2. Correct identifier data types.
3. Parse timestamp columns using appropriate date formats.
4. Validate and clean inconsistent or invalid values.
5. Preserve legitimate null values.
6. Save the processed datasets in the `dataset/processed/` directory.
7. Verify the final processed datasets.

### 9. Conclusion

All three datasets were successfully loaded and explored using PySpark. The initial analysis identified no completely duplicated rows and no missing values in the subscriber profile or network sessions datasets.

The null values in the interactions dataset are largely associated with different interaction types and should be preserved.

The datasets are ready for the preprocessing stage, where data types, timestamps, and data quality will be handled before performing analytical queries.