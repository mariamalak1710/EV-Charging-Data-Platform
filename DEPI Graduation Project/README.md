# ⚡ EV Charging Data Engineering & Analytics Pipeline

An end-to-end Data Engineering and Dimensional Modeling graduation project built under the **Digital Egypt Pioneers Initiative (DEPI)**. The pipeline ingests, cleans, transforms, and models real-world Electric Vehicle (EV) charging session and station telemetry data into an analytics-ready Star Schema using **Microsoft Fabric**, **PySpark**, and **Python**.

---

## 🏗️ Architecture & Workflow

1. **Data Ingestion & Lakehouse Storage:** Raw EV charging session logs, station metadata, and telemetry records are ingested into a **Microsoft Fabric Lakehouse** (`Delta Lake` tables).
2. **Data Cleaning & Standardization:** Automated PySpark & Python scripts handle schema enforcement, missing values, timestamp standardization, and deduplication.
3. **Dimensional Modeling (Star Schema):** Transformed clean datasets into a **v2 Star Schema** consisting of Fact and Dimension tables optimized for BI reporting and analytical queries:
   * **Fact Tables:** `dm_fact_session`, `dm_fact_session_daily_station`, `dm_fact_session_monthly_station`, `dm_fact_telemetry`, `dm_fact_telemetry_daily`, `fact_charger_occupancy`, `fact_frequent_user_load`, `fact_hourly_session_intervals`, `fact_telemetry_measurements`.
   * **Dimension & Reference Tables:** `dm_dim_station`, `dm_dim_station_history`, `dm_dim_date`, `dm_dim_month`, `dm_dim_time`, `dm_dim_source`, `ref_canada_vehicle_stats`, `ref_montreal_charger_stats`.
4. **Exploratory Analysis & Validation:** Automated data quality validation (`dm_model_validation`) and analytical reporting on charger utilization, energy consumption, and peak charging intervals.

---

### ☁️ External Download Links for Large Tables (>100 MB)
Due to GitHub's 100 MB single-file size limit, the two largest compressed Star Schema tables (`dataset_final_session.csv.gz` — 243 MB, and `dm_fact_session.csv.gz` — 336 MB) are hosted externally on Google Drive:

* 📦 **[Download Large Compressed Tables (Google Drive)]( https://drive.google.com/drive/folders/1m6i0UQY5qyx9hz9RbkMeeX2eYm0DXNUJ )**

## 📂 Repository Structure

```text
DEPI Graduation Project/
├── Notebooks/               # Exploration, dimensional modeling (v2), Lakehouse export, and EDA report notebooks
├── Pipeline/                # End-to-end ETL ingestion, cleaning, and orchestration pipelines
├── utils/                   # Modular helper scripts for session copying, station processing, and telemetry metrics
├── compressed_tables/       # Exported Star Schema Fact & Dimension tables compressed in .csv.gz format
├── archive/                 # Legacy v1 dimensional modeling scripts preserved for version reference
├── Raw_data/                # [Excluded from Git] Uncompressed multi-gigabyte raw CSV datasets
├── .gitignore               # Git rules excluding multi-GB raw data, caches, and environment files
└── README.md                # Project documentation

