SSIS package "C:\Users\adgautam\source\repos\Sales\Sales\Package.dtsx" starting.
Information: 0x4004300A at Data Flow Task, SSIS.Pipeline: Validation phase is beginning.
Information: 0x4004300A at Data Flow Task, SSIS.Pipeline: Validation phase is beginning.
Information: 0x4004300A at Data Flow Task, SSIS.Pipeline: Validation phase is beginning.
Information: 0x4004300A at Data Flow Task, SSIS.Pipeline: Validation phase is beginning.
Information: 0x4004300A at Data Flow Task, SSIS.Pipeline: Validation phase is beginning.
Information: 0x4004300A at Data Flow Task, SSIS.Pipeline: Validation phase is beginning.
Warning: 0x80049304 at Data Flow Task, SSIS.Pipeline: Warning: Could not open global shared memory to communicate with performance DLL; data flow performance counters are not available.  To resolve, run this package as an administrator, or on the system's console.
Information: 0x40043006 at Data Flow Task, SSIS.Pipeline: Prepare for Execute phase is beginning.
Information: 0x40043006 at Data Flow Task, SSIS.Pipeline: Prepare for Execute phase is beginning.
Information: 0x40043006 at Data Flow Task, SSIS.Pipeline: Prepare for Execute phase is beginning.
Information: 0x40043007 at Data Flow Task, SSIS.Pipeline: Pre-Execute phase is beginning.
Information: 0x40043007 at Data Flow Task, SSIS.Pipeline: Pre-Execute phase is beginning.
Information: 0x40043007 at Data Flow Task, SSIS.Pipeline: Pre-Execute phase is beginning.
Information: 0x402090DC at Data Flow Task, Flat File Source [14]: The processing of file "C:\Users\adgautam\Downloads\Sales\Sales_20251119.csv" has started.
Information: 0x402090DC at Data Flow Task, Flat File Source [14]: The processing of file "C:\Users\adgautam\Downloads\Sales\Customer_20251119.csv" has started.
Information: 0x402090DC at Data Flow Task, Flat File Source [14]: The processing of file "C:\Users\adgautam\Downloads\Sales\Product_20251119.csv" has started.
Information: 0x4004300C at Data Flow Task, SSIS.Pipeline: Execute phase is beginning.
Information: 0x4004300C at Data Flow Task, SSIS.Pipeline: Execute phase is beginning.
Information: 0x4004300C at Data Flow Task, SSIS.Pipeline: Execute phase is beginning.
Information: 0x402090DE at Data Flow Task, Flat File Source [14]: The total number of data rows processed for file "C:\Users\adgautam\Downloads\Sales\Product_20251119.csv" is 22.
Information: 0x402090DE at Data Flow Task, Flat File Source [14]: The total number of data rows processed for file "C:\Users\adgautam\Downloads\Sales\Sales_20251119.csv" is 101.
Information: 0x402090DE at Data Flow Task, Flat File Source [14]: The total number of data rows processed for file "C:\Users\adgautam\Downloads\Sales\Customer_20251119.csv" is 12.
Information: 0x402090DF at Data Flow Task, OLE DB Destination 2 [51]: The final commit for the data insertion in "OLE DB Destination 2" has started.
Information: 0x402090DF at Data Flow Task, OLE DB Destination 2 [43]: The final commit for the data insertion in "OLE DB Destination 2" has started.
Information: 0x402090E0 at Data Flow Task, OLE DB Destination 2 [51]: The final commit for the data insertion  in "OLE DB Destination 2" has ended.
Information: 0x402090E0 at Data Flow Task, OLE DB Destination 2 [43]: The final commit for the data insertion  in "OLE DB Destination 2" has ended.
Information: 0x40043008 at Data Flow Task, SSIS.Pipeline: Post Execute phase is beginning.
Information: 0x402090DF at Data Flow Task, OLE DB Destination [47]: The final commit for the data insertion in "OLE DB Destination" has started.
Information: 0x402090E0 at Data Flow Task, OLE DB Destination [47]: The final commit for the data insertion  in "OLE DB Destination" has ended.
Information: 0x40043008 at Data Flow Task, SSIS.Pipeline: Post Execute phase is beginning.
Information: 0x402090DD at Data Flow Task, Flat File Source [14]: The processing of file "C:\Users\adgautam\Downloads\Sales\Sales_20251119.csv" has ended.
Information: 0x40043008 at Data Flow Task, SSIS.Pipeline: Post Execute phase is beginning.
Information: 0x402090DD at Data Flow Task, Flat File Source [14]: The processing of file "C:\Users\adgautam\Downloads\Sales\Product_20251119.csv" has ended.
Information: 0x402090DD at Data Flow Task, Flat File Source [14]: The processing of file "C:\Users\adgautam\Downloads\Sales\Customer_20251119.csv" has ended.
Information: 0x4004300B at Data Flow Task, SSIS.Pipeline: "OLE DB Destination 2" wrote 100 rows.
Information: 0x40043009 at Data Flow Task, SSIS.Pipeline: Cleanup phase is beginning.
Information: 0x4004300B at Data Flow Task, SSIS.Pipeline: "OLE DB Destination 2" wrote 21 rows.
Information: 0x40043009 at Data Flow Task, SSIS.Pipeline: Cleanup phase is beginning.
Information: 0x4004300B at Data Flow Task, SSIS.Pipeline: "OLE DB Destination" wrote 11 rows.
Information: 0x40043009 at Data Flow Task, SSIS.Pipeline: Cleanup phase is beginning.
Error: 0x0 at Script Task, Email Send Failure: Failure sending mail.
Error: 0x6 at Script Task: The script returned a failure result.
Task failed: Script Task
Warning: 0x80019002 at Package: SSIS Warning Code DTS_W_MAXIMUMERRORCOUNTREACHED.  The Execution method succeeded, but the number of errors raised (2) reached the maximum allowed (1); resulting in failure. This occurs when the number of errors reaches the number specified in MaximumErrorCount. Change the MaximumErrorCount or fix the errors.
SSIS package "C:\Users\adgautam\source\repos\Sales\Sales\Package.dtsx" finished: Failure.