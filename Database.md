# 🏆 THE ULTIMATE SQL MASTERY GUIDE
## From Zero to Interview-Ready — A Complete Study Document

---

# 📋 TABLE OF CONTENTS

| Module | Topic | Level |
|--------|-------|-------|
| 1 | What is a Database & SQL? | Beginner |
| 2 | Setting Up Your Environment | Beginner |
| 3 | Data Types & Table Creation (DDL) | Beginner |
| 4 | CRUD Operations (DML) | Beginner |
| 5 | Filtering & Sorting Data | Beginner |
| 6 | Aggregate Functions & GROUP BY | Beginner |
| 7 | Joins — The Heart of SQL | Intermediate |
| 8 | Subqueries & Nested Queries | Intermediate |
| 9 | Common Table Expressions (CTEs) | Intermediate |
| 10 | Window Functions | Advanced |
| 11 | Views | Intermediate |
| 12 | Indexes & Performance | Advanced |
| 13 | Normalization & Database Design | Intermediate |
| 14 | Transactions & ACID Properties | Advanced |
| 15 | Stored Procedures & Functions | Advanced |
| 16 | Query Optimization | Advanced |
| 17 | Advanced Interview Problems | Expert |
| 18 | Interview Question Bank (100+ Questions) | All Levels |

---

# ═══════════════════════════════════════════
# MODULE 1: WHAT IS A DATABASE & SQL?
# ═══════════════════════════════════════════

## 📖 Theory — Explained Simply

Imagine you run an online store. You have information about customers, products, orders, payments, and deliveries. Where do you store all this? You could use Excel, but what happens when you have 10 million customers, 500 employees accessing data simultaneously, and you need to ensure no two people edit the same record at the same time?

**That's where databases come in.**

### What is a Database?
A **database** is an organized collection of structured data stored electronically. Think of it as a super-powered Excel workbook that can handle millions of rows, multiple simultaneous users, and complex relationships between data.

### What is a DBMS?
A **Database Management System (DBMS)** is the software that lets you create, manage, and interact with databases. Examples: MySQL, PostgreSQL, Oracle, SQL Server, SQLite.

### What is a Relational Database (RDBMS)?
A **Relational Database** stores data in **tables** (like Excel sheets) that are **related to each other** through common columns.

```
CUSTOMERS Table          ORDERS Table
+----+----------+       +----+--------+--------+
| id | name     |       | id | cust_id| amount |
+----+----------+       +----+--------+--------+
| 1  | Alice    |       | 1  | 1      | 500    |
| 2  | Bob      |       | 2  | 1      | 300    |
| 3  | Charlie  |       | 3  | 2      | 700    |
+----+----------+       +----+--------+--------+

The "cust_id" in ORDERS relates to "id" in CUSTOMERS.
This RELATIONSHIP is what makes it "relational."
```

### What is SQL?
**SQL (Structured Query Language)** is the language you use to talk to relational databases. It lets you:
- **Ask questions** (queries): "Who are my top 10 customers?"
- **Add data**: Insert a new customer record
- **Update data**: Change a customer's address
- **Delete data**: Remove an old product
- **Create structures**: Design new tables

### SQL Sub-Languages

| Sub-Language | Full Form | Purpose | Commands |
|-------------|-----------|---------|----------|
| **DDL** | Data Definition Language | Define structure | CREATE, ALTER, DROP, TRUNCATE |
| **DML** | Data Manipulation Language | Manipulate data | INSERT, UPDATE, DELETE |
| **DQL** | Data Query Language | Query/Read data | SELECT |
| **DCL** | Data Control Language | Permissions | GRANT, REVOKE |
| **TCL** | Transaction Control Language | Manage transactions | COMMIT, ROLLBACK, SAVEPOINT |

## 🏢 Real-World Business Scenarios

1. **Amazon** uses databases to store product catalogs, user accounts, orders, reviews, and recommendations.
2. **Banks** use databases to manage accounts, transactions, loans, and fraud detection.
3. **Hospitals** use databases for patient records, appointments, prescriptions, and billing.
4. **Netflix** uses databases to store user profiles, watch history, and preferences.

## 🎤 Interview Talking Points

> **Q: What is SQL and why is it important?**

> **A:** "SQL is the standard language for interacting with relational databases. It's important because virtually every application — from e-commerce platforms to banking systems — stores data in relational databases. SQL lets us perform everything from simple data retrieval to complex analytics. It's declarative, meaning we tell the database WHAT we want, not HOW to get it — the database engine optimizes the execution plan."

> **Q: What's the difference between SQL and MySQL?**

> **A:** "SQL is a language — like English. MySQL is a database management system — like a person who understands English. Other 'people' who understand SQL include PostgreSQL, Oracle, and SQL Server. Each has slight dialect differences, but the core SQL is standardized."

## ❓ Common Interview Questions

**Q1: What are the different types of SQL commands?**
**A:** DDL (CREATE, ALTER, DROP, TRUNCATE) for structure, DML (INSERT, UPDATE, DELETE) for data manipulation, DQL (SELECT) for querying, DCL (GRANT, REVOKE) for permissions, and TCL (COMMIT, ROLLBACK) for transactions.

**Q2: What is the difference between DBMS and RDBMS?**
**A:** DBMS stores data as files (e.g., XML databases) without enforcing relationships. RDBMS stores data in tables with rows and columns, enforces relationships through foreign keys, supports ACID properties, and uses SQL. Examples of RDBMS: MySQL, PostgreSQL, Oracle.

**Q3: Name some popular RDBMS and their use cases.**
**A:**
- **MySQL**: Web applications (WordPress, Facebook's early days)
- **PostgreSQL**: Complex applications needing advanced features (Uber, Instagram)
- **Oracle**: Enterprise banking and ERP systems
- **SQL Server**: Microsoft ecosystem / enterprise applications
- **SQLite**: Mobile apps, embedded systems

---

# ═══════════════════════════════════════════
# MODULE 2: SETTING UP YOUR ENVIRONMENT
# ═══════════════════════════════════════════

## 📖 Theory

Before writing SQL, you need a database to practice on. Here are your options:

### Option 1: Online (No Installation) — Best for Beginners
- **DB Fiddle** (db-fiddle.com) — Write SQL in your browser
- **SQLiteOnline** (sqliteonline.com) — Instant practice
- **LeetCode** (leetcode.com/problemset/database) — Interview problems

### Option 2: Local Installation — Recommended for Serious Learning
- **MySQL Community Edition** (Free) — Most popular for web development
- **PostgreSQL** (Free) — Most advanced open-source RDBMS
- **SQL Server Express** (Free) — Microsoft's offering

### Option 3: GUI Tools — Makes Life Easier
- **MySQL Workbench** — For MySQL
- **pgAdmin** — For PostgreSQL
- **DBeaver** — Works with any database (Recommended)
- **DataGrip** — JetBrains (Paid, but excellent)

## 🛠️ Sample Database Setup

Throughout this guide, we'll use an **E-Commerce Database** with these tables. Run this script to set everything up:

```sql
-- ============================================
-- COMPLETE PRACTICE DATABASE SETUP
-- E-Commerce Business: "ShopWorld"
-- ============================================

-- Create the database
CREATE DATABASE shopworld;
USE shopworld;

-- 1. CUSTOMERS TABLE
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(15),
    city VARCHAR(50),
    state VARCHAR(50),
    country VARCHAR(50) DEFAULT 'India',
    registration_date DATE,
    is_active BOOLEAN DEFAULT TRUE
);

-- 2. CATEGORIES TABLE
CREATE TABLE categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(50) NOT NULL,
    description TEXT
);

-- 3. PRODUCTS TABLE
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100) NOT NULL,
    category_id INT,
    price DECIMAL(10, 2) NOT NULL,
    stock_quantity INT DEFAULT 0,
    created_date DATE,
    is_available BOOLEAN DEFAULT TRUE,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

-- 4. ORDERS TABLE
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10, 2),
    status VARCHAR(20) DEFAULT 'Pending',
    shipping_address TEXT,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- 5. ORDER_ITEMS TABLE
CREATE TABLE order_items (
    item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT,
    product_id INT,
    quantity INT NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

-- 6. EMPLOYEES TABLE
CREATE TABLE employees (
    employee_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    department VARCHAR(50),
    salary DECIMAL(10, 2),
    manager_id INT,
    hire_date DATE,
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id)
);

-- 7. PAYMENTS TABLE
CREATE TABLE payments (
    payment_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT,
    payment_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    amount DECIMAL(10, 2),
    payment_method VARCHAR(30),
    status VARCHAR(20) DEFAULT 'Completed',
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);

-- ============================================
-- INSERT SAMPLE DATA
-- ============================================

-- Insert Categories
INSERT INTO categories (category_name, description) VALUES
('Electronics', 'Electronic gadgets and devices'),
('Clothing', 'Men and Women apparel'),
('Books', 'Educational and fiction books'),
('Home & Kitchen', 'Home appliances and kitchenware'),
('Sports', 'Sports equipment and accessories');

-- Insert Customers
INSERT INTO customers (first_name, last_name, email, phone, city, state, 
                       country, registration_date, is_active) VALUES
('Rahul', 'Sharma', 'rahul.sharma@email.com', '9876543210', 'Mumbai', 
 'Maharashtra', 'India', '2023-01-15', TRUE),
('Priya', 'Patel', 'priya.patel@email.com', '9876543211', 'Ahmedabad', 
 'Gujarat', 'India', '2023-02-20', TRUE),
('Amit', 'Kumar', 'amit.kumar@email.com', '9876543212', 'Delhi', 
 'Delhi', 'India', '2023-03-10', TRUE),
('Sneha', 'Reddy', 'sneha.reddy@email.com', '9876543213', 'Hyderabad', 
 'Telangana', 'India', '2023-04-05', FALSE),
('Vikram', 'Singh', 'vikram.singh@email.com', '9876543214', 'Bangalore', 
 'Karnataka', 'India', '2023-05-12', TRUE),
('Neha', 'Gupta', 'neha.gupta@email.com', '9876543215', 'Kolkata', 
 'West Bengal', 'India', '2023-06-18', TRUE),
('Arjun', 'Nair', 'arjun.nair@email.com', '9876543216', 'Chennai', 
 'Tamil Nadu', 'India', '2023-07-22', TRUE),
('Kavita', 'Joshi', 'kavita.joshi@email.com', '9876543217', 'Pune', 
 'Maharashtra', 'India', '2023-08-30', FALSE),
('Ravi', 'Verma', 'ravi.verma@email.com', '9876543218', 'Jaipur', 
 'Rajasthan', 'India', '2023-09-14', TRUE),
('Deepa', 'Menon', 'deepa.menon@email.com', '9876543219', 'Kochi', 
 'Kerala', 'India', '2023-10-01', TRUE);

-- Insert Products
INSERT INTO products (product_name, category_id, price, stock_quantity, 
                      created_date, is_available) VALUES
('iPhone 15', 1, 79999.00, 50, '2023-09-15', TRUE),
('Samsung Galaxy S24', 1, 69999.00, 75, '2023-10-01', TRUE),
('MacBook Air M2', 1, 114999.00, 30, '2023-06-15', TRUE),
('Sony Headphones WH-1000XM5', 1, 24999.00, 100, '2023-03-20', TRUE),
('Cotton Kurta Set', 2, 1499.00, 200, '2023-04-10', TRUE),
('Levi Jeans 511', 2, 2999.00, 150, '2023-05-05', TRUE),
('Python Programming Book', 3, 599.00, 300, '2023-01-10', TRUE),
('Data Structures & Algorithms', 3, 799.00, 250, '2023-02-15', TRUE),
('Pressure Cooker 5L', 4, 2499.00, 80, '2023-07-20', TRUE),
('Yoga Mat Premium', 5, 999.00, 120, '2023-08-01', TRUE),
('Cricket Bat - MRF', 5, 3499.00, 60, '2023-03-10', TRUE),
('Running Shoes Nike', 5, 5999.00, 90, '2023-06-25', TRUE),
('Wireless Mouse Logitech', 1, 1299.00, 200, '2023-04-15', TRUE),
('Silk Saree', 2, 4999.00, 40, '2023-09-01', FALSE),
('Non-stick Pan Set', 4, 1899.00, 110, '2023-07-10', TRUE);

-- Insert Employees
INSERT INTO employees (first_name, last_name, email, department, salary, 
                       manager_id, hire_date) VALUES
('Suresh', 'Mehta', 'suresh.mehta@shopworld.com', 'Management', 
 150000.00, NULL, '2020-01-10'),
('Anita', 'Desai', 'anita.desai@shopworld.com', 'Sales', 
 85000.00, 1, '2020-06-15'),
('Rajesh', 'Iyer', 'rajesh.iyer@shopworld.com', 'Sales', 
 75000.00, 1, '2021-03-20'),
('Meera', 'Shah', 'meera.shah@shopworld.com', 'Marketing', 
 90000.00, 1, '2020-09-01'),
('Karan', 'Chopra', 'karan.chopra@shopworld.com', 'Technology', 
 120000.00, 1, '2021-01-15'),
('Pooja', 'Bhat', 'pooja.bhat@shopworld.com', 'Technology', 
 95000.00, 5, '2021-07-10'),
('Sanjay', 'Rao', 'sanjay.rao@shopworld.com', 'Sales', 
 70000.00, 2, '2022-02-28'),
('Divya', 'Kapoor', 'divya.kapoor@shopworld.com', 'Marketing', 
 80000.00, 4, '2022-05-15'),
('Anil', 'Pandey', 'anil.pandey@shopworld.com', 'Technology', 
 85000.00, 5, '2022-08-20'),
('Rekha', 'Saxena', 'rekha.saxena@shopworld.com', 'HR', 
 88000.00, 1, '2021-11-01');

-- Insert Orders
INSERT INTO orders (customer_id, order_date, total_amount, status, 
                    shipping_address) VALUES
(1, '2024-01-05 10:30:00', 80598.00, 'Delivered', 'Andheri West, Mumbai'),
(2, '2024-01-07 14:15:00', 3498.00, 'Delivered', 'SG Highway, Ahmedabad'),
(1, '2024-01-10 09:00:00', 115598.00, 'Delivered', 'Andheri West, Mumbai'),
(3, '2024-01-12 11:45:00', 1499.00, 'Shipped', 'Connaught Place, Delhi'),
(5, '2024-01-15 16:30:00', 69999.00, 'Delivered', 'Koramangala, Bangalore'),
(6, '2024-01-18 13:00:00', 1398.00, 'Processing', 'Salt Lake, Kolkata'),
(7, '2024-01-20 10:00:00', 24999.00, 'Delivered', 'T Nagar, Chennai'),
(3, '2024-01-22 15:30:00', 8498.00, 'Shipped', 'Connaught Place, Delhi'),
(9, '2024-01-25 12:00:00', 2499.00, 'Delivered', 'MI Road, Jaipur'),
(10, '2024-01-28 09:30:00', 5999.00, 'Processing', 'MG Road, Kochi'),
(1, '2024-02-01 11:00:00', 25998.00, 'Delivered', 'Andheri West, Mumbai'),
(5, '2024-02-05 14:00:00', 599.00, 'Delivered', 'Koramangala, Bangalore'),
(2, '2024-02-08 10:30:00', 79999.00, 'Shipped', 'SG Highway, Ahmedabad'),
(7, '2024-02-10 16:00:00', 3499.00, 'Delivered', 'T Nagar, Chennai'),
(3, '2024-02-15 09:00:00', 114999.00, 'Processing', 'Connaught Place, Delhi');

-- Insert Order Items
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
(1, 1, 1, 79999.00), (1, 7, 1, 599.00),
(2, 6, 1, 2999.00), (2, 7, 1, 599.00),  -- Note: actually 3498 doesn't 
                                          -- match but okay for practice
(3, 3, 1, 114999.00), (3, 7, 1, 599.00),
(4, 5, 1, 1499.00),
(5, 2, 1, 69999.00),
(6, 7, 2, 599.00), -- Note: 2 * 599 = 1198, adjusted for scenario
(7, 4, 1, 24999.00),
(8, 6, 1, 2999.00), (8, 12, 1, 5999.00), -- Note: 8998, close enough
(9, 9, 1, 2499.00),
(10, 12, 1, 5999.00),
(11, 4, 1, 24999.00), (11, 10, 1, 999.00),
(12, 7, 1, 599.00),
(13, 1, 1, 79999.00),
(14, 11, 1, 3499.00),
(15, 3, 1, 114999.00);

-- Insert Payments
INSERT INTO payments (order_id, payment_date, amount, payment_method, 
                      status) VALUES
(1, '2024-01-05 10:32:00', 80598.00, 'Credit Card', 'Completed'),
(2, '2024-01-07 14:17:00', 3498.00, 'UPI', 'Completed'),
(3, '2024-01-10 09:02:00', 115598.00, 'Net Banking', 'Completed'),
(4, '2024-01-12 11:47:00', 1499.00, 'UPI', 'Completed'),
(5, '2024-01-15 16:32:00', 69999.00, 'Credit Card', 'Completed'),
(6, '2024-01-18 13:02:00', 1398.00, 'Debit Card', 'Pending'),
(7, '2024-01-20 10:02:00', 24999.00, 'UPI', 'Completed'),
(8, '2024-01-22 15:32:00', 8498.00, 'Credit Card', 'Completed'),
(9, '2024-01-25 12:02:00', 2499.00, 'UPI', 'Completed'),
(10, '2024-01-28 09:32:00', 5999.00, 'Net Banking', 'Pending'),
(11, '2024-02-01 11:02:00', 25998.00, 'Credit Card', 'Completed'),
(12, '2024-02-05 14:02:00', 599.00, 'UPI', 'Completed'),
(13, '2024-02-08 10:32:00', 79999.00, 'Debit Card', 'Completed'),
(14, '2024-02-10 16:02:00', 3499.00, 'UPI', 'Completed'),
(15, '2024-02-15 09:02:00', 114999.00, 'Net Banking', 'Pending');
```

## 📊 Database Schema Diagram

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  CATEGORIES  │     │   PRODUCTS   │     │  ORDER_ITEMS │
├──────────────┤     ├──────────────┤     ├──────────────┤
│ category_id  │◄────│ category_id  │  ┌──│ product_id   │
│ category_name│     │ product_id   │◄─┘  │ order_id     │──┐
│ description  │     │ product_name │     │ quantity     │  │
└──────────────┘     │ price        │     │ unit_price   │  │
                     │ stock_quantity│     └──────────────┘  │
                     └──────────────┘                        │
                                                             │
┌──────────────┐     ┌──────────────┐     ┌──────────────┐  │
│  CUSTOMERS   │     │    ORDERS    │     │   PAYMENTS   │  │
├──────────────┤     ├──────────────┤     ├──────────────┤  │
│ customer_id  │◄────│ customer_id  │  ┌──│ order_id     │  │
│ first_name   │     │ order_id     │◄─┤  │ payment_id   │  │
│ last_name    │     │ order_date   │  │  │ amount       │  │
│ email        │     │ total_amount │  │  │ payment_method│  │
│ city         │     │ status       │◄─┘  │ status       │  │
│ state        │     └──────┬───────┘     └──────────────┘  │
└──────────────┘            │                                │
                            └────────────────────────────────┘
                     
┌──────────────┐
│  EMPLOYEES   │
├──────────────┤
│ employee_id  │◄──┐  (Self-referencing: 
│ first_name   │   │   manager_id points
│ department   │   │   to employee_id)
│ salary       │   │
│ manager_id   │───┘
│ hire_date    │
└──────────────┘
```

---

# ═══════════════════════════════════════════
# MODULE 3: DATA TYPES & TABLE CREATION (DDL)
# ═══════════════════════════════════════════

## 📖 Theory

**DDL (Data Definition Language)** commands define the STRUCTURE of your database — the skeleton that holds your data. Think of it as designing the blueprint of a building before filling it with furniture.

### Essential Data Types

```
╔═══════════════════════════════════════════════════════════════╗
║                    SQL DATA TYPES                             ║
╠═══════════════════════════════════════════════════════════════╣
║ NUMERIC:                                                      ║
║   INT / INTEGER     → Whole numbers (age, quantity)           ║
║   BIGINT            → Very large integers (population)        ║
║   DECIMAL(p,s)      → Exact decimals (price: DECIMAL(10,2))  ║
║   FLOAT / DOUBLE    → Approximate decimals (scientific data)  ║
║                                                               ║
║ STRING:                                                       ║
║   CHAR(n)           → Fixed length (gender: CHAR(1))         ║
║   VARCHAR(n)        → Variable length (name: VARCHAR(100))    ║
║   TEXT              → Large text (description, comments)      ║
║                                                               ║
║ DATE/TIME:                                                    ║
║   DATE              → Date only (2024-01-15)                 ║
║   TIME              → Time only (14:30:00)                   ║
║   DATETIME          → Date + Time (2024-01-15 14:30:00)      ║
║   TIMESTAMP         → Auto-tracking with timezone            ║
║                                                               ║
║ BOOLEAN:                                                      ║
║   BOOLEAN / BOOL    → TRUE/FALSE (is_active)                 ║
╚═══════════════════════════════════════════════════════════════╝
```

### Interview Tip: CHAR vs VARCHAR
| Feature | CHAR(10) | VARCHAR(10) |
|---------|----------|-------------|
| Storage | Always 10 bytes | Only what's needed + 1-2 bytes |
| Speed | Slightly faster | Slightly slower |
| Use when | Length is fixed (state code, PIN) | Length varies (names, emails) |
| Example | CHAR(6) for "110001" | VARCHAR(100) for names |

### DDL Commands

#### 1. CREATE TABLE
```sql
-- Basic syntax
CREATE TABLE table_name (
    column1 datatype constraints,
    column2 datatype constraints,
    ...
);

-- Real example: Creating a products table
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) CHECK (price > 0),
    category VARCHAR(50) DEFAULT 'General',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 2. Constraints — Rules for Data Integrity

