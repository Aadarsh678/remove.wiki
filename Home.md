CREATE PROCEDURE dbo.usp_Load_DimCustomer
AS
BEGIN
    SET NOCOUNT ON;

    BEGIN TRY
        BEGIN TRAN;

        ----------------------------------------------------
  

        COMMIT;
    END TRY

    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK; 

        THROW;         
    END CATCH
END;
GO
