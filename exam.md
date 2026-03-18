# 🗄️ Final Exam — Database Fundamentals, MySQL, PostgreSQL & ACID
### Modules by Eko Kurniawan Khannedy
### Issued by: Senior Lead Developer / Database Architect

---

> **TO:** Junior Database Developer (You)
> **FROM:** Senior Database Architect
> **SUBJECT:** Task Assignment — `FinTrack` Banking & Finance System
> **PRIORITY:** 🔴 CRITICAL — Gateway to all backend modules
>
> We're onboarding you to our core financial platform team. Before you touch a single line of
> application code, I need to know you can design, build, and reason about databases correctly.
>
> Databases are not forgiving. A wrong schema design breaks everything. A missing transaction
> causes money to disappear. A forgotten index brings down production under load.
>
> This assignment is called **FinTrack** — a simplified banking and transaction system. You will
> design it, build it in MySQL, rebuild it in PostgreSQL, and then prove it satisfies ACID guarantees
> through real transaction scenarios.
>
> Everything in this spec maps directly to a concept from the four modules you've studied. There
> are no trick questions — only proof that you understand what you learned.
>
> Read the entire spec first. Then execute it in order. Do not skip sections.
>
> — Senior Database Architect

---

## 📋 Competency Coverage Map

| Section | Module | Competency |
|---|---|---|
| 1 | Belajar Basis Data | Database concepts, goals, operations (CRUD) |
| 2 | Belajar Basis Data | Sistem Basis Data, DDL vs DML, components |
| 3 | Belajar Basis Data | Entity, Attribute, Relationship, ERD |
| 4 | Belajar Basis Data | Kardinalitas: 1:1, 1:M, M:M |
| 5 | Belajar Basis Data | Weak Entity, Sub Entity, Unary, Multi-Entity, Redundant Relationship |
| 6 | Belajar Basis Data | Normalisasi (1NF, 2NF, 3NF) & Denormalisasi |
| 7 | MySQL Database | Database creation, tipe data, table DDL |
| 8 | MySQL Database | Insert, Select, Where, Update, Delete, Primary Key |
| 9 | MySQL Database | Auto Increment, NULL, DEFAULT, String/Date functions |
| 10 | MySQL Database | Control Flow (IF, CASE), Aggregate Functions |
| 11 | MySQL Database | GROUP BY, HAVING, ORDER BY, LIMIT, OFFSET |
| 12 | MySQL Database | Table Relationship, Foreign Key, JOIN types |
| 13 | MySQL Database | Subquery, UNION, Index, Constraint (UNIQUE, CHECK) |
| 14 | MySQL Database | Transaction (START, COMMIT, ROLLBACK), Locking |
| 15 | PostgreSQL Database | Database, Table DDL, Data Types (SERIAL, ENUM) |
| 16 | PostgreSQL Database | DML: INSERT RETURNING, UPDATE, DELETE |
| 17 | PostgreSQL Database | WHERE operators, ORDER BY, LIMIT/OFFSET |
| 18 | PostgreSQL Database | Aggregate, GROUP BY, HAVING |
| 19 | PostgreSQL Database | Constraint (UNIQUE, CHECK), Index, Full-Text Search |
| 20 | PostgreSQL Database | Foreign Key, Behavior (CASCADE, SET NULL, RESTRICT) |
| 21 | PostgreSQL Database | JOIN (INNER, LEFT, RIGHT, FULL), Subquery |
| 22 | PostgreSQL Database | Set Operators (UNION, UNION ALL, INTERSECT, EXCEPT) |
| 23 | PostgreSQL Database | Transaction, Locking, Deadlock awareness |
| 24 | PostgreSQL Database | Schema, User Management, Backup & Restore |
| 25 | Database ACID | Atomicity, Consistency, Isolation, Durability |

---

## 🏗️ Project: `FinTrack` — Banking & Finance System

FinTrack is a simplified financial platform that manages customers, bank accounts, fund transfers, loans, and transaction history. You will build this system from the ground up: design first, then MySQL implementation, then PostgreSQL implementation, and finally ACID verification.

---

## 📁 File & Folder Structure

Submit your work organized as follows:

```
fintrack/
├── design/
│   ├── 01_erd_description.md        ← ERD narrative (entities, attributes, relationships)
│   ├── 02_normalization.md          ← Normalization walkthrough (1NF → 3NF)
│   └── 03_erd_diagram.txt           ← ASCII or PlantUML ERD diagram
│
├── mysql/
│   ├── 01_setup.sql                 ← Database + all tables
│   ├── 02_seed_data.sql             ← Insert sample data
│   ├── 03_queries.sql               ← All SELECT/DML queries
│   ├── 04_functions_aggregates.sql  ← Functions, aggregates, GROUP BY
│   ├── 05_joins_subqueries.sql      ← JOINs, subqueries, UNION
│   ├── 06_indexes_constraints.sql   ← Indexes and constraints
│   └── 07_transactions.sql         ← Transaction and locking demos
│
├── postgresql/
│   ├── 01_setup.sql                 ← Database + schema + all tables
│   ├── 02_seed_data.sql             ← Insert sample data
│   ├── 03_queries.sql               ← All SELECT/DML queries
│   ├── 04_aggregates_fts.sql        ← Aggregates, Full-Text Search
│   ├── 05_joins_subqueries.sql      ← JOINs, subqueries, Set Operators
│   ├── 06_indexes_constraints.sql   ← Indexes and constraints
│   ├── 07_transactions.sql         ← Transactions, locking, deadlock demo
│   └── 08_user_schema_backup.sql   ← Schema, user management, backup commands
│
└── acid/
    └── acid_scenarios.sql           ← All 4 ACID proofs using MySQL
```

---

## ═══════════════════════════════════════
## PART 1 — DATABASE DESIGN
### File: `design/`
## ═══════════════════════════════════════

This part tests your understanding from **Belajar Basis Data**.

---

### Section 1 — Database Concepts (`design/01_erd_description.md`)

In this file, answer the following in your own words (2–4 sentences each):

**1.1 — What is a Database?**
Explain the difference between just saving files to a disk and having a proper Basis Data (database). Include at least two of the 7 goals of a database (Speed, Space, Accuracy, Availability, Completeness, Security, Shareability).

**1.2 — What is a DBMS?**
Explain what a Sistem Basis Data (Database Management System) is, and list its 5 components (Hardware, OS, DB App, User, Other Apps).

**1.3 — DDL vs DML**
Explain the difference between DDL and DML. Give one example of a DDL command and one DML command that you will use in this project.

**1.4 — CRUD Operations**
List and explain each operation in CRUD. Map each to its corresponding SQL command.

---

### Section 2 — ERD Design (`design/01_erd_description.md` continued)

Design an ERD for the FinTrack system. Your ERD must include the following entities:

**Required Entities:**

