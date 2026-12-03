# 04 — Shared Mailbox and Delegation

**Status:** Tested 2026-12-03; evidence captured  
**Last verified:** 2026-12-03  
**Scope:** Lab tenant only

## When to use this

A team needs a shared inbox such as `support@` or `info@`, and more than one person must read or send from it.

## What was tested

- Created a shared mailbox named `lab-support` with alias `labsupport`.
- Gave `labuser1` **Read and manage** permission (Full Access).
- Gave `labuser1` **Send as** permission.
- Sent a test message from `labuser6` to `lab-support` and confirmed it arrived in the shared mailbox.
- Sent a test message **from** `lab-support` to `labuser6` and confirmed the sender shown was the shared mailbox, not `labuser1`.

## Steps

### 1. Create the shared mailbox

1. Open `admin.microsoft.com`.
2. Go to **Teams & groups** → **Shared mailboxes**.
3. Select **Add a shared mailbox**.
4. Enter a lab name and alias.
5. Create the mailbox.

### 2. Add Full Access

1. Open the shared mailbox.
2. Go to **Read and manage permissions**.
3. Add the lab user.
4. Save the change.

### 3. Add Send As

1. Open the shared mailbox.
2. Go to **Send as permissions**.
3. Add the lab user.
4. Save the change.

### 4. Test receive

1. Send a message from another lab user to the shared mailbox.
2. Sign in as the delegated user.
3. Confirm the message appears in the shared mailbox.

### 5. Test send

1. From the delegated user's Outlook, create a new message.
2. Select **From** → the shared mailbox address.
3. Send a test message to another lab user.
4. Confirm the recipient sees the shared mailbox as the sender.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Full Access | Delegated user can open the mailbox | Passed — the shared mailbox was added in Outlook on the web with **Add shared folder or mailbox** |
| Receive | Test message arrives | Passed — the message from `labuser6` appeared in the shared mailbox inbox |
| Send As | Recipient sees the shared mailbox as sender | Passed — the recipient saw `lab-support` as the sender, not `labuser1` |
| Permissions | User appears in both permission lists | Passed — `labuser1` was listed in **Read and manage** and in **Send as** |

## Rollback

- Remove the user from **Read and manage** and **Send as**.
- Do not delete the shared mailbox until the test evidence is captured.

## Evidence

| Step | File |
|------|------|
| Read and manage permissions | [`01-full-access.PNG`](../evidence/04-shared-mailbox/01-full-access.PNG) |
| Send as permissions | [`02-send-as.PNG`](../evidence/04-shared-mailbox/02-send-as.PNG) |
| Test message sent to the shared mailbox | [`03-send-test.PNG`](../evidence/04-shared-mailbox/03-send-test.PNG) |
| Message arrived in the shared mailbox | [`04-receive.PNG`](../evidence/04-shared-mailbox/04-receive.PNG) |
| Recipient sees `lab-support` as the sender | [`05-send-as-result.PNG`](../evidence/04-shared-mailbox/05-send-as-result.PNG) |

## Notes and limits

- Shared mailboxes do not have a separate password.
- The shared mailbox does not appear in Outlook on the web by itself; add it with **Add shared folder or mailbox**.
- Permission changes can take up to 15 minutes to apply.
- Do not claim Exchange hybrid, mail flow rules, or production delegation from this lab.
- Crop the tenant domain from every screenshot.
