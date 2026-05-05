# Module 2.2 — Test Case Design Techniques

**Phase:** 2 — Core Testing Skills
**Duration:** Weeks 11–13
**Prerequisite:** Module 2.1

---

## Why This Module Exists

In the previous module you wrote test cases by thinking through requirements. That works, but it is inconsistent — different testers will think of different cases, and exhaustive testing (testing every possible input combination) is mathematically impossible for any real system.

Formal test design techniques give you a systematic, repeatable approach. They help you maximize coverage while minimizing the number of test cases you need to maintain. They also make it easier to justify your test coverage to developers and stakeholders.

---

## Theory

### 1. Equivalence Partitioning (EP)

The idea behind EP is that inputs that behave the same way can be grouped into **partitions** (or equivalence classes). Testing one value from each partition is equivalent to testing all values in that partition.

This dramatically reduces the number of test cases without sacrificing coverage.

**Example:** A field that accepts a user's age, required to be between 18 and 99.

Instead of testing every integer from 0 to 200+, you identify three partitions:

| Partition | Range | Test With | Expected Result |
|---|---|---|---|
| Below minimum (invalid) | < 18 | 17 | Error: must be 18 or older |
| Valid range | 18–99 | 45 | Accepted |
| Above maximum (invalid) | > 99 | 100 | Error: must be 99 or younger |

You only need 3 test cases instead of 200+.

**Important:** EP applies to both valid and invalid partitions. You need at least one test case from each partition — including the invalid ones.

**Identifying partitions — questions to ask:**
- What ranges of numeric values are valid/invalid?
- What string lengths are valid/invalid?
- What formats are valid/invalid? (email, phone, date)
- What states can the system be in? (logged in/out, active/suspended account)
- What roles can a user have? (admin, regular user, guest)

### 2. Boundary Value Analysis (BVA)

Bugs cluster at boundaries. A developer who writes `if (age > 18)` when the requirement says `>= 18` has introduced an off-by-one error. BVA specifically targets these boundaries.

**The rule:** For each boundary, test the value just below, the boundary itself, and the value just above.

**Using the same age example (valid: 18–99):**

| Boundary | Values to Test |
|---|---|
| Lower boundary (18) | 17, 18, 19 |
| Upper boundary (99) | 98, 99, 100 |

That is 6 tests total. Combined with EP (one test from the middle of the valid range), you have comprehensive coverage with 7 tests.

**BVA applies to:**
- Numeric ranges (min/max values)
- String lengths (min/max characters)
- Array sizes (empty, one item, max items)
- Dates and times (first day of month, last day, year boundaries, DST transitions)
- Pagination (first page, last page, page with one item)

**BVA and EP together:** Always use them together. EP identifies your partitions; BVA tests the edges of each partition.

### 3. Decision Tables

Some features have behavior that depends on combinations of conditions. Decision tables map out every meaningful combination so you don't miss any.

**Example:** A discount system with these rules:
- Premium members get 10% off
- Orders over $100 get 5% off
- Both conditions → 15% off
- Neither condition → no discount

| Condition | Test 1 | Test 2 | Test 3 | Test 4 |
|---|---|---|---|---|
| Premium member? | Yes | Yes | No | No |
| Order > $100? | Yes | No | Yes | No |
| **Expected discount** | **15%** | **10%** | **5%** | **0%** |

Each column is one test case. You need all 4 to fully cover the logic.

**When to use decision tables:**
- Multiple boolean conditions combined with AND/OR logic
- Business rules with multiple conditions
- Authorization rules (who can do what under which circumstances)
- Pricing or calculation logic

**Building a decision table:**
1. List all conditions (inputs)
2. List all outcomes (outputs/actions)
3. Generate all meaningful combinations of conditions
4. Fill in the expected outcome for each combination
5. Look for duplicate columns — these may be simplifiable

### 4. State Transition Testing

Some systems have states that change based on events. State transition testing models these states and transitions to ensure the system behaves correctly in each state and transitions correctly between them.

**Example:** An order has these states and transitions:

```
[Pending] --payment received--> [Paid] --shipped--> [Shipped] --delivered--> [Completed]
    |                               |
    +--cancelled by user--> [Cancelled]
                            |
                            +--cancelled by user--> [Cancelled]
```

Tests to write:
- Each valid transition (pending → paid, paid → shipped, etc.)
- Each invalid transition (can a completed order be cancelled? Can a cancelled order be shipped?)
- Each state in isolation (what can a user do when an order is in each state?)

**State transition table:**

