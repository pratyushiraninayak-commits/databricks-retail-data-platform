# README.md

# Databricks Retail Lakehouse — Medallion Architecture (Unity Catalog)

Production‑style Data Engineering project implementing a complete Lakehouse pipeline using Databricks, Delta Lake and Unity Catalog tables.

---

## Problem Statement

Retail companies receive daily transactional data from multiple systems. Analysts need clean, reliable and aggregated datasets for reporting and dashboards.

This project builds a scalable Medallion Architecture pipeline:

Raw Source → Bronze → Silver → Gold → Analytics

---

## Architecture

Source System Tables (simulated)
↓
Bronze — ingestion & lineage tracking
↓
Silver — cleaning & business rules
↓
Gold — business aggregates
↓
BI / SQL analytics

---

## Tech Stack

* Databricks (Unity Catalog)
* Delta Lake
* PySpark
* SQL ELT pipelines
* Medallion Architecture

---

## Data Model

### Raw Layer

Transactional orders arriving from source systems.

### Bronze Layer

Adds ingestion timestamp for lineage tracking.

### Silver Layer

* Deduplication
* Data validation
* Business rule enforcement

### Gold Layer

Business‑ready aggregated tables:

* Daily revenue

---

## How To Run

1. Run source table creation
2. Run Bronze → Silver → Gold
3. Insert incremental data
4. Re‑run pipeline
5. Validate analytics

---

## Sample Analytics Query

```sql
SELECT * FROM gold_daily_sales ORDER BY order_day;
```

---

## What This Project Demonstrates

* Medallion Architecture design
* Incremental ETL processing
* Data quality validation
* Table‑based Lakehouse pipelines
* SQL + PySpark integration

---

## Resume Description (You Can Use)

Built an end‑to‑end Lakehouse data pipeline using Databricks Unity Catalog implementing Bronze, Silver and Gold layers. Developed incremental ELT workflows, applied data validation rules and generated business‑level aggregated datasets using Delta Lake and PySpark.

---

## Future Improvements

* Streaming ingestion
* Orchestration workflow
* Dashboard integration

---

# Project Notebooks

01_create_source_tables.sql
02_bronze_layer.py
03_silver_layer.py
04_gold_layer.py
05_incremental_load.sql
06_data_quality.py
07_analytics.sql

---

End
