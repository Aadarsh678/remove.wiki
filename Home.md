CREATE TABLE dim_customer (
  customer_sk INT IDENTITY(1,1) PRIMARY KEY,
  customer_id INT ,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  email VARCHAR(255),
  city VARCHAR(100),
  total_amt_spent BIGINT,
  is_active BIT,
  start_date DATETIME,
  end_date DATETIME NULL,
  LastUpdatedDateTime DATETIME2
);
 

CREATE TABLE dim_product (
  product_sk INT IDENTITY(1,1) PRIMARY KEY,
  product_id INT ,
  name VARCHAR(255),
  category VARCHAR(100),
  price INT,	
  total_qty_sold BIGINT,
  is_active BIT,
  start_date DATETIME,
  end_date DATETIME NULL,
  LastUpdatedDateTime DATETIME2
);
 
CREATE TABLE fact_sales (
  product_sk INT IDENTITY(1,1) PRIMARY KEY,
  sale_id BIGINT ,
  product_id INT,
  customer_id INT,
  qty INT,
  Price INT,
  Total_amt BIGINT,
  sale_date DATE,
  LoadedDateTime DATETIME2
);
 
------------------------------------------------------------------
CREATE TABLE stg_customers (
  customer_id INT,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  email VARCHAR(255),
  city VARCHAR(100),
  updated_at DATETIME2,
  loaded_file_name nVARCHAR(255),
  LoadedDateTime DATETIME2 
);
 drop table stg_products;
CREATE TABLE stg_products (
  product_id INT ,
  name VARCHAR(255),
  category VARCHAR(100),
  price INT,	
  Updated_at DATETIME2,
  load_file_name nVARCHAR(255),
  LoadedDateTime DATETIME2 
);

drop table  stg_sales
CREATE TABLE stg_sales (
  sale_id BIGINT,
  product_id INT,
  customer_id INT,
  qty INT,
  Price INT,
  Total_amt BIGINT,
  sale_date DATE,
  load_file_name nVARCHAR(255),
  LoadedDateTime DATETIME2 
);

Select * from  stg_customers
Select * from stg_sales
Select * from stg_products
 
CREATE TABLE inventory_daily (
  inventory_date DATE,
  product_id INT,
  boh INT,  -- beginning on hand
  eoh INT  -- ending on hand
);
 
CREATE TABLE etl_audit (
  audit_id INT IDENTITY(1,1) PRIMARY KEY,
  package_name NVARCHAR(200),
  run_start DATETIME,
  run_end DATETIME,
  status VARCHAR(50),
  error_message VARCHAR(MAX)
);

select * from stg_sales
insert into etl_audit values('Package','2025-02-01','2025-02-01','Status',NULL)

select * from stg_sales;


with current_sale as
(select sale_date,product_id,sum(qty) as current_sales from stg_sales
where sale_date > DATEADD(DAY, -1, CAST(sale_date AS DATE)) 
group by product_id,sale_date),
prev_sale as(
select cs.sale_date,cs.product_id,COALESCE(id.eoh,100) as eoh from current_sale cs
left join inventory_daily id
on cs.product_id = id.product_id
)

select day(sale_date) from stg_sales;

with prev_sale as (
SELECT 
    product_id,
    COALESCE(SUM(qty), 100) AS prev_sales
FROM stg_sales
WHERE sale_date = DATEADD(DAY, -1, CAST(GETDATE() AS DATE)) 
GROUP BY product_id
),




select * from etl_audit;




MERGE INTO dim_product AS dim
USING stg_products AS stg
ON dim.product_id = stg.product_id
AND dim.is_active = 1  
WHEN MATCHED AND (
    dim.name != stg.name
    OR dim.category != stg.category
    OR dim.price != stg.price
) THEN
    UPDATE SET
        dim.end_date = GETDATE(),
        dim.is_active = 0,
        dim.LastUpdatedDateTime = GETDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (product_id, name, category, price, total_qty_sold, is_active, start_date, end_date, LastUpdatedDateTime)
    VALUES (stg.product_id, stg.name, stg.category, stg.price, 0, 1, GETDATE(), NULL, GETDATE())
WHEN MATCHED AND (
    dim.name = stg.name
    AND dim.category = stg.category
    AND dim.price = stg.price
) THEN
    UPDATE SET
        dim.LastUpdatedDateTime = GETDATE();
