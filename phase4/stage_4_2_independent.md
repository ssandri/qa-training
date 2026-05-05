# Stage 4.2 — Independent Contribution

**Duration:** Months 9–10
**Goal:** Own testing for real features independently, with check-ins rather than constant supervision.

---

## What This Stage Is

The co-pilot is no longer watching every move. You own your work from start to finish. Your manager is available when you need them, but you drive the decisions.

This is where confidence is built. Expect to make some mistakes. Expect to disagree with a developer and need to navigate it. Expect to have a question with no clean answer. This is the job.

---

## Activities

### Feature Test Ownership

You will be assigned 1–2 features per sprint to own completely.

**Before development starts (shift-left):**
- Read the user story and acceptance criteria
- Identify and ask clarifying questions before a single line of code is written
- Flag ambiguities: "The story says 'valid email' but doesn't define what invalid looks like — can we agree on the rules?"
- Write a brief test approach and share it with the developer before they start
- This prevents building the wrong thing

**During development:**
- Stay in contact with the developer — ask to see a demo or a build as soon as something is testable
- Don't wait until "done" to start testing
- Test incrementally as pieces are ready

**After development:**
- Execute your planned test approach plus any exploratory testing
- File bugs, track them to resolution
- Verify fixes before the ticket is closed
- When satisfied, sign off

**Test approach format:**
A brief document (not a full test plan) that answers:
- What is the scope? (what feature, what user stories)
- What are the main risks? (what is most likely to break, what would be worst to break)
- What testing types will you do? (functional, exploratory, regression, DB verification)
- What will you NOT test and why? (scope exclusions)
- What are your entry and exit criteria?

---

### Requirement Review Participation

For every feature assigned to you, attend or review the requirement definition. Your job is to find problems before they become expensive:

- Ambiguous requirements: "The system should respond quickly" — how quickly exactly?
- Untestable requirements: "The UI should be user-friendly" — define user-friendly
- Missing requirements: "What happens if the user is offline when they submit?"
- Conflicting requirements: "The form must require a phone number" vs. "Phone number is optional"
- Unrealistic requirements: "All pages must load in under 100ms" — is this achievable?

For every ambiguity or gap you find before development starts, you have saved the team hours of rework.

---

### Developer Pairing

For at least 3 bugs during this stage, pair with the developer who owns the fix. Observe how they investigate the bug. Contribute your test perspective. Understand how the code is structured in that area — it will make your future test designs better.

---

## Milestones

By the end of Month 9:
- [ ] Owned testing for at least 4 features with written test approaches
- [ ] Attended or reviewed requirements for all assigned features and asked at least one clarifying question per feature
- [ ] Filed at least 5 bugs from your own testing

By the end of Month 10:
- [ ] Owned testing for at least 8 features total in this stage
- [ ] Participated in developer pairing for at least 3 bugs
- [ ] Contributed to regression suite with new test cases from features tested
- [ ] Delivered a test approach before development started for at least 2 features

---

## Hand-In Deliverable

**File name:** `handin_4_2_[yourname].md`

Compile at the end of Month 10:
- Summary of all features tested with test approach documents attached
- Summary of all bugs filed: how many were accepted, how many were disputed, how many were deferred
- Reflection: describe one requirement ambiguity you caught before development that saved rework
- Reflection: describe one time you had a disagreement with a developer and how it was resolved
- What do you want to own in Stage 4.3 that you haven't owned yet?

---

## Up Next

[Stage 4.3 — Full Contribution](./stage_4_3_full.md)
