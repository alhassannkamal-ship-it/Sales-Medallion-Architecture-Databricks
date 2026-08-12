# 🚀 End-to-End Sales Data Pipeline & Medallion Architecture

A complete cloud-based data engineering and analytics pipeline built using **Azure Databricks, PySpark, and Delta Lake**. This project processes retail sales transactions through a structured multi-layer architecture to ensure data cleanliness, reliability, and business readiness.

---

## 🏗️ Architecture & Pipeline Stages

The pipeline follows the industry-standard **Medallion Architecture**:

1. **Bronze Layer (Raw Ingestion):**
   * Ingested raw transactional sales data into the cloud data lake.
   * Preserved raw data immutability for auditing and lineage tracking.

2. **Silver Layer (Data Cleaning & Transformation):**
   * Cleaned and processed raw records (handling 400k+ rows).
   * Removed duplicates, trimmed whitespaces, handled null values, and standardized column formats (e.g., ensuring proper headers like `Salesman`).

3. **Gold Layer (Business Aggregations & Forecasting):**
   * Built aggregated business tables (`gold_sales_summary`) optimized for analytics.
   * Performed predictive modeling and business metric calculations ready for reporting.

---

## 🛠️ Tech Stack
* **Cloud & Processing:** Azure Databricks, Apache Spark, PySpark, Delta Lake, SQL Warehouses.
* **Languages:** Python, SQL.
* **Visualization & BI:** Power BI / GenAI Analytics Integration.
* **Version Control:** Git & GitHub.

---

## 📂 Repository Structure
* `/notebooks/` - Contains the PySpark notebooks for Bronze, Silver, and Gold data transformations.
* `/docs/` - System architecture notes and workflow configurations.
*
