# Design, full build specification: two-way sync of customer and contact records

This is the complete version: every rule with its reasoning, edge cases and worked examples. Build from this file.
`DESIGN.md` at the top of the repo is the short version of the same design. The rules are the same in both; if they ever differ, that is a mistake and this file is the reference.
Background and requirement IDs (G, FR, NFR, HC, OQ, D) are in `docs/PRD-system.md`.

---

## 1. Assumptions, and the questions we would ask

Each assumption has the question behind it and one sentence on what changes if the answer goes the other way.

### 1.1 Numbers

| # | Assumption | Value |
|---|---|---|
| A1 | Peak portal-side edit rate | 20 edits/s |
| A2 | Quiet-hour portal-side edit rate | 1 edit/s |
| A3 | Peak Salesforce-side edit rate | 20 edits/s |
| A4 | Rate at which we send to Salesforce (cap is 100) | 80 requests/s, provisional until section 6 |

**A1. Peak portal edits: 20 per second.**
*Question:* how many edits per second happen in the portal at peak?
*Why 20:* it is deliberately pessimistic. 200 portal users saving once a minute would be about 3 per second. For the outage we also assume the peak holds for all 6 hours, which is 432,000 edits, close to 9% of all records.
*If the other way:* at 50 per second the backlog is 1,080,000 and the drain takes 600 minutes instead of 121; at 80 or more it never drains, and we would need to merge pending edits per record or use batch calls.

**A2. Quiet hour: 1 edit per second.**
*Question:* how many edits in a quiet hour?
*If the other way:* nothing structural. It only sets how far below 30 seconds everyday sync lands.

**A3. Peak Salesforce edits: 20 per second.**
*Question:* how many edits per second do sales users make at peak?
*Note:* these arrive as webhooks and do not spend the 100 requests/s cap. The number sizes the webhook endpoint and the post-outage recovery.
*If the other way:* a much higher rate means more records to recover after an outage and a larger burst to absorb at the endpoint.

**A4. Send rate: 80 per second.**
We run 20% under the cap to leave room for retries, which count against it. To be confirmed in section 6.

### 1.2 Webhook shape

**A5. A webhook carries only the changed fields.**
*Question:* does a webhook carry changed fields only, or the whole record?
*Why:* the sample names the field `changedFields`, and it fits field-by-field merging.
*If the other way:* with a full record, every webhook would look like an edit to every field. We would have to compare it with the values we hold and treat only the differing fields as changed, otherwise it would overwrite portal edits to other fields.

### 1.3 Recovering Salesforce edits after the outage

Portal edits made during the outage are not at risk: we record who, when and what at save time. The gap is Salesforce-side edits whose webhooks never arrive.

**A6. We can ask Salesforce which records changed since a given time.** *(API not given in the brief; marked as an assumption.)*
*Question:* can we ask Salesforce for records that changed during the 6 hours, or are those changes gone unless we already have them?
*What we assume it returns:* current values, the last person who changed the record, and the last-modified time.
*If the other way:* Salesforce edits from the outage window stay invisible until the record is next edited. The only fallback would be a full comparison of all 5 million records, which at one record per request is about 17 hours at our send rate (section 10.7).

**A7. That query returns many records per request (assume 200).**
*Question:* is the cap one record per request, or can one request return or change many?
*If the other way:* recovery reads become one call per record and have to finish before the drain starts. Catch-up goes from 121 minutes to about 280 (section 10.7).

**A8. We do not assume Salesforce can give us each individual edit from the outage window.**
*Question:* can Salesforce replay missed events, or return per-field change history?
*What we do without it:* for each field that changed, we write one history entry marked "recovered after outage", with the last modifier and time Salesforce reports. Edits in between are not recoverable and the history says so plainly rather than pretending the entry was a normal event.
*If the other way:* we backfill the missing history entries at the lowest priority, on spare capacity, after values are in sync.
*Risk for the client:* the brief says dropping history counts as losing a change. Without replay or history on the Salesforce side, the who-changed-what record for an outage window is partial. The client must either accept that or enable such a feature.

### 1.4 Priority after an outage

1. Read what changed in Salesforce (A6). Done first because pushing an old portal edit without knowing Salesforce's newer value could overwrite it.
2. Drain the outbound backlog together with live edits.
3. Backfill Salesforce-side history, only if A8 turns out to be available.

### 1.5 Outage arithmetic with these assumptions

Worked in full in section 10.7. In short:

```
backlog        = 20 edits/s x 21,600 s              = 432,000 calls
recovery read  = 2,880 requests / 80 per s          = 36 s
drain          = 432,720 calls / (80 - 20) per s    = 7,212 s
total          = 7,248 s / 60                       = 121 minutes
```

### 1.6 Where each open question ended up

Full wording of each question is in `docs/PRD-system.md`.

| Question | Outcome | Where |
|---|---|---|
| OQ-1 Edit rate at peak and in a quiet hour | Assumed: 20/s and 1/s | A1, A2 |
| OQ-2 Changed fields or whole record | Assumed: changed fields | A5 |
| OQ-3 Can we ask what changed during the outage | Assumed: yes, current values only | A6, A8 |
| OQ-4 Two portal users edit the same field | Decided: both accepted, later save is current | 7.3 |
| OQ-5 What we trust for order on a portal edit | Decided: our database's time at save | 7.1 |
| OQ-6 Identity of a portal-created record | Decided: our own id is the key | 4.1 |
| OQ-7 Contact arrives before its customer | Decided: kept with a pending link | 4.6 |
| OQ-8 What our own write looks like when it comes back | Assumed: it carries our `originId` | A16, 9.2 |
| OQ-9 Shared timestamps; per-record version | Tie rule decided; version number still a question for the client | 7.2, 7.6 |
| OQ-10 How we know a webhook is genuine | Assumed: signature | A11 |
| OQ-11 Does Salesforce retry webhooks | Assumed: yes | A12 |
| OQ-12 Salesforce rejects an update | Decided: put the old value back, keep the reason | 6.6 |
| OQ-13 Same people on both sides | Decided: match by email, fall back to the email | 4.9 |
| OQ-14 One webhook, several fields | Handled: one history row per field | 4.3, 8.2 |
| OQ-15 One record per request, or batches | Assumed: reads are paged; writes counted one per record, the worst case | A7, 10.7 |
| OQ-16 Are the 5 million records already matched | Left out; assumed yes | 12 |
| OQ-17 Same customer created on both sides | Left out | 12 |
| OQ-18 What "customer" is in Salesforce | Assumed: one object type, named consistently in the webhook | here |
| OQ-19 "Billing city" on a customer | We follow the field list: city is on the contact | here |
| OQ-20 How long history is kept | Keep all for now; policy left out | 4.8, 12 |

