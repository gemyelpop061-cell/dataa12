using System.Data.Common;
using System.Xml.Linq;
using static System.Runtime.InteropServices.JavaScript.JSType;

-- =========================================
--PART 1: DATABASE CREATION
-- =========================================

CREATE DATABASE CompanyDB;
GO

USE CompanyDB;
GO

-- Create Sales Schema
CREATE SCHEMA Sales;
GO

-- Create Sequence
CREATE SEQUENCE Sales.EmployeeSeq
START WITH 1
INCREMENT BY 1;
GO

-- Create Employees Table
CREATE TABLE Sales.employees
(
    employee_id INT PRIMARY KEY
        DEFAULT (NEXT VALUE FOR Sales.EmployeeSeq),

    first_name VARCHAR(50),
    last_name VARCHAR(50),
    salary DECIMAL(10,2)
);
GO

-- Add hire_date Column
ALTER TABLE Sales.employees
ADD hire_date DATE;
GO


-- =========================================
--PART 2: DATA MANIPULATION EXERCISES
-- =========================================

-- 1. Select all columns
SELECT *
FROM Sales.employees;

--2.Select first_name and last_name
SELECT first_name, last_name
FROM Sales.employees;

--3.Full name as one column
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM Sales.employees;

--4.Average salary
SELECT AVG(salary) AS average_salary
FROM Sales.employees;

--5.Salary greater than 50000
SELECT *
FROM Sales.employees
WHERE salary > 50000;

--6.Employees hired in 2020
SELECT *
FROM Sales.employees
WHERE YEAR(hire_date) = 2020;

--7.Last names start with S
SELECT *
FROM Sales.employees
WHERE last_name LIKE 'S%';

--8.Top 10 highest - paid employees
SELECT TOP 10 *
FROM Sales.employees
ORDER BY salary DESC;

--9.Salary between 40000 and 60000
SELECT *
FROM Sales.employees
WHERE salary BETWEEN 40000 AND 60000;

--10.Names containing 'man'
SELECT *
FROM Sales.employees
WHERE first_name LIKE '%man%'
   OR last_name LIKE '%man%';

--11.Hire date is NULL
SELECT *
FROM Sales.employees
WHERE hire_date IS NULL;

--12.Salary in a specific set
SELECT *
FROM Sales.employees
WHERE salary IN (40000, 45000, 50000);

--13.Hired between 2020 and 2021
SELECT *
FROM Sales.employees
WHERE hire_date BETWEEN '2020-01-01' AND '2021-01-01';

--14.Salary descending
SELECT *
FROM Sales.employees
ORDER BY salary DESC;

--15.First 5 employees by last name
SELECT TOP 5 *
FROM Sales.employees
ORDER BY last_name ASC;

--16.Salary > 55000 and hired in 2020
SELECT *
FROM Sales.employees
WHERE salary > 55000
AND YEAR(hire_date) = 2020;

--17.First name is John or Jane
SELECT *
FROM Sales.employees
WHERE first_name IN ('John', 'Jane');

--18.Salary <= 55000 and hire date after 2022
SELECT *
FROM Sales.employees
WHERE salary <= 55000
AND hire_date > '2022-01-01';

--19.Salary greater than average salary
SELECT *
FROM Sales.employees
WHERE salary > (
    SELECT AVG(salary)
    FROM Sales.employees
);

--20. 3rd to 7th highest-paid employees
SELECT *
FROM Sales.employees
ORDER BY salary DESC
OFFSET 2 ROWS
FETCH NEXT 5 ROWS ONLY;

--21.Hired after 2021 in alphabetical order
SELECT *
FROM Sales.employees
WHERE hire_date > '2021-01-01'
ORDER BY first_name ASC;

--22.Salary > 50000 and last name not starting with A
SELECT *
FROM Sales.employees
WHERE salary > 50000
AND last_name NOT LIKE 'A%';

--23.Salary is NOT NULL
SELECT*
FROM Sales.employees
WHERE salary IS NOT NULL;

--24.Names containing 'e' or 'i' and salary > 45000
SELECT *
FROM Sales.employees
WHERE (
    first_name LIKE '%e%'
    OR first_name LIKE '%i%'
    OR last_name LIKE '%e%'
    OR last_name LIKE '%i%'
)
AND salary > 45000;



-- =========================================
--PART 3: JOIN - RELATED EXERCISES
-- =========================================

--25.Create Departments Table

