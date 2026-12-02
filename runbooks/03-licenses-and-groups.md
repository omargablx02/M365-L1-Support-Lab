# 03 — Licenses and Group Access

**Status:** Tested in an earlier lab  
**Last verified:** 2026-11-27  
**Scope:** Lab tenant only

## When to use this

A user cannot open a Microsoft 365 app, a license is missing, or access should be granted through a group instead of assigned user by user.

## What was tested

- Created a security group named `Lic-M365-BusinessStandard`.
- Added five lab users to the group.
- Assigned Microsoft 365 Business Basic to the group.
- Confirmed that removing a user from the group returns the license to the available pool.

## Steps

### 1. Check the current license

1. Open **Users** → **Active users**.
2. Open the user.
3. Go to **Licenses and apps**.
4. Confirm whether the license is assigned directly or through a group.

### 2. Assign through the group

1. Go to **Teams & groups** → **Active teams & groups** → **Security groups**.
2. Open `Lic-M365-BusinessStandard`.
3. Add the user as a member.
4. Wait for the license assignment to complete.
5. Refresh the user's **Licenses and apps** page.

### 3. Remove access

1. Remove the user from `Lic-M365-BusinessStandard`.
2. Confirm the license is no longer assigned.
3. Confirm the license count is available again.

### 4. Verify the user experience

1. Sign in as the user.
2. Confirm the licensed app opens.
3. Remove the group membership and confirm the app is no longer available.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Group membership | User appears in `Lic-M365-BusinessStandard` |  |
| License assignment | Business Basic is assigned through the group |  |
| App access | Licensed app opens |  |
| License removal | App access is removed |  |
| License count | Seat returns to the pool |  |

## Rollback

- Add the user back to `Lic-M365-BusinessStandard`.
- Wait for the license to reassign.
- If the license does not return, check for another direct assignment on the user.

## Evidence

- Sanitized group membership screenshot
- Sanitized license assignment screenshot
- Sanitized before/after app access result

## Notes and limits

- Group-based licensing is the only method documented here.
- Do not claim procurement, license purchasing, or cost optimization.
- This is a trial tenant, not a production licensing model.
