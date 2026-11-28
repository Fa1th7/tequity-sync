# Agent run plan: building the sync for production

This file is only about **execution**. Give it to an agent harness and its main agent can run the whole build: start the agents, review their work, merge it, and move phase by phase to the end.

- **What to build** is in `docs/DESIGN-full.md`. This plan never restates a rule; it points to the section.
- **Target:** production. Real Postgres, two processes, the full design.
- **Parallel limit:** 5 agents at once, reviewers included.
- **Shape:** 1 → 5 → 3 → 5 → 5 → 3 → final review.
- **Method:** test first, always (section 4).
- **Reviews:** every agent branch, every phase, then the whole (section 8).
- **Status:** plan only. No code has been written.

---

## 1. For the main agent: how to run this plan

You are the main agent. You do not write product code. You start agents, check their work, merge it, and keep the record. You are the only one who talks to the human.

**Before phase 0**
1. Read `docs/DESIGN-full.md` in full, then this file.
2. Create `docs/run/STATUS.md` (one line per agent: phase, id, state, branch) and `docs/run/DECISIONS.md` (empty). Commit.
3. Check the base in section 5 is available: Node 20 or newer, Postgres reachable. If not, ask the human.

**For each phase, in order**
1. Confirm the previous phase's review file says PASS.
2. Start the phase's builder agents, at most 5 running at once, each with the builder prompt (section 10) and its card (section 9). Each gets its own branch, git worktree and test database.
3. When a builder reports done, start a commit reviewer for its branch (section 8, level 1).
4. Send findings back to the same builder. It fixes them test-first with new commits. Repeat review. **After two rounds that still fail, stop that branch and ask the human.**
5. Merge each passed branch into `main` with a merge commit. Run the full suite after every merge. A red suite is fixed before the next merge.
6. When all branches are merged, start the phase reviewer (level 2). Write its result to `docs/reviews/phase-<n>.md` and commit.
7. PASS: update `STATUS.md`, send the human a short phase summary, and go on. FAIL: fix through the owning builder, review again.

**After the last phase:** run the final review (level 3). Nothing is released until it passes.

**Always**
- Keep `STATUS.md` current, so a restarted harness can resume from it.
- Save every agent's full transcript, unedited, to `chats/agents/p<phase>-<id>.md`.
- Never squash, rebase or amend. Every commit is kept.

## 2. When the main agent asks the human

Sub-agents never ask the human. They report to you; you decide whether it needs the human.

**Ask when:**

| Situation | Why it cannot be decided by an agent |
|---|---|
| The design is unclear, silent, or contradicts itself | A rule must not be guessed |
| An agent believes a design rule is wrong | The design changes first, by the human's decision, in its own commit |
| A phase-0 contract needs to change after phase 0 | It affects every other agent |
| A branch fails review twice | Something is wrong with the card or the design |
| A client answer is needed (section 11) | Only the human can get it |
| A tool, credential or environment is missing | Outside your reach |

**How to ask:** one message, numbered questions. For each: what is blocked, the options, and the one you recommend. Keep every unblocked agent working while you wait. Write the answer into `docs/run/DECISIONS.md` and commit before acting on it.

**Do not ask** about things the design already answers, naming, or layout inside a file an agent owns.

## 3. Ground rules for every agent

1. **The design is the source of truth.** If the code needs to differ, stop and report. Never change a rule in code.
2. **Test first.** No product code without a failing test (section 4).
3. **Own your files only.** Edit only the files on your card (section 6). Read anything.
4. **One branch per agent,** `p<phase>-<id>`, in its own worktree, with its own database `sync_<id>`.
5. **Small commits, one decision each.** The message states the decision and the design section.
6. **Never squash, rebase or amend.** Fix with new commits.
7. **Inject the clock.** No direct calls to the system clock; time comes from the clock passed in.
8. **Every database write goes through a transaction** as the design groups it (4.7).
9. **Every call to Salesforce goes through the limiter** (6.4). No exceptions.
10. **Finish with a report:** design sections implemented, tests added, anything not done, anything you think is wrong.