| Entity | Description | Attribute Key |
|---|---|---|
| `Customer` | A bank customer | `customer_id` |
| `Account` | A bank account (savings/checking) | `account_number` |
| `Transaction` | A financial transaction (debit/credit) | `transaction_id` |
| `Loan` | A loan application | `loan_id` |
| `Branch` | A bank branch | `branch_id` |
| `Employee` | A bank employee | `employee_id` |
| `Address` | A customer's address | `address_id` |

**Required Additional Attributes (not exhaustive — use your judgment):**

- `Customer`: name, email, phone, date_of_birth, created_at
- `Account`: balance, account_type (savings/checking/deposit), status, opened_at
- `Transaction`: amount, type (debit/credit/transfer), description, transacted_at
- `Loan`: principal_amount, interest_rate, term_months, status (pending/approved/rejected/paid), applied_at
- `Branch`: name, city, address
- `Employee`: name, position, salary, hired_at
- `Address`: street, city, province, postal_code

**Required Relationships with Correct Cardinality:**

| Relationship | Entities | Cardinality | Notes |
|---|---|---|---|
| `has` | Customer → Account | One to Many | 1 customer can have many accounts |
| `records` | Account → Transaction | One to Many | 1 account can have many transactions |
| `applies for` | Customer → Loan | One to Many | 1 customer can have many loans |
| `approved by` | Employee → Loan | Many to One | many loans can be approved by 1 employee |
| `belongs to` | Account → Branch | Many to One | many accounts belong to 1 branch |
| `works at` | Employee → Branch | Many to One | many employees work at 1 branch |
| `has address` | Customer → Address | One to One | 1 customer has 1 primary address |
| `refers` | Customer → Customer | Unary | referral/member-get-member system |
| `transfers to` | Transaction (involves two Accounts) | Multi-Entity | a transfer involves sender + receiver account |

**Deliverables:**
- Written description of each entity and its attributes
- Written description of each relationship and its cardinality with justification
- An ASCII table-style or PlantUML ERD diagram in `design/03_erd_diagram.txt`

> **Tip for PlantUML:** Use https://www.plantuml.com/plantuml/uml/ to render your diagram.
> Example syntax:
> ```
> @startuml
> entity Customer { * customer_id : VARCHAR <<PK>> }
> entity Account { * account_number : VARCHAR <<PK>> }
> Customer ||--o{ Account : "has"
> @enduml
> ```

---

### Section 3 — Normalization (`design/02_normalization.md`)

**The Problem Table (Unnormalized):**

Imagine we have this raw flat table called `raw_transactions`:

```
raw_transactions
-----------------
transaction_id | customer_name | customer_email | account_number | account_type |
branch_name | branch_city | amount | transaction_type | transacted_at |
employee_name | employee_position | loan_id | loan_amount | loan_status
```

**Tasks:**

**3.1 — Identify 1NF Violations**
List at least 2 problems with this table that violate First Normal Form (1NF). Then show the corrected 1NF version.

**3.2 — Apply 2NF**
From your 1NF result, identify partial dependencies (columns that depend on only part of a composite key). Show the decomposed 2NF tables.

**3.3 — Apply 3NF**
From your 2NF result, identify transitive dependencies. Show the final 3NF decomposed tables. These final tables should closely match the ERD entities you designed in Section 2.

**3.4 — Denormalization Scenario**
Describe one scenario where you might **intentionally denormalize** a table in FinTrack for performance reasons. Which table would you denormalize, what data would you duplicate, and why?

---

## ═══════════════════════════════════════
## PART 2 — MYSQL IMPLEMENTATION
### File: `mysql/`
## ═══════════════════════════════════════

This part tests your competency from **MySQL Database**.

---

### Section 7 — Setup: Database, Tables, Data Types (`mysql/01_setup.sql`)

**7.1 — Create the Database**
```sql
-- Create and select the database
CREATE DATABASE fintrack;
USE fintrack;
```

**7.2 — Create all tables based on your ERD design**

Your tables must demonstrate the following MySQL data types:

| Data Type | Used In |
|---|---|
| `INT` / `BIGINT` | IDs, amounts |
| `VARCHAR(n)` | Names, emails, codes |
| `TEXT` | Descriptions, notes |
| `DECIMAL(15,2)` | Money (balance, amount, salary) |
| `ENUM(...)` | Account type, transaction type, loan status, employee position |
| `DATE` | date_of_birth, hired_at |
| `DATETIME` / `TIMESTAMP` | created_at, transacted_at, opened_at |
| `BOOLEAN` | Account active status |

**Required table definitions (minimum):**

```sql
-- 1. branches
CREATE TABLE branches (
  branch_id   INT NOT NULL AUTO_INCREMENT,
  name        VARCHAR(100) NOT NULL,
  city        VARCHAR(100) NOT NULL,
  address     TEXT NOT NULL,
  PRIMARY KEY (branch_id)
) ENGINE InnoDB;

-- 2. customers
CREATE TABLE customers (
  customer_id   INT NOT NULL AUTO_INCREMENT,
  name          VARCHAR(100) NOT NULL,
  email         VARCHAR(150) NOT NULL,
  phone         VARCHAR(20),
  date_of_birth DATE NOT NULL,
  referrer_id   INT,          -- unary relationship (self-reference)
  created_at    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (customer_id)
) ENGINE InnoDB;

-- 3. addresses (one-to-one with customers)
CREATE TABLE addresses ( ... ) ENGINE InnoDB;

-- 4. accounts
CREATE TABLE accounts (
  account_number  VARCHAR(20) NOT NULL,
  customer_id     INT NOT NULL,
  branch_id       INT NOT NULL,
  account_type    ENUM('savings','checking','deposit') NOT NULL,
  balance         DECIMAL(15,2) NOT NULL DEFAULT 0.00,
  status          ENUM('active','inactive','frozen') NOT NULL DEFAULT 'active',
  opened_at       DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (account_number)
) ENGINE InnoDB;

-- 5. employees
CREATE TABLE employees ( ... ) ENGINE InnoDB;

-- 6. loans
CREATE TABLE loans ( ... ) ENGINE InnoDB;

-- 7. transactions
-- Must include: from_account, to_account (for transfers), amount, type, description, transacted_at
CREATE TABLE transactions ( ... ) ENGINE InnoDB;
```

> Complete all `...` sections. Ensure every table uses `ENGINE InnoDB`.
> Add `NOT NULL`, `DEFAULT` values, and `AUTO_INCREMENT` where appropriate.

---

### Section 8 — Seed Data & Basic CRUD (`mysql/02_seed_data.sql` + `mysql/03_queries.sql`)

**8.1 — Insert Data** (`mysql/02_seed_data.sql`)

Insert the following minimum dataset:
- 3 branches (Jakarta, Bandung, Surabaya)
- 5 customers (at least 1 with a referrer_id pointing to another customer)
- 5 addresses (one per customer)
- 8 accounts (mix of savings, checking, deposit — some customers have 2 accounts)
- 4 employees across branches
- 3 loans (mix of statuses: pending, approved, rejected)
- 10 transactions (mix of debit, credit, transfer — including transfers between accounts)

