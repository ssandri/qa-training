# Module 3.3 — User Acceptance Testing

**Phase:** 3 — Specialized Testing Areas
**Duration:** Week 20
**Prerequisite:** Module 3.2

---

## Why This Module Exists

All the testing you have done so far verifies that the system works correctly according to its technical specifications. UAT answers a different question: does the system work correctly according to the needs of the actual people who will use it?

These are not the same question. A system can pass every technical test and still fail UAT — because the specs were wrong, because the users work differently than expected, or because the system is technically correct but too confusing to use.

---

## Theory

### 1. What UAT Is

User Acceptance Testing (UAT) is the final validation phase before a system is released to production. It is performed by (or on behalf of) the actual business users — not developers, not QA engineers acting as users, but the real people who will use the software.

UAT answers:
- Does this system allow our business to operate as intended?
- Does it satisfy the contractual or regulatory requirements we agreed to?
- Can our users actually accomplish their goals with it?
- Is this ready to replace our current process?

UAT is not a bug hunt. It is an acceptance decision. The output of UAT is "yes, we accept this" or "no, we do not accept this, here are our reasons."

### 2. The QA Role in UAT

QA engineers do not execute UAT. Business users do. The QA role is to:

**Prepare:**
- Write UAT test scenarios (not technical test cases — user-language scenarios)
- Prepare the test environment and ensure it is stable
- Seed test data that represents realistic business scenarios
- Prepare UAT entry criteria (what must be done before UAT starts)

**Facilitate:**
- Guide users through the process without influencing their opinions
- Document what users actually do (including deviations from the expected path)
- Record observations without interpreting them in the moment
- Manage the UAT timeline and logistics

**Document:**
- Capture user feedback in a structured way
- Translate user-language findings ("this is confusing") into actionable issues
- Write the UAT summary report
- Define exit criteria: what does "passed UAT" mean?

**You are a facilitator, not a participant.** If you guide users toward the right answer during UAT, you invalidate the test.

### 3. UAT Scenarios vs. Technical Test Cases

Technical test cases are written for QA engineers and use technical language:
> TC-001: Navigate to /checkout. Enter credit card number 4242424242424242 with expiry 12/26 and CVV 123. Click "Pay Now". Verify HTTP response is 200 and order record is created in database with status = "paid".

UAT scenarios are written for business users and use their language:
> **Scenario: Complete a purchase with a credit card**
> You are a customer who has selected two items to purchase. You want to pay with your Visa card and have the order shipped to your home address.
> Complete the purchase. You should receive a confirmation with your order number.
> **You have passed this scenario if:** You received an order confirmation and the order appears in your order history.

The technical detail is invisible. The business outcome is front and center.

### 4. Writing UAT Scenarios

A UAT scenario has:

**Title:** A business-language description of the user goal
**Role:** Who is performing this scenario (customer, admin, manager)
**Starting point:** Where the user begins
**Goal:** What the user is trying to accomplish — stated as a business outcome
**Steps:** High-level guidance, not prescriptive instructions. The user should be making choices, not following a script.
**Acceptance criteria:** How the user knows they succeeded (business language only)
**Notes:** Any special setup or conditions

**What to avoid:**
- Technical terms (URL, database, API, status code)
- Prescriptive steps that leave no room for the user to navigate naturally
- Expected results that describe implementation details rather than outcomes

### 5. UAT Entry and Exit Criteria

**Entry criteria** — conditions that must be met before UAT begins:
- All planned features are implemented
- All Critical and High bugs from QA testing are fixed
- The UAT environment is stable and accessible
- Test data is prepared
- UAT participants are identified and available
- UAT scenarios are reviewed and approved

**Exit criteria** — conditions that must be met for UAT to be considered passed:
- All mandatory UAT scenarios have been executed
- No Critical or High defects remain open
- Business stakeholders have formally signed off
- Any deferred issues have been documented and agreed upon

### 6. Handling UAT Findings

UAT findings are different from technical bugs. They may be:

**Defects:** The system does not do what was agreed. Fix before release.

**Change requests:** The system does what was agreed, but the user now wants something different. Do not fix before this release — add to the backlog, agree on a future release.

**Misunderstandings:** The user expected one thing, the spec says another. Requires a conversation to resolve — which is correct?

**Usability issues:** The system works correctly but is confusing or hard to use. May or may not be a blocker depending on severity.

