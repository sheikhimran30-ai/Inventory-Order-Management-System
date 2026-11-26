# Inventory & Order Management System

## Project Overview
A SQL Server-based Inventory and Order Management System developed to manage products, categories, suppliers, customers, and customer orders.

This project demonstrates practical SQL Server skills, database design, data integrity, stored procedures, triggers, and transaction management.

## Technologies Used
- Microsoft SQL Server 2025
- T-SQL
- SQL Server Management Studio (SSMS)

## Database Tables
The project includes the following tables:

1. Categories
2. Suppliers
3. Products
4. Customers
5. Orders
6. Order_Items
7. Order_Audit

## Key Features
- Relational database design using primary and foreign keys
- Data integrity using UNIQUE, NOT NULL, CHECK, and DEFAULT constraints
- Product and inventory management
- Customer and order management
- Stored procedure for order processing (`ProcessOrder`)
- Stock validation and deduction
- Transaction management using COMMIT and ROLLBACK
- Error handling using TRY...CATCH and THROW
- Order status change tracking using an audit trigger (`trg_Order_Audit`)

## How to Run
1. Download `InventoryOrderDB_UTF8.sql` from this repository.
2. Open SQL Server Management Studio (SSMS).
3. Open the downloaded SQL script.
4. Execute the script to create the database objects and sample data.

## Project Purpose
This project was developed as a hands-on learning exercise to strengthen practical SQL Server and database development skills.

