# 08 — User Offboarding

**Status:** Tested 2026-12-05; evidence captured  
**Last verified:** 2026-12-05  
**Scope:** Lab tenant only

## When to use this

A lab user is leaving, and access must be removed without deleting evidence or losing the mailbox by accident.

## What was tested

- Blocked sign-in for `lic3` and confirmed a real sign-in attempt was refused.
- Converted the mailbox to a shared mailbox before removing the license.
- Gave `labuser1` **Read and manage** on the shared mailbox, then confirmed it can be opened without signing in as `lic3`.
- Sent a new message to the shared mailbox and confirmed it arrived after the license was removed.
- Removed the user from `Lic-M365-BusinessStandard`; the license disappeared and the seat returned to the pool (11 of 25 assigned).
- Did not delete the user.

## Order of operations

1. Block sign-in first.
2. Revoke active sessions if the tenant exposes that option.
3. Preserve the mailbox as a shared mailbox if access is still needed.
4. Remove the user from groups and distribution lists.
5. Remove the license.
6. Verify that sign-in is blocked and the license is available.

## Steps

### 1. Block sign-in

1. Open **Users** → **Active users**.
2. Open the user.
3. Select **Block sign-in**.
4. Confirm the change.

### 2. Revoke sessions

1. Open the user's sign-in settings.
2. Look for **Revoke sessions** or **Sign out of all sessions**.
3. If the option is available, revoke the sessions.
4. If it is not available in this license, record that limitation.

### 3. Preserve the mailbox

1. Convert the mailbox to a shared mailbox if another user still needs access.
2. Give the new owner **Read and manage** permission.
3. Do not delete the user until the mailbox decision is confirmed.

### 4. Remove access

1. Remove the user from `Lic-M365-BusinessStandard`.
2. Remove the user from the distribution list.
3. Remove the license.
4. Confirm the license seat is available again.

### 5. Verify

1. Try to sign in as the offboarded user; access should be denied.
2. Confirm the license is no longer assigned.
3. Confirm the shared mailbox is accessible to the new owner.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Sign-in | Blocked | Passed — sign-in is blocked and a real attempt returned "Your account has been locked. Contact your support person to unlock it, then try again." |
| Sessions | Revoked or limitation recorded | Limitation recorded — session revocation is not exposed in the Microsoft 365 admin center; Entra ID was not used in this lab |
| License | Removed and returned to the pool | Passed — `lic3` shows **Licenses (0)**, and the assigned count returned to 11 of 25 |
| Mailbox | Shared access works if required | Passed — the mailbox was converted to **Shared** before the license was removed; `labuser1` opened it with **Read and manage**, and a new message was delivered after the license was gone |

## Rollback

- Unblock the user.
- Reassign the license through the group.
- Restore permissions if the mailbox was changed by mistake.

## Evidence

| Step | File |
|------|------|
| Sign-in blocked | [`01-block-signin.PNG`](../evidence/08-offboarding/01-block-signin.PNG) |
| Sign-in attempt refused | [`02-signin-denied.PNG`](../evidence/08-offboarding/02-signin-denied.PNG) |
| Mailbox converted to shared | [`03-mailbox-shared.PNG`](../evidence/08-offboarding/03-mailbox-shared.PNG) |
| License removed | [`04-license-removed.PNG`](../evidence/08-offboarding/04-license-removed.PNG) |
| Seat returned to the pool (11 of 25) | [`05-license-count.PNG`](../evidence/08-offboarding/05-license-count.PNG) |
| `labuser1` added as a delegate | [`06-shared-access.PNG`](../evidence/08-offboarding/06-shared-access.PNG) |
| Mail delivered to the shared mailbox | [`07-mail-delivered.PNG`](../evidence/08-offboarding/07-mail-delivered.PNG) |

## Notes and limits

- Do not delete a user just to remove access.
- Revoking active sessions is an Entra ID action and is not exposed in the Microsoft 365 admin center, so it is recorded as a limitation.
- The mailbox was converted to shared before the license was removed so mail is preserved.
- Because sign-in is blocked, never sign in as the offboarded user to check the mailbox. Open it from a delegated account instead; delegate access does not require the blocked account to sign in.
- Do not claim HR offboarding, legal hold, or retention policy administration.
- This is a lab process, not a production runbook.