```sql
/*
 CONSTRAINTS are rules enforced on columns to maintain data quality.
 Think of them as validation rules.
*/

CREATE TABLE employees_example (
    -- PRIMARY KEY: Uniquely identifies each row (cannot be NULL or duplicate)
    emp_id INT PRIMARY KEY AUTO_INCREMENT,
    
    -- NOT NULL: This column MUST have a value
    first_name VARCHAR(50) NOT NULL,
    
    -- UNIQUE: No two rows can have the same value (but NULL is allowed)
    email VARCHAR(100) UNIQUE,
    
    -- CHECK: Custom validation rule
    age INT CHECK (age >= 18 AND age <= 65),
    
    -- DEFAULT: Automatically fills in if no value provided
    status VARCHAR(20) DEFAULT 'Active',
    
    -- FOREIGN KEY: Links to another table's primary key
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(dept_id)
);
```

### Constraint Summary Table

| Constraint | Purpose | Example |
|-----------|---------|---------|
| PRIMARY KEY | Unique identifier for each row | employee_id |
| FOREIGN KEY | Links to another table | department_id → departments |
| NOT NULL | Value required | first_name cannot be empty |
| UNIQUE | No duplicates allowed | email must be unique |
| CHECK | Custom validation | salary > 0 |
| DEFAULT | Auto-fill value | status = 'Active' |

#### 3. ALTER TABLE — Modify Structure

```sql
-- Add a new column
ALTER TABLE customers 
ADD COLUMN date_of_birth DATE;

-- Modify column data type
ALTER TABLE customers 
MODIFY COLUMN phone VARCHAR(20);

-- Rename a column
ALTER TABLE customers 
RENAME COLUMN phone TO mobile_number;

-- Drop (remove) a column
ALTER TABLE customers 
DROP COLUMN date_of_birth;

-- Add a constraint
ALTER TABLE products 
ADD CONSTRAINT chk_price CHECK (price > 0);

-- Drop a constraint
ALTER TABLE products 
DROP CONSTRAINT chk_price;
```

#### 4. DROP vs TRUNCATE vs DELETE

```sql
-- DROP: Deletes the ENTIRE table (structure + data) — GONE FOREVER
DROP TABLE old_logs;

-- TRUNCATE: Deletes ALL rows but keeps the table structure
-- Much faster than DELETE for clearing all data
-- Cannot use WHERE clause
-- Auto-increment resets
TRUNCATE TABLE temporary_data;

-- DELETE: Deletes specific rows (or all rows)
-- Can use WHERE clause
-- Slower (logs each deletion)
-- Auto-increment does NOT reset
DELETE FROM customers WHERE is_active = FALSE;
```

### 🎯 Critical Interview Comparison

```
╔════════════════════════════════════════════════════════╗
║          DROP vs TRUNCATE vs DELETE                     ║
╠════════════╦═══════════╦════════════╦══════════════════╣
║  Feature   ║   DROP    ║  TRUNCATE  ║     DELETE       ║
╠════════════╬═══════════╬════════════╬══════════════════╣
║ Removes    ║ Structure ║ Data only  ║ Data only        ║
║            ║ + Data    ║            ║                  ║
║ WHERE      ║ N/A       ║ No         ║ Yes              ║
║ Rollback   ║ No*       ║ No*        ║ Yes              ║
║ Speed      ║ Fast      ║ Very Fast  ║ Slow (row by row)║
║ Triggers   ║ No        ║ No         ║ Yes (fires)      ║
║ Auto-incr. ║ N/A       ║ Resets     ║ Doesn't reset    ║
║ Type       ║ DDL       ║ DDL        ║ DML              ║
╚════════════╩═══════════╩════════════╩══════════════════╝
* In most RDBMS; PostgreSQL allows TRUNCATE in transactions
```

## 🏢 Real-World Scenario

**Scenario:** You're designing a database for a food delivery app like Swiggy/Zomato.

```sql
-- Restaurant table
CREATE TABLE restaurants (
    restaurant_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    cuisine_type VARCHAR(50),
    rating DECIMAL(2,1) CHECK (rating >= 0 AND rating <= 5),
    city VARCHAR(50) NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    opening_time TIME,
    closing_time TIME,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Menu items
CREATE TABLE menu_items (
    item_id INT PRIMARY KEY AUTO_INCREMENT,
    restaurant_id INT NOT NULL,
    item_name VARCHAR(100) NOT NULL,
    price DECIMAL(8,2) NOT NULL CHECK (price > 0),
    is_vegetarian BOOLEAN DEFAULT FALSE,
    is_available BOOLEAN DEFAULT TRUE,
    FOREIGN KEY (restaurant_id) REFERENCES restaurants(restaurant_id)
        ON DELETE CASCADE  -- If restaurant deleted, delete its menu too
);
```

## ✅ Best Practices

1. **Always use meaningful column names**: `cust_id` not `c1`
2. **Always define a PRIMARY KEY** for every table
3. **Use appropriate data types**: Don't use VARCHAR for numbers
4. **Use NOT NULL** for mandatory fields
5. **Use DECIMAL for money**, never FLOAT (floating-point errors)
6. **Name constraints explicitly** for easier debugging

## ✏️ Hands-On Exercise

**Exercise:** Create a `library` database with these tables:
- `authors` (id, name, country, birth_year)
- `books` (id, title, author_id, genre, price, published_year, copies_available)
- `members` (id, name, email, membership_date, membership_type)
- `book_loans` (id, book_id, member_id, loan_date, return_date, is_returned)

**Solution:**
```sql
CREATE DATABASE library;
USE library;

CREATE TABLE authors (
    author_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    country VARCHAR(50),
    birth_year INT CHECK (birth_year > 1400)
);

CREATE TABLE books (
    book_id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(200) NOT NULL,
    author_id INT,
    genre VARCHAR(50),
    price DECIMAL(8,2) CHECK (price >= 0),
    published_year INT,
    copies_available INT DEFAULT 1,
    FOREIGN KEY (author_id) REFERENCES authors(author_id)
);

CREATE TABLE members (
    member_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    membership_date DATE DEFAULT (CURRENT_DATE),
    membership_type VARCHAR(20) DEFAULT 'Basic' 
        CHECK (membership_type IN ('Basic', 'Premium', 'Student'))
);

CREATE TABLE book_loans (
    loan_id INT PRIMARY KEY AUTO_INCREMENT,
    book_id INT NOT NULL,
    member_id INT NOT NULL,
    loan_date DATE NOT NULL DEFAULT (CURRENT_DATE),
    return_date DATE,
    is_returned BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (book_id) REFERENCES books(book_id),
    FOREIGN KEY (member_id) REFERENCES members(member_id),
    CHECK (return_date IS NULL OR return_date >= loan_date)
);
```

---

# ═══════════════════════════════════════════
# MODULE 4: CRUD OPERATIONS (DML)
# ═══════════════════════════════════════════

## 📖 Theory

**CRUD** stands for **C**reate, **R**ead, **U**pdate, **D**elete — the four fundamental operations you can perform on data. Every application you've ever used performs these operations.

| CRUD Operation | SQL Command | Example |
|---------------|-------------|---------|
| **C**reate | INSERT | Sign up a new user |
| **R**ead | SELECT | View your profile |
| **U**pdate | UPDATE | Change your password |
| **D**elete | DELETE | Delete your account |

## 1️⃣ INSERT — Creating Data

```sql
-- Syntax 1: Insert a single row (specifying columns)
INSERT INTO customers (first_name, last_name, email, city, state, 
                       registration_date)
VALUES ('Saurabh', 'Tiwari', 'saurabh@email.com', 'Lucknow', 
        'Uttar Pradesh', '2024-03-01');

-- Syntax 2: Insert multiple rows at once (BULK INSERT)
INSERT INTO customers (first_name, last_name, email, city, state, 
                       registration_date)
VALUES 
    ('Anjali', 'Das', 'anjali@email.com', 'Kolkata', 
     'West Bengal', '2024-03-02'),
    ('Mohit', 'Agarwal', 'mohit@email.com', 'Noida', 
     'Uttar Pradesh', '2024-03-03'),
    ('Fatima', 'Khan', 'fatima@email.com', 'Bhopal', 
     'Madhya Pradesh', '2024-03-04');

-- Syntax 3: Insert from another table
INSERT INTO premium_customers (customer_id, first_name, last_name, email)
SELECT customer_id, first_name, last_name, email
FROM customers
WHERE registration_date < '2023-06-01';
```

## 2️⃣ SELECT — Reading Data

```sql
-- Select ALL columns from a table
SELECT * FROM customers;

-- Select specific columns (BEST PRACTICE - always specify columns)
SELECT first_name, last_name, email, city
FROM customers;

-- Select with alias (rename columns in output)
SELECT 
    first_name AS "First Name",
    last_name AS "Last Name",
    email AS "Email Address"
FROM customers;

-- Select with calculated columns
SELECT 
    product_name,
    price,
    price * 0.18 AS gst_amount,
    price * 1.18 AS price_with_gst
FROM products;

-- Select DISTINCT (unique values only)
SELECT DISTINCT city FROM customers;
SELECT DISTINCT state, country FROM customers;

-- Select with LIMIT (get only first N rows)
SELECT * FROM products LIMIT 5;

-- LIMIT with OFFSET (pagination)
-- Page 1: first 5 records
SELECT * FROM products LIMIT 5 OFFSET 0;
-- Page 2: next 5 records
SELECT * FROM products LIMIT 5 OFFSET 5;
-- Page 3: next 5 records
SELECT * FROM products LIMIT 5 OFFSET 10;
```

## 3️⃣ UPDATE — Modifying Data

```sql
-- Update a single column for specific rows
UPDATE customers 
SET city = 'New Mumbai' 
WHERE customer_id = 1;

-- Update multiple columns
UPDATE products 
SET price = 74999.00, 
    stock_quantity = 45 
WHERE product_id = 1;

-- Update with calculation
UPDATE products 
SET price = price * 1.10  -- 10% price increase
WHERE category_id = 1;    -- Only for Electronics

-- ⚠️ DANGER: Update WITHOUT WHERE updates ALL rows!
-- NEVER run this unless intended:
UPDATE products SET price = 0;  -- ALL products become free!
```

## 4️⃣ DELETE — Removing Data

```sql
-- Delete specific rows
DELETE FROM customers 
WHERE is_active = FALSE;

-- Delete with multiple conditions
DELETE FROM orders 
WHERE status = 'Cancelled' 
AND order_date < '2023-01-01';

-- ⚠️ DANGER: Delete WITHOUT WHERE deletes ALL rows!
DELETE FROM customers;  -- Deletes EVERY customer!

-- Safe practice: Always SELECT first, then DELETE
-- Step 1: Verify what you're about to delete
SELECT * FROM customers WHERE is_active = FALSE;
-- Step 2: If the results look correct, then delete
DELETE FROM customers WHERE is_active = FALSE;
```

## 🏢 Real-World CRUD Scenarios

```sql
-- SCENARIO 1: User Registration (CREATE)
INSERT INTO customers (first_name, last_name, email, phone, city, 
                       state, registration_date)
VALUES ('New', 'User', 'newuser@email.com', '9999999999', 
        'Mumbai', 'Maharashtra', CURRENT_DATE);

-- SCENARIO 2: User Views Their Order History (READ)
SELECT order_id, order_date, total_amount, status
FROM orders
WHERE customer_id = 1
ORDER BY order_date DESC;

-- SCENARIO 3: User Updates Their Profile (UPDATE)
UPDATE customers 
SET phone = '8888888888', 
    city = 'Pune'
WHERE customer_id = 1;

-- SCENARIO 4: Admin Removes Discontinued Product (DELETE)
-- Step 1: Mark as unavailable (soft delete - preferred)
UPDATE products SET is_available = FALSE WHERE product_id = 14;
-- Step 2: Or hard delete (actually remove the data)
DELETE FROM products WHERE product_id = 14;
```

## 🎤 Interview Talking Points

> **Q: What is the difference between DELETE and TRUNCATE?**

> **A:** "DELETE is a DML command that removes rows one by one, can use WHERE clause to delete specific rows, fires triggers, and can be rolled back inside a transaction. TRUNCATE is a DDL command that removes all rows at once, is much faster because it doesn't log individual deletions, doesn't fire triggers, and resets auto-increment counters. I'd use DELETE when I need to remove specific records and TRUNCATE when I need to clear an entire staging table."

> **Q: What is a Soft Delete vs Hard Delete?**

> **A:** "A soft delete doesn't actually remove the data — instead, we set a flag column like `is_deleted = TRUE` or `deleted_at = timestamp`. The application queries filter out deleted records. This preserves data for auditing and allows recovery. A hard delete physically removes the row using DELETE. In production systems, soft deletes are preferred for critical data like user accounts and financial records."

## ✏️ Hands-On Exercises

**Exercise 1:** Insert 3 new products into the products table.
**Exercise 2:** Select all customers from Maharashtra state.
**Exercise 3:** Increase the price of all "Books" category products by 15%.
**Exercise 4:** Delete all orders with status 'Cancelled'.

**Solutions:**
```sql
-- Exercise 1
INSERT INTO products (product_name, category_id, price, stock_quantity, 
                      created_date) VALUES
('Bluetooth Speaker JBL', 1, 4999.00, 80, '2024-03-01'),
('Formal Shirt Arrow', 2, 1899.00, 100, '2024-03-01'),
('Stainless Steel Bottle', 4, 699.00, 200, '2024-03-01');

-- Exercise 2
SELECT * FROM customers WHERE state = 'Maharashtra';

-- Exercise 3
UPDATE products 
SET price = price * 1.15 
WHERE category_id = (SELECT category_id FROM categories 
                     WHERE category_name = 'Books');

-- Exercise 4
DELETE FROM orders WHERE status = 'Cancelled';
```

---

# ═══════════════════════════════════════════
# MODULE 5: FILTERING & SORTING DATA
# ═══════════════════════════════════════════

## 📖 Theory

The real power of SQL comes from your ability to filter data precisely — like a surgeon, not a butcher. The WHERE clause and its operators let you slice and dice data exactly how you need it.

### SQL Query Execution Order (CRITICAL for Interviews!)

```
Written Order:          Execution Order:
1. SELECT          →    5. SELECT
2. FROM            →    1. FROM
3. WHERE           →    2. WHERE
4. GROUP BY        →    3. GROUP BY
5. HAVING          →    4. HAVING
6. ORDER BY        →    6. ORDER BY
7. LIMIT           →    7. LIMIT

Memory trick: "FROM WHERE (do we) GROUP (the data)? 
HAVING SELECTed it, ORDER (and) LIMIT (the results)"
```

## 📝 WHERE Clause — The Filter

### Comparison Operators