Use both single-row and multi-row INSERT syntax:
```sql
-- Single row
INSERT INTO branches (name, city, address) VALUES ('Pusat Jakarta', 'Jakarta', 'Jl. Sudirman No. 1');

-- Multiple rows at once
INSERT INTO customers (name, email, phone, date_of_birth) VALUES
  ('Budi Santoso', 'budi@mail.com', '081234567890', '1990-05-15'),
  ('Siti Rahayu', 'siti@mail.com', '082345678901', '1985-08-20'),
  ...;
```

**8.2 — Basic Queries** (`mysql/03_queries.sql`)

Write and comment each of these queries:

```sql
-- 8.2.1: Select all customers
SELECT * FROM customers;

-- 8.2.2: Select only name and email columns from customers
SELECT name, email FROM customers;

-- 8.2.3: Find accounts with balance > 5,000,000
SELECT * FROM accounts WHERE balance > 5000000;

-- 8.2.4: Find all savings accounts
SELECT * FROM accounts WHERE account_type = 'savings';

-- 8.2.5: Find customers born after 1990
SELECT * FROM customers WHERE date_of_birth > '1990-01-01';

-- 8.2.6: Update a customer's phone number
UPDATE customers SET phone = '089999999999' WHERE customer_id = 1;

-- 8.2.7: Deactivate an account
UPDATE accounts SET status = 'inactive' WHERE account_number = 'ACC001';

-- 8.2.8: Delete a rejected loan
DELETE FROM loans WHERE status = 'rejected';

-- 8.2.9: Select with multiple WHERE conditions (AND/OR)
-- Find active savings accounts with balance between 1,000,000 and 10,000,000
SELECT * FROM accounts
WHERE status = 'active'
  AND account_type = 'savings'
  AND balance BETWEEN 1000000 AND 10000000;

-- 8.2.10: Select with LIKE
-- Find customers whose name starts with 'B'
SELECT * FROM customers WHERE name LIKE 'B%';

-- 8.2.11: Select with IS NULL
-- Find customers who have no referrer
SELECT * FROM customers WHERE referrer_id IS NULL;

-- 8.2.12: Select with ORDER BY and LIMIT
-- Get top 3 accounts by balance
SELECT * FROM accounts ORDER BY balance DESC LIMIT 3;

-- 8.2.13: Select with OFFSET (pagination)
-- Get accounts page 2, 3 per page
SELECT * FROM accounts ORDER BY opened_at DESC LIMIT 3 OFFSET 3;
```

---

### Section 9 — Auto Increment, NULL, DEFAULT, Built-in Functions (`mysql/03_queries.sql` continued)

**9.1 — String Functions**
```sql
-- 9.1.1: UPPER and LOWER
SELECT UPPER(name), LOWER(email) FROM customers;

-- 9.1.2: LENGTH of account_number
SELECT account_number, LENGTH(account_number) AS len FROM accounts;

-- 9.1.3: CONCAT full address
SELECT CONCAT(street, ', ', city, ', ', province) AS full_address FROM addresses;

-- 9.1.4: SUBSTRING — extract first 3 chars of account_number
SELECT SUBSTRING(account_number, 1, 3) FROM accounts;

-- 9.1.5: REPLACE in description
SELECT REPLACE(description, 'Transfer', 'TRF') FROM transactions;
```

**9.2 — Date & Time Functions**
```sql
-- 9.2.1: Current timestamp
SELECT NOW(), CURRENT_TIMESTAMP();

-- 9.2.2: Age of customers (years since date_of_birth)
SELECT name, TIMESTAMPDIFF(YEAR, date_of_birth, NOW()) AS age FROM customers;

-- 9.2.3: DATE_FORMAT — format transacted_at
SELECT transaction_id, DATE_FORMAT(transacted_at, '%d %M %Y') AS formatted_date
FROM transactions;

-- 9.2.4: YEAR, MONTH, DAY extraction
SELECT YEAR(transacted_at), MONTH(transacted_at), DAY(transacted_at)
FROM transactions;
```

---

### Section 10 — Control Flow & Aggregate Functions (`mysql/04_functions_aggregates.sql`)

**10.1 — Control Flow**
```sql
-- 10.1.1: IF — label account balance
SELECT account_number,
       balance,
       IF(balance >= 10000000, 'Premium', 'Regular') AS tier
FROM accounts;

-- 10.1.2: CASE — label loan status in Indonesian
SELECT loan_id,
       CASE status
           WHEN 'pending'  THEN 'Menunggu'
           WHEN 'approved' THEN 'Disetujui'
           WHEN 'rejected' THEN 'Ditolak'
           WHEN 'paid'     THEN 'Lunas'
           ELSE 'Tidak Diketahui'
       END AS status_label
FROM loans;

-- 10.1.3: CASE for transaction categorization
SELECT transaction_id,
       amount,
       CASE
           WHEN amount >= 50000000 THEN 'Large'
           WHEN amount >= 10000000 THEN 'Medium'
           ELSE 'Small'
       END AS size_category
FROM transactions;
```

**10.2 — Aggregate Functions**
```sql
-- 10.2.1: COUNT total customers
SELECT COUNT(*) AS total_customers FROM customers;

-- 10.2.2: SUM total balance across all accounts
SELECT SUM(balance) AS total_balance FROM accounts;

-- 10.2.3: AVG loan amount
SELECT AVG(principal_amount) AS avg_loan FROM loans;

-- 10.2.4: MIN and MAX balance
SELECT MIN(balance) AS min_balance, MAX(balance) AS max_balance FROM accounts;

-- 10.2.5: COUNT accounts per customer
SELECT customer_id, COUNT(*) AS account_count
FROM accounts
GROUP BY customer_id;
```

---

### Section 11 — GROUP BY, HAVING, ORDER BY, LIMIT (`mysql/04_functions_aggregates.sql` continued)

```sql
-- 11.1: Total balance per account_type
SELECT account_type, SUM(balance) AS total
FROM accounts
GROUP BY account_type;

-- 11.2: Average loan amount per status
SELECT status, AVG(principal_amount) AS avg_amount, COUNT(*) AS total
FROM loans
GROUP BY status;

-- 11.3: Branches with more than 2 accounts
SELECT branch_id, COUNT(*) AS num_accounts
FROM accounts
GROUP BY branch_id
HAVING COUNT(*) > 2;

-- 11.4: Top 3 account types by total balance
SELECT account_type, SUM(balance) AS total
FROM accounts
GROUP BY account_type
ORDER BY total DESC
LIMIT 3;

-- 11.5: Monthly transaction volume (group by year-month)
SELECT DATE_FORMAT(transacted_at, '%Y-%m') AS month,
       COUNT(*) AS tx_count,
       SUM(amount) AS total_amount
FROM transactions
GROUP BY DATE_FORMAT(transacted_at, '%Y-%m')
ORDER BY month;
```

---

### Section 12 — Table Relationships, Foreign Keys & JOINs (`mysql/05_joins_subqueries.sql`)

