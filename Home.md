Slide 1 — Title Slide

What to say:
“Good morning. Today I will present an ETL system for Sales, Customer, Product, and Inventory management.
This project uses SSIS and advanced SQL.
Let’s begin.”

Slide 2 — Problem Statement

What to say:
“The current process is manual, slow, and has many errors.
We do not have history for customer and product changes.
Sales data is not joined in one place, so reports are not correct.
Inventory is also not updated every day.
So, we need an automated and clean ETL system.”

Slide 3 — Project Overview

What to say:
“The goal of this project is to automate daily data loading for Customers, Products, and Sales.
We generate four main outputs:
DimCustomer, DimProduct, FactSales, and InventoryDaily.
This helps us create accurate, historical, and reliable reports.”

Slide 4 — Tools & Technology

What to say:
“For this project we used several tools.
SSIS for ETL workflows.
SQL Server for staging, dimensions, and fact tables.
PowerShell and Script Task for email alerts.
CSV files as source data.
And BI tools for reporting.”

Slide 5 — Data Sources

What to say:
“The data comes as daily CSV files.
We receive Customers, Products, and Sales files every day.
These files are stored in a folder that SSIS reads automatically.
The file names may also have dates.”

Slide 6 — ETL Pipeline / Architecture

What to say:
“Our pipeline moves data through five stages:
Source files, staging tables, transformations, dimension and fact tables, and finally logging.
We use SCD Type 2 for customer and product.
Sales is incremental.
Inventory uses BOH and EOH logic.
Every step is logged for audit.”

Slide 7 — Core ETL Requirements

What to say:
“The system must run daily with a dynamic file path.
It must handle errors and log everything.
It must avoid duplicate data even if we run the package again.
And it must keep history for reporting.”

Slide 8 — SCD Type 2 Processing

What to say:
“We track inserts, updates, and deletes.
We maintain StartDate, EndDate, and IsActive.
If a record changes, we close the old record and insert a new one.
This creates full history for DimCustomer and DimProduct.”

Slide 9 — Sales Feed (Incremental)

What to say:
“For the sales file, we load only new sales based on the sales date.
If duplicate rows come again, we remove them.
We also convert USD to NPR using a SQL function.
The final table is FactSales.”

Slide 10 — Inventory Management

What to say:
“Inventory uses a simple formula.
BOH is yesterday’s EOH.
EOH is BOH minus quantity sold, plus quantity received.
If the product is new, BOH starts at zero.
We store the result in InventoryDaily.”

Slide 11 — Logging & Notifications

What to say:
“We log every package run in the ETL_Log table.
If any task fails, SSIS Event Handlers capture the error.
A Script Task then sends an email using Gmail SMTP.
The email includes the package name, failed task, and error message.
All email settings are stored in SSIS variables.”

Slide 12 — Thank You Slide

What to say:
“Thank you for listening.
I am happy to answer any questions.”