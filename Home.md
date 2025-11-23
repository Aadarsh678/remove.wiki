CREATE OR ALTER PROCEDURE usp_Load_DimCustomer_SCD2
AS
BEGIN
    SET NOCOUNT ON;

    DECLARE @ETLTime DATETIME = GETDATE();

    -- Temporary table to capture changed rows (those requiring new SCD2 version)
    DECLARE @Changed TABLE (
        customer_id INT,
        first_name VARCHAR(100),
        last_name VARCHAR(100),
        email VARCHAR(255),
        city VARCHAR(100)
    );

    ---------------------------------------------------------
    -- SCD2 MERGE: expire old row + insert new if not exist
    ---------------------------------------------------------
    MERGE dim_customer AS tgt
    USING stg_customers AS src
    ON tgt.customer_id = src.customer_id
       AND tgt.end_date IS NULL   -- only match active rows

    WHEN MATCHED AND (
           ISNULL(tgt.first_name,'') <> ISNULL(src.first_name,'')
        OR ISNULL(tgt.last_name,'')  <> ISNULL(src.last_name,'')
        OR ISNULL(tgt.email,'')      <> ISNULL(src.email,'')
        OR ISNULL(tgt.city,'')       <> ISNULL(src.city,'')
    )
    THEN 
        UPDATE SET
            tgt.end_date = @ETLTime,
            tgt.is_active = 0,
            tgt.LastUpdatedDateTime = @ETLTime

    WHEN NOT MATCHED BY TARGET
    THEN 
        INSERT (
            customer_id, first_name, last_name, email, city,
            total_amt_spent, is_active, start_date, end_date, LastUpdatedDateTime
        )
        VALUES (
            src.customer_id, src.first_name, src.last_name, src.email, src.city,
            NULL,
            1,
            @ETLTime,
            NULL,
            @ETLTime
        )

    OUTPUT
        $action,
        src.customer_id,
        src.first_name,
        src.last_name,
        src.email,
        src.city
    INTO @Changed(customer_id, first_name, last_name, email, city);

    ---------------------------------------------------------
    -- Insert the *new* SCD2 row version for changed customers
    ---------------------------------------------------------
    INSERT INTO dim_customer (
        customer_id, first_name, last_name, email, city,
        total_amt_spent, is_active, start_date, end_date, LastUpdatedDateTime
    )
    SELECT 
        c.customer_id, c.first_name, c.last_name, c.email, c.city,
        NULL,
        1,
        @ETLTime,
        NULL,
        @ETLTime
    FROM @Changed c
    WHERE EXISTS (
        SELECT 1 
        FROM dim_customer d 
        WHERE d.customer_id = c.customer_id
          AND d.end_date = @ETLTime     -- expired in MERGE step
    );

END;
GO
------------
CREATE OR ALTER PROCEDURE usp_Load_DimProduct_SCD2
AS
BEGIN
    SET NOCOUNT ON;

    DECLARE @ETLTime DATETIME = GETDATE();

    -- Temporary table to capture changed product rows
    DECLARE @ChangedProducts TABLE (
        product_id INT,
        name VARCHAR(255),
        category VARCHAR(100),
        price INT
    );

    ---------------------------------------------------------
    -- SCD2 MERGE for dim_product
    -- Expire old version if changed
    -- Insert new row if product_id is new
    ---------------------------------------------------------
    MERGE dim_product AS tgt
    USING stg_products AS src
    ON tgt.product_id = src.product_id
       AND tgt.end_date IS NULL   -- only active rows

    WHEN MATCHED AND (
           ISNULL(tgt.name,'')     <> ISNULL(src.name,'')
        OR ISNULL(tgt.category,'') <> ISNULL(src.category,'')
        OR ISNULL(tgt.price,0)     <> ISNULL(src.price,0)
    )
    THEN
        UPDATE SET
            tgt.end_date = @ETLTime,
            tgt.is_active = 0,
            tgt.LastUpdatedDateTime = @ETLTime

    WHEN NOT MATCHED BY TARGET
    THEN
        INSERT (
            product_id, name, category, price,
            is_active, start_date, end_date, LastUpdatedDateTime
        )
        VALUES (
            src.product_id, src.name, src.category, src.price,
            1,
            @ETLTime,
            NULL,
            @ETLTime
        )

    OUTPUT
        $action,
        src.product_id,
        src.name,
        src.category,
        src.price
    INTO @ChangedProducts (product_id, name, category, price);

    ---------------------------------------------------------
    -- Insert NEW SCD2 Version for Updated Products
    ---------------------------------------------------------
    INSERT INTO dim_product (
        product_id, name, category, price,
        is_active, start_date, end_date, LastUpdatedDateTime
    )
    SELECT
        c.product_id, c.name, c.category, c.price,
        1,
        @ETLTime,
        NULL,
        @ETLTime
    FROM @ChangedProducts c
    WHERE EXISTS (
        SELECT 1 
        FROM dim_product d
        WHERE d.product_id = c.product_id
          AND d.end_date = @ETLTime   -- the record expired in MERGE
    );

END;
GO