**12.1 — Add Foreign Keys** (`mysql/01_setup.sql` — add after all tables are created)
```sql
-- customers self-reference (unary)
ALTER TABLE customers ADD CONSTRAINT fk_customer_referrer
  FOREIGN KEY (referrer_id) REFERENCES customers(customer_id);

-- addresses → customers (one-to-one)
ALTER TABLE addresses ADD CONSTRAINT fk_address_customer
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id);

-- accounts → customers
ALTER TABLE accounts ADD CONSTRAINT fk_account_customer
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id);

-- accounts → branches
ALTER TABLE accounts ADD CONSTRAINT fk_account_branch
  FOREIGN KEY (branch_id) REFERENCES branches(branch_id);

-- employees → branches
ALTER TABLE employees ADD CONSTRAINT fk_employee_branch
  FOREIGN KEY (branch_id) REFERENCES branches(branch_id);

-- loans → customers
ALTER TABLE loans ADD CONSTRAINT fk_loan_customer
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id);

-- loans → employees (approved_by)
ALTER TABLE loans ADD CONSTRAINT fk_loan_employee
  FOREIGN KEY (approved_by) REFERENCES employees(employee_id);

-- transactions → accounts (from and to)
ALTER TABLE transactions ADD CONSTRAINT fk_tx_from
  FOREIGN KEY (from_account) REFERENCES accounts(account_number);
ALTER TABLE transactions ADD CONSTRAINT fk_tx_to
  FOREIGN KEY (to_account) REFERENCES accounts(account_number);
```

**12.2 — JOIN Queries** (`mysql/05_joins_subqueries.sql`)
```sql
-- 12.2.1: INNER JOIN — customers with their accounts
SELECT c.name, c.email, a.account_number, a.account_type, a.balance
FROM customers c
INNER JOIN accounts a ON c.customer_id = a.customer_id;

-- 12.2.2: LEFT JOIN — customers with or without loans
SELECT c.name, l.loan_id, l.principal_amount, l.status
FROM customers c
LEFT JOIN loans l ON c.customer_id = l.customer_id;

-- 12.2.3: RIGHT JOIN — all branches and their employees (even empty branches)
SELECT b.name AS branch, e.name AS employee
FROM employees e
RIGHT JOIN branches b ON e.branch_id = b.branch_id;

-- 12.2.4: Triple JOIN — transactions with both sender and receiver name
SELECT t.transaction_id,
       t.amount,
       t.type,
       c_from.name AS sender,
       c_to.name   AS receiver
FROM transactions t
JOIN accounts a_from ON t.from_account = a_from.account_number
JOIN customers c_from ON a_from.customer_id = c_from.customer_id
JOIN accounts a_to ON t.to_account = a_to.account_number
JOIN customers c_to ON a_to.customer_id = c_to.customer_id
WHERE t.type = 'transfer';

-- 12.2.5: LEFT JOIN — customers and their referrer name (unary relationship)
SELECT c.name AS customer, r.name AS referred_by
FROM customers c
LEFT JOIN customers r ON c.referrer_id = r.customer_id;
```

---

### Section 13 — Subquery, UNION, Index & Constraints (`mysql/05_joins_subqueries.sql` + `mysql/06_indexes_constraints.sql`)

**13.1 — Subqueries** (`mysql/05_joins_subqueries.sql`)
```sql
-- 13.1.1: Subquery in WHERE — customers with above-average loan amount
SELECT * FROM loans
WHERE principal_amount > (SELECT AVG(principal_amount) FROM loans);

-- 13.1.2: Subquery in FROM — average balance per customer
SELECT customer_id, AVG(balance) AS avg_balance
FROM (SELECT customer_id, balance FROM accounts WHERE status = 'active') AS active_accounts
GROUP BY customer_id;

-- 13.1.3: Correlated subquery — customers who have at least 1 approved loan
SELECT * FROM customers c
WHERE EXISTS (
  SELECT 1 FROM loans l
  WHERE l.customer_id = c.customer_id AND l.status = 'approved'
);
```

**13.2 — UNION** (`mysql/05_joins_subqueries.sql`)
```sql
-- 13.2.1: UNION — combine names from customers and employees
SELECT name, 'Customer' AS role FROM customers
UNION
SELECT name, 'Employee' AS role FROM employees;

-- 13.2.2: UNION ALL — all transactions including duplicates
SELECT transaction_id, amount, 'debit' AS direction
FROM transactions WHERE type = 'debit'
UNION ALL
SELECT transaction_id, amount, 'credit' AS direction
FROM transactions WHERE type = 'credit';
```

**13.3 — Index** (`mysql/06_indexes_constraints.sql`)
```sql
-- 13.3.1: Create index on email for fast customer lookup
CREATE INDEX idx_customer_email ON customers(email);

-- 13.3.2: Create index on account transactions by date
CREATE INDEX idx_tx_date ON transactions(transacted_at);

-- 13.3.3: Composite index on account lookups
CREATE INDEX idx_account_customer_type ON accounts(customer_id, account_type);
```

**13.4 — Constraints** (`mysql/06_indexes_constraints.sql`)
```sql
-- 13.4.1: UNIQUE constraint on customer email
ALTER TABLE customers ADD CONSTRAINT uq_customer_email UNIQUE (email);

-- 13.4.2: CHECK constraint — balance must not go negative
ALTER TABLE accounts ADD CONSTRAINT chk_balance CHECK (balance >= 0);

-- 13.4.3: CHECK constraint — loan interest rate must be between 0 and 100
ALTER TABLE loans ADD CONSTRAINT chk_interest CHECK (interest_rate BETWEEN 0 AND 100);
```

---

### Section 14 — Transactions & Locking (`mysql/07_transactions.sql`)

**14.1 — Successful Transaction (Commit)**
```sql
-- Scenario: Budi transfers Rp 1,000,000 to Siti

START TRANSACTION;

-- Lock both accounts to prevent concurrent modification
SELECT * FROM accounts
WHERE account_number IN ('ACC001', 'ACC002') FOR UPDATE;

-- Debit sender
UPDATE accounts SET balance = balance - 1000000
WHERE account_number = 'ACC001';

-- Credit receiver
UPDATE accounts SET balance = balance + 1000000
WHERE account_number = 'ACC002';

-- Record the transaction
INSERT INTO transactions (from_account, to_account, amount, type, description, transacted_at)
VALUES ('ACC001', 'ACC002', 1000000, 'transfer', 'Transfer dari Budi ke Siti', NOW());

COMMIT;

-- Verify balances changed
SELECT account_number, balance FROM accounts WHERE account_number IN ('ACC001', 'ACC002');
```

**14.2 — Rollback Transaction**
```sql
-- Scenario: Attempted transfer but error occurs midway

START TRANSACTION;

SELECT * FROM accounts WHERE account_number = 'ACC001' FOR UPDATE;

UPDATE accounts SET balance = balance - 5000000 WHERE account_number = 'ACC001';

-- Simulating an error — check balance to confirm it went through within transaction
SELECT account_number, balance FROM accounts WHERE account_number = 'ACC001';

-- Decision: rollback because something went wrong
ROLLBACK;

-- Verify: balance must be unchanged
SELECT account_number, balance FROM accounts WHERE account_number = 'ACC001';
```

