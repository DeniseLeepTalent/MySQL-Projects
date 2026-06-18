# MySQL-Projects


# 🗄️ SQL Retail & Sales Data Analysis Project

## 🧾 Overview
This project was completed as part of a **Data Technician Bootcamp**, focusing on developing core **SQL skills** to query, manage, and analyse data. Using retail and sales datasets, the project demonstrates how SQL can be used to **extract insights, transform data, and support business decision-making**.

## 🎯 Objectives
- Write SQL queries to explore and analyse data  
- Retrieve and filter relevant information from databases  
- Combine data from multiple tables for deeper insights  
- Summarise and organise retail and sales data  

## 🛠️ Tools & Technologies
- **MySQL Workbench**
- **SQL (Structured Query Language)**
- Relational databases (e.g., Northwind, World datasets)

## 🗃️ Database Design & Structure
- ✅ Designed **relational database models** to reduce duplication and improve data integrity  
- ✅ Created structured tables (e.g., customers, products, orders) with:
  - **Primary keys** (unique identifiers)  
  - **Foreign keys** (relationships between tables)  
- ✅ Applied normalisation principles to organise data efficiently [1](https://b2wcompletetraining057-my.sharepoint.com/personal/denisesorhaindo1_bootcamp_leepgroup_com/_layouts/15/Doc.aspx?sourcedoc=%7B954EDD91-2F76-4E93-A4D9-A22760C0322F%7D&file=Data_TechnicianWorkbook_Week_3%20finalWorkbench%20final%20Use%20%281%29.docx&action=default&mobileredirect=true)  

## 🔎 Querying & Data Retrieval
- ✅ Used `SELECT` statements to retrieve data from tables  
- ✅ Applied `WHERE` clauses to filter data based on conditions  
  - Example: filtering products by price or customers by country  
- ✅ Used `DISTINCT` to remove duplicates and identify unique values [1](https://b2wcompletetraining057-my.sharepoint.com/personal/denisesorhaindo1_bootcamp_leepgroup_com/_layouts/15/Doc.aspx?sourcedoc=%7B954EDD91-2F76-4E93-A4D9-A22760C0322F%7D&file=Data_TechnicianWorkbook_Week_3%20finalWorkbench%20final%20Use%20%281%29.docx&action=default&mobileredirect=true)  

### 📌 Example Queries 
```sql

### 📌 Example Query using Where ...

SELECT CustomerName, City
FROM Customers
WHERE Country = 'UK';

### 📌 Example Query using Order by ...

SELECT *
FROM Orders
ORDER BY OrderDate DESC;


📈 Data Aggregation & Analysis

✅ Used GROUP BY to summarise data and calculate metrics:

Count of products per category
Total sales per customer or product


✅ Applied aggregate functions such as:

COUNT(), AVG(), SUM()

### 📌 Example Query using aggregation  ...

SELECT CategoryID, COUNT(ProductID) AS NumberOfProducts
FROM Products
GROUP BY CategoryID;

Table Relationships & JOINs


✅ Performed table JOINs to combine data from multiple sources:

INNER JOIN – retrieve matching records
LEFT JOIN – include unmatched records from the left table
RIGHT JOIN / FULL JOIN – explore complete datasets



✅ Used JOINs to analyse relationships between:

Customers and orders
Products and categories
Products and suppliersSELECT p.ProductName, s.CompanyName AS Supplier
FROM Products p
JOIN Suppliers s
ON p.SupplierID = s.SupplierID;

📊 Data Storytelling Approach
This project emphasises data storytelling using SQL by:

Extracting meaningful insights from raw retail and sales data
Connecting data across tables to provide a complete business view
Structuring query outputs for easy interpretation
Supporting decision-making through clear, data-driven results

🔍 Insights & Outcomes

Identified customer locations and purchasing patterns
Analysed product performance and pricing strategies
Measured sales activity and order trends
Combined multiple datasets to generate comprehensive reports

🚀 Key Skills Demonstrated

SQL querying (SELECT, WHERE, ORDER BY, GROUP BY)
Data filtering and sorting
Table joins and relational data analysis
Database design and normalisation
Analytical thinking and problem-solving

📌 Conclusion
This project demonstrates the ability to use SQL to analyse retail and sales data effectively. It highlights key skills in data querying, transformation, and relational analysis, showcasing how structured queries can uncover valuable business insights and support data-driven decision-making.








