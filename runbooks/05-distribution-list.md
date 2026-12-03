# 05 — Distribution List and Delivery

**Status:** Tested 2026-12-04; delivery evidence captured  
**Last verified:** 2026-12-04  
**Scope:** Lab tenant only

## When to use this

A team needs one email address that delivers to several people without giving everyone access to a shared mailbox.

## What was tested

- Created a distribution list named `lab-dl` with the alias `lab-dl`.
- Added `labuser1` and `labuser2` as the only members.
- Sent one test message from `labuser1` to `lab-dl`.
- Confirmed the message arrived in both members' inboxes with `lab-dl` in the To line.
- Confirmed no non-delivery report was returned to the sender.

## Steps

### 1. Create the distribution list

1. Open `admin.microsoft.com`.
2. Go to **Teams & groups** → **Active teams & groups** → **Distribution lists**.
3. Select **Add a distribution list**.
4. Enter the lab name `lab-dl` and the alias `lab-dl`.
5. Create the list.

### 2. Add members

1. Open the distribution list.
2. Go to **Members**.
3. Add the lab users.
4. Save the changes.

### 3. Send a delivery test

1. Sign in as `labuser1`.
2. Send a message to the distribution list address.
3. Confirm every member receives it.
4. Record the date and result.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Members | All lab users are listed | Passed — `labuser1` and `labuser2` were the only two members |
| Send | Message is accepted without a bounce | Passed — the message was sent and no non-delivery report appeared |
| Delivery | Every member receives the message | Passed — the message was in both members' inboxes |
| Sender view | No delivery error is returned | Passed — the sender's inbox showed the delivered message only |

## Rollback

- Remove the test members.
- Delete the list only after the evidence is captured.

## Evidence

| Step | File |
|------|------|
| `lab-dl` members | [`01-members.PNG`](../evidence/05-distribution-list/01-members.PNG) |
| Delivery in `labuser2` inbox | [`02-delivery-labuser2.PNG`](../evidence/05-distribution-list/02-delivery-labuser2.PNG) |
| Delivery in `labuser1` inbox | [`03-delivery-labuser1.PNG`](../evidence/05-distribution-list/03-delivery-labuser1.PNG) |

## Notes and limits

- The delivery test was done with lab accounts only.
- The list has two members on purpose, so "every member received it" can be checked with one screenshot per inbox.
- Do not claim external mailing list moderation or production mail administration.
- This runbook does not cover Send As or Send on behalf.
