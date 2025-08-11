# Task 5 - SQL Joins (Inner, Left, Right, Full)

This task demonstrates combining data from two related tables using different types of SQL joins.

## Files Included:
- `task5_joins.sql` — SQL script that creates tables, inserts data, and demonstrates INNER, LEFT, RIGHT, and FULL joins.

## Tables Used:
1. **Customers**
   - CustomerID (Primary Key)
   - Name
   - City
2. **Orders**
   - OrderID (Primary Key)
   - CustomerID (Foreign Key referencing Customers.CustomerID)
   - Product
   - Amount

## Steps in Script:
1. Drops `Orders` and `Customers` tables if they exist (to avoid errors).
2. Creates `Customers` table.
3. Creates `Orders` table with a foreign key relationship to `Customers`.
4. Inserts sample data into both tables.
5. Displays raw table data using `SELECT *`.
6. Demonstrates the following joins:
   - **INNER JOIN** — Only matching records from both tables.
   - **LEFT JOIN** — All customers and their orders (if any).
   - **RIGHT JOIN** — All orders and their customers (if any).
   - **FULL OUTER JOIN** — Combines results of LEFT and RIGHT joins.

## How to Run:
1. Open MySQL Workbench.
2. Load the `task5_joins.sql` file.
3. Execute the entire script from top to bottom.
4. View the outputs in the results grid.

## Objective:
- Learn and practice SQL join types.
- Understand how to retrieve combined data from multiple related tables.