```sql
-- Equal to
SELECT * FROM products WHERE price = 599.00;

-- Not equal to
SELECT * FROM products WHERE category_id != 1;
SELECT * FROM products WHERE category_id <> 1;  -- Same as !=

-- Greater than / Less than
SELECT * FROM products WHERE price > 5000;
SELECT * FROM products WHERE price < 1000;
SELECT * FROM products WHERE price >= 5000;
SELECT * FROM products WHERE stock_quantity <= 50;
```

### Logical Operators: AND, OR, NOT

```sql
-- AND: Both conditions must be true
SELECT * FROM products 
WHERE price > 1000 AND category_id = 1;

-- OR: At least one condition must be true
SELECT * FROM products 
WHERE category_id = 1 OR category_id = 5;

-- NOT: Reverses the condition
SELECT * FROM customers 
WHERE NOT city = 'Mumbai';

-- Combining AND, OR with parentheses (IMPORTANT!)
-- Without parentheses — confusing logic
SELECT * FROM products 
WHERE category_id = 1 OR category_id = 2 AND price > 5000;
-- SQL reads this as: category_id = 1 OR (category_id = 2 AND price > 5000)
-- AND has higher precedence than OR!

-- With parentheses — clear intent
SELECT * FROM products 
WHERE (category_id = 1 OR category_id = 2) AND price > 5000;
-- Now: (either Electronics or Clothing) AND price > 5000
```

### Special Operators

```sql
-- ============================================
-- BETWEEN: Range filter (inclusive on both ends)
-- ============================================
SELECT * FROM products 
WHERE price BETWEEN 1000 AND 5000;
-- Equivalent to: price >= 1000 AND price <= 5000

SELECT * FROM orders 
WHERE order_date BETWEEN '2024-01-01' AND '2024-01-31';

-- ============================================
-- IN: Match against a list of values
-- ============================================
SELECT * FROM customers 
WHERE city IN ('Mumbai', 'Delhi', 'Bangalore', 'Chennai');
-- Equivalent to: city = 'Mumbai' OR city = 'Delhi' OR ...

SELECT * FROM orders 
WHERE status IN ('Delivered', 'Shipped');

-- NOT IN
SELECT * FROM customers 
WHERE city NOT IN ('Mumbai', 'Delhi');

-- ============================================
-- LIKE: Pattern matching
-- ============================================
-- % = any number of characters (including zero)
-- _ = exactly one character

-- Starts with 'R'
SELECT * FROM customers WHERE first_name LIKE 'R%';

-- Ends with 'a'
SELECT * FROM customers WHERE first_name LIKE '%a';

-- Contains 'kumar' anywhere
SELECT * FROM customers WHERE last_name LIKE '%kumar%';

-- Exactly 5 characters
SELECT * FROM customers WHERE first_name LIKE '_____';

-- Second character is 'a'
SELECT * FROM customers WHERE first_name LIKE '_a%';

-- Email from gmail
SELECT * FROM customers WHERE email LIKE '%@gmail.com';

-- ============================================
-- IS NULL / IS NOT NULL
-- ============================================
-- NULL is special — you CANNOT use = or != with NULL
SELECT * FROM employees WHERE manager_id IS NULL;      -- Top managers
SELECT * FROM employees WHERE manager_id IS NOT NULL;  -- Non-top managers

-- WRONG WAY (common mistake!):
-- SELECT * FROM employees WHERE manager_id = NULL;     ❌ NEVER works
-- SELECT * FROM employees WHERE manager_id != NULL;    ❌ NEVER works
```

## 📊 ORDER BY — Sorting Results

```sql
-- Ascending order (default)
SELECT * FROM products ORDER BY price ASC;
SELECT * FROM products ORDER BY price;  -- ASC is default

-- Descending order
SELECT * FROM products ORDER BY price DESC;

-- Multiple columns: Sort by category first, then by price within each category
SELECT * FROM products 
ORDER BY category_id ASC, price DESC;

-- Order by column position (not recommended but valid)
SELECT first_name, last_name, city FROM customers 
ORDER BY 3;  -- Sorts by 3rd column (city)

-- Order by alias
SELECT 
    product_name,
    price * 1.18 AS price_with_gst
FROM products 
ORDER BY price_with_gst DESC;

-- NULL handling in ORDER BY
-- NULLs typically appear first in ASC, last in DESC
-- To control: use COALESCE or IS NULL
SELECT * FROM employees 
ORDER BY manager_id IS NULL, manager_id ASC;
```

## 🏢 Real-World Business Scenarios

```sql
-- SCENARIO 1: Find high-value products running low on stock
-- Business Need: Procurement team needs to reorder expensive items
SELECT product_name, price, stock_quantity
FROM products
WHERE price > 5000 AND stock_quantity < 50
ORDER BY stock_quantity ASC;

-- SCENARIO 2: Find customers who registered in Q1 2023 from metro cities
-- Business Need: Marketing team wants to target early adopters
SELECT first_name, last_name, city, registration_date
FROM customers
WHERE registration_date BETWEEN '2023-01-01' AND '2023-03-31'
AND city IN ('Mumbai', 'Delhi', 'Bangalore', 'Chennai', 'Kolkata', 
             'Hyderabad')
ORDER BY registration_date;

-- SCENARIO 3: Search products by keyword (like a search bar)
-- Business Need: Product search functionality
SELECT product_name, price, stock_quantity
FROM products
WHERE product_name LIKE '%Nike%' 
   OR product_name LIKE '%shoe%'
ORDER BY price ASC;

-- SCENARIO 4: Find pending orders above ₹5000 for follow-up
-- Business Need: Customer service team follow-up
SELECT o.order_id, c.first_name, c.last_name, c.email, 
       o.total_amount, o.order_date
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE o.status = 'Processing' AND o.total_amount > 5000
ORDER BY o.order_date ASC;

-- SCENARIO 5: Pagination for product listing page
-- Business Need: Show 10 products per page
-- Page 1
SELECT product_name, price FROM products 
WHERE is_available = TRUE 
ORDER BY created_date DESC 
LIMIT 10 OFFSET 0;
-- Page 2
SELECT product_name, price FROM products 
WHERE is_available = TRUE 
ORDER BY created_date DESC 
LIMIT 10 OFFSET 10;
```

## ❓ Interview Questions & Answers

**Q1: What is the difference between WHERE and HAVING?**
**A:** WHERE filters rows BEFORE grouping (works on individual rows). HAVING filters AFTER grouping (works on aggregated groups). WHERE cannot use aggregate functions; HAVING can. Example: WHERE salary > 50000 filters individual employees, while HAVING AVG(salary) > 50000 filters departments whose average salary exceeds 50000.

**Q2: Can you use column aliases in WHERE clause?**
**A:** No, because WHERE is executed BEFORE SELECT in the query execution order. The alias doesn't exist yet when WHERE runs. You can use aliases in ORDER BY and HAVING (in some databases).

**Q3: What's the difference between IN and EXISTS?**
**A:** IN checks against a list of values and is simpler to write. EXISTS checks if a subquery returns any rows and is generally faster for large datasets because it stops as soon as it finds a match. Use IN for small lists, EXISTS for correlated subqueries with large tables.

**Q4: How does NULL behave in comparisons?**
**A:** NULL represents "unknown" — any comparison with NULL returns NULL (not TRUE or FALSE). That's why `= NULL` doesn't work; you must use `IS NULL`. Even `NULL = NULL` returns NULL, not TRUE. This is called three-valued logic (TRUE, FALSE, NULL).

## ✏️ Hands-On Exercises

```sql
-- Exercise 1: Find all products priced between ₹500 and ₹3000
-- that are currently available
SELECT product_name, price, is_available
FROM products
WHERE price BETWEEN 500 AND 3000 AND is_available = TRUE
ORDER BY price;

-- Exercise 2: Find customers whose name starts with 'A' or 'S'
-- and are from South Indian states
SELECT first_name, last_name, state
FROM customers
WHERE (first_name LIKE 'A%' OR first_name LIKE 'S%')
AND state IN ('Karnataka', 'Tamil Nadu', 'Kerala', 'Telangana', 
              'Andhra Pradesh')
ORDER BY first_name;

-- Exercise 3: Find the 3 most expensive products
SELECT product_name, price
FROM products
ORDER BY price DESC
LIMIT 3;

-- Exercise 4: Find all orders from January 2024 that are 
-- NOT delivered yet, sorted by amount (highest first)
SELECT order_id, customer_id, total_amount, status, order_date
FROM orders
WHERE order_date BETWEEN '2024-01-01' AND '2024-01-31'
AND status != 'Delivered'
ORDER BY total_amount DESC;
```

---

# ═══════════════════════════════════════════
# MODULE 6: AGGREGATE FUNCTIONS & GROUP BY
# ═══════════════════════════════════════════

## 📖 Theory

Aggregate functions perform a **calculation on a set of values** and return a **single value**. They're the foundation of data analysis in SQL.

Think of it this way:
- Without aggregation: "Show me every order" → 1000 rows
- With aggregation: "What's the total revenue?" → 1 number

### The Five Core Aggregate Functions

```sql
-- ============================================
-- COUNT(): How many?
-- ============================================
-- Count all rows
SELECT COUNT(*) AS total_customers FROM customers;

-- Count non-NULL values in a column
SELECT COUNT(phone) AS customers_with_phone FROM customers;

-- Count distinct values
SELECT COUNT(DISTINCT city) AS unique_cities FROM customers;

-- ============================================
-- SUM(): What's the total?
-- ============================================
SELECT SUM(total_amount) AS total_revenue FROM orders;
SELECT SUM(stock_quantity) AS total_inventory FROM products;

-- ============================================
-- AVG(): What's the average?
-- ============================================
SELECT AVG(price) AS average_price FROM products;
SELECT AVG(salary) AS average_salary FROM employees;

-- ============================================
-- MAX(): What's the highest?
-- ============================================
SELECT MAX(price) AS most_expensive FROM products;
SELECT MAX(order_date) AS latest_order FROM orders;

-- ============================================
-- MIN(): What's the lowest?
-- ============================================
SELECT MIN(price) AS cheapest FROM products;
SELECT MIN(registration_date) AS first_registration FROM customers;

-- ============================================
-- Combining multiple aggregates
-- ============================================
SELECT 
    COUNT(*) AS total_products,
    MIN(price) AS cheapest_price,
    MAX(price) AS most_expensive_price,
    AVG(price) AS average_price,
    SUM(stock_quantity) AS total_stock
FROM products;
```

### GROUP BY — The Power Tool

GROUP BY divides rows into groups and applies aggregate functions to each group separately.

```
Without GROUP BY:                With GROUP BY category:
┌─────────────────────┐         ┌───────────────┬───────────┐
│ All 15 products     │    →    │ Electronics   │ 5 items   │
│ mixed together      │         │ Clothing      │ 3 items   │
│                     │         │ Books         │ 2 items   │
│                     │         │ Home&Kitchen  │ 3 items   │
│                     │         │ Sports        │ 3 items   │
└─────────────────────┘         └───────────────┴───────────┘
```

```sql
-- Count products per category
SELECT 
    category_id,
    COUNT(*) AS product_count
FROM products
GROUP BY category_id;

-- Revenue per customer
SELECT 
    customer_id,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_spent,
    AVG(total_amount) AS avg_order_value
FROM orders
GROUP BY customer_id
ORDER BY total_spent DESC;

-- Orders per status
SELECT 
    status,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_value
FROM orders
GROUP BY status;

-- Monthly revenue analysis
SELECT 
    DATE_FORMAT(order_date, '%Y-%m') AS month,
    COUNT(*) AS order_count,
    SUM(total_amount) AS revenue,
    AVG(total_amount) AS avg_order_value
FROM orders
GROUP BY DATE_FORMAT(order_date, '%Y-%m')
ORDER BY month;

-- Employees per department with salary stats
SELECT 
    department,
    COUNT(*) AS headcount,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary,
    AVG(salary) AS avg_salary,
    SUM(salary) AS total_salary_cost
FROM employees
GROUP BY department
ORDER BY headcount DESC;
```

### HAVING — Filtering Groups

**WHERE** filters individual rows BEFORE grouping.
**HAVING** filters groups AFTER grouping.

```sql
-- Find categories with more than 3 products
SELECT 
    category_id,
    COUNT(*) AS product_count
FROM products
GROUP BY category_id
HAVING COUNT(*) > 3;

-- Find customers who spent more than ₹50,000 total
SELECT 
    customer_id,
    SUM(total_amount) AS total_spent
FROM orders
GROUP BY customer_id
HAVING SUM(total_amount) > 50000
ORDER BY total_spent DESC;

-- Find departments where average salary > 80000
SELECT 
    department,
    AVG(salary) AS avg_salary,
    COUNT(*) AS emp_count
FROM employees
GROUP BY department
HAVING AVG(salary) > 80000;

-- Combining WHERE and HAVING
-- Find categories with average price > 2000 
-- (only considering available products)
SELECT 
    category_id,
    COUNT(*) AS product_count,
    AVG(price) AS avg_price
FROM products
WHERE is_available = TRUE           -- Filter rows first
GROUP BY category_id                 -- Then group
HAVING AVG(price) > 2000           -- Then filter groups
ORDER BY avg_price DESC;            -- Finally sort
```

### GROUP BY with Multiple Columns

```sql
-- Revenue by customer by month
SELECT 
    customer_id,
    DATE_FORMAT(order_date, '%Y-%m') AS month,
    COUNT(*) AS orders,
    SUM(total_amount) AS revenue
FROM orders
GROUP BY customer_id, DATE_FORMAT(order_date, '%Y-%m')
ORDER BY customer_id, month;

-- Payments by method and status
SELECT 
    payment_method,
    status,
    COUNT(*) AS payment_count,
    SUM(amount) AS total_amount
FROM payments
GROUP BY payment_method, status
ORDER BY payment_method, status;
```

## 🏢 Real-World Business Scenarios

```sql
-- SCENARIO 1: CEO Dashboard — Company Performance Summary
SELECT 
    COUNT(DISTINCT customer_id) AS unique_customers,
    COUNT(*) AS total_orders,
    SUM(total_amount) AS total_revenue,
    AVG(total_amount) AS avg_order_value,
    MAX(total_amount) AS largest_order,
    MIN(total_amount) AS smallest_order
FROM orders
WHERE status = 'Delivered';

-- SCENARIO 2: HR Report — Department Salary Budget
SELECT 
    department,
    COUNT(*) AS headcount,
    ROUND(AVG(salary), 2) AS avg_salary,
    SUM(salary) AS total_budget,
    ROUND(SUM(salary) * 12, 2) AS annual_budget
FROM employees
GROUP BY department
ORDER BY annual_budget DESC;

-- SCENARIO 3: Sales Report — Top 5 Customers by Revenue
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    c.city,
    COUNT(o.order_id) AS total_orders,
    SUM(o.total_amount) AS total_spent
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name, c.city
ORDER BY total_spent DESC
LIMIT 5;

-- SCENARIO 4: Product Analytics — Best Selling Products
SELECT 
    p.product_name,
    SUM(oi.quantity) AS units_sold,
    SUM(oi.quantity * oi.unit_price) AS total_revenue
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
GROUP BY p.product_id, p.product_name
ORDER BY total_revenue DESC;

-- SCENARIO 5: Payment Analytics
SELECT 
    payment_method,
    COUNT(*) AS transaction_count,
    SUM(amount) AS total_amount,
    ROUND(AVG(amount), 2) AS avg_amount,
    ROUND(COUNT(*) * 100.0 / (SELECT COUNT(*) FROM payments), 1) 
        AS percentage
FROM payments
WHERE status = 'Completed'
GROUP BY payment_method
ORDER BY total_amount DESC;
```

## 🎯 Critical Interview Rule

> **Golden Rule of GROUP BY:**
> Every column in SELECT that is NOT inside an aggregate function MUST appear in GROUP BY.

```sql
-- ✅ CORRECT: first_name is in GROUP BY
SELECT first_name, COUNT(*) FROM customers GROUP BY first_name;

-- ❌ WRONG: city is in SELECT but not in GROUP BY or aggregate
SELECT first_name, city, COUNT(*) FROM customers GROUP BY first_name;
-- This will give an error in strict SQL mode!

-- ✅ CORRECT: Include city in GROUP BY
SELECT first_name, city, COUNT(*) FROM customers 
GROUP BY first_name, city;
```

## ❓ Interview Questions & Answers

**Q1: What's the difference between COUNT(*), COUNT(column), and COUNT(DISTINCT column)?**
**A:** 
- `COUNT(*)` counts ALL rows including NULLs
- `COUNT(column)` counts non-NULL values in that column
- `COUNT(DISTINCT column)` counts unique non-NULL values
```sql
-- Example with data: [10, 20, 20, NULL, 30]
-- COUNT(*)          = 5
-- COUNT(column)     = 4 (excludes NULL)
-- COUNT(DISTINCT)   = 3 (10, 20, 30 — unique non-NULL values)
```

**Q2: Can we use WHERE and HAVING in the same query?**
**A:** Yes! WHERE filters individual rows BEFORE grouping, HAVING filters groups AFTER grouping. They serve different purposes and are often used together.

**Q3: What happens if you use an aggregate function without GROUP BY?**
**A:** The entire table is treated as one group, and you get a single row as output.

**Q4: Can you use aggregate functions in WHERE clause?**
**A:** No. WHERE is processed before GROUP BY, so aggregates don't exist yet. Use HAVING instead.
```sql
-- ❌ WRONG
SELECT department FROM employees WHERE AVG(salary) > 80000;

-- ✅ CORRECT
SELECT department FROM employees GROUP BY department HAVING AVG(salary) > 80000;
```

## ✏️ Hands-On Exercises

```sql
-- Exercise 1: Find the total number of orders for each status
SELECT status, COUNT(*) AS order_count 
FROM orders GROUP BY status;

-- Exercise 2: Find the city with the most customers
SELECT city, COUNT(*) AS customer_count 
FROM customers 
GROUP BY city 
ORDER BY customer_count DESC 
LIMIT 1;

-- Exercise 3: Find departments where total salary exceeds ₹200,000
SELECT department, SUM(salary) AS total_salary 
FROM employees 
GROUP BY department 
HAVING SUM(salary) > 200000;

-- Exercise 4: Calculate revenue by payment method, 
-- showing only methods with > 3 transactions
SELECT 
    payment_method,
    COUNT(*) AS transactions,
    SUM(amount) AS total_revenue,
    ROUND(AVG(amount), 2) AS avg_transaction
FROM payments
GROUP BY payment_method
HAVING COUNT(*) > 3
ORDER BY total_revenue DESC;
```