**Still for the client, in order of how much they would change the design:**

1. Can Salesforce carry an `originId` back in the webhook (A16)? Without it, authors and history are less exact (9.4).
2. Can we ask what changed since a time, and in pages (A6, A7)? Without it, recovery after an outage is about 17 hours, not about 2.
3. Can Salesforce recognise a repeated create by our id (A14)? Without it, a lost reply can duplicate a record.
4. Can Salesforce replay missed events or give per-field history (A8)? Without it, who-changed-what for an outage window is partial.
5. What is the real peak edit rate (A1)? Above about 50 per second the catch-up time grows from hours towards never.

### 1.7 Assumptions added in later sections

| # | Assumption | Where |
|---|---|---|
| A9 | A list of Salesforce users is available to match people by email | 4.9 |
| A10 | The record API response does not include the time Salesforce applied the change | 7.5 |
| A11 | Each webhook carries a signature made with a shared secret | 5.1 |
| A12 | Salesforce retries a webhook that did not get a 200 | 5.1 |
| A13 | A re-sent event keeps its `eventId` | 8.1 |
| A14 | Salesforce accepts our record id on a create and recognises a repeat | 6.7 |
| A15 | A "slow down" answer says how long to wait | 6.5 |
| A16 | Salesforce accepts an `originId` on a call and returns it in the webhook | 9.2 |

---

## 2. The systems, who calls whom, the boundary, and the interfaces

### 2.1 The picture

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

### 2.2 Who calls whom

| Path | Caller | Called | When | Counts against the 100/s cap |
|---|---|---|---|---|
| A | Salesforce | Our webhook endpoint | A record changed in Salesforce | No |
| B | Our sync worker | Salesforce record API | A record changed in the portal; also recovery reads and repair calls | Yes, retries included |

A sales user talks only to Salesforce. A portal user talks only to the portal.

### 2.3 The network boundary

Salesforce and the portal each keep their own database and share nothing. HTTPS over the public internet is the only path between them. Across that boundary we assume, in both directions, that a message can be lost, repeated, delayed, or arrive out of order, and that the other side can be unreachable. Every rule in sections 5 to 10 exists because of one of these.

### 2.4 Interface A: the webhook (Salesforce to us)

`POST /webhooks/salesforce`. Fields from the brief: `eventId`, `recordId`, `objectType`, `occurredAt`, `changedBy`, `changedFields` (changed fields only, A5).

Fields we add, and why:

| Added | Why |
|---|---|
| A signature (A11) | The endpoint is on the public internet; we must know the sender is Salesforce |
| `originId` (A16) | Returned when the change was caused by our own call, so we can recognise it and not treat it as a sales user's edit (section 9) |

Our answers: 200, 400, 401, 500/503 (5.1).

### 2.5 Interface B: the record API (us to Salesforce)

| Operation | We send | Salesforce returns | In the brief? |
|---|---|---|---|
| Create | Fields, our record id (A14), `originId` | The new Salesforce id | Yes; the two ids are our additions |
| Update | Salesforce id, changed fields only, `originId` | Accepted or not | Yes; `originId` is our addition |
| Changed since | A time, a page position | Up to 200 records with current values, last modifier, last-changed time (A6, A7) | No; assumption |

Four possible outcomes for any call: accepted, rejected, slow down, no usable answer (6.5).

### 2.6 The interface inside our side

Two processes, one database (6.9). The webhook endpoint and portal save handler answer requests; the sync worker makes calls. They never call each other. What crosses between them is rows in Postgres: the save handler writes `outbound_queue` entries, the worker reads them.

The portal save itself takes the record's id, the object type, and the changed fields. The time and the actor are set by the server (7.1).

## 3. The subproblems, in the order we would build them

The order is by risk: the part that everything else depends on, and where a mistake silently loses data, comes first. A component appears only where a subproblem needs it.

| # | Subproblem | Why at this point | Components it brings in | Section |
|---|---|---|---|---|
| 1 | **Which edit is current, per field, with history kept** | The riskiest. Every other rule calls this one. A mistake here loses a change without any error, and it has to work across two clocks. | `records`, `field_values`, `changes` | 4, 7 |
| 2 | **Taking a webhook safely:** genuine, once only, in any order | Builds directly on 1. Once 1 is right, order stops mattering and only duplicates need their own rule. | Webhook endpoint, `inbound_events` | 5, 8 |
| 3 | **Sending safely:** nothing lost on restart, never over the cap, each answer handled | Nothing may leave for Salesforce before this exists. | `outbound_queue`, sync worker, limiter | 6 |
| 4 | **Recognising our own change when it comes back** | Needs both paths to exist. Without it, authors are overwritten and creates can duplicate. | `originId` | 9 |
| 5 | **Recovering from an outage, and from our stale writes** | Needs everything above, and rests on the most assumptions the brief does not give us. | Recovery read, `checked_until`, repair call | 10, 7.7 |
| 6 | **Matching people across the two systems** | Improves what users see; no other rule depends on it. | `people` | 4.9 |
| 7 | **Watching it run** | Last, because it measures the things built above. | Three numbers | 11 |

Creates and record identity are not a separate step; they thread through 1 (our own id, 4.1), 3 (the lost reply, 6.7) and 4 (the early webhook, 9.3).

What did **not** turn out to be the risky part: duplicate detection and rate limiting. Both have standard, well-understood answers (a unique key; a queue with a limiter on the way out). The effort went into subproblems 1 and 5.

## 4. The data we store

The unit of truth is the **field**, not the record. The brief's own story needs it: a phone edit from Salesforce and a city edit from the portal on the same contact must both survive, and each has its own author and time. One "last updated" per record cannot express that.

Everything is in Postgres. Six tables: five for records and sync, one for people (4.9).

### 4.1 `records`: one row per customer or contact

