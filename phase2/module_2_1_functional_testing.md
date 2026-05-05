# Module 2.1 — Functional Testing

**Phase:** 2 — Core Testing Skills
**Duration:** Weeks 9–11
**Prerequisite:** Phase 1 complete

---

## Why This Module Exists

Functional testing is the core of what QA engineers do. It answers one question: **does the system do what it is supposed to do?** This module teaches you how to systematically extract that "supposed to" from written requirements, translate it into test cases, and execute those tests in a way that produces verifiable, reproducible results.

---

## Theory

### 1. What Functional Testing Is

Functional testing verifies that the system behaves according to its specification. It does not concern itself with how the system works internally — only with what it does from the user's perspective.

You are testing behavior, not code.

Examples:
- "When a user submits the registration form with a valid email and password, their account is created and they are redirected to the dashboard." — This is a functional requirement. Testing it is functional testing.
- "The registration endpoint processes the request in under 200ms." — This is a performance requirement. Testing it is performance testing.

### 2. Extracting Testable Conditions from Requirements

Requirements and user stories are written in natural language, which is inherently ambiguous. Your job is to extract **precise, testable conditions** from them.

**Example user story:**
> As a user, I want to be able to register an account so that I can place orders.

This seems simple. But look at the testable conditions hidden inside:

- What fields are required? (email, password? name? phone?)
- What makes an email "valid"?
- What are the password rules? (length, complexity, etc.)
- What happens if the email already exists?
- Where is the user redirected after successful registration?
- Does the user receive a confirmation email?
- What happens if the confirmation email fails to send?
- Is the user logged in automatically after registration?
- What is the behavior on each validation error?

A single user story can generate 15–30 test cases. Your job at the start of any feature is to ask these questions — ideally before development starts.

**Questions to always ask about any requirement:**
- What is the happy path? (everything goes right)
- What are the required inputs? What happens if each one is missing?
- What input formats are valid? What makes one invalid?
- What is the expected output? How do I verify it?
- What happens at the boundaries? (min/max values, first/last items)
- What happens if the system is in an unexpected state when this runs?
- What should NOT be possible? (negative cases)

### 3. Anatomy of a Test Case

A test case is a documented procedure for verifying a specific piece of behavior. Every test case must have:

| Field | Description | Example |
|---|---|---|
| **ID** | Unique identifier | TC-REG-001 |
| **Title** | What behavior this tests | Register with valid email and password |
| **Preconditions** | State the system must be in before you start | User is not logged in. Email does not exist in the system. |
| **Test Steps** | Numbered, specific actions | 1. Navigate to /register. 2. Enter email: test@example.com. 3. Enter password: SecurePass123!. 4. Click "Register". |
| **Expected Result** | Exactly what should happen | User is redirected to /dashboard. Welcome email is sent to test@example.com. Database contains one user record with email test@example.com. |
| **Actual Result** | What actually happened (fill in during execution) | |
| **Status** | Pass / Fail / Blocked / Not Executed | |
| **Priority** | High / Medium / Low | High |
| **Notes** | Anything relevant (linked bugs, environment issues) | |

**What makes a test case good:**

- **Specific:** "Enter email: test@example.com" not "Enter a valid email"
- **Reproducible:** Anyone on the team should be able to follow the steps and get the same result
- **Independent:** Test cases should not depend on other test cases running first (unless explicitly stated in preconditions)
- **One behavior per test:** Don't combine "register success" and "verify welcome email" into one test case — they can fail independently

### 4. Positive vs. Negative Test Cases

**Positive test cases** verify that the system works correctly when used as intended.
- Register with valid data → account is created
- Log in with correct credentials → user is authenticated
- Add item to cart → item appears in cart

**Negative test cases** verify that the system handles invalid or unexpected inputs correctly.
- Register with an email already in use → error message is shown
- Log in with wrong password → access is denied, appropriate error shown
- Add out-of-stock item to cart → user is informed item is unavailable

Both are equally important. Many systems handle the happy path well but fail silently or confusingly on the error path.

### 5. Happy Path, Edge Cases, and Error Paths

Think of every feature as having three tiers of test cases:

