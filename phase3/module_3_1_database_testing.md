# Module 3.1 — Database Testing

**Phase:** 3 — Specialized Testing Areas
**Duration:** Weeks 17–18
**Prerequisite:** Phase 2 complete, Module 1.2 (SQL)

---

## Why This Module Exists

You have been using SQL to verify the results of UI and API actions. This module goes deeper: testing the database layer itself. The database is where your data actually lives, and many of the most serious bugs — silent data corruption, incomplete transactions, cascading deletes — only show up at this layer.

A QA engineer who can test the database independently of the UI is significantly more valuable than one who can only test through the interface.

---

## Theory

### 1. What to Test in a Database

Database testing covers several distinct concerns:

**Data integrity:** Is the data correct and consistent?
- Are required fields populated?
- Are data types correct? (a price stored as a string, a date stored as an integer)
- Are values within expected ranges?
- Are related records consistent with each other?

**Constraints:** Does the database enforce its own rules?
- Primary key uniqueness: can you insert two records with the same ID?
- NOT NULL constraints: can you insert a record with a required field missing?
- Foreign key constraints: can you create an order for a user that doesn't exist?
- Unique constraints: can you register two users with the same email?
- Check constraints: can you insert a negative price?

**CRUD operations:** Does the database respond correctly to basic operations?
- INSERT: new records are created correctly with correct defaults
- SELECT: queries return the right data
- UPDATE: only the specified record is modified, only the specified fields change
- DELETE: the record is removed, nothing else is affected unintentionally

**Stored procedures and triggers:** If the application uses these, they must be tested independently.
- Does the stored procedure produce the correct output for known inputs?
- Does the trigger fire at the right time? Does it do the right thing?
- What happens if a trigger fails?

**Referential integrity:** Are relationships between tables enforced and consistent?
- If a user is deleted, what happens to their orders?
- If a product is deleted, what happens to order line items referencing that product?
- Are orphaned records (records with no matching parent) possible?

**Transactions:** When multiple operations must succeed or fail together, do they?
- If step 2 of a 3-step transaction fails, is step 1 rolled back?
- Are partial transaction results ever visible to other users?

### 2. Testing Constraints

Constraints are your friends as a tester. They are lines in the sand that the database has drawn. Your job is to test that those lines exist, that they cannot be crossed, and that the application handles constraint violations gracefully.

**How to test a constraint:**
1. Identify the constraint (read the schema, ask the developer, or run `\d tablename` in psql)
2. Attempt to violate it directly (via SQL, not the UI)
3. Verify the database rejects the violation with an appropriate error
4. Attempt to violate it through the API
5. Verify the API returns a meaningful error (not a raw database error message — that would be an information disclosure bug)
6. Attempt to violate it through the UI
7. Verify the UI shows a user-friendly error

If any layer allows a constraint violation that the layer below correctly blocks, that is a bug at the allowing layer.

### 3. Transaction Testing

A transaction ensures atomicity: either all operations succeed or none of them do. This is critical for operations like:
- Transferring money (debit one account, credit another)
- Placing an order (create order, reduce inventory, charge payment)
- User registration (create user, send confirmation email, create welcome notification)

**Testing transactions:**
- What happens if the last step fails? Does the transaction roll back?
- After a rollback, is the database in exactly the same state as before?
- Can you force a failure at each step? (Simulate a network error, a full disk, a validation failure)
- Is there any window where partial results are visible to other users?

### 4. Data Migration Testing

When the application updates and the database schema changes, existing data must be migrated. Migration testing verifies that:
- All existing records are migrated correctly
- No data is lost
- No data is corrupted during migration
- The migration can be rolled back if something goes wrong
- The application works correctly with both old and new data formats during the migration window

### 5. The Schema as a Test Artifact

The database schema tells you a lot about what should and shouldn't be possible. Read it like a specification:
- Every NOT NULL field is a requirement: "this data must always be present"
- Every UNIQUE constraint is a rule: "no two records can have the same value here"
- Every foreign key is a relationship: "this record must reference an existing record in that table"
- Every default value is expected behavior: "when not specified, this field should be X"
- Every CHECK constraint is a business rule: "this value must satisfy this condition"

If the application violates any of these, that is a bug — regardless of whether the UI shows anything wrong.

---

## Exercises

You will need direct database access for this module. Your manager will provide credentials.

### Exercise 3.1.A — Schema Analysis