| Column | Meaning |
|---|---|
| `id` | Our own id. Primary key. Every record has one from the moment it exists on our side. |
| `object_type` | `customer` or `contact` |
| `salesforce_id` | Salesforce's id. Empty until Salesforce has accepted the create. Unique when present. |
| `pending_parent_salesforce_id` | Contacts only. Set when a contact arrives from Salesforce before its customer has (see 4.6). |
| `created_from` | `portal` or `salesforce` |
| `created_at` | When we first stored it |

Why our own id is the key (closes OQ-6): a record created in the portal has no Salesforce id until Salesforce answers, and during an outage that can be 6 hours. It still has to be shown, edited and referenced in that time. Inbound webhooks find the row by `salesforce_id`; everything inside our system uses `id`.

### 4.2 `field_values`: the current value of each field

One row per record per field. Customers have 3 (name, status, owner); contacts have 6 (full name, phone, email, city, owner, customer).

| Column | Meaning |
|---|---|
| `record_id`, `field` | Together the primary key |
| `value` | The current value |
| `change_id` | The entry in `changes` that set this value |
| `occurred_at` | When that edit happened, according to the side it came from |
| `actor` | Who made that edit |
| `source` | `portal`, `salesforce`, or `recovery` |

Size: 5 million records with 3 to 6 fields each is between 15 and 30 million rows.

The stamp that decides whether an incoming edit replaces the current value is defined in section 7. This table only has to hold it.

### 4.3 `changes`: the history, only ever added to

One row per field edit, from either side. Rows are never updated except to record the outcome, and never deleted.

| Column | Meaning |
|---|---|
| `change_id` | Our own id for this edit. Generated by us for every edit, including portal edits, which arrive with no id. |
| `record_id`, `field`, `value` | What was set |
| `actor` | `editedBy` on a portal save, `changedBy` on a webhook |
| `source` | `portal`, `salesforce`, or `recovery` (written after an outage, see 1.3 A8) |
| `occurred_at` | Time of the edit according to its source |
| `received_at` | Time we stored it, from our database clock |
| `salesforce_event_id` | The webhook's `eventId`, when the edit came from one |
| `outcome` | `applied` if it became the current value; `superseded` if a newer edit to that field was already in place; `rejected` if Salesforce refused it (6.6), with Salesforce's answer stored alongside |
| `confirmed_at`, `salesforce_applied_at` | Portal edits only. When Salesforce accepted the call, on our clock and on Salesforce's. See 7.5. |

An edit that loses a conflict or arrives late is still written here, with outcome `superseded`. That is what makes "one current value and a kept history" true at the same time: losing is recorded, not dropped.

A webhook that changes two fields produces two rows sharing one `salesforce_event_id`.

### 4.4 `inbound_events`: webhooks we have already taken

| Column | Meaning |
|---|---|
| `event_id` | Salesforce's `eventId`. Primary key, so a second insert of the same id fails. |
| `received_at` | When it arrived |
| `payload` | The webhook body as received |

### 4.5 `outbound_queue`: calls waiting for Salesforce

| Column | Meaning |
|---|---|
| `id` | Queue entry id |
| `record_id` | Which record. Entries for one record are sent in the order they were queued. |
| `kind` | `create`, `update`, or `repair` (7.7) |
| `change_ids` | The edits this call carries |
| `status` | `pending`, `sending`, `done`, or `rejected` |
| `attempts`, `next_attempt_at`, `last_error` | Retry bookkeeping |
| `queued_at` | When it was queued |

An edit to a portal-created record that Salesforce has not accepted yet waits in this queue behind that record's `create`.

### 4.6 A contact and its customer (closes OQ-7)

A contact's `customer` field holds our id of the customer.

- **Inbound, contact arrives before its customer:** we keep the contact. The customer's Salesforce id from the webhook goes into `pending_parent_salesforce_id`, and the link is completed when that customer arrives. We do not reject the webhook, because Salesforce may not send it again.
- **Outbound, contact created in the portal under a customer Salesforce does not know yet:** the contact's `create` stays in the queue until its customer has a `salesforce_id`.

### 4.7 What is written together

Each edit is one Postgres transaction, so a crash cannot leave these disagreeing:

- **Portal save:** `changes` rows + `field_values` update + one `outbound_queue` row.
- **Webhook:** `inbound_events` row + `changes` rows + `field_values` update. Whether anything is queued for Salesforce is the loop rule, section 9.

### 4.8 History retention (closes OQ-20 for this scope)

We keep all history and delete nothing. A retention policy is out of this weekend's scope and is listed in section 12 as a decision still to make.

Upper bound on growth: both sides at their assumed peak for a full day is 40 x 86,400 = 3,456,000 rows per day; a real day is far lower. `changes` is partitioned by month so that a future policy can archive whole months without touching the rest.

### 4.9 People: owners and actors (closes OQ-13)

Two different things refer to people:

- **Owner** is a field on the record. It syncs like phone or city.
- **Actor** is who made an edit: `changedBy` on a webhook, `editedBy` on a portal save. It goes into `changes`.

The two systems have separate user accounts, so the same person may be known on one side only, or be written differently on each.

**Rule: match when we can, fall back to the email when we cannot.**

A sixth table, `people`:

| Column | Meaning |
|---|---|
| `email` | Lower-cased. Primary key. |
| `portal_user_id` | Their portal account, if they have one |
| `salesforce_user_id` | Their Salesforce user, if known |
| `display_name` | Name to show |

- Every owner or actor value is stored **as received**, and also looked up in `people` by email.
- **Matched:** the portal shows one person with a name, whichever side the value came from.
- **Not matched:** the email is kept and shown as it is. An edit is never blocked or dropped because a person is unknown.
- History always keeps the value as received, so a later change to the matching never rewrites what was recorded.
- **Outbound owner:** if the person has a `salesforce_user_id` we send that; otherwise we send the email. If Salesforce refuses the owner, it follows the rejection path in section 6.

One consequence to remember: we call Salesforce through a single integration account, so Salesforce's own records show that account as the author of every portal edit. The real author of a portal edit exists only in our `changes` table.

*Assumption (A9):* portal accounts come from our own user table. Salesforce users come from a user list or export that the brief does not mention. *If the other way:* with no Salesforce user list, `salesforce_user_id` stays empty, every person falls back to email, and the design still works.

## 5. Inbound path: from webhook to our database

### 5.1 The interface

Salesforce sends `POST /webhooks/salesforce` over HTTPS, with the body shown in the brief's sample.

