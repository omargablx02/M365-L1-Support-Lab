# 05 — Distribution List and Delivery

**Status:** Send test completed 2026-11-27  
**Scope:** Lab tenant only

## When to use this

A team needs one email address that delivers to several people without giving everyone access to a shared mailbox.

## Steps

### 1. Create the distribution list

1. Open `admin.microsoft.com`.
2. Go to **Teams & groups** → **Active teams & groups** → **Distribution lists**.
3. Select **Add a distribution list**.
4. Enter a lab name and alias.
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
| Members | All lab users are listed |  |
| Send | Message is accepted without a bounce |  |
| Delivery | Every member receives the message |  |
| Sender view | No delivery error is returned |  |

## Rollback

- Remove the test members.
- Delete the list only after the evidence is captured.

## Evidence

- Sanitized distribution list member page
- Sanitized delivery result from at least two members

## Notes and limits

- The delivery test was done with lab accounts only.
- Do not claim external mailing list moderation or production mail administration.
- This runbook does not cover Send As or Send on behalf.