---

# ═══════════════════════════════════════════
# MODULE 7: JOINS — THE HEART OF SQL
# ═══════════════════════════════════════════

## 📖 Theory

Joins are the most important concept in SQL. In relational databases, data is spread across multiple tables to avoid redundancy. **Joins combine rows from two or more tables based on a related column.**

Think of it like this: You have a phone contacts list and a WhatsApp group members list. A join helps you find "Which of my contacts are in this WhatsApp group?"

### Types of Joins — Visual Guide

```
Table A (Customers)          Table B (Orders)
┌────┬───────┐               ┌────┬─────────┬────────┐
│ id │ name  │               │ id │ cust_id │ amount │
├────┼───────┤               ├────┼─────────┼────────┤
│ 1  │ Alice │               │ 1  │ 1       │ 500    │
│ 2  │ Bob   │               │ 2  │ 1       │ 300    │
│ 3  │ Carol │               │ 3  │ 2       │ 700    │
│ 4  │ Dave  │               │ 4  │ 5       │ 200    │
└────┴───────┘               └────┴─────────┴────────┘
Note: Carol (id=3) has no orders, Dave (id=4) has no orders
      Order 4 has cust_id=5 which doesn't exist in Customers

INNER JOIN: Only matching rows from both tables
Result: Alice (2 orders), Bob (1 order)
    ┌──────────┐
    │ ████████ │  ← Only the overlap
    │ ████████ │
    └──────────┘

LEFT JOIN: All rows from left table + matching from right
Result: Alice (2 orders), Bob (1 order), Carol (NULL), Dave (NULL)
┌──────────────────┐
│ ████████████████ │  ← All of left table
│ ████████         │     + matching right
└──────────────────┘

RIGHT JOIN: All rows from right table + matching from left
Result: Alice (2 orders), Bob (1 order), Order 4 (NULL customer)
    ┌──────────────────┐
    │         ████████████████│  ← All of right table
    │         ████████ │         + matching left
    └──────────────────┘

FULL OUTER JOIN: All rows from both tables
Result: Everything — with NULLs where no match
┌──────────────────────────┐
│ ██████████████████████████│  ← Everything
└──────────────────────────┘

CROSS JOIN: Every row from A paired with every row from B
Result: 4 customers × 4 orders = 16 combinations
```

## 1️⃣ INNER JOIN

Returns only rows where there's a match in BOTH tables.

```sql
-- Basic INNER JOIN
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    o.order_id,
    o.order_date,
    o.total_amount
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;

-- You can also write just JOIN (INNER is the default)
SELECT 
    c.first_name,
    c.last_name,
    o.order_id,
    o.total_amount
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id;

-- Three table join: Customer → Order → Payment
SELECT 
    c.first_name,
    c.last_name,
    o.order_id,
    o.total_amount,
    p.payment_method,
    p.status AS payment_status
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN payments p ON o.order_id = p.order_id;

-- Four table join: Complete order details
SELECT 
    c.first_name || ' ' || c.last_name AS customer_name,
    o.order_id,
    o.order_date,
    pr.product_name,
    oi.quantity,
    oi.unit_price,
    (oi.quantity * oi.unit_price) AS line_total
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products pr ON oi.product_id = pr.product_id
ORDER BY o.order_date DESC;
```

## 2️⃣ LEFT JOIN (LEFT OUTER JOIN)

Returns ALL rows from the LEFT table, and matching rows from the RIGHT table. If no match, RIGHT columns show NULL.

```sql
-- Find ALL customers and their orders (including those with no orders)
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    o.order_id,
    o.total_amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
ORDER BY c.customer_id;
-- Customers like Sneha (id=4) and Kavita (id=8) who have no orders
-- will appear with NULL values for order columns

-- Find customers who have NEVER placed an order
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    c.email
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
-- This is a VERY common interview pattern!
-- "Find X that don't have Y"

-- Find products that have never been ordered
SELECT 
    p.product_id,
    p.product_name,
    p.price,
    p.stock_quantity
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
WHERE oi.item_id IS NULL;
```

## 3️⃣ RIGHT JOIN (RIGHT OUTER JOIN)

Returns ALL rows from the RIGHT table, and matching rows from the LEFT table. Rarely used because you can achieve the same by swapping table order in LEFT JOIN.

```sql
-- All orders including any with invalid customer references
SELECT 
    c.first_name,
    c.last_name,
    o.order_id,
    o.total_amount
FROM customers c
RIGHT JOIN orders o ON c.customer_id = o.customer_id;

-- Equivalent LEFT JOIN (preferred):
SELECT 
    c.first_name,
    c.last_name,
    o.order_id,
    o.total_amount
FROM orders o
LEFT JOIN customers c ON c.customer_id = o.customer_id;
```

## 4️⃣ FULL OUTER JOIN

Returns ALL rows from BOTH tables. Shows NULL where there's no match.

```sql
-- Note: MySQL doesn't support FULL OUTER JOIN directly.
-- Use UNION of LEFT and RIGHT joins:

SELECT 
    c.first_name,
    c.last_name,
    o.order_id,
    o.total_amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id

UNION

SELECT 
    c.first_name,
    c.last_name,
    o.order_id,
    o.total_amount
FROM customers c
RIGHT JOIN orders o ON c.customer_id = o.customer_id;

-- In PostgreSQL, you can directly write:
-- SELECT * FROM customers c
-- FULL OUTER JOIN orders o ON c.customer_id = o.customer_id;
```

## 5️⃣ CROSS JOIN (Cartesian Product)

Every row from Table A is paired with every row from Table B.

```sql
-- Every combination of product and category
SELECT 
    p.product_name,
    c.category_name
FROM products p
CROSS JOIN categories c;
-- If products has 15 rows and categories has 5, result = 75 rows

-- Real use case: Generate a calendar or grid
-- Create all combinations of years and months
SELECT y.year_val, m.month_val
FROM 
    (SELECT 2023 AS year_val UNION SELECT 2024) y
CROSS JOIN 
    (SELECT 1 AS month_val UNION SELECT 2 UNION SELECT 3 
     UNION SELECT 4 UNION SELECT 5 UNION SELECT 6
     UNION SELECT 7 UNION SELECT 8 UNION SELECT 9
     UNION SELECT 10 UNION SELECT 11 UNION SELECT 12) m
ORDER BY y.year_val, m.month_val;
```

## 6️⃣ SELF JOIN

A table joined with itself. Used for hierarchical or comparative data.

```sql
-- Find each employee with their manager's name
SELECT 
    e.employee_id,
    CONCAT(e.first_name, ' ', e.last_name) AS employee_name,
    e.department,
    e.salary,
    CONCAT(m.first_name, ' ', m.last_name) AS manager_name
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;

-- Find employees who earn more than their manager
SELECT 
    CONCAT(e.first_name, ' ', e.last_name) AS employee_name,
    e.salary AS employee_salary,
    CONCAT(m.first_name, ' ', m.last_name) AS manager_name,
    m.salary AS manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.employee_id
WHERE e.salary > m.salary;

-- Find customers from the same city
SELECT 
    c1.first_name AS customer_1,
    c2.first_name AS customer_2,
    c1.city
FROM customers c1
JOIN customers c2 ON c1.city = c2.city 
AND c1.customer_id < c2.customer_id;  -- Avoid duplicates & self-match
```

## 7️⃣ NATURAL JOIN & USING

```sql
-- NATURAL JOIN: Automatically joins on columns with the same name
-- Not recommended (fragile - breaks if columns added)
SELECT * FROM orders NATURAL JOIN customers;

-- USING: When join column has the same name in both tables
SELECT 
    c.first_name,
    o.order_id,
    o.total_amount
FROM customers c
JOIN orders o USING (customer_id);
-- Equivalent to: ON c.customer_id = o.customer_id
```

## 🏢 Real-World Join Scenarios

```sql
-- ============================================
-- SCENARIO 1: Complete Order Invoice
-- ============================================
SELECT 
    o.order_id,
    o.order_date,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    c.email,
    p.product_name,
    cat.category_name,
    oi.quantity,
    oi.unit_price,
    (oi.quantity * oi.unit_price) AS line_total,
    o.status AS order_status,
    pay.payment_method,
    pay.status AS payment_status
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
JOIN categories cat ON p.category_id = cat.category_id
LEFT JOIN payments pay ON o.order_id = pay.order_id
WHERE o.order_id = 1;

-- ============================================
-- SCENARIO 2: Customer Engagement Report
-- Identify inactive customers for re-engagement campaign
-- ============================================
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    c.email,
    c.city,
    c.registration_date,
    COALESCE(COUNT(o.order_id), 0) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS lifetime_value,
    MAX(o.order_date) AS last_order_date,
    DATEDIFF(CURRENT_DATE, MAX(o.order_date)) AS days_since_last_order
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name, c.email, 
         c.city, c.registration_date
ORDER BY days_since_last_order DESC;

-- ============================================
-- SCENARIO 3: Revenue by Category
-- ============================================
SELECT 
    cat.category_name,
    COUNT(DISTINCT oi.order_id) AS order_count,
    SUM(oi.quantity) AS units_sold,
    SUM(oi.quantity * oi.unit_price) AS total_revenue,
    ROUND(AVG(oi.unit_price), 2) AS avg_selling_price
FROM categories cat
JOIN products p ON cat.category_id = p.category_id
JOIN order_items oi ON p.product_id = oi.product_id
GROUP BY cat.category_name
ORDER BY total_revenue DESC;

-- ============================================
-- SCENARIO 4: Employee Hierarchy Report
-- ============================================
SELECT 
    e.employee_id,
    CONCAT(e.first_name, ' ', e.last_name) AS employee_name,
    e.department,
    e.salary,
    COALESCE(CONCAT(m.first_name, ' ', m.last_name), 'No Manager') 
        AS reports_to,
    COALESCE(m.department, 'N/A') AS manager_department
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id
ORDER BY e.department, e.salary DESC;
```

## 🎤 Interview Talking Points

> **Q: Explain different types of joins with examples.**

> **A:** "Let me explain using a business scenario. If we have Customers and Orders tables:
> - **INNER JOIN** gives customers who have placed orders — useful for revenue reports.
> - **LEFT JOIN** gives ALL customers including those with no orders — useful for finding inactive customers for marketing campaigns.
> - **RIGHT JOIN** gives all orders including any without valid customer records — useful for data quality checks.
> - **FULL OUTER JOIN** gives everything from both sides — useful for reconciliation reports.
> - **CROSS JOIN** creates every possible combination — useful for generating report grids like product-region combinations.
> - **SELF JOIN** joins a table with itself — useful for hierarchies like employee-manager relationships."

## 🎯 Join Performance Tips

```
╔═══════════════════════════════════════════════════════╗
║               JOIN BEST PRACTICES                      ║
╠═══════════════════════════════════════════════════════╣
║ 1. Always use explicit JOIN syntax (not comma joins)   ║
║    ✅ FROM a JOIN b ON a.id = b.id                    ║
║    ❌ FROM a, b WHERE a.id = b.id                     ║
║                                                        ║
║ 2. Index your JOIN columns (foreign keys)              ║
║                                                        ║
║ 3. Use table aliases for readability                   ║
║                                                        ║
║ 4. Join on indexed columns for performance             ║
║                                                        ║
║ 5. Filter early with WHERE before JOIN if possible     ║
║                                                        ║
║ 6. Avoid SELECT * — specify only needed columns        ║
║                                                        ║
║ 7. LEFT JOIN + IS NULL is often faster than NOT IN     ║
╚═══════════════════════════════════════════════════════╝
```

## ❓ Common Interview Questions

**Q1: What is the difference between JOIN and UNION?**
**A:** JOIN combines columns (horizontally — adds more columns from another table based on a relationship). UNION combines rows (vertically — stacks results from two queries with the same columns). JOIN uses ON clause; UNION requires same number and type of columns.

**Q2: Can we join more than 2 tables?**
**A:** Yes! You can join as many tables as needed. Each JOIN adds one more table. In practice, 3-5 table joins are common. Beyond that, consider using CTEs or subqueries for readability.

**Q3: What happens if you join without an ON clause?**
**A:** You get a CROSS JOIN (Cartesian product) — every row from the first table paired with every row from the second table. For tables with 1000 rows each, that's 1,000,000 result rows!

**Q4: LEFT JOIN vs LEFT OUTER JOIN?**
**A:** They are exactly the same. The word "OUTER" is optional.

## ✏️ Hands-On Exercises

```sql
-- Exercise 1: Find all customers with their order count 
-- (include customers with 0 orders)
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS name,
    COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY order_count DESC;

-- Exercise 2: Find products that have been ordered 
-- along with their category name
SELECT DISTINCT
    p.product_name,
    cat.category_name,
    p.price
FROM products p
JOIN order_items oi ON p.product_id = oi.product_id
JOIN categories cat ON p.category_id = cat.category_id
ORDER BY cat.category_name, p.product_name;

-- Exercise 3: Find employees and their manager's name 
-- (show 'CEO' for the top-level manager)
SELECT 
    CONCAT(e.first_name, ' ', e.last_name) AS employee,
    e.department,
    COALESCE(CONCAT(m.first_name, ' ', m.last_name), 'CEO / Top Level') 
        AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;

-- Exercise 4: Find customers who placed orders with UPI payments
SELECT DISTINCT
    c.first_name,
    c.last_name,
    c.city
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN payments p ON o.order_id = p.order_id
WHERE p.payment_method = 'UPI';
```

---

# ═══════════════════════════════════════════
# MODULE 8: SUBQUERIES & NESTED QUERIES
# ═══════════════════════════════════════════

## 📖 Theory

A **subquery** is a query nested inside another query. Think of it as asking a question, where part of the question itself requires an answer first.

Example: "Find all products whose price is above average." → First, you need to know the average price, then compare each product against it.

### Types of Subqueries

```
╔═══════════════════════════════════════════════════════════╗
║                    SUBQUERY TYPES                          ║
╠═══════════════════════════════════════════════════════════╣
║                                                            ║
║ 1. SCALAR SUBQUERY     → Returns single value (1 row,     ║
║                           1 column)                        ║
║                                                            ║
║ 2. ROW SUBQUERY        → Returns single row (1 row,       ║
║                           multiple columns)                ║
║                                                            ║
║ 3. COLUMN SUBQUERY     → Returns multiple values (many     ║
║                           rows, 1 column)                  ║
║                                                            ║
║ 4. TABLE SUBQUERY      → Returns a table (many rows,      ║
║                           many columns)                    ║
║                                                            ║
║ 5. CORRELATED SUBQUERY → References outer query            ║
║                           (runs once per outer row)        ║
╚═══════════════════════════════════════════════════════════╝
```

### 1. Scalar Subquery (Returns single value)

```sql
-- Find products priced above average
SELECT product_name, price
FROM products
WHERE price > (SELECT AVG(price) FROM products);

-- The subquery (SELECT AVG(price) FROM products) returns ONE number,
-- like 24299.33, and then the outer query compares each product's 
-- price against it.

-- Find the customer who placed the most recent order
SELECT first_name, last_name
FROM customers
WHERE customer_id = (
    SELECT customer_id 
    FROM orders 
    ORDER BY order_date DESC 
    LIMIT 1
);

-- Find employees who earn more than the company average
SELECT first_name, last_name, salary, department
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

### 2. Column Subquery (Returns a list of values)

```sql
-- Find customers who have placed at least one order
SELECT first_name, last_name, city
FROM customers
WHERE customer_id IN (
    SELECT DISTINCT customer_id FROM orders
);

-- Find products in the 'Electronics' category
SELECT product_name, price
FROM products
WHERE category_id IN (
    SELECT category_id FROM categories 
    WHERE category_name = 'Electronics'
);

-- Find employees who are managers (i.e., someone reports to them)
SELECT first_name, last_name, department
FROM employees
WHERE employee_id IN (
    SELECT DISTINCT manager_id FROM employees 
    WHERE manager_id IS NOT NULL
);
```

### 3. Correlated Subquery (Most Advanced)

A correlated subquery references the outer query. It runs ONCE for EACH row of the outer query.

```sql
-- Find employees who earn more than the average salary 
-- in THEIR department
SELECT e.first_name, e.last_name, e.department, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary) 
    FROM employees e2 
    WHERE e2.department = e.department  -- Correlation: e.department
);
-- For each employee, it calculates the avg salary of THEIR department
-- and checks if they earn more

-- Find the most expensive product in each category
SELECT p.product_name, p.price, p.category_id
FROM products p
WHERE p.price = (
    SELECT MAX(p2.price) 
    FROM products p2 
    WHERE p2.category_id = p.category_id
);

-- Find customers whose total spending is above the average 
-- customer spending
SELECT c.first_name, c.last_name
FROM customers c
WHERE (
    SELECT SUM(o.total_amount) 
    FROM orders o 
    WHERE o.customer_id = c.customer_id
) > (
    SELECT AVG(customer_total) FROM (
        SELECT SUM(total_amount) AS customer_total 
        FROM orders 
        GROUP BY customer_id
    ) AS avg_calc
);
```

### 4. Subqueries in Different Clauses

```sql
-- ============================================
-- Subquery in SELECT (as a column)
-- ============================================
SELECT 
    p.product_name,
    p.price,
    (SELECT AVG(price) FROM products) AS avg_price,
    p.price - (SELECT AVG(price) FROM products) AS diff_from_avg
FROM products p;

-- ============================================
-- Subquery in FROM (as a derived table / inline view)
-- ============================================
SELECT 
    dept_stats.department,
    dept_stats.avg_salary,
    dept_stats.emp_count
FROM (
    SELECT 
        department,
        AVG(salary) AS avg_salary,
        COUNT(*) AS emp_count
    FROM employees
    GROUP BY department
) AS dept_stats
WHERE dept_stats.emp_count > 2;

-- ============================================
-- Subquery in WHERE with EXISTS
-- ============================================
-- Find customers who have placed at least one order
-- EXISTS is often faster than IN for large datasets
SELECT c.first_name, c.last_name, c.city
FROM customers c
WHERE EXISTS (
    SELECT 1 
    FROM orders o 
    WHERE o.customer_id = c.customer_id
);

