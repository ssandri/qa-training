# Module 2.5 — Bug Reporting & Communication

**Phase:** 2 — Core Testing Skills
**Duration:** Week 16
**Prerequisite:** Module 2.4

---

## Why This Module Exists

Finding a bug is only half the job. If your bug report is vague, incomplete, or confusing, the developer cannot fix it — and may not even try. A poor bug report wastes hours of engineering time. An excellent bug report gets the bug fixed faster, with no back-and-forth.

This module also covers the broader communication skills that make QA engineers valuable beyond just finding defects: how to work collaboratively with developers, how to communicate risk to non-technical stakeholders, and how to write clearly under pressure.

---

## Theory

### 1. Anatomy of a Good Bug Report

Every bug report must answer these questions unambiguously:

**Title:** What is broken, in one sentence? Be specific.
- Weak: "Checkout doesn't work"
- Weak: "Bug in discount calculation"
- Strong: "10% loyal customer discount not applied when order total is exactly $75.00"

**Environment:** Where exactly did this happen?
- Application version or commit hash
- Browser and version
- Operating system
- Test environment (staging, local, production)
- Any relevant configuration (user role, account state, feature flags)

**Preconditions:** What state must the system be in before you begin?
- "User is logged in as a loyal customer (5+ previous orders)"
- "Cart contains one item with a price of $75.00"
- "No promo code has been applied"

**Steps to Reproduce:** Numbered, specific, complete. A developer who has never seen this bug before should be able to follow these steps and reproduce it on their first attempt.
- Each step is one action
- Include exact data entered (not "a valid email" — the exact email address)
- Include where exactly to click (not "click the button" — "click the blue 'Place Order' button at the bottom of the checkout page")

**Expected Result:** What should happen? Based on the requirements or the obvious intended behavior.

**Actual Result:** What actually happens? Be precise — not "it shows an error" but "it shows the message 'Order placed successfully' and the order is created, but no discount is reflected in the order total."

**Severity:** How badly does this break the application?

| Severity | Definition | Example |
|---|---|---|
| Critical | System is unusable, data loss, security breach | Login is broken for all users |
| High | Major feature broken, no workaround | Payment processing fails |
| Medium | Feature works but with incorrect behavior, workaround exists | Discount not applied, but order can still be placed |
| Low | Minor issue, cosmetic, edge case | Tooltip has a typo |

**Priority:** How urgently does this need to be fixed? (May differ from severity)

| Priority | Definition |
|---|---|
| P1 | Fix immediately — blocking release or causing production outage |
| P2 | Fix in current sprint |
| P3 | Fix in next sprint |
| P4 | Fix when convenient — backlog item |

> A severity-Low bug can be Priority-P1 if it is on a page used by every user during onboarding. A severity-High bug might be Priority-P3 if it affects a rarely used admin feature.

**Evidence:** Attach screenshots, screen recordings, browser console output, network logs, or database query results. Never write a bug report without at least one screenshot.

### 2. The Cost of a Bad Bug Report

Here is what happens when a bug report is incomplete:

