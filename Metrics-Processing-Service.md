# Metrics Processing Service

# IoT Metrics Aggregation Module - Architecture & Design

## Executive Summary
A **batch-based metrics aggregation system** that processes raw IoT sensor data into pre-computed KPIs at 15-minute intervals. Supports 100 tenants, ~250K samples/day per system, with scheduled computation and on-demand execution.

---

## 1. System Architecture

### 1.1 High-Level Data Flow

```
┌─────────────────────────────────────────────────────────────┐
│ Raw Data Source (SQL DimTable + FactTable)                 │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
        ┌────────────────────────────────────┐
        │ 15-Minute Batch Window             │
        │ (Scheduler: every 15min @ :00, :15, :30, :45)
        └────────────────┬───────────────────┘
                         │
        ┌────────────────▼──────────────────────────┐
        │ Metrics Computation Engine                │
        │ • Base KPIs (count, mean, median, etc)    │
        │ • Behavior KPIs (flatline, outliers)      │
        │ • Distribution KPIs (stddev, skew, etc)   │
        │ • Trend KPIs (slope, drift, momentum)     │
        │ • ML (k-means clustering, anomaly label)  │
        └────────────────┬──────────────────────────┘
                         │
        ┌────────────────▼──────────────────────────┐
        │ Metrics Storage Layer                     │
        │ • MetricsDim (dimensional lookup)         │
        │ • MetricsFact (time-bucketed KPI values)  │
        │ • Partitioned by TimeBucket (pg_partman)  │
        └────────────────┬──────────────────────────┘
                         │
        ┌────────────────▼──────────────────────────┐
        │ Query & Reporting Layer                   │
        │ • Fast retrieval for dashboards           │
        │ • Anomaly alerts & ML insights            │
        └────────────────────────────────────────────┘
```

### 1.2 Module Components

| Component | Purpose | Technology |
|-----------|---------|-----------|
| **DataLoader** | Fetch raw data from DimTable + FactTable | SQLAlchemy, pandas |
| **WindowBuffer** | Group samples into 15-min buckets | pandas groupby |
| **MetricsCompute** | Compute 25+ KPIs per bucket | numpy, scipy, scikit-learn |
| **MLPipeline** | Clustering, drift detection, anomaly labeling | scikit-learn |
| **StorageAdapter** | Write to MetricsDim + MetricsFact | SQLAlchemy, pg_partman |
| **Scheduler** | Trigger batch jobs every 15min + on-demand | APScheduler or Celery |
| **ConfigManager** | Tenant config, expected sample counts | JSON/YAML loader |

---

## 2. Data Model

### 2.1 Source Tables (Existing)

**DimTable** (sensors/points)
```sql
CREATE TABLE dim_sensor (
    sid INT PRIMARY KEY,
    tid VARCHAR(255),  -- tenant ID
    ObjectInstance VARCHAR(255),
    ObjectType VARCHAR(100),
    ObjectName VARCHAR(255),
    ObjectDescription TEXT,
    ObjectStatus VARCHAR(50),
    expected_daily_count INT,  -- samples/day config
    created_at TIMESTAMP
);
```

**FactTable** (raw samples)
```sql
CREATE TABLE fact_sample (
    sample_id BIGSERIAL PRIMARY KEY,
    sid INT REFERENCES dim_sensor(sid),
    tid VARCHAR(255),
    Timestamp TIMESTAMP NOT NULL,
    PresentValue FLOAT,
    created_at TIMESTAMP,
    INDEX (sid, tid, Timestamp)
);
```

### 2.2 Metrics Tables (New)

**MetricsDim** (lookup for metrics)
```sql
CREATE TABLE metrics_dim (
    metric_id SERIAL PRIMARY KEY,
    tid VARCHAR(255),
    sid INT,
    metric_name VARCHAR(100),  -- 'Actual_Mean', 'Flatline_Pct', etc.
    metric_category VARCHAR(50),  -- 'Base', 'Behavior', 'Distribution', 'Trend'
    unit VARCHAR(50),  -- e.g., '%', '°C', 'count'
    description TEXT,
    UNIQUE (tid, sid, metric_name)
);
```

**MetricsFact** (time-bucketed KPI values) — PARTITIONED BY time_bucket
```sql
CREATE TABLE metrics_fact (
    metric_fact_id BIGSERIAL,
    tid VARCHAR(255) NOT NULL,
    sid INT NOT NULL,
    metric_id INT NOT NULL REFERENCES metrics_dim(metric_id),
    YearNumber INT NOT NULL,
    DayNumber INT NOT NULL,  -- day of year (1-366)
    TimeBucketNo INT NOT NULL,  -- bucket in day (0-95 for 15-min buckets)
    metric_value FLOAT,
    computed_at TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (tid, YearNumber, DayNumber, TimeBucketNo, metric_id)
) PARTITION BY RANGE (YearNumber, DayNumber);
-- Use pg_partman to auto-create partitions (daily or weekly)
```

**Alternative: Parquet for Cold Storage**
- Post-compute to Parquet for long-term archive (S3, data lake)
- Keep hot data (last 30 days) in PostgreSQL
- Compress & partition by `year/month/tid/sid`

### 2.3 Key Indexing Strategy
```sql
-- Fast lookups for sensor metrics
CREATE INDEX idx_metrics_fact_tid_sid_bucket 
ON metrics_fact (tid, sid, YearNumber, DayNumber, TimeBucketNo);

-- Fast queries for anomaly checks
CREATE INDEX idx_metrics_fact_metric_id_value 
ON metrics_fact (metric_id, metric_value) WHERE metric_value IS NOT NULL;
```

---

## 3. Computation Pipeline

### 3.1 15-Minute Batch Logic

**Trigger Schedule:**
```
Every 15 minutes at: 00:00, 00:15, 00:30, 00:45, 01:00, ...
For each completed window:
  • Fetch samples from [T-15min, T]
  • Group by (tid, sid)
  • Compute metrics for each group
  • Store results in MetricsFact
  • Run ML pipeline (clustering, anomaly detection)
```

### 3.2 KPI Computation Categories

| Category | KPIs | Complexity |
|----------|------|-----------|
| **Base** | Actual_Count, Expected_Config_Count, Expected_Hist_Count, Coverage%, Missing% | Low |
| **Behavior** | Flatline_Pct, Outlier_Count, Value_Constant | Medium |
| **Distribution** | Stddev, Variance, IQR, Skewness, Kurtosis, Percentile_95 | Medium |
| **Trend** | Slope_Trend, Drift_Score, Momentum_Trend, Rate_Change, Zscore_Max | High |
| **ML** | KMeans_Cluster_ID, Anomaly_Label | High |

### 3.3 ML Pipeline

**Clustering (K-Means):**
- Input: Normalized metrics for all points in a time bucket
- Features: `[Normalized_Count, Flatline_Pct, Outlier_Count, Stddev, Slope_Trend]`
- Output: Cluster assignment (e.g., "Normal", "Degraded", "Failed")
- Refit: Weekly or on-demand

**Anomaly Detection:**
- Compare current bucket metrics vs. historical rolling window (e.g., last 7 days)
- Flags: Drift_Score > 2σ, Coverage < threshold, Flatline_Pct > 50%
- Label: "Expected" or "Anomalous"

---

## 4. Storage Strategy

### 4.1 PostgreSQL (Hot Data)

**Retention:** Last 30–90 days (configurable)  
**Partitioning:** 
- Daily partitions for active data
- Use `pg_partman` for automatic rotation
- Archive older partitions to Parquet

