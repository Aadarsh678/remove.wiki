sales_new AS (
-- Sales after last run date
SELECT
sales.sale_date,--null
product.product_id,
SUM(sales.quantity_sold) AS qty_sold
FROM Product
Left Join sales on sales.ProductID = Product.ProductID
WHERE sale_date > last_run_date and product.isactive=1
GROUP BY sale_date, product_id
),

sales_with_boh AS (
-- Join to get BOH (yesterday’s EOH)
SELECT
COALESCE(s.sale_date,inventorydate+1)
s.product_id,
COALESCE(i.eoh, 100) AS boh,
COALESCE(s.qty_sold,0)
FROM sales_new s
LEFT JOIN inventory_daily i
ON i.product_id = s.product_id
AND i.inventory_date = s.sale_date - 1
),

final_calc AS (
SELECT
sale_date AS inventory_date,
product_id,
boh,
boh - qty_sold AS eoh
FROM sales_with_boh
)

INSERT INTO inventory_daily (inventory_date, product_id, boh, eoh)
SELECT inventory_date, product_id, boh, eoh
FROM final_calc;
—————-
MERGE INTO dim_product AS target
USING (SELECT * FROM stg_products_latest) AS src
ON target.product_id = src.product_id
AND target.is_current = 1 -- Always match only current records

-- 1️⃣ HANDLE UPDATES (data changed)
WHEN MATCHED AND
([target.name](http://target.name/) <> [src.name](http://src.name/)
OR target.price <> src.price
OR target.category <> src.category)
THEN
-- Close the existing version
UPDATE SET
target.end_date = GETDATE(),
target.is_current = 0

-- 2️⃣ HANDLE INSERTS (new products)
WHEN NOT MATCHED BY TARGET
THEN INSERT (
product_id, sku, name, category, price,
start_date, end_date, is_current
)
VALUES (
src.product_id, src.sku, [src.name](http://src.name/), src.category, src.price,
GETDATE(), NULL, 1
)

-- 3️⃣ HANDLE DELETES (products removed from source feed)
WHEN NOT MATCHED BY SOURCE
AND target.is_current = 1
THEN
UPDATE SET
target.end_date = GETDATE(),
target.is_current = 0;