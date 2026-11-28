# Design: two-way sync of customer and contact records

Status: in progress. Section 1 is closed. Sections 2 to 12 are filled chunk by chunk.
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

---

## 2. Systems, who calls whom, boundary, interfaces
*To do.*

## 3. Subproblems in build order
*To do. Working order: data and the current-value rule first, because every other rule depends on them; then inbound, outbound, loop, outage, creates.*

## 4. The data we store
*To do (chunk 1).*

## 5. Inbound path
*To do. Agreed so far: duplicates are caught on Salesforce's `eventId`, recorded in the same transaction that applies the change.*

## 6. Outbound path
*To do. Agreed so far: every portal edit goes through a durable queue, written in the same transaction as the edit, never called directly. The limiter sits on the worker that drains the queue. Each portal edit gets a change id we generate.*

## 7. Rule when both sides change the same record
*To do (chunk 2).*

## 8. Rule for a duplicate and for an older webhook after a newer one
*To do.*

## 9. Rule that stops a loop
*To do.*

## 10. The 6-hour outage
*To do. Numbers in 1.5, priority in 1.4.*

## 11. Three numbers to watch
*To do.*

## 12. What we are leaving out
*To do.*
