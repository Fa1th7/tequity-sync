# PRD 1: The system we are building

**Two-way sync of customer and contact records between Salesforce and the Tequity portal.**

Status: problem understanding only. This file contains no design decisions. Every "must decide" item is listed in section 10 and stays open until the design document closes it.

Source: `docs/problem-statement.html`. Requirement IDs (G, FR, NFR, HC, OQ) are ours, added so the design document and commits can point back here.

---

## 1. One-paragraph summary

A client's sales team works in Salesforce. Their finance and customer-success teams work in a portal Tequity built, backed by Postgres. Both hold copies of the same customers and contacts. Either side can create or edit a record. Our job is to keep the two copies in agreement within 30 seconds, never lose an edit, keep a full history of who changed what and when, and survive Salesforce being unreachable for 6 hours. We build only our side. Salesforce stays as it is.

## 2. The story the brief tells

1. A sales person creates a customer in Salesforce. The portal should show it.
2. A finance person corrects the city in the portal. Salesforce should show the new city.
3. A sales person later changes the phone in Salesforce. The portal should show the new phone, **and the city from step 2 must still be there**.
4. The client can later ask "who changed the phone, who changed the city" and get an answer, even after further edits.

Step 3 is the heart of it: an edit to one field must not wipe out an edit to another field on the same record.

## 3. Systems and actors

| Block | Owner | Who uses it | Storage |
|---|---|---|---|
| Salesforce CRM | Client (exists, unchanged) | Sales users | Its own database |
| Tequity portal | Us | Finance and customer-success users | Postgres |
| Network | Public internet | n/a | HTTPS is the only path |

Users never cross over. A sales user talks only to Salesforce; a portal user talks only to the portal.

### Who calls whom

| Path | Direction | Mechanism | Trigger |
|---|---|---|---|
| A (inbound) | Salesforce → us | HTTPS webhook to an endpoint we host | A record changed in Salesforce |
| B (outbound) | Us → Salesforce | Salesforce's official record API (create, update) | A record changed in the portal |

Two pieces on our side are named by the brief: the **webhook endpoint** (receives path A) and the **sync worker** (makes path B calls). They may be one service or two; we must say which, and what crosses the boundary between them.

## 4. What exists versus what we build

| Exists, not ours to change | Ours to design and build |
|---|---|
| Salesforce and its database | Webhook endpoint |
| Salesforce's webhook behaviour (may duplicate, may reorder, may drop during outage) | Sync worker |
| Salesforce record API and its 100 req/s cap | What we store in Postgres (records, history, pending work) |
| The portal application itself (assumed to exist) | The rules: conflict, duplicate, order, loop, outage |

## 5. Goals

- **G1. Two-way visibility.** A create or update on either side shows up on the other.
- **G2. Fast.** Within 30 seconds worst case while both systems are up; normally sooner.
- **G3. No lost change.** Edits to different fields of one record both survive. Edits to the same field produce one current value.
- **G4. Kept history.** Earlier values, who made them, and when, stay on record. Dropping history counts as losing a change.
- **G5. Justifiable current value.** For any field we can explain why the value shown is the current one.
- **G6. Stable.** An update we send to Salesforce does not bounce back and forth forever.
- **G7. Durable.** Work survives a 6-hour Salesforce outage and a restart of our own process.

## 6. Functional requirements

### Records and fields
- **FR-1.** Two object types: Customer and Contact.
- **FR-2.** Customer fields: name, status, owner.
- **FR-3.** Contact fields: full name, phone, email, city, owner, and the customer it belongs to.
- **FR-4.** No other fields for this exercise.

### Sync behaviour
- **FR-5.** Both sides may create. Both sides may update.
- **FR-6.** Concurrent edits can come from the same side or opposite sides.
- **FR-7.** Different-field edits to one record: both survive.
- **FR-8.** Same-field edits: one current value, history kept for all of them.
- **FR-9.** History records the value, the actor, and the time for every edit, from both sides.

### Inbound (webhooks)
- **FR-10.** A webhook must be accepted, checked, and applied; it is a message, not a trusted fact.
- **FR-11.** The same webhook may arrive twice. Applying it twice must not change the outcome.
- **FR-12.** Webhooks may arrive in a different order from the edits. An older one arriving late must not overwrite a newer value.
- **FR-13.** Each webhook carries at least: `eventId`, `recordId`, `objectType`, `occurredAt`, `changedBy`, `changedFields`. `occurredAt` is the time Salesforce assigns to the event.

### Outbound (API calls)
- **FR-14.** A portal edit results in a create or update call to the Salesforce record API.
- **FR-15.** Salesforce may accept the call, reject it, or be unreachable. Each outcome needs handling.
- **FR-16.** If Salesforce tells us to slow down, we slow down and keep the work.
- **FR-17.** Pending calls are still there after our process restarts.

## 7. Non-functional requirements (the numbers)

| ID | Requirement | Value |
|---|---|---|
| NFR-1 | Records in production, customers and contacts together | 5,000,000 |
| NFR-2 | Sync latency while both systems are up | 30 s worst case |
| NFR-3 | Calls we make to Salesforce, including retries | at most 100 per second |
| NFR-4 | Salesforce API outage we must design for | 6 hours (21,600 s) |
| NFR-5 | Catch-up after an outage | as fast as the rate limit allows; time computed in minutes |
| NFR-6 | Peak edit rate | **not given; we must assume one and use it in the arithmetic** |