**Happy path:** The ideal scenario. User provides valid input, system responds correctly.

**Edge cases:** Valid inputs that sit at the boundary of what's acceptable. These often reveal bugs.
- A username that is exactly the minimum allowed length
- An order for exactly the maximum allowed quantity
- The first user to register, or the 1,000,000th
- A product name with special characters (é, ñ, 中文)
- Input in an unexpected but technically valid format

**Error paths:** Invalid inputs, system failures, user mistakes.
- Submitting a form with required fields missing
- Network disconnection mid-request
- Concurrent modifications by two users
- Entering an extremely long string where a short one is expected

A common mistake for new testers is writing only happy-path tests. Production bugs live in the edge cases and error paths.

---

## Exercises

### Exercise 2.1.A — Requirements Analysis

Below are three user stories for the practice app. For each story, extract every testable condition and write them as a numbered list of specific, testable statements.

**User Story 1: Product Search**
> As a customer, I want to search for products by name so that I can quickly find what I am looking for.

**User Story 2: Add to Cart**
> As a customer, I want to add products to my cart so that I can purchase multiple items at once.

**User Story 3: Checkout**
> As a customer, I want to complete a purchase by providing my payment and shipping information so that I can receive the products I want.

**Example of good testable conditions for User Story 1:**
- The search field accepts text input
- Typing a product name and pressing Enter initiates a search
- Results show all products whose name contains the search term (case-insensitive)
- Searching for a term with no matches shows a "no results" message
- Searching with an empty string returns all products OR shows a validation message
- Search results show at minimum: product name, image, and price
- ... (continue extracting all conditions)

**Deliverable:** A numbered list of testable conditions for each of the 3 user stories. Aim for at least 10 per story.

---

### Exercise 2.1.B — Writing Test Cases

Using the testable conditions you extracted in Exercise A, write a complete test case suite for **User Story 1 (Product Search)**.

Your suite must include:
- At least 5 positive test cases
- At least 5 negative test cases
- At least 3 edge case test cases

Use the test case template provided in `/templates/test_case_template.md`.

Assign IDs using the format: `TC-SEARCH-001`, `TC-SEARCH-002`, etc.

---

### Exercise 2.1.C — Executing and Logging Results

Execute your test cases from Exercise B against the practice app.

For each test case:
1. Follow the steps exactly as written
2. Record the actual result
3. Mark the status (Pass/Fail/Blocked)
4. For any failure, note what was expected vs. what actually happened

**Important:** If your steps are too vague to follow exactly, that is a problem with your test case — rewrite it before executing it.

**Deliverable:** Your test case table with all Actual Result and Status fields filled in.

---

### Exercise 2.1.D — Full Feature Test Suite

Write a complete functional test suite for the **Checkout** feature (User Story 3).

Requirements:
- Minimum 30 test cases
- Cover happy path, edge cases, and error paths
- For each test case, include a SQL verification query (from Module 1.2) that confirms the database reflects the expected outcome
- Prioritize each test case as High, Medium, or Low

Use the test case template and ID format: `TC-CHECKOUT-001`, etc.

**This is your primary hand-in deliverable for this module.** Take your time with it. It should be something you would be comfortable showing to a developer or a senior QA engineer.

---

## Hand-In Deliverable

**File name:** `handin_2_1_[yourname].md`

Include:
- Exercise A: Testable conditions for all 3 user stories
- Exercise B: Product Search test case suite
- Exercise C: Executed results from Exercise B
- Exercise D: Complete Checkout test suite with 30+ cases and SQL verifications

**Reviewed in:** Your next 1-on-1 after completing this module.

**What your manager is looking for:**
- Do your testable conditions cover negative and edge cases, not just the happy path?
- Are your test cases specific enough to be followed by someone who didn't write them?
- Are your expected results verifiable — not just "works correctly" but specifically what should happen?
- Does your full test suite in Exercise D show systematic thinking?

---

## Up Next

[Module 2.2 — Test Case Design Techniques](./module_2_2_test_design_techniques.md)

You can write test cases from requirements. Next you will learn formal techniques that make your test design more efficient and more thorough at the same time.