```sql
-- Auto-manage via pg_partman
SELECT create_parent(
    'public.metrics_fact',
    'DayNumber',
    'RANGE',
    p_interval := 1  -- daily partition
);
```

### 4.2 Parquet (Cold Storage / Archive)

**When to Archive:**
- After 90 days, export to Parquet
- Compress with Snappy or Zstd
- Store on S3 or local filesystem

**Schema:**
```
s3://metrics-archive/
  ├── year=2025/
  │   ├── month=01/
  │   │   ├── tid=tenant-abc/
  │   │   │   ├── sid=123.parquet
  │   │   │   ├── sid=124.parquet
```

**Benefits:**
- Cost-effective long-term storage
- Queryable with DuckDB, Polars, Pandas
- Supports columnar compression

---

## 5. Scheduler Design

### 5.1 Two Execution Modes

**Mode 1: Scheduled (Automatic)**
```
Every 15 minutes:
  1. Identify completed window(s)
  2. Fetch & compute metrics
  3. Store results
  4. Trigger ML pipeline
  5. Log execution
```

**Mode 2: On-Demand (Manual)**
```
API Call: POST /metrics/compute-now
  body: {
    "tid": "tenant-xyz",
    "sid": [123, 124],  # optional; if null, compute all
    "year": 2025,
    "day_number": 100,
    "time_bucket_no": 10  # optional; if null, compute all for day
  }
```

### 5.2 Scheduler Options

| Tool | Pros | Cons |
|------|------|------|
| **APScheduler** | Simple, in-process, no external deps | Single process, not distributed |
| **Celery + Redis** | Distributed, scalable, robust | More infrastructure |
| **Airflow** | Production-grade DAGs, monitoring | Heavy for simple batches |
| **Cloud Scheduler** | Managed, simple | Vendor lock-in |

**Recommendation:** Start with **APScheduler** for MVP; upgrade to Celery if scaling.

---

## 6. Module Structure (Python)

```
iot_metrics_module/
├── config/
│   ├── __init__.py
│   └── config.py                 # Tenants, DB, thresholds
├── data/
│   ├── __init__.py
│   ├── loader.py                 # DataLoader class
│   └── models.py                 # SQLAlchemy ORM models
├── metrics/
│   ├── __init__.py
│   ├── compute.py                # MetricsCompute class
│   └── kpi_definitions.py        # KPI formulas
├── ml/
│   ├── __init__.py
│   ├── clustering.py             # K-means pipeline
│   └── anomaly.py                # Anomaly detection logic
├── storage/
│   ├── __init__.py
│   ├── postgres_adapter.py       # PostgreSQL I/O
│   └── parquet_adapter.py        # Parquet archive I/O
├── scheduler/
│   ├── __init__.py
│   └── job_scheduler.py          # APScheduler wrapper
├── api/
│   ├── __init__.py
│   └── routes.py                 # FastAPI endpoints (on-demand)
├── utils/
│   ├── __init__.py
│   ├── logger.py
│   └── helpers.py
├── main.py                       # Entry point
└── requirements.txt
```

---

## 7. Execution Flow Example

### Scenario: Compute metrics for 15-min bucket [14:00–14:15]

```
Time: 14:15:30
Trigger: APScheduler job (or manual API call)

Step 1: Load Configuration
  └─ Get tenant list, expected sample counts

Step 2: DataLoader.fetch_samples()
  └─ Query FactTable WHERE Timestamp BETWEEN 14:00 AND 14:15
  └─ Result: DataFrame(tid, sid, Timestamp, PresentValue, ...)

Step 3: GroupBy (tid, sid)
  └─ For each group, compute KPIs

Step 4: MetricsCompute.compute_all_kpis()
  └─ Base: count, mean, median, range, coverage%
  └─ Behavior: flatline%, outliers, constant check
  └─ Distribution: stddev, variance, IQR, skew, kurtosis
  └─ Trend: slope, drift, momentum, rate_change, z-score
  └─ Output: DataFrame(metric_id, metric_value, ...)

Step 5: MLPipeline.predict()
  └─ Normalize features
  └─ KMeans.predict() → Cluster ID
  └─ Anomaly detection → Label
  └─ Output: Cluster_ID, Anomaly_Label

Step 6: StorageAdapter.insert_metrics_fact()
  └─ Upsert into MetricsFact table
  └─ Partition key: (YearNumber, DayNumber)

Step 7: Log & Monitor
  └─ Log: 2025-01-15 14:15:30 | Processed 150 sensors | 3750 KPIs | 2.4s
  └─ Alert if any failures
```

---

## 8. Performance Considerations

### 8.1 Throughput Estimate

```
250K samples/day / 96 buckets/day = ~2.6K samples/bucket
Assume 100 sensors active per bucket
~26 samples per sensor per 15-min window

Compute time per bucket:
  • Data fetch: ~100ms
  • Metrics compute: ~500ms (25 KPIs × 100 sensors)
  • ML (k-means, anomaly): ~300ms
  • Storage write: ~200ms
  ─────────────────────
  Total: ~1.1s per 15-min window ✓ (well under 15min)

Memory:
  • Raw samples: 2.6K × 50 bytes = 130 KB
  • Metrics output: 2.5K × 30 bytes = 75 KB
  • Total per batch: ~200 KB ✓
```

### 8.2 Optimization Tips

1. **Parallel Processing** (per tenant or per sensor):
   ```python
   from concurrent.futures import ThreadPoolExecutor
   with ThreadPoolExecutor(max_workers=4) as pool:
       results = pool.map(compute_metrics_for_sid, sensor_ids)
   ```

2. **Vectorized Numpy Operations**: Pre-compute over 100 sensors at once

3. **Connection Pooling**: SQLAlchemy `create_engine(..., pool_size=10, max_overflow=20)`

4. **Batch Inserts**: Use `executemany()` or `COPY` for 1000+ rows at once

5. **Index Strategy**: Avoid index bloat; partition intelligently

---

## 9. Monitoring & Alerting

### 9.1 Key Metrics to Track

- **Batch latency**: Time from trigger to completion
- **Data completeness**: % of expected sensors processed
- **KPI quality**: Null rate, outlier rate
- **Anomaly rate**: % sensors flagged "Anomalous"
- **Storage growth**: MB/day in MetricsFact

### 9.2 Alerts

```
IF batch_duration > 30s THEN alert("Slow batch")
IF null_rate > 5% THEN alert("Data quality issue")
IF anomaly_rate > 20% THEN alert("System-wide anomaly")
```

---

## 10. Deployment

