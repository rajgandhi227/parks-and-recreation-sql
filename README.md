# parks-and-recreation-sql
# 🌳 Parks and Recreation MySQL Database

A beginner-friendly **MySQL practice project** that creates a sample **Parks and Recreation** database and demonstrates essential SQL concepts using real-world employee data.

---

## 📌 Project Overview

This project includes:

- 🗄️ Database creation
- 📋 Table creation
- 📥 Sample data insertion
- 🔍 Data retrieval using SQL queries
- 🔗 SQL Joins
- 📊 Aggregation Functions
- 🎯 Filtering and Sorting

It is designed to help beginners understand core SQL concepts through practical examples.

---

## 🛠️ Technologies Used

- 🐬 MySQL
- 💻 Visual Studio Code
- 🌿 Git
- 📂 GitHub

---

## 📂 Database Structure

### 👨‍💼 employee_demographics

Contains employee personal information.

| Column | Data Type |
|---------|-----------|
| employee_id | INT |
| first_name | VARCHAR(50) |
| last_name | VARCHAR(50) |
| age | INT |
| gender | VARCHAR(10) |
| birth_date | DATE |

---

### 💰 employee_salary

Contains employee salary and occupation details.

| Column | Data Type |
|---------|-----------|
| employee_id | INT |
| first_name | VARCHAR(50) |
| last_name | VARCHAR(50) |
| occupation | VARCHAR(50) |
| salary | INT |
| dept_id | INT |

---

### 🏢 parks_departments

Stores department information.

| Column | Data Type |
|---------|-----------|
| department_id | INT (AUTO_INCREMENT) |
| department_name | VARCHAR(50) |

---

## 📚 SQL Concepts Covered

✅ CREATE DATABASE

✅ CREATE TABLE

✅ INSERT INTO

✅ SELECT

✅ WHERE Clause

✅ LIMIT

✅ AND / OR / NOT Operators

✅ GROUP BY

✅ Aggregate Functions
- COUNT()
- AVG()
- MAX()
- MIN()
- ROUND()

✅ HAVING

✅ ORDER BY

✅ Aliasing (AS)

✅ INNER JOIN

✅ LEFT JOIN

✅ RIGHT JOIN

---

## 📁 Repository Structure

```
parks-and-recreation-mysql/
│
├── README.md
└── parks_and_recreation.sql
```

---

## 🚀 How to Run

1. Open MySQL Workbench or VS Code with MySQL Extension.
2. Open `parks_and_recreation.sql`.
3. Execute the script.
4. The database, tables, and sample data will be created automatically.
5. Run the provided queries to explore SQL concepts.

---

## 📖 Sample Queries Included

- 🔹 View all employees
- 🔹 Select specific columns
- 🔹 Filter records using WHERE
- 🔹 Use LIMIT
- 🔹 Apply Logical Operators
- 🔹 Group data
- 🔹 Aggregate calculations
- 🔹 Sort data
- 🔹 HAVING clause
- 🔹 INNER JOIN
- 🔹 LEFT JOIN
- 🔹 RIGHT JOIN

---

## 🎯 Learning Outcomes

By completing this project, you will understand:

- ✔ Database creation
- ✔ Table creation
- ✔ Data insertion
- ✔ Data filtering
- ✔ Sorting records
- ✔ Aggregating data
- ✔ SQL joins
- ✔ Basic SQL best practices

---

## 📸 Preview

Example:

```sql
SELECT ed.first_name,
       ed.last_name,
       es.occupation,
       es.salary
FROM employee_demographics AS ed
INNER JOIN employee_salary AS es
ON ed.employee_id = es.employee_id;
```

---

## 📈 Future Improvements

- 🔲 FULL OUTER JOIN examples
- 🔲 Self Joins
- 🔲 UNION
- 🔲 CASE Statements
- 🔲 Subqueries
- 🔲 Common Table Expressions (CTEs)
- 🔲 Window Functions
- 🔲 Stored Procedures
- 🔲 Triggers
- 🔲 Views

---

## 👨‍💻 Author

**Raj Gandhi**

🎓 Electronics & Telecommunication Engineering Student

📊 Aspiring Data Analyst

🌱 Currently Learning:
- SQL
- Excel
- Power BI
- Python
- Data Storytelling

---

⭐ If you found this project helpful, feel free to star the repository!