| Current State | Event | Expected Next State | Invalid? |
|---|---|---|---|
| Pending | Payment received | Paid | |
| Pending | User cancels | Cancelled | |
| Paid | Order shipped | Shipped | |
| Paid | User cancels | Cancelled | |
| Shipped | Order delivered | Completed | |
| Shipped | User cancels | Shipped (or error) | Invalid transition |
| Completed | User cancels | Completed (or error) | Invalid transition |

### 5. Pairwise (Combinatorial) Testing

When you have many independent variables, testing every combination is explosive. With 5 variables of 3 values each, exhaustive testing requires 3^5 = 243 test cases.

Pairwise testing observes that most bugs are caused by the interaction of **two** variables. If you ensure every pair of variables is covered in at least one test case, you catch the vast majority of combination-related bugs with a fraction of the test cases.

**Example:** Testing a search feature with 3 filters:
- Category: Electronics | Clothing | Books
- Sort by: Price | Date | Relevance
- In stock only: Yes | No

Exhaustive: 3 × 3 × 2 = 18 combinations
Pairwise: ~9 test cases cover all pairs

Use a pairwise tool (Pairwise.js, AllPairs) to generate the combinations automatically.

---

## Exercises

### Exercise 2.2.A — Equivalence Partitioning

Apply EP to the following input fields from the practice app's registration form.

For each field, identify all equivalence partitions (valid and invalid) and write one test case per partition.

1. **Email field:** Must be a valid email format, maximum 255 characters
2. **Password field:** Must be 8–64 characters, must contain at least one uppercase letter, one number, and one special character
3. **Username field:** Must be 3–20 characters, only letters, numbers, and underscores allowed
4. **Date of birth field:** User must be 18 or older, date must be in the past

**Format for each field:**

```
## Field: [Field Name]

### Partitions

| Partition Name | Description | Test Value | Expected Result |
|---|---|---|---|
| [valid/invalid - description] | | | |
```

---

### Exercise 2.2.B — Boundary Value Analysis

Using the same 4 fields from Exercise A, apply BVA to identify all meaningful boundaries and write test cases for each boundary point.

For each boundary you identify:
- Test the value just below the boundary
- Test the boundary value itself
- Test the value just above the boundary

**Note:** Some boundaries are not numeric (e.g., the boundary between a valid and invalid email format). For these, identify the boundary conceptually and test the nearest valid/invalid examples.

---

### Exercise 2.2.C — Decision Table

The practice app has a promotional discount system with the following rules:

- Users with more than 5 previous orders get a "loyal customer" badge
- Orders over $75 qualify for free shipping
- Loyal customers placing orders over $75 receive an additional 10% discount
- Users who have applied a promo code get 15% off (cannot combine with loyal customer discount)
- First-time users (0 previous orders) get free shipping regardless of order total

Build a complete decision table for this discount system. Write one test case per column in the decision table.

---

### Exercise 2.2.D — State Transition Testing

Model the complete state diagram for a **User Account** in the practice app.

An account can be in these states: `Unverified`, `Active`, `Suspended`, `Deleted`

Events that cause transitions include: email verification, admin suspension, admin reinstatement, user-initiated account deletion, admin-initiated account deletion.

1. Draw (or describe in text) the complete state diagram
2. Build a state transition table showing valid and invalid transitions
3. Write test cases for:
   - Every valid state transition
   - At least 3 invalid state transitions (what should happen when you try them?)
   - The behavior of the system in each state (e.g., what can a Suspended user do?)

---

### Exercise 2.2.E — Before and After Comparison

Take the Product Search test suite you wrote in Module 2.1 (Exercise B) — you wrote those without using formal design techniques.

Now rewrite it using EP and BVA systematically.

Compare the two suites:
- How many test cases did you write before vs. after?
- Which technique produced better coverage? How do you know?
- Are there cases in the new suite that weren't in the old one? What are they?
- Are there cases in the old suite that are now redundant? Which ones?

Write a short reflection (half a page) on what you learned from the comparison.

---

## Hand-In Deliverable

**File name:** `handin_2_2_[yourname].md`

Include all 5 exercises. For Exercise E, include both versions of the test suite and the written reflection.

**Reviewed in:** Your next 1-on-1 after completing this module.

**What your manager is looking for:**
- Are your partitions exhaustive? Have you missed any valid or invalid classes?
- Are your boundary values precise? (testing 17/18/19, not just "near 18")
- Does your decision table cover all meaningful combinations?
- Is your state transition model complete — including invalid transitions?
- Does your reflection in Exercise E show genuine insight, not just a count comparison?

---

## Up Next

[Module 2.3 — Regression Testing](./module_2_3_regression_testing.md)

You can now design test cases systematically. Next you will learn how to protect existing functionality when the system changes.