**14.3 — Consistency Violation Test**
```sql
-- Scenario: Attempt to set name to NULL (violates NOT NULL constraint)
START TRANSACTION;

UPDATE customers SET name = NULL WHERE customer_id = 1;  -- This should fail
COMMIT;

-- Verify customer name is still intact
SELECT * FROM customers WHERE customer_id = 1;
```

**14.4 — Comment on Isolation and Durability**
```sql
-- In a comment block, explain:
-- ISOLATION: What would happen if two sessions run a transfer simultaneously without FOR UPDATE?
-- DURABILITY: What guarantees that our committed transfers survive a MySQL server crash?
-- Write at least 3 sentences for each.

/*
ISOLATION:
...your explanation here...

DURABILITY:
...your explanation here...
*/
```

---

## ═══════════════════════════════════════
## PART 3 — POSTGRESQL IMPLEMENTATION
### File: `postgresql/`
## ═══════════════════════════════════════

This part tests your competency from **PostgreSQL Database**.

Rebuild the same FinTrack system in PostgreSQL. Note the differences from MySQL:
- Use `SERIAL` instead of `AUTO_INCREMENT`
- Use `SEQUENCE` where manual control is needed
- Use PostgreSQL `ENUM` syntax via `CREATE TYPE`
- `TIMESTAMP` without `DEFAULT CURRENT_TIMESTAMP` — use `DEFAULT NOW()`
- `BOOLEAN` uses `TRUE`/`FALSE` natively
- Queries use `RETURNING` after INSERT/UPDATE/DELETE

---

### Section 15 — PostgreSQL Setup (`postgresql/01_setup.sql`)

**15.1 — Create Database**
```sql
CREATE DATABASE fintrack_pg;
-- connect: \c fintrack_pg
```

**15.2 — Create Custom ENUM Types**
```sql
CREATE TYPE account_type_enum AS ENUM ('savings', 'checking', 'deposit');
CREATE TYPE account_status_enum AS ENUM ('active', 'inactive', 'frozen');
CREATE TYPE tx_type_enum AS ENUM ('debit', 'credit', 'transfer');
CREATE TYPE loan_status_enum AS ENUM ('pending', 'approved', 'rejected', 'paid');
```

**15.3 — Create Tables using SERIAL and PostgreSQL syntax**

```sql
CREATE TABLE branches (
  branch_id  SERIAL PRIMARY KEY,
  name       VARCHAR(100) NOT NULL,
  city       VARCHAR(100) NOT NULL,
  address    TEXT NOT NULL
);

CREATE TABLE customers (
  customer_id   SERIAL PRIMARY KEY,
  name          VARCHAR(100) NOT NULL,
  email         VARCHAR(150) NOT NULL UNIQUE,
  phone         VARCHAR(20),
  date_of_birth DATE NOT NULL,
  referrer_id   INT REFERENCES customers(customer_id),
  created_at    TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Continue with: addresses, accounts, employees, loans, transactions
-- (same structure as MySQL but using PostgreSQL syntax)
```

**15.4 — Add Foreign Keys with Behavior**
```sql
-- accounts → customers with ON DELETE RESTRICT
ALTER TABLE accounts ADD CONSTRAINT fk_acc_customer
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
  ON DELETE RESTRICT ON UPDATE CASCADE;

-- transactions → accounts with ON DELETE SET NULL
ALTER TABLE transactions ADD CONSTRAINT fk_tx_from
  FOREIGN KEY (from_account) REFERENCES accounts(account_number)
  ON DELETE SET NULL;

-- loans → employees, if employee deleted set to NULL
ALTER TABLE loans ADD CONSTRAINT fk_loan_employee
  FOREIGN KEY (approved_by) REFERENCES employees(employee_id)
  ON DELETE SET NULL;
```

> Demonstrate at least 3 different `ON DELETE` behaviors across your foreign keys.

---

### Section 16 — DML with RETURNING (`postgresql/02_seed_data.sql` + `postgresql/03_queries.sql`)

**16.1 — Insert with RETURNING**
```sql
-- Insert customer and get back the generated ID
INSERT INTO customers (name, email, phone, date_of_birth)
VALUES ('Budi Santoso', 'budi@fintrack.id', '081234567890', '1990-05-15')
RETURNING customer_id, name;

-- Insert account and capture its number
INSERT INTO accounts (account_number, customer_id, branch_id, account_type, balance)
VALUES ('PG-ACC001', 1, 1, 'savings', 5000000.00)
RETURNING account_number, balance;
```

**16.2 — Update with RETURNING**
```sql
-- Update balance and see old vs new (using RETURNING)
UPDATE accounts SET balance = balance + 500000
WHERE account_number = 'PG-ACC001'
RETURNING account_number, balance AS new_balance;
```

**16.3 — Delete with RETURNING**
```sql
-- Delete rejected loans and see what was deleted
DELETE FROM loans WHERE status = 'rejected'
RETURNING loan_id, principal_amount;
```

---

### Section 17 — WHERE, ORDER BY, LIMIT/OFFSET (`postgresql/03_queries.sql`)

```sql
-- 17.1: WHERE with ILIKE (case-insensitive LIKE)
SELECT * FROM customers WHERE name ILIKE 'b%';

-- 17.2: WHERE with BETWEEN
SELECT * FROM accounts WHERE balance BETWEEN 1000000 AND 10000000;

-- 17.3: WHERE with IN
SELECT * FROM loans WHERE status IN ('approved', 'pending');

-- 17.4: WHERE with IS NULL
SELECT * FROM customers WHERE referrer_id IS NULL;

-- 17.5: ORDER BY multiple columns
SELECT * FROM accounts ORDER BY account_type ASC, balance DESC;

-- 17.6: LIMIT with OFFSET (pagination)
SELECT * FROM transactions ORDER BY transacted_at DESC LIMIT 5 OFFSET 0;  -- page 1
SELECT * FROM transactions ORDER BY transacted_at DESC LIMIT 5 OFFSET 5;  -- page 2
```

---

### Section 18 — Aggregate Functions, GROUP BY, HAVING (`postgresql/04_aggregates_fts.sql`)

```sql
-- 18.1: Basic aggregates
SELECT
  COUNT(*)                          AS total_accounts,
  SUM(balance)                      AS total_balance,
  AVG(balance)                      AS avg_balance,
  MIN(balance)                      AS min_balance,
  MAX(balance)                      AS max_balance
FROM accounts;

-- 18.2: GROUP BY account type
SELECT account_type, COUNT(*) AS count, SUM(balance) AS total
FROM accounts
GROUP BY account_type;

-- 18.3: HAVING — only types with total > 10,000,000
SELECT account_type, SUM(balance) AS total
FROM accounts
GROUP BY account_type
HAVING SUM(balance) > 10000000;

-- 18.4: GROUP BY month
SELECT
  DATE_TRUNC('month', transacted_at) AS month,
  COUNT(*) AS tx_count,
  SUM(amount) AS volume
FROM transactions
GROUP BY DATE_TRUNC('month', transacted_at)
ORDER BY month;
```

