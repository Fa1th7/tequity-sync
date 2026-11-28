# Design: two-way sync of customer and contact records

Status: in progress. Sections 1, 4 and 7 are closed. The rest is filled chunk by chunk.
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
*If the other way:* at 50 per second the backlog is 1,080,000 and the drain takes 600 minutes instead of 120; at 80 or more it never drains, and we would need to merge pending edits per record or use batch calls.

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
*If the other way:* Salesforce edits from the outage window stay invisible until the record is next edited. The only fallback would be a full comparison of all 5 million records, which at one record per request is about 14 hours of the full cap.

**A7. That query returns many records per request (assume 200).**
*Question:* is the cap one record per request, or can one request return or change many?
*If the other way:* recovery reads become 432,000 single calls on top of 432,000 backlog writes. Drain goes from 120 minutes to 240.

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

```
backlog         = 20 edits/s x 21,600 s            = 432,000 calls
net drain rate  = 80 sent/s - 20 new edits/s       = 60 calls/s
drain time      = 432,000 / 60 = 7,200 s / 60      = 120 minutes

recovery reads  = 432,000 records / 200 per request = 2,160 requests
                  at 20 requests/s                  = 108 seconds
```

The 432,000 records in the recovery read is an upper bound: it assumes every Salesforce edit in the window touched a different record.

### 1.6 Questions still open

Assigned to the section that must close them. Full wording in `docs/PRD-system.md`.

| Question | Closed in |
|---|---|
| OQ-4 Two portal users edit the same field | 7 |
| OQ-5 What we trust for order on a portal edit | 7 |
| OQ-6 Identity of a portal-created record before Salesforce accepts it | 4 |
| OQ-7 Contact arrives before its customer | 4 |
| OQ-8 What our own write looks like when it comes back | 9 |
| OQ-9 Can two edits share a timestamp; is there a per-record version | 7 |
| OQ-10 How we verify a webhook is from Salesforce | 5 |
| OQ-11 Does Salesforce retry failed webhooks | 5 |
| OQ-12 What the portal user sees when Salesforce rejects an update | 6 |
| OQ-13 Are owners and actors the same people on both sides | 4 |
| OQ-16 Are the 5 million records already matched on both sides | 12 |
| OQ-17 Same customer created independently on both sides | 12 |
| OQ-20 How long history is kept | 4 |

### 1.7 Assumptions added in later sections

| # | Assumption | Where |
|---|---|---|
| A9 | A list of Salesforce users is available to match people by email | 4.9 |
| A10 | The record API response does not include the time Salesforce applied the change | 7.5 |

---

## 2. Systems, who calls whom, boundary, interfaces
*To do.*

## 3. Subproblems in build order
*To do. Working order: data and the current-value rule first, because every other rule depends on them; then inbound, outbound, loop, outage, creates.*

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
| `outcome` | `applied` if it became the current value; `superseded` if a newer edit to that field was already in place |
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
| `kind` | `create` or `update` |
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

## 5. Inbound path
*To do. Agreed so far: duplicates are caught on Salesforce's `eventId`, recorded in the same transaction that applies the change.*

## 6. Outbound path
*To do. Agreed so far: every portal edit goes through a durable queue, written in the same transaction as the edit, never called directly. The limiter sits on the worker that drains the queue. Each portal edit gets a change id we generate.*

## 7. Rule when both sides change the same record

### 7.1 The field that decides which edit is current

Every edit carries one deciding time, stored as `occurred_at`.

| Edit comes from | Deciding time | Actor |
|---|---|---|
| Webhook | `occurredAt` in the webhook (Salesforce's clock) | `changedBy` in the webhook |
| Portal save | The time our database assigns when the save is committed (our clock) | The logged-in session |

On a portal save we do **not** use a time sent by the browser, because user devices have unreliable clocks, and we do **not** trust `editedBy` in the request body, because it can be faked. Both come from the server. (Closes OQ-5.)

A portal save carries only the fields the user changed, as in the brief's sample. A form that was opened before someone else's edit therefore cannot overwrite fields its user did not touch.

### 7.2 The rule

Edits are compared **per field**. Two edits to different fields of the same record are never compared; both are applied.

When an edit to a field arrives, compare its `occurred_at` with the `occurred_at` of that field's current value:

| Incoming edit is | What happens | Outcome in `changes` |
|---|---|---|
| Later | It becomes the current value | `applied` |
| Earlier | Current value stays | `superseded` |
| Exactly equal, one from each side | **Salesforce wins** | The Salesforce edit is `applied`, the portal edit `superseded` |
| Exactly equal, both from Salesforce | The one with the greater `eventId` wins | One `applied`, one `superseded` |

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

## 8. Rule for a duplicate and for an older webhook after a newer one
*To do (chunk 3). The comparison in 7.2 already decides an older webhook after a newer one: it is written to history as `superseded` and the value does not change.*

## 9. Rule that stops a loop
*To do.*

## 10. The 6-hour outage
*To do. Numbers in 1.5, priority in 1.4.*

## 11. Three numbers to watch
*To do. Candidates so far: sync delay per edit (7.5); difference between the two clocks (7.6).*

## 12. What we are leaving out
*To do. Collected so far:*

- **Data retention policy.** We keep all history for now. How long the client needs it, and what happens to older history, is a decision for a later scope (see 4.8).