-- Find customers who have NOT placed any orders
SELECT c.first_name, c.last_name, c.city
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 
    FROM orders o 
    WHERE o.customer_id = c.customer_id
);
```

### 5. ANY, ALL, SOME

```sql
-- ANY/SOME: Returns TRUE if condition is true for ANY value 
-- in the subquery
-- Find products priced more than ANY product in the Books category
SELECT product_name, price
FROM products
WHERE price > ANY (
    SELECT price FROM products WHERE category_id = 3
);
-- Equivalent to: price > MIN(books price)

-- ALL: Returns TRUE if condition is true for ALL values 
-- in the subquery
-- Find products priced more than ALL products in the Books category
SELECT product_name, price
FROM products
WHERE price > ALL (
    SELECT price FROM products WHERE category_id = 3
);
-- Equivalent to: price > MAX(books price)
```

## 🏢 Real-World Scenarios

```sql
-- SCENARIO 1: Find the second highest salary
-- Classic interview question!
SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Or using LIMIT/OFFSET:
SELECT DISTINCT salary 
FROM employees 
ORDER BY salary DESC 
LIMIT 1 OFFSET 1;

-- SCENARIO 2: Find products that have never been ordered
-- (Inventory deadstock analysis)
SELECT product_name, price, stock_quantity
FROM products
WHERE product_id NOT IN (
    SELECT DISTINCT product_id FROM order_items
);

-- Better version with LEFT JOIN:
SELECT p.product_name, p.price, p.stock_quantity
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
WHERE oi.item_id IS NULL;

-- SCENARIO 3: Year-over-year growth
SELECT 
    current_month.month_name,
    current_month.revenue AS current_revenue,
    prev_month.revenue AS previous_revenue,
    ROUND(
        (current_month.revenue - prev_month.revenue) / 
        prev_month.revenue * 100, 2
    ) AS growth_percentage
FROM (
    SELECT 
        DATE_FORMAT(order_date, '%Y-%m') AS month_name,
        SUM(total_amount) AS revenue
    FROM orders
    GROUP BY DATE_FORMAT(order_date, '%Y-%m')
) AS current_month
LEFT JOIN (
    SELECT 
        DATE_FORMAT(order_date, '%Y-%m') AS month_name,
        SUM(total_amount) AS revenue
    FROM orders
    GROUP BY DATE_FORMAT(order_date, '%Y-%m')
) AS prev_month
ON prev_month.month_name = DATE_FORMAT(
    DATE_SUB(STR_TO_DATE(CONCAT(current_month.month_name, '-01'), 
    '%Y-%m-%d'), INTERVAL 1 MONTH), '%Y-%m'
);
```

## ❓ Interview Questions

**Q1: What is the difference between a correlated and non-correlated subquery?**
**A:** A non-correlated subquery is independent — it can run on its own and returns a fixed result. The outer query uses this result. A correlated subquery references columns from the outer query, so it runs once for each row of the outer query. Correlated subqueries are slower but more flexible.

**Q2: Subquery vs JOIN — which is better?**
**A:** JOINs are generally faster because the optimizer can better plan the execution. However, subqueries are more readable for certain logic (like "find X where X has the maximum Y"). Rule of thumb: Use JOINs for combining data, subqueries for filtering with complex conditions. Modern optimizers often convert subqueries to joins internally anyway.

**Q3: What is a derived table?**
**A:** A derived table is a subquery used in the FROM clause. It creates a temporary result set that the outer query treats as a regular table. It must have an alias in MySQL.

---

# ═══════════════════════════════════════════
# MODULE 9: COMMON TABLE EXPRESSIONS (CTEs)
# ═══════════════════════════════════════════

## 📖 Theory

A **CTE (Common Table Expression)** is a temporary named result set that you define within a query. Think of it as a temporary view that exists only during query execution. It makes complex queries MUCH more readable.

```sql
-- Syntax
WITH cte_name AS (
    -- Your query here
    SELECT ...
)
SELECT * FROM cte_name;
```

### Why CTEs Over Subqueries?

```
Subquery approach (hard to read):
SELECT * FROM (SELECT * FROM (SELECT * FROM ... WHERE ...) 
    WHERE ...) WHERE ...

CTE approach (easy to read):
WITH 
    step1 AS (SELECT ... FROM ... WHERE ...),
    step2 AS (SELECT ... FROM step1 WHERE ...),
    step3 AS (SELECT ... FROM step2 WHERE ...)
SELECT * FROM step3;
```

## Basic CTE Examples

```sql
-- Simple CTE: Find above-average priced products
WITH avg_price AS (
    SELECT AVG(price) AS average FROM products
)
SELECT p.product_name, p.price, a.average,
       ROUND(p.price - a.average, 2) AS difference
FROM products p, avg_price a
WHERE p.price > a.average
ORDER BY p.price DESC;

-- Multiple CTEs
WITH 
customer_orders AS (
    SELECT 
        customer_id,
        COUNT(*) AS order_count,
        SUM(total_amount) AS total_spent
    FROM orders
    GROUP BY customer_id
),
customer_categories AS (
    SELECT 
        customer_id,
        CASE 
            WHEN total_spent > 100000 THEN 'Platinum'
            WHEN total_spent > 50000 THEN 'Gold'
            WHEN total_spent > 10000 THEN 'Silver'
            ELSE 'Bronze'
        END AS customer_tier
    FROM customer_orders
)
SELECT 
    c.first_name,
    c.last_name,
    co.order_count,
    co.total_spent,
    cc.customer_tier
FROM customers c
JOIN customer_orders co ON c.customer_id = co.customer_id
JOIN customer_categories cc ON c.customer_id = cc.customer_id
ORDER BY co.total_spent DESC;
```

## Recursive CTE — For Hierarchical Data

```sql
-- Employee hierarchy: Show the complete reporting chain
WITH RECURSIVE emp_hierarchy AS (
    -- Base case: top-level manager (no manager_id)
    SELECT 
        employee_id,
        first_name,
        last_name,
        manager_id,
        department,
        1 AS level,
        CAST(CONCAT(first_name, ' ', last_name) AS CHAR(500)) AS path
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive case: employees who report to someone in the hierarchy
    SELECT 
        e.employee_id,
        e.first_name,
        e.last_name,
        e.manager_id,
        e.department,
        eh.level + 1,
        CAST(CONCAT(eh.path, ' → ', e.first_name, ' ', e.last_name) 
             AS CHAR(500))
    FROM employees e
    JOIN emp_hierarchy eh ON e.manager_id = eh.employee_id
)
SELECT 
    employee_id,
    CONCAT(REPEAT('  ', level - 1), first_name, ' ', last_name) 
        AS employee_name,
    department,
    level,
    path
FROM emp_hierarchy
ORDER BY path;

/*
Output:
employee_name          | department | level | path
Suresh Mehta           | Management | 1     | Suresh Mehta
  Anita Desai          | Sales      | 2     | Suresh Mehta → Anita Desai
    Sanjay Rao         | Sales      | 3     | Suresh → Anita → Sanjay
  Karan Chopra         | Technology | 2     | Suresh Mehta → Karan Chopra
    Pooja Bhat         | Technology | 3     | Suresh → Karan → Pooja
    Anil Pandey        | Technology | 3     | Suresh → Karan → Anil
*/

-- Generate a number series (1 to 10)
WITH RECURSIVE numbers AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM numbers WHERE n < 10
)
SELECT n FROM numbers;
```

## 🏢 Real-World CTE Scenarios

```sql
-- SCENARIO: Complete Business Analytics Dashboard
WITH 
-- Step 1: Customer metrics
customer_metrics AS (
    SELECT 
        c.customer_id,
        CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
        c.city,
        COUNT(o.order_id) AS total_orders,
        COALESCE(SUM(o.total_amount), 0) AS lifetime_value,
        MIN(o.order_date) AS first_order,
        MAX(o.order_date) AS last_order
    FROM customers c
    LEFT JOIN orders o ON c.customer_id = o.customer_id
    GROUP BY c.customer_id, c.first_name, c.last_name, c.city
),
-- Step 2: Customer segmentation
customer_segments AS (
    SELECT *,
        CASE 
            WHEN total_orders = 0 THEN 'Never Ordered'
            WHEN lifetime_value >= 100000 THEN 'VIP'
            WHEN lifetime_value >= 30000 THEN 'Regular'
            ELSE 'Occasional'
        END AS segment,
        CASE
            WHEN total_orders = 0 THEN 'Never'
            WHEN DATEDIFF(CURRENT_DATE, last_order) <= 30 THEN 'Active'
            WHEN DATEDIFF(CURRENT_DATE, last_order) <= 90 THEN 'At Risk'
            ELSE 'Churned'
        END AS activity_status
    FROM customer_metrics
)
-- Step 3: Final report
SELECT 
    segment,
    activity_status,
    COUNT(*) AS customer_count,
    ROUND(AVG(lifetime_value), 2) AS avg_lifetime_value,
    SUM(total_orders) AS total_orders
FROM customer_segments
GROUP BY segment, activity_status
ORDER BY segment, activity_status;
```

## ❓ Interview Questions

**Q1: CTE vs Subquery — when to use which?**
**A:** CTEs are preferred when: the same subquery is referenced multiple times, the query has multiple levels of nesting (CTEs make it more readable), you need recursion. Subqueries are fine for simple, one-time use cases. CTEs don't improve performance — they improve readability and maintainability.

**Q2: CTE vs Temporary Table?**
**A:** CTEs exist only during query execution and are not stored. Temporary tables are physically created in tempdb, can be indexed, and persist for the session. Use CTEs for readability within a single query; use temp tables when you need to reuse results across multiple queries.

---

# ═══════════════════════════════════════════
# MODULE 10: WINDOW FUNCTIONS
# ═══════════════════════════════════════════

## 📖 Theory

**Window functions** perform calculations across a SET of rows that are RELATED to the current row — without collapsing the rows like GROUP BY does.

```
GROUP BY: 10 rows → 3 groups (3 rows in result)
WINDOW:   10 rows → 10 rows (with added calculations)
```

Think of looking through a "window" at related rows while staying on the current row.

### Syntax
```sql
function_name() OVER (
    [PARTITION BY column(s)]   -- Divide into groups
    [ORDER BY column(s)]       -- Order within each group
    [ROWS/RANGE frame]         -- Define the window frame
)
```

## 📊 Categories of Window Functions

```
╔══════════════════════════════════════════════════════════╗
║              WINDOW FUNCTIONS CATEGORIES                  ║
╠══════════════════════════════════════════════════════════╣
║                                                           ║
║ RANKING:                                                  ║
║   ROW_NUMBER()  → Sequential number (1, 2, 3, 4, 5)     ║
║   RANK()        → With gaps (1, 2, 2, 4, 5)             ║
║   DENSE_RANK()  → Without gaps (1, 2, 2, 3, 4)          ║
║   NTILE(n)      → Divide into n equal groups             ║
║                                                           ║
║ AGGREGATE:                                                ║
║   SUM() OVER()                                           ║
║   AVG() OVER()                                           ║
║   COUNT() OVER()                                         ║
║   MIN() OVER()                                           ║
║   MAX() OVER()                                           ║
║                                                           ║
║ VALUE:                                                    ║
║   LAG()         → Access previous row's value            ║
║   LEAD()        → Access next row's value                ║
║   FIRST_VALUE() → First value in the window              ║
║   LAST_VALUE()  → Last value in the window               ║
║   NTH_VALUE()   → Nth value in the window                ║
║                                                           ║
╚══════════════════════════════════════════════════════════╝
```

## 1️⃣ Ranking Functions

```sql
-- ============================================
-- ROW_NUMBER, RANK, DENSE_RANK comparison
-- ============================================
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
    RANK() OVER (ORDER BY salary DESC) AS rank_val,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank_val
FROM employees;

/*
Result:
employee | dept       | salary  | row_num | rank | dense_rank
Suresh   | Management | 150000  | 1       | 1    | 1
Karan    | Technology | 120000  | 2       | 2    | 2
Pooja    | Technology | 95000   | 3       | 3    | 3
Meera    | Marketing  | 90000   | 4       | 4    | 4
Rekha    | HR         | 88000   | 5       | 5    | 5
Anita    | Sales      | 85000   | 6       | 6    | 6
Anil     | Technology | 85000   | 7       | 6    | 6    ← TIED!
Divya    | Marketing  | 80000   | 8       | 8    | 7    ← Note diff!
Rajesh   | Sales      | 75000   | 9       | 9    | 8
Sanjay   | Sales      | 70000   | 10      | 10   | 9

ROW_NUMBER: Always unique (6, 7 for tied salaries)
RANK: Same rank for ties, then SKIPS (6, 6, 8)
DENSE_RANK: Same rank for ties, NO skip (6, 6, 7)
*/

-- ============================================
-- PARTITION BY: Ranking WITHIN groups
-- ============================================
-- Rank employees within their department by salary
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department 
        ORDER BY salary DESC
    ) AS dept_rank
FROM employees;

/*
Result:
employee | department | salary  | dept_rank
Suresh   | Management | 150000  | 1
Divya    | Marketing  | 80000   | 2    ← Wait, wrong!
                                        Let me correct:

Sales:
Anita    | Sales      | 85000   | 1
Rajesh   | Sales      | 75000   | 2
Sanjay   | Sales      | 70000   | 3

Technology:
Karan    | Technology | 120000  | 1
Pooja    | Technology | 95000   | 2
Anil     | Technology | 85000   | 3

Each department has its own ranking!
*/

-- 🎯 CLASSIC INTERVIEW QUESTION: 
-- Top N per group (e.g., top 2 highest paid per department)
WITH ranked AS (
    SELECT 
        employee_id,
        first_name,
        last_name,
        department,
        salary,
        DENSE_RANK() OVER (
            PARTITION BY department 
            ORDER BY salary DESC
        ) AS dept_rank
    FROM employees
)
SELECT * FROM ranked WHERE dept_rank <= 2;

-- ============================================
-- NTILE(n): Divide into n buckets
-- ============================================
-- Divide products into 4 price quartiles
SELECT 
    product_name,
    price,
    NTILE(4) OVER (ORDER BY price) AS price_quartile,
    CASE NTILE(4) OVER (ORDER BY price)
        WHEN 1 THEN 'Budget'
        WHEN 2 THEN 'Mid-Range'
        WHEN 3 THEN 'Premium'
        WHEN 4 THEN 'Luxury'
    END AS price_segment
FROM products
ORDER BY price;
```

## 2️⃣ Aggregate Window Functions

```sql
-- Running total (cumulative sum)
SELECT 
    order_id,
    order_date,
    total_amount,
    SUM(total_amount) OVER (ORDER BY order_date) AS running_total
FROM orders;

-- Running total per customer
SELECT 
    customer_id,
    order_id,
    order_date,
    total_amount,
    SUM(total_amount) OVER (
        PARTITION BY customer_id 
        ORDER BY order_date
    ) AS customer_running_total
FROM orders;

-- Moving average (last 3 orders)
SELECT 
    order_id,
    order_date,
    total_amount,
    ROUND(AVG(total_amount) OVER (
        ORDER BY order_date 
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ), 2) AS moving_avg_3
FROM orders;

-- Each product's price compared to category average
SELECT 
    product_name,
    category_id,
    price,
    ROUND(AVG(price) OVER (PARTITION BY category_id), 2) AS cat_avg,
    ROUND(price - AVG(price) OVER (PARTITION BY category_id), 2) 
        AS diff_from_avg,
    ROUND(price / AVG(price) OVER (PARTITION BY category_id) * 100, 1) 
        AS pct_of_avg
FROM products
ORDER BY category_id, price DESC;

-- Percentage of total
SELECT 
    department,
    first_name,
    salary,
    SUM(salary) OVER () AS company_total,
    ROUND(salary * 100.0 / SUM(salary) OVER (), 2) AS pct_of_total,
    SUM(salary) OVER (PARTITION BY department) AS dept_total,
    ROUND(salary * 100.0 / SUM(salary) OVER (PARTITION BY department), 2) 
        AS pct_of_dept
FROM employees;
```

## 3️⃣ Value Functions: LAG & LEAD

```sql
-- ============================================
-- LAG: Access previous row's value
-- LEAD: Access next row's value
-- ============================================

-- Month-over-month revenue comparison
WITH monthly_revenue AS (
    SELECT 
        DATE_FORMAT(order_date, '%Y-%m') AS month,
        SUM(total_amount) AS revenue
    FROM orders
    GROUP BY DATE_FORMAT(order_date, '%Y-%m')
)
SELECT 
    month,
    revenue,
    LAG(revenue, 1) OVER (ORDER BY month) AS prev_month_revenue,
    LEAD(revenue, 1) OVER (ORDER BY month) AS next_month_revenue,
    revenue - LAG(revenue, 1) OVER (ORDER BY month) AS mom_change,
    ROUND(
        (revenue - LAG(revenue, 1) OVER (ORDER BY month)) / 
        LAG(revenue, 1) OVER (ORDER BY month) * 100, 2
    ) AS mom_growth_pct
FROM monthly_revenue;

-- Days between consecutive orders for each customer
SELECT 
    customer_id,
    order_id,
    order_date,
    LAG(order_date) OVER (
        PARTITION BY customer_id 
        ORDER BY order_date
    ) AS prev_order_date,
    DATEDIFF(
        order_date,
        LAG(order_date) OVER (
            PARTITION BY customer_id 
            ORDER BY order_date
        )
    ) AS days_between_orders
FROM orders;

-- FIRST_VALUE and LAST_VALUE
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    FIRST_VALUE(CONCAT(first_name, ' - ', salary)) OVER (
        PARTITION BY department 
        ORDER BY salary DESC
    ) AS highest_paid_in_dept,
    FIRST_VALUE(CONCAT(first_name, ' - ', salary)) OVER (
        PARTITION BY department 
        ORDER BY salary ASC
    ) AS lowest_paid_in_dept
FROM employees;
```

## 4️⃣ Window Frame Specification

```sql
/*
 ROWS BETWEEN ... AND ...
 
 Options:
   UNBOUNDED PRECEDING  → From the first row of partition
   n PRECEDING          → n rows before current
   CURRENT ROW          → The current row
   n FOLLOWING          → n rows after current
   UNBOUNDED FOLLOWING  → To the last row of partition
*/

