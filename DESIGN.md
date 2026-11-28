# Design: two-way sync of customer and contact records

This is the short version: every rule, every table, and the arithmetic.
The reasoning behind each rule, the edge cases and the worked examples are in `docs/DESIGN-full.md`, which is the file to build from. Section numbers match.

---

## 1. Assumptions, and the questions we would ask

### 1.1 Assumptions

| # | We assume | If the answer goes the other way |
|---|---|---|
| A1 | Peak portal edits: **20 per second**. Deliberately high: 200 users saving once a minute is about 3. Held for all 6 hours of an outage. | At 50/s catch-up is 600 minutes, not 121. At 80/s or more it never drains; we would need batch calls. |
| A2 | Quiet hour: 1 portal edit per second. | Only changes how far under 30 s everyday sync lands. |
| A3 | Peak Salesforce edits: 20 per second. These arrive as webhooks and do not spend the cap. | A larger recovery read and larger webhook bursts. |
| A4 | We send at **80 calls per second**, 20% under the cap of 100. | n/a (our choice) |
| A5 | A webhook carries **only the changed fields**. | With a full record we compare it with what we hold and treat only the differing fields as changed. |
| A6 | We can ask Salesforce which records **changed since a time**. It returns current values, the last modifier and the record's last-changed time. *Not in the brief.* | Recovery means comparing all 5,000,000 records: about 17 hours. |
| A7 | That read returns **200 records per request**. | Catch-up is 280 minutes, not 121. |
| A8 | We do **not** assume Salesforce can replay missed events or give per-field history. | If it can, we backfill history at the lowest priority. |
| A9 | A list of Salesforce users exists, to match people by email. | Everyone falls back to their email; nothing else changes. |
| A10 | The record API's reply does not include the time Salesforce applied the change. | We read that time from the reply instead of from the returning webhook. |
| A11 | Webhooks are signed with a shared secret. | We restrict the endpoint by network address, which is weaker. |
| A12 | Salesforce retries a webhook that did not get a 200. | The missed change is found by the hourly read (10.6). |
| A13 | A re-sent event keeps its `eventId`. | Values still come out right; history could show an edit twice, so we would also match on content. |
| A14 | Salesforce accepts our record id on a create and recognises a repeat. *Needs a field on their side.* | A lost reply can duplicate a record; we would have to search before retrying. |
| A15 | A "slow down" answer says how long to wait. | We halve our rate and raise it gradually. |
| A16 | Salesforce accepts an `originId` on a call and returns it in the webhook. *Added field.* | We recognise our own change by its content, which is inexact (9.4). |

### 1.2 Decisions the brief handed to us

| Decision | Answer | Section |
|---|---|---|
| One service or two | Two processes, one database; only rows cross | 6.9 |
| Changed fields or full record | Changed fields | A5 |
| Time and actor on a portal save | Our database's time; the logged-in session | 7.1 |
| Field that decides the current edit | `occurredAt` on a webhook; save time on a portal edit | 7.1 |
| Peak edit rate | 20 per second | A1 |
| How far under the cap | 80 of 100 | A4 |
| Fields added to the webhook | A signature; `originId` | 2.4 |

### 1.3 Questions for the client, by how much they would change the design

1. Can Salesforce return an `originId` in the webhook (A16)?
2. Can we ask what changed since a time, in pages (A6, A7)?
3. Can Salesforce recognise a repeated create by our id (A14)?
4. Can Salesforce replay missed events or give per-field history (A8)? Without it, who-changed-what for an outage window is partial.
5. What is the real peak edit rate (A1)?
6. Does Salesforce give a per-record version number? We would order Salesforce-side edits by it instead of by time.

All 20 open questions and where each ended up: `docs/DESIGN-full.md` 1.6.

---

## 2. Systems, who calls whom, the boundary, the interfaces