**18.5 — Full-Text Search** (`postgresql/04_aggregates_fts.sql`)
```sql
-- Add a description column to transactions (if not already present)
-- ALTER TABLE transactions ADD COLUMN description TEXT;

-- 18.5.1: Full-text search without index (slow but functional)
SELECT * FROM transactions
WHERE to_tsvector(description) @@ to_tsquery('transfer');

-- 18.5.2: Create Full-Text Search index
CREATE INDEX idx_tx_fts ON transactions USING GIN(to_tsvector('english', description));

-- 18.5.3: Search using AND operator
SELECT * FROM transactions
WHERE to_tsvector('english', description) @@ to_tsquery('transfer & savings');

-- 18.5.4: Search using OR operator
SELECT * FROM transactions
WHERE to_tsvector('english', description) @@ to_tsquery('debit | credit');

-- 18.5.5: Using TSVECTOR column type (alternative approach)
-- Add a tsvector column and auto-populate it
ALTER TABLE transactions ADD COLUMN description_tsv TSVECTOR;
UPDATE transactions SET description_tsv = to_tsvector('english', description);
CREATE INDEX idx_tx_tsvector ON transactions USING GIN(description_tsv);
```

---

### Section 19 — Constraints & Index (`postgresql/06_indexes_constraints.sql`)

**19.1 — UNIQUE Constraint**
```sql
-- Unique email (already done at table creation, but also shown as ALTER)
ALTER TABLE customers ADD CONSTRAINT uq_cust_email UNIQUE (email);

-- Unique account per customer-branch combination
ALTER TABLE accounts ADD CONSTRAINT uq_acc_customer_branch
  UNIQUE (customer_id, branch_id, account_type);
```

**19.2 — CHECK Constraint**
```sql
-- Balance must be >= 0
ALTER TABLE accounts ADD CONSTRAINT chk_balance CHECK (balance >= 0);

-- Loan interest rate between 0 and 30 percent
ALTER TABLE loans ADD CONSTRAINT chk_interest
  CHECK (interest_rate > 0 AND interest_rate <= 30);

-- Transaction amount must be positive
ALTER TABLE transactions ADD CONSTRAINT chk_tx_amount CHECK (amount > 0);
```

**19.3 — Index**
```sql
-- B-Tree index on email
CREATE INDEX idx_cust_email ON customers(email);

-- Composite index for account queries
CREATE INDEX idx_acc_customer ON accounts(customer_id, account_type);

-- B-Tree index on transaction date
CREATE INDEX idx_tx_date ON transactions(transacted_at DESC);

-- Demonstrate: no need for index on PRIMARY KEY (already created)
-- No need for index on UNIQUE constraint columns (already indexed)
```

---

### Section 20 — Foreign Key Behaviors (`postgresql/01_setup.sql` + `postgresql/03_queries.sql`)

Write queries demonstrating each behavior:

```sql
-- 20.1: RESTRICT — try to delete a branch that has accounts → must be rejected
DELETE FROM branches WHERE branch_id = 1;
-- Expected: ERROR: update or delete on table violates foreign key constraint

-- 20.2: CASCADE — delete a customer, their address should also be deleted
-- (set ON DELETE CASCADE on addresses.customer_id first)
DELETE FROM customers WHERE customer_id = 99;
-- Verify: SELECT * FROM addresses WHERE customer_id = 99; → empty

-- 20.3: SET NULL — delete an employee who approved loans → loan.approved_by becomes NULL
DELETE FROM employees WHERE employee_id = 1;
-- Verify: SELECT loan_id, approved_by FROM loans WHERE approved_by IS NULL;

-- 20.4: NO ACTION explanation in comment
/*
NO ACTION: Similar to RESTRICT but the check is deferred until end of transaction.
Useful when within a single transaction you delete the parent and re-insert with new id.
*/
```

---

### Section 21 — JOINs & Subqueries (`postgresql/05_joins_subqueries.sql`)

**21.1 — INNER JOIN**
```sql
SELECT c.name, a.account_number, a.balance
FROM customers c
INNER JOIN accounts a ON c.customer_id = a.customer_id;
```

**21.2 — LEFT JOIN**
```sql
SELECT c.name, l.loan_id, l.status
FROM customers c
LEFT JOIN loans l ON c.customer_id = l.customer_id;
```

**21.3 — RIGHT JOIN**
```sql
SELECT b.name AS branch, COUNT(e.employee_id) AS staff_count
FROM employees e
RIGHT JOIN branches b ON e.branch_id = b.branch_id
GROUP BY b.name;
```

**21.4 — FULL JOIN**
```sql
-- All customers and all loans, showing nulls on both sides
SELECT c.name, l.loan_id, l.principal_amount
FROM customers c
FULL JOIN loans l ON c.customer_id = l.customer_id
WHERE c.customer_id IS NULL OR l.loan_id IS NULL;
```

**21.5 — Subquery in WHERE**
```sql
-- Accounts with above-average balance
SELECT * FROM accounts
WHERE balance > (SELECT AVG(balance) FROM accounts);
```

**21.6 — Subquery in FROM**
```sql
SELECT customer_id, total
FROM (
  SELECT customer_id, SUM(balance) AS total
  FROM accounts
  GROUP BY customer_id
) AS customer_totals
WHERE total > 5000000;
```

---

### Section 22 — Set Operators (`postgresql/05_joins_subqueries.sql`)

```sql
-- 22.1: UNION — names from customers and employees (no duplicates)
SELECT name FROM customers
UNION
SELECT name FROM employees;

-- 22.2: UNION ALL — all names including duplicates
SELECT name FROM customers
UNION ALL
SELECT name FROM employees;

-- Create a temp guest book table to demo INTERSECT/EXCEPT
CREATE TABLE guestbook (name VARCHAR(100), email VARCHAR(150));
INSERT INTO guestbook VALUES
  ('Budi Santoso', 'budi@fintrack.id'),
  ('Stranger User', 'stranger@mail.com');

-- 22.3: INTERSECT — names in both customers and guestbook
SELECT name FROM customers
INTERSECT
SELECT name FROM guestbook;

-- 22.4: EXCEPT — names in customers but NOT in guestbook
SELECT name FROM customers
EXCEPT
SELECT name FROM guestbook;
```

---

### Section 23 — Transactions, Locking & Deadlock (`postgresql/07_transactions.sql`)

**23.1 — Successful Transaction**
```sql
START TRANSACTION;

SELECT * FROM accounts
WHERE account_number IN ('PG-ACC001', 'PG-ACC002') FOR UPDATE;

UPDATE accounts SET balance = balance - 2000000 WHERE account_number = 'PG-ACC001';
UPDATE accounts SET balance = balance + 2000000 WHERE account_number = 'PG-ACC002';

INSERT INTO transactions (from_account, to_account, amount, type, description)
VALUES ('PG-ACC001', 'PG-ACC002', 2000000, 'transfer', 'Monthly transfer')
RETURNING transaction_id;

COMMIT;
```

