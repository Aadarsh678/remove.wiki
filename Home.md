Create the tables
CREATE TABLE VH_ELIGIBILITIES (
    firstname   VARCHAR(50),
    lastname    VARCHAR(50),
    dob         DATE,
    gender      CHAR(1),
    memberid    VARCHAR(20),
    join_date   DATE
);

CREATE TABLE VH_CLAIMS (
    firstname   VARCHAR(50),
    lastname    VARCHAR(50),
    dob         DATE,
    gender      CHAR(1),
    memberid    VARCHAR(20)
);

✅ Step 2: Insert sample data
-- VH_ELIGIBILITIES table
INSERT INTO VH_ELIGIBILITIES (firstname, lastname, dob, gender, memberid, join_date)
VALUES 
('John', 'Doe', '1985-05-10', 'M', 'M001', '2023-01-01'),
('Jane', 'Smith', '1990-07-22', 'F', 'M002', '2023-02-15'),
('Alex', 'Brown', '1988-11-30', 'M', 'M003', '2023-03-10'),
('Emma', 'White', '1995-09-14', 'F', 'M004', '2023-04-05');

-- VH_CLAIMS table (memberid missing or outdated)
INSERT INTO VH_CLAIMS (firstname, lastname, dob, gender, memberid)
VALUES
('John', 'Doe', '1985-05-10', 'M', NULL),
('Jane', 'Smith', '1990-07-22', 'F', 'OLD_01'),
('Alex', 'Brown', '1988-11-30', 'M', NULL),
('Tom', 'Wilson', '1992-03-05', 'M', NULL);

✅ Step 3: Use MERGE to update memberid in VH_CLAIMS
MERGE INTO VH_CLAIMS AS C
USING VH_ELIGIBILITIES AS E
ON (C.firstname = E.firstname 
    AND C.lastname = E.lastname 
    AND C.dob = E.dob 
    AND C.gender = E.gender)
WHEN MATCHED THEN
    UPDATE SET C.memberid = E.memberid;

✅ Step 4: Verify the update
SELECT * FROM VH_CLAIMS;