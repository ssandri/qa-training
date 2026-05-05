# Module 2.4 — Exploratory Testing

**Phase:** 2 — Core Testing Skills
**Duration:** Weeks 15–16
**Prerequisite:** Module 2.3

---

## Why This Module Exists

Scripted test cases are only as good as the person who wrote them. They find bugs the test author imagined. Exploratory testing finds the bugs nobody thought to look for — the ones that reach production when test suites pass cleanly.

This module will develop your most creative and instinctive testing skill. It is also where your customer support background becomes your biggest advantage. You have years of experience with the unexpected ways real users interact with software.

---

## Theory

### 1. Exploratory vs. Scripted Testing

**Scripted testing:** You have a test case written in advance. You follow the steps, compare to expected results, pass/fail. The thinking was done when the test was written.

**Exploratory testing:** Thinking and testing happen simultaneously. You observe the system, form hypotheses, design mini-experiments, and follow interesting threads. No pre-written steps.

Neither is better than the other. They find different types of bugs.

| Scripted Testing | Exploratory Testing |
|---|---|
| Best for: verifying known requirements | Best for: discovering unknown problems |
| Good for: regression, compliance, audits | Good for: new features, complex flows, high-risk areas |
| Consistent and repeatable | Dynamic and adaptive |
| Misses unexpected behavior | Catches what no one thought to script |

In practice, strong QA engineers do both. Scripted tests provide consistent coverage. Exploratory sessions catch what scripted tests miss.

### 2. Session-Based Exploratory Testing (SBET)

Unstructured exploration is valuable but hard to manage and report. Session-Based Exploratory Testing gives exploration a lightweight structure without eliminating its power.

**The structure:**

- **Charter:** A brief statement of what you are exploring and what question you are trying to answer. Not a script — a direction.
  - Good: "Explore the checkout flow with a focus on edge cases around coupon codes and how they interact with shipping discounts."
  - Too vague: "Test the checkout."
  - Too scripted: "Click Add to Cart, enter coupon code XYZ, verify discount is applied."

- **Time box:** A fixed duration, typically 45–90 minutes. When the time is up, you stop and document.

- **Session notes:** What you did, what you found, what questions emerged. Documented as you go, not after.

- **Debrief:** A brief summary of findings to share with the team.

**Why time boxes matter:** Without them, exploratory sessions either run forever or end prematurely. A time box creates focus and prevents rabbit holes from consuming the whole session.

### 3. The Attacker Mindset

The most effective exploratory testers think like attackers. Not malicious attackers — curious ones.

Ask yourself:
- "If I wanted to break this, what would I try?"
- "What assumption does this code make that I could violate?"
- "What is the worst thing a confused or careless user could do here?"
- "What happens if two things happen at exactly the same time?"
- "What if I do things in a different order than the developer expected?"

**Connection to your background:** In customer support, you saw exactly what confused or careless users do. That knowledge is gold. Systematically test the things that confused your customers.

### 4. Testing Heuristics

Heuristics are mental models that help you generate test ideas quickly. They are not rules — they are reminders.

**SFDPOT** (James Bach) — guides what dimensions to explore:

| Letter | Meaning | Questions to Ask |
|---|---|---|
| S | Structure | What is the system made of? What components interact? |
| F | Function | What does the system do? What is it supposed to NOT do? |
| D | Data | What data goes in and out? What happens at the extremes? |
| P | Platform | What OS, browser, device does this run on? What are the environment dependencies? |
| O | Operations | How will users actually use this? What workflows do they follow? |
| T | Time | What happens with timing? Slow responses? Simultaneous actions? Date-sensitive behavior? |

**CRUD** — for any object in the system, test:
- Create: can it be created? With minimum required fields? With all optional fields?
- Read: can it be read? By the owner? By other users? Without authentication?
- Update: can it be updated? Partially? Completely? By someone who shouldn't be able to?
- Delete: can it be deleted? What happens to things that reference it after deletion?

