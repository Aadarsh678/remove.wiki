CREATE TABLE stg_customers (
  customer_id INT,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  email VARCHAR(255),
  city VARCHAR(100),
  updated_at DATETIME2,
  loaded_file_name VARCHAR(255),
  LoadedDateTime DATETIME2 
);
 
CREATE TABLE stg_products (
  product_id INT ,
  name VARCHAR(255),
  category VARCHAR(100),
  price INT,	
  Updatedat DATETIME2
  load_file_name VARCHAR(255),
  LoadedDateTime DATETIME2 
);
 
CREATE TABLE stg_sales (
  sale_id BIGINT,
  product_id INT,
  customer_id INT,
  qty INT,
  Price INT,
  Total_amt BIGINT,
  sale_date DATE,
  load_file_name VARCHAR(255),
  LoadedDateTime DATETIME2 
);

here give proper csv file
i want csv for 3 days with file format product_yearmonthday,customer_yearmonthday,sales_yearmonthday
sales file should be of type append lets say we have 100 sales yesterday you give me 100 sales record file for yesterday and if today is 120 sales
you give me yesterday 100 sales and append todays 120 sales below it and same for nex day
for customer and product you give me same with slight variation for scd2 implementation

prices should be in usd
give proper names for customer and product all real details of real world nothing should be fake

day should be 2025 dec 7 2025 dec 8 2025 dec 9

id for product should start from 1000 (20 product)
for customer 100 (10 customer)
first day sales 100
second 120
thied 101








 