### 10.1 Docker Setup

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "main.py"]
```

### 10.2 Environment Variables

```bash
DB_HOST=postgres.example.com
DB_USER=metrics_user
DB_PASS=***
REDIS_URL=redis://localhost:6379  # if using Celery
LOG_LEVEL=INFO
ARCHIVE_TO_PARQUET=True
ARCHIVE_PATH=/data/metrics-archive
```

---

## 11. Next Steps

1. **Implement DataLoader** with connection pooling
2. **Implement MetricsCompute** with vectorized numpy
3. **Set up PostgreSQL** with pg_partman
4. **Build StorageAdapter** (insert + upsert logic)
5. **Add MLPipeline** (k-means + anomaly detection)
6. **Implement Scheduler** (APScheduler)
7. **Add FastAPI** for on-demand execution
8. **Test** with synthetic data (250K samples)
9. **Monitor** and optimize based on real workload


## Metrics Module Overview
This module provides a comprehensive framework for computing key performance indicators (KPIs) on time-series sensor data to support monitoring, analytics, and predictive modeling.

Design = [[Architecture & Design]]


----

## 🧩 Base KPIs

These KPIs provide the fundamental statistical summary of the sensor data, including counts, central tendencies, and ranges. They establish a baseline understanding of data completeness and basic characteristics, forming the foundation for more advanced analytics.

| KPI Name                | Purpose                            | Formula / Logic                      | Notes                           |
| ----------------------- | ---------------------------------- | ------------------------------------ | ------------------------------- |
| Actual\_Count           | Actual received samples            | `len(samplevalue)`                   | Measures data completeness      |
| Expected\_Config\_Count | Design-configured expected samples | Parameter from config (e.g. 3600/hr) | Useful for data SLA comparisons |
| Expected\_Hist\_Count   | Historical average samples         | `mean(expectedcount)`                | Useful for dynamic expectations |
| Coverage\_Pct\_Config   | Coverage vs config                 | `Actual_Count / Config_Count * 100`  |                                 |
| Coverage\_Pct\_Hist     | Coverage vs historical mean        | `Actual_Count / Hist_Count * 100`    |                                 |
| Missing\_Pct\_Config    | % missing wrt config               | `100 - Coverage_Pct_Config`          |                                 |
| Missing\_Pct\_Hist      | % missing wrt history              | `100 - Coverage_Pct_Hist`            |                                 |
| Actual\_Mean            | Central tendency                   | `mean(samplevalue)`                  |                                 |
| Actual\_Median          | Robust central point               | `median(samplevalue)`                |                                 |
| Actual\_Mode            | Most common value                  | `mode(samplevalue)`                  |                                 |
| Actual\_Min             | Lowest value                       | `min(samplevalue)`                   |                                 |
| Actual\_Max             | Highest value                      | `max(samplevalue)`                   |                                 |
| Actual\_Range           | Spread                             | `max - min`                          |                                 |



## ⚙️ Behavior / Quality KPIs

These KPIs measure the quality and reliability of the sensor data by detecting anomalies such as stuck values, constant readings, or outliers. They help identify sensor faults or data issues that could degrade the accuracy of analytics and predictive models.

| KPI Name         | Purpose                                | Formula / Logic                     | Analytics / Prediction Notes                       |
| ---------------- | -------------------------------------- | ----------------------------------- | -------------------------------------------------- |
| `Flatline_Pct`   | Percent of readings that didn’t change | `(DIFF == 0).count() / total * 100` | Detects stuck or frozen sensors                    |
| `Outlier_Count`  | Number of 3-sigma outliers             | `COUNT(abs(x - mean) > 3*std)`      | Indicates system instability or faulty data        |
| `Value_Constant` | Checks if value never changed          | `1 if MIN == MAX else 0`            | Total flatline means dead signal or fixed override |



## 📊 Distribution Shape KPIs

These KPIs characterize the statistical distribution of the sensor data. Understanding the shape, spread, and symmetry helps in choosing appropriate models, detecting shifts in data behavior, and identifying unusual events.

| KPI Name        | Purpose                  | Formula / Logic    | Analytics / Prediction Notes                                          |
| --------------- | ------------------------ | ------------------ | --------------------------------------------------------------------- |
| `Stddev`        | Measure of variation     | `std(samplevalue)` | Indicates how spread the readings are; useful for trend window sizing |
| `Variance`      | Total spread             | `var(samplevalue)` | Alternate view to std; used in statistical forecasting                |
| `IQR`           | Spread between quartiles | `Q3 - Q1`          | Good for outlier-resistant volatility measurement                     |
| `Skewness`      | Data symmetry            | `skew()`           | Skewed data might need transformation before training                 |
| `Kurtosis`      | Data peak shape          | `kurtosis()`       | Helps assess presence of frequent extreme events                      |
| `Percentile_95` | High percentile boundary | `quantile(0.95)`   | Used for setting control limits and anomaly thresholds                |


## 📈 Trend & Change KPIs

These KPIs capture the temporal dynamics and patterns in the data, such as trends, drifts, and sudden changes. They are vital for early detection of system degradation, concept drift in models, or operational shifts.

| KPI Name         | Purpose                                     | Formula / Logic                        | Analytics / Prediction Notes                               |
| ---------------- | ------------------------------------------- | -------------------------------------- | ---------------------------------------------------------- |
| `Slope_Trend`    | Slope of value over time                    | Linear regression of time vs value     | Detects increasing or decreasing trend                     |
| `Drift_Score`    | Deviation from historical mean              | `(Current mean - Previous mean) / std` | Used in ML for concept drift or state transition detection |
| `Momentum_Trend` | Raw delta between current and previous mean | `Current mean - Previous mean`         | Highlights sharp shifts in behavior                        |
| `Rate_Change`    | Change rate per second                      | `(max - min) / (duration_in_sec)`      | Useful in process monitoring (e.g. flow rates)             |
| `Zscore_Max`     | Largest z-score across values               | `max(abs(zscore))`                     | Used for detecting extreme outliers                        |



## 📊 Hourly KPI Metrics

| Metric Name               | Purpose / Why This Metric?                                  | Use for Prediction or Analysis                          | Python (calls backend)                                     |
|---------------------------|-------------------------------------------------------------|----------------------------------------------------------|-------------------------------------------------------------|
| `Actual_Mean`             | Average value over the hour                                 | Baseline for behavior tracking, forecast input          | `pgmetrics_mean(tid, sid, sdt, edt)`                        |
| `Actual_Median`           | Robust central tendency                                     | More reliable in skewed/noisy data                      | `pgmetrics_median(...)`                                     |
| `Actual_Min`              | Lowest value detected                                       | Used in floor-limit detection                           | `pgmetrics_min(...)`                                        |
| `Actual_Max`              | Highest value detected                                      | Detect spikes, ceiling condition                        | `pgmetrics_max(...)`                                        |
| `Actual_Range`            | Difference between max and min                              | Simple volatility indicator                             | `pgmetrics_range(...)`                                      |
| `Actual_Count`            | Number of samples received                                  | Checks if data completeness meets expectations          | `pgmetrics_count(...)`                                      |
| `Expected_Daily_Count`    | Static config value for daily sampling                      | Used to estimate hourly expected count                  | `pgmetrics_expected_daily_count(tid, sid)`                  |
| `Expected_Hourly_Count`   | Derived from daily config / 24                              | Used to calculate coverage                              | `Expected_Daily_Count / 24`                                 |
| `Expected_Historical_Count` | Rolling 30-day average for hour                           | Data-driven threshold base                              | `pgmetrics_expected_historical_count(...)`                  |
| `Normalized_Count_Hist`   | `Actual_Count / Historical_Expected_Count`                  | Used in clustering or threshold logic                   | Python calculation                                          |
| `Sample_Coverage_Pct`     | `Actual_Count / Expected_Config_Count`                      | Percentage of ideal samples seen                        | Python calculation                                          |
| `KMeans_Cluster_ID`       | Cluster ID from k-means model                               | Used to assign behavior category                        | `kmeans.predict([[normalized_count]])`                      |
| `Anomaly_Label`           | Derived from frequency of cluster                           | Used for alert logic and visual tagging                 | `"Expected" / "Anomalous"` based on cluster frequency       |

----


# Implementing PMMetrics
A Python script that queries ADS for datasets for a point (sid) and produces metrics resultset to be stored in ADS


## Paramters
- Parameters & Example	Notes

`tid` :	'32dlkfjge399u'	Tenant identifier

`sid`	 : 3535	Sensor / point ID

`year`	: 2025	Extracted from sdt

`month`	: 6	Month number (1–12)

`dayofmonth` :	25	specifc day of month

`hourofday` :	14	edt.hour - sdt.hour (0–23)

`metric_name` :	'Actual_Mean'	E.g. 'Actual_Median', 'Actual_Count'

`metric_value` :	12.4	Float result

`sdt` : start datetime for absolute datetime

`edt`: end datetime for absolute datetime

`res` :	'hourly'	Resolution for metrics

`dur` :	'yesterday'	used for relative timerange

## Python omponent Code

| Layer              | Role                                                                |
| ------------------ | ------------------------------------------------------------------- |
| **Data Ingestion** | DataFrame is assumed to come from a PostgreSQL function call.       |
| **Computation**    | Handles 25+ KPIs grouped across Base, Behavior, Distribution, Trend |
| **Output Format**  | Output is a DataFrame ready to be inserted back into PostgreSQL.    |



- Example code shared as per the design above
```
import pandas as pd
import numpy as np
from datetime import datetime
from typing import Optional, List, Dict