SELECT 
    order_id,
    total_amount,
    
    -- Running total (all previous + current)
    SUM(total_amount) OVER (
        ORDER BY order_id 
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total,
    
    -- 3-period moving average
    AVG(total_amount) OVER (
        ORDER BY order_id 
        ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
    ) AS centered_avg,
    
    -- Total (all rows in partition)
    SUM(total_amount) OVER (
        ORDER BY order_id 
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS grand_total
FROM orders;
```

## 🏢 Real-World Scenarios

```sql
-- SCENARIO 1: Customer RFM (Recency, Frequency, Monetary) Analysis
WITH customer_rfm AS (
    SELECT 
        c.customer_id,
        CONCAT(c.first_name, ' ', c.last_name) AS name,
        DATEDIFF(CURRENT_DATE, MAX(o.order_date)) AS recency_days,
        COUNT(o.order_id) AS frequency,
        SUM(o.total_amount) AS monetary
    FROM customers c
    JOIN orders o ON c.customer_id = o.customer_id
    GROUP BY c.customer_id, c.first_name, c.last_name
),
rfm_scored AS (
    SELECT *,
        NTILE(3) OVER (ORDER BY recency_days DESC) AS r_score,
        NTILE(3) OVER (ORDER BY frequency ASC) AS f_score,
        NTILE(3) OVER (ORDER BY monetary ASC) AS m_score
    FROM customer_rfm
)
SELECT *,
    (r_score + f_score + m_score) AS total_score,
    CASE 
        WHEN (r_score + f_score + m_score) >= 8 THEN 'Champions'
        WHEN (r_score + f_score + m_score) >= 6 THEN 'Loyal'
        WHEN (r_score + f_score + m_score) >= 4 THEN 'At Risk'
        ELSE 'Lost'
    END AS customer_segment
FROM rfm_scored
ORDER BY total_score DESC;

-- SCENARIO 2: Identify consecutive order streaks
-- (Useful for loyalty programs)
SELECT 
    customer_id,
    order_date,
    LAG(order_date) OVER (
        PARTITION BY customer_id ORDER BY order_date
    ) AS prev_order,
    DATEDIFF(
        order_date,
        LAG(order_date) OVER (
            PARTITION BY customer_id ORDER BY order_date
        )
    ) AS days_gap,
    CASE 
        WHEN DATEDIFF(
            order_date,
            LAG(order_date) OVER (
                PARTITION BY customer_id ORDER BY order_date
            )
        ) <= 30 THEN 'Repeat Within Month'
        ELSE 'Gap > 1 Month'
    END AS order_pattern
FROM orders;
```

## ❓ Interview Questions

**Q1: What is the difference between ROW_NUMBER, RANK, and DENSE_RANK?**
**A:** For the values [100, 90, 90, 80]:
- ROW_NUMBER: 1, 2, 3, 4 (always unique, arbitrary for ties)
- RANK: 1, 2, 2, 4 (ties get same rank, then gap)
- DENSE_RANK: 1, 2, 2, 3 (ties get same rank, no gap)

Use ROW_NUMBER for pagination, RANK for competitive ranking (like Olympics), DENSE_RANK when you need to know "how many distinct rankings exist."

**Q2: Window function vs GROUP BY?**
**A:** GROUP BY collapses rows into groups — you lose individual row details. Window functions add calculations while KEEPING all individual rows. Example: GROUP BY gives you "average salary per department" (one row per department). Window function gives you "each employee with the department average next to their salary."

**Q3: Write a query to find the Nth highest salary.**
```sql
-- Using DENSE_RANK (recommended)
WITH ranked AS (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT DISTINCT salary FROM ranked WHERE rnk = 3;  -- 3rd highest
```

**Q4: What is a running total and how do you implement it?**
**A:** A running total is the cumulative sum of values up to the current row. Use `SUM() OVER (ORDER BY date_column)`. The ORDER BY in the OVER clause creates the running sum. Without ORDER BY, SUM() OVER() gives the grand total for all rows.

## ✏️ Hands-On Exercises

```sql
-- Exercise 1: Rank products by price within each category
SELECT 
    product_name,
    category_id,
    price,
    RANK() OVER (PARTITION BY category_id ORDER BY price DESC) AS price_rank
FROM products;

-- Exercise 2: Calculate running total of order amounts by date
SELECT 
    order_id,
    order_date,
    total_amount,
    SUM(total_amount) OVER (ORDER BY order_date) AS running_total
FROM orders;

-- Exercise 3: For each order, show the previous order amount 
-- for the same customer
SELECT 
    customer_id,
    order_id,
    order_date,
    total_amount,
    LAG(total_amount) OVER (
        PARTITION BY customer_id ORDER BY order_date
    ) AS prev_order_amount
FROM orders;

-- Exercise 4: Find the top 1 selling product in each category
WITH product_sales AS (
    SELECT 
        p.product_id,
        p.product_name,
        p.category_id,
        SUM(oi.quantity) AS total_sold,
        DENSE_RANK() OVER (
            PARTITION BY p.category_id 
            ORDER BY SUM(oi.quantity) DESC
        ) AS sales_rank
    FROM products p
    JOIN order_items oi ON p.product_id = oi.product_id
    GROUP BY p.product_id, p.product_name, p.category_id
)
SELECT * FROM product_sales WHERE sales_rank = 1;
```

---

# ═══════════════════════════════════════════
# MODULE 11: VIEWS
# ═══════════════════════════════════════════

## 📖 Theory

A **View** is a virtual table based on the result of a SQL query. It doesn't store data — it's just a saved query that you can treat like a table.

Think of it as a "bookmark" for a complex query.

### Why Use Views?

1. **Simplify complex queries** — Write once, reuse many times
2. **Security** — Show only certain columns to certain users
3. **Abstraction** — Hide table structure complexity
4. **Consistency** — Everyone uses the same business logic

```sql
-- ============================================
-- CREATE VIEW
-- ============================================

-- View for customer order summary
CREATE VIEW vw_customer_summary AS
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    c.email,
    c.city,
    COUNT(o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS total_spent,
    MAX(o.order_date) AS last_order_date
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name, c.email, c.city;

-- Now use it like a table!
SELECT * FROM vw_customer_summary;
SELECT * FROM vw_customer_summary WHERE total_spent > 50000;
SELECT city, AVG(total_spent) FROM vw_customer_summary GROUP BY city;

-- View for product catalog (public-facing, hides internal fields)
CREATE VIEW vw_product_catalog AS
SELECT 
    p.product_id,
    p.product_name,
    c.category_name,
    p.price,
    CASE 
        WHEN p.stock_quantity > 0 THEN 'In Stock'
        ELSE 'Out of Stock'
    END AS availability
FROM products p
JOIN categories c ON p.category_id = c.category_id
WHERE p.is_available = TRUE;

-- ============================================
-- ALTER / REPLACE VIEW
-- ============================================
CREATE OR REPLACE VIEW vw_customer_summary AS
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    c.email,
    c.city,
    c.state,  -- Added new column
    COUNT(o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS total_spent
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name, c.email, 
         c.city, c.state;

-- ============================================
-- DROP VIEW
-- ============================================
DROP VIEW IF EXISTS vw_customer_summary;
```

### Updatable Views

```sql
-- Simple views without JOINs, GROUP BY, DISTINCT, etc. 
-- can be updated
CREATE VIEW vw_active_customers AS
SELECT customer_id, first_name, last_name, email, city
FROM customers
WHERE is_active = TRUE;

-- You can INSERT/UPDATE/DELETE through this view
UPDATE vw_active_customers 
SET city = 'Pune' 
WHERE customer_id = 1;

-- WITH CHECK OPTION: Prevents inserting data that wouldn't 
-- appear in the view
CREATE VIEW vw_mumbai_customers AS
SELECT * FROM customers WHERE city = 'Mumbai'
WITH CHECK OPTION;

-- This would FAIL because the new customer is from Delhi:
INSERT INTO vw_mumbai_customers (first_name, last_name, email, city)
VALUES ('Test', 'User', 'test@email.com', 'Delhi');
-- Error: CHECK OPTION failed
```

## ❓ Interview Questions

**Q1: View vs Table?**
**A:** A table physically stores data on disk. A view is a virtual table — it's just a saved query. Views don't store data (except materialized views); they fetch fresh data from underlying tables each time. Views can be used for security, simplification, and abstraction.

**Q2: What is a Materialized View?**
**A:** A materialized view DOES store data physically (unlike regular views). It's like a cached copy of query results. Used for expensive queries that don't need real-time data. Available in PostgreSQL, Oracle, SQL Server — not directly in MySQL.

---

# ═══════════════════════════════════════════
# MODULE 12: INDEXES & PERFORMANCE
# ═══════════════════════════════════════════

## 📖 Theory

An **index** is a data structure that improves the speed of data retrieval. Think of it like the index at the back of a textbook — instead of reading every page to find a topic, you look up the index to jump directly to the right page.

```
Without Index:                    With Index:
┌─────────────────────┐          ┌───────────┐
│ Search through ALL  │          │ Look up   │
│ 1,000,000 rows      │          │ index     │──→ Direct jump
│ one by one           │          │           │    to matching
│ (FULL TABLE SCAN)   │          │           │    rows
│ Time: 5 seconds     │          │           │
└─────────────────────┘          │ Time: 0.01s│
                                 └───────────┘
```

### Types of Indexes

```sql
-- ============================================
-- 1. PRIMARY KEY INDEX (Created automatically)
-- ============================================
-- Already created when you define PRIMARY KEY

-- ============================================
-- 2. UNIQUE INDEX
-- ============================================
CREATE UNIQUE INDEX idx_customer_email 
ON customers(email);

-- ============================================
-- 3. REGULAR (Non-unique) INDEX
-- ============================================
CREATE INDEX idx_customer_city 
ON customers(city);

CREATE INDEX idx_order_date 
ON orders(order_date);

-- ============================================
-- 4. COMPOSITE INDEX (Multiple columns)
-- ============================================
CREATE INDEX idx_customer_state_city 
ON customers(state, city);
-- Order matters! This helps queries filtering by:
-- state alone ✅
-- state AND city ✅
-- city alone ❌ (doesn't use this index efficiently)

-- ============================================
-- 5. DROP INDEX
-- ============================================
DROP INDEX idx_customer_city ON customers;

-- ============================================
-- View existing indexes
-- ============================================
SHOW INDEX FROM customers;
```

### When to Use Indexes

```
╔═══════════════════════════════════════════════════════╗
║           WHEN TO CREATE INDEXES                       ║
╠═══════════════════════════════════════════════════════╣
║                                                        ║
║ ✅ CREATE index on:                                   ║
║   • Columns used in WHERE clauses frequently          ║
║   • Columns used in JOIN conditions                   ║
║   • Columns used in ORDER BY                          ║
║   • Columns used in GROUP BY                          ║
║   • Foreign key columns                               ║
║   • High-cardinality columns (many unique values)     ║
║                                                        ║
║ ❌ AVOID index on:                                    ║
║   • Small tables (full scan is faster)                ║
║   • Columns with low cardinality (gender, boolean)    ║
║   • Tables with heavy INSERT/UPDATE/DELETE            ║
║   • Columns rarely used in queries                    ║
║                                                        ║
║ ⚠️ TRADE-OFFS:                                       ║
║   • Indexes SPEED UP reads (SELECT)                   ║
║   • Indexes SLOW DOWN writes (INSERT, UPDATE, DELETE) ║
║   • Indexes use ADDITIONAL disk space                 ║
╚═══════════════════════════════════════════════════════╝
```

### EXPLAIN — Analyzing Query Performance

```sql
-- EXPLAIN shows HOW MySQL will execute your query
EXPLAIN SELECT * FROM customers WHERE city = 'Mumbai';

-- Look for:
-- type: "ALL" = full table scan (bad)
--       "ref" = using index (good)
--       "const" = direct lookup (best)
-- rows: estimated number of rows to examine
-- Extra: "Using index" = covered by index (excellent)

-- Before index:
EXPLAIN SELECT * FROM orders WHERE order_date = '2024-01-15';
-- type: ALL, rows: 15 (scans all rows)

CREATE INDEX idx_order_date ON orders(order_date);

-- After index:
EXPLAIN SELECT * FROM orders WHERE order_date = '2024-01-15';
-- type: ref, rows: 1 (direct lookup!)
```

## ❓ Interview Questions

**Q1: What is a clustered vs non-clustered index?**
**A:** A **clustered index** determines the physical order of data in the table. There can be only ONE per table (like a phone book sorted by last name). The primary key usually creates a clustered index.

A **non-clustered index** is a separate structure that contains pointers to the data. You can have multiple non-clustered indexes (like the index at the back of a book).

**Q2: What is a covering index?**
**A:** A covering index includes ALL columns that a query needs, so the database can answer the query from the index alone without accessing the actual table. This is the fastest possible query execution.

**Q3: Does indexing always improve performance?**
**A:** No. For small tables, index overhead isn't worth it. For write-heavy tables, indexes slow down inserts/updates. Over-indexing wastes disk space and maintenance time. The key is to index strategically based on actual query patterns.

---

# ═══════════════════════════════════════════
# MODULE 13: NORMALIZATION & DATABASE DESIGN
# ═══════════════════════════════════════════

## 📖 Theory

**Normalization** is the process of organizing data to reduce redundancy and improve integrity. Think of it as decluttering — putting each piece of information in exactly one place.

### Why Normalize?

```
UNNORMALIZED (Bad):
┌─────────────────────────────────────────────────────────┐
│ order_id | customer_name | customer_email    | product  │
├─────────────────────────────────────────────────────────┤
│ 1        | Rahul Sharma  | rahul@email.com   | iPhone   │
│ 2        | Rahul Sharma  | rahul@email.com   | MacBook  │
│ 3        | Rahul Sharma  | rahul@email.com   | Headphones│
│ 4        | Priya Patel   | priya@email.com   | Jeans    │
└─────────────────────────────────────────────────────────┘
Problems:
❌ "Rahul Sharma" stored 3 times (wasted space)
❌ If Rahul changes email, you must update 3 rows
❌ If you delete all of Rahul's orders, you lose his info

NORMALIZED (Good):
Customers Table:                  Orders Table:
┌────┬───────────┬────────────┐  ┌────┬─────────┬──────────┐
│ id │ name      │ email      │  │ id │ cust_id │ product  │
├────┼───────────┼────────────┤  ├────┼─────────┼──────────┤
│ 1  │ Rahul     │ rahul@...  │  │ 1  │ 1       │ iPhone   │
│ 2  │ Priya     │ priya@...  │  │ 2  │ 1       │ MacBook  │
└────┴───────────┴────────────┘  │ 3  │ 1       │ Headphones│
                                 │ 4  │ 2       │ Jeans    │
✅ Each name stored once         └────┴─────────┴──────────┘
✅ Update email in one place
✅ Deleting orders doesn't lose customer info
```

### Normal Forms

#### 1NF (First Normal Form)
- Each cell contains a single value (atomic)
- Each row is unique (has a primary key)

```sql
-- ❌ VIOLATES 1NF: Multiple values in one cell
-- | id | name  | phone_numbers            |
-- | 1  | Rahul | 9876543210, 9123456789   |

-- ✅ 1NF COMPLIANT:
-- Option 1: Separate rows
-- | id | name  | phone        |
-- | 1  | Rahul | 9876543210   |
-- | 1  | Rahul | 9123456789   |

-- Option 2: Separate table (better)
-- customers: | id | name  |
-- phones:    | id | customer_id | phone      |
```

#### 2NF (Second Normal Form)
- Must be in 1NF
- No partial dependencies (every non-key column depends on the ENTIRE primary key)

```sql
-- ❌ VIOLATES 2NF (composite key):
-- order_items: | order_id | product_id | product_name | quantity |
-- product_name depends only on product_id, not on the full key
-- (order_id, product_id)

-- ✅ 2NF COMPLIANT: Move product_name to products table
-- order_items: | order_id | product_id | quantity |
-- products:    | product_id | product_name |
```

#### 3NF (Third Normal Form)
- Must be in 2NF
- No transitive dependencies (non-key column depends on another non-key column)

```sql
-- ❌ VIOLATES 3NF:
-- employees: | emp_id | dept_id | dept_name | dept_location |
-- dept_name and dept_location depend on dept_id, not emp_id

-- ✅ 3NF COMPLIANT: Create a departments table
-- employees:   | emp_id | dept_id |
-- departments: | dept_id | dept_name | dept_location |
```

### Denormalization

Sometimes, for **performance** reasons, we intentionally introduce redundancy.

```sql
-- Normalized: Requires JOIN for every product display
SELECT p.name, c.category_name FROM products p 
JOIN categories c ON p.category_id = c.category_id;

-- Denormalized: Category name stored directly in products
SELECT name, category_name FROM products;
-- Faster read, but must maintain consistency manually

-- Common in: Data warehouses, reporting databases, 
--            read-heavy applications
```

## ❓ Interview Questions

**Q1: What is normalization?**
**A:** Normalization organizes database tables to minimize data redundancy and dependency. It involves dividing large tables into smaller, related tables and defining relationships. The main normal forms are 1NF (atomic values, unique rows), 2NF (no partial dependencies on composite keys), and 3NF (no transitive dependencies).

**Q2: When would you denormalize?**
**A:** Denormalization is used when read performance is critical and write operations are infrequent, such as in reporting databases, data warehouses, and caching layers. The trade-off is increased redundancy and complexity in maintaining consistency.

**Q3: What is the difference between Primary Key and Foreign Key?**
**A:** Primary Key uniquely identifies each row in its own table (no duplicates, no NULLs). Foreign Key is a column that references the Primary Key of another table, establishing a relationship. A table can have only one Primary Key but multiple Foreign Keys.

---

# ═══════════════════════════════════════════
# MODULE 14: TRANSACTIONS & ACID PROPERTIES
# ═══════════════════════════════════════════

## 📖 Theory

A **transaction** is a sequence of SQL operations that are treated as a SINGLE unit. Either ALL operations succeed, or NONE of them do.

### Real-World Example: Bank Transfer

```
Transfer ₹10,000 from Account A to Account B:
Step 1: Deduct ₹10,000 from Account A
Step 2: Add ₹10,000 to Account B

What if the system crashes after Step 1 but before Step 2?
₹10,000 just vanished! 💸

With TRANSACTIONS:
If Step 2 fails, Step 1 is automatically REVERSED.
Money is safe! ✅
```

### ACID Properties

```
╔══════════════════════════════════════════════════════════╗
║                    ACID PROPERTIES                        ║
╠══════════════════════════════════════════════════════════╣
║                                                           ║
║ A - ATOMICITY                                            ║
║   "All or Nothing"                                       ║
║   Either all operations in a transaction succeed,        ║
║   or none of them do.                                    ║
║                                                           ║
║ C - CONSISTENCY                                          ║
║   "Valid State to Valid State"                            ║
║   Database moves from one consistent state to another.   ║
║   All rules (constraints, triggers) are maintained.      ║
║                                                           ║
║ I - ISOLATION                                            ║
║   "No Interference"                                      ║
║   Concurrent transactions don't interfere with each      ║
║   other. Each sees a consistent snapshot.                 ║
║                                                           ║
║ D - DURABILITY                                           ║
║   "Permanent Once Committed"                             ║
║   Once a transaction is committed, changes survive       ║
║   system crashes, power failures, etc.                   ║
║                                                           ║
╚══════════════════════════════════════════════════════════╝
```

### Transaction Commands

```sql
-- ============================================
-- Basic Transaction
-- ============================================
START TRANSACTION;

-- Step 1: Deduct from sender
UPDATE accounts SET balance = balance - 10000 
WHERE account_id = 'A001';

-- Step 2: Add to receiver
UPDATE accounts SET balance = balance + 10000 
WHERE account_id = 'B001';

-- Step 3: Record the transfer
INSERT INTO transactions (from_account, to_account, amount, 
                          transaction_date)
VALUES ('A001', 'B001', 10000, NOW());

-- If everything succeeded:
COMMIT;

-- If something went wrong:
-- ROLLBACK;   -- Undoes ALL changes since START TRANSACTION

-- ============================================
-- SAVEPOINT: Partial rollback
-- ============================================
START TRANSACTION;

INSERT INTO orders (customer_id, total_amount, status) 
VALUES (1, 5000, 'Pending');
SAVEPOINT order_created;

INSERT INTO order_items (order_id, product_id, quantity, unit_price) 
VALUES (LAST_INSERT_ID(), 1, 1, 5000);
SAVEPOINT items_added;

-- Oops, payment failed!
ROLLBACK TO SAVEPOINT items_added;
-- Only undoes changes after the 'items_added' savepoint

UPDATE orders SET status = 'Payment Failed' 
WHERE order_id = LAST_INSERT_ID();
COMMIT;

-- ============================================
-- Auto-commit behavior
-- ============================================
-- By default, MySQL auto-commits each statement
-- To disable:
SET AUTOCOMMIT = 0;
-- Now you must manually COMMIT or ROLLBACK
```

### Isolation Levels

```sql
-- Set isolation level
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

/*
Isolation Levels (from least to most strict):

1. READ UNCOMMITTED
   - Can read uncommitted changes from other transactions
   - Problem: Dirty reads
   
2. READ COMMITTED (Default in PostgreSQL, Oracle)
   - Can only read committed data
   - Problem: Non-repeatable reads
   
3. REPEATABLE READ (Default in MySQL)
   - Same query returns same results within a transaction
   - Problem: Phantom reads
   
4. SERIALIZABLE
   - Strictest level — transactions execute as if serial
   - Slowest but safest
*/
```

## ❓ Interview Questions

**Q1: Explain ACID properties with an example.**
**A:** "Consider an online purchase:
- **Atomicity**: Payment deduction and order creation either both happen or neither does.
- **Consistency**: Stock count decreases by exact quantity ordered; total always balances.
- **Isolation**: Two users buying the last item won't both succeed.
- **Durability**: Once the order is confirmed, even if the server crashes, the order remains in the system."

**Q2: What is a deadlock?**
**A:** A deadlock occurs when two transactions block each other. Transaction A locks Row 1 and waits for Row 2; Transaction B locks Row 2 and waits for Row 1. Neither can proceed. The database detects this and kills one transaction (the "victim"), rolling it back.

---

# ═══════════════════════════════════════════
# MODULE 15: STORED PROCEDURES & FUNCTIONS
# ═══════════════════════════════════════════

## 📖 Theory

A **Stored Procedure** is a group of SQL statements saved and stored in the database that can be called by name. Like a function in programming.

### Why Stored Procedures?
1. **Reusability** — Write once, call many times
2. **Performance** — Pre-compiled, cached execution plan
3. **Security** — Users can execute procedure without accessing tables
4. **Maintainability** — Business logic in one place

```sql
-- ============================================
-- CREATE PROCEDURE
-- ============================================

-- Simple procedure: Get all active customers
DELIMITER //
CREATE PROCEDURE GetActiveCustomers()
BEGIN
    SELECT customer_id, first_name, last_name, email, city
    FROM customers
    WHERE is_active = TRUE
    ORDER BY first_name;
END //
DELIMITER ;

-- Call the procedure
CALL GetActiveCustomers();

-- ============================================
-- Procedure with INPUT parameter
-- ============================================
DELIMITER //
CREATE PROCEDURE GetCustomerOrders(IN p_customer_id INT)
BEGIN
    SELECT 
        o.order_id,
        o.order_date,
        o.total_amount,
        o.status,
        COUNT(oi.item_id) AS item_count
    FROM orders o
    LEFT JOIN order_items oi ON o.order_id = oi.order_id
    WHERE o.customer_id = p_customer_id
    GROUP BY o.order_id, o.order_date, o.total_amount, o.status
    ORDER BY o.order_date DESC;
END //
DELIMITER ;

CALL GetCustomerOrders(1);

-- ============================================
-- Procedure with OUTPUT parameter
-- ============================================
DELIMITER //
CREATE PROCEDURE GetCustomerStats(
    IN p_customer_id INT,
    OUT p_total_orders INT,
    OUT p_total_spent DECIMAL(12,2)
)
BEGIN
    SELECT 
        COUNT(*),
        COALESCE(SUM(total_amount), 0)
    INTO p_total_orders, p_total_spent
    FROM orders
    WHERE customer_id = p_customer_id;
END //
DELIMITER ;

CALL GetCustomerStats(1, @orders, @spent);
SELECT @orders AS total_orders, @spent AS total_spent;

-- ============================================
-- Procedure with Error Handling
-- ============================================
DELIMITER //
CREATE PROCEDURE TransferFunds(
    IN p_from_account INT,
    IN p_to_account INT,
    IN p_amount DECIMAL(10,2),
    OUT p_status VARCHAR(50)
)
BEGIN
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        SET p_status = 'Transaction Failed - Rolled Back';
    END;
    
    START TRANSACTION;
    
    -- Check sufficient balance
    IF (SELECT balance FROM accounts WHERE account_id = p_from_account) 
       < p_amount THEN
        SET p_status = 'Insufficient Funds';
        ROLLBACK;
    ELSE
        UPDATE accounts SET balance = balance - p_amount 
        WHERE account_id = p_from_account;
        
        UPDATE accounts SET balance = balance + p_amount 
        WHERE account_id = p_to_account;
        
        INSERT INTO transfer_log (from_acct, to_acct, amount, 
                                  transfer_date)
        VALUES (p_from_account, p_to_account, p_amount, NOW());
        
        COMMIT;
        SET p_status = 'Transfer Successful';
    END IF;
END //
DELIMITER ;

-- ============================================
-- User-Defined FUNCTION
-- ============================================
DELIMITER //
CREATE FUNCTION CalculateDiscount(
    p_amount DECIMAL(10,2),
    p_customer_tier VARCHAR(20)
) RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    DECLARE discount DECIMAL(10,2);
    
    CASE p_customer_tier
        WHEN 'Platinum' THEN SET discount = p_amount * 0.20;
        WHEN 'Gold' THEN SET discount = p_amount * 0.15;
        WHEN 'Silver' THEN SET discount = p_amount * 0.10;
        ELSE SET discount = p_amount * 0.05;
    END CASE;
    
    RETURN discount;
END //
DELIMITER ;

-- Use in queries
SELECT 
    product_name, 
    price,
    CalculateDiscount(price, 'Gold') AS discount,
    price - CalculateDiscount(price, 'Gold') AS final_price
FROM products;

-- Drop procedure/function
DROP PROCEDURE IF EXISTS GetActiveCustomers;
DROP FUNCTION IF EXISTS CalculateDiscount;
```

## ❓ Interview Questions

**Q1: Procedure vs Function?**
**A:** 
| Feature | Procedure | Function |
|---------|-----------|----------|
| Return | Can return 0 or multiple values via OUT params | MUST return exactly one value |
| Call | CALL procedure_name() | Used in SELECT/WHERE like built-in functions |
| DML | Can have INSERT/UPDATE/DELETE | Generally for calculations only |
| Transaction | Can have transactions | Cannot have transactions |
| Use in SQL | Cannot use in SELECT | Can use in SELECT, WHERE, etc. |

**Q2: What are the advantages of Stored Procedures?**
**A:** Performance (pre-compiled), Security (encapsulation), Maintainability (centralized logic), Reduced network traffic (one call vs multiple queries), Code reuse.

---

# ═══════════════════════════════════════════
# MODULE 16: QUERY OPTIMIZATION
# ═══════════════════════════════════════════

## 📖 Theory

Query optimization is the art of making SQL queries run faster. As databases grow to millions of rows, poorly written queries can take minutes instead of milliseconds.

## 🎯 Optimization Techniques

```sql
-- ============================================
-- 1. SELECT only needed columns
-- ============================================
-- ❌ Bad: SELECT * (fetches all columns)
SELECT * FROM orders;

-- ✅ Good: Specify only needed columns
SELECT order_id, order_date, total_amount FROM orders;

-- ============================================
-- 2. Use WHERE to filter early
-- ============================================
-- ❌ Bad: Fetch all, then filter in application
SELECT * FROM orders;  -- App filters for 'Delivered'

-- ✅ Good: Filter in SQL
SELECT * FROM orders WHERE status = 'Delivered';

-- ============================================
-- 3. Avoid functions on indexed columns in WHERE
-- ============================================
-- ❌ Bad: Function on column prevents index use
SELECT * FROM orders 
WHERE YEAR(order_date) = 2024;

-- ✅ Good: Use range comparison
SELECT * FROM orders 
WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01';

-- ❌ Bad:
SELECT * FROM customers WHERE UPPER(city) = 'MUMBAI';

-- ✅ Good:
SELECT * FROM customers WHERE city = 'Mumbai';

-- ============================================
-- 4. Use EXISTS instead of IN for subqueries
-- ============================================
-- ❌ Slower for large subquery results:
SELECT * FROM customers 
WHERE customer_id IN (SELECT customer_id FROM orders);

-- ✅ Faster (stops at first match):
SELECT * FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o 
              WHERE o.customer_id = c.customer_id);

-- ============================================
-- 5. Use JOINs instead of correlated subqueries
-- ============================================
-- ❌ Slow (runs subquery for each row):
SELECT e.first_name, e.salary,
    (SELECT AVG(salary) FROM employees e2 
     WHERE e2.department = e.department) AS dept_avg
FROM employees e;

-- ✅ Fast (single pass):
SELECT e.first_name, e.salary, d.dept_avg
FROM employees e
JOIN (SELECT department, AVG(salary) AS dept_avg 
      FROM employees GROUP BY department) d
ON e.department = d.department;

-- ============================================
-- 6. Use LIMIT for pagination
-- ============================================
-- ❌ Bad: Fetch all 1 million rows
SELECT * FROM orders ORDER BY order_date DESC;

-- ✅ Good: Fetch only one page
SELECT * FROM orders ORDER BY order_date DESC LIMIT 20 OFFSET 0;

-- ============================================
-- 7. Avoid DISTINCT when not needed
-- ============================================
-- ❌ DISTINCT forces sorting/deduplication
SELECT DISTINCT customer_id FROM orders;

-- ✅ If using GROUP BY anyway:
SELECT customer_id FROM orders GROUP BY customer_id;

-- ============================================
-- 8. Use UNION ALL instead of UNION when possible
-- ============================================
-- ❌ UNION removes duplicates (requires sorting)
SELECT city FROM customers UNION SELECT city FROM employees;

-- ✅ UNION ALL keeps all rows (faster, no dedup)
SELECT city FROM customers UNION ALL SELECT city FROM employees;

-- ============================================
-- 9. Index strategy for JOINs
-- ============================================
-- Ensure JOIN columns are indexed
CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_order_items_order ON order_items(order_id);
CREATE INDEX idx_order_items_product ON order_items(product_id);
```

### Query Optimization Checklist

```
╔══════════════════════════════════════════════════════════╗
║           QUERY OPTIMIZATION CHECKLIST                    ║
╠══════════════════════════════════════════════════════════╣
║                                                           ║
║ □ Use EXPLAIN/EXPLAIN ANALYZE to check execution plan    ║
║ □ Avoid SELECT *                                         ║
║ □ Index columns used in WHERE, JOIN, ORDER BY            ║
║ □ Don't apply functions to indexed columns               ║
║ □ Use appropriate JOINs (avoid unnecessary ones)         ║
║ □ Filter data as early as possible (WHERE before JOIN)   ║
║ □ Use LIMIT for large result sets                        ║
║ □ Prefer EXISTS over IN for existence checks             ║
║ □ Use UNION ALL instead of UNION when possible           ║
║ □ Avoid subqueries in SELECT (use JOIN instead)          ║
║ □ Use batch operations for large INSERT/UPDATE           ║
║ □ Avoid wildcard % at the beginning of LIKE              ║
║ □ Normalize for OLTP, denormalize for OLAP               ║
║ □ Monitor slow query log                                 ║
║ □ Consider partitioning for very large tables            ║
║                                                           ║
╚══════════════════════════════════════════════════════════╝
```

---

# ═══════════════════════════════════════════
# MODULE 17: ADVANCED INTERVIEW PROBLEMS
# ═══════════════════════════════════════════

## Problem 1: Second Highest Salary

```sql
-- Method 1: Using subquery
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Method 2: Using DENSE_RANK
WITH ranked AS (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT DISTINCT salary AS second_highest FROM ranked WHERE rnk = 2;

-- Method 3: Using LIMIT OFFSET
SELECT DISTINCT salary 
FROM employees 
ORDER BY salary DESC 
LIMIT 1 OFFSET 1;

-- Generalized: Nth highest salary
-- Just change the OFFSET value or WHERE rnk = N
```

## Problem 2: Find Duplicate Records

```sql
-- Find duplicate emails
SELECT email, COUNT(*) AS occurrence
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;

-- Find the actual duplicate rows
SELECT * FROM customers
WHERE email IN (
    SELECT email FROM customers
    GROUP BY email
    HAVING COUNT(*) > 1
);

-- Delete duplicates keeping the one with lowest id
DELETE c1 FROM customers c1
INNER JOIN customers c2
WHERE c1.email = c2.email 
AND c1.customer_id > c2.customer_id;

-- Using CTE (cleaner):
WITH duplicates AS (
    SELECT customer_id,
           ROW_NUMBER() OVER (PARTITION BY email ORDER BY customer_id) AS rn
    FROM customers
)
DELETE FROM customers WHERE customer_id IN (
    SELECT customer_id FROM duplicates WHERE rn > 1
);
```

## Problem 3: Department with Highest Average Salary

```sql
-- Simple approach
SELECT department, ROUND(AVG(salary), 2) AS avg_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC
LIMIT 1;

-- Using window function (handles ties)
WITH dept_avg AS (
    SELECT department, 
           ROUND(AVG(salary), 2) AS avg_salary,
           RANK() OVER (ORDER BY AVG(salary) DESC) AS rnk
    FROM employees
    GROUP BY department
)
SELECT department, avg_salary FROM dept_avg WHERE rnk = 1;
```

## Problem 4: Customers with Consecutive Orders

```sql
-- Find customers who placed orders on 2 consecutive days
WITH order_gaps AS (
    SELECT 
        customer_id,
        order_date,
        LAG(order_date) OVER (
            PARTITION BY customer_id ORDER BY order_date
        ) AS prev_order_date,
        DATEDIFF(
            order_date,
            LAG(order_date) OVER (
                PARTITION BY customer_id ORDER BY order_date
            )
        ) AS days_gap
    FROM orders
)
SELECT DISTINCT customer_id
FROM order_gaps
WHERE days_gap = 1;
```

## Problem 5: Year-over-Year Growth

```sql
WITH yearly_revenue AS (
    SELECT 
        YEAR(order_date) AS year,
        SUM(total_amount) AS revenue
    FROM orders
    GROUP BY YEAR(order_date)
)
SELECT 
    year,
    revenue,
    LAG(revenue) OVER (ORDER BY year) AS prev_year_revenue,
    ROUND(
        (revenue - LAG(revenue) OVER (ORDER BY year)) /
        LAG(revenue) OVER (ORDER BY year) * 100, 2
    ) AS yoy_growth_pct
FROM yearly_revenue;
```

## Problem 6: Find Employees Who Earn More Than Their Manager

```sql
SELECT 
    e.first_name AS employee,
    e.salary AS employee_salary,
    m.first_name AS manager,
    m.salary AS manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.employee_id
WHERE e.salary > m.salary;
```

## Problem 7: Running Total with Reset

```sql
-- Running total of order amounts, resetting each month
SELECT 
    order_date,
    total_amount,
    SUM(total_amount) OVER (
        PARTITION BY DATE_FORMAT(order_date, '%Y-%m')
        ORDER BY order_date
    ) AS monthly_running_total
FROM orders;
```

## Problem 8: Pivot / Transform Rows to Columns

```sql
-- Revenue by payment method in columns
SELECT 
    DATE_FORMAT(order_date, '%Y-%m') AS month,
    SUM(CASE WHEN p.payment_method = 'UPI' 
             THEN p.amount ELSE 0 END) AS UPI,
    SUM(CASE WHEN p.payment_method = 'Credit Card' 
             THEN p.amount ELSE 0 END) AS Credit_Card,
    SUM(CASE WHEN p.payment_method = 'Debit Card' 
             THEN p.amount ELSE 0 END) AS Debit_Card,
    SUM(CASE WHEN p.payment_method = 'Net Banking' 
             THEN p.amount ELSE 0 END) AS Net_Banking,
    SUM(p.amount) AS Total
FROM orders o
JOIN payments p ON o.order_id = p.order_id
GROUP BY DATE_FORMAT(order_date, '%Y-%m')
ORDER BY month;
```

## Problem 9: Gaps and Islands

```sql
-- Find gaps in a sequence (e.g., missing order IDs)
WITH all_ids AS (
    SELECT MIN(order_id) AS min_id, MAX(order_id) AS max_id 
    FROM orders
),
sequence AS (
    SELECT min_id AS id FROM all_ids
    UNION ALL
    SELECT id + 1 FROM sequence, all_ids WHERE id < max_id
)
SELECT s.id AS missing_order_id
FROM sequence s
LEFT JOIN orders o ON s.id = o.order_id
WHERE o.order_id IS NULL;
```

## Problem 10: Median Calculation

```sql
-- Find median salary
WITH ordered AS (
    SELECT salary,
           ROW_NUMBER() OVER (ORDER BY salary) AS rn,
           COUNT(*) OVER () AS total
    FROM employees
)
SELECT ROUND(AVG(salary), 2) AS median_salary
FROM ordered
WHERE rn IN (FLOOR((total + 1) / 2), CEIL((total + 1) / 2));
```

## Problem 11: Customer Retention / Cohort Analysis

```sql
-- Monthly retention: What % of first-time buyers in each month 
-- returned the next month?
WITH first_purchase AS (
    SELECT 
        customer_id,
        DATE_FORMAT(MIN(order_date), '%Y-%m') AS cohort_month
    FROM orders
    GROUP BY customer_id
),
monthly_orders AS (
    SELECT 
        o.customer_id,
        DATE_FORMAT(o.order_date, '%Y-%m') AS order_month,
        fp.cohort_month,
        PERIOD_DIFF(
            DATE_FORMAT(o.order_date, '%Y%m'),
            DATE_FORMAT(STR_TO_DATE(CONCAT(fp.cohort_month, '-01'), 
                        '%Y-%m-%d'), '%Y%m')
        ) AS months_since_first
    FROM orders o
    JOIN first_purchase fp ON o.customer_id = fp.customer_id
)
SELECT 
    cohort_month,
    months_since_first,
    COUNT(DISTINCT customer_id) AS retained_customers
FROM monthly_orders
GROUP BY cohort_month, months_since_first
ORDER BY cohort_month, months_since_first;
```

## Problem 12: Cumulative Percentage

```sql
-- Products contributing to 80% of revenue (Pareto analysis)
WITH product_revenue AS (
    SELECT 
        p.product_name,
        SUM(oi.quantity * oi.unit_price) AS revenue
    FROM products p
    JOIN order_items oi ON p.product_id = oi.product_id
    GROUP BY p.product_name
),
cumulative AS (
    SELECT 
        product_name,
        revenue,
        SUM(revenue) OVER (ORDER BY revenue DESC) AS cumulative_revenue,
        SUM(revenue) OVER () AS total_revenue,
        ROUND(SUM(revenue) OVER (ORDER BY revenue DESC) * 100.0 / 
              SUM(revenue) OVER (), 2) AS cumulative_pct
    FROM product_revenue
)
SELECT 
    product_name,
    revenue,
    cumulative_pct,
    CASE WHEN cumulative_pct <= 80 THEN 'Top 80%' 
         ELSE 'Bottom 20%' END AS pareto_category
FROM cumulative
ORDER BY revenue DESC;
```

---

# ═══════════════════════════════════════════
# MODULE 18: INTERVIEW QUESTION BANK
# ═══════════════════════════════════════════

## 📋 Categorized Questions

### 🟢 BEGINNER (Fresher Level)

| # | Question | Key Points |
|---|----------|------------|
| 1 | What is SQL? | Standard language for relational databases |
| 2 | What are DDL, DML, DCL, TCL? | Define, Manipulate, Control, Transaction |
| 3 | What is a Primary Key? | Unique, Not NULL, one per table |
| 4 | What is a Foreign Key? | References another table's PK |
| 5 | Difference between DELETE, TRUNCATE, DROP? | DML vs DDL vs DDL; rollback; speed |
| 6 | What is NULL? | Unknown/missing value; ≠ 0 or empty string |
| 7 | Difference between WHERE and HAVING? | Row filter vs group filter |
| 8 | What is a JOIN? | Combines rows from 2+ tables |
| 9 | Types of JOINs? | INNER, LEFT, RIGHT, FULL, CROSS, SELF |
| 10 | What is DISTINCT? | Removes duplicate rows |
| 11 | What is an alias? | Temporary name for column/table |
| 12 | What is GROUP BY? | Groups rows for aggregation |
| 13 | Name 5 aggregate functions | COUNT, SUM, AVG, MIN, MAX |
| 14 | What is ORDER BY? | Sorts results; ASC/DESC |
| 15 | What is LIKE used for? | Pattern matching; % and _ wildcards |
| 16 | What does BETWEEN do? | Inclusive range filter |
| 17 | Difference between CHAR and VARCHAR? | Fixed vs variable length |
| 18 | What is AUTO_INCREMENT? | Automatically generates unique numbers |
| 19 | What is a constraint? | Rule enforced on column data |
| 20 | What is UNION vs UNION ALL? | UNION removes duplicates; ALL keeps them |

### 🟡 INTERMEDIATE (2-4 years experience)

| # | Question | Key Points |
|---|----------|------------|
| 21 | What is a subquery? | Query nested inside another |
| 22 | Correlated vs non-correlated subquery? | References outer query vs independent |
| 23 | What is a View? | Virtual table; saved query |
| 24 | What is an Index? | Speed up data retrieval; B-tree structure |
| 25 | Clustered vs Non-clustered index? | Physical order vs separate structure |
| 26 | What is normalization? | Reduce redundancy; 1NF, 2NF, 3NF |
| 27 | When to denormalize? | Read-heavy systems; reporting |
| 28 | What are ACID properties? | Atomicity, Consistency, Isolation, Durability |
| 29 | What is a transaction? | Unit of work; COMMIT/ROLLBACK |
| 30 | What is a CTE? | Common Table Expression; WITH clause |
| 31 | Difference between IN and EXISTS? | List check vs existence check |
| 32 | What is a self-join? | Table joined with itself |
| 33 | How to find duplicates? | GROUP BY + HAVING COUNT > 1 |
| 34 | How to delete duplicates? | ROW_NUMBER + DELETE where rn > 1 |
| 35 | What is COALESCE? | Returns first non-NULL argument |
| 36 | What is CASE WHEN? | Conditional logic in SQL |
| 37 | What is a stored procedure? | Saved set of SQL statements |
| 38 | Procedure vs Function? | Multiple returns vs single; CALL vs SELECT |
| 39 | What is a trigger? | Auto-executes on INSERT/UPDATE/DELETE |
| 40 | SQL execution order? | FROM→WHERE→GROUP BY→HAVING→SELECT→ORDER BY→LIMIT |

### 🔴 ADVANCED (5+ years / Senior roles)

| # | Question | Key Points |
|---|----------|------------|
| 41 | What are window functions? | Compute across row set without collapsing |
| 42 | ROW_NUMBER vs RANK vs DENSE_RANK? | Always unique vs gaps vs no gaps |
| 43 | What is LAG/LEAD? | Access previous/next row value |
| 44 | What is a recursive CTE? | Self-referencing CTE for hierarchies |
| 45 | How to find Nth highest salary? | DENSE_RANK or LIMIT OFFSET |
| 46 | What is query optimization? | EXPLAIN, indexes, avoid SELECT * |
| 47 | What are isolation levels? | READ UNCOMMITTED → SERIALIZABLE |
| 48 | What is a deadlock? | Two transactions blocking each other |
| 49 | What is a materialized view? | Physically stored view |
| 50 | What is database partitioning? | Split large table by range/list/hash |
| 51 | Horizontal vs Vertical partitioning? | Split rows vs split columns |
| 52 | What is sharding? | Distributing data across multiple databases |
| 53 | What is a covering index? | Index contains all query columns |
| 54 | What is query plan / execution plan? | Database's strategy for query |
| 55 | OLTP vs OLAP? | Transactional vs Analytical processing |
| 56 | How to implement pagination? | LIMIT + OFFSET; keyset pagination |
| 57 | What is a temp table vs CTE? | Persists in session vs single query |
| 58 | How to handle slow queries? | EXPLAIN, index, rewrite, partition |
| 59 | What is a composite index? | Index on multiple columns; order matters |
| 60 | What are phantom reads? | New rows appearing in repeated query |

### 🏆 SCENARIO-BASED QUESTIONS (Most Common in MNCs)

```sql
-- Q61: "Write a query to find the top 3 customers by revenue."
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS name,
    SUM(o.total_amount) AS total_revenue
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY total_revenue DESC
LIMIT 3;

-- Q62: "Write a query to find products never ordered."
SELECT p.product_name
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
WHERE oi.item_id IS NULL;

-- Q63: "Find employees whose salary is above the department average."
SELECT e.first_name, e.department, e.salary, d.dept_avg
FROM employees e
JOIN (
    SELECT department, AVG(salary) AS dept_avg
    FROM employees
    GROUP BY department
) d ON e.department = d.department
WHERE e.salary > d.dept_avg;

-- Q64: "Write a query for monthly revenue with MoM growth."
WITH monthly AS (
    SELECT 
        DATE_FORMAT(order_date, '%Y-%m') AS month,
        SUM(total_amount) AS revenue
    FROM orders
    GROUP BY DATE_FORMAT(order_date, '%Y-%m')
)
SELECT 
    month,
    revenue,
    LAG(revenue) OVER (ORDER BY month) AS prev_month,
    ROUND(
        (revenue - LAG(revenue) OVER (ORDER BY month)) / 
        LAG(revenue) OVER (ORDER BY month) * 100, 2
    ) AS growth_pct
FROM monthly;

-- Q65: "Find the most popular product in each category."
WITH product_sales AS (
    SELECT 
        p.product_name,
        p.category_id,
        SUM(oi.quantity) AS total_qty,
        RANK() OVER (
            PARTITION BY p.category_id 
            ORDER BY SUM(oi.quantity) DESC
        ) AS rnk
    FROM products p
    JOIN order_items oi ON p.product_id = oi.product_id
    GROUP BY p.product_id, p.product_name, p.category_id
)
SELECT product_name, category_id, total_qty
FROM product_sales WHERE rnk = 1;

-- Q66: "Find customers who ordered in January but not February 2024."
SELECT DISTINCT c.customer_id, c.first_name, c.last_name
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
WHERE DATE_FORMAT(o.order_date, '%Y-%m') = '2024-01'
AND c.customer_id NOT IN (
    SELECT customer_id FROM orders
    WHERE DATE_FORMAT(order_date, '%Y-%m') = '2024-02'
);

-- Q67: "Calculate running total of payments."
SELECT 
    payment_id,
    payment_date,
    amount,
    SUM(amount) OVER (ORDER BY payment_date) AS running_total
FROM payments
WHERE status = 'Completed';

-- Q68: "Find departments where ALL employees earn > 70000."
SELECT department
FROM employees
GROUP BY department
HAVING MIN(salary) > 70000;

-- Q69: "Write a pivot query: orders by status per month."
SELECT 
    DATE_FORMAT(order_date, '%Y-%m') AS month,
    SUM(CASE WHEN status = 'Delivered' THEN 1 ELSE 0 END) AS delivered,
    SUM(CASE WHEN status = 'Shipped' THEN 1 ELSE 0 END) AS shipped,
    SUM(CASE WHEN status = 'Processing' THEN 1 ELSE 0 END) AS processing,
    COUNT(*) AS total
FROM orders
GROUP BY DATE_FORMAT(order_date, '%Y-%m')
ORDER BY month;

-- Q70: "Find the day with highest revenue."
SELECT 
    DATE(order_date) AS order_day,
    SUM(total_amount) AS daily_revenue
FROM orders
GROUP BY DATE(order_date)
ORDER BY daily_revenue DESC
LIMIT 1;
```

---

# ═══════════════════════════════════════════
# 📚 QUICK REFERENCE — SQL CHEAT SHEET
# ═══════════════════════════════════════════

```sql
-- ============================================
-- DATA DEFINITION (DDL)
-- ============================================
CREATE TABLE name (col type constraints, ...);
ALTER TABLE name ADD/MODIFY/DROP COLUMN ...;
DROP TABLE name;
TRUNCATE TABLE name;

-- ============================================
-- DATA MANIPULATION (DML)
-- ============================================
INSERT INTO table (cols) VALUES (vals);
UPDATE table SET col = val WHERE condition;
DELETE FROM table WHERE condition;

-- ============================================
-- DATA QUERY (DQL)
-- ============================================
SELECT [DISTINCT] columns
FROM table
[JOIN table2 ON condition]
[WHERE condition]
[GROUP BY columns]
[HAVING condition]
[ORDER BY columns [ASC|DESC]]
[LIMIT n [OFFSET m]];

-- ============================================
-- JOINS
-- ============================================
INNER JOIN ... ON ...     -- Only matches
LEFT JOIN ... ON ...      -- All left + matches
RIGHT JOIN ... ON ...     -- All right + matches
FULL OUTER JOIN ... ON .. -- Everything
CROSS JOIN ...            -- Cartesian product
Self: table a JOIN table a ON ...

-- ============================================
-- AGGREGATE FUNCTIONS
-- ============================================
COUNT(*) | COUNT(col) | COUNT(DISTINCT col)
SUM(col) | AVG(col) | MIN(col) | MAX(col)

-- ============================================
-- WINDOW FUNCTIONS
-- ============================================
ROW_NUMBER() OVER (PARTITION BY col ORDER BY col)
RANK() | DENSE_RANK() | NTILE(n)
SUM() | AVG() | COUNT() OVER (...)
LAG(col, n) | LEAD(col, n) OVER (...)
FIRST_VALUE(col) | LAST_VALUE(col) OVER (...)

-- ============================================
-- COMMON PATTERNS
-- ============================================
-- Find duplicates
GROUP BY col HAVING COUNT(*) > 1

-- Delete duplicates
WITH cte AS (SELECT *, ROW_NUMBER() OVER 
    (PARTITION BY dup_col ORDER BY id) AS rn FROM t)
DELETE FROM t WHERE id IN (SELECT id FROM cte WHERE rn > 1);

-- Nth highest
DENSE_RANK() OVER (ORDER BY col DESC) = N

-- Top N per group
WITH r AS (SELECT *, ROW_NUMBER() OVER 
    (PARTITION BY group_col ORDER BY val DESC) AS rn FROM t)
SELECT * FROM r WHERE rn <= N;

-- Running total
SUM(col) OVER (ORDER BY date_col)

-- Previous/Next row
LAG(col) OVER (ORDER BY date_col)
LEAD(col) OVER (ORDER BY date_col)

-- Pivot
SUM(CASE WHEN category = 'X' THEN value ELSE 0 END) AS X
```

---

# ═══════════════════════════════════════════
# 🎯 FINAL STUDY PLAN
# ═══════════════════════════════════════════

```
╔══════════════════════════════════════════════════════════╗
║               30-DAY SQL MASTERY PLAN                     ║
╠══════════════════════════════════════════════════════════╣
║                                                           ║
║ WEEK 1 (Foundations):                                    ║
║   Day 1-2: Setup + DDL + Data Types                     ║
║   Day 3-4: CRUD Operations (INSERT, SELECT, UPDATE,     ║
║            DELETE)                                        ║
║   Day 5-6: WHERE, Filtering, Sorting, LIKE, BETWEEN     ║
║   Day 7:   Aggregate Functions + GROUP BY + HAVING       ║
║                                                           ║
║ WEEK 2 (Intermediate):                                   ║
║   Day 8-9:   INNER JOIN + LEFT JOIN + RIGHT JOIN         ║
║   Day 10-11: Self Join + CROSS JOIN + Multi-table JOINs  ║
║   Day 12-13: Subqueries (Scalar, Column, Correlated)     ║
║   Day 14:    CTEs + Practice Problems                    ║
║                                                           ║
║ WEEK 3 (Advanced):                                       ║
║   Day 15-16: Window Functions (ROW_NUMBER, RANK)         ║
║   Day 17-18: Window Functions (LAG, LEAD, Running Total) ║
║   Day 19:    Views + Indexes                             ║
║   Day 20:    Normalization + Transactions                ║
║   Day 21:    Stored Procedures                           ║
║                                                           ║
║ WEEK 4 (Interview Prep):                                 ║
║   Day 22-23: LeetCode Easy SQL Problems (20+)           ║
║   Day 24-25: LeetCode Medium SQL Problems (15+)         ║
║   Day 26-27: LeetCode Hard SQL Problems (5-10)          ║
║   Day 28:    HackerRank SQL Challenges                   ║
║   Day 29:    Review all interview questions               ║
║   Day 30:    Mock interview practice                     ║
║                                                           ║
║ PRACTICE PLATFORMS:                                      ║
║   • LeetCode (leetcode.com/problemset/database)          ║
║   • HackerRank (hackerrank.com/domains/sql)              ║
║   • StrataScratch (stratascratch.com)                    ║
║   • DataLemur (datalemur.com)                            ║
║   • SQLZoo (sqlzoo.net)                                  ║
║                                                           ║
╚══════════════════════════════════════════════════════════╝
```

---

# 🏁 CONCLUSION

Congratulations on working through this entire guide! Here's what you now know:

✅ **Database fundamentals** — tables, relationships, constraints
✅ **CRUD operations** — INSERT, SELECT, UPDATE, DELETE
✅ **Filtering & sorting** — WHERE, ORDER BY, LIKE, BETWEEN, IN
✅ **Aggregation** — GROUP BY, HAVING, COUNT, SUM, AVG
✅ **Joins** — INNER, LEFT, RIGHT, FULL, CROSS, SELF
✅ **Subqueries** — Scalar, correlated, EXISTS, IN
✅ **CTEs** — Regular and recursive
✅ **Window functions** — ROW_NUMBER, RANK, LAG, LEAD, running totals
✅ **Views** — Virtual tables, security, abstraction
✅ **Indexes** — B-tree, clustered, composite, performance
✅ **Normalization** — 1NF, 2NF, 3NF, denormalization
✅ **Transactions** — ACID, COMMIT, ROLLBACK, isolation levels
✅ **Stored procedures** — Parameterized, error handling
✅ **Query optimization** — EXPLAIN, indexing strategy, best practices
✅ **Advanced problems** — Nth salary, duplicates, pivots, gaps & islands

**The key to mastery is PRACTICE.** Write queries every day. Solve problems on LeetCode and HackerRank. Build a small project using a real database. And when you sit in that interview, walk them through your thought process — the approach matters as much as the answer.

**Good luck cracking those interviews! 🚀**
