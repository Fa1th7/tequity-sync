# Agent run plan: building the demo from the design

This file is only about **execution**: which agents run, in what order, and what can run side by side.
What to build is in `docs/DESIGN-full.md`. Agents implement its rules by section number.

- **Parallel limit:** 5 agents at once.
- **Shape:** 6 phases. Start with 1 agent, fan out to 5, narrow to 2, widen to 3, widen to 5, end with 1.
- **Reviews:** every agent's commits are reviewed before they merge, and every phase is reviewed as a whole before the next one starts (section 6).
- **Status:** plan only. No code has been written.

---

## 1. Ground rules for every agent

1. **The design is the source of truth.** Implement the rule as written in `docs/DESIGN-full.md`. If the code needs to differ, stop and report; the document is changed first, in its own commit, then the code. The brief says a demo that does something other than the document "will come up on the call".
2. **Own your files only.** Each agent has a list of files it may edit (section 4). It reads anything, edits nothing else. This is what makes parallel work mergeable.
3. **One branch per agent,** named `p<phase>-<name>`, in its own git worktree. Merged with a merge commit. **No squash, no rebase, no amend**; the brief wants every commit.
4. **Commit messages state the decision** and the design section, e.g. `Apply rule 7.2: later time wins per field, Salesforce wins a tie`.
5. **Tests use `node:test`.** An agent is done when its own tests pass and it has listed the design sections it implemented.
6. **Every agent's full transcript is saved unedited** to `chats/agents/p<phase>-<name>.md`. The brief asks for every AI chat used for the task; agent runs count.
7. **Small commits, one decision each.** One rule or one behaviour, with its test, per commit. Small commits are what make the reviews in section 6 able to find a problem at the point it was introduced.
8. **Inject the clock.** Nothing calls `Date.now()` directly; time comes from a clock passed in, so ordering tests are exact.

## 2. What the brief requires of the code

- TypeScript on Node.js 20 or newer. Runs with Node.js alone: no Docker, no database server, no other runtime.
- Salesforce is a fake we write.
- One command runs the demo from a fresh checkout: `npm install` then `npm run demo`.
- The code enforces whatever cap it is given. The design's cap is 80 calls per second; the demo sets 5 so the wait is visible.
- Four checks: a duplicate; an older event after a newer one; a webhook that must not be sent back; a pending call still there after a restart while the fake is down.
- The reviewers may ask for live changes to those, so each scenario takes its inputs as command-line options.

## 3. Technical choices for the demo

| Choice | Decision | Why |
|---|---|---|
| Database | **PGlite** (Postgres compiled to run inside Node), stored in `./data/portal` | The design is written for Postgres. This is real Postgres behaviour, on disk, with nothing to install beyond `npm install`. |
| Processes | **Our side is one process** containing the endpoint and the worker as two separate modules. The fake Salesforce is a second process. | PGlite allows one connection, so two of our processes cannot share it. See the note below. |
| HTTP | `node:http` | No framework needed |
| Running TypeScript | `tsx` | Node 20 cannot run TypeScript directly |
| Tests | `node:test` | Built into Node |
| Fake Salesforce state | In memory | It is a test double; "down" is a switch, not a crash |

**One stated difference from the design.** Design 6.9 says two processes sharing one database. The demo runs them as two modules in one process, because the embedded database takes a single connection. The boundary is kept in code: `src/inbound` and `src/outbound` never import each other, and the only thing that passes between them is rows in `outbound_queue`. A restart in the demo stops and starts that whole process, which is what the fourth check needs. This difference is to be written into the demo's README so it is not a surprise on the call.

## 4. Files and who owns them

```
src/
  contracts/   types, store interface, CRM client interface, config, hook stubs   P0
  db/          schema.sql, open.ts                                                P0
  store/       apply-edit, history, queue operations, last-agreed value           P1-A
  fake-crm/    server, controls (down, slow, reject, duplicate, delay)            P1-B
  limiter/     limiter                                                            P1-C
  http/        server shell, signature check, shape check                         P1-D
  inbound/     handle-webhook                                                     P2-A
               own-change                                                         P3-A
  outbound/    save, worker, answers                                              P2-B
               down-mode                                                          P3-B
  recovery/    read, three-way check                                              P3-C  (stretch)
  repair/      detect                                                             P4-E  (stretch)
demo/
  harness      start/stop processes, timeline printer                             P1-E
  01-duplicate, 02-older-after-newer, 03-not-sent-back, 04-restart-while-down     P4-A to P4-D
  run-all, README                                                                 P5
test/          one folder per owner, same ownership as above
```

**Hook stubs are what allow phases 3 and 4 to run in parallel.** In phase 0 the contracts define four do-nothing functions that the paths already call: `isOwnChange()`, `downMode`, `onSalesforceBack()`, `checkRepair()`. Later agents each fill in one file behind one stub and never touch the worker or the webhook handler.

## 5. Phases