# === Main Compute Function ===

def compute_metrics_from_dataset(tid: str, sid: int, df: pd.DataFrame,
                                 sdt: datetime, edt: datetime,
                                 res: str = 'hourly',
                                 dur: Optional[str] = None,
                                 expected_config_count: Optional[int] = None,
                                 previous_mean: Optional[float] = None) -> pd.DataFrame:
    """
    Compute all KPIs from 1-minute sample data grouped to an hourly resolution.
    """

    if df.empty:
        return pd.DataFrame()

    metrics: List[Dict] = []

    def add_metric(name: str, value: Optional[float]):
        metrics.append({
            'tid': tid,
            'sid': sid,
            'year': sdt.year,
            'month': sdt.month,
            'dayofmonth': sdt.day,
            'hourofday': sdt.hour,
            'metric_name': name,
            'metric_value': round(value, 4) if pd.notnull(value) else None,
            'sdt': sdt,
            'edt': edt,
            'res': res,
            'dur': dur or ''
        })

    sv = df['samplevalue'].dropna()
    ec_hist = df['expectedcount'].mean() if 'expectedcount' in df.columns else None
    ec_conf = expected_config_count

    # === 📌 Base Metrics ===
    add_metric('Actual_Count', len(sv))
    add_metric('Expected_Config_Count', ec_conf)
    add_metric('Expected_Hist_Count', ec_hist)

    if ec_conf:
        add_metric('Coverage_Pct_Config', (len(sv) * 100.0 / ec_conf))
        add_metric('Missing_Pct_Config', 100.0 - (len(sv) * 100.0 / ec_conf))
    else:
        add_metric('Coverage_Pct_Config', None)
        add_metric('Missing_Pct_Config', None)

    if ec_hist:
        add_metric('Coverage_Pct_Hist', (len(sv) * 100.0 / ec_hist))
        add_metric('Missing_Pct_Hist', 100.0 - (len(sv) * 100.0 / ec_hist))
    else:
        add_metric('Coverage_Pct_Hist', None)
        add_metric('Missing_Pct_Hist', None)

    add_metric('Actual_Mean', sv.mean())
    add_metric('Actual_Median', sv.median())
    add_metric('Actual_Mode', sv.mode().iloc[0] if not sv.mode().empty else None)
    add_metric('Actual_Min', sv.min())
    add_metric('Actual_Max', sv.max())
    add_metric('Actual_Range', sv.max() - sv.min())

    # === ⚙️ Behavior / Quality KPIs ===
    flat_pct = (sv.diff().fillna(1) == 0).sum() * 100.0 / len(sv)
    add_metric('Flatline_Pct', flat_pct)
    outliers = ((sv - sv.mean()).abs() > (3 * sv.std())).sum()
    add_metric('Outlier_Count', outliers)
    add_metric('Value_Constant', 1 if sv.min() == sv.max() else 0)

    # === 📊 Distribution Shape KPIs ===
    add_metric('Stddev', sv.std())
    add_metric('Variance', sv.var())
    add_metric('IQR', sv.quantile(0.75) - sv.quantile(0.25))
    add_metric('Skewness', sv.skew())
    add_metric('Kurtosis', sv.kurtosis())
    add_metric('Percentile_95', sv.quantile(0.95))

    # === 📈 Trend & Change KPIs ===
    if 'timeofsample' in df.columns:
        df_sorted = df.sort_values('timeofsample')
        x = pd.to_datetime(df_sorted['timeofsample']).astype(np.int64) // 10**9
        y = df_sorted['samplevalue']
        if len(x) > 1:
            slope = np.polyfit(x, y, 1)[0]
            add_metric('Slope_Trend', slope)
        else:
            add_metric('Slope_Trend', None)
    else:
        add_metric('Slope_Trend', None)

    # Drift-related KPIs
    if previous_mean and sv.std() > 0:
        drift = (sv.mean() - previous_mean) / sv.std()
        add_metric('Drift_Score', drift)
        add_metric('Momentum_Trend', sv.mean() - previous_mean)
    else:
        add_metric('Drift_Score', None)
        add_metric('Momentum_Trend', None)

    # Rate of change
    duration_seconds = (edt - sdt).total_seconds()
    add_metric('Rate_Change', (sv.max() - sv.min()) / duration_seconds if duration_seconds > 0 else None)

    # Z-score
    zscore_max = ((sv - sv.mean()).abs() / sv.std()).max() if sv.std() > 0 else None
    add_metric('Zscore_Max', zscore_max)

    return pd.DataFrame(metrics)



```












-----

# PlantUMl Reference



# PyBMAD Architecture-First Method: Using PMMetrics App Analogy

## The Perfect Analogy: PMMetrics ↔ Particle Accelerator

Your PMMetrics app and a particle accelerator have surprisingly similar architectures!

| PMMetrics App | Particle Accelerator |
|---------------|---------------------|
| **Raw timeseries data** | **Raw particle beam** |
| **15-minute statistical buckets** | **Beam focusing/steering stages** |
| **Backend service queries devices** | **Lattice elements process particles** |
| **Frontend displays processed metrics** | **Diagnostics show beam parameters** |
| **Bootstrap 5 + Jinja2 templates** | **Python + BMAD visualization** |

## Step-by-Step: Architecture-First Method

### Step 1: Define Your System Architecture (Like PMMetrics System Design)

Just like you first designed PMMetrics before coding, we define the accelerator architecture first.

#### PMMetrics Architecture:
```python
# PMMetrics system architecture
class PMMetricsArchitecture:
    def __init__(self):
        self.components = {
            'data_sources': ['Device1', 'Device2', 'Device3'],
            'backend_service': 'Flask API',
            'data_processing': '15min statistical buckets',
            'frontend': 'Bootstrap 5 + Jinja2',
            'database': 'TimeSeries DB'
        }
```

#### Accelerator Architecture (Same Concept):
```python
# Accelerator system architecture
class AcceleratorArchitecture:
    def __init__(self):
        self.components = {
            'beam_source': 'Electron gun',
            'acceleration_stages': ['RF Cavity 1', 'RF Cavity 2'],
            'beam_processing': 'Focusing and steering magnets',
            'diagnostics': 'Beam position monitors',
            'control_system': 'Python + BMAD'
        }
```

### Step 2: Build Backend Service Components (Device Handlers ↔ Lattice Elements)

#### Your PMMetrics Backend Service:
```python
# PMMetrics backend - handles different device types
class DeviceHandler:
    def __init__(self, device_type):
        self.device_type = device_type
        
    def query_raw_data(self):
        """Query device for raw timeseries data"""
        pass
        
    def process_to_15min_buckets(self, raw_data):
        """Convert raw data to 15-minute statistical buckets"""
        pass

