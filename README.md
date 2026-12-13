<p align="center">
  <img src="images/Neon Night-Tech Data Model Schema.jpg" alt="data modeling" width = "110%" height="1000">
</p>



# **Multi-Fact Galaxy Schema & Dynamic RLS Data Model in Power BI**





[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![BI Tool](https://img.shields.io/badge/BI%20Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black)](#)
[![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Galaxy%20%2F%20Star%20Schema-green)](#)
[![Analytics](https://img.shields.io/badge/Analytics-DAX%20%26%20Dynamic%20RLS-blue)](#)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen)](#)

A **Power BI** business intelligence solution refactoring a chaotic, 20+ table raw schema into an enterprise-ready **Multi-Fact Star & Galaxy Schema (Fact Constellation)** with **Dynamic Row-Level Security (RLS)**. Designed around shared conformed dimensions and modular **DAX** measures, it delivers reliable cross-process reporting while restricting data access by user role and scope.

## Before vs. After Architecture

### (BEFORE) Raw 20+ Table Web

* **Tangled Joins:** Over 20 loosely connected source tables creating ambiguous filter paths and multi-hop join complexity.
* **Split Order Tables:** Historical and active order records fragmented across separate year-based tables (`ORDERS_2025` / `ORDERS_2026`).
* **Snowflake Chains:** Normalized dimension chains forcing multi-table lookups and slower query evaluation in reporting.
<p align="center">
  <img src="images/before/befor.jpg" width = "80%" height="1000">
</p>


### (AFTER)  Clean Star & Galaxy Schema

* **Single-Direction 1:* Relationships:** Clean one-to-many filter propagation from dimensions to facts, preventing ambiguous paths and filter loops.
* **Conformed Dimensions:** Shared, standardized dimension tables across multiple fact tables for consistent cross-process filtering and slicing.
* **Separated Fact Grains:** Distinct fact tables aligned to clear business grains so metrics never mix aggregation levels or double-count.
<p align="center">
  <img src="images/s14.jpg" width = "80%" height="1000">
</p>


## Key Modeling Fixes

* **Unified Fragmented Fact Tables:** Consolidated `ORDERS_2025`, `ORDERS_2026`, `order_line_items`, `INVOICES`, `payments`, and `shipments` into clean, grain-specific fact tables (`fact_sales` and `fact_order_process`).<br>
* **Flattened Snowflake Hierarchies:** Merged `CUST_MASTER`, `customer_contacts`, `user_details`, `Address`, `cities`, and `regions` into denormalized `dim_customer` and `dim_geo` tables.<br>
* **Standardized Surrogate Keys & Naming:** Replaced mixed-case raw columns and unmodeled tabs (`Sheet1`) with `snake_case` naming and integer surrogate keys (`product_key`, `geo_key`, `campaign_key`, `flag_key`).<br>
* **Eliminated Bi-Directional & Ambiguous Filtering:** Enforced single-direction `1:*` filter propagation from dimensions to facts and isolated a dedicated `_measures` folder.



## Data Architecture (Galaxy Schema)


* **Fact Tables:** `fact_sales` (order line-item transactions), `fact_order_process` (order-to-delivery lifecycle milestones), `fact_campaign_spend` (daily marketing spend), `fact_inventory` (monthly product stock levels), `fact_promotion_coverage` (campaign-to-product mapping), and `fact_sales_target` (periodic revenue targets).<br>
* **Conformed Dimensions & Helpers:** `dim_date`, `dim_product`, `dim_customer`, `dim_geo`, `dim_campaign`, `dim_order_flag`, plus `_measures` and `security`.


## Step-by-Step Refactoring Walkthrough

* **Stage 1 — Dimension Consolidation:** Customer and geography flattening (`Screenshot 2026-12-09 at 10.01.57 PM.png`) and surrogate-key cleanup (`Screenshot 2026-12-10 at 10.24.55 AM.png`).<br>
* **Stage 2 — Multi-Fact Expansion:** Connecting `fact_sales`, `fact_inventory`, `fact_campaign_spend`, and `fact_promotion_coverage` around shared dimensions (`Screenshot 2026-12-11 at 11.58.28 AM.png`).<br>
* **Stage 3 — Final Constellation & Date Role-Playing:** Wiring `dim_date` and `fact_order_process` into the complete constellation (`Screenshot 2026-12-13 at 6.03.49 PM.png`).

## Step-by-Step Refactoring Walkthrough

* **Stage 1 — Dimension Consolidation:** Customer and geography flattening (`Screenshot 2026-12-09 at 10.01.57 PM.png`) and surrogate-key cleanup (`Screenshot 2026-12-10 at 10.24.55 AM.png`).<br>
* **Stage 2 — Multi-Fact Expansion:** Connecting `fact_sales`, `fact_inventory`, `fact_campaign_spend`, and `fact_promotion_coverage` around shared dimensions (`Screenshot 2026-12-11 at 11.58.28 AM.png`).<br>
* **Stage 3 — Final Constellation & Date Role-Playing:** Wiring `dim_date` and `fact_order_process` into the complete constellation (`Screenshot 2026-12-13 at 6.03.49 PM.png`).


## Dynamic Row-Level Security (RLS)


Regional Access DAX rule in a ```dax fenced code block:

[region] = LOOKUPVALUE(security[Region], security[UserEmail], USERPRINCIPALNAME())

## Roadmap

Phase 1: Data Model & RLS ✅ | Phase 2: Executive Power BI Dashboard & DAX KPI Suite 🔜

## Acknowledgements

crediting the Data with Baraa Power BI Data Modeling course.