```
 Sales user                                        Finance / customer-success user
     |                                                          |
     v                                                          v
+------------------+                               +-----------------------------+
|  Salesforce CRM  |                               |   Tequity portal  (ours)    |
|  (the client's)  |      public internet          |                             |
|                  |        HTTPS only             |   webhook endpoint          |
|                  | ---(A) webhook -------------> |   + portal save handler     |
|                  |                               |              |              |
|  own database    |                               |              v              |
|                  |                               |          Postgres           |
|                  |                               |              ^              |
|                  | <--(B) record API ----------- |   sync worker               |
+------------------+                               +-----------------------------+
```

| Path | Caller | Called | When | Counts against 100/s |
|---|---|---|---|---|
| A | Salesforce | Our webhook endpoint | A record changed in Salesforce | No |
| B | Our sync worker | Salesforce record API | A record changed in the portal; recovery reads; repair calls | Yes, retries included |

**Boundary.** Each side has its own database and they share nothing. HTTPS over the public internet is the only path. In both directions a message can be lost, repeated, delayed or reordered, and the other side can be unreachable.

**2.4 Interface A, webhook.** `POST /webhooks/salesforce` with `eventId`, `recordId`, `objectType`, `occurredAt`, `changedBy`, `changedFields`. We add a **signature** (the endpoint is public; we must know the sender) and **`originId`** (so we can recognise our own change coming back). Our answers are in 5.1.

**2.5 Interface B, record API.**

| Operation | We send | Salesforce returns |
|---|---|---|
| Create | Fields, our record id, `originId` | The new Salesforce id |
| Update | Salesforce id, changed fields only, `originId` | Accepted or not |
| Changed since *(assumed)* | A time and a page position | Up to 200 records: values, last modifier, last-changed time |

Every call ends one of four ways: accepted, rejected, slow down, or no usable answer.

**2.6 Inside our side.** The endpoint and save handler answer requests; the worker makes calls. They never call each other. Rows in `outbound_queue` are all that crosses.

---

## 3. Subproblems, in build order

Ordered by risk. A component appears only where a subproblem needs it.

| # | Subproblem | Why here | Brings in | Section |
|---|---|---|---|---|
| 1 | Which edit is current, per field, with history kept | Riskiest: every other rule calls it, a mistake loses data silently, and it spans two clocks | `records`, `field_values`, `changes` | 4, 7 |
| 2 | Taking a webhook safely: genuine, once, in any order | Builds directly on 1 | Endpoint, `inbound_events` | 5, 8 |
| 3 | Sending safely: survives restart, under the cap, every answer handled | Nothing may leave before this exists | `outbound_queue`, worker, limiter | 6 |
| 4 | Recognising our own change when it comes back | Needs both paths | `originId` | 9 |
| 5 | Recovering from an outage and from our own stale writes | Needs all of the above; rests on the most assumptions | Recovery read, `checked_until`, repair call | 10, 7.7 |
| 6 | Matching people across systems | Nothing depends on it | `people` | 4 |
| 7 | Watching it run | Measures what was built | Three numbers | 11 |

Duplicate detection and rate limiting were not the risky parts; both have standard answers. The effort went into 1 and 5.

---

## 4. The data we store

**The unit of truth is the field, not the record.** A phone edit and a city edit on one contact have different authors and times and must both survive.