Notes on the numbers:
- Inbound webhooks do **not** count against the 100 req/s cap. Only our calls do.
- Retries **do** count against the cap.
- We choose how far under the cap to run.
- The 30-second target does not apply during or right after an outage. Catch-up is a separate target.

## 8. The four hard cases the brief names

The brief requires a specific rule for each. They are stated here as problems only.

- **HC-1. Duplicate webhook.** Salesforce delivers the same event twice. What makes the second one harmless?
- **HC-2. Out-of-order change.** An older event arrives after a newer one. What stops it overwriting the newer value, while its place in history is still kept?
- **HC-3. Sync loop.** We update Salesforce; Salesforce reports that update back to us as a webhook. What stops us sending it again?
- **HC-4. Six-hour outage.** Two separate problems hide here:
  - *Outbound:* portal edits pile up while Salesforce is unreachable. They must be on disk, survive restarts, and drain under the rate limit afterwards. The drain time must be computed in minutes, showing the division.
  - *Inbound:* webhooks Salesforce tried to send during the window "may never arrive". Those edits may be invisible to us unless there is a way to ask for them (see OQ-3).

A fifth case runs through all of them:

- **HC-5. Both sides change the same record.** Different fields merge. Same field needs a rule for which edit is current, and we must name the field used to decide, on a webhook and on a portal save.

## 9. Out of scope

- Deletes
- Salesforce login screens (authentication UI)
- A visual user interface
- A second region
- A load test against real Salesforce
- A service we would actually ship (if code is written, it is a demo against a fake CRM)

## 10. What the brief explicitly makes us decide

These are not open questions for the client; the brief says "pick one and write it down".

| # | Decision | Where the brief asks |
|---|---|---|
| D-1 | Webhook endpoint and sync worker: one service or two, and what crosses the boundary | The systems involved |
| D-2 | Webhook carries changed fields only, or the full record; and what our rule does in the other case | Requirements |
| D-3 | Where the time and the actor come from on a portal edit (the sample has neither a time field nor a trusted one) | Requirements |
| D-4 | Which field decides the current edit, on a webhook and on a portal save | Constraints |
| D-5 | The assumed peak edit rate, in edits per second | Requirements |
| D-6 | How far under 100 req/s we run | Requirements |
| D-7 | Any fields we add to the webhook, and why | Requirements |

## 11. Open questions (silent in the brief)

The brief lists the first five itself. The rest are ours. Each one needs either an answer or a written assumption, plus one sentence on what changes if the answer goes the other way.

**From the brief**
- **OQ-1.** How many edits per second at peak, and how many in a quiet hour?
- **OQ-2.** Does a webhook carry changed fields only, or the whole record?
- **OQ-3.** Can we ask Salesforce for records that changed during the 6 hours, or are those changes gone unless we already have them?
- **OQ-4.** When two portal users edit the same field, what does the other user see, and what do we send Salesforce?
- **OQ-5.** What do we trust for order on a portal edit, given the sample has no time field?

**Ours**
- **OQ-6. Record identity for portal-created records.** The sample portal edit uses a Salesforce-style `recordId`. A record created in the portal has no Salesforce id until Salesforce accepts the create. What identifies it before then, and what if the user edits it again before the create lands?
- **OQ-7. Parent before child.** A contact belongs to a customer. What if a contact arrives (either direction) before its customer exists on the other side?
- **OQ-8. How our own writes look when they come back.** When we update Salesforce through the API, what does the resulting webhook say in `changedBy`? Can we attach anything to an API call that Salesforce echoes in the webhook?
- **OQ-9. Clock trust.** `occurredAt` has millisecond precision. Can two Salesforce edits to the same record share a timestamp? Is there any sequence or version number per record?
- **OQ-10. Webhook authenticity.** How do we verify a webhook really came from Salesforce (signature, shared secret, allow-list)?
- **OQ-11. Webhook retry behaviour.** If our endpoint is down or slow, does Salesforce retry, for how long, and what response does it expect from us and how quickly?
- **OQ-12. Rejections.** When Salesforce rejects an update (validation rule, missing parent, bad owner), what does the portal user see, and does the portal value stay or revert?
- **OQ-13. Owner and actor identity.** `owner`, `changedBy`, and `editedBy` are people. Do the same users exist in both systems, and how are they matched (email)?
- **OQ-14. One event, many fields.** Can a single webhook carry several changed fields? Can one user action produce several webhooks?
- **OQ-15. API shape.** Is the cap strictly one record per request, or does a batch or composite call count as one request?
- **OQ-16. Initial load.** Are the 5 million records already in both systems and matched to each other, or is a first full copy part of the work?
- **OQ-17. Create on both sides.** If the same real-world customer is created independently on both sides, is matching or de-duplication expected?
- **OQ-18. "Customer" in Salesforce terms.** The brief says customer; the sample uses `objectType: "Contact"`. We assume customer maps to one Salesforce object type and the webhook names it consistently.
- **OQ-19. City wording.** The scenario speaks of a customer's "billing city", but the field list puts `city` on the contact and gives the customer only name, status, owner. We follow the field list.
- **OQ-20. History scope.** How long is history kept, and does the client need to query it from the portal or only have it stored?

## 12. The shape of the outage arithmetic

Not the answer, only the quantities the brief demands so that "the numbers close":

```
outage length      = 6 h = 21,600 s
backlog (calls)    = assumed portal edit rate (edits/s) x 21,600
drain rate (req/s) = chosen send rate under the 100 cap
                     minus the live edits still arriving during the drain
drain time (min)   = backlog / drain rate / 60
```

The edit rate (OQ-1, D-5) and the send rate (D-6) are the two inputs still open.
