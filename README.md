# Retail Sales Reporting SQL Project

A simple SQL Server project that simulates a retail sales system. It includes tables for customers, products, orders, and sales targets, with triggers to automatically calculate total sales, profit, and target achievement status.

                                               Features

- Database design with 4 main tables

- Automatic calculations using triggers

- KPI status (Achieved / Not Achieved)

- Sample data for analysis

- Useful for SQL, Data Analytics & portfolio building

                                              Main Tables

- Customer – customer information

- Product – product details & pricing

- Orders – order transactions with auto-calculated totals

- SalesTarget – target vs actual sales

                                             Example Queries
--1. Sales by product

SELECT p.ProductName, SUM(o.TotalSales)

FROM Orders o

JOIN Product p ON o.ProductID = p.ProductID

GROUP BY p.ProductName;



--2.  Target overview

SELECT TargetID, TargetValue, ActualSales, Status

FROM SalesTarget;

                                                How to Use

- Run the SQL script in SQL Server.

- Database, tables, triggers, and sample data will be created.

- Start running queries for sales and performance analysis.