## 4. Test-first development

Every behaviour is built in this loop. The order is not optional.

| Step | Do | Commit |
|---|---|---|
| 1 Red | Write one test from one design rule. Name it by section: `7.2 an earlier edit is recorded as superseded`. Run it. It must **fail, and for the right reason.** | `test(7.2): ...` |
| 2 Green | Write the least code that makes it pass. Run the **whole** suite. | `feat(7.2): ...` |
| 3 Tidy | Clean up with everything still passing. | `refactor: ...` |

Then the next rule.

**The design's tables are the test list.** Each row is one test:

| Design table | Rows to turn into tests |
|---|---|
| 7.2 The rule | All five outcomes |
| 5.1 Answers | Each status |
| 6.5 What we do with each answer | All four answers, and down mode |
| 8.1 and 8.2 | Each situation |
| 10.5 Applying a recovered record | Both tables, every row, and the stale-write guard |

**Rules about tests**
- A test is never deleted, skipped or loosened to make the suite pass. If a test's expectation is wrong, the design is wrong; report it.
- **A bug is fixed test-first.** Whoever finds it, in review or later, the first commit is a test that reproduces it and fails. The fix follows. That test then guards against the bug returning.
- **`main` is always green.** The full suite runs before every commit on a branch after step 2, after every merge, and in every phase review. This is the regression check.
- The reviewer checks the order: it checks out the `test` commit alone and confirms the test fails there.

**Kinds of test**

| Kind | Checks | Runs against |
|---|---|---|
| Unit | One rule in isolation, such as the comparison in 7.2 | Nothing external |
| Integration | A rule with its database writes and transactions | Postgres |
| Contract | The Salesforce client behaves as 2.5 says | The fake now; the real adapter later, same tests |
| Scenario | A whole behaviour across both processes, such as the outage | Both processes, Postgres, the fake |

One property test is required: for a random set of edits to one field, **every arrival order ends at the same value** (7.2).

## 5. Technical base

| Choice | Decision |
|---|---|
| Language and runtime | TypeScript, strict, on Node.js 20 or newer |
| Database | **Postgres.** Local and test instances from a container file in `ops/`. One database per agent and per test run. |
| Schema changes | Plain SQL migration files, applied in order |
| Processes | **Two,** as in design 6.9: `endpoint` (webhooks and the portal save API) and `worker`. They share only the database. |
| HTTP | `node:http` |
| Tests | `node:test`; `npm test` runs everything |
| Salesforce in tests | A fake we write, behind the client contract |
| The cap | Configurable. 80 by default. Scenarios may set it lower so waits are visible; the code enforces whatever it is given. |

## 6. Files and who owns them

```
src/
  contracts/      types, store and client interfaces, config, hook stubs    P0
  db/             migrations, connection                                    P0
  bin/            endpoint.ts, worker.ts                                    P0 (shells), P5-A
  store/          apply-edit, history, queue, last agreed value             P1-A
  crm/fake/       fake Salesforce and its controls                          P1-B
  crm/salesforce/ real adapter                                              P4-E (gated)
  limiter/                                                                  P1-C
  http/           server shell, signature, shape, answers                   P1-D
  metrics/        registry, logging                                         P1-E
                  the three numbers                                         P3-E
  inbound/        handle-webhook                                            P2-A
                  own-change                                                P3-A
  outbound/       save, worker loop, answers                                P2-B
                  down-mode                                                 P3-B
  people/                                                                   P2-C
  recovery/       read, three-way check, hourly schedule                    P3-C
  repair/                                                                   P3-D
test/
  unit/ integration/     same owners as the code they test
  contract/              P1-B
  scenarios/harness      P1-E
  scenarios/*            P4-A to P4-D
ops/              container file, deploy config, runbook                    P0, P5
docs/reviews/     one file per phase                                        main agent
docs/run/         STATUS.md, DECISIONS.md                                   main agent
```