**23.2 — Rollback**
```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 99000000
WHERE account_number = 'PG-ACC001';

-- Check: does this go below 0?
SELECT balance FROM accounts WHERE account_number = 'PG-ACC001';

ROLLBACK;  -- Undo because balance would go negative

SELECT balance FROM accounts WHERE account_number = 'PG-ACC001'; -- Unchanged
```

**23.3 — Deadlock Explanation**
```sql
-- Write a comment block explaining deadlock in the context of FinTrack:
/*
SCENARIO: DEADLOCK in Fund Transfer
-------------------------------------
Session 1 (Transfer A→B):
  START TRANSACTION;
  SELECT * FROM accounts WHERE account_number = 'PG-ACC001' FOR UPDATE;  -- locks ACC001
  -- (session 2 starts here)
  SELECT * FROM accounts WHERE account_number = 'PG-ACC002' FOR UPDATE;  -- WAITS for ACC002

Session 2 (Transfer B→A):
  START TRANSACTION;
  SELECT * FROM accounts WHERE account_number = 'PG-ACC002' FOR UPDATE;  -- locks ACC002
  SELECT * FROM accounts WHERE account_number = 'PG-ACC001' FOR UPDATE;  -- WAITS for ACC001

Result: Both sessions wait forever → DEADLOCK
PostgreSQL will automatically detect this and kill one of the sessions with:
  ERROR: deadlock detected

Solution: Always lock accounts in a consistent ORDER (e.g., alphabetically by account_number)
to prevent circular wait.
*/
```

---

### Section 24 — Schema, User Management, Backup (`postgresql/08_user_schema_backup.sql`)

**24.1 — Schema**
```sql
-- View current schema
SELECT current_schema();

-- Create separate schemas for different concerns
CREATE SCHEMA reporting;
CREATE SCHEMA audit;

-- Create a table in the reporting schema
CREATE TABLE reporting.monthly_summary (
  month       DATE,
  total_tx    INT,
  total_volume DECIMAL(20,2)
);

-- Switch schema and create table there
SET search_path TO reporting;
CREATE TABLE reporting.branch_performance ( ... );

-- Access table with schema prefix
SELECT * FROM reporting.monthly_summary;
```

**24.2 — User Management**
```sql
-- Create a read-only user for analysts
CREATE USER fintrack_analyst WITH PASSWORD 'analyst_pass_123';

-- Grant SELECT only on accounts and transactions
GRANT SELECT ON accounts, transactions, customers TO fintrack_analyst;

-- Create a developer user with more access
CREATE USER fintrack_dev WITH PASSWORD 'dev_pass_456';
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO fintrack_dev;

-- Revoke a privilege
REVOKE DELETE ON customers FROM fintrack_dev;

-- Verify by trying the action as that user (comment only)
-- \c fintrack_pg fintrack_analyst
-- DELETE FROM customers;  -- Should fail: permission denied
```

**24.3 — Backup & Restore (command-line, shown as comments)**
```sql
-- 24.3.1: Backup the entire fintrack_pg database
-- pg_dump --host=localhost --port=5432 --dbname=fintrack_pg \
--   --username=postgres --format=plain \
--   --file=/backup/fintrack_pg_backup.sql

-- 24.3.2: Create a fresh database for restore test
CREATE DATABASE fintrack_pg_restore;

-- 24.3.3: Restore from backup
-- psql --host=localhost --port=5432 --dbname=fintrack_pg_restore \
--   --username=postgres --file=/backup/fintrack_pg_backup.sql

-- Note: DDL operations (CREATE TABLE, CREATE DATABASE) cannot use transactions.
-- DML (INSERT, UPDATE, DELETE) can be wrapped in transactions.
```

---

## ═══════════════════════════════════════
## PART 4 — ACID PROOF SCENARIOS
### File: `acid/acid_scenarios.sql`
## ═══════════════════════════════════════

This part tests your understanding from **Database ACID**.

Using the MySQL `fintrack` database, write and execute each ACID scenario in this single file.

---

### Section 25 — All Four ACID Properties

**25.1 — ATOMICITY Proof**

```sql
-- SETUP: Ensure clean state
SELECT * FROM accounts WHERE account_number IN ('ACC001', 'ACC002');

-- SCENARIO: Transfer of Rp 3,000,000 treated as ONE atomic unit
-- Both updates must succeed or both must fail — never one without the other

START TRANSACTION;

INSERT INTO transactions (from_account, to_account, amount, type, description, transacted_at)
VALUES ('ACC001', 'ACC002', 3000000, 'transfer', 'ACID Atomicity Test', NOW());

UPDATE accounts SET balance = balance - 3000000 WHERE account_number = 'ACC001';
UPDATE accounts SET balance = balance + 3000000 WHERE account_number = 'ACC002';

COMMIT;

-- Verify both changed
SELECT account_number, balance FROM accounts WHERE account_number IN ('ACC001', 'ACC002');

-- Now prove ATOMICITY on failure: simulate crash midway with ROLLBACK
START TRANSACTION;

UPDATE accounts SET balance = balance - 3000000 WHERE account_number = 'ACC001';

-- Simulate: application crashes here before second UPDATE
-- Instead of crashing, we ROLLBACK to demonstrate same effect
ROLLBACK;

-- Verify: ACC001 balance is unchanged — atomicity preserved
SELECT account_number, balance FROM accounts WHERE account_number = 'ACC001';

/*
EXPLANATION:
Atomicity ensures that the debit from ACC001 and the credit to ACC002 are treated
as one indivisible unit. If the second UPDATE had failed (e.g., power outage),
the entire transaction would be rolled back by InnoDB, preventing ACC001 from
losing money without ACC002 receiving it.
*/
```

**25.2 — CONSISTENCY Proof**

```sql
-- SCENARIO: Attempt to insert a customer with a NULL name (violates NOT NULL)

START TRANSACTION;

UPDATE customers SET name = NULL WHERE customer_id = 1;
-- Expected: ERROR 1048: Column 'name' cannot be null
COMMIT;

-- Verify: data remains consistent
SELECT * FROM customers WHERE customer_id = 1;

-- SCENARIO 2: Attempt to set balance below 0 (violates CHECK constraint)
START TRANSACTION;

UPDATE accounts SET balance = -500000 WHERE account_number = 'ACC001';
-- Expected: ERROR 3819: Check constraint 'chk_balance' is violated
COMMIT;

/*
EXPLANATION:
Consistency ensures the database moves from one valid state to another.
The NOT NULL constraint on `name` and the CHECK constraint on `balance >= 0`
are consistency rules. MySQL/InnoDB rejects any transaction that would
violate these rules, keeping the database consistent at all times.
*/
```

**25.3 — ISOLATION Proof**

