# Two-way sync of customer and contact records

Tequity Round 1 exercise. Design first; code only if time allows.

## Read in this order

1. `docs/problem-statement.html` - the brief, as received
2. `docs/problem-understanding.html` - the brief restated block by block
3. `docs/PRD-system.md` - what we are building: goals, requirements, hard cases, open questions
4. `docs/PRD-assignment.md` - what the submission must contain and how it is judged
5. `docs/system-design.html` - the design as a visual tour, for anyone who wants to read it quickly
6. `DESIGN.md` - the design document, short version: every rule, table and the arithmetic (the main deliverable)
7. `docs/DESIGN-full.md` - the same design in full, with reasoning, edge cases and worked examples; build from this one
8. `docs/AGENT-RUN-PLAN.md` - how the system would be built for production by an agent harness: phases, up to five agents in parallel, test-first, a review after every phase
9. **AI chat history, full and unedited:** https://claude.ai/share/f2215a17-3696-4f66-b600-c80d305f8c95
   The whole task was done in this one chat. It is shared as a link, not stored as a file in this repo; see `chats/README.md`.

## How the work is done

One chunk at a time. Each chunk answers one question, is written into `DESIGN.md`, and gets its own commit whose message states the decision. No squashing.
