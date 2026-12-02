# 08 — User Offboarding

**Status:** Planned  
**Scope:** Lab tenant only

## When to use this

A lab user is leaving, and access must be removed without deleting evidence or losing the mailbox by accident.

## Order of operations

1. Block sign-in first.
2. Revoke active sessions if the tenant exposes that option.
3. Remove the user from groups and distribution lists.
4. Remove the license.
5. Preserve the mailbox as a shared mailbox if access is still needed.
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

### 3. Remove access

1. Remove the user from `Lic-M365-BusinessStandard`.
2. Remove the user from the distribution list.
3. Remove the license.
4. Confirm the license seat is available again.

### 4. Preserve the mailbox

1. Convert the mailbox to a shared mailbox if another user still needs access.
2. Give the new owner **Read and manage** permission.
3. Do not delete the user until the mailbox decision is confirmed.

### 5. Verify

1. Try to sign in as the offboarded user; access should be denied.
2. Confirm the license is no longer assigned.
3. Confirm the shared mailbox is accessible to the new owner.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Sign-in | Blocked |  |
| Sessions | Revoked or limitation recorded |  |
| License | Removed and returned to the pool |  |
| Mailbox | Shared access works if required |  |

## Rollback

- Unblock the user.
- Reassign the license through the group.
- Restore permissions if the mailbox was changed by mistake.

## Evidence

- Sanitized blocked sign-in result
- Sanitized license removal
- Sanitized shared mailbox access

## Notes and limits

- Do not delete a user just to remove access.
- Do not claim HR offboarding, legal hold, or retention policy administration.
- This is a lab process, not a production runbook.
