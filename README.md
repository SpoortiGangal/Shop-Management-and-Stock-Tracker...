# SHOP MANAGEMENT & STOCK TRACKER
### ShopLedger MIS
**Theme: Ledger and Money Management System**

## 1. Introduction
Shop Management & Stock Tracker is a full-stack web application developed to manage daily retail shop activities. It provides a centralized platform for managing inventory, products, customers, suppliers, sales, purchases, payments and financial records.

## 2. Project Objectives
- Maintain accurate product and stock information.
- Manage sales and purchase transactions.
- Validate transaction data and prevent incorrect entries.
- Maintain customer and supplier accounts.
- Record debit and credit ledger entries.
- Generate financial and inventory reports.
- Improve accuracy and reduce manual work.

## 3. Technologies Used
- Python
- Flask
- SQLite
- MongoDB (optional synchronization)
- HTML
- Tailwind CSS
- JavaScript
- Chart.js
- Pytest

## 4. System Architecture

The project follows a Three-Engine Architecture.

### Engine 1 – Data Cleaning and Validation
- Validates input data.
- Checks business rules.
- Imports CSV files.
- Identifies duplicate and invalid records.
- Maintains quarantine logs.

### Engine 2 – Transaction Processing
- Processes sales and purchases.
- Updates product stock.
- Maintains double-entry accounting.
- Records debit and credit entries.
- Supports transaction reversals.

### Engine 3 – Reporting and Dashboard
- Displays dashboard information.
- Generates sales and profit reports.
- Provides stock status reports.
- Generates customer and supplier balance reports.
- Exports reports in CSV, Excel and PDF formats.

## 5. Main Modules
1. User Login and Authentication
2. Dashboard
3. Product Management
4. Category Management
5. Inventory Management
6. Sales Management
7. Purchase Management
8. Customer Management
9. Supplier Management
10. Payment Management
11. Ledger Management
12. CSV Import and Validation
13. Report Generation
14. User Management and Audit Logs

## 6. Database
**Primary Database:** SQLite

**Optional Database Synchronization:** MongoDB

The database maintains product details, customers, suppliers, transactions, ledger entries, stock movements and user information.

## 7. Testing
Testing covers:
- Login authentication
- Product validation
- Stock management
- Sales and purchase processing
- Customer payments
- Ledger balance verification
- Transaction reversal
- CSV import validation
- Report generation
- Role-based access control

## 8. Project Team
- Spoorti
- Vimal
- Akash

## 9. Project Documentation
This repository contains:
- Software Requirements Specification (SRS)
- Mini Project Report
- Test Cases
- Gate 3 Documentation
- Gate 4 Documentation
- Project Source Code

## 10. Conclusion
Shop Management & Stock Tracker provides an efficient solution for managing shop operations. Its three-engine architecture helps maintain data accuracy, reliable transaction processing and organized financial reporting.

**Project:** Mini Project  
**Department:** Bachelor of Computer Applications  
**Institution:** KLE Technological University, Hubballi
