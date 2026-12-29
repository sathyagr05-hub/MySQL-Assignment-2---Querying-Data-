# MySQL Employee Database Management and Data Analysis

## 📌 Project Overview

This project focuses on creating and managing an Employee Database using MySQL. The objective is to practice SQL queries and perform data analysis to retrieve meaningful insights about employees, departments, salaries, and locations.

The project covers essential SQL concepts, including database creation, data insertion, data manipulation, aggregate functions, joins, subqueries, and window functions.

## 🎯 Project Objectives

- Create and manage an Employee Database using MySQL.
- Create tables with appropriate data types and relationships.
- Insert employee, department, and location records.
- Retrieve and filter employee information using SQL queries.
- Perform data manipulation using UPDATE statements.
- Analyze employee salaries using aggregate functions.
- Retrieve department-wise and location-wise employee details.
- Apply different types of SQL joins.
- Use window functions to rank employees and calculate running totals.

## 🛠️ Tools & Technologies

- **Database:** MySQL
- **Language:** SQL
- **Platform:** MySQL Workbench

## 📂 Database Structure

This project contains three main tables:

| Table Name | Description |
|---|---|
| Employees | Stores employee details such as ID, name, gender, age, hire date, designation, department, location, and salary. |
| Departments | Stores department IDs and department names. |
| Location | Stores location IDs and city names. |

### Database Relationships

- Employees and Departments are connected through `department_id`.
- Employees and Location are connected through `location_id`.
- Both relationships use primary keys and foreign keys.

## 📊 SQL Concepts Covered

### 1. Data Retrieval (SELECT)
- Retrieve all employee records.
- Display distinct salary values.
- Select specific columns using aliases.
- Filter employees based on salary and hire date.

### 2. Data Manipulation (UPDATE)
- Update missing or NULL designations.
- Modify employee records using UPDATE statements.

### 3. Sorting and Filtering
- Sort employees by department and salary.
- Retrieve employees hired in a specific year.
- Apply conditions using WHERE, AND, and ORDER BY.
- Limit query results using LIMIT.

### 4. Aggregate Functions
- SUM() – Calculate total salary.
- AVG() – Calculate average salary.
- MIN() – Find minimum employee age.
- MAX() – Find maximum salary.
- COUNT() – Count employees.

### 5. GROUP BY and HAVING
- Calculate employee count by department.
- Find average salary by designation.
- Identify departments with fewer than three employees.
- Analyze maximum salary by location.

### 6. SQL Joins
- INNER JOIN – Combine employee and department information.
- LEFT JOIN – Display all departments and their employees.
- RIGHT JOIN – Display all locations and their employees.
- CROSS JOIN – Generate combinations of departments and locations.
- SELF JOIN – Identify pairs of employees working in the same department.

### 7. Window Functions
- RANK() – Rank employees based on salary.
- DENSE_RANK() – Rank employees by salary within each department.
- SUM() OVER() – Calculate running total salary department-wise.

## 🔍 Key Analysis Performed

- Retrieved unique salary values from the employee database.
- Identified employees based on salary and joining date.
- Calculated total salary for the Finance department.
- Identified the minimum employee age.
- Analyzed maximum salary across different locations.
- Calculated average salaries for different analyst designations.
- Identified departments with fewer than three employees.
- Analyzed employee information using multiple SQL joins.
- Ranked employees based on their salary.
- Calculated department-wise running total salaries.

## 📈 Skills Demonstrated

- Database Management
- SQL Query Writing
- Data Retrieval and Filtering
- Data Manipulation
- Aggregate Functions
- GROUP BY and HAVING
- SQL Joins
- Self Joins
- Window Functions
- Employee Data Analysis
- Analytical Thinking and Problem Solving

## 📁 Project Files

- `Employee_Database.sql` – SQL script containing database operations, table data, and analytical queries.
- `README.md` – Project documentation.

## 📝 Conclusion

This project helped me develop practical knowledge of MySQL and SQL query writing. I gained hands-on experience in managing relational databases, retrieving employee information, analyzing salary data, and applying different SQL concepts, including joins and window functions.

Through this assignment, I strengthened my SQL skills and improved my ability to analyze structured data as an aspiring Data Analyst.

---

**Created by:** Aspiring Data Analyst  
**Technology:** MySQL | SQL