class MetricsProcessor:
    def __init__(self):
        self.devices = []
        
    def add_device(self, device):
        """Add a device to monitor"""
        self.devices.append(device)
        
    def process_all_devices(self):
        """Process data from all devices"""
        for device in self.devices:
            raw_data = device.query_raw_data()
            metrics = device.process_to_15min_buckets(raw_data)
```

#### BMAD Equivalent - Lattice Element Handlers:
```python
# BMAD backend - handles different accelerator components
class LatticeElementHandler:
    def __init__(self, element_type):
        self.element_type = element_type
        
    def configure_element(self):
        """Configure accelerator element parameters"""
        pass
        
    def process_beam(self, beam_data):
        """Process beam through this element"""
        pass

class AcceleratorProcessor:
    def __init__(self):
        self.elements = []
        
    def add_element(self, element):
        """Add an element to the beamline"""
        self.elements.append(element)
        
    def track_beam_through_all(self):
        """Track beam through all elements"""
        for element in self.elements:
            beam_state = element.process_beam(current_beam)
```

### Step 3: Create Configuration System (Like Your App Config)

#### PMMetrics Configuration:
```python
# config/pmmetrics_config.py
class PMMetricsConfig:
    def __init__(self):
        self.data_sources = {
            'device_1': {
                'ip': '192.168.1.100',
                'port': 502,
                'points': ['temp', 'pressure', 'flow'],
                'sample_rate': '1min'
            },
            'device_2': {
                'ip': '192.168.1.101', 
                'port': 502,
                'points': ['voltage', 'current', 'power'],
                'sample_rate': '30sec'
            }
        }
        
        self.processing = {
            'bucket_size': '15min',
            'statistics': ['mean', 'max', 'min', 'std'],
            'retention': '30days'
        }
        
        self.frontend = {
            'framework': 'Bootstrap 5',
            'template_engine': 'Jinja2',
            'refresh_rate': '5min'
        }
```

#### BMAD Configuration (Same Pattern):
```python
# config/accelerator_config.py
class AcceleratorConfig:
    def __init__(self):
        self.beam_source = {
            'type': 'electron_gun',
            'energy': '1 MeV',
            'current': '10 mA',
            'emittance': '1 mm-mrad'
        }
        
        self.acceleration_stages = {
            'rf_cavity_1': {
                'frequency': '2.856 GHz',
                'voltage': '50 MV',
                'length': '2.0 m'
            },
            'rf_cavity_2': {
                'frequency': '2.856 GHz', 
                'voltage': '50 MV',
                'length': '2.0 m'
            }
        }
        
        self.diagnostics = {
            'framework': 'Matplotlib',
            'template_system': 'Python scripts',
            'update_rate': '1Hz'
        }
```

### Step 4: Build the Main Application (Your Flask App ↔ BMAD Simulator)

#### Your PMMetrics Flask App:
```python
# app.py - Main PMMetrics application
from flask import Flask, render_template, jsonify
from config.pmmetrics_config import PMMetricsConfig
from backend.device_handler import DeviceHandler
from backend.metrics_processor import MetricsProcessor

app = Flask(__name__)

class PMMetricsApp:
    def __init__(self):
        self.config = PMMetricsConfig()
        self.processor = MetricsProcessor()
        self.setup_devices()
        
    def setup_devices(self):
        """Initialize all device handlers"""
        for device_name, device_config in self.config.data_sources.items():
            device = DeviceHandler(device_config)
            self.processor.add_device(device)
    
    @app.route('/')
    def dashboard(self):
        """Main dashboard - like your Bootstrap 5 + Jinja2 frontend"""
        metrics = self.processor.get_latest_metrics()
        return render_template('dashboard.html', metrics=metrics)
    
    @app.route('/api/metrics')
    def api_metrics(self):
        """API endpoint for real-time data"""
        return jsonify(self.processor.get_current_15min_buckets())

# Run the app
if __name__ == '__main__':
    pmmetrics = PMMetricsApp()
    app.run(debug=True)
```

#### BMAD Simulator (Same Structure):
```python
# simulator.py - Main BMAD application
import bmad
import matplotlib.pyplot as plt
from config.accelerator_config import AcceleratorConfig
from backend.lattice_handler import LatticeElementHandler
from backend.beam_processor import BeamProcessor

class AcceleratorSimulator:
    def __init__(self):
        self.config = AcceleratorConfig()
        self.processor = BeamProcessor()
        self.setup_lattice()
        
    def setup_lattice(self):
        """Initialize all lattice elements"""
        for element_name, element_config in self.config.acceleration_stages.items():
            element = LatticeElementHandler(element_config)
            self.processor.add_element(element)
    
    def run_dashboard(self):
        """Main dashboard - like your Bootstrap frontend but for beam optics"""
        beam_metrics = self.processor.get_latest_beam_parameters()
        self.plot_beam_optics(beam_metrics)
        
    def get_api_data(self):
        """API equivalent - current beam parameters"""
        return self.processor.get_current_beam_state()

# Run the simulator
if __name__ == '__main__':
    accelerator = AcceleratorSimulator()
    accelerator.run_dashboard()
```

### Step 5: Frontend Templates (Bootstrap 5 ↔ Matplotlib Visualizations)

#### Your PMMetrics Frontend Template:
```html
<!-- templates/dashboard.html - Your Bootstrap 5 + Jinja2 -->
<!DOCTYPE html>
<html>
<head>
    <title>PMMetrics Dashboard</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
    <div class="container-fluid">
        <h1>PMMetrics Dashboard</h1>
        
        <div class="row">
            {% for device_name, metrics in metrics.items() %}
            <div class="col-md-6">
                <div class="card">
                    <div class="card-header">{{ device_name }}</div>
                    <div class="card-body">
                        <h5>15-Minute Statistics</h5>
                        <p>Mean: {{ metrics.mean }}</p>
                        <p>Max: {{ metrics.max }}</p>
                        <p>Min: {{ metrics.min }}</p>
                        <!-- Chart would go here -->
                    </div>
                </div>
            </div>
            {% endfor %}
        </div>
    </div>
    
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

#### BMAD Visualization (Same Concept):
```python
# visualization.py - BMAD equivalent of your Bootstrap frontend
import matplotlib.pyplot as plt
from matplotlib.patches import Rectangle

class AcceleratorDashboard:
    def __init__(self, beam_data):
        self.beam_data = beam_data
        
    def create_dashboard(self):
        """Create visual dashboard - like your Bootstrap layout"""
        fig, axes = plt.subplots(2, 2, figsize=(15, 10))
        
        # Top left: Beam optics (like your device metrics)
        axes[0,0].plot(self.beam_data['s'], self.beam_data['beta_x'], 'b-', label='βx')
        axes[0,0].plot(self.beam_data['s'], self.beam_data['beta_y'], 'r-', label='βy')
        axes[0,0].set_title('Beam Optics (like Device 1 metrics)')
        axes[0,0].legend()
        
        # Top right: Energy profile (like your 15-min buckets)
        axes[0,1].plot(self.beam_data['s'], self.beam_data['energy'])
        axes[0,1].set_title('Energy Profile (like statistical buckets)')
        
        # Bottom left: Lattice layout (like your device status)
        self.draw_lattice_layout(axes[1,0])
        axes[1,0].set_title('Accelerator Layout (like device locations)')
        
        # Bottom right: Current status (like real-time metrics)
        self.show_current_parameters(axes[1,1])
        axes[1,1].set_title('Current Parameters (like live metrics)')
        
        plt.tight_layout()
        plt.show()
        
    def draw_lattice_layout(self, ax):
        """Draw accelerator components - like showing device status"""
        components = [
            {'name': 'Gun', 'start': 0, 'length': 0.5, 'color': 'red'},
            {'name': 'RF1', 'start': 0.5, 'length': 2.0, 'color': 'blue'},
            {'name': 'Quad', 'start': 2.5, 'length': 0.5, 'color': 'green'},
            {'name': 'RF2', 'start': 3.0, 'length': 2.0, 'color': 'blue'}
        ]
        
        for comp in components:
            rect = Rectangle((comp['start'], -0.5), comp['length'], 1.0,
                           facecolor=comp['color'], alpha=0.7)
            ax.add_patch(rect)
            ax.text(comp['start'] + comp['length']/2, 0, comp['name'],
                   ha='center', va='center')
```

