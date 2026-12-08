# CareSync: Databricks Lakehouse Notebooks (Landing → Bronze → Silver → Gold)

The Databricks layer of the **CareSync Health Network** data engineering project. These notebooks take raw healthcare data (patients, hospitals, doctors, insurance providers and lab results) from a landing volume through a **medallion architecture** and produce three analytics-ready **gold reporting tables**.

The notebooks are **parameterized with Databricks widgets**, so one generic notebook can load any table. This makes them easy to call from an orchestrator such as Azure Data Factory or Databricks Jobs.

---

## Architecture

```
 Landing volume (parquet / csv files, partitioned by source system, table and timestamp)
        │
        ▼   landing_to_bronze.ipynb
 ┌────────────────────┐
 │ BRONZE             │  raw data as landed
 │ adb_caresync.bronze│  + landing_timestamp + insert_timestamp
 └─────────┬──────────┘
        │   bronze_to_silver.ipynb   (FULL / APPEND / MERGE)
        ▼
 ┌────────────────────┐
 │ SILVER             │  patients, hospitals, doctors,
 │ adb_caresync.silver│  insurance_providers, lab_results, calendar
 └─────────┬──────────┘
        │   Gold/NB_*.ipynb   (CREATE OR REPLACE TABLE ... AS SELECT)
        ▼
 ┌────────────────────┐
 │ GOLD               │  patient_360
 │ adb_caresync.gold  │  hospital_daily_summary
 │                    │  lab_test_trends
 └────────────────────┘
```

---

## Repository Structure

| File | Layer | Purpose |
|------|-------|---------|
| `landing_to_bronze.ipynb` | Landing → Bronze | Reads newly landed files and appends them to a Bronze table with audit columns |
| `bronze_to_silver.ipynb` | Bronze → Silver | Loads one landing batch into Silver using a FULL, APPEND or MERGE strategy |
| `Prepare calender table.ipynb` | Silver | Builds the `silver.calendar` date dimension |
| `Gold/NB_patient_360.ipynb` | Silver → Gold | One row per patient with hospital, insurance and lab summary |
| `Gold/NB_hospital_daily_summary.ipynb` | Silver → Gold | One row per hospital per day with volumes, rates and day-over-day trend |
| `Gold/NB_lab_test_trends.ipynb` | Silver → Gold | One row per test type per month with month-over-month abnormal-rate change |
| `Gold/sttm_silver_to_gold.xlsx` | Documentation | Source-to-Target Mapping (STTM) that defines every gold table |
| `New Notebook 2026-12-02 17_54_59.ipynb` | Scratch | Ad-hoc queries to compare Bronze and Silver for `insurance_providers` and `doctors` |

---

## Layer Details

### 1. Landing → Bronze (`landing_to_bronze`)

**Widgets:** `source_system`, `table_name`, `landing_timestamp`, `source_file_format` (default `parquet`, `csv` also supported)

- Reads from `/Volumes/adb_caresync/landing/landing_volume/<source_system>/<table_name>/<landing_timestamp>/`.
- **Exits gracefully** (no failure) if the landing folder doesn't exist or has no files, so a run with no new data is a no-op.
- Adds two audit columns: `landing_timestamp` (when the file arrived) and `insert_timestamp` (when Bronze was written).
- **Appends** to `adb_caresync.bronze.<table_name>`, so Bronze keeps the full raw history.

### 2. Bronze → Silver (`bronze_to_silver`)

**Widgets:** `landing_timestamp`, `table_name`, `merge_keys`, `load_type`

- Reads **only the requested batch** from Bronze by filtering on `landing_timestamp`.
- Adds `ingest_timestamp` and `update_timestamp` columns.
- Writes to `adb_caresync.silver.<table_name>` using the chosen `load_type`:

| Load type | Behaviour |
|-----------|-----------|
| `FULL` | Overwrites the Silver table with the batch |
| `APPEND` | Appends the batch to the Silver table |
| `MERGE` | Upserts on `merge_keys` using Delta `MERGE`: deduplicates the batch on the keys, updates matched rows (keeping the original `ingest_timestamp`), and inserts new rows. The first run creates the table. |

- Uses a null-safe join (`<=>`) for the merge condition, logs row counts before and after, and reports rows inserted and updated from Delta history.
- Raises a clear error for an unsupported `load_type`, or for `MERGE` without `merge_keys`.
- Returns the processed record count via `dbutils.notebook.exit`, so an orchestrator can log it.

### 3. Calendar dimension (`Prepare calender table`)

Builds `adb_caresync.silver.calendar` with **one row per day from 1940-01-01 to 2030-12-31**: `date_key` (yyyyMMdd), year, leap-year flag, half-year, quarter, month and week attributes (ISO-8601 weeks), period start and end dates, and weekday/weekend flags. Validation queries check the row count against the expected day count and verify leap days.

### 4. Silver → Gold (`Gold/`)

All gold tables are rebuilt on every run with `CREATE OR REPLACE TABLE ... AS SELECT`, follow a **LEFT JOIN policy** (no rows are dropped for missing child data), and are defined in the STTM spreadsheet. Each notebook ends with reconciliation queries against Silver and returns its row count.

| Gold table | Grain | Built from | Highlights |
|------------|-------|------------|------------|
| `gold.patient_360` | One row per patient | `patients` + `hospitals` + `insurance_providers` + aggregated `lab_results` | Age, registered hospital, insurance provider, `total_tests`, `abnormal_test_count`, `critical_test_count`, `last_test_date` |
| `gold.hospital_daily_summary` | One row per hospital per day | `lab_results` + `hospitals` + `calendar` | Tests, unique patients, active doctors, abnormal and critical counts and rates, `prev_day_total_tests`, `test_volume_change_pct` (using `LAG()`) |
| `gold.lab_test_trends` | One row per test type per month | `lab_results` + `calendar` | Test volumes, abnormal and critical rates, `prev_month_abnormal_rate_pct`, `abnormal_rate_change_pct` (using `LAG()`) |

---

## Source-to-Target Mapping (STTM)

`Gold/sttm_silver_to_gold.xlsx` is the design document behind the gold layer. It contains an overview sheet with naming conventions and the available Silver tables, plus one sheet per gold table that lists:

- Target table, notebook name, grain and driving table
- Joins, filters and load type
- Window functions used
- A column-level mapping: target column, data type, source column, transformation rule and description

It was written so that engineers, or AI code-generation tools such as Databricks Genie, can build the Silver → Gold notebooks directly from it.

---

## Example Business Questions the Gold Layer Answers

- Which patients have the most abnormal or critical lab results, and when were they last tested?
- How busy is each hospital day to day, and where do lab volumes spike or drop?
- Which lab tests are trending towards more abnormal results month over month?

---

## Tech Stack

- **Azure Databricks** (Unity Catalog catalog `adb_caresync` with schemas `landing`, `bronze`, `silver` and `gold`)
- **Delta Lake** (`MERGE`, overwrite and append loads)
- **PySpark** and **Spark SQL**
- **Unity Catalog Volumes** for the landing zone
- **Databricks widgets** for parameterized, orchestration-friendly notebooks
- **GitHub** integration for version control

---

## Design Highlights

- **Metadata-driven and reusable:** one landing → bronze notebook and one bronze → silver notebook serve every table through parameters.
- **Idempotent and safe:** empty landing runs exit cleanly, MERGE deduplicates on keys, and each Silver load processes exactly one landing batch.
- **Full lineage:** `landing_timestamp`, `insert_timestamp`, `ingest_timestamp` and `update_timestamp` make it easy to trace when data arrived and when it was processed.
- **Documentation first:** gold tables are specified in an STTM and reconciled against Silver after each build.

---

## Author

**Jaydeep** ([@jaydeep-1998](https://github.com/jaydeep-1998))