Your role as facilitator includes clearly categorizing findings into these buckets. Conflating a change request with a defect is a very common mistake that causes significant project friction.

---

## Exercises

### Exercise 3.3.A — Converting Test Cases to UAT Scenarios

Take 10 of your technical test cases from Module 2.1 (the Checkout test suite) and convert each one into a UAT scenario.

For each conversion, show:
- The original technical test case
- The UAT scenario version

Then write a short reflection: what information did you have to remove? What context did you have to add? What is the fundamental difference in what you are testing?

---

### Exercise 3.3.B — Writing a Full UAT Test Plan

Write a complete UAT test plan for the practice app's checkout feature.

The plan must include:

**1. Scope**
What is being tested? What is out of scope?

**2. Participants**
Who will execute the UAT? For this exercise, define fictional roles: 
- "Customer — first-time user"
- "Customer — returning user with saved payment method"
- "Customer — loyalty program member"

**3. Entry Criteria**
List the conditions that must be true before UAT begins.

**4. Exit Criteria**
Define what "passed" means. Be specific.

**5. UAT Scenarios**
Write at least 8 complete UAT scenarios covering the major user journeys. Include at minimum:
- First-time purchase
- Returning customer with saved address
- Applying a discount code
- Purchasing as a loyalty member
- Handling a declined payment
- Placing an order for an out-of-stock item
- Cancelling an order immediately after placing it
- Requesting a refund

Use the UAT scenario template in `/templates/uat_scenario_template.md`.

**6. Defect Classification**
Define how findings will be classified (defect, change request, misunderstanding, usability issue) and who makes that decision.

**7. Sign-off Process**
Who needs to sign off, and what does sign-off look like? (an email? a signature on a document?)

---

### Exercise 3.3.C — Facilitating a Mock UAT Session

This is done in your 1-on-1.

Your manager will play a non-technical business user executing one of your UAT scenarios. Your role is to facilitate: observe, take notes, and guide without leading.

**Rules for you as facilitator:**
- You may not answer questions with "yes" or "no" — redirect with "what would you expect to happen?"
- You may not point to where to click
- You may not tell them if they are going right or wrong
- You must take notes on what they do, not just what they say

After the session:
- Write up what you observed (actual behavior, not your interpretation)
- Classify any findings
- Write a one-paragraph debrief: what surprised you about how the user approached the scenario?

---

### Exercise 3.3.D — UAT Summary Report

Write a UAT summary report for the fictional scenario below. This report is addressed to a product manager and a business stakeholder who will use it to make a go/no-go release decision.

**Scenario:**

UAT was conducted over 3 days with 4 business users across the checkout feature.

**Results:**
- 8 scenarios executed
- 6 passed completely
- 1 partially passed (loyalty discount worked, but confirmation email was not received by one user — later confirmed as a spam filter issue on their end)
- 1 failed: users could not find the "apply promo code" field — it exists, but all 4 users missed it. One user abandoned the checkout as a result.

**Findings:**
- Finding 1: Promo code field is not visible without scrolling on a 13-inch laptop screen. All 4 users missed it.
- Finding 2: After a declined payment, the error message says "Transaction failed" — users did not understand they could try again with a different card.
- Finding 3: One user (the loyalty member) reported they expected to see their point balance somewhere on the checkout page. It is not shown. (This was never in the spec.)

Classify each finding, make a release recommendation, and specify any conditions on that recommendation.

---

## Hand-In Deliverable

**File name:** `handin_3_3_[yourname].md`

Include:
- Exercise A: 10 converted scenarios with reflection
- Exercise B: Complete UAT test plan
- Exercise C: Written facilitation notes and debrief (done after the 1-on-1)
- Exercise D: UAT summary report with release recommendation

**Reviewed in:** Your next 1-on-1 (also when Exercise C is conducted).

**What your manager is looking for:**
- Are your UAT scenarios truly free of technical language?
- Is your test plan complete enough for a real UAT event to be run from it?
- In Exercise C, did you facilitate without leading?
- In Exercise D, is your release recommendation clearly justified and does it correctly classify each finding?

---

## Up Next

[Phase 4 — Team Integration](../phase4/README.md)

You have completed all the specialized training. Phase 4 is where theory becomes practice on real work, with real stakes, on a real team.
