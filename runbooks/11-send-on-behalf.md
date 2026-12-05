# 11 — Send on Behalf (L2 troubleshooting)

**Status:** Tested 2026-12-05; evidence captured  
**Last verified:** 2026-12-05  
**Scope:** Lab tenant only

## When to use this

A delegate needs to send mail for a shared mailbox, but the message should show that it was sent by the delegate on behalf of the mailbox (not as the mailbox itself).

## What was tested

- Added `labuser1` to **Send on behalf** for the `Labsupport` shared mailbox.
- Removed `labuser1` from **Send as** temporarily so the difference could be tested.
- Sent a test from `labuser1` as `Labsupport` and checked how the message appeared to `labuser2`.
- An early retest still appeared as `lab-support` only; a later retest from Outlook on the web showed **`labuser1 on behalf of lab-support`**.
- Send as should be restored after the test if the earlier Send as runbook still needs to be valid.

## Triage order

1. Confirm which permission the delegate actually has: **Send as** or **Send on behalf**.
2. Confirm the delegate is using the correct From address.
3. Check the received message in the recipient mailbox.
4. If the result does not match the permission, check for cached Outlook sessions / propagation delay and retest from Outlook on the web.
5. Inspect message details/headers when the visible From line is ambiguous.

## Steps

### 1. Grant Send on behalf

1. Open the shared mailbox permissions.
2. Add the delegate under **Send on behalf**.
3. Save.

### 2. Isolate the permission

1. If the delegate also has **Send as**, remove **Send as** temporarily.
2. Keep **Read and manage** / **Send on behalf** as needed for the test.

### 3. Send and verify

1. Sign in as the delegate.
2. Create a new message and set **From** to the shared mailbox.
3. Send to a lab recipient.
4. Open the received message and confirm the From line.

### 4. Restore permissions

1. Restore **Send as** if it was removed only for the comparison test.
2. Record the final permission state.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Send on behalf permission | Delegate is listed under Send on behalf | Passed — `labuser1` was added to **Send on behalf** for `Labsupport` |
| Send with Send on behalf only | Recipient sees the delegate on behalf of the mailbox | Passed on retest — Outlook showed **`labuser1 on behalf of lab-support`** |
| Ambiguous / cached result | Result is explained, not guessed | Observed — an earlier test after removing Send as still appeared as `lab-support` only; retesting from Outlook on the web after a fresh sign-in showed the expected on-behalf result |

## Rollback

- Remove the delegate from **Send on behalf** if access is no longer needed.
- Restore **Send as** if it was removed only for this comparison.

## Evidence

| Step | File |
|------|------|
| Send on behalf permission added | [`01-delegation.PNG`](../evidence/11-send-on-behalf/01-delegation.PNG) |
| Earlier result after Send as was removed (still appeared as mailbox only) | [`02-received.PNG`](../evidence/11-send-on-behalf/02-received.PNG) |
| Retest showing delegate on behalf of mailbox | [`03-received-on-behalf-only.PNG`](../evidence/11-send-on-behalf/03-received-on-behalf-only.PNG) |

## Notes and limits

- **Send as** makes the message appear to come from the mailbox. **Send on behalf** makes the message appear as the delegate on behalf of the mailbox.
- If a delegate has both permissions, Send as can win; remove Send as temporarily when testing Send on behalf.
- Permission changes can take time to apply. A cached Outlook session can also show the old behavior; retest from Outlook on the web with a fresh sign-in.
- The earlier ambiguous result was recorded as observed, not explained as a confirmed Exchange root cause.
- Restore **Send as** for `labuser1` after this test so runbook 04 remains accurate.