| Phase | Agents in parallel | Work | Needs | Exit check |
|---|---|---|---|---|
| **0 Foundation** | **1** | Project setup, schema, contracts, hook stubs | Nothing | `npm install && npm test` runs; contracts frozen |
| **1 Independent parts** | **5** | Store and conflict rule; fake Salesforce; limiter; HTTP shell; demo harness | Phase 0 | Each part's own tests pass |
| **2 The two paths** | **2** | Inbound path; outbound path | Phase 1 | A webhook lands in the database; a portal save reaches the fake |
| **3 Rules that cross the paths** | **3** (2 without stretch) | Own-change rule; down mode and restart; recovery read | Phase 2 | Each rule's tests pass with both paths running |
| **4 Proof** | **5** (4 without stretch) | Four demo scenarios; repair call | Phase 3 | Each scenario passes alone |
| **5 Assemble and verify** | **1**, then the final review | One-command demo; fresh-checkout run; code-against-design check | Phase 4 | A new clone runs the demo with one command |

No phase starts until the one before it has passed both reviews in section 6.

**Why phase 0 is one agent.** Everything depends on the contracts. Two agents inventing interfaces at once is the surest way to make the rest unmergeable.

**Why phase 2 is only two.** There are exactly two units of work and each is one coherent file set. Splitting either would put two agents in the same files.

```
P0 foundation
 |
 +--> P1-A store + rule ----+
 +--> P1-B fake Salesforce -+--> P2-A inbound --+--> P3-A own-change -----+--> P4-A duplicate ------+
 +--> P1-C limiter ---------+                   |                         +--> P4-B older/newer ----+
 +--> P1-D HTTP shell ------+--> P2-B outbound -+--> P3-B down + restart -+--> P4-C not sent back --+--> P5 assemble --> review
 +--> P1-E demo harness ----+                   |                         +--> P4-D restart/down ---+
                                                +--> P3-C recovery read*  +--> P4-E repair call* ---+
                                                                                        * stretch
```

## 6. Reviews: every commit, every phase, then the whole

The aim is to find a problem where it was introduced, not three phases later. There are three levels, and none can be skipped.

| Level | When | What is reviewed | Who | Gate |
|---|---|---|---|---|
| **1 Commit review** | As each agent finishes its branch | That branch, commit by commit | A reviewer agent that did not write it | The branch does not merge until it passes |
| **2 Phase review** | After all of a phase's branches are merged | The merged whole | One reviewer agent, then the lead (a person) signs off | The next phase does not start until it passes |
| **3 Final review** | After phase 5 | The whole program against the whole design | A fresh agent that has seen none of the code being written | Nothing is submitted until it passes |

### Level 1: commit review

The reviewer reads the branch one commit at a time and checks each against the agent's card and the design sections it names.

- Does the commit do one thing, and does its message say what was decided?
- Does the code match the rule in the design, word for word where the design gives a table?
- Is there a test for it, and would the test fail if the rule were broken?
- Did the agent edit only the files it owns?
- Does anything call the real clock, or skip the limiter, or write outside a transaction?

Findings go back to the agent that wrote the code. It fixes them with **new commits**, never by amending, so the history shows what was found and fixed. A commit that mixes several rules is sent back to be split in the follow-up.

### Level 2: phase review

Run on the merged result, because parts that are each correct can still fail to fit.

- The full test suite passes, not only each agent's own tests.
- Every design section assigned to the phase is implemented, and none is implemented twice in different ways.
- The contracts from phase 0 were used as written. Any change to a contract is called out; it affects every later agent.
- The phase's exit check in section 5 passes.
- Every place the code and the design differ is listed. Each is settled before moving on: change the code, or change the design in its own commit.

The outcome is written to `docs/reviews/phase-<n>.md`: what was checked, what was found, what was fixed, and PASS or FAIL. That file is committed. It is also part of what the brief asks to see: how the work developed.

### How reviews fit the limit of five

Reviewers count towards the five. In a phase with five builders, commit reviews start as builders finish and free a slot. The phase review runs alone, after the merges.

| Phase | Builders | Commit reviews | Phase review |
|---|---|---|---|
| 0 | 1 | 1 | 1 |
| 1 | 5 | 5, as slots free | 1 |
| 2 | 2 | 2 (can run beside the builders) | 1 |
| 3 | 3 | 3 (2 beside the builders, 1 after) | 1 |
| 4 | 5 | 5, as slots free | 1 |
| 5 | 1 | 1 | Final review |

A reviewer never reviews code it wrote, and never fixes what it finds; it reports. Its transcript is saved to `chats/agents/` like any other.

## 7. Agent cards

### Phase 0

**P0 Foundation** (1 agent)
- Builds: `package.json` with `test` and `demo` scripts, TypeScript config, `src/contracts`, `src/db`.
- Design sections: 4 (all seven tables, every column), 2.4, 2.5.
- Must include: the injectable clock; config for the cap (default 80), ports and data folder; the four hook stubs.
- Done when: schema creates cleanly on an empty folder; contracts compile; an empty test passes.

### Phase 1 (5 in parallel)