| Our answer | Meaning | What Salesforce should do |
|---|---|---|
| 200 | Applied, or already applied before (duplicate) | Nothing more |
| 400 | The body cannot be read, or a required field is missing | Not retry; it will never succeed |
| 401 | The signature check failed | Not retry |
| 500 / 503 | We could not save it | Retry later |

*Assumption (A11):* each webhook carries a signature made with a secret shared between Salesforce and us, so we can tell it is genuine (OQ-10). This is a field we add to the brief's sample; the reason is that the endpoint is on the public internet and anyone can post to it. *If the other way:* with no signature we would restrict the endpoint to Salesforce's network addresses, which is weaker.

*Assumption (A12):* Salesforce retries a webhook that did not get a 200, at least for a while (OQ-11). *If the other way:* a webhook we fail to save is simply missing, and is recovered the same way as webhooks lost in an outage (section 10). Nothing else in the design changes.

### 5.2 The steps

In this order. Nothing is stored before step 3.

1. **Verify the signature.** Fails: answer 401, store nothing.
2. **Check the shape.** The body can be read and the required fields are present. Fails: answer 400, store nothing. Field names in `changedFields` that are outside our scope are **ignored, not refused**: a Salesforce record has many more fields than the nine we sync, and one webhook can mix them. The in-scope fields are applied. A webhook for an object type we do not sync is answered 200 and not applied.
3. **Record the event.** Insert `eventId` into `inbound_events`. If it is already there, this is a duplicate: answer 200 and stop (section 8.1).
4. **Is it our own change coming back?** If it carries an `originId` that is ours, follow 9.2 and go to step 7.
5. **Find the record** by `salesforce_id`. If there is none, create it (5.3).
6. **Apply each changed field** with the rule in 7.2, writing one `changes` row per field and updating `field_values` where the edit wins.
7. **Answer 200.**

Steps 3 to 6 are one Postgres transaction. If anything fails or we crash part-way, none of it is saved, we answer 500 or do not answer, and Salesforce's retry starts clean.

### 5.3 A webhook for a record we do not have

- **It is a new record created in Salesforce.** We create a `records` row with that `salesforce_id` and `created_from = salesforce`, then apply the fields.
- **It is an update whose create we never received**, or the update overtook the create. We do the same: create the row and apply the fields we were given. The other fields stay empty until their webhook arrives. When the create does arrive late, the rule in 7.2 fills in each field that has no newer value and leaves alone any field already set by a later edit.
- **A contact whose customer we do not have yet:** kept with a pending link (4.6).

In a contact webhook the `customer` value is the customer's Salesforce id; we translate it to our own id before storing.

### 5.4 We answer only after the change is saved

Decision: apply, then answer. We do not accept a webhook, answer 200, and apply it later.

- **Why:** not losing a change is the priority. With apply-then-answer there is no moment at which Salesforce believes we have an event that exists only in memory.
- **Cost:** in a burst, webhooks are handled only as fast as we can apply them. Salesforce waits or retries; nothing is lost.
- **Is it fast enough:** the assumed peak is 20 webhooks per second (A3). Each is one small transaction of a few row writes, which is far below what one Postgres instance handles.

*If the other way:* if Salesforce demands an answer within a time we cannot meet during bursts, we would switch to save-then-apply: store the raw webhook in `inbound_events` (it already has a `payload` column), answer 200, and apply from that table. The event is still on disk before we answer, so the no-loss property holds.

### 5.5 Two things the inbound path never does

- **It makes no calls to Salesforce.** Applying a webhook needs nothing fetched, so the whole 100 requests/s cap stays available for outbound.
- **It queues nothing for Salesforce.** A change that came from Salesforce is not sent back to it (section 9). The one exception is the repair call in 7.7.

## 6. Outbound path: from a portal edit to a Salesforce API call

### 6.1 The interface

We call Salesforce's record API over HTTPS. Two operations:

- **create**: we send the fields; Salesforce answers with the new record's Salesforce id.
- **update**: we send the Salesforce id and only the fields that changed.

Salesforce can answer in four ways, and each has its own handling (6.5): accepted, rejected, slow down, or no usable answer (unreachable, timeout, server error).

### 6.2 The portal save

One Postgres transaction (4.7): the `changes` rows, the `field_values` update, and one `outbound_queue` row. The user gets "saved" as soon as it commits and sees the new value at once. Nothing calls Salesforce during the save.

We never call Salesforce directly from the save and queue only on failure. A crash between the save and the call would lose the edit, and the brief requires pending calls to survive a restart.

### 6.3 The worker

One worker process drains the queue. In a loop:

1. Pick the oldest `pending` entries that are due, skipping any record that has an earlier entry not yet finished. Entries for one record go out in order; different records go out side by side.
2. **Check the edit is still current** (7.4). If a later edit has replaced it, mark the entry `done` without calling.
3. Gather every pending, still-current field for that record into **one call**. Several waiting edits to one record cost one request.
4. Take a slot from the limiter (6.4).
5. Mark the entry `sending`, make the call, handle the answer (6.5).

The worker looks for new entries every second, which adds at most one second to the sync delay.

**After a restart:** everything is in the table. Entries left in `sending` have an unknown result and are set back to `pending`. Re-sending an update is harmless: it sets the same value again. Re-sending a create is covered in 6.7.

### 6.4 The limiter

- One limiter, in the worker, set to **80 calls per second**. Every call of every kind passes through it: first tries, retries, test calls, and the recovery reads of section 10.
- Because retries pass through the same limiter, a storm of failures cannot push us over the cap.
- 80 leaves 20% under Salesforce's 100. Our count and Salesforce's will not line up to the second, and a "slow down" answer means we have already misjudged.
- After a restart the limiter starts empty, not full, so a restart cannot cause a burst.
- The queue does not prevent rate limiting by itself; the limiter on the way out of it does.

### 6.5 What we do with each answer

| Salesforce answers | What we do | Retried? |
|---|---|---|
| **Accepted** | Mark `done`. Set `confirmed_at`. On a create, store the returned `salesforce_id`. | n/a |
| **Slow down** | Keep the entry. Pause all sending for the time Salesforce states, then resume. | Yes |
| **No usable answer** | Keep the entry. Wait before the next try, doubling each time: 1 s, 2 s, 4 s, up to 60 s. | Yes |
| **Rejected** | Do not retry; it will not succeed. Handle as in 6.6. | No |

*Assumption (A15):* a "slow down" answer says how long to wait. *If the other way:* we halve our rate on each such answer and raise it back gradually after a quiet minute.

