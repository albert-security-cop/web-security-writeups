# Case 03 — Race Conditions in a Ticket Booking Workflow

## Overview

- **Status:** Training exercise — studied through a fictional scenario; not independently reproduced.
- **Category:** Race conditions / business-logic flaws / state consistency
- **CVE:** N/A
- **Affected product/component:** Fictional EventHub ticket-booking platform
- **Original researcher/author:** N/A — educational scenario created for this training program
- **Original publication:** N/A
- **Date studied:** 2027-01-01

> **Scope note:** EventHub is fictional. This case documents a learning exercise and the reasoning developed during it. It is not a report of a real vulnerability or an independently discovered finding.

## 1. Background

EventHub is a fictional ticket-booking platform. A customer can reserve a seat for a limited period and then confirm the reservation by paying with their wallet.

The scenario included two accounts:

| Account | User ID | Initial wallet balance |
|---|---:|---:|
| Albert | 104 | $200 |
| TestUser | 209 | $200 |

The event had one available seat:

| Resource | Value |
|---|---:|
| Event ID | 501 |
| Seat ID | 77 |
| Ticket price | $100 |
| Reservation duration | 10 minutes |

The workflow used separate endpoints to reserve, confirm, and cancel a booking.

## 2. Vulnerability concept

A race condition can occur when multiple requests operate on shared state at nearly the same time and the application does not coordinate those operations safely.

In a ticket-booking workflow, the important shared resource is the seat. The application must ensure that competing requests cannot create an invalid booking state, such as issuing two confirmed tickets for one seat.

A race condition is not automatically a vulnerability. The investigation must identify which business or security guarantee is expected, determine whether concurrent operations violate it, and verify the resulting state and impact.

## 3. Technical analysis

### Relevant endpoints

**Reserve a seat**

```http
POST /api/events/501/reserve HTTP/1.1
Cookie: session=ALBERT_SESSION
Content-Type: application/json

{
  "seat_id": 77
}
```

Example response supplied in the exercise:

```http
HTTP/1.1 200 OK

{
  "success": true,
  "reservation_id": 9001,
  "seat_id": 77,
  "expires_in": 600
}
```

**Confirm a reservation**

```http
POST /api/reservations/9001/confirm HTTP/1.1
Cookie: session=ALBERT_SESSION
Content-Type: application/json

{
  "payment_method": "wallet"
}
```

Example response supplied in the exercise:

```http
HTTP/1.1 200 OK

{
  "success": true,
  "ticket_id": 12001,
  "amount_paid": 100
}
```

### Initial behavior described in the scenario

- Albert could reserve seat 77.
- While Albert's reservation was active, TestUser received `409 Conflict` when attempting to reserve the same seat sequentially.
- After Albert cancelled the reservation, TestUser could reserve the seat.
- Reservations expired after 10 minutes.

These observations describe the fictional scenario's baseline behavior. They do not establish that a race condition was successfully reproduced.

### Investigation hypothesis

The main hypothesis was that two customers might send reservation requests for the same seat at nearly the same time and both receive successful responses.

The investigation then needs to distinguish two separate properties:

1. **Reservation exclusivity:** Can two active reservations exist for the same seat?
2. **Purchase exclusivity:** Can two confirmed tickets be issued for the same seat?

A system might handle one stage correctly while failing at another. A successful reservation response alone does not prove that two valid bookings or tickets were created.

## 4. Investigation methodology discussed

The proposed investigation was divided into controlled stages.

### A. Reservation concurrency

- Start from a known state where seat 77 is available.
- Send reservation requests from Albert and TestUser as close together as practical.
- Record both HTTP responses, reservation IDs, and timestamps.
- Determine whether both reservations remain active.
- Repeat from a clean state to avoid results being affected by a previous reservation.

### B. Confirmation concurrency

If both reservations can exist:

- Investigate what happens when both customers attempt to confirm.
- Record confirmation responses and ticket IDs.
- Check whether either wallet was charged, and whether the amount was charged more than once.
- Inspect the final booking state rather than relying only on response messages.

### C. Independent verification

Useful evidence would include:

- Both customers' booking histories.
- The final status and ownership of seat 77.
- Whether one or two confirmed ticket records exist.
- Whether the tickets are actually usable.
- Whether wallet balances reflect the reported payments.

The exercise reinforced that a `200 OK` response or `success: true` is not conclusive proof that the intended operation persisted.

## 5. Reasoning and conclusions

A key discussion concerned this hypothetical outcome:

- Both users receive successful reservation responses.
- Albert confirms and receives a ticket.
- TestUser then receives `409 Conflict` because the seat is no longer available.

The conclusion was that this outcome should not automatically be reported as a confirmed vulnerability without examining the reservation contract and final state.

However, if the application tells both customers that their reservations succeeded, while one reservation is later silently invalidated, that may violate the promise made by the application and create inconsistent customer-facing state.

The relevant question is not simply whether two reservation records temporarily existed. It is whether the system's behavior violates an intended guarantee and causes a demonstrable impact.

A separate concern was reservation hoarding: if a customer can hold seats without paying, they could prevent other customers from purchasing them. A time-limited reservation can be a legitimate design choice to address this, but the expiry mechanism does not by itself establish that concurrent reservations are handled correctly.

## 6. Root-cause concepts and remediation

A common cause of race conditions is separating a check from the state-changing operation:

1. Request A checks that a seat is available.
2. Request B checks that the same seat is available before A updates it.
3. Both requests proceed based on stale state.

A safer design makes the state transition atomic and verifies that it succeeded. For example, a conditional database update can reserve a seat only while it is still available:

```sql
UPDATE seats
SET status = 'reserved'
WHERE id = 77
  AND status = 'available';
```

The application must check the number of affected rows. If no row was updated, the seat was no longer available and the request must not be treated as a successful reservation.

A production implementation also needs appropriate transaction boundaries, database constraints or locking where suitable, and a consistent model for reservation expiry and payment confirmation. The exact implementation depends on the application's architecture.

## 7. What I learned

- Race conditions can affect multi-step business workflows, not only low-level code.
- A reservation and a confirmed purchase are different states and should be tested separately.
- Concurrent requests should be investigated from a controlled starting state.
- A successful HTTP response does not necessarily prove that the resulting state is valid or persistent.
- The security impact must be tied to a violated business guarantee and verified evidence.
- Temporary reservation expiry can reduce seat-hoarding abuse, but it does not replace correct concurrency control.

## 8. Personal investigation and verification

- **What I independently tested:** No live application or lab reproduction was performed as part of this exercise.
- **What I reasoned about:** Sending near-simultaneous reservation requests from two accounts, then investigating confirmation behavior.
- **What I verified independently:** Nothing in a live backend or database. The requests and outcomes in this document are scenario material, not personal reproduction evidence.
- **What I did not test:** Actual concurrent requests, database state, wallet deductions, duplicate ticket issuance, or ticket usability.
- **Remaining limitations:** The exercise did not provide source code, database records, or a real application's documented reservation contract. Therefore, no real vulnerability or root cause can be claimed.

## 9. Personal reflection

Race conditions were not a completely new topic: I had read about them before this exercise. The distinction between a temporary reservation and a confirmed purchase was clear, and I did not identify anything confusing in the scenario or testing methodology.

The exercise was useful for practicing how to separate reservation exclusivity from purchase exclusivity, and how to avoid declaring a vulnerability based only on successful HTTP responses.

## References

- Internal training exercise: Case 03 — EventHub ticket booking (fictional scenario, discussed in the Study by writeups project).
- No external vulnerability disclosure or original research report was used for this exercise.