CREATE TABLE Sales.departments
(
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100),
    manager_id INT,

    FOREIGN KEY (manager_id)
    REFERENCES Sales.employees(employee_id)
);
GO


-- 26.Assign Each Employee to a Department

-- Add department_id Column
ALTER TABLE Sales.employees
ADD department_id INT;
GO

-- Make department_id a Foreign Key
ALTER TABLE Sales.employees
ADD CONSTRAINT FK_Employees_Departments
FOREIGN KEY (department_id)
REFERENCES Sales.departments(department_id);
GO


-- 27.Retrieve All Employees with Their Department Names
-- Using INNER JOIN

SELECT
    e.employee_id,
    e.first_name,
    e.last_name,
    d.department_name
FROM Sales.employees e
INNER JOIN Sales.departments d
ON e.department_id = d.department_id;


--28.Retrieve Employees Who Don't Belong to Any Department
-- Using LEFT JOIN and IS NULL

SELECT
    e.employee_id,
    e.first_name,
    e.last_name
FROM Sales.employees e
LEFT JOIN Sales.departments d
ON e.department_id = d.department_id
WHERE d.department_id IS NULL;


--29.Show All Departments and Their Employee Count
-- Using JOIN and GROUP BY

SELECT
    d.department_id,
    d.department_name,
    COUNT(e.employee_id) AS employee_count
FROM Sales.departments d
LEFT JOIN Sales.employees e
ON d.department_id = e.department_id
GROUP BY
    d.department_id,
    d.department_name;


--30.Retrieve the Highest-Paid Employee in Each Department
-- Using JOIN and MAX(salary)

SELECT
    d.department_name,
    e.employee_id,
    e.first_name,
    e.last_name,
    e.salary
FROM Sales.employees e
INNER JOIN Sales.departments d
ON e.department_id = d.department_id
INNER JOIN
(
    SELECT
        department_id,
        MAX(salary) AS highest_salary
    FROM Sales.employees
    GROUP BY department_id
) AS highest
ON e.department_id = highest.department_id
AND e.salary = highest.highest_salary;

GO
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++


using static System.Net.Mime.MediaTypeNames;

-- =========================================
--PART 1: STORED PROCEDURES
-- =========================================

-- Create Employees Table

CREATE TABLE Employees
(
    Id INT PRIMARY KEY IDENTITY(1,1),
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Salary DECIMAL(10,2)
);
GO


-- 1.Create GetAllEmployees Stored Procedure

CREATE PROCEDURE GetAllEmployees
AS
BEGIN
    SELECT *
    FROM Employees;
END;
GO

-- Execute Procedure
EXEC GetAllEmployees;
GO


-- 2.Create GetHighSalaryEmployees Stored Procedure

CREATE PROCEDURE GetHighSalaryEmployees
    @MinSalary DECIMAL(10,2)
AS
BEGIN
    SELECT *
    FROM Employees
    WHERE Salary > @MinSalary;
END;
GO

-- Execute Procedure
EXEC GetHighSalaryEmployees @MinSalary = 50000;
GO


-- 3.Create AddEmployee Stored Procedure

CREATE PROCEDURE AddEmployee
    @FirstName VARCHAR(50),
    @LastName VARCHAR(50),
    @Salary DECIMAL(10,2)
AS
BEGIN
    INSERT INTO Employees (FirstName, LastName, Salary)
    VALUES (@FirstName, @LastName, @Salary);
END;
GO

-- Execute Procedure
EXEC AddEmployee
    @FirstName = 'Ahmed',
    @LastName = 'Ali',
    @Salary = 60000;
GO


-- =========================================
--PART 2: TRIGGERS
-- =========================================

--Create EmployeeLog Table

CREATE TABLE EmployeeLog
(
    Id INT PRIMARY KEY IDENTITY(1,1),
    EmployeeId INT,
    Action VARCHAR(50),
    ActionDate DATETIME
);
GO


-- Create AFTER INSERT Trigger

CREATE TRIGGER trg_AfterInsertEmployee
ON Employees
AFTER INSERT
AS
BEGIN
    INSERT INTO EmployeeLog (EmployeeId, Action, ActionDate)
    SELECT
        Id,
        'INSERT',
        GETDATE()
    FROM inserted;
END;
GO


-- Test Trigger

EXEC AddEmployee
    @FirstName = 'Mohamed',
    @LastName = 'Hassan',
    @Salary = 70000;
GO


-- Display Employees

SELECT *
FROM Employees;

--Display Employee Log

SELECT *
FROM EmployeeLog;
GO