1. Developer reads report, cannot reproduce it, marks it "cannot reproduce"
2. Tester sees it marked "cannot reproduce," adds more info
3. Developer looks at it again, still cannot reproduce
4. Tester and developer have a meeting (30–60 minutes of two people's time)
5. Bug is eventually reproduced and fixed

Total cost: hours of wasted time, frustration on both sides, delayed fix.

A complete bug report skips steps 1–4 entirely.

### 3. Severity vs. Priority — The Matrix

| | High Priority | Low Priority |
|---|---|---|
| **High Severity** | Fix now. This is blocking users or causing data loss on an important flow. | Important to fix but not urgent — affects a rarely-used feature or has a workaround. |
| **Low Severity** | Minor bug but it is on a critical user journey. Fix before release. | Cosmetic issue on a low-traffic page. Add to backlog. |

Practice assigning both independently. They are different decisions made by different people (severity = tester's judgment, priority = product/business decision).

### 4. Communicating With Developers

The relationship between QA and developers is collaborative, not adversarial. You are on the same team. Your goal is the same: ship quality software.

**Do:**
- Report what you observed, objectively
- Ask questions before assuming a bug is a bug ("Is this behavior intentional?")
- Acknowledge when a "bug" turns out to be a misunderstanding on your part
- Provide all the information a developer needs without being asked
- Be available to pair on investigation — sometimes a developer's fastest path to understanding is talking to the person who found the issue

**Don't:**
- Assign blame ("the developer broke this")
- Be dismissive of developer pushback ("it definitely IS a bug, trust me")
- File a report without verifying the issue yourself multiple times
- Mark something as a bug without understanding the expected behavior first

**When a developer says "that's not a bug":**
This happens, and it can go either way:
- They are right: you misunderstood the requirement. Update your understanding.
- You are right: the behavior is incorrect per the requirement. Bring the requirement document. Have the conversation calmly. If there is genuine disagreement, escalate to the product owner — not to win an argument, but to get clarity.

### 5. Communicating With Non-Technical Stakeholders

Sometimes you need to report testing status or findings to people who don't understand technical details — product managers, business owners, executives.

**Principles:**
- Translate technical findings into business impact
- "The payment API returns a 500 error when the card number contains spaces" → "Customers who copy-paste their card number cannot complete a purchase"
- Quantify when possible: "This affects approximately X% of users based on the data pattern"
- Avoid jargon. If you must use a technical term, define it immediately.
- Lead with impact, follow with detail: what it means for the business first, then what it is technically

**Test summary reports:** After a test cycle, you often need to communicate overall quality to the team. A good test summary includes:
- Scope: what was tested
- Results: how many tests passed, failed, blocked
- Key findings: the most important bugs found
- Risk: areas that were not fully tested and why
- Recommendation: is this ready to release?

---

## Exercises

### Exercise 2.5.A — Rewriting Bad Bug Reports

The following 10 bug reports are poorly written. Rewrite each one as a complete, professional bug report using the template in `/templates/bug_report_template.md`.

---

**Bug 1:**
> Title: Login broken
> The login page doesn't work when I try to log in with my account.

---

**Bug 2:**
> Title: Error on checkout
> When I add things to my cart and go to checkout, it shows an error sometimes. Maybe it's a network issue.

---

**Bug 3:**
> Title: Search is wrong
> I searched for something and the results were not right. The sorting seems off.

---

**Bug 4:**
> Title: Price shows NaN
> The product page shows NaN for the price of some items.

---

**Bug 5:**
> Title: Can't delete account
> I tried to delete my account but it says it succeeded but the account is still there.

---

**Bug 6:**
> Title: Email validation bug
> The email field accepts invalid emails. For example: "test" is accepted.

---

**Bug 7:**
> Title: Cart count wrong
> The number in the cart icon doesn't update correctly.

---

**Bug 8:**
> Title: Password reset not working
> The password reset email takes too long or never arrives.

---

**Bug 9:**
> Title: Admin can see user data
> Admins can access information they shouldn't be able to see.

---

**Bug 10:**
> Title: App crashes
> The app crashed on my device while I was using it.

---

For each rewritten report, note what specific information you had to invent or assume (because it wasn't in the original). In a real situation, you would need to actually reproduce and investigate before writing the report — this exercise shows how much critical information is missing from each of these.

---

### Exercise 2.5.B — Writing Reports From Your Own Findings

Go back to all the bugs you found during your exploratory sessions in Module 2.4. If you haven't already written formal reports for all of them, write them now.

Each report must include all fields from the template. For each report, also include:
- The SQL query that confirms the bug exists at the database level (or confirm the bug is UI-only)
- The relevant API call from your DevTools / Postman findings

---

### Exercise 2.5.C — Severity and Priority Matrix

For each of the following bugs, assign both a severity level and a priority level, and explain your reasoning.

1. The application logo on the login page is the wrong shade of blue.
2. During a flash sale, the discount is applied twice, causing orders to be placed at a large loss.
3. The "Sort by Price" option on the product list page sorts in ascending order instead of descending when selected.
4. Users in New Zealand cannot register an account due to a timezone calculation error.
5. The admin dashboard shows the total revenue as $0 due to a display bug (the actual revenue is correct in the database).
6. A race condition allows the same promo code to be applied twice if submitted very rapidly.
7. The "Forgot Password" link is missing from the login page on mobile devices.
8. An SQL error message is displayed to the user when they enter a single quote in the search field.

---

### Exercise 2.5.D — The Role-Play Bug Defense

This is done in your 1-on-1 with your manager.

Your manager will play a skeptical developer who disputes one of your bug reports. Your job is to:
1. Calmly defend the report using the requirements as evidence
2. Demonstrate the reproduction steps live
3. Show the database/API evidence
4. Acknowledge if any part of your report was unclear or could be improved

Come prepared with your best-written bug report and all supporting evidence.

---

### Exercise 2.5.E — Non-Technical Summary

Write a test summary for the fictional scenario below, targeted at a non-technical product manager.

**Scenario:** You have completed testing of the checkout feature for an upcoming release. Here is the raw data:

- Total test cases: 45
- Passed: 38
- Failed: 5
- Blocked: 2 (waiting for a dependent fix)
- Bugs found: 7 (2 High, 3 Medium, 2 Low)
- Critical bugs found: 0
- High bugs: (1) Loyal customer discount not applied when order = exactly $75.00; (2) Order confirmation email not sent when payment method is PayPal.
- Areas NOT tested: Refunds, gift card payments (not yet implemented)

Write a one-page summary that a product manager can read in 2 minutes and use to make a release decision.

---

## Hand-In Deliverable

**File name:** `handin_2_5_[yourname].md`

Include:
- Exercise A: 10 rewritten bug reports with notes on missing information
- Exercise B: Formal bug reports for all findings from Module 2.4
- Exercise C: Severity/priority matrix with explanations
- Exercise E: Non-technical test summary

Exercise D is completed in the 1-on-1. After the session, write a short paragraph reflecting on how the role-play went and what you would do differently.

**Reviewed in:** Your next 1-on-1. This is also the session where Exercise D (role-play) is performed.

**What your manager is looking for:**
- Are your rewritten reports complete enough to reproduce without asking questions?
- Do your severity and priority assignments reflect business impact, not just technical severity?
- Is your non-technical summary free of jargon and actionable?
- In the role-play, can you defend your findings calmly with evidence?

---

## Up Next

[Phase 3 — Specialized Testing Areas](../phase3/README.md)

You have now completed the full core testing skill set. Phase 3 goes deep on three specialized areas: database testing, volume testing, and user acceptance testing.
