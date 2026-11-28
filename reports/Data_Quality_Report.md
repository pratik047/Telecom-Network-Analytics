# Telecom Network Analytics
## Data Quality Report

### 1. Project Overview

This report documents the data exploration, quality assessment, and preprocessing performed on the three datasets used in the Telecom Network Analytics project.

The datasets are:

1. `subscriber_profile.csv`
2. `network_sessions.csv`
3. `subscriber_interactions.csv`

PySpark was used for data exploration, transformation, validation, and storage of the processed datasets.

### 2. Dataset Summary

| Dataset | Total Records | Total Columns |
|---|---:|---:|
| Subscriber Profile | 6 | 10 |
| Network Sessions | 18 | 15 |
| Subscriber Interactions | 17 | 12 |
| **Total** | **41** | **37** |

### 3. Schema and Data Type Analysis

The original schemas were inspected using PySpark's `printSchema()` function.

**Issues identified:**

- `imsi_number` was inferred as `double`, but it should be stored as `string` because it is an identification number.
- `msisdn` was inferred as `long`, but it should preferably be stored as `string` because it represents a mobile number.
- Timestamp columns were initially stored as strings and required conversion.
- Numeric and Boolean columns were checked to ensure appropriate data types.

**Preprocessing performed:**

- `imsi_number` and `msisdn` were preserved as strings.
- Timestamp columns were converted into proper timestamp types.
- Numeric columns were cast to appropriate numeric types.
- Boolean columns were converted to Boolean types.

**Important observation:** The original `imsi_number` values were represented in scientific notation in the source CSV. Any precision already lost in the original source cannot be recovered during preprocessing.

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
- These null values are meaningful and were preserved instead of being removed or blindly replaced.

### 5. Duplicate Record Analysis

Duplicate records were checked using `dropDuplicates()` and identifier-level checks.

| Dataset | Completely Duplicate Rows |
|---|---:|
| Subscriber Profile | 0 |
| Network Sessions | 0 |
| Subscriber Interactions | 0 |

Additional checks found no duplicate session IDs or interaction IDs.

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

The initial exploration identified the following issues:

1. Incorrect inferred data types for `imsi_number` and `msisdn`.
2. String-based timestamp columns requiring conversion.
3. Numeric and Boolean columns requiring type validation.
4. Meaningful null values in recharge and complaint records.
5. The need to verify identifier uniqueness and relationships between datasets.

### 8. Data Preprocessing and Transformation

The three datasets were preprocessed using PySpark.

**8.1 Subscriber Profile**

- Re-read the dataset using an explicit schema with identifier columns stored as strings.
- Converted `activation_timestamp` into timestamp format using `yyyy-MM-dd H.mm.ss`.
- Converted `roaming_flag` and `churn_flag` into Boolean types.
- Verified that all 6 records were retained.
- No missing values were found.

**8.2 Network Sessions**

- Loaded the CSV columns as strings before applying explicit transformations.
- Converted `session_start_time` and `session_end_time` into timestamp types using `dd-MM-yyyy H.mm`.
- Converted consumption, signal, latency, packet loss, and congestion columns into appropriate numeric types.
- Converted `session_drop_flag` into Boolean type.
- Derived a new column, `session_duration_minutes`, using the difference between session end and start timestamps.
- Verified that all 18 records were retained.
- No null timestamps, duplicate session IDs, or invalid session durations were found.

**8.3 Subscriber Interactions**

- Converted `interaction_timestamp` and `resolution_timestamp` into timestamp types using `dd-MM-yyyy H.mm`.
- Verified that all 17 interaction timestamps were successfully parsed.
- Preserved legitimate null values in recharge and complaint-related columns.
- Retained 14 recharge records and 3 complaint records.
- Verified that no duplicate interaction IDs or resolution timestamps earlier than their interaction timestamps were found.

### 9. Processed Data Storage and Validation

The cleaned datasets were successfully saved as CSV files using PySpark.

**Output directory structure:**

```text
dataset/
├── original/
│   ├── subscriber_profile.csv
│   ├── network_sessions.csv
│   └── subscriber_interactions.csv
└── processed/
    ├── subscriber_profile/
    │   ├── part-*.csv
    │   └── _SUCCESS
    ├── network_sessions/
    │   ├── part-*.csv
    │   └── _SUCCESS
    └── subscriber_interactions/
        ├── part-*.csv
        └── _SUCCESS
```

**Final record count validation:**

| Dataset | Expected Records | Processed Records | Status |
|---|---:|---:|---|
| Subscriber Profile | 6 | 6 | Passed |
| Network Sessions | 18 | 18 | Passed |
| Subscriber Interactions | 17 | 17 | Passed |
| **Total** | **41** | **41** | **Passed** |

All three processed datasets were successfully written, and their record counts matched the original datasets.

### 10. Conclusion

All three datasets were successfully explored, cleaned, transformed, and stored using PySpark.

The preprocessing stage corrected identifier and data types, parsed timestamps, derived session duration, and preserved meaningful null values. Duplicate and data validation checks were also completed.

The final validation confirmed that all 41 records were retained across the three processed datasets.

The datasets are now ready for the next stage: analytical queries and telecom network performance analysis using PySpark, Pandas, and Spark SQL.