## The Key Insight: Same Architectural Pattern!

### PMMetrics Flow:
1. **Raw Data** (from devices) → **Processing** (15-min buckets) → **Frontend** (Bootstrap dashboard)

### BMAD Flow:  
1. **Raw Beam** (from source) → **Processing** (lattice elements) → **Frontend** (visualization dashboard)

### Both Use:
- **Configuration-driven architecture**
- **Modular backend services** 
- **API-style data flow**
- **Visual frontend dashboards**
- **Real-time monitoring capabilities**

## Step-by-Step Commands (Just Like Setting Up PMMetrics)

### Day 1: Setup (Like Setting Up Your Flask App)
```bash
# Install dependencies (like pip install flask)
pip install matplotlib numpy scipy

# Create project structure (like your Flask project)
mkdir accelerator_project
cd accelerator_project
mkdir config backend templates static
```

### Day 2: Build Configuration (Like Your App Config)
```bash
# Create config files (like your PMMetrics config)
python config/accelerator_config.py  # Test configuration
```

### Day 3: Build Backend (Like Your Device Handlers)
```bash  
# Create backend services (like your device query services)
python backend/lattice_handler.py    # Test lattice elements
python backend/beam_processor.py     # Test beam processing
```

### Day 4: Create Frontend (Like Your Bootstrap Dashboard)
```bash
# Create visualization (like your Jinja2 templates)
python visualization.py              # Test dashboard
```

### Day 5: Run Complete System (Like Running Your Flask App)
```bash
# Run the complete simulator (like flask run)
python simulator.py                  # Complete accelerator simulation
```

## The Beautiful Part: You Already Know This Pattern!

Since you built PMMetrics with:
- **Flask backend** handling device queries
- **Bootstrap 5 + Jinja2** for frontend
- **15-minute statistical processing**

You can easily understand BMAD with:
- **Python backend** handling lattice elements  
- **Matplotlib + Python** for visualization
- **Beam parameter processing**

The architecture is identical - you're just processing particles instead of device metrics!

## Next Steps

1. **Start with the config** (like you did with PMMetrics)
2. **Build one backend handler** (like one device type)
3. **Create simple visualization** (like one Bootstrap card)
4. **Add more components incrementally** (like adding more devices)

The architecture-first approach works the same way for both systems!







```

@startuml
!theme vibrant
skinparam defaultFontName Consolas
skinparam defaultFontSize 22

title Metrics Module – Layered Architecture with Notes

' Define layers
rectangle "🧑‍💼 User Layer" {
  actor User
}

package "🐍 Application Layer (Python)" as app {
  control "[def get_data()]" as PMGet #lightblue
  component "[def compute_metrics()]" as Compute #lightgreen
  control "[def put_metrics()]" as PMPut #lightyellow

}

  note as NoteCompute #lightgreen
    Calculates KPIs on DataFrame including:\n
    - Base (count, mean, median, etc.)\n
    - Behavior / Quality (flatline, outliers)\n
    - Distribution shape (skewness, kurtosis)\n
    - Trend / drift metrics (slope, momentum)
  end note

package "🗄️ Data Layer (PostgreSQL)" as dbs {

  control "[function pgsql_get_dataset()]" as PGGet #lightblue
  note left of PMGet  #lightblue
    Retrieves raw sensor data from PostgreSQL
    - Calls pgsql_get_dataset()
    - Returns DataFrame with 5 days historical data
  end note
  control "[pgsql_put_metrics()]" as PGPut #lightyellow
  note right of PMPut #lightyellow
    Serializes and stores computed KPIs\n
    - Calls pgsql_put_metrics()\n
    - Upserts metrics into metrics_result table
  end note
}
  database "ADS" as ads #lightgrey
app .d[hidden]. dbs

User -d-> PMGet : <b>[1.]</b> Run(tid,sid...) 
PMGet <.d. PGGet : <b>[2.]</b>  Get_dataset(sid...)
PGGet <.d. ads : <b>[3.]</b>  SELECT raw data for last 5 similar weekdays
PMGet .r.> Compute : [4.] compute_metrics(df)
Compute .r.> PMPut : [5.] put_metrics(metrics_df)
PMPut ..> PGPut : <b>[6.]</b> Store metrics in DB
PGPut ..> ads : <b>[7.]</b> INSERT/UPDATE metrics_result
User <-- PMPut : <b>[8.]</b> OK


NoteCompute =d[#lightgreen]=> app

@enduml

```

```
@startuml
!theme mars
@startuml
!theme mars
skinparam componentStyle rectangle

package "App Layer" {
  entity "Dashboard UI"
}

package "Service Layer" {
  interface "REST API Service"
}

package "Manager Layer" {
  [MetricsManager]
  [MetricsGenerator]
}

package "Storage Layer" {
  [Retriever]
  [Subscriber]
  [Publisher]
}

' Relationships
[Dashboard UI] --> [REST API Service] : calls
[REST API Service] --> [MetricsManager] : delegates request
[MetricsManager] --> [MetricsGenerator] : computes metrics
[MetricsManager] <--> [Subscriber] : fetch cached metrics
[MetricsManager] <--> [Retriever] : fetch raw data
[MetricsManager] --> [Publisher] : save computed metrics
database "PGSQL" as db
[Retriever] <-- db
[Subscriber] <-- db
[Publisher] --> db

@enduml

```

# Design Approach

# Overview

## Metrics Module Overview
This module provides a comprehensive framework for computing key performance indicators (KPIs) on time-series sensor data to support monitoring, analytics, and predictive modeling.

