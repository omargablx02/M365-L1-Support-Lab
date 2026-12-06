# 14 — Missing Mail Caused by Inbox Rule (L2 troubleshooting)

**Status:** Tested 2026-12-06; evidence captured  
**Last verified:** 2026-12-06  
**Scope:** Lab tenant only

## When to use this

A user reports that an email "never arrived", but the sender says it was sent.

## What was tested

- Created an Outlook inbox rule on `labuser2` to move messages with subject containing `RULETEST` to **Junk Email**.
- Sent a test message from `labuser1` to `labuser2` and confirmed it was moved to Junk (not Inbox).
- Removed the rule.
- Sent the same type of test again and confirmed delivery to Inbox.

## Triage order

1. Confirm the sender, recipient, subject, and time.
2. Check **Junk Email**, **Deleted Items**, **Archive**, and **Other/Focused**.
3. Check Outlook rules / sweep rules (common cause of "missing" mail).
4. Check message trace / delivery result if available (runbook 06).
5. Remove or fix the bad rule, then retest.

## Steps

### 1. Create the rule (lab reproduction)

1. Sign in to Outlook Web as `labuser2`.
2. Settings → **Mail** → **Rules** → **Add new rule**.
3. Name: `Move RULETEST to Junk`.
4. Condition: **Subject includes** `RULETEST`.
5. Action: **Move to** `Junk Email`.
6. Save.

### 2. Reproduce the symptom

1. From `labuser1`, send to `labuser2` with subject containing `RULETEST`.
2. Check `labuser2` Inbox (not there) and Junk Email (present).

### 3. Fix

1. Remove/disable the rule.
2. Save/confirm the rule is gone.

### 4. Verify success

1. Send another `RULETEST` message from `labuser1` to `labuser2`.
2. Confirm it arrives in Inbox.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Rule exists | Rule moves `RULETEST` mail to Junk Email | Passed — rule created on `labuser2` |
| Symptom reproduced | Message is not in Inbox; it is in Junk Email | Passed — test message moved to Junk Email |
| Rule removed | Rule no longer applies | Passed — rule removed/disabled |
| Post-fix delivery | New test message arrives in Inbox | Passed — `RULETEST after fix` delivered to Inbox |

## Rollback

- Remove the test rule.
- If needed, move the test message back to Inbox.

## Evidence

| Step | File |
|------|------|
| Rule created | [`01-rule-created.PNG`](../evidence/14-inbox-rule/01-rule-created.PNG) |
| Message moved to Junk Email | [`02-message-moved-to-junk.PNG`](../evidence/14-inbox-rule/02-message-moved-to-junk.PNG) |
| Rule removed | [`03-rule-removed.PNG`](../evidence/14-inbox-rule/03-rule-removed.PNG) |
| Delivered to Inbox after fix | [`04-delivered-to-inbox-after-fix.PNG`](../evidence/14-inbox-rule/04-delivered-to-inbox-after-fix.PNG) |

## Notes and limits

- "Missing" mail is often delivered but moved by a rule, Junk filtering, Focused Inbox, or deletion.
- This was a lab reproduction using an intentionally created rule; do not claim it explains every missing-mail incident.
- Always confirm with message trace / mailbox search before concluding mail was not delivered.