**Hook stubs make the later phases parallel.** Phase 0 defines do-nothing functions that the two paths already call: `isOwnChange()`, `downMode`, `onSalesforceBack()`, `checkRepair()`, and the metric emitters. Each later agent fills one file behind one stub and never edits the webhook handler or the worker loop.

## 7. Phases

| Phase | Builders in parallel | Work | Needs | Exit check |
|---|---|---|---|---|
| **0 Foundation** | **1** | Project, schema, contracts, stubs, test base | Nothing | Migrations apply to an empty database; `npm test` runs; contracts frozen |
| **1 Independent parts** | **5** | Store and conflict rule; fake Salesforce; limiter; HTTP shell; scenario harness and metrics base | 0 | Each part's tests pass; the property test passes |
| **2 The two paths** | **3** | Inbound; outbound; people matching | 1 | A webhook reaches the database; a portal save reaches the fake |
| **3 Rules across the paths** | **5** | Own-change; down mode and restart; recovery read; repair call; the three numbers | 2 | Each rule's tests pass with both paths running |
| **4 Whole-system proof** | **5** | The brief's four checks; the outage; conflicts and repair; load run; real adapter | 3 | Every scenario passes; numbers match design 10.7 |
| **5 Release readiness** | **3** | Packaging; runbook and alerts; failure and security pass | 4 | A clean machine can deploy and run from the runbook |
| **Final review** | **1** | Whole program against whole design | 5 | No unexplained difference |

**Why phase 0 is one agent.** Everything depends on the contracts. Two agents inventing interfaces at once would make the rest unmergeable.

**Why phase 2 is three, not five.** Three coherent units exist. Splitting any would put two agents in the same files.

```
P0 foundation
 |
 +-> P1-A store + rule ---+                 +-> P3-A own-change ---+   +-> P4-A four checks ----+
 +-> P1-B fake + contract +-> P2-A inbound -+-> P3-B down/restart -+   +-> P4-B outage ---------+   +-> P5-A packaging -+
 +-> P1-C limiter --------+-> P2-B outbound +-> P3-C recovery read +-->+-> P4-C conflict/repair +-->+-> P5-B runbook ---+--> final review
 +-> P1-D HTTP shell -----+-> P2-C people --+-> P3-D repair call --+   +-> P4-D load run -------+   +-> P5-C failures --+
 +-> P1-E harness/metrics +                 +-> P3-E three numbers +   +-> P4-E real adapter* --+
                                                                               * gated on client answers
```

## 8. Reviews: every branch, every phase, then the whole

The aim is to find a problem where it was introduced. None of the three levels can be skipped.

| Level | When | What | Who | Gate |
|---|---|---|---|---|
| **1 Commit review** | Each builder reports done | Its branch, commit by commit | A reviewer agent that did not write it | No merge until it passes |
| **2 Phase review** | All of a phase's branches are merged | The merged whole | One reviewer agent | No next phase until PASS |
| **3 Final review** | After phase 5 | The whole program against the whole design | A fresh agent that saw none of the code being written | No release until it passes |

**Level 1 checks, per commit**
- One decision, and the message says what it is.
- A `test` commit comes before its `feat` commit, and the test fails when checked out alone.
- The code matches the design's rule; where the design gives a table, every row has a test.
- Only owned files were edited.
- No direct clock call, no call that skips the limiter, no write outside its transaction.

**Level 2 checks, on the merged result**
- The full suite passes.
- Every design section assigned to the phase is implemented, and none twice in different ways.
- Phase-0 contracts were used as written.
- The phase's exit check passes.
- Every difference between code and design is listed and settled: fix the code, or ask the human to change the design.

The result goes to `docs/reviews/phase-<n>.md`: what was checked, what was found, what was fixed, PASS or FAIL.

**Reviewers and the limit of five.** Reviewers count. In a five-builder phase, commit reviews start as builders finish and free a slot. The phase review runs alone after the merges. A reviewer never reviews its own code and never fixes what it finds; it reports.

