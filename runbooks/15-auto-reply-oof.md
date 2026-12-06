# 15 — Automatic Replies / Out of Office (OOF)

**Status:** Tested 2026-12-06; evidence captured  
**Last verified:** 2026-12-06  
**Scope:** Lab tenant only

## When to use this

A user asks to turn automatic replies (out of office) on/off, or reports that an auto-reply was/was not received.

## What was tested

- Enabled automatic replies on `labuser2` in Outlook Web.
- Sent a test message from `labuser1` to `labuser2`.
- Confirmed `labuser1` received the automatic reply.
- Disabled automatic replies on `labuser2` (cleanup).

## Triage order

1. Confirm the mailbox and the requested message/time window.
2. Check whether automatic replies are enabled (Outlook Web / mailbox settings).
3. If enabled but not received, check sender scope (internal/external), rules, and message trace.
4. After the requested period, confirm automatic replies are turned off.

## Steps

### 1. Enable automatic replies

1. Sign in to Outlook Web as `labuser2`.
2. Settings → **Mail** → **Automatic replies**.
3. Turn **Automatic replies on**.
4. Enter the reply message.
5. Save.

### 2. Test

1. From `labuser1`, send a test message to `labuser2`.
2. Confirm the automatic reply arrives in `labuser1` inbox.

### 3. Disable (cleanup)

1. On `labuser2`, turn automatic replies off.
2. Save.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| OOF enabled | Automatic replies turned on for `labuser2` | Passed — automatic replies enabled |
| Auto-reply received | `labuser1` receives an automatic reply | Passed — automatic reply received in `labuser1` inbox |
| OOF disabled | Automatic replies turned off | Passed — automatic replies disabled after test |

## Rollback

- Turn automatic replies off and save.
- Confirm by sending another test message (no auto-reply expected).

## Evidence

| Step | File |
|------|------|
| Automatic replies enabled | [`01-oof-enabled.PNG`](../evidence/15-auto-reply/01-oof-enabled.PNG) |
| Auto-reply received by sender | [`02-auto-reply-received.PNG`](../evidence/15-auto-reply/02-auto-reply-received.PNG) |
| Automatic replies disabled | [`03-oof-disabled.PNG`](../evidence/15-auto-reply/03-oof-disabled.PNG) |

## Notes and limits

- This was a basic internal mailbox auto-reply test in Outlook Web.
- Auto-reply behavior can differ for external senders, scheduled time windows, and organization rules; only the tested internal case is evidenced.
- No transport rules or org-wide automatic reply configuration were changed.
