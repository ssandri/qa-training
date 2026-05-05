# Module 1.1 — The QA Mindset

**Phase:** 1 — Foundations
**Duration:** Week 1
**Prerequisite:** None — this is your starting point.

---

## Why This Module Exists

Before writing a single test case, you need to understand what testing actually is and why it matters. Many new testers jump straight into clicking through screens without understanding the purpose behind it. This module builds the mental foundation everything else rests on.

---

## Theory

### 1. Quality vs. Testing

These two words are often used interchangeably. They are not the same thing.

**Testing** is the act of executing a system to find defects. It is one tool.

**Quality** is the degree to which a product meets the needs of its users and stakeholders. It is the goal.

A tester who only finds bugs is doing half the job. A QA engineer works to *prevent* bugs from reaching users in the first place — by reviewing requirements, flagging ambiguity early, and raising concerns about design decisions before they become expensive to fix.

> "Testing shows the presence of bugs, not their absence." — Edsger Dijkstra

### 2. The Cost of Bugs Over Time

The later a bug is found, the more expensive it is to fix. This is one of the most important ideas in software quality.

| Stage Bug Found | Relative Cost to Fix |
|---|---|
| Requirements / Design | 1x |
| Development | 5–10x |
| QA / Testing | 15–20x |
| Production (after release) | 50–100x |

This is why QA engineers are involved from the very beginning of a feature — not just at the end when the code is already written.

**Connection to your background:** In customer support, you saw the most expensive version of bugs — the ones that reached real users. Every ticket you handled was a 50–100x cost. Your job now is to catch those before they get there.

### 3. Where QA Fits in the SDLC

SDLC stands for Software Development Life Cycle. It describes the stages a piece of software goes through from idea to production.

**Common stages:**
1. Requirements — what should the system do?
2. Design — how will it be built?
3. Development — building it
4. Testing — verifying it works correctly
5. Deployment — releasing to users
6. Maintenance — keeping it running

QA is not only stage 4. A QA engineer should be involved at stage 1 (reviewing requirements), stage 2 (flagging design decisions that will be hard to test or that introduce risk), and stage 6 (monitoring production quality).

**Delivery models:**
- **Waterfall:** Each stage completes before the next begins. QA is a distinct phase at the end. Rare today except in regulated industries.
- **Agile (Scrum/Kanban):** Work happens in short cycles (sprints). QA is embedded in every sprint — testing happens as features are built, not after.
- **Continuous delivery:** Code can be released at any time. Testing must be fast, automated, and integrated into the development pipeline. QA engineers work closely with developers on automation.

You will be working in an Agile team. This means testing is never a separate phase — it runs alongside development continuously.

### 4. Verification vs. Validation

These terms sound similar. They mean different things.

**Verification:** Are we building the product *right*?
- Did we implement what the specification says?
- Do the tests pass?
- Does the code follow the design?

**Validation:** Are we building the *right* product?
- Does the software solve the actual user problem?
- Does it work in the way real users expect it to?
- Would a user be able to accomplish their goal with it?

Both matter. A system can be perfectly verified (passes all tests, matches specs exactly) but completely fail validation (the specs were wrong, or the user experience is so confusing nobody can use it).

**Connection to your background:** You have been doing validation your entire support career. Every time a customer said "it works but it doesn't do what I need," that was a validation failure. You already understand this — now you have a name for it.

### 5. The QA Engineer's Mindset

Good testers think differently from developers. Developers build systems to work. Testers think about how systems can break.

Cultivate these habits of thought:

- **Skepticism:** Never assume something works because it looked like it worked once.
- **Curiosity:** When something behaves unexpectedly, ask why — even if it looks correct.
- **Adversarial thinking:** Actively try to break the system. Ask "what's the worst thing a user could do here?"
- **Edge case instinct:** Look at the edges: empty inputs, maximum values, missing data, unexpected sequences of actions.
- **User empathy:** Always ask "what does a real user actually do here?" — not "what did the developer expect them to do?"
- **Precision:** Vague descriptions of problems waste everyone's time. Every issue you raise must be reproducible and clearly described.

---

## Exercises

### Exercise 1.1.A — Bug Hypothesis Reports

**Goal:** Practice applying the adversarial mindset to systems you already know.

**Instructions:**

Choose 3 applications you use regularly. Good examples:
- An e-commerce site (Amazon, any online shop)
- A banking or payment app
- A social media or messaging platform
- A food delivery app

For each application, write a **bug hypothesis report** that answers:

1. What is the application?
2. Who are its users and what are their main goals?
3. List **10 ways this application could fail** from a user's perspective. Think about:
   - What happens if a user does something unexpected?
   - What happens at the edges? (e.g., placing an order for 999 items, entering a name with special characters, losing internet connection mid-checkout)
   - What data could be incorrect even if the screen looks fine?
   - What could fail silently — no error shown, but the wrong thing happened?
4. For each failure: how would a user know something went wrong? Would they know at all?

**Format:** Use the structure below for each app.

```
## App: [App Name]

### User Goals
- [Goal 1]
- [Goal 2]

### Potential Failures

| # | Scenario | How the User Would Know | Would They Know at All? |
|---|---|---|---|
| 1 | | | |
...
```

**What makes a good answer:** Depth over breadth. One well-thought-out failure scenario is worth more than five obvious ones. "The login button doesn't work" is weak. "A user who has a `+` sign in their email address cannot log in because the system encodes it incorrectly" is strong.

---

### Exercise 1.1.B — The Cost of a Bug

**Goal:** Internalize the cost curve through a real example.

**Instructions:**

Think of a bug you personally encountered as a customer or support agent — one that clearly reached production and affected users.

Write a short analysis (1 page max) answering:

1. Describe the bug. What was it? What did it cause?
2. At which SDLC stage do you think it could have been caught earliest?
3. What would a tester have needed to know or do to catch it at that stage?
4. What was the approximate cost to the company (in customer trust, support tickets, engineer time) compared to catching it earlier?

There are no wrong answers here. The goal is to start connecting the abstract cost curve to concrete reality.

---

## Hand-In Deliverable

**File name:** `handin_1_1_[yourname].md`

Submit both exercises in a single file:
- Bug hypothesis reports for all 3 applications (Exercise A)
- The bug cost analysis (Exercise B)

**Reviewed in:** Your next 1-on-1 after completing this module.

**What your manager is looking for:**
- Are you thinking beyond happy paths?
- Are you connecting user behavior to potential failure points?
- Is your writing precise enough that someone else could act on it?

---

## Recommended Reading

- [The Pragmatic Tester mindset](https://www.satisfice.com/blog/archives/5080) — James Bach on what skilled testing actually is
- [Why bugs cost more to fix later](https://deepsource.com/blog/exponential-cost-of-fixing-bugs) — overview of the cost curve with examples

---

## Up Next

[Module 1.2 — SQL for Testers](./module_1_2_sql.md)

You have the mindset. Now you need the tools to see what the system is actually doing under the hood.