```sql
-- SCENARIO: Two concurrent sessions reading and writing the same account
-- (Simulate using sequential steps representing two sessions)

-- SESSION 1 - begins transfer:
START TRANSACTION;
SELECT * FROM accounts WHERE account_number IN ('ACC001', 'ACC002') FOR UPDATE;
UPDATE accounts SET balance = balance - 1000000 WHERE account_number = 'ACC001';

-- At this point: SESSION 2 tries to read ACC001
-- Without isolation, SESSION 2 would see the dirty (uncommitted) deducted balance
-- With isolation (InnoDB default REPEATABLE READ), SESSION 2 sees the COMMITTED balance
-- SESSION 2's SELECT would WAIT because FOR UPDATE was used in SESSION 1

-- SESSION 1 completes:
UPDATE accounts SET balance = balance + 1000000 WHERE account_number = 'ACC002';
COMMIT;

-- Only after COMMIT does SESSION 2 see the updated balance

/*
EXPLANATION:
Isolation (using FOR UPDATE) ensures that Session 2 cannot read ACC001's
balance while Session 1's transaction is in progress. This prevents
dirty reads, non-repeatable reads, and phantom reads. InnoDB uses
REPEATABLE READ by default, and SELECT ... FOR UPDATE implements
pessimistic locking to fully serialize access to the rows.
*/
```

**25.4 — DURABILITY Proof**

```sql
-- SCENARIO: A committed transaction must survive system restart

START TRANSACTION;

UPDATE accounts SET balance = balance + 10000000 WHERE account_number = 'ACC001';
INSERT INTO transactions (from_account, to_account, amount, type, description, transacted_at)
VALUES (NULL, 'ACC001', 10000000, 'credit', 'ACID Durability Test - Salary Deposit', NOW());

COMMIT;
-- From this point, data is written to InnoDB's redo log on disk

-- Verify committed data
SELECT account_number, balance FROM accounts WHERE account_number = 'ACC001';

/*
EXPLANATION:
Durability is guaranteed by InnoDB's redo log (write-ahead logging).
When COMMIT is executed, InnoDB flushes the transaction to disk BEFORE
acknowledging success. Even if MySQL crashes the instant after COMMIT,
upon restart InnoDB will replay the redo log and recover the committed
transaction. The `innodb_flush_log_at_trx_commit = 1` setting (the default)
guarantees this behavior — every committed transaction is durable.
This is why we use InnoDB, not MyISAM (which does not support transactions
and therefore cannot guarantee ACID compliance).
*/
```

---

## 📐 Code Quality & Submission Requirements

Every SQL file must:
- ✅ Be fully executable top-to-bottom without manual editing
- ✅ Have section comments (`-- Section 7.1: ...`) before each block
- ✅ Use consistent naming: `snake_case` for all tables, columns, constraints, and indexes
- ✅ Never use `SELECT *` in production queries — always name columns explicitly (exception: demo/test queries)
- ✅ Include `ENGINE InnoDB` on all MySQL table definitions
- ✅ Include `RETURNING` on at least 3 PostgreSQL DML operations
- ✅ Have the ACID explanation comments written in your own words (copy-pasting will be obvious)

---

## ⏱️ Time Estimate

| Part | Section | Estimated Time |
|---|---|---|
| Design | ERD + Relationships | 45 min |
| Design | Normalization | 30 min |
| MySQL | Setup + DDL | 30 min |
| MySQL | Seed Data + CRUD | 30 min |
| MySQL | Functions + Aggregates | 20 min |
| MySQL | JOINs + Subqueries | 30 min |
| MySQL | Index + Constraints | 15 min |
| MySQL | Transactions | 20 min |
| PostgreSQL | Setup + DDL | 25 min |
| PostgreSQL | DML with RETURNING | 15 min |
| PostgreSQL | Aggregates + FTS | 25 min |
| PostgreSQL | JOINs + Set Operators | 25 min |
| PostgreSQL | Transactions + Locking | 20 min |
| PostgreSQL | Schema + Users + Backup | 20 min |
| ACID | All 4 scenarios | 30 min |
| **Total** | | **~6 hours** |

---

## 🏆 Grading Rubric

| Part | Section | Points |
|---|---|---|
| Design | ERD Design (entities, attributes, cardinalities) | 15 |
| Design | Normalization (1NF, 2NF, 3NF + denormalization) | 10 |
| MySQL | DDL: Data types, table creation, constraints | 10 |
| MySQL | DML: CRUD operations, WHERE, ORDER BY | 8 |
| MySQL | Functions, Control Flow, Aggregates | 8 |
| MySQL | JOINs (INNER, LEFT, RIGHT, triple JOIN) | 8 |
| MySQL | Subquery, UNION, Index | 6 |
| MySQL | Transactions + Locking | 8 |
| PostgreSQL | DDL: SERIAL, ENUM types, FK behaviors | 8 |
| PostgreSQL | DML with RETURNING | 5 |
| PostgreSQL | Full-Text Search | 5 |
| PostgreSQL | Set Operators (UNION, INTERSECT, EXCEPT) | 5 |
| PostgreSQL | Transactions + Deadlock explanation | 6 |
| PostgreSQL | Schema, User Management, Backup | 6 |
| ACID | All 4 properties demonstrated + explained | 12 |
| **Total** | | **120** |

*Scores are normalized to 100 after grading.*

---

## 🧾 Submission

Submit the entire `fintrack/` folder with all files.

Self-check before submitting:

```
□ Does mysql/01_setup.sql run fully without errors?
□ Does postgresql/01_setup.sql run fully without errors?
□ Do all tables use proper data types (DECIMAL for money, not FLOAT)?
□ Is ENGINE InnoDB on all MySQL tables?
□ Are ENUM types created before tables in PostgreSQL?
□ Does the transfer transaction in MySQL use FOR UPDATE before UPDATE?
□ Does the PostgreSQL FULL JOIN return rows with NULLs on both sides?
□ Is the INTERSECT demo using a guestbook table (not just the same table)?
□ Do the ACID scenarios include written explanations, not just code?
□ Is the deadlock scenario explained with a concrete example (Session 1 / Session 2)?
□ Do PostgreSQL foreign keys show at least 3 different ON DELETE behaviors?
□ Does the Full-Text Search use to_tsvector() and to_tsquery() with @@ operator?
□ Are at least 3 INSERT statements using RETURNING in PostgreSQL?
□ Is the user management section showing both GRANT and REVOKE?
```

---

> **Final note from your Senior Database Architect:**
>
> A database is the foundation of everything. Your application can be refactored. Your code can
> be rewritten. But a bad database schema that's been in production for two years? That's a
> nightmare no one wants to inherit.
>
> Get the design right. Understand why normalization exists — not just how to do it.
> Know why ACID matters — not just what the letters stand for.
> Understand why FOR UPDATE exists — not just when your tutorial told you to use it.
>
> If you can build FinTrack cleanly, explain your ACID scenarios in your own words, and
> your SQL runs without errors — you're ready for the backend.
>
> — Senior Database Architect 🗄️

---

*Exam created covering: Belajar Basis Data, MySQL Database, PostgreSQL Database, Database ACID*
*All modules by Eko Kurniawan Khannedy | Programmer Zaman Now*
