# Enterprise Power BI Data Modeling Project: Rescuing the "Nightmare Data Model"
Rescued an unorganized corporate data model featuring circular relationships and improper table grains, re-engineering the entire ETL pipeline in Power Query to protect line-item numbers and optimize file memory

## Executive Summary

In real-world Business Intelligence projects, reporting failures, slow refreshes, and incorrect metrics are rarely caused by poor visuals. They are often the result of flawed backend data models.

This project focuses on restructuring an unorganized, 23-table legacy dataset (the "Nightmare Model") containing circular filters, many-to-many relationships, and unnormalized entities.

Using **Power Query (ETL)** and **Power BI Desktop**, I re-engineered the backend from scratch into a high-performance, enterprise-grade **Galaxy/Star Schema**. The project also includes centralized **DAX metric governance** and dynamic **Row-Level Security (RLS)**.

## Data Architecture and Modeling Best Practices

The project follows six core data engineering and dimensional modeling principles:

1. **Star/Galaxy Schema First:** Transformed unstructured raw inputs into a clean Galaxy Schema, where multiple fact tables connect exclusively through shared dimensions using one-to-many (`1:*`) relationships with single-direction filtering. Fact tables never connect directly to each other.

2. **Strict Grain Definition:** Evaluated and defined the grain of every table before applying transformations. For example, preserved line-item grain in `fact_sales` while maintaining order-header grain in relevant source data.

3. **Model Optimization:** Removed non-analytical text fields, such as lengthy product descriptions and obsolete legacy codes, to reduce PBIX file size, improve refresh performance, and simplify the model for report authors.

4. **Data Validation:** Established baseline KPI cards on the report canvas to monitor sales totals before and after every Power Query merge, ensuring that row counts and key metrics remained consistent.

5. **Surrogate Key Engineering:** Replaced text-based natural keys with integer surrogate keys (`_key`) across dimensions to improve join efficiency and maintain consistent key standards.

6. **Standardized Naming Conventions:** Applied consistent `snake_case` naming conventions across tables and fields, using prefixes such as `dim_` and `fact_` to improve readability and maintainability.

## End-to-End Project Execution

### Phase 1: Exploration and Workspace Governance

- Grouped 23 raw queries into structured Power Query folders:
  - `Stage`
  - `Dimensions`
  - `Facts`
  - `Support`
- Analyzed business domain entities, including Sales, Inventory, Campaigns, Fulfillment, and Targets.

### Phase 2: Building Standardized Dimensions

- **Consolidated Entities:** Combined scattered customer contacts, addresses, and user profiles into a unified `dim_customer` table.
- **Specialized Dimensions:** Created `dim_product` and role-playing geography dimensions using `ship_to_city_key` and `bill_to_city_key` through `dim_geo`.
- **Junk Dimension:** Extracted low-cardinality order flags into a dedicated `dim_order_flags` table.

### Phase 3: Constructing Core Facts and Schema Integration

- Built detailed fact tables:
  - `fact_sales`
  - `fact_inventory`
  - `fact_campaign_spend`
  - `fact_sales_targets`
  - `fact_order_process`
- Merged order-header context into line-item details using Left Outer Joins without duplicating rows or changing the table grain.
- Disabled query loading (`Enable Load = False`) for staging tables to reduce unnecessary model memory usage.

### Phase 4: Governance, DAX, and Row-Level Security

- **Date Dimension:** Created and connected a shared `dim_date` table across fact tables to support cross-domain time-series analysis.
- **Centralized DAX Measures:** Created a dedicated `_Measures` table to organize core metrics, including `Total Sales` and `Distinct Orders`, ensuring consistent calculations across reports.
- **Dynamic Row-Level Security (RLS):** Implemented regional access control by mapping user email addresses through `USERPRINCIPALNAME()` against a regional permissions table.
- **Security Validation:** Tested multi-fact security isolation using Power BI's "View As" functionality.

## Tech Stack and Tools

| Category | Technologies |
|---|---|
| BI Tool | Microsoft Power BI Desktop |
| Data Transformation | Power Query (M Language) |
| Calculations | DAX (Data Analysis Expressions) |
| Security | Dynamic Row-Level Security (RLS) |
| Data Architecture | Star Schema / Galaxy Schema |
| Modeling Approach | Dimensional Data Modeling |

## How to Open and Explore

1. Download or clone this repository.
2. Open `Nightmare_Data_Model.pbix` or the template file `Nightmare_Data_Model.pbit` using Microsoft Power BI Desktop.
3. Switch to **Model View** to explore the Galaxy Schema architecture.
4. Navigate to **Modeling → View As** to test the `Regional Access` role.
5. Use the configured user email addresses (for example, Nora) to inspect dynamic Row-Level Security in action.

---

**Project Focus:** Enterprise Data Modeling | ETL | Power Query | DAX | Star Schema | Galaxy Schema | Dynamic RLS