**P1-A Store and the conflict rule** (the riskiest part; most tests)
- Design sections: 4, 7.1, 7.2, 7.3, 7.4.
- Builds: `applyEdit` (one transaction: history row, current value where the edit wins), queue operations, last agreed value.
- Tests: later wins; earlier is `superseded` and still recorded; different fields both survive; cross-side tie goes to Salesforce; Salesforce tie goes to greater `eventId`; a save is never stamped earlier than the value it replaces; the same edits in every arrival order end at the same value.

**P1-B Fake Salesforce**
- Design sections: 2.5, plus the behaviours in A12, A14, A15, A16.
- Builds: create, update, changed-since; sends webhooks with `eventId`, `occurredAt`, signature, and the `originId` it was given.
- Controls: go down, come back, answer "slow down", reject a named value, deliver a webhook twice, hold a webhook and release it later.
- Counts the calls it receives in each second, so a scenario can prove the cap held.

**P1-C Limiter**
- Design section: 6.4.
- Tests: never more than the configured number in any one-second window; starts empty; honours a pause.

**P1-D HTTP shell**
- Design sections: 5.1, 5.2 steps 1 and 2.
- Builds: the server, signature check, shape check, the four answers. Unknown field names are ignored, not refused.

**P1-E Demo harness**
- Builds: start and stop our process and the fake; wait-until helpers; a timeline printer that shows each step with its time; an assertion helper that fails the scenario loudly.

### Phase 2 (2 in parallel)

**P2-A Inbound path**
- Design sections: 5.2 steps 3 to 7, 5.3, 8.1, 8.2.
- Uses: P1-A, P1-D. Calls the `isOwnChange()` stub at step 4.
- Tests: duplicate changes nothing and writes no history; two copies at once; update before create; contact before its customer.

**P2-B Outbound path**
- Design sections: 6.2, 6.3, 6.5, 6.6, 6.7, 7.5.
- Uses: P1-A, P1-C, the CRM client contract. Sends `originId` on every call from the start.
- Tests: save writes edit and queue row together; order per record; several fields in one call; stale entry not sent; each of the four answers; rejection restores the last agreed value and stores the reason.

### Phase 3 (3 in parallel; 2 without stretch)

**P3-A Own-change rule**
- Design sections: 9.2, 9.3. Fills `isOwnChange()`.
- Tests: returning webhook writes no history and causes no call; create's webhook arriving before the reply attaches the id and creates nothing; an altered value is kept as a Salesforce edit.

**P3-B Down mode and restart**
- Design sections: 6.5 (down mode), 10.2, 10.3. Fills `downMode`.
- Tests: after 10 failures only test calls go out; entries left in `sending` return to `pending` on start; nothing is lost across a stop and start.

**P3-C Recovery read** *(stretch)*
- Design sections: 10.4, 10.5, 10.6. Fills `onSalesforceBack()`.
- Tests: every row of both tables in 10.5.

### Phase 4 (5 in parallel; 4 without stretch)

Each scenario is one file, runs alone, takes its inputs as options, prints a timeline, and ends with PASS or FAIL.

| Agent | Scenario | It must show |
|---|---|---|
| **P4-A** | Duplicate webhook | Same event sent twice: one history row, both answered 200 |
| **P4-B** | Older after newer | `evt_1002` then `evt_1001`: the newer value stays, the older is recorded as `superseded` |
| **P4-C** | Not sent back | A portal edit causes exactly one call; its returning webhook causes none. A sales edit causes none. |
| **P4-D** | Restart while the fake is down | Fake down; 20 saves; stop and start our process; 20 still pending; fake up; drained at 5 per second, and the fake's own counter never saw more than 5 in a second |
| **P4-E** *(stretch)* | Repair call (7.7) | Fills `checkRepair()`; scenario reproduces the 10:00 / 10:05 case and shows both sides end equal |

### Phase 5 (1 agent, then the final review)

**P5 Assemble**
- Builds: `npm run demo` running the scenarios in order; the demo README, including the one stated difference from the design (section 3).
- Check: delete the folder, clone again, `npm install`, `npm run demo`, on Node 20.

**P5 Final review** is review level 3 in section 6.

## 8. What is and is not built

| | Items |
|---|---|
| **Must** | Phases 0, 1, 2; P3-A; P3-B; P4-A to P4-D; phase 5. These cover the brief's four checks and the cap. |
| **Stretch** | P3-C recovery read; P4-E repair call. Designed in full; built only if time allows. |
| **Not built** | People matching (4.9); the hourly run of the recovery read; history backfill; portal screens. |

Whatever is not built stays listed in `DESIGN.md` section 12 as designed but not coded, so the document and the demo do not disagree.

## 9. The prompt each agent starts with

```
You are agent <id> on the two-way sync demo.
Read docs/DESIGN-full.md sections <list> and docs/AGENT-RUN-PLAN.md sections 1 to 4.
Your card is "<card name>" in section 7. You may edit only: <files>.
Work on branch p<phase>-<name>. Make small commits, one decision each; each message states the decision and the design section.
Your commits will be reviewed one by one before they merge. Fix findings with new commits; never amend.
Write tests with node:test. You are done when your tests pass.
If the design is unclear or you believe it is wrong, stop and report. Do not change the rule in code.
Finish by listing: design sections implemented, tests added, anything you could not do.
```