![image](https://github.com/user-attachments/assets/cb425859-b92d-43db-8018-6dcdb37eea37)


It operates in three main stages:

1. Data Retrieval: Efficiently queries historical and recent sensor data (e.g., last 5 matching weekdays for the target hour) from a PostgreSQL database, ensuring enough context for accurate metric calculations.
2. Metrics Calculation: Calculates a rich set of KPIs grouped into Base, Behavior/Quality, Distribution Shape, and Trend categories. These metrics capture data completeness, signal quality, statistical properties, and temporal patterns necessary for fault detection, anomaly analysis, drift detection, and system performance tracking.
3. Data Storage: Inserts or updates the computed KPIs back into PostgreSQL for easy retrieval by dashboards, alerting systems, or machine learning pipelines.

The design leverages Python with pandas and numpy for data processing, providing flexibility for future enhancements and advanced analytics, while relying on PostgreSQL for scalable storage and efficient querying.



-----


----

## 🧩 Base KPIs

These KPIs provide the fundamental statistical summary of the sensor data, including counts, central tendencies, and ranges. They establish a baseline understanding of data completeness and basic characteristics, forming the foundation for more advanced analytics.

| KPI Name                | Purpose                            | Formula / Logic                      | Notes                           |
| ----------------------- | ---------------------------------- | ------------------------------------ | ------------------------------- |
| Actual\_Count           | Actual received samples            | `len(samplevalue)`                   | Measures data completeness      |
| Expected\_Config\_Count | Design-configured expected samples | Parameter from config (e.g. 3600/hr) | Useful for data SLA comparisons |
| Expected\_Hist\_Count   | Historical average samples         | `mean(expectedcount)`                | Useful for dynamic expectations |
| Coverage\_Pct\_Config   | Coverage vs config                 | `Actual_Count / Config_Count * 100`  |                                 |
| Coverage\_Pct\_Hist     | Coverage vs historical mean        | `Actual_Count / Hist_Count * 100`    |                                 |
| Missing\_Pct\_Config    | % missing wrt config               | `100 - Coverage_Pct_Config`          |                                 |
| Missing\_Pct\_Hist      | % missing wrt history              | `100 - Coverage_Pct_Hist`            |                                 |
| Actual\_Mean            | Central tendency                   | `mean(samplevalue)`                  |                                 |
| Actual\_Median          | Robust central point               | `median(samplevalue)`                |                                 |
| Actual\_Mode            | Most common value                  | `mode(samplevalue)`                  |                                 |
| Actual\_Min             | Lowest value                       | `min(samplevalue)`                   |                                 |
| Actual\_Max             | Highest value                      | `max(samplevalue)`                   |                                 |
| Actual\_Range           | Spread                             | `max - min`                          |                                 |



## ⚙️ Behavior / Quality KPIs

These KPIs measure the quality and reliability of the sensor data by detecting anomalies such as stuck values, constant readings, or outliers. They help identify sensor faults or data issues that could degrade the accuracy of analytics and predictive models.

| KPI Name         | Purpose                                | Formula / Logic                     | Analytics / Prediction Notes                       |
| ---------------- | -------------------------------------- | ----------------------------------- | -------------------------------------------------- |
| `Flatline_Pct`   | Percent of readings that didn’t change | `(DIFF == 0).count() / total * 100` | Detects stuck or frozen sensors                    |
| `Outlier_Count`  | Number of 3-sigma outliers             | `COUNT(abs(x - mean) > 3*std)`      | Indicates system instability or faulty data        |
| `Value_Constant` | Checks if value never changed          | `1 if MIN == MAX else 0`            | Total flatline means dead signal or fixed override |



## 📊 Distribution Shape KPIs

These KPIs characterize the statistical distribution of the sensor data. Understanding the shape, spread, and symmetry helps in choosing appropriate models, detecting shifts in data behavior, and identifying unusual events.

| KPI Name        | Purpose                  | Formula / Logic    | Analytics / Prediction Notes                                          |
| --------------- | ------------------------ | ------------------ | --------------------------------------------------------------------- |
| `Stddev`        | Measure of variation     | `std(samplevalue)` | Indicates how spread the readings are; useful for trend window sizing |
| `Variance`      | Total spread             | `var(samplevalue)` | Alternate view to std; used in statistical forecasting                |
| `IQR`           | Spread between quartiles | `Q3 - Q1`          | Good for outlier-resistant volatility measurement                     |
| `Skewness`      | Data symmetry            | `skew()`           | Skewed data might need transformation before training                 |
| `Kurtosis`      | Data peak shape          | `kurtosis()`       | Helps assess presence of frequent extreme events                      |
| `Percentile_95` | High percentile boundary | `quantile(0.95)`   | Used for setting control limits and anomaly thresholds                |


## 📈 Trend & Change KPIs

These KPIs capture the temporal dynamics and patterns in the data, such as trends, drifts, and sudden changes. They are vital for early detection of system degradation, concept drift in models, or operational shifts.

| KPI Name         | Purpose                                     | Formula / Logic                        | Analytics / Prediction Notes                               |
| ---------------- | ------------------------------------------- | -------------------------------------- | ---------------------------------------------------------- |
| `Slope_Trend`    | Slope of value over time                    | Linear regression of time vs value     | Detects increasing or decreasing trend                     |
| `Drift_Score`    | Deviation from historical mean              | `(Current mean - Previous mean) / std` | Used in ML for concept drift or state transition detection |
| `Momentum_Trend` | Raw delta between current and previous mean | `Current mean - Previous mean`         | Highlights sharp shifts in behavior                        |
| `Rate_Change`    | Change rate per second                      | `(max - min) / (duration_in_sec)`      | Useful in process monitoring (e.g. flow rates)             |
| `Zscore_Max`     | Largest z-score across values               | `max(abs(zscore))`                     | Used for detecting extreme outliers                        |



## 📊 Hourly KPI Metrics

| Metric Name               | Purpose / Why This Metric?                                  | Use for Prediction or Analysis                          | Python (calls backend)                                     |
|---------------------------|-------------------------------------------------------------|----------------------------------------------------------|-------------------------------------------------------------|
| `Actual_Mean`             | Average value over the hour                                 | Baseline for behavior tracking, forecast input          | `pgmetrics_mean(tid, sid, sdt, edt)`                        |
| `Actual_Median`           | Robust central tendency                                     | More reliable in skewed/noisy data                      | `pgmetrics_median(...)`                                     |
| `Actual_Min`              | Lowest value detected                                       | Used in floor-limit detection                           | `pgmetrics_min(...)`                                        |
| `Actual_Max`              | Highest value detected                                      | Detect spikes, ceiling condition                        | `pgmetrics_max(...)`                                        |
| `Actual_Range`            | Difference between max and min                              | Simple volatility indicator                             | `pgmetrics_range(...)`                                      |
| `Actual_Count`            | Number of samples received                                  | Checks if data completeness meets expectations          | `pgmetrics_count(...)`                                      |
| `Expected_Daily_Count`    | Static config value for daily sampling                      | Used to estimate hourly expected count                  | `pgmetrics_expected_daily_count(tid, sid)`                  |
| `Expected_Hourly_Count`   | Derived from daily config / 24                              | Used to calculate coverage                              | `Expected_Daily_Count / 24`                                 |
| `Expected_Historical_Count` | Rolling 30-day average for hour                           | Data-driven threshold base                              | `pgmetrics_expected_historical_count(...)`                  |
| `Normalized_Count_Hist`   | `Actual_Count / Historical_Expected_Count`                  | Used in clustering or threshold logic                   | Python calculation                                          |
| `Sample_Coverage_Pct`     | `Actual_Count / Expected_Config_Count`                      | Percentage of ideal samples seen                        | Python calculation                                          |
| `KMeans_Cluster_ID`       | Cluster ID from k-means model                               | Used to assign behavior category                        | `kmeans.predict([[normalized_count]])`                      |
| `Anomaly_Label`           | Derived from frequency of cluster                           | Used for alert logic and visual tagging                 | `"Expected" / "Anomalous"` based on cluster frequency       |

----


# Implementing PMMetrics
A Python script that queries ADS for datasets for a point (sid) and produces metrics resultset to be stored in ADS


## Paramters
- Parameters & Example	Notes

`tid` :	'32dlkfjge399u'	Tenant identifier

`sid`	 : 3535	Sensor / point ID

`year`	: 2025	Extracted from sdt

`month`	: 6	Month number (1–12)

`dayofmonth` :	25	specifc day of month

`hourofday` :	14	edt.hour - sdt.hour (0–23)

`metric_name` :	'Actual_Mean'	E.g. 'Actual_Median', 'Actual_Count'

`metric_value` :	12.4	Float result

`sdt` : start datetime for absolute datetime

`edt`: end datetime for absolute datetime

`res` :	'hourly'	Resolution for metrics

`dur` :	'yesterday'	used for relative timerange

## Python omponent Code

| Layer              | Role                                                                |
| ------------------ | ------------------------------------------------------------------- |
| **Data Ingestion** | DataFrame is assumed to come from a PostgreSQL function call.       |
| **Computation**    | Handles 25+ KPIs grouped across Base, Behavior, Distribution, Trend |
| **Output Format**  | Output is a DataFrame ready to be inserted back into PostgreSQL.    |



- Example code shared as per the design above
```
import pandas as pd
import numpy as np
from datetime import datetime
from typing import Optional, List, Dict

# === Main Compute Function ===

def compute_metrics_from_dataset(tid: str, sid: int, df: pd.DataFrame,
                                 sdt: datetime, edt: datetime,
                                 res: str = 'hourly',
                                 dur: Optional[str] = None,
                                 expected_config_count: Optional[int] = None,
                                 previous_mean: Optional[float] = None) -> pd.DataFrame:
    """
    Compute all KPIs from 1-minute sample data grouped to an hourly resolution.
    """

    if df.empty:
        return pd.DataFrame()

    metrics: List[Dict] = []

    def add_metric(name: str, value: Optional[float]):
        metrics.append({
            'tid': tid,
            'sid': sid,
            'year': sdt.year,
            'month': sdt.month,
            'dayofmonth': sdt.day,
            'hourofday': sdt.hour,
            'metric_name': name,
            'metric_value': round(value, 4) if pd.notnull(value) else None,
            'sdt': sdt,
            'edt': edt,
            'res': res,
            'dur': dur or ''
        })

    sv = df['samplevalue'].dropna()
    ec_hist = df['expectedcount'].mean() if 'expectedcount' in df.columns else None
    ec_conf = expected_config_count

    # === 📌 Base Metrics ===
    add_metric('Actual_Count', len(sv))
    add_metric('Expected_Config_Count', ec_conf)
    add_metric('Expected_Hist_Count', ec_hist)

    if ec_conf:
        add_metric('Coverage_Pct_Config', (len(sv) * 100.0 / ec_conf))
        add_metric('Missing_Pct_Config', 100.0 - (len(sv) * 100.0 / ec_conf))
    else:
        add_metric('Coverage_Pct_Config', None)
        add_metric('Missing_Pct_Config', None)

    if ec_hist:
        add_metric('Coverage_Pct_Hist', (len(sv) * 100.0 / ec_hist))
        add_metric('Missing_Pct_Hist', 100.0 - (len(sv) * 100.0 / ec_hist))
    else:
        add_metric('Coverage_Pct_Hist', None)
        add_metric('Missing_Pct_Hist', None)

    add_metric('Actual_Mean', sv.mean())
    add_metric('Actual_Median', sv.median())
    add_metric('Actual_Mode', sv.mode().iloc[0] if not sv.mode().empty else None)
    add_metric('Actual_Min', sv.min())
    add_metric('Actual_Max', sv.max())
    add_metric('Actual_Range', sv.max() - sv.min())

    # === ⚙️ Behavior / Quality KPIs ===
    flat_pct = (sv.diff().fillna(1) == 0).sum() * 100.0 / len(sv)
    add_metric('Flatline_Pct', flat_pct)
    outliers = ((sv - sv.mean()).abs() > (3 * sv.std())).sum()
    add_metric('Outlier_Count', outliers)
    add_metric('Value_Constant', 1 if sv.min() == sv.max() else 0)

    # === 📊 Distribution Shape KPIs ===
    add_metric('Stddev', sv.std())
    add_metric('Variance', sv.var())
    add_metric('IQR', sv.quantile(0.75) - sv.quantile(0.25))
    add_metric('Skewness', sv.skew())
    add_metric('Kurtosis', sv.kurtosis())
    add_metric('Percentile_95', sv.quantile(0.95))

    # === 📈 Trend & Change KPIs ===
    if 'timeofsample' in df.columns:
        df_sorted = df.sort_values('timeofsample')
        x = pd.to_datetime(df_sorted['timeofsample']).astype(np.int64) // 10**9
        y = df_sorted['samplevalue']
        if len(x) > 1:
            slope = np.polyfit(x, y, 1)[0]
            add_metric('Slope_Trend', slope)
        else:
            add_metric('Slope_Trend', None)
    else:
        add_metric('Slope_Trend', None)

    # Drift-related KPIs
    if previous_mean and sv.std() > 0:
        drift = (sv.mean() - previous_mean) / sv.std()
        add_metric('Drift_Score', drift)
        add_metric('Momentum_Trend', sv.mean() - previous_mean)
    else:
        add_metric('Drift_Score', None)
        add_metric('Momentum_Trend', None)

    # Rate of change
    duration_seconds = (edt - sdt).total_seconds()
    add_metric('Rate_Change', (sv.max() - sv.min()) / duration_seconds if duration_seconds > 0 else None)

    # Z-score
    zscore_max = ((sv - sv.mean()).abs() / sv.std()).max() if sv.std() > 0 else None
    add_metric('Zscore_Max', zscore_max)

    return pd.DataFrame(metrics)



```












-----

# PlantUMl Reference


```

@startuml
!theme vibrant
skinparam defaultFontName Consolas
skinparam defaultFontSize 22

title Metrics Module – Layered Architecture with Notes

' Define layers
rectangle "🧑‍💼 User Layer" {
  actor User
}

package "🐍 Application Layer (Python)" as app {
  control "[def get_data()]" as PMGet #lightblue
  component "[def compute_metrics()]" as Compute #lightgreen
  control "[def put_metrics()]" as PMPut #lightyellow

}

  note as NoteCompute #lightgreen
    Calculates KPIs on DataFrame including:\n
    - Base (count, mean, median, etc.)\n
    - Behavior / Quality (flatline, outliers)\n
    - Distribution shape (skewness, kurtosis)\n
    - Trend / drift metrics (slope, momentum)
  end note

package "🗄️ Data Layer (PostgreSQL)" as dbs {

  control "[function pgsql_get_dataset()]" as PGGet #lightblue
  note left of PMGet  #lightblue
    Retrieves raw sensor data from PostgreSQL
    - Calls pgsql_get_dataset()
    - Returns DataFrame with 5 days historical data
  end note
  control "[pgsql_put_metrics()]" as PGPut #lightyellow
  note right of PMPut #lightyellow
    Serializes and stores computed KPIs\n
    - Calls pgsql_put_metrics()\n
    - Upserts metrics into metrics_result table
  end note
}
  database "ADS" as ads #lightgrey
app .d[hidden]. dbs

User -d-> PMGet : <b>[1.]</b> Run(tid,sid...) 
PMGet <.d. PGGet : <b>[2.]</b>  Get_dataset(sid...)
PGGet <.d. ads : <b>[3.]</b>  SELECT raw data for last 5 similar weekdays
PMGet .r.> Compute : [4.] compute_metrics(df)
Compute .r.> PMPut : [5.] put_metrics(metrics_df)
PMPut ..> PGPut : <b>[6.]</b> Store metrics in DB
PGPut ..> ads : <b>[7.]</b> INSERT/UPDATE metrics_result
User <-- PMPut : <b>[8.]</b> OK


NoteCompute =d[#lightgreen]=> app

@enduml

```