Read the complete database schema for the practice app. You can get this by running:
```sql
-- PostgreSQL
\d+ tablename

-- Or query the information schema
SELECT table_name, column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = 'public'
ORDER BY table_name, ordinal_position;
```

For each table:
1. List all constraints (primary keys, foreign keys, unique, not null, check)
2. Identify which fields have default values and what they are
3. Identify which relationships exist between tables (draw a simple diagram if helpful)
4. For each constraint, write a plain English test statement: "Attempting to insert a user with a duplicate email should fail with a unique constraint violation"

**Deliverable:** A schema analysis document covering all tables, constraints, and your plain-English test statements.

---

### Exercise 3.1.B — Constraint Testing

Test every constraint you identified in Exercise A.

For each constraint:

**Test 1: Direct violation via SQL**
```sql
-- Example: testing NOT NULL on users.email
INSERT INTO users (name, email) VALUES ('Test User', NULL);
-- Expected: ERROR: null value in column "email" violates not-null constraint
```

**Test 2: Violation via API**
Using Postman, attempt to trigger the same constraint violation through the API.
- What HTTP status code is returned?
- What is in the response body?
- Is the raw database error exposed to the caller? (This is an information disclosure bug if so)

**Test 3: Violation via UI**
Attempt to trigger the constraint violation through the normal user interface.
- Does the UI prevent the action before the API is even called?
- If not, what does the user see?

**Document each test in a table:**

| Constraint | Table.Column | Direct SQL Result | API Status/Response | UI Behavior | Issues Found |
|---|---|---|---|---|---|

---

### Exercise 3.1.C — Transaction Testing

The practice app has at least one multi-step transaction (order placement is a good candidate: it creates an order, creates order items, deducts from inventory, and triggers a confirmation email).

Choose one multi-step transaction and test it thoroughly.

**Step 1: Map the transaction**
Write down every database operation that occurs as part of this transaction, in order. Use your SQL skills and the network tab to understand the full flow.

**Step 2: Test the happy path**
Execute the transaction normally. Verify every database change occurred correctly.

**Step 3: Test failure at each step**
Find a way to cause each step to fail (invalid data, constraint violation, etc.). For each failure point:
- Does the transaction roll back completely?
- Is the database in a clean state after the rollback?
- Does the application surface an appropriate error?
- Is there any partial state visible at any point?

**Step 4: Test concurrency**
Open two browser sessions. Attempt to execute the same transaction with the same resource simultaneously (e.g., two users trying to purchase the last item in stock at the same time).
- What happens?
- Is the outcome correct? (Only one purchase should succeed if only one unit is available)
- Is there a race condition?

---

### Exercise 3.1.D — Referential Integrity

Test what happens when you delete records that other records depend on.

For each parent-child relationship in the schema (identified in Exercise A):

1. Create a parent record and at least one child record referencing it
2. Attempt to delete the parent record
3. Record what happens:
   - Is the deletion blocked? (RESTRICT)
   - Are the child records also deleted? (CASCADE)
   - Are the child records set to NULL? (SET NULL)
   - Does nothing happen to the child records, leaving orphans? (this would be a bug)
4. Verify the database state after each deletion attempt

**Deliverable:** A table documenting the behavior for each relationship and whether it matches the expected behavior.

---

### Exercise 3.1.E — Database Test Suite

Combine all your findings into a formal database test suite. This is a collection of SQL scripts that can be run to verify database integrity.

The suite must include:
- A setup script that creates known test data
- Test scripts that verify each constraint
- Test scripts that verify each key CRUD operation
- A teardown script that removes all test data

The suite must be idempotent: running it multiple times produces the same results and leaves no leftover data.

---

## Hand-In Deliverable

**File name:** `handin_3_1_[yourname].md`
**Also submit:** `handin_3_1_[yourname]_db_test_suite.sql` — your complete SQL test suite

Include:
- Exercise A: Schema analysis document
- Exercise B: Constraint test results table
- Exercise C: Transaction test results with concurrency findings
- Exercise D: Referential integrity test results

**Reviewed in:** Your next 1-on-1.

**What your manager is looking for:**
- Is your schema analysis thorough? Did you find all constraints?
- Did you test all three layers for each constraint (SQL, API, UI)?
- Did your transaction test actually find concurrency issues?
- Is your SQL test suite runnable without modification?

---

## Up Next

[Module 3.2 — Volume Testing](./module_3_2_volume_testing.md)

You can now test the database thoroughly. Next you will learn what happens to all those constraints and transactions when the database is under real-world data volumes.
