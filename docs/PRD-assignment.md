# PRD 2: What the assignment asks of us

**Tequity Round 1 exercise: deliverables, rules, and how it is judged.**

Companion to `PRD-system.md`. That file describes the system. This file describes the submission.

Source: `docs/problem-statement.html`.

---

## 1. The exercise in one paragraph

This is mainly a **design** exercise, sized at about 4 hours, with most of that time meant for the design. Tequity wants a design document a teammate could build from, the full unedited AI chat history, and a git repository with every commit. Code is optional and its absence is not held against us. They are judging the thinking and how it developed, not only the final document.

## 2. Time box

| Item | Value |
|---|---|
| Expected effort | About 4 hours, mostly design |
| Deadline | Within 24 hours of receiving the assignment, **or** before the interview call, whichever is earlier |
| Where to send | The calendar thread |
| Next round | Scheduled based on performance |

## 3. Deliverables

### Required

**D1. Design document** (the main piece)
- A few pages; long enough for the rules and the arithmetic.
- Written so a teammate who was not on the call can build from it.
- Must contain a specific rule for each of:
  - a duplicate webhook
  - a change that arrives out of order
  - a sync loop, where our own update comes back
  - the 6-hour Salesforce outage, including the minutes of arithmetic
- Must follow the 12-section outline in section 4 below.
- The assumptions and questions section goes **at the top**.

**D2. Full AI chat history, unedited**
- Every chat used for this task, every prompt, every reply.
- No cleaning, trimming, or rewriting. Wrong turns stay in.
- A single "build the sync" prompt followed by an unquestioned answer is called out as a weak submission.

**D3. Git repository with every commit**
- Every commit and its message kept. No squashing.
- Messages should say what was decided. One commit called "final" is called out as not useful.

### Optional

**D4. Code**
- Not required. "We will not treat a missing program as a gap."
- If built: TypeScript on Node.js 20 or newer.
- Must run with Node.js alone. Salesforce is faked by a program we write.
- One command runs a demo from a fresh checkout. `npm install` plus that command is the upper bound.
- Useful checks are the same four rules:
  1. a duplicate
  2. an older event after a newer one
  3. a webhook that must not be sent back to Salesforce
  4. a pending call that is still there after a restart while the fake Salesforce is down
- The demo may use a cap lower than 100 req/s so the wait is visible, but the code must enforce whatever cap it is given.
- **If code exists it must match the design.** A rule in the document with a demo that does something else "will come up on the call".

## 4. Required outline of the design document

1. Assumptions, and the questions we would ask before locking the design.
2. The systems, who calls whom, the network boundary, and the interface on each side.
3. The subproblems, in the order we would build them. Name the subproblems first; add a component only when a subproblem needs it.
4. The data we store.
5. The inbound path, from webhook to our database.
6. The outbound path, from a portal edit to a Salesforce API call.
7. The rule when both sides change the same record.
8. The rule for a duplicate webhook, and for an older webhook that arrives after a newer one.
9. The rule that stops a loop.
10. The 6-hour outage: what is on disk, how we drain it, and the minutes of arithmetic.
11. Three numbers we would watch, and the value at which we would call someone.
12. What we are leaving out of this weekend's work.

## 5. How it is evaluated

| # | What they look at | What good looks like, in their words |
|---|---|---|
| 1 | How we break the problem into subproblems | The order shows which part is risky, and why that part comes first |
| 2 | How we design the system and components | Systems, caller on each path, network boundary, and interfaces are explicit. Rules for outage, duplicates, out-of-order, and loops are specific. **The numbers close.** |
| 3 | How we prompt the AI and how thinking develops | Chats and commits show the path from first question to final design. We can point at a place we pushed back. |

## 6. The call

- **10-minute walkthrough**, in this order: assumptions and still-open questions, then the diagram (who calls whom), then the rules for conflict, order, loops, and the outage, then the arithmetic. They stop us at 10 minutes and ask questions.
- **The open questions list**: everything we would have asked before starting, including ones closed with an assumption. For each assumption, one sentence on what would change if the answer went the other way.
- **Chats and commits**: included in the submission.
- **Running demo, only if code was built**: they may ask for live changes. A duplicate, an older event after a newer one, and a restart with the fake CRM down are the likely ones.

## 7. Things the brief says in passing that are easy to miss

- "Where this note is silent, write the assumption and the question you would have asked. **We will read that list.**"
- "Name the subproblems first. Add a component only when a subproblem needs it." Architecture should follow from problems, not the reverse.
- "Show the division." The outage arithmetic must be written out, not just a result.
- "State the rate you assume, in edits per second, and use it in the arithmetic."
- "Say what you use to decide which edit is current... Name the field."
- "If you need an API this note does not give you, mark it as an assumption."
- "You may add fields [to the webhook]. Say why."
- "Pick one in the design. Say what your rule does in the other case." (changed fields versus full record)
- A question we do not have time to answer is still worth writing down.

## 8. Working rules for this repository

These follow directly from deliverables D2 and D3.

- Commit small and often. Each message states the decision made, not the files touched.
- Never squash, amend away, or rebase out history.
- Keep every AI chat for this task and export it untouched, including this one.
- When we disagree with an AI answer, say so in the chat. That record is part of what is judged.
- Understanding first (these two PRDs), then open questions and assumptions, then subproblems in risk order, then the rules, then arithmetic. Code last, if at all.

## 9. Submission checklist

- [ ] Design document follows the 12-section outline, assumptions and questions at the top
- [ ] Rule for duplicate webhook
- [ ] Rule for out-of-order change
- [ ] Rule for sync loop
- [ ] Rule for same record changed on both sides, with the deciding field named for webhook and for portal save
- [ ] 6-hour outage: what is on disk, drain method, minutes computed with the division shown
- [ ] Assumed peak edit rate stated and used
- [ ] Chosen send rate under the 100 req/s cap stated
- [ ] One service or two, and what crosses the boundary
- [ ] Changed-fields versus full-record assumption, plus behaviour in the other case
- [ ] Source of time and actor on a portal edit
- [ ] Three numbers to watch, each with a "call someone" value
- [ ] What is left out
- [ ] Open questions list, each assumption with its "if the other way" sentence
- [ ] Full unedited AI chat history exported
- [ ] Git repository with all commits intact
- [ ] 10-minute walkthrough rehearsed
- [ ] (Only if code) one-command demo from a fresh checkout, matching the document