**Goldilocks** — test three sizes:
- Too small (empty, zero, minimum - 1)
- Just right (valid, typical)
- Too big (maximum + 1, extremely large, overflow)

**RCRCRC** (Nick Trike) — for each change:
- Recent: what was recently changed?
- Core: what are the core features?
- Risky: what is complex or high-risk?
- Configuration: what is affected by configuration?
- Repaired: what was recently fixed? (fixes often break other things or are incomplete)
- Chronic: what has historically been problematic?

### 5. Documenting Exploratory Sessions

The output of an exploratory session is not a pass/fail result — it is knowledge.

Document:
- What you explored (your charter and deviations from it)
- What you tried (briefly — enough to reproduce interesting findings)
- What you found (bugs, anomalies, questions, risks)
- What you did NOT cover (so the next session can pick up where you left off)
- Time spent on testing vs. investigating vs. documenting (the coverage ratio)

Use the session template in `/templates/exploratory_session_template.md`.

---

## Exercises

### Exercise 2.4.A — Writing Charters

Write 5 exploratory test charters for different areas of the practice app. Each charter should:
- Name the area being explored
- State the specific focus or question (not a script)
- Estimate the time needed (45 or 90 minutes)
- List any specific risks or concerns you want to investigate

**Example charter:**
```
Area: User account management
Charter: Explore account state transitions with a focus on what happens
         to active sessions when an account is suspended or deleted.
         Specifically: are existing sessions immediately invalidated?
         Can a suspended user's data be accessed by other users?
Time: 60 minutes
Concerns: Session invalidation timing, data visibility after deletion
```

Write 5 charters covering different parts of the practice app.

---

### Exercise 2.4.B — Exploratory Sessions

Execute 3 of your 5 charters as actual exploratory sessions.

**Rules:**
- Time-box strictly. When time is up, stop testing and document.
- Take notes as you go — not after.
- Use the session template from `/templates/exploratory_session_template.md`
- Apply at least two heuristics per session (note which ones you used)
- Verify any suspicious findings at the API and database levels (Modules 1.2 and 1.3)

After each session, write formal bug reports for any defects found.

**Minimum expected findings across all 3 sessions:** At least 3 bugs or anomalies. (The practice app has intentional bugs planted for this purpose.)

---

### Exercise 2.4.C — The "Bad User" Session

This session is specifically designed to leverage your customer support experience.

**Charter:** Think about the most common mistakes, misunderstandings, and unexpected behaviors you saw from customers in your support career. Use those patterns to design and execute a 60-minute exploratory session against the practice app.

Before the session, write down:
1. The top 5 user mistakes you observed in support
2. For each mistake, what you expect would happen in this application

During the session, deliberately make those mistakes and observe what actually happens.

After the session:
- Did the application handle user mistakes gracefully?
- Were error messages clear and actionable?
- Were there any silent failures (something went wrong but the user wasn't informed)?
- Write a short reflection on how your support experience informed your testing

---

## Hand-In Deliverable

**File name:** `handin_2_4_[yourname].md`
**Also submit:** A separate bug report file for each bug found (use the template)

Include:
- Exercise A: 5 exploratory charters
- Exercise B: 3 completed session notes using the template
- Exercise B: Bug reports for all findings
- Exercise C: The "bad user" session notes and reflection

**Reviewed in:** Your next 1-on-1 after completing this module. This session is slightly longer — expect 45–60 minutes.

**What your manager is looking for:**
- Are your charters focused enough to be actionable but open enough to allow discovery?
- Are your session notes detailed enough that someone else could understand what you explored?
- Are you using heuristics actively or just clicking around?
- Are your bug reports clear enough for a developer to reproduce the finding?
- Does the reflection in Exercise C show a genuine connection between your experience and your testing?

---

## Up Next

[Module 2.5 — Bug Reporting & Communication](./module_2_5_bug_reporting.md)

You can now find bugs through multiple methods. Next you will learn to report them so effectively that developers can fix them without asking you a single follow-up question.
