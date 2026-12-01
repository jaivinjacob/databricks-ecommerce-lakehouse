# databricks-ecommerce-lakehouse

This is a project which I have built to showcase how real world e-commerce data is handle in Databricks.

Instead of dumping file into a DB, I have used a structured Medallion Architecture(bronze, Silver, Gold) to convert the raw csv into analysis ready clean data.

Here is a breakdown of how I designed and implemented the full solution.

## 1. Overview and Problem Satement

I was dealing with different CSV files for products, customers, categories, brands, calendars, and transaction order items. Since the data originated from different countries, the inconsistencies has to be addressed and cleaning has to be done thoroughly.

Issues includes Products with typos in materials ("Coton", "Alumium"), decimals typed with commas ("22,2"), weights bundled with letters ("305g"), and even negative rating counts. Transaction tables had quantities spelled out as words ("Two"), inconsistent channel names ("web" vs "app"), and transactions recorded in 7 different currencies (INR, USD, GBP, AUD, CAD, SGD, AED).

The goal is to build a reliable pipeline that cleans up these anomalies, normalizes currencies, structures a proper star schema, and makes the data instantly ready for business intelligence and reporting.

## 2. Tech Stack & Why Databricks?

Databricks bridges gap between data engineering and analytics.

+ Unity Catalog: Gave me a clean organizational structure with dedicated catalogs and schemas.

+ Delta Lake: Provided ACID transactions and schema enforcement, making incremental updates and overwrites bulletproof.

+ PySpark & Spark SQL: Handled large-scale transformations across hundreds of thousands of customer and transaction records effortlessly.

+ Databricks Genie: Allowed me to test natural language queries directly against my Gold layer tables (Just wanted to explore and include this feature).

## Architecture & The Medallion Flow

#### Databricks 

<img width="17234" height="7528" alt="databricks_architecture" src="https://github.com/user-attachments/assets/34bf4422-0ff0-4560-aa8a-34179f834b94" />


#### Data Pipeline Architecture

```mermaid
graph LR
    A[Raw CSV Files] --> B[Bronze - Ingestion]
    B --> C[Silver - Data Cleaning]
    C --> D[Gold - Data Modeling]
    D --> E[BI Dashboards - Databricks]
```
