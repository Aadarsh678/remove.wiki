Slide 1 — Title Slide

ETL System for Sales, Customer, Product & Inventory Management

Version: 1.0

Technology: SSIS + Advanced SQL

Prepared by: Business & Data SME / Trainee

Slide 2 — Problem Statement

Manual ingestion is time-consuming and error-prone

No historical tracking of customer/product changes

Sales data not consolidated → inaccurate analytics

Limited inventory visibility; BOH/EOH not automated

Need for automated, auditable ETL system

Slide 3 — Project Overview

Automate daily ingestion & processing of Customers, Products & Sales

Key Outputs:

DimCustomer (SCD2)

DimProduct (SCD2)

FactSales (Incremental)

InventoryDaily

Goal: Accurate historical reporting & analytics

Slide 4 — Data Sources

Source files delivered daily to a configurable folder

Feeds:

Customers.csv (daily)

Products.csv (daily)

Sales.csv (daily)

CSV format, includes header; filenames may include dates (e.g., customers_20250112.csv)

Slide 5 — ETL Pipeline / Architecture
Source Files → Staging → Transformations → Dimensions / Facts → Logging


Customer ETL: SCD2, track inserts/updates/deletes

Product ETL: SCD2, track inserts/updates/deletes

Sales ETL: Incremental, deduplicate, USD → NPR conversion

Inventory ETL: BOH/EOH calculation

Logging: ETL_Log table, error handling via SSIS Event Handlers

Slide 6 — Core ETL Requirements

Configurable file path using SSIS parameters

Daily automated ingestion

Error handling & logging included

Idempotent loads: no duplicates on re-run

Maintain historical data for analytics

Slide 7 — SCD Type 2 Processing (Customer & Product)

Track inserts, updates, deletes

Maintain historical data:

StartDate

EndDate

IsActive

Deleted records → IsActive = 0, EndDate = load date

Output: DimCustomer, DimProduct

Slide 8 — Sales Feed (Incremental Logic)

Load only new sales based on sales_date

Deduplicate repeated daily files

Convert USD → NPR via SQL function

Output: FactSales

Slide 9 — Inventory Management

BOH = previous day’s EOH

EOH = BOH – QtySold + QtyReceived (default 0)

For new products: BOH = 0

Output: InventoryDaily

Slide 10 — Logging & Deliverables

Logging:

ETL_Log table tracks: PackageName, StartTime, EndTime, Status, ErrorMessage

SSIS Event Handlers: OnError, OnTaskFailed

Graceful failure and restartability

Deliverables & Acceptance Criteria:

SSIS packages: Customer, Product, Sales, Inventory, Logging

SQL Scripts: Table creation, CDC/SPs, USD → NPR function

Acceptance: Correct SCD2, accurate incremental loads, proper inventory, no duplicates, clear logs