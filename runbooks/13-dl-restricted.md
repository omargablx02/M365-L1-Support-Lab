# 13 — Distribution List Sender Restriction (L2 troubleshooting)

**Status:** Tested 2026-12-06; evidence captured  
**Last verified:** 2026-12-06  
**Scope:** Lab tenant only

## When to use this

A user reports that they cannot send to a distribution list, or messages to a list are rejected with a permission error.

## What was tested

- Captured the baseline delivery management setting for `lab-dl`.
- Restricted the list to accept messages only from `labuser1`.
- Sent from `labuser2` (not allowed) and captured the rejection.
- Restored the original delivery management setting.
- Sent from `labuser2` again and confirmed delivery to a list member.

## Triage order

1. Confirm the exact symptom (NDR, client-side block, or no delivery).
2. Check the distribution list **Delivery management** settings.
3. Confirm whether the sender is inside the organization and whether the sender is in the allowed-senders list.
4. If the restriction is intentional, explain it; if not, restore the correct setting.
5. Retest from the affected sender and confirm delivery.

## Steps

### 1. Capture baseline

1. Exchange admin center → **Recipients** → **Groups** → `lab-dl`.
2. Open **Settings** → **Delivery management**.
3. Record the current setting before changing anything.

### 2. Restrict the sender

1. Edit **Delivery management**.
2. Keep messages limited to inside the organization.
3. Add `labuser1` as the only specified sender.
4. Save.

### 3. Test the failure

1. Sign in as `labuser2`.
2. Send a message to `lab-dl`.
3. Capture the rejection / NDR.

### 4. Restore and verify success

1. Restore the original delivery management setting.
2. Send again from `labuser2` to `lab-dl`.
3. Confirm delivery in a member mailbox.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Baseline setting | Delivery management state is recorded | Passed — baseline captured before the change |
| Restricted sender | Only `labuser1` is allowed | Passed — `labuser1` set as the specified sender |
| Unauthorized sender | `labuser2` cannot send to the list | Passed — Outlook blocked the send with “You don't have permission to send to lab-dl” before sending |
| Setting restored | Original delivery setting restored | Passed — delivery management returned to the baseline state |
| Post-restore delivery | `labuser2` can send to the list again | Passed — “DL after restore test” was delivered to a list member |

## Rollback

- Restore the delivery management setting to the baseline captured in step 1.
- Retest with an allowed sender and a normal sender.

## Evidence

| Step | File |
|------|------|
| Baseline delivery management | [`01-baseline-delivery-management.PNG`](../evidence/13-dl-restricted/01-baseline-delivery-management.PNG) |
| Restricted to `labuser1` only | [`02-restricted-to-labuser1.PNG`](../evidence/13-dl-restricted/02-restricted-to-labuser1.PNG) |
| Send blocked for `labuser2` | [`03-rejected-or-ndr.PNG`](../evidence/13-dl-restricted/03-rejected-or-ndr.PNG) |
| Setting restored | [`04-setting-restored.PNG`](../evidence/13-dl-restricted/04-setting-restored.PNG) |
| Delivery after restore (success) | [`05-delivery-after-restore.PNG`](../evidence/13-dl-restricted/05-delivery-after-restore.PNG) |

## Notes and limits

- This is an L2-style troubleshooting runbook: observe the symptom, confirm the setting, capture the failure, restore, and prove success.
- The rejection was shown client-side by Outlook before send (“You don't have permission…”). A different configuration can produce an NDR instead; record the actual result.
- Do not claim Exchange transport rule, mail-flow connector, or anti-spam policy administration from this test.
