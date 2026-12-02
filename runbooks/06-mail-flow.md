# 06 — Mail Flow and Message Trace

**Status:** Planned  
**Scope:** Lab tenant only

## When to use this

A user says an email never arrived, a message was delayed, or mail is being forwarded to the wrong place.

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
| Message trace | Shows the message path |  |
| Delivery status | Delivered, filtered, or failed with a reason |  |
| Forwarding | No unexpected forwarding |  |
| Retest | New message is delivered |  |

## Rollback

- Re-enable forwarding if it was removed by mistake.
- Do not release a quarantined message unless you have confirmed it is safe.

## Evidence

- Sanitized message trace result
- Sanitized forwarding setting
- Sanitized retest delivery

## Notes and limits

- Message trace availability depends on the tenant and license.
- Do not claim firewall, SMTP gateway, or email security administration.
- Crop all real addresses and domains before publishing.
