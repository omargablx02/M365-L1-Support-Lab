# 06 — Mail Flow and Message Trace

**Status:** Tested 2026-12-05; evidence captured  
**Last verified:** 2026-12-05  
**Scope:** Lab tenant only

## When to use this

A user says an email never arrived, a message was delayed, or mail is being forwarded to the wrong place.

## What was tested

- Ran a message trace for the distribution list test message from `labuser1` to `lab-dl` (04-Dec-2026 12:10 AM).
- The trace returned one row with status **Expanded**: the distribution list was expanded to its members.
- Checked `labuser2` mailbox forwarding and confirmed it is **None**.
- Sent a new direct message from `labuser1` to `labuser2` and confirmed it arrived.

## Triage order

1. Confirm the recipient address is correct.
2. Check Service Health for an Exchange Online incident.
3. Run a message trace for the sender, recipient, and time window.
4. Check the mailbox's forwarding settings.
5. Check quarantine or junk filtering if the trace shows filtering.
6. Reply with evidence, not a guess.

## Steps

### 1. Run a message trace

1. Open the Exchange admin center from the Microsoft 365 admin center.
2. Go to **Mail flow** → **Message trace**.
3. Set the sender, recipient, and a narrow time window.
4. Run the trace.
5. Record the delivery status and any failure reason.

### 2. Check forwarding

1. Open the recipient's mailbox settings.
2. Go to **Mailbox** → **Email forwarding**.
3. Confirm whether forwarding is enabled.
4. Remove an unexpected forwarding address only after confirming it is safe to do so.

### 3. Check quarantine

1. Open **Security** → **Review** → **Quarantine** if the tenant exposes it.
2. Search for the message.
3. Release it only if it is legitimate.

### 4. Test again

1. Send a new test message.
2. Run a second trace.
3. Confirm the message is delivered.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Message trace | Shows the message path | Passed — one row for `labuser1` → `lab-dl` on 04-Dec-2026 12:10 AM |
| Delivery status | Delivered, filtered, or failed with a reason | Passed — status **Expanded** (the list was expanded to its members) |
| Forwarding | No unexpected forwarding | Passed — `labuser2` email forwarding is **None** |
| Retest | New message is delivered | Passed — a direct message from `labuser1` arrived in `labuser2`'s inbox |

## Rollback

- Re-enable forwarding if it was removed by mistake.
- Do not release a quarantined message unless you have confirmed it is safe.


## Diagram

- [Flow diagram (SVG)](../evidence/06-mail-flow/06-mail-flow-diagram.svg)

## Evidence

| Step | File |
|------|------|
| Flow diagram (SVG) | [06-mail-flow-diagram.svg](../evidence/06-mail-flow/06-mail-flow-diagram.svg) |
| Message trace result | [`01-message-trace.PNG`](../evidence/06-mail-flow/01-message-trace.PNG) |
| `labuser2` forwarding is None | [`02-forwarding.PNG`](../evidence/06-mail-flow/02-forwarding.PNG) |
| Retest message delivered | [`03-retest-delivered.PNG`](../evidence/06-mail-flow/03-retest-delivered.PNG) |

## Notes and limits

- Message trace availability depends on the tenant and license.
- The trace can take a few minutes to index a new message.
- Status **Expanded** is expected for a message sent to a distribution list; use the member inboxes to confirm delivery.
- The trace requires an admin role that can open the Exchange admin center.
- Do not claim firewall, SMTP gateway, or email security administration.
- Crop all real addresses and domains before publishing.