**Salesforce-is-down mode.** After 10 calls in a row get no usable answer, the worker stops normal sending and makes one test call every 10 seconds. When a test call succeeds, normal sending resumes. Failed tries count against the cap, so there is no point in spending them: over a 6-hour outage this is 2,160 test calls, against 1,728,000 if we kept trying at full rate.

### 6.6 Salesforce rejects an edit

Example: an owner Salesforce does not know, or a value that breaks one of its rules.

**Decision: put the old value back, and keep the reason.**

1. The `changes` row gets outcome `rejected`, with **Salesforce's answer stored in full**: status, error code, message, and when. The queue entry is marked `rejected` with the same detail.
2. If the rejected edit is still the current value of its field, the field goes back to the **last agreed value**: the most recent value of that field that came from Salesforce or that Salesforce accepted from us. That is what Salesforce is holding, so the two copies agree again. It does not go back to an earlier portal edit that was merged into the same call and never reached Salesforce.
3. The portal shows the user that the edit was not accepted and why.
4. The rejected edit stays in history. It happened, and the client can see who tried what.

Why keep the reason: it is what lets us tell a user mistake from a fault on our side, and fix the cause. Rejections counted by reason are also a number worth watching (section 11).

Why put the value back and not keep it flagged: the promise of this system is that the two copies agree. A portal value Salesforce has refused would stay different indefinitely.

Two edges:

- **A call that carried several fields** is rejected as a whole. All of its fields are put back.
- **A rejected create** cannot be put back, because there is no earlier state and deletes are out of scope. The record stays in the portal, clearly marked as not in Salesforce, with the reason. Edits queued behind it wait. When the user corrects and saves it, a new create is queued.

(Closes OQ-12.)

### 6.7 A create whose answer is lost

We send a create, Salesforce makes the record, and the reply never reaches us. A plain retry would make a second record in Salesforce.

*Assumption (A14):* we can send our own record `id` with a create, and Salesforce treats a repeat with the same id as the same record. Real Salesforce offers this, but it needs a field on their side, and the brief says Salesforce stays as it is, so this must be confirmed with the client.

*If the other way:* before retrying a create with an unknown result, we would have to search Salesforce for the record by its contents (for a contact, email and name). That costs an extra call and can still miss, so duplicates would remain possible. We would raise this as something the client needs to enable.

### 6.8 Does this meet 30 seconds?

While both systems are up, the queue is filled at up to 20 entries per second (A1) and emptied at up to 80. It does not build up.

```
delay = wait for the worker to look (up to 1 s) + limiter wait (none, 20 < 80) + the call itself
```

That is one to two seconds in the normal case. `confirmed_at - occurred_at` (7.5) measures it for every edit.

### 6.9 One service or two

**Two processes, one database.**

