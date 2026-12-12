# Superstore Data Warehouse — ETL & Dimensional Modeling

## Overview
This project addresses the data engineering foundation for the **Superstore Retail** business problem (outlined in `docs/Stage_1_Business_Context.docx`). The objective is to transform raw, flat transactional records (`9,994` rows) into a clean, normalized **Star Schema** data warehouse capable of answering core business questions around **sales performance, profitability, discount impact, shipping efficiency, and customer/regional behavior**.

---

## Business Problem & Data Audit Findings
Before writing any transformation logic, a thorough audit of the raw dataset (`data/raw/Sample-Superstore.csv`) revealed several structural and quality issues blocking reliable business analysis:

1. **Flat Denormalized Structure:** Customer, product, and location attributes were repeated across all `9,994` order lines, creating data redundancy and slowing down analytical queries.
2. **Data Type & Formatting Defects:**
   * `Order Date` and `Ship Date` were stored as text strings (`MM/DD/YYYY`), preventing date-based filtering and delivery-time tracking.
   * `Postal Code` was stored as an integer, stripping leading zeros from 4-digit US East Coast ZIP codes (e.g., `05401` → `5401`).
   * `Product Name` contained leading and trailing whitespace, causing inconsistent product groupings.
3. **Missing Business Metrics:** Raw records lacked pre-calculated operational KPIs needed to evaluate shipping SLAs and true order profitability.
4. **Absence of a Location Natural Key:** Geographic fields (`Country`, `Region`, `State`, `City`, `Postal Code`) had no unique identifier, risking ambiguous joins across cities that share names across different states.

---

## Engineering Solution (ETL Pipeline)
To solve these challenges, I built a modular Python ETL pipeline (`src/etl_pipeline.ipynb`) structured into clear stages:

* **Standardization & Cleaning (`standardize_columns`, `clean_data`):**
  * Converted all 21 column headers to consistent `snake_case`.
  * Parsed `order_date` and `ship_date` into proper `datetime` formats.
  * Preserved 5-digit US ZIP code integrity via zero-padding (`zfill(5)`).
  * Trimmed whitespace across text attributes and verified `0` nulls, `0` duplicate records, and valid numerical bounds (`sales > 0`, `quantity > 0`, `0 <= discount <= 1`).
* **Business Feature Engineering (`add_derived_columns`):**
  * **`shipping_days`:** Calculated fulfillment lead time (`ship_date - order_date`) to evaluate shipping mode performance.
  * **`profit_margin`:** Calculated unit profitability ratio (`round(profit / sales, 3)`) to identify loss-making products and heavy-discount impacts.
* **Star Schema Modeling (`create_dim_*`, `create_fact_table`):**
  * Designed 4 dimension tables (`dim_customer`, `dim_product`, `dim_geography`, `dim_date`) and 1 central fact table (`fact_sales`).
  * Assigned integer **surrogate keys** (`customer_key`, `product_key`, `geography_key`) and smart integer date keys (`YYYYMMDD`).
  * Resolved `dim_geography` using a 5-column composite grain to guarantee exact 1-to-1 location mapping.
  * Validated 100% referential integrity across all foreign keys and reconciled financial totals (`sales`, `profit`, `quantity`) with `0.0` variance against the raw source.

---

## Data Warehouse Schema

![Star Schema](docs/Star%20Schema.png)

| Table | Role | Row Count | Key Design |
| :--- | :--- | :---: | :--- |
| **`fact_sales`** | Fact | `9,994` | `sales_key` (PK) + Foreign Keys to all 4 dimensions + 6 business measures |
| **`dim_customer`** | Dimension | `793` | `customer_key` (Surrogate PK), `customer_id`, `customer_name`, `segment` |
| **`dim_product`** | Dimension | `1,894` | `product_key` (Surrogate PK), `product_id`, `category`, `sub_category`, `product_name` |
| **`dim_geography`** | Dimension | `632` | `geography_key` (Surrogate PK) built on `(country, region, state, city, postal_code)` |
| **`dim_date`** | Dimension | `1,434` | `date_key` (`YYYYMMDD` PK) covering unified order & ship dates with calendar hierarchies |

### Analytical Usage & Schema Notes
* **`profit_margin` (Non-Additive Measure):** Pre-calculated at the line-item grain (`profit / sales`) for transaction-level filtering. For aggregated OLAP queries (`GROUP BY`), compute weighted margin via `SUM(profit) / SUM(sales)` rather than `AVG(profit_margin)`.
* **`dim_date` (Role-Playing Dimension):** Event-driven calendar (`1,434` active dates across `order_date` and `ship_date`). Late-December 2017 orders shipped in early January 2018 naturally extend `ship_date_key` into 2018; always include `year` alongside `month` or `quarter` in aggregations.
* **`postal_code` Data Type:** Zero-padded to 5 characters in the warehouse CSVs; define as `VARCHAR(5)` on SQL ingestion (or `dtype=str` in Python) to preserve leading zeros.
* **Surrogate Key Joins:** Always join `fact_sales` to dimensions using integer surrogate keys (`customer_key`, `product_key`, `geography_key`, `date_key`) rather than natural text attributes.

---

## Repository Structure
```text
├── data/
│   ├── raw/          # Original Superstore dataset
│   └── warehouse/    # Final Star Schema CSV tables ready for downstream consumption
├── docs/             # Business context document & Star Schema ERD
└── src/              # Modular ETL Jupyter Notebook
```
