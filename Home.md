Create two tables: 
VH_ELIGIBILITIES with columns: firstname, lastname, dob, gender, memberid, join_date 
VH_CLAIMS with columns: firstname, lastname, dob, gender, memberid 
Insert some sample data into both tables. 
Using the MERGE statement, update the memberid in the VH_CLAIMS table by matching records from VH_ELIGIBILITIES based on demographic fields: firstname, lastname, dob, and gender. 