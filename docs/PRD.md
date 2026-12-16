# Problem Statement – OnionMandi Insights

## 1. Project Overview

**Project Name:** OnionMandi Insights

**Project Type:** Data Engineering and Market Intelligence System

**Target Location:** Nashik District, Maharashtra, India

**Target Users:** Onion Farmer Producer Organisations (FPOs) and farmer groups in Nashik.

**Project Objective:** To help onion farmer groups compare mandi prices and rainfall information across different markets so they can make more informed decisions about where to sell their onions.

---

## 2. Problem Statement

Onion Farmer Producer Organisations (FPOs) and farmer groups in Nashik need to decide which mandi offers a better selling opportunity for their onion produce.

Currently, farmers may depend on local contacts, word of mouth, or manually checking market prices to compare different mandis. This makes it difficult to compare market prices consistently and understand how prices change across locations and days.

Rainfall can also influence agricultural market conditions, including arrivals and supply. However, farmers may not have an easy way to compare market price information with rainfall information across different locations.

As a result, farmer groups may miss opportunities to identify better-paying mandis or make decisions using incomplete market information.

**The core problem is the lack of a simple, consolidated view of onion mandi prices and related rainfall information to support better-informed selling decisions.**

---

## 3. Target Users

### Primary Users: Onion Farmer Producer Organisations (FPOs)

FPOs represent groups of farmers and often coordinate agricultural activities and produce sales.

**Their problems:**
- They need to compare onion prices across multiple mandis.
- They may depend on different sources to collect market information.
- They need to understand daily and weekly price changes.
- They need information to support collective selling decisions.

### Secondary Users: Individual Onion Farmers

**Their problems:**
- They may not know which nearby mandi offers a better price.
- They may find it difficult to track price changes regularly.
- They may not have sufficient information about market conditions.

### Other Potential Users: Agricultural Coordinators

**Their problems:**
- They need consolidated market information to support farmer groups.
- They may spend time collecting information from different sources.
- They need historical information to identify market trends.

---

## 4. Why Does This Problem Matter?

1. **Better market comparison:** Farmers can compare prices across multiple mandis instead of checking each market separately.

2. **Informed selling decisions:** Farmer groups can use historical prices and rainfall information when evaluating selling opportunities.

3. **Reduced manual effort:** Consolidating information from different public sources can reduce repetitive data collection.

4. **Market transparency:** Historical price trends can help farmer groups understand how onion prices vary across markets.

5. **Better planning:** Weekly market summaries can support discussions and planning within FPOs.

---

## 5. Evidence and Problem Validation

The problem is based on the identified difficulty of comparing mandi prices and understanding market conditions.

However, the following assumptions must be validated with actual users before treating them as established facts.

| Assumption | How we will validate it |
|---|---|
| FPOs compare prices across multiple mandis. | Interview FPO representatives. |
| Farmers depend on word of mouth or manual checking. | Ask about their current price-checking process. |
| Rainfall information is useful when evaluating market conditions. | Discuss this with farmers and agricultural coordinators. |
| A consolidated weekly report would be useful. | Show a sample report and collect feedback. |

**Potential evidence sources:**
- Agmarknet: Public agricultural market price and arrival information.
- eNAM: Public agricultural market information.
- Open-Meteo: Public historical and forecast weather information.
- Interviews with onion farmers and FPO representatives.

**Evidence status:** User interviews and validation results are pending. We will not treat assumptions as proven facts.

---

## 6. Proposed Solution / New Idea

We propose building **OnionMandi Insights**, a data-driven mandi comparison and recommendation system.

The system will collect public daily onion market prices from Agmarknet and rainfall information from Open-Meteo.

It will combine, clean, validate and analyse the data to generate weekly mandi comparison reports.

### Key capabilities

1. Collect daily onion prices from multiple mandis.
2. Collect rainfall information for relevant market locations.
3. Clean and validate the collected datasets.
4. Calculate market-wise price summaries and historical trends.
5. Compare mandi prices alongside rainfall information.
6. Generate a weekly ranking of mandis based on configurable price criteria.
7. Display the data freshness and source information.

**Important:** The system will provide market comparisons, not guarantee the highest farmer profit. Transport costs, market fees, onion quality, quantity and other factors also affect the final selling decision.

---

## 7. What Makes This Idea Different?

Existing agricultural market platforms such as eNAM and Agmarknet provide market information.

Our proposed system focuses on bringing two public datasets together:

- Onion mandi price information.
- Location-based rainfall information.

Instead of requiring users to manually compare different datasets, OnionMandi Insights will provide a consolidated weekly analytical report.

The additional value is the combination of market price analysis, rainfall context and historical comparisons in one place.

---

## 8. Sprint Feasibility

The proposed MVP can be implemented using the technologies covered in the Data Engineering sprint.

| Technology | Planned implementation |
|---|---|
| Python | Fetch and process public datasets. |
| Pandas | Clean, filter and transform market and rainfall data. |
| Pytest | Test data validation, missing values, duplicate records and transformation logic. |
| PostgreSQL | Store raw and processed datasets. |
| dbt Core | Build staging and analytical models for mandi comparisons. |
| Apache Airflow | Schedule and orchestrate the data pipeline. |
| Docker Compose | Run PostgreSQL and Airflow services in a reproducible environment. |
| GitHub Actions (CI/CD) | Automate tests and validate code changes. |

### Proposed MVP deliverables

1. A working data ingestion pipeline for public market prices.
2. A working rainfall data ingestion pipeline.
3. Cleaned and validated datasets.
4. A PostgreSQL database containing the collected information.
5. dbt models for daily and weekly mandi price analysis.
6. An automated Airflow pipeline.
7. Automated tests using Pytest.
8. A weekly mandi comparison report.

The initial scope will focus on selected Nashik-area mandis and onion prices. The number of mandis and historical data coverage will depend on source availability.

---

## 9. Safety, Privacy and Data Sources

The project will use publicly available datasets.

**Data sources:**
- Agmarknet – Public agricultural market data.
- Open-Meteo – Public weather and rainfall data.

**Safety considerations:**
- No personal farmer information will be collected.
- No private company or government data will be used.
- Only publicly accessible datasets and permitted APIs will be used.
- Data sources and collection dates will be documented.
- Missing or outdated data will be clearly identified.
- Recommendations will be presented as decision-support information, not guaranteed financial outcomes.

---

## 10. Final Problem Statement

Onion Farmer Producer Organisations (FPOs) in Nashik need a simpler way to compare onion prices across different mandis and understand market conditions before deciding where to sell their produce. Currently, comparing market information from different sources can require manual effort, and rainfall information may not be considered alongside price trends.

OnionMandi Insights aims to solve this problem by combining public Agmarknet onion price data with Open-Meteo rainfall information, processing the data through an automated data engineering pipeline, and generating weekly mandi comparison reports to help farmer groups make better-informed selling decisions.

---

## 11. Problem Validation Checklist

| Validation criterion | Status |
|---|---|
| Clear problem | Defined |
| Specific target users | Identified |
| Real user need | Requires interview validation |
| New or additional value | Defined |
| Sprint feasibility | Technically feasible, subject to data availability |
| Safe and allowed | Public data, no personal information |

**Conclusion:** OnionMandi Insights addresses a relevant agricultural market-information problem. The proposed solution is technically suitable for a Data Engineering sprint. Actual user interviews and data-source validation will be required before claiming that the problem and proposed benefits are fully validated.