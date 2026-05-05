# Module 1.2 — SQL for Testers

**Phase:** 1 — Foundations
**Duration:** Weeks 2–4
**Prerequisite:** Module 1.1

---

## Why This Module Exists

The UI of an application is a window into a database. When a user fills out a form and clicks Submit, data gets written somewhere. When a page loads, data gets read from somewhere. As a QA engineer, you cannot fully trust what you see on screen — you need to verify what actually happened in the database.

This is not a developer SQL course. You will not be designing database schemas or writing stored procedures. You will be learning the queries a tester needs to verify data, set up test scenarios, and investigate unexpected behavior.

---

## Theory

### 1. The Relational Model

A relational database stores data in **tables**. Each table represents one type of thing (users, orders, products). Each table has:

- **Columns:** The attributes of that thing (name, email, created_at)
- **Rows:** Individual records (one user, one order)
- **Primary key:** A column that uniquely identifies each row (usually `id`)
- **Foreign key:** A column that references the primary key of another table, creating a relationship

**Example:**

```
users table                    orders table
-----------                    ------------
id | name  | email             id | user_id | total | status
1  | Alice | a@example.com     1  | 1       | 59.99 | paid
2  | Bob   | b@example.com     2  | 1       | 12.00 | pending
                               3  | 2       | 8.50  | paid
```

`orders.user_id` is a foreign key that references `users.id`. This is how you know order #1 belongs to Alice.

### 2. Basic SELECT Queries

```sql
-- Get everything from a table
SELECT * FROM users;

-- Get specific columns
SELECT id, name, email FROM users;

-- Filter with WHERE
SELECT * FROM users WHERE email = 'a@example.com';

-- Multiple conditions
SELECT * FROM orders WHERE status = 'paid' AND total > 50;

-- Pattern matching
SELECT * FROM users WHERE email LIKE '%@example.com';

-- Sorting
SELECT * FROM orders ORDER BY created_at DESC;

-- Limiting results
SELECT * FROM orders LIMIT 10;
```

### 3. JOINs — Connecting Tables

JOINs let you query data across related tables.

```sql
-- INNER JOIN: only rows that match in both tables
SELECT users.name, orders.total, orders.status
FROM orders
INNER JOIN users ON orders.user_id = users.id;

-- LEFT JOIN: all rows from left table, matched rows from right (NULLs where no match)
SELECT users.name, orders.total
FROM users
LEFT JOIN orders ON orders.user_id = users.id;
-- This returns all users, even those with no orders (orders columns will be NULL)
```

**Why JOINs matter for testing:** A user action often touches multiple tables. A checkout creates both an `order` and `order_items` records. A JOIN lets you verify both in one query.

### 4. Aggregations

```sql
-- Count rows
SELECT COUNT(*) FROM orders;

-- Count per group
SELECT status, COUNT(*) FROM orders GROUP BY status;

-- Sum and average
SELECT user_id, SUM(total) AS total_spent, AVG(total) AS avg_order
FROM orders
GROUP BY user_id;

-- Filter aggregated results (HAVING works like WHERE but on aggregated values)
SELECT user_id, COUNT(*) AS order_count
FROM orders
GROUP BY user_id
HAVING COUNT(*) > 5;
```

### 5. NULL Handling

NULL is not zero. It is not an empty string. It means *unknown* or *absent*.

```sql
-- Wrong: this returns nothing even if name is NULL
SELECT * FROM users WHERE name = NULL;

-- Correct
SELECT * FROM users WHERE name IS NULL;
SELECT * FROM users WHERE name IS NOT NULL;

-- COALESCE returns the first non-NULL value
SELECT id, COALESCE(phone, 'no phone on file') FROM users;
```

**Why NULLs matter for testing:** Optional fields often produce NULL. If your application displays NULL as "null" instead of a blank, or tries to do math on a NULL value, that is a bug. Verify how the UI handles nullable columns.

### 6. Subqueries

A subquery is a SELECT inside another query.

```sql
-- Find users who have placed at least one order
SELECT * FROM users
WHERE id IN (SELECT DISTINCT user_id FROM orders);

-- Find users who have never ordered
SELECT * FROM users
WHERE id NOT IN (SELECT DISTINCT user_id FROM orders WHERE user_id IS NOT NULL);
```

### 7. Transactions — Why They Matter for Testing

A transaction is a group of SQL operations that either all succeed or all fail together.

```sql
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;  -- both updates are saved
-- or ROLLBACK; -- neither update is saved
```

**Why this matters for testing:**
- If step 1 succeeds but step 2 fails, what happens? Does the system roll back cleanly?
- After a failed transaction, is the database in a consistent state?
- Test setup and teardown: you can wrap your test data changes in a transaction and roll back after the test, leaving the database clean.

### 8. Data Integrity Checks — A Tester's Toolkit

These are queries you will use constantly to verify the application is doing what it claims:

```sql
-- Verify a record was created
SELECT * FROM orders WHERE id = 12345;

-- Verify a record was updated
SELECT status, updated_at FROM orders WHERE id = 12345;

-- Verify a record was deleted
SELECT COUNT(*) FROM orders WHERE id = 12345;  -- should be 0

-- Check for orphaned records (orders with no matching user)
SELECT * FROM orders
WHERE user_id NOT IN (SELECT id FROM users);

-- Check for duplicate records that should be unique
SELECT email, COUNT(*) FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- Verify referential integrity
SELECT o.id, o.user_id
FROM orders o
LEFT JOIN users u ON o.user_id = u.id
WHERE u.id IS NULL;
```

---

## Exercises

Work through these using the practice application's database. Your manager will give you the connection details.

### Exercise 1.2.A — Basic Queries

Write SQL queries to answer each of the following questions about the practice app's data.

1. List all users in the system.
2. Find all users who registered in the last 30 days.
3. Find all orders with a status of `pending`.
4. Find all products where the price is between $10 and $50.
5. Find all users whose email address contains the domain `@gmail.com`.
6. List all orders, sorted by total amount from highest to lowest.
7. Find the most recently created order.
8. Find all users who have no phone number on file (NULL).

**Submit:** The SQL query for each question, plus the result count or first 3 rows of output.

---

### Exercise 1.2.B — JOINs

1. List each order along with the name and email of the user who placed it.
2. List all users and the number of orders they have placed. Include users who have placed zero orders.
3. Find all orders that contain a specific product (pick any product from the catalog). Show the order ID, user name, and order total.
4. List all products that have never been ordered.

**Submit:** The SQL query for each question and a sample of the results.

---

### Exercise 1.2.C — Verification Queries

This is the most important set. For each of the following user actions in the practice app, write a SQL query that verifies the action had the correct effect on the database.

1. A new user registers an account.
2. A user updates their email address.
3. A user adds a product to their cart.
4. A user places an order.
5. A user cancels an order.
6. An admin deletes a product from the catalog.

**Format for each:**

```
### Action: [describe the user action]

**Pre-action query** (run before the action to capture current state):
[SQL query]

**Post-action query** (run after the action to verify the change):
[SQL query]

**What I am verifying:**
[Plain English: what should be different after this action?]
```

---

### Exercise 1.2.D — Finding Bugs with SQL

The practice app database has been seeded with intentional data inconsistencies. Use SQL to find them.

Find at least **5 data problems** in the database. Examples of what to look for:
- Duplicate records that should be unique
- Orders referencing users that don't exist
- Negative prices or quantities
- Orders with a `completed` status but no completion timestamp
- Products with missing required fields

**Submit:** For each problem found:
- The SQL query you used to find it
- A plain English description of what the problem is
- Why this would cause a bug in the application

---

### Exercise 1.2.E — Test Data Setup and Teardown

Write a SQL script that:

1. Creates a test user with known, predictable data
2. Creates 3 orders for that test user with different statuses
3. Runs your verification queries from Exercise C to confirm the data was created correctly
4. Cleans up all the test data at the end (deletes everything created in steps 1–2)

**The script must be safe to run multiple times** — if the test user already exists, it should not create a duplicate.

---

## Hand-In Deliverable

**File name:** `handin_1_2_[yourname].md`

Submit all 5 exercises in a single file. For each query, include:
- The SQL statement
- The result (row count or sample output)
- A one-line explanation of what it verifies

**Reviewed in:** Your next 1-on-1 after completing this module.

**What your manager is looking for:**
- Can you write queries independently without copying from the internet?
- Are your verification queries specific enough to catch a real bug?
- Does your test data script leave the database clean when finished?

---

## Reference

### Common SQL Syntax Cheat Sheet

```sql
-- Select
SELECT col1, col2 FROM table WHERE condition ORDER BY col1 DESC LIMIT 10;

-- Aggregate
SELECT col, COUNT(*), SUM(col2), AVG(col2) FROM table GROUP BY col HAVING COUNT(*) > 1;

-- Join
SELECT a.col, b.col FROM table_a a INNER JOIN table_b b ON a.id = b.a_id;
SELECT a.col, b.col FROM table_a a LEFT JOIN table_b b ON a.id = b.a_id;

-- Null checks
SELECT * FROM table WHERE col IS NULL;
SELECT * FROM table WHERE col IS NOT NULL;

-- Subquery
SELECT * FROM table WHERE id IN (SELECT id FROM other_table WHERE condition);

-- Insert (for test data)
INSERT INTO users (name, email) VALUES ('Test User', 'test@example.com');

-- Update
UPDATE orders SET status = 'cancelled' WHERE id = 999;

-- Delete
DELETE FROM users WHERE email = 'test@example.com';

-- Transaction
BEGIN;
  -- your statements here
ROLLBACK; -- or COMMIT;
```

---

## Up Next

[Module 1.3 — Web & REST Basics for Testers](./module_1_3_web_rest.md)

You can now verify what the database contains. Next you will learn how data gets there — the layer between the user's browser and the database.
