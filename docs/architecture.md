# Technical Architecture – OnionMandi Insights

## 1. Project Overview

**Project Name:** OnionMandi Insights

**Project Type:** Data Engineering and Market Intelligence System

**Target Location:** Nashik District, Maharashtra, India

**Primary Users:** Onion Farmer Producer Organisations (FPOs) and farmer groups.

### Architecture Objective

The objective of this architecture is to design an automated data engineering pipeline that collects onion mandi prices and rainfall information from public sources, processes and validates the data, stores it in PostgreSQL, and generates weekly mandi comparison reports.

The system will use Python for ingestion, PostgreSQL for storage, dbt for transformations, Apache Airflow for orchestration, and Pytest for data validation.

---

## 2. High-Level System Architecture

The system will follow a layered data engineering architecture.

### Architecture Diagram

```text
                 PUBLIC DATA SOURCES
                         |
             +-----------+-----------+
             |                       |
        Agmarknet                Open-Meteo
       Onion Prices              Rainfall Data
             |                       |
             +-----------+-----------+
                         |
                         v
                 DATA INGESTION
                      Python
                    + Pandas
                         |
                         v
                 RAW DATA LAYER
                    PostgreSQL
                         |
                         v
               DATA VALIDATION
                     Pytest
                         |
                         v
              DATA TRANSFORMATION
                       dbt
                         |
              +----------+----------+
              |                     |
              v                     v
         Staging Models        Analytical Models
              |                     |
              +----------+----------+
                         |
                         v
               FINAL DATA LAYER
                    PostgreSQL
                         |
                         v
                 WEEKLY REPORT
              Mandi Price Comparison
                         |
                         v
                  FPO / FARMER
```

**Orchestration:** Apache Airflow will manage the pipeline execution, dependencies, retries and monitoring.

**Infrastructure:** Docker Compose will provide a reproducible environment for the required services.

---

## 3. Architecture Components

### 3.1 Data Sources

The project will use two public data sources.

**Source 1: Agmarknet**

Purpose:
- Collect daily onion mandi prices.
- Identify market locations.
- Collect minimum, maximum and modal prices.
- Capture available market arrival information.

Data fields (subject to source availability):
- Market date
- State
- District
- Market name
- Commodity
- Variety
- Minimum price
- Maximum price
- Modal price
- Arrivals

**Source 2: Open-Meteo**

Purpose:
- Collect rainfall information.
- Associate rainfall with relevant mandi locations.
- Support historical market and weather comparisons.

Data fields:
- Date
- Latitude
- Longitude
- Rainfall amount
- Weather location

The actual fields will depend on the selected API response and source data availability.

### 3.2 Data Ingestion Layer – Python

Python will collect data from both public sources.

**Responsibilities:**
1. Fetch onion price data.
2. Fetch rainfall data.
3. Handle API failures and missing responses.
4. Validate basic input formats.
5. Convert source responses into structured datasets.
6. Store the collected data in PostgreSQL.

**Planned files:**
- `agmarknet_loader.py`
- `weather_loader.py`
- `ingestion_utils.py`

Pandas will help with data cleaning and standardization.

### 3.3 Raw Data Layer – PostgreSQL

The raw layer will preserve source records before analytical transformation.

Proposed tables:

| Table | Purpose |
|---|---|
| `raw.onion_prices` | Stores collected Agmarknet records. |
| `raw.rainfall` | Stores collected rainfall observations. |
| `raw.ingestion_runs` | Tracks ingestion execution details. |

Important considerations:
- Preserve source information.
- Track ingestion timestamps.
- Identify duplicate records.
- Maintain data lineage.
- Avoid silently overwriting historical source records.

### 3.4 Data Validation Layer – Pytest

Pytest will test the ingestion and transformation logic.

**Validation checks:**
- Required columns are present.
- Dates are valid.
- Prices are numeric and non-negative.
- Duplicate records are identified.
- Missing values are handled correctly.
- Rainfall values are within expected ranges.
- API failures do not result in incorrect data being loaded.

Tests will run before accepting data into the analytical pipeline.

### 3.5 Data Transformation Layer – dbt Core

dbt will transform raw records into analytical datasets.

The transformation process will have two main layers.

**A. Staging Models**

Purpose:
- Standardize column names.
- Convert data types.
- Handle missing values.
- Remove or resolve duplicate records.
- Standardize dates and market identifiers.

Planned models:
- `stg_onion_prices.sql`
- `stg_rainfall.sql`

**B. Analytical Models (Marts)**

Purpose:
- Calculate daily mandi price summaries.
- Calculate weekly price trends.
- Combine market prices with rainfall information.
- Rank mandis using defined price criteria.

Planned models:
- `daily_mandi_summary.sql`
- `weekly_mandi_summary.sql`
- `mandi_price_ranking.sql`

The analytical models will be stored in PostgreSQL.

### 3.6 Orchestration Layer – Apache Airflow

Airflow will automate the execution of the data pipeline.

Proposed workflow:

1. `fetch_onion_prices`
2. `fetch_rainfall`
3. `validate_raw_data`
4. `load_raw_data`
5. `run_dbt_models`
6. `run_data_quality_checks`
7. `generate_weekly_report`

Airflow responsibilities:
- Schedule pipeline execution.
- Manage task dependencies.
- Retry failed tasks.
- Monitor pipeline status.
- Maintain execution logs.

If ingestion or validation fails, downstream tasks should not publish an incomplete report.

### 3.7 Reporting Layer

