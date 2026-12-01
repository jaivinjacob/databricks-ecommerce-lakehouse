# databricks-ecommerce-lakehouse

This is a project which I have built to showcase how real world e-commerce data is handle in Databricks.

Instead of dumping file into a DB, I have used a structured Medallion Architecture(Bronze, Silver, Gold) to convert the raw csv into analysis ready clean data.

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

## 3. Architecture & The Medallion Flow

#### Databricks(Reference)

<img width="17234" height="7528" alt="databricks_architecture" src="https://github.com/user-attachments/assets/34bf4422-0ff0-4560-aa8a-34179f834b94" />


#### Data Pipeline Architecture

```mermaid
graph LR
    A[Raw CSV Files] --> B[Bronze - Ingestion]
    B --> C[Silver - Data Cleaning]
    C --> D[Gold - Data Modeling]
    D --> E[BI Dashboards - Databricks]
```
+ Bronze Layer (ecommerce.bronze): The raw landing zone. I ingested the CSV files using explicit schemas and attached metadata columns like _source_file and ingest_timestamp to track data lineage.
+ Silver Layer (ecommerce.silver): The cleansing and conformance layer. This is where I performed targeted EDA to uncover data anomalies and wrote PySpark logic to fix them.
+ Gold Layer (ecommerce.gold): The business-level star schema. I built conformed dimensions and fact tables optimized for analytical queries and BI tools.

## 4. EDA & Data Cleansing Logic (Silver Layer - 2_dim_silver.ipynb)

#### A. Product Data Cleansing
- Weight Units: The weight_grams column had strings like "305g". I used regular expressions (regexp_replace) to strip the trailing letter and cast the column to an integer.
- Decimal Separators: length_cm contained European-style formatting with commas instead of dots (e.g., "22,2"). I replaced commas with dots and cast the values to floats.
- Casing Normalization: category_code and brand_code were scattered across lowercase and uppercase. I standardized them all to uppercase.
- Typo Fixes in Materials: A quick distinct check on material revealed typos like "Coton", "Alumium", and "Ruber". I mapped these explicitly to "Cotton", "Aluminum", and "Rubber".
- Negative Ratings: I found negative values in rating_count (e.g., -4). I corrected these using absolute values (abs()) so ratings remained valid counters.

#### B. Customer Data Cleansing

- Null Customer IDs: Out of 300,000 customer records, 300 rows had null customer_id values. Since a customer dimension cannot function without a primary key, I dropped rows where customer_id was null.
- Phone Number Formatting: Phone numbers had floating-point artifacts (e.g., 917280033536.0) and around ~30,000 nulls. I filled missing phone values with "Not Available".

#### C. Calendar / Date Cleansing
- Date Parsing: Dates arrived as strings in dd-MM-yyyy format (e.g., "01-08-2025"). I converted them into proper Databricks Date data types.
- Negative Week Numbers: The week_of_year column had negative numbers (e.g., -31). I took the absolute value and reformatted it alongside quarters into clean labels like Week31-2025 and Q3-2025.

#### D. Transaction Order Items Cleansing
- Text Quantities: Some rows spelled out quantities as text (e.g., "Two"). I mapped "Two" to 2 and cast the entire column to integers.
- Channel Standardization: Channels were logged as lowercase "web" or "app". I standardized them to human-readable labels: "Website" and "Mobile".
- Financial Calculations & Currency Conversion:
  - Calculated gross_amount (quantity * unit_price), discount_amount, and net_amount (gross - discount + tax).
  - Because transactions came in 7 different currencies (INR, USD, GBP, AUD, CAD, SGD, AED), I joined the table with a fixed FX rate lookup table (relative to INR as of October 2025) and generated a standardized sale_amount_inr column for cross currency revenue analysis.

<img width="1912" height="872" alt="image" src="https://github.com/user-attachments/assets/77e66f85-dc6e-446e-8613-165eb338ef05" />


## 5. Gold Layer
Here my goal was to build a classic STAR schema, so that the business users don't have to perform joins or conversions.

- gld_dim_customers: Enhanced customer profiles by mapping state abbreviations (like MH, VIC, MA) to broader geographical regions (West, South, NorthEast, etc.) using a custom Python dictionary mapping.
- gld_dim_date: A calendar dimension table with date_id, month_name, is_weekend flags, and quarters, allowing  temporal analysis.
- gld_dim_products: A denormalized product catalog joining products with their respective brand names and category names so users don't have to join three tables just to see what product category was sold.
- gld_fact_order_items: The transactional table storing foreign keys (date_id, customer_id, product_id), order attributes, quantities, discounts, and pre-calculated net_amount_inr.
- fact_transactions_denorm (View): A flattened analytical view combining the fact table with date, product, and customer dimensions. I created this specifically to make exploration with genie(nlp) faster and convenient.

<img width="1912" height="845" alt="image" src="https://github.com/user-attachments/assets/0b2c2c2d-7a5a-4a96-a4dd-31f72ad538fd" />


## 6. Visualizations & Dashboard

I built a dashboard directly inside Databricks to answer key business stakeholder questions (like monthly revenue trends, top-selling products in August, and channel comparisons).

- Monthly Revenue Trend (Line Chart): Tracked net_amount_inr month-over-month for 2025 to monitor business momentum.
- Sales by Channel (Donut Chart): Compared revenue contribution split between Website and Mobile apps.
- Top 10 Products by Revenue (Horizontal Bar Chart): Highlighted top-performing SKUs alongside their brand and category names for inventory planning.
- Regional Revenue Breakdown (Bar Chart): Displayed sales performance across different geographic regions mapped from customer states.
- Weekend vs. Weekday Sales (Column Chart): Utilized the is_weekend flag from the date dimension to see when customers buy more.
- KPI Scorecards: Displayed top-line metrics for Total Revenue (INR), Total Orders, and Active Customers.

<img width="1915" height="1078" alt="image" src="https://github.com/user-attachments/assets/33cf4910-d9a0-4152-a2f1-1953f32a8c42" />


## 7. Pipeline Orchestration
While I initially ran the notebooks step-by-step( setup -> Bronze -> Silver -> Gold), a production environment needs automation. I structured the workflow into a DAG (Directed Acyclic Graph) in Databricks Workflows.

- Catalog Setup Task: Ensures Unity Catalog schemas exist(Run once, for sake of simplicity, removed from pipeline).
- Bronze Ingestion Task: Runs dimensional and fact ingestion notebooks in parallel.
- Silver Cleansing Task: Triggers cleaning notebooks once Bronze tables are updated.
- Gold Modeling Task: Builds final star-schema tables and denormalized views last.

<img width="1916" height="837" alt="image" src="https://github.com/user-attachments/assets/149b8110-4c8a-4687-a5f2-40297c56d611" />


## 8. Repository Structure

```text
databricks-ecommerce-lakehouse/
│
├── notebooks/
│   ├── 01_setup/
│   │   └── setup_catalog.ipynb
│   │
│   ├── 02_bronze/
│   │   ├── 1_dim_bronze.ipynb
│   │   └── 1_fact_bronze.ipynb
│   │
│   ├── 03_silver/
│   │   ├── 2_dim_silver.ipynb
│   │   └── 2_fact_silver.ipynb
│   │
│   └── 04_gold/
│       ├── 3_dim_gold.ipynb
│       └── 3_fact_gold.ipynb
│
├── sql/
│   └── denorm_view.sql
│
└── README.md
```