## 9. Agent cards

Each card lists what to build, the design sections, and the **tests to write first**.

### Phase 0

**P0 Foundation**
- Build: project and scripts; container file for Postgres; migrations for all seven tables in design 4 with every column, `changes` partitioned by month; `src/contracts`; hook stubs; the injectable clock; test helpers that give each test a clean database; shells for the two processes.
- Design: 4, 2.4, 2.5, 6.9.
- Tests first: migrations apply to an empty database and again without error; `event_id` and `salesforce_id` refuse duplicates; each stub is callable and does nothing.

### Phase 1 (5 in parallel)

**P1-A Store and the conflict rule** (riskiest part; most tests)
- Design: 4.1 to 4.7, 7.1 to 7.4.
- Tests first: every row of 7.2; an earlier edit is still recorded; different fields both survive; a save is never stamped earlier than the value it replaces; the property test on arrival order; a portal save writes edit, value and queue row together or not at all; last agreed value.

**P1-B Fake Salesforce and the contract suite**
- Design: 2.5, A12 to A16.
- Build: create, update, changed-since in pages; webhooks with `eventId`, `occurredAt`, signature, and the `originId` it was given; controls to go down, slow down, reject, deliver twice, hold and release; a per-second call counter.
- Tests first: the contract suite itself, written against the client interface so the real adapter can later run the same tests.

**P1-C Limiter**
- Design: 6.4.
- Tests first: never more than the configured number in any one-second window; starts empty; honours a pause; all callers share one limiter.

**P1-D HTTP shell**
- Design: 5.1, 5.2 steps 1 and 2.
- Tests first: each answer in 5.1; a bad signature stores nothing; unknown field names are ignored and the rest kept; an object type we do not sync gets 200.

**P1-E Scenario harness and metrics base**
- Build: start and stop both processes and the fake; a controllable clock for scenarios; wait-until helpers; a metrics registry and structured logging used by later agents.
- Tests first: the harness can start, stop and restart each process; a registered metric can be read back.

### Phase 2 (3 in parallel)

**P2-A Inbound path**
- Design: 5.2 steps 3 to 7, 5.3, 5.4, 8.1, 8.2.
- Tests first: a duplicate changes nothing and writes no history; two copies at once; a crash between steps leaves nothing half-done; an update before its create; a contact before its customer; 200 is sent only after the commit.

**P2-B Outbound path and the portal save**
- Design: 6.2, 6.3, 6.5 (answers), 6.6, 6.7, 7.5.
- Tests first: order per record; several fields in one call; a stale entry is not sent; each answer in 6.5; a rejection restores the last agreed value and stores the reason in full; a rejected create; `originId` and our record id are on every call; `confirmed_at` is set.

**P2-C People matching**
- Design: 4.9.
- Tests first: matched shows the person; unmatched keeps the email; an unknown person never blocks an edit; history keeps the value as received; outbound owner uses the Salesforce user id when known.

### Phase 3 (5 in parallel)

**P3-A Own-change rule**
- Design: 9.2, 9.3. Fills `isOwnChange()`.
- Tests first: a returning webhook writes no history, changes no author, causes no call; `salesforce_applied_at` keeps the later time; a create's webhook before its reply attaches the id and creates nothing; an altered value is kept as a Salesforce edit; an unknown `originId` is a normal edit.

**P3-B Down mode and restart**
- Design: 6.5 (down mode), 10.2, 10.3. Fills `downMode`.
- Tests first: after 10 failures only test calls go out, one per 10 seconds; a successful test call resumes sending; entries in `sending` return to `pending` on start; nothing is lost across a stop and start.

**P3-C Recovery read**
- Design: 10.4, 10.5, 10.6. Fills `onSalesforceBack()`.
- Tests first: every row of both tables in 10.5; the stale-write guard; an unseen record is created; `checked_until` moves only after success; the hourly run is postponed during catch-up.