- The **webhook endpoint** (with the portal's save handler) answers requests.
- The **sync worker** drains the queue.

They never call each other. The only thing that crosses between them is rows in Postgres: the save handler writes `outbound_queue` rows and the worker reads them. Either can restart or fall over without the other noticing, and the worker being stuck on a slow Salesforce does not slow down incoming webhooks.

## 7. Rule when both sides change the same record

### 7.1 The field that decides which edit is current

Every edit carries one deciding time, stored as `occurred_at`.

| Edit comes from | Deciding time | Actor |
|---|---|---|
| Webhook | `occurredAt` in the webhook (Salesforce's clock) | `changedBy` in the webhook |
| Portal save | The time our database assigns when the save is committed (our clock) | The logged-in session |

On a portal save we do **not** use a time sent by the browser, because user devices have unreliable clocks, and we do **not** trust `editedBy` in the request body, because it can be faked. Both come from the server. (Closes OQ-5.)

A portal save carries only the fields the user changed, as in the brief's sample. A form that was opened before someone else's edit therefore cannot overwrite fields its user did not touch.

**A portal save is never stamped earlier than the value it replaces.** If our clock runs behind Salesforce's, a save could otherwise receive a time earlier than a Salesforce edit we have already applied, and the user's save would silently lose to the very value they were changing. So the save's time is our database time, or one millisecond after the current value's time, whichever is later.

### 7.2 The rule

Edits are compared **per field**. Two edits to different fields of the same record are never compared; both are applied.

When an edit to a field arrives, compare its `occurred_at` with the `occurred_at` of that field's current value:

| Incoming edit is | What happens | Outcome in `changes` |
|---|---|---|
| Later | It becomes the current value | `applied` |
| Earlier | Current value stays | `superseded` |
| Exactly equal, one from each side | **Salesforce wins** | The Salesforce edit is `applied`, the portal edit `superseded` |
| Exactly equal, both from Salesforce | The one with the greater `eventId` wins | One `applied`, one `superseded` |
| Exactly equal, a webhook and a `recovery` entry (10.5) | The webhook wins, because it carries the true author | The webhook is `applied`, the recovery entry `superseded` |

Two portal saves cannot tie: our database gives each save its place in a single order.

Every edit is written to `changes` whatever the outcome. Nothing is dropped.

**Property this gives us:** the final value depends only on the set of edits, not on the order they reach us. The same webhooks delivered in any order, or delivered twice, end at the same value. Sections 8 and 10 rely on this.

### 7.3 Concurrent edits on the same side

- **Two portal users, same field (closes OQ-4).** Both saves are accepted; neither user gets an error. The later save is current. The other user sees the newer value the next time the record loads, and history shows both edits with their authors. To Salesforce we send the edits in order; if the earlier one has not been sent yet when the later one is saved, we send only the later value. Salesforce ends at the same value and our history still holds both.
- **Two Salesforce users, same field.** Two webhooks; the rule in 7.2 orders them by `occurredAt`.

### 7.4 We only send Salesforce a value that is still current

Before a queued portal edit is sent, we check that it is still the current value of its field. If a later edit from Salesforce has replaced it while it waited, it is not sent; its `changes` row is already marked `superseded`.

Example, with Salesforce unreachable from 10:30 to 16:30:

| Time | Event |
|---|---|
| 10:00 | Finance sets city to Noida in the portal. Queued; Salesforce is about to go down and the call does not get through. |
| 12:00 | Sales sets city to Gurugram in Salesforce. We do not hear about it. |
| 16:30 | Salesforce is back. We first learn of the 12:00 edit (section 10), which is later than 10:00, so Gurugram becomes current and the 10:00 edit is `superseded`. It is never sent. |

### 7.5 Two more times we keep, and what they are not for

For every portal edit we also record, on its `changes` row:

| Column | Whose clock | Filled when |
|---|---|---|
| `confirmed_at` | Ours | Salesforce answers that it accepted the call |
| `salesforce_applied_at` | Salesforce's | From the API response if it carries a time; otherwise from the `occurredAt` of the webhook Salesforce sends back for our update |

Both are empty while the edit is still waiting to be sent.

*Assumption (A10):* the record API response does not include the time Salesforce applied the change. *If the other way:* we fill `salesforce_applied_at` straight from the response and do not wait for the returning webhook.

**These times never decide which edit is current.** In the example above, the 10:00 edit would have been applied in Salesforce at 16:30. Ordering by that time would make it beat the 12:00 edit, which is really the later one.

What they are for:
- `confirmed_at` minus `occurred_at` is the sync delay of that edit: the measurement behind the 30-second target.
- `salesforce_applied_at` against `confirmed_at` is one reading of how far the two clocks differ (7.6).
- A webhook whose time matches an update we just made is a signal for the loop rule (section 9).

### 7.6 The weak spot: two clocks

A cross-side comparison puts Salesforce's clock against ours. If they differ by *d* seconds, two edits to the **same field**, one on each side, made within *d* seconds of each other, can resolve in the wrong order.

What limits the damage:
- It needs the same field, both sides, within *d* seconds. Different fields are never affected.
- Both edits are in history with their authors and times, so the result can be explained and corrected by hand.
- Same-side ordering does not have this problem.
- We measure *d* continuously from 7.5 and watch it (section 11).

*Question for the client (OQ-9):* does Salesforce give a per-record version or sequence number? *If yes:* we would order Salesforce-side edits by it rather than by time, which removes ties and millisecond collisions on that side. Cross-side comparison would still use time.

### 7.7 When our older edit lands on top of a newer Salesforce edit

The rules above decide the right value on **our** side. They do not, alone, guarantee Salesforce ends up with it.

| Time | Event | Portal | Salesforce |
|---|---|---|---|
| 10:00 | Finance sets city to Noida. It waits in the queue. | Noida | (old) |
| 10:05 | Sales sets city to Gurugram. The webhook is delayed. | Noida | Gurugram |
| 10:06 | Our queued call lands. | Noida | **Noida** |
| 10:07 | The 10:05 webhook arrives. 10:05 is later than 10:00, so Gurugram wins on our side. | **Gurugram** | Noida |

The copies now disagree, and the correct value, Gurugram, has been overwritten in Salesforce. In normal running the window for this is a second or two. During the catch-up after an outage it is as long as the drain.

The check in 7.4 cannot prevent it, because at 10:06 we had not yet heard about the 10:05 edit.

**Rule: detect it and send one repair call.**

- **Detect.** For a field, the current value on our side comes from a Salesforce edit that happened at time *S*, and one of our own writes to that field has `salesforce_applied_at` later than *S*. Then Salesforce is holding our older value. Both times are on Salesforce's clock, so this comparison is exact and does not depend on the two clocks agreeing.
- **When we check.** Whenever a Salesforce edit wins a field, and whenever `salesforce_applied_at` is filled in (9.2).
- **Repair.** Queue one call, of kind `repair`, that sets the field in Salesforce to the current value. It goes through the same queue, limiter and still-current check as any other call, and carries an `originId`, so the webhook it causes is recognised and ignored.
- **History.** No new edit is recorded; nobody made one. Our older edit is already `superseded`. The repair is recorded on its queue entry, linked to the edit it restored.

This is the one deliberate exception to "nothing that came from Salesforce is sent back to Salesforce". It cannot loop: a repair is only ever triggered by a new edit made by a person in Salesforce, and its own webhook is ignored.

*Alternative we would ask the client about:* a way to tell Salesforce "apply this update only if the record has not changed since time T". That would stop our stale write from landing at all, but it is one more feature the brief does not give us.

## 8. Rule for a duplicate webhook, and for an older webhook after a newer one

### 8.1 Duplicate webhook

**Rule: an `eventId` is applied once.** `eventId` is the primary key of `inbound_events`, and the insert happens in the same transaction as the changes it causes (5.2, step 3).

| Situation | What happens |
|---|---|
| Same webhook arrives a second time | The insert finds the id already present. We answer 200 and do nothing else. No value changes and no second history row is written. |
| Two copies arrive at the same instant | The database lets one insert through; the other waits, then finds the id present, and is treated as above. |
| We crash after applying but before answering | The transaction either committed or did not. Salesforce retries; if it committed, the retry is a duplicate; if not, it is applied fresh. |

Why the id and the changes must be in **one** transaction: if we recorded the id first and crashed before applying, the retry would look like a duplicate and the change would be lost. If we applied first and crashed before recording the id, the retry would write the history rows twice.

We use Salesforce's own `eventId` and not a fingerprint of the content. Two genuine edits can set the same field to the same value, and both belong in history.

*Assumption (A13):* when Salesforce re-sends an event it keeps the same `eventId`. *If the other way:* the value still comes out right, because the two copies have the same time and the same content, but history would show the edit twice. We would then also reject an edit that matches an existing one on record, field, time, value and actor.

### 8.2 An older webhook that arrives after a newer one

**Rule: arrival order is ignored. Each field of the webhook is compared by `occurredAt` with that field's current value (7.2).**

Example. Two phone edits on one contact, delivered in reverse:

| Arrives | Event | `occurredAt` | Field | Result |
|---|---|---|---|---|
| First | `evt_1002` | 11:30:09 | phone = B | Later than what we hold. Phone becomes B. `applied` |
| Second | `evt_1001` | 11:30:04 | phone = A | Earlier than 11:30:09. Phone stays B. Written to history as `superseded` |

History then shows both edits, in their true order, with who made each. Had they arrived in the right order, A would have been `applied` and then replaced by B; the final value is the same either way.

Two details that follow from comparing per field:

- An older webhook is **not** thrown away as a whole. If it touches a field that no newer edit has changed, that field is applied.
- A single webhook can be applied for one field and superseded for another.

### 8.3 Both at once

A duplicate of an older event is caught by 8.1 before 8.2 is reached. No special case is needed.

## 9. The rule that stops a loop

### 9.1 Why an endless loop cannot happen

Only a portal save puts an entry in `outbound_queue`. Applying a webhook never does (5.5). So:

```
one portal edit -> one accepted call to Salesforce -> one webhook back -> zero calls
```

The chain ends there by construction. Nothing we receive from Salesforce is sent back to Salesforce, with one bounded exception: the repair call in 7.7, which is triggered only by a new edit a person made in Salesforce and whose own webhook is ignored.

That is not enough by itself, though. The webhook that comes back for our own update would still do damage if we treated it as an ordinary Salesforce edit:

- **It would rewrite who made the change.** It arrives with a later time and our integration account as its author, so it would replace the finance user as the author of the current value.
- **It would add a false entry to history**, an edit nobody made.
- **It could create a second copy of a record** (9.3).

So the rule has to recognise our own change when it comes back.

### 9.2 The rule: an id that travels with the change

1. Every call we make to Salesforce carries an **`originId`**: the id of the `outbound_queue` entry it came from. That entry already lists the `change_ids` it carries.
2. Salesforce copies `originId` into the webhook it sends for that change.
3. On a webhook, after the duplicate check (5.2 step 3): **if `originId` matches one of our queue entries, the change is ours.** Then we:
   - record the `eventId`, so a repeat of this webhook is also ignored;
   - fill in `salesforce_applied_at` on those changes with the webhook's `occurredAt` (7.5);
   - write **no** history row, change **no** value, change **no** author, and queue **nothing**.
4. A webhook with no `originId` is a real Salesforce edit and takes the normal path (5.2).

*Assumption (A16):* Salesforce can accept an `originId` on a call and return it in the webhook. This is a field we add to the brief's sample webhook. The reason: it is the only exact way to tell our own change from a sales user's change to the same field.

Edges:

- **Salesforce altered what we sent**, for example reformatted a phone number. We compare the webhook's values with the values we sent. Any field that differs is applied as a Salesforce edit under 7.2, and is not sent back. The fields that match are ignored as above.
- **We re-sent an update after a lost reply**, so two webhooks come back with one `originId`. Both are recognised and ignored. `salesforce_applied_at` keeps the **later** time: the last moment our write landed is what the check in 7.7 needs.
- **An `originId` we do not recognise** is treated as a normal Salesforce edit and logged.

### 9.3 The webhook for our own create that arrives before the reply

| Step | What happens |
|---|---|
| 1 | We send a create for a portal record. It has our `id` but no `salesforce_id` yet. |
| 2 | Salesforce makes the record and sends the webhook. |
| 3 | The webhook reaches us **before** the reply to our create has been stored. |
| 4 | Looked up by `salesforce_id`, the record is unknown. Without the rule we would create a second record. |
| 5 | With the rule: `originId` leads to the queue entry, and the entry leads to our record. We store the `salesforce_id` from the webhook on that record and create nothing. |
| 6 | The reply to the create arrives. The `salesforce_id` is already there; we mark the entry `done`. |

### 9.4 If Salesforce cannot carry the id

This is not the design; it is what we would be left with if A16 is refused.

We would recognise our own change by its contents: the author is our integration account, and the record, fields and values match a call we sent in the last few minutes that has no `salesforce_applied_at` yet. For the create in 9.3, we would answer 503 to a webhook for an unknown record authored by our integration account, and let Salesforce's retry (A12) arrive after the id is stored.

It is weaker in two ways: it breaks if anyone else uses the integration account, and two similar edits close together can be mismatched. We would tell the client that author and history accuracy depend on A16.

## 10. The 6-hour outage

### 10.1 Two problems, not one

| Direction | What goes wrong | What solves it |
|---|---|---|
| Outbound | Portal edits cannot be delivered and pile up | The durable queue (6.2) and the limiter (6.4) |
| Inbound | Webhooks for Salesforce edits made in the window may never arrive | The recovery read (10.4) |

### 10.2 What is on disk

Everything needed to recover is in Postgres. Nothing depends on memory.

| On disk | Why it matters after the outage |
|---|---|
| `outbound_queue` | Every portal edit not yet delivered, in order per record |
| `changes` | Who, what and when for every portal edit made during the outage, already complete |
| `field_values` | What we currently hold, to compare against Salesforce |
| `inbound_events` | Which webhooks we already took, so late ones are not applied twice |
| `checked_until` | One stored time: the point up to which we know we have seen every Salesforce change |

Size at the assumed peak: 432,000 queue rows at about half a kilobyte each is roughly 216 MB.

**If our own process restarts during the outage,** nothing is lost. The worker starts, sets entries left in `sending` back to `pending` (6.3), finds Salesforce still unreachable, and returns to test calls.

### 10.3 While Salesforce is down

- Portal users keep working. Saves succeed and queue. The portal shows these edits as waiting for Salesforce.
- The worker is in down mode (6.5): one test call every 10 seconds, no other sending.
- The webhook endpoint stays up and takes whatever does arrive.

### 10.4 When Salesforce comes back

A test call succeeds, at most 10 seconds after Salesforce returns. Then, in this order:

1. **Recovery read.** Ask Salesforce for every record changed since `checked_until` minus one hour (A6, A7). The extra hour is overlap; applying a value we already hold does nothing.
2. **Apply what the read returns** (10.5).
3. **Drain the queue**, oldest first, at the limiter's rate. New portal edits join the same queue.
4. **Set `checked_until`** to the time the read started.
5. **Backfill Salesforce-side history**, only if Salesforce can supply it (A8), on spare capacity.

The read comes before the drain for correctness: we must know Salesforce's newer values before sending portal edits that have been waiting for hours (7.4).

### 10.5 Applying a recovered record

The read gives, per record: current values, the last person to change it, and when it last changed. That time is for the **record**, not for each field.

For each field, compare what Salesforce holds with what we hold.

**No portal edit is waiting on that field:**

| Salesforce's value | What we do |
|---|---|
| Same as ours | Nothing |
| Different | Salesforce changed it. Apply it, with one `changes` row marked `recovery` carrying the last modifier and the record's last-changed time. |

**A portal edit is waiting on that field.** We compare against the *last agreed value*: the most recent value of that field that came from Salesforce or that Salesforce confirmed from us.

| Salesforce now holds | Meaning | What we do |
|---|---|---|
| The last agreed value | Salesforce did not touch this field | Send our edit |
| The same value as our edit | Both sides made the same change | Mark our edit done; send nothing |
| Something else, and the record last changed **before** our save | Salesforce changed it earlier than we did | Our edit wins. Send it. Salesforce's value goes into history as `recovery`, `superseded`. |
| Something else, and the record last changed **after** our save | We cannot tell which edit was later | **Salesforce wins.** Apply its value as `recovery`. Our edit is `superseded` and is not sent. |

A record the read returns that we have never seen was created in Salesforce during the window; we create it, marked `recovery`.

**Our own stale write is not a Salesforce edit.** If Salesforce holds a value that differs from ours but equals a value we sent ourselves and have since superseded, that is the case in 7.7. We do not apply it; we make sure a repair call is queued.

**Limit, stated plainly:** in the last row the record's time may come from a change to a *different* field, so Salesforce can win a field it actually changed earlier than we did. We accept this because we cannot know better without per-field times, it follows the standing rule that Salesforce wins when we cannot tell, and the portal edit remains in history with its author.

**History for the window** is one `recovery` entry per changed field (A8). If the real webhooks arrive late after all, they take the normal path and carry the true author and time.

### 10.6 The same read, every hour

Webhooks can go missing without any outage. So the recovery read also runs once an hour, covering everything since the previous run minus one hour of overlap: a two-hour window.

```
changed by sales users (at most) = 20 edits/s x 7,200 s    = 144,000
changed by our own calls         = 20 calls/s x 7,200 s    = 144,000
records in window                = 144,000 + 144,000       = 288,000
requests                         = 288,000 / 200 per read  = 1,440 per run
share of hourly capacity         = 1,440 / (80 x 3,600)    = 0.5%
```

The read cannot leave out records that our own calls changed, so they are counted. They match what we hold and cost only the request.

While the queue is still catching up after an outage, the hourly run is postponed until the queue is empty. Its window reaches back to `checked_until`, so nothing is skipped.

It usually finds nothing we do not already hold. When it does find something, that is a webhook we lost, and a number worth watching (section 11).

### 10.7 How long catch-up takes

Thirty seconds applies while both systems are up. After an outage the target is to drain as fast as the limiter allows.

```
outage length              = 6 h x 3,600 s                      = 21,600 s
backlog                    = 20 portal edits/s x 21,600 s       = 432,000 calls

recovery read window       = 21,600 s + 3,600 s overlap         = 25,200 s
changed by sales users     = 20 edits/s x 25,200 s              = 504,000
changed by our own calls   = 20 calls/s x 3,600 s (overlap hour) =  72,000
records to read (at most)  = 504,000 + 72,000                   = 576,000
read requests              = 576,000 / 200 per request          = 2,880
time for the read          = 2,880 / 80 per s                   = 36 s

edits arriving meanwhile   = 20/s x 36 s                        = 720
calls to drain             = 432,000 + 720                      = 432,720
net drain rate             = 80 sent/s - 20 arriving/s          = 60 calls/s
drain time                 = 432,720 / 60                       = 7,212 s

total catch-up             = 36 s + 7,212 s = 7,248 s / 60      = 121 minutes (rounded up)
```

Both counts are worst cases: every edit in the window is assumed to touch a different record, and no two waiting edits are merged into one call (6.3). Real catch-up is shorter.

The 30-second target applies again once the queue is empty, about 121 minutes after Salesforce returns.

**If the assumptions move:**

| Change | Catch-up |
|---|---|
| As assumed | 121 minutes |
| Peak portal edits 50/s (A1) | 1,080,000 / (80 - 50) = 36,000 s = 600 minutes |
| Peak portal edits 80/s or more (A1) | Never drains at this send rate |
| Reads return one record per request (A7) | Reads: 576,000 / 80 = 7,200 s. Drain: (432,000 + 144,000) / 60 = 9,600 s. Total 16,800 s = 280 minutes |
| No "changed since" query at all (A6) | A full comparison of 5,000,000 records, one per request, is 5,000,000 / 80 = 62,500 s, about 17 hours |

## 11. Three numbers we would watch

One for each direction, and one for the assumption the conflict rule rests on.

| # | Number | Normal | Call someone when | What it means |
|---|---|---|---|---|
| 1 | **Age of the oldest undelivered entry in `outbound_queue`** | 1 to 2 seconds | Above **30 seconds for 5 minutes** while test calls show Salesforce is reachable | We are breaking the 30-second promise with no outage to explain it: the worker is stuck, the limiter is set wrong, or edits are arriving faster than assumed (A1). |
| 2 | **Changes found by the hourly read that no webhook delivered** | 0 | More than **100 in one run**, outside an outage | Salesforce is losing webhooks or we are refusing them. The 30-second promise is being missed inbound without any error on our side. |
| 3 | **Difference between Salesforce's clock and ours** (7.5, 7.6) | Under 1 second | Above **2 seconds for 10 minutes** | The rule "later time wins" is comparing clocks that disagree. Same-field edits from both sides within that gap can resolve the wrong way. |

Number 1 is also the progress bar during catch-up after an outage: it should fall steadily and reach normal about 121 minutes after Salesforce returns (10.7).

Recorded and reviewed, but nobody is called: rejections by reason (6.6), "slow down" answers per minute (6.5), repair calls per hour (7.7).

## 12. What we are leaving out of this weekend's work

**Excluded by the brief:** deletes; Salesforce login screens; a visual user interface; a second region; a load test against real Salesforce.

**Left out by us:**

| Left out | What we assume in the meantime |
|---|---|
| **Data retention policy** | We keep all history. How long the client needs it, and what happens to older history, is a decision for a later scope (4.8). |
| **First load of the 5 million existing records** (OQ-16) | They are already in both systems and already matched, with `salesforce_id` filled in. If not, a one-off matching and load job is needed before sync is switched on. |
| **The same customer created separately on both sides** (OQ-17) | Treated as two records. Finding and merging duplicates is not attempted. |
| **Backfilling Salesforce-side history after an outage** (A8) | Designed as a slot at lowest priority; not specified further until we know whether Salesforce can supply it. |
| **More than one sync worker** | One worker with one limiter is enough at 80 calls per second. Several workers would need a shared limiter. |
| **How we sign in to the Salesforce API** | A working credential is assumed. |
| **How the portal shows "waiting for Salesforce" and "not accepted"** | The states exist in the data (6.6, 10.3); the screens are not designed. |
| **A program** | No code has been written. The design is the deliverable. |
