# 04 — Shared Mailbox and Delegation

**Status:** Permissions tested; send/receive test pending  
**Last verified:** 2026-11-27  
**Scope:** Lab tenant only

## When to use this

A team needs a shared inbox such as `support@` or `info@`, and more than one person must read or send from it.

## What was tested

- Created a shared mailbox named `lab-support` with alias `labsupport`.
- Gave `labuser1` **Read and manage** permission (Full Access).
- Gave `labuser1` **Send as** permission.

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
| Full Access | Delegated user can open the mailbox |  |
| Receive | Test message arrives |  |
| Send As | Recipient sees the shared mailbox as sender |  |
| Permissions | User appears in both permission lists |  |

## Rollback

- Remove the user from **Read and manage** and **Send as**.
- Do not delete the shared mailbox until the test evidence is captured.

## Evidence

- Sanitized shared mailbox permission page
- Sanitized received test message
- Sanitized sent message showing the shared mailbox sender

## Notes and limits

- Shared mailboxes do not have a separate password.
- Do not claim Exchange hybrid, mail flow rules, or production delegation from this lab.
- Crop the tenant domain from every screenshot.
