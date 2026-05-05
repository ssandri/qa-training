# Module 3.2 — Volume Testing

**Phase:** 3 — Specialized Testing Areas
**Duration:** Week 19
**Prerequisite:** Module 3.1

---

## Why This Module Exists

An application that works perfectly with 100 records in the database may behave very differently with 1,000,000 records. Data truncation, query timeouts, pagination failures, UI rendering issues, and cascading slowdowns are all volume-related bugs. Volume testing finds these before real users do.

---

## Theory

### 1. Volume vs. Load vs. Stress vs. Soak Testing

These terms are related but distinct. Know the differences.

| Type | What It Tests | How |
|---|---|---|
| **Volume testing** | Application behavior with large amounts of data | Seed the database with large datasets and test functionality |
| **Load testing** | Application behavior under expected user traffic | Simulate N concurrent users performing typical actions |
| **Stress testing** | Application behavior beyond its designed limits | Push traffic or data far beyond expected maximums until something breaks |
| **Soak testing** | Application stability over a long period | Run at moderate load for hours or days — finds memory leaks and slow degradation |

This module focuses on **volume testing** — the data dimension. Load and stress testing require more specialized tooling and infrastructure; they come later in your career.

### 2. What Volume Testing Looks For

**Degraded functionality:**
- Features that work with small data sets fail or produce wrong results with large ones
- Pagination that works with 20 items breaks at 10,000 items
- Search that returns results quickly for 100 products times out for 100,000

**Truncated or corrupted data:**
- A text field that holds short values fine silently truncates long ones
- A numeric column that handles small numbers correctly overflows on large ones
- Reports that display correct totals for small sums produce incorrect results for large sums

**UI rendering issues:**
- A page that renders 10 results quickly takes 30 seconds to render 10,000
- A dropdown that works with 20 options crashes the browser with 1,000
- A report that displays a small table renders an unusable table at scale

**Query performance:**
- A query that runs in 50ms on a small dataset takes 30 seconds on a production-sized one
- Missing indexes that are invisible on small data become critical at scale
- N+1 query problems (querying in a loop) that are harmless at small scale become catastrophic at large scale

### 3. Defining Volume Thresholds

Before testing, you need to define what "large" means for this application. Ask:
- How many users does the system need to support at launch? At 1 year? At 3 years?
- What is the maximum expected number of products, orders, or other key entities?
- What are the regulatory or contractual data retention requirements? (Data grows over time)
- What volume would represent a "successful" business scenario?

Test at:
- Expected volume at launch
- 10x expected launch volume (growth headroom)
- The defined system maximum (if one exists)

### 4. SQL EXPLAIN / EXPLAIN ANALYZE

The most important tool for diagnosing volume-related query problems.

```sql
-- Show the query plan (what the database will do, without executing)
EXPLAIN SELECT * FROM orders WHERE user_id = 1;

-- Execute and show the actual query plan with real timing
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 1;
```

Reading the output:
- **Seq Scan:** Sequential scan — reading every row in the table. Bad on large tables without a WHERE clause hitting an index.
- **Index Scan:** Using an index to find rows quickly. Good.
- **Rows:** The estimated (EXPLAIN) or actual (EXPLAIN ANALYZE) number of rows processed.
- **Cost:** Estimated execution cost (relative, not in seconds).
- **Actual Time:** In EXPLAIN ANALYZE, the actual milliseconds spent on each step.

A query doing a Seq Scan on a million-row table is a performance problem. The fix is usually adding an index — a developer task, but a QA engineer identifies it.

### 5. What Counts as a Volume Bug

A volume bug exists when:
- The application behavior is functionally incorrect at high volume (wrong data, crashes, truncation)
- Response time degrades to the point of being unusable (define your threshold — typically >5 seconds for a user-initiated action is too slow)
- The application fails with an error it does not fail with at low volume

Slow is a bug. Incorrect is a bug. Crash is definitely a bug.

---

## Exercises

### Exercise 3.2.A — Understanding the Data Model at Scale

