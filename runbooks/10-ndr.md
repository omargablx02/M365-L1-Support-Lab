# 10 — NDR / Undeliverable Mail (L2 troubleshooting)

**Status:** Tested 2026-12-05; evidence captured  
**Last verified:** 2026-12-05  
**Scope:** Lab tenant only

## When to use this

A sender gets a bounce / non-delivery report (NDR) after sending an email, or reports that mail to an address was rejected.

## What was tested

- Sent a test message from `labuser1` to a non-existent mailbox in the same lab tenant.
- Received the NDR in `labuser1`'s inbox and confirmed it identifies the recipient as not found.

## Triage order

1. Read the NDR in the sender's inbox or Junk/Deleted folders.
2. Confirm the recipient address is correct (typo, wrong domain, old address).
3. Check whether the recipient mailbox exists and is active.
4. If the address is valid, check mail flow rules, forwarding, and message trace (runbook 06).
5. If the address is invalid, correct it and resend.

## Steps

### 1. Reproduce / capture the NDR

1. Send a message to the reported address.
2. Open the returned NDR in Outlook.
3. Record the subject, time, recipient, and the reason shown.

### 2. Read the reason

1. Look for the key line (for example: recipient not found, mailbox full, access denied, or policy blocked).
2. Note the diagnostic code if it is shown. Do not guess a code that is not visible.

### 3. Confirm the recipient

1. In the admin center, search for the recipient mailbox / contact / group.
2. If the object does not exist, the address is invalid.
3. If it exists, continue with message trace and mail flow checks.

### 4. Fix and retest

1. Correct the address or fix the underlying cause.
2. Send a new test message.
3. Confirm delivery or a different, explained result.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Send to invalid recipient | Sender receives an NDR | Passed — an NDR returned to `labuser1` for the test message |
| NDR reason | The NDR explains why delivery failed | Passed — the NDR states the recipient was not found |
| Recipient check | Invalid address is identified | Passed — the test used a non-existent mailbox address |

## Rollback

- No tenant change was made. If a wrong address was used, resend to the correct address.

## Evidence

| Step | File |
|------|------|
| NDR returned for a non-existent recipient | [`01-ndr-message.PNG`](../evidence/10-ndr/01-ndr-message.PNG) |

## Notes and limits

- The recipient address used a non-existent mailbox name; the tenant domain was cropped before publishing.
- This is an L2-style troubleshooting runbook (read the failure, identify the cause, confirm the fix path), but it was performed in a lab tenant only.
- Do not claim Exchange transport rule, connector, or anti-spam policy administration from this test.
- A real NDR may also be caused by quota, policy block, or remote server issues; confirm with the NDR text and message trace before acting.