| Table | Columns | Purpose |
|---|---|---|
| `records` | `id` (ours, primary key), `object_type`, `salesforce_id` (empty until Salesforce accepts the create; unique), `pending_parent_salesforce_id`, `created_from`, `created_at` | One row per customer or contact |
| `field_values` | `record_id` + `field` (key), `value`, `change_id`, `occurred_at`, `actor`, `source` | Current value of each field. 15 to 30 million rows. |
| `changes` | `change_id`, `record_id`, `field`, `value`, `actor`, `source` (`portal`, `salesforce`, `recovery`), `occurred_at`, `received_at`, `salesforce_event_id`, `outcome` (`applied`, `superseded`, `rejected` plus Salesforce's answer), `confirmed_at`, `salesforce_applied_at` | History. One row per field edit from either side. Only added to, never deleted. Partitioned by month. |
| `inbound_events` | `event_id` (primary key), `received_at`, `payload` | Webhooks already taken |
| `outbound_queue` | `id` (sent as `originId`), `record_id`, `kind` (`create`, `update`, `repair`), `change_ids`, `status` (`pending`, `sending`, `done`, `rejected`), `attempts`, `next_attempt_at`, `last_error`, `queued_at` | Calls waiting for Salesforce |
| `people` | `email` (lower-case, primary key), `portal_user_id`, `salesforce_user_id`, `display_name` | Matching people across systems |
| `checked_until` | One stored time | Up to when we know we have every Salesforce change |

Rules:

- **Our own `id` is the key.** A portal-created record must be usable before Salesforce has given it an id, possibly for 6 hours. Webhooks find rows by `salesforce_id`.
- **An edit that loses is still recorded**, as `superseded`. That is how "one current value" and "kept history" are both true.
- **One transaction per edit.** Portal save: `changes` + `field_values` + one `outbound_queue` row. Webhook: `inbound_events` + `changes` + `field_values`.
- **Last agreed value** of a field: its most recent value that came from Salesforce or that Salesforce accepted from us. Used in 6.6 and 10.5.
- **Contact before its customer.** Inbound: keep the contact, store the customer's Salesforce id in `pending_parent_salesforce_id`, complete the link when the customer arrives. Outbound: the contact's create waits until its customer has a `salesforce_id`.
- **People.** Owner is a field; actor is who made an edit. Each value is stored as received and looked up in `people` by email. Matched: shown as one named person. Not matched: the email is kept and shown; an edit is never blocked. Outbound owner uses `salesforce_user_id` if known, else the email.
- **Retention.** Keep everything. The policy is future scope (12).

---

## 5. Inbound path: webhook to our database

**5.1 Answers**

| Answer | Meaning |
|---|---|
| 200 | Applied, or already applied (duplicate), or not something we sync |
| 400 | Body unreadable or a required field missing. Store nothing. |
| 401 | Signature check failed. Store nothing. |
| 500 / 503 | We could not save it. Salesforce should retry. |

**5.2 Steps.** Nothing is stored before step 3. Steps 3 to 6 are one transaction.

1. Verify the signature.
2. Check the shape. Field names outside our nine are **ignored, not refused**; the in-scope fields are applied. An object type we do not sync gets 200 and is not applied.
3. Insert the `eventId`. Already there: answer 200 and stop (8.1).
4. If it carries an `originId` that is ours, follow 9.2 and go to step 7.
5. Find the record by `salesforce_id`. None: create it (5.3).
6. Apply each changed field with the rule in 7.2: one `changes` row per field, update `field_values` where the edit wins.
7. Answer 200.

**5.3 A webhook for a record we do not have** is treated as a create, even if it is an update that overtook its create. The late create then fills in only the fields that have no newer value. In a contact webhook, the `customer` value is translated from Salesforce's id to ours.

**5.4 We answer only after the change is saved.** There is never a moment when Salesforce believes we hold an event that exists only in memory. In a burst Salesforce waits or retries; nothing is lost. If Salesforce demanded faster answers than we can give, we would save the raw webhook in `inbound_events`, answer, and apply from that table.

**5.5 The inbound path makes no calls to Salesforce** and queues nothing for it, except the repair call (7.7).

---

## 6. Outbound path: portal edit to Salesforce call

**6.2 The save** writes to Postgres only (one transaction, section 4) and returns. It never calls Salesforce. A direct call that queued only on failure would lose the edit if we crashed in between.

**6.3 The worker**, one process, looks for work every second:

1. Take the oldest due `pending` entries. Entries for one record go in order; different records go side by side.
2. **Check the edit is still current.** If a later edit replaced it, mark it `done` and do not call.
3. Put all pending, still-current fields of that record into **one call**.
4. Take a slot from the limiter.
5. Mark `sending`, call, handle the answer.

After a restart, entries left in `sending` go back to `pending`. Re-sending an update is harmless; a create is covered by 6.7.

**6.4 The limiter.** One limiter in the worker at **80 calls per second**. Every call of every kind goes through it, retries included, so failures cannot push us over the cap. It starts empty after a restart. The queue does not prevent rate limiting; the limiter on the way out does.

**6.5 Answers**

| Salesforce answers | We do |
|---|---|
| Accepted | Mark `done`, set `confirmed_at`. On a create, store the `salesforce_id`. |
| Slow down | Keep the entry. Pause all sending for the stated time. |
| No usable answer | Keep the entry. Retry after 1 s, 2 s, 4 s, doubling up to 60 s. |
| Rejected | Do not retry. See 6.6. |

**Down mode.** After 10 calls in a row with no usable answer, stop sending and make one test call every 10 seconds. Over 6 hours that is 2,160 calls instead of 1,728,000 wasted tries.

**6.6 A rejected edit is put back, with its reason.**

1. Its `changes` row becomes `rejected`, with Salesforce's status, error code, message and time stored in full.
2. If it is still current, the field returns to the **last agreed value**, which is what Salesforce holds. Not to an earlier portal edit that never reached Salesforce.
3. The portal shows the user the edit was not accepted and why.
4. A call that carried several fields is rejected whole; all are put back.
5. A rejected **create** cannot be put back. The record stays in the portal marked as not in Salesforce; edits behind it wait; a corrected save queues a new create.

**6.7 A create whose reply is lost** would duplicate the record on retry. We send our record id with every create so Salesforce recognises the repeat (A14).

**6.8 Thirty seconds.** The queue fills at up to 20 per second and empties at up to 80, so it does not build up. Delay is the worker's one-second look plus the call: one to two seconds. `confirmed_at - occurred_at` measures it per edit.

**6.9 Two processes, one database.** The worker being stuck on a slow Salesforce does not slow incoming webhooks.

---

## 7. The rule when both sides change the same record

**7.1 The deciding time** is stored as `occurred_at`.

| Edit from | Deciding time | Actor |
|---|---|---|
| Webhook | `occurredAt` (Salesforce's clock) | `changedBy` |
| Portal save | Our database's time at commit | The logged-in session |

Never the browser's clock; never `editedBy` from the request body. A portal save carries only the fields the user changed. **A save is never stamped earlier than the value it replaces:** its time is our database time or one millisecond after the current value's time, whichever is later.

**7.2 The rule, per field.** Edits to different fields are never compared; both apply.

| Incoming edit, against the field's current value | Result |
|---|---|
| Later | Becomes current. `applied` |
| Earlier | Current value stays. `superseded` |
| Equal, one from each side | **Salesforce wins** |
| Equal, both from Salesforce | Greater `eventId` wins |
| Equal, a webhook and a `recovery` entry | The webhook wins |

Every edit is written to `changes` whatever the outcome. **The final value depends only on which edits exist, not on the order they arrive.**

**7.3 Same side.** Two portal users on one field: both saves accepted, the later is current, the other user sees it on next load, history shows both. If the earlier is unsent when the later is saved, we send only the later value.

**7.4 We only send a value that is still current** (6.3 step 2).

**7.5 Two extra times on each portal edit:** `confirmed_at` (our clock, when Salesforce accepted) and `salesforce_applied_at` (Salesforce's clock, from the `occurredAt` of the returning webhook; the latest if there are several). **They never decide the winner.** An edit saved at 10:00 and delivered at 16:30 after an outage must not beat a Salesforce edit made at 12:00. They measure sync delay and the gap between the clocks, and they drive 7.7.

**7.6 Weak spot.** Cross-side ordering compares two clocks. If they differ by *d* seconds, same-field edits from both sides within *d* seconds can resolve the wrong way. Both stay in history. We measure *d* and watch it (11).

**7.7 Repair call.** A queued portal edit (10:00) can land in Salesforce after a sales edit (10:05) whose webhook is late. The webhook then wins on our side while Salesforce keeps our older value.

- **Detect:** the field's current value is a Salesforce edit at time *S*, and one of our writes to that field has `salesforce_applied_at` later than *S*. Both times are Salesforce's, so this is exact.
- **Check when:** a Salesforce edit wins a field, or `salesforce_applied_at` is filled.
- **Act:** queue one call of kind `repair` setting Salesforce to the current value. It uses the same queue, limiter and still-current check, and carries an `originId` so its webhook is ignored. No history row is added.

This is the one exception to "never send back what came from Salesforce". It cannot loop: only a new human edit in Salesforce triggers it.

---

## 8. Duplicate webhook; older webhook after a newer one

**8.1 Duplicate. An `eventId` is applied once.** It is the primary key of `inbound_events`, inserted in the same transaction as its changes. A second delivery finds it present: answer 200, change nothing, write no history. Two copies at once: the database lets one through. One transaction is required: id first then crash would lose the change; changes first then crash would write history twice. We key on Salesforce's `eventId`, not on content, because two real edits can set the same value.

**8.2 Older after newer. Arrival order is ignored;** each field is compared by `occurredAt` (7.2).

| Arrives | Event | `occurredAt` | Result |
|---|---|---|---|
| First | `evt_1002` phone = B | 11:30:09 | `applied` |
| Second | `evt_1001` phone = A | 11:30:04 | Phone stays B. Recorded as `superseded`. |

An older webhook is not discarded whole: it can win one field and lose another.

---

## 9. The rule that stops a loop

**9.1** Only a portal save queues a call; applying a webhook never does. One portal edit gives one accepted call, one webhook back, and zero further calls. But our own change coming back would still overwrite the real author with the integration account, add a false history entry, and could duplicate a record. So we must recognise it.

**9.2 The rule.** Every call carries an `originId`, the id of its queue entry. Salesforce returns it in the webhook. A webhook whose `originId` is ours:

- has its `eventId` recorded;
- fills `salesforce_applied_at` on its changes;
- writes no history, changes no value or author, and queues nothing.

If Salesforce altered a value we sent (reformatted a phone, say), the differing field is applied as a Salesforce edit and not sent back. An `originId` we do not know is treated as a normal edit and logged.

**9.3 Webhook for our own create arriving before the reply.** By `salesforce_id` the record is unknown and we would create a second one. `originId` leads to the queue entry and so to our record; we attach the `salesforce_id` and create nothing.

**9.4 If Salesforce cannot carry the id,** we would match by content: author is our integration account and the values match a recent call. This breaks if anyone else uses that account. Not the design; the fallback.

---

## 10. The 6-hour outage

**10.1 Two problems.** Outbound: portal edits pile up; solved by the queue and limiter. Inbound: webhooks from the window may never arrive; solved by the recovery read.

**10.2 On disk:** `outbound_queue` (every undelivered edit, about 216 MB at peak), `changes` (portal history, already complete), `field_values`, `inbound_events`, `checked_until`. If our process restarts mid-outage, the worker resets `sending` entries and goes back to test calls.

**10.3 During.** Portal users keep working; saves queue and show as waiting. The worker is in down mode. The endpoint stays up.

**10.4 When Salesforce returns** (noticed within 10 seconds):

1. **Recovery read:** every record changed since `checked_until` minus one hour of overlap.
2. **Apply it** (10.5).
3. **Drain the queue,** oldest first, with new edits joining.
4. Set `checked_until`.
5. Backfill history if Salesforce can supply it (A8).

Reading first is for correctness: we must know Salesforce's newer values before sending hours-old edits.

**10.5 Applying a recovered record.** The read's time is for the record, not the field.

No portal edit waiting on the field: same value, do nothing; different value, apply it as a `recovery` entry with the last modifier and time.

A portal edit is waiting on the field:

| Salesforce now holds | We do |
|---|---|
| The last agreed value | Send our edit |
| The same value as our edit | Mark ours done; send nothing |
| Something else; record last changed **before** our save | Ours wins; send it |
| Something else; record last changed **after** our save | Cannot tell. **Salesforce wins.** Ours is `superseded`, not sent. |

A value that differs from ours but equals one we sent and have since superseded is our own stale write (7.7): do not apply it; queue a repair. A record we have never seen is created, marked `recovery`.

*Limit:* in the last row the time may belong to a different field, so Salesforce can win a field it changed earlier than we did. Both edits stay in history.

**10.6 The same read runs every hour** over a two-hour window, because webhooks can be lost without an outage. Postponed while the queue is catching up.

```
changed by sales users + by our own calls = (20 + 20)/s x 7,200 s = 288,000 records
requests = 288,000 / 200 = 1,440 per run = 0.5% of hourly capacity (80 x 3,600)
```

**10.7 Minutes to catch up**

```
outage length              = 6 h x 3,600 s                       = 21,600 s
backlog                    = 20 portal edits/s x 21,600 s        = 432,000 calls

recovery read window       = 21,600 s + 3,600 s overlap          = 25,200 s
changed by sales users     = 20 edits/s x 25,200 s               = 504,000
changed by our own calls   = 20 calls/s x 3,600 s (overlap hour) =  72,000
records to read (at most)  = 504,000 + 72,000                    = 576,000
read requests              = 576,000 / 200 per request           = 2,880
time for the read          = 2,880 / 80 per s                    = 36 s

edits arriving meanwhile   = 20/s x 36 s                         = 720
calls to drain             = 432,000 + 720                       = 432,720
net drain rate             = 80 sent/s - 20 arriving/s           = 60 calls/s
drain time                 = 432,720 / 60                        = 7,212 s

total catch-up             = 36 s + 7,212 s = 7,248 s / 60       = 121 minutes
```

Worst case: every edit touches a different record and nothing is merged. The 30-second target applies again once the queue is empty.

| If | Catch-up |
|---|---|
| Peak portal edits 50/s | 1,080,000 / (80 - 50) = 36,000 s = 600 minutes |
| Peak portal edits 80/s or more | Never drains |
| Reads return one record per request | 576,000 / 80 = 7,200 s, then (432,000 + 144,000) / 60 = 9,600 s: 280 minutes |
| No "changed since" read | 5,000,000 / 80 = 62,500 s: about 17 hours |

---

## 11. Three numbers we would watch

| Number | Normal | Call someone when | Meaning |
|---|---|---|---|
| Age of the oldest undelivered entry in `outbound_queue` | 1 to 2 s | Above **30 s for 5 minutes** while Salesforce is reachable | We are breaking the 30-second promise with no outage to explain it |
| Changes the hourly read finds that no webhook delivered | 0 | More than **100 in one run**, outside an outage | Webhooks are being lost |
| Gap between Salesforce's clock and ours | Under 1 s | Above **2 s for 10 minutes** | "Later time wins" is comparing clocks that disagree |

Recorded but nobody is called: rejections by reason, "slow down" answers per minute, repair calls per hour.

---

## 12. What we are leaving out

Excluded by the brief: deletes, Salesforce login screens, a visual interface, a second region, a load test against real Salesforce.

Left out by us:

- **Data retention policy.** We keep all history; how long the client needs it is a later decision.
- **First load of the 5 million records.** Assumed already in both systems and matched.
- **The same customer created separately on both sides.** Treated as two records.
- **Backfilling Salesforce-side history after an outage.** A lowest-priority slot, unspecified until A8 is answered.
- **More than one worker.** One is enough at 80 calls per second; several would need a shared limiter.
- **Signing in to the Salesforce API.** A working credential is assumed.
- **Portal screens** for "waiting for Salesforce" and "not accepted". The states exist in the data.
- **A program.** None has been written.