Before generating large datasets, understand what each table's data looks like at volume.

For each major table in the practice app, answer:
1. What is the expected number of rows at launch? At 1 year?
2. What is the largest text field? What is the maximum realistic length of its content?
3. Are there any aggregate operations (SUM, COUNT, JOIN) that touch this table? How large could those result sets be?
4. Are there any columns that currently have no index but are frequently used in WHERE clauses?

Use the schema from Module 3.1 and the following query to see existing indexes:
```sql
SELECT tablename, indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public'
ORDER BY tablename;
```

---

### Exercise 3.2.B — Generating Large Datasets

Write SQL scripts to seed the database with large volumes of test data.

Your scripts must generate:
- 10,000 user records
- 50,000 product records
- 100,000 order records (distributed across users)
- 300,000 order item records (multiple items per order)

The data must be realistic:
- Use varied, realistic-looking names and emails (not "user1@test.com" through "user10000@test.com")
- Use realistic price ranges
- Use realistic date distributions (not all on the same day)
- Use varied order statuses

Useful SQL for generating test data:
```sql
-- Generate a series of numbers
SELECT generate_series(1, 10000);

-- Generate random data (PostgreSQL)
INSERT INTO users (name, email, created_at)
SELECT
  'User ' || i,
  'user' || i || '@example.com',
  NOW() - (random() * INTERVAL '365 days')
FROM generate_series(1, 10000) AS s(i);
```

**Your script must be safe:** It should only insert new test data, not affect existing records. Use a unique prefix or a dedicated test flag to distinguish test data.

---

### Exercise 3.2.C — Functional Testing at Volume

Run your existing functional test cases from Module 2.1 against the volume dataset.

For each test case, record:
- Pass or Fail
- Response time (approximate — use the Network tab)
- Any behavioral differences from small-dataset results

**Specifically investigate:**
1. Search: does searching still return correct results? How long does it take?
2. Pagination: does paginating through all results work correctly? Test the last page.
3. User order history: does loading a user with 1,000 orders work?
4. Admin views: if there are any admin dashboards or reports, do they work at this scale?
5. Sorting: does sorting a large result set produce the correct order?
6. Filtering: does filtering 100,000 products by category return correct results?

---

### Exercise 3.2.D — Query Analysis

For each query identified in Exercise C that took longer than 1 second, run EXPLAIN ANALYZE.

**For each slow query:**
1. Run `EXPLAIN ANALYZE [the query]`
2. Identify whether a Seq Scan is occurring on a large table
3. Identify which column is being used in the WHERE clause or JOIN
4. Check whether an index exists on that column
5. Write a recommendation: "Adding an index on `orders.user_id` would likely reduce this query from 3.2s to under 100ms"

**This is a finding, not a fix.** You identify the problem and recommend the solution. The developer implements it.

---

### Exercise 3.2.E — Cleanup

Write a SQL script that removes all volume test data you inserted in Exercise B without affecting any other data.

The script must be safe to run even if partial data was already cleaned up.

---

## Hand-In Deliverable

**File name:** `handin_3_2_[yourname].md`
**Also submit:**
- `handin_3_2_[yourname]_seed.sql` — the volume data generation script
- `handin_3_2_[yourname]_cleanup.sql` — the cleanup script

Include:
- Exercise A: Data model scale analysis
- Exercise B: Notes on data generation (any challenges, decisions made)
- Exercise C: Functional test results at volume with response times
- Exercise D: Slow query analysis with EXPLAIN ANALYZE output and recommendations

**Reviewed in:** Your next 1-on-1.

**What your manager is looking for:**
- Is your seed data realistic, or obviously fake?
- Did you find any functional failures at volume (not just slowness)?
- Can you read EXPLAIN ANALYZE output and identify the problem?
- Are your recommendations actionable and specific?

---

## Up Next

[Module 3.3 — User Acceptance Testing](./module_3_3_uat.md)

You have now tested deeply at the technical level. The final module of Phase 3 takes you to the other extreme: testing from the business and user perspective.
