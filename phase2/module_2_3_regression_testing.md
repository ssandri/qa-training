# Module 2.3 — Regression Testing

**Phase:** 2 — Core Testing Skills
**Duration:** Week 14
**Prerequisite:** Module 2.2

---

## Why This Module Exists

Every time a developer changes code, they risk breaking something that previously worked. This is called a **regression** — the software regresses to a broken state in an area that was already working. Regression testing is the systematic practice of verifying that existing functionality still works after a change.

Without regression testing, a team is essentially flying blind. A bug fix might introduce three new bugs. A new feature might silently break an unrelated one. The older and larger the system, the more critical regression testing becomes.

---

## Theory

### 1. Why Regressions Happen

Software is deeply interconnected. A change in one place can have unintended effects elsewhere.

Common causes of regressions:
- **Shared code:** A utility function is modified to fix a bug in Feature A, but Feature B relies on the old behavior.
- **Database schema changes:** Adding a column, changing a default value, or altering a relationship affects queries throughout the system.
- **Dependency updates:** Upgrading a library changes its behavior in subtle ways.
- **Configuration changes:** A settings change affects multiple features simultaneously.
- **Refactoring:** Code is restructured without changing intended behavior, but the restructuring introduces a subtle difference.

The key insight: **regressions are not always introduced by careless developers**. They happen to careful, experienced teams. The solution is not better developers — it is systematic regression testing.

### 2. What Belongs in a Regression Suite

Not every test case belongs in a regression suite. A regression suite must be:

**Reliable:** Flaky tests that sometimes pass and sometimes fail for no clear reason are worse than no tests. They erode trust in the suite.

**Fast enough to run regularly:** A regression suite that takes 3 days to run is useless. It must be fast enough to run before every release, ideally before every deployment.

**Focused on stable, important behavior:** Regression tests should cover:
- Core user journeys (the things users do most often)
- Previously found bugs (once a bug is fixed, add a test to prevent recurrence)
- High-risk areas (complex business logic, integrations, payment flows)
- Functionality that has broken before

**A regression test is NOT:**
- A test for a brand-new, unfinished feature
- A test that requires constant maintenance as the UI changes
- A test that duplicates 10 other tests covering the same behavior

### 3. Regression Suite Strategies

When you don't have time to run everything, how do you choose what to run?

**Full regression:** Run every test in the suite. Used before major releases. Slow but thorough.

**Selective regression:** Run only tests related to the changed areas. Requires understanding of the code change and its dependencies. Faster but riskier.

**Priority-based regression:** Define tiers of tests:
- **Tier 1 (smoke tests):** 20–30 tests covering the most critical functionality. Run on every deployment.
- **Tier 2 (sanity tests):** Broader coverage of main features. Run daily or before each sprint release.
- **Tier 3 (full regression):** Everything. Run before major releases.

**Risk-based regression:** Prioritize tests based on the risk of failure — probability that an area was affected, multiplied by impact if it breaks. High probability × high impact = run first.

### 4. Managing a Regression Suite Over Time

A regression suite is a living artifact, not a one-time creation.

**Maintenance burden is real.** As the application changes, tests that test the UI layout break even though the underlying behavior is fine. The solution:
- Write regression tests at the API level where possible (less fragile than UI)
- Write test cases that test behavior, not implementation details
- Review the suite periodically and remove or update tests that are no longer relevant
- When a test fails, first ask: "did behavior change, or did the test become stale?"

**Adding to the suite over time:**
- Every bug that reaches production → add a regression test for it after it's fixed
- Every new feature, once stable → add its core scenarios to the regression suite
- After every regression suite run that misses a bug → analyze why and add a test

### 5. Regression vs. Re-testing

These are often confused.

**Re-testing:** Verifying that a specific bug that was previously found has been fixed. You run the exact scenario that produced the bug.

**Regression testing:** Verifying that fixing that bug (or making any other change) didn't break something else.

Both are done after a bug fix. Re-testing says "the bug is gone." Regression testing says "nothing else broke."

---

## Exercises

### Exercise 2.3.A — Building a Regression Suite

You have test cases from Module 2.1 (functional testing) and Module 2.2 (design techniques). Your task is to select and organize a subset of these as a regression suite for the practice app.

**Step 1: Select tests**

From all your existing test cases, select the ones that should be in the regression suite. Apply the criteria from the theory section.

For each test case you include, justify why:
- Is it a core user journey?
- Is it a high-risk area?
- Is it a previously known failure point?

For each test case you exclude, briefly explain why it does not belong in the regression suite.

**Step 2: Prioritize into tiers**

Organize your selected tests into 3 tiers:
- Tier 1 (Smoke): Maximum 10 tests, the absolute must-run minimum
- Tier 2 (Sanity): 20–30 tests, run before sprint releases
- Tier 3 (Full): Everything else

**Deliverable:** A tiered test suite document showing which tests belong in each tier and why.

---

### Exercise 2.3.B — Regression Testing After a Change

Your manager will introduce a deliberate change to the practice app (a code change that breaks one or more things). You will not be told what was changed or what it breaks.

**Step 1: Run your Tier 1 regression suite.**
Record the results. Did any tests fail?

**Step 2: If Tier 1 found nothing, run Tier 2.**
Record the results.

**Step 3: Investigate any failures.**
For each failure:
- What is the exact behavior that changed?
- What was expected vs. what happened?
- Which area of the application is affected?
- Using your SQL skills, is the database state correct? Or was data also affected?
- Write a formal bug report (use the template from `/templates/bug_report_template.md`)

**Step 4: Analyze what your suite missed (if anything).**
After the change is revealed to you:
- Did your suite catch it?
- If not, why not? Was there a test that should have caught it but didn't? Or was this an area not covered at all?
- What test case would you add to catch this in the future?

**Deliverable:** Results document from the regression run + at least one formal bug report + suite gap analysis.

---

### Exercise 2.3.C — Suite Redesign

Based on what you learned in Exercise B, redesign your regression suite.

- Add any test cases that would have caught the missed change
- Remove any test cases that are redundant (testing the same behavior as another test)
- Adjust tier assignments if any tests proved to be more or less important than you expected

Write a short summary (half a page) of what changed and why. This is the kind of reflection that makes regression suites better over time.

---

## Hand-In Deliverable

**File name:** `handin_2_3_[yourname].md`

Include:
- Exercise A: Tiered regression suite with justifications
- Exercise B: Run results, bug reports, and gap analysis
- Exercise C: Redesigned suite and reflection

**Reviewed in:** Your next 1-on-1 after completing this module.

**What your manager is looking for:**
- Are your tier assignments defensible? Can you explain why a test is Tier 1 vs. Tier 2?
- Did you run the suite methodically and record results precisely?
- Is your bug report in Exercise B complete and reproducible?
- Does your reflection in Exercise C show learning, not just change?

---

## Up Next

[Module 2.4 — Exploratory Testing](./module_2_4_exploratory_testing.md)

You can now protect existing functionality systematically. Next you will learn to find bugs that no test case was designed to catch.