**P3-D Repair call**
- Design: 7.7. Fills `checkRepair()`.
- Tests first: the 10:00 / 10:05 case ends with both sides equal; no repair when our write landed first; the repair's own webhook is ignored; no history row is added; a repair that is no longer current is not sent.

**P3-E The three numbers**
- Design: 11.
- Tests first: each number is computed correctly from known data; each threshold fires at its value and not below.

### Phase 4 (5 in parallel)

Scenarios run both processes against Postgres and the fake.

| Agent | Scenario set | Must show |
|---|---|---|
| **P4-A** | The brief's four checks | Duplicate; older after newer; not sent back; pending call survives a restart while the fake is down |
| **P4-B** | The outage (10) | Queue builds, down mode holds, recovery read precedes the drain, drain time at a scaled rate matches the arithmetic in 10.7, the cap is never exceeded |
| **P4-C** | Conflicts | The brief's phone-and-city story; same field from both sides; two portal users; rejection; repair |
| **P4-D** | Load run against the fake | At 20 edits per second each side, sync delay stays under 30 seconds and calls stay at or under the cap |
| **P4-E** | Real Salesforce adapter *(gated, section 11)* | The contract suite from P1-B passes against it |

### Phase 5 (3 in parallel)

**P5-A Packaging:** the two processes as deployable units; migrations on deploy; configuration and secrets from the environment; clean shutdown that finishes the call in hand.
**P5-B Runbook and alerts:** the three alerts from 11 wired to their thresholds; what to do for each; the outage procedure; how to read the queue.
**P5-C Failure and security pass:** request size limits, secret rotation for the signature, behaviour when Postgres is unreachable. Each finding is fixed test-first.

## 10. Prompts

**Builder**
```
You are builder <id> on the two-way sync build.
Read docs/DESIGN-full.md sections <list>, and docs/AGENT-RUN-PLAN.md sections 3, 4, 5 and 6.
Your card is "<card name>" in section 9. You may edit only: <files>.
Branch p<phase>-<id>. Database sync_<id>.
Work test-first: for each rule, commit a failing test, then the code that passes it. Start with the
"tests first" list on your card. Run the whole suite before each commit.
Small commits, one decision each, message names the design section. Never amend.
If the design is unclear or looks wrong, stop and report to the main agent. Do not guess a rule.
Finish with: sections implemented, tests added, not done, concerns.
```

**Commit reviewer**
```
You are reviewing branch p<phase>-<id>. You did not write it and you will not change it.
Read the card, the design sections it names, and docs/AGENT-RUN-PLAN.md section 8, level 1.
Go commit by commit. For each test commit, check it out alone and confirm the test fails.
Report findings as a list: commit, file, what the design says, what the code does. End with PASS or FAIL.
```

**Phase reviewer**
```
You are reviewing phase <n> as merged on main. You wrote none of it and you will not change it.
Read docs/DESIGN-full.md and docs/AGENT-RUN-PLAN.md section 8, level 2. Run the full suite and the phase's exit check.
Write docs/reviews/phase-<n>.md: checked, found, PASS or FAIL.
```

## 11. Scope

| | Items |
|---|---|
| **Built** | Everything in `docs/DESIGN-full.md` sections 4 to 11. |
| **Gated on client answers** | The real Salesforce adapter (P4-E). It needs A6, A7, A14 and A16 confirmed, and a test Salesforce to run against. Everything else is built against the client contract and the fake, so nothing else waits. If the answers are missing when phase 4 starts, the main agent asks the human and continues with the other four agents. |
| **Not built** | What design section 12 leaves out: first load of the 5 million records, retention policy, cross-side duplicate matching, history backfill (until A8 is answered), more than one worker, portal screens. |

**A note on the exercise.** The brief's optional code must run with Node.js alone and says a service we would ship is out of scope. This plan is for production and needs Postgres, so code built from it does not meet that rule as it stands. Whether any code is submitted for the exercise is the lead's decision.