The reporting layer will provide weekly mandi comparison information.

The report will contain:
- Mandi name.
- Weekly average or modal price, with the aggregation clearly defined.
- Minimum and maximum observed prices.
- Recent price trends.
- Associated rainfall information.
- Data freshness.
- Mandi ranking.

The report will help FPOs compare available market information.

The initial MVP will generate a structured weekly report. A dashboard can be added later.

---

## 4. Database Architecture

The PostgreSQL database will contain three logical layers.

| Schema | Responsibility |
|---|---|
| `raw` | Original collected source records. |
| `staging` | Cleaned and standardized records. |
| `analytics` | Daily summaries, weekly trends and mandi rankings. |

### Proposed Data Flow

```text
raw.onion_prices
       |
       v
staging.stg_onion_prices
       |
       v
analytics.daily_mandi_summary
       |
       v
analytics.weekly_mandi_summary
       |
       v
analytics.mandi_price_ranking


raw.rainfall
       |
       v
staging.stg_rainfall
       |
       v
analytics.weekly_mandi_summary
```

The weather data will be joined to market information using the relevant market location and date.

---

## 5. Data Processing Logic

The system will follow these processing steps:

**Step 1: Data Collection**

Fetch onion market prices and rainfall data from public sources.

**Step 2: Data Cleaning**

Standardize dates, market names, numeric values and missing fields.

**Step 3: Data Validation**

Check duplicates, invalid prices, missing required fields and data freshness.

**Step 4: Data Storage**

Store source records in PostgreSQL.

**Step 5: Data Transformation**

Use dbt to generate clean staging models and analytical models.

**Step 6: Data Analysis**

Calculate daily and weekly market price summaries.

**Step 7: Mandi Comparison**

Compare available market prices and rainfall information.

**Step 8: Report Generation**

Generate a weekly mandi comparison report.

---

## 6. Mandi Ranking Logic

The initial ranking will focus on onion modal prices.

Proposed approach:

1. Select relevant onion mandi records.
2. Calculate weekly price summaries for each mandi.
3. Check the number of available observations.
4. Compare weekly modal price summaries.
5. Rank mandis from higher to lower price.
6. Display rainfall as additional market context.

**Important considerations:**

- The ranking must use comparable dates and units.
- Insufficient data should be flagged.
- Missing prices must not be treated as zero.
- Rainfall should initially be presented as contextual information, not assumed to directly cause price changes.
- Higher mandi prices do not necessarily mean higher farmer profits because transportation, market fees, quality and quantity also matter.

---

## 7. Technology Stack

| Technology | Responsibility |
|---|---|
| Python | Data ingestion and processing. |
| Pandas | Data cleaning and manipulation. |
| PostgreSQL | Database and data storage. |
| dbt Core | Data transformation and analytical modelling. |
| Apache Airflow | Pipeline orchestration and scheduling. |
| Pytest | Automated testing. |
| Docker Compose | Reproducible development environment. |
| GitHub Actions | Automated code checks and CI. |

---

## 8. Error Handling and Data Quality

The pipeline must handle failures without publishing misleading information.

| Scenario | Expected behaviour |
|---|---|
| Agmarknet API failure | Record failure and retry where appropriate. |
| Open-Meteo failure | Record failure and flag unavailable weather data. |
| Duplicate market records | Detect and apply a documented deduplication rule. |
| Missing prices | Preserve missing values and exclude them from price calculations. |
| Invalid dates | Reject or quarantine invalid records. |
| dbt test failure | Stop report publication. |
| Airflow task failure | Log the failure and retry according to configuration. |

The system should also record source timestamps and ingestion run information for traceability.

---

## 9. Deployment Architecture

Docker Compose will be used to run the development environment.

Proposed services:

- PostgreSQL – Database storage.
- Airflow – Pipeline scheduling and orchestration.
- Python – Ingestion and processing scripts.

dbt will connect to PostgreSQL to execute transformation models.

GitHub Actions will run automated tests and code-quality checks when changes are pushed or pull requests are created.

---

## 10. Security and Privacy

The project will follow these principles:

1. Use publicly accessible data sources.
2. Do not collect personal farmer information.
3. Store database credentials in environment variables.
4. Never commit `.env` files or passwords to GitHub.
5. Document data source permissions and usage conditions.
6. Clearly display data freshness and missing information.

---

## 11. MVP Scope

The first version will focus on:

- Selected onion mandis in Nashik district.
- Public onion mandi price data.
- Historical rainfall information.
- Python-based ingestion.
- PostgreSQL raw storage.
- dbt staging and analytical models.
- Pytest data validation.
- Airflow pipeline orchestration.
- Weekly mandi comparison reports.

### Out of Scope for Initial MVP

- Real-time market price predictions.
- Guaranteed profit recommendations.
- Personal farmer accounts.
- Transportation cost optimization.
- Mobile applications.
- Advanced machine learning models.

These features may be considered in future versions after validating the core product.

---

## 12. Expected Outcome

At the end of the project, OnionMandi Insights should have an automated and reproducible data engineering pipeline that:

1. Collects public onion mandi price and rainfall information.
2. Stores and validates the collected data.
3. Transforms raw data into analytical datasets.
4. Automates pipeline execution.
5. Generates weekly mandi comparison reports.
6. Helps FPOs understand price differences and historical market trends.

**Final Architecture Goal:** Build a reliable data engineering system that converts scattered public agricultural market and weather data into useful, understandable weekly market intelligence.