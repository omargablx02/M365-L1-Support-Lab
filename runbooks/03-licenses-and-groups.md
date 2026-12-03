# 03 — Licenses and Group Access

**Status:** Tested 2026-12-03; evidence captured  
**Last verified:** 2026-12-03  
**Scope:** Lab tenant only

## When to use this

A user cannot open a Microsoft 365 app, a license is missing, or access should be granted through a group instead of assigned user by user.

## What was tested

- Created a security group named `Lic-M365-BusinessStandard`.
- Assigned Microsoft 365 Business Basic to the group.
- Confirmed that a member's user page shows the license as **inherited by group-based licensing**.
- Removed one lab user (`lic3`) from the group and confirmed the license disappeared from the user.
- Confirmed the assigned seat count dropped from 12 of 25 to 11 of 25.
- Added the user back to the group and confirmed the license returned.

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

### 4. Check the user page

1. Open **Users** → **Active users** → the user → **Licenses and apps**.
2. Confirm the license is shown as inherited from the group and cannot be changed on the user page.
3. Record the assigned and available counts on **Billing** → **Licenses** before and after any change.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Group membership | User appears in `Lic-M365-BusinessStandard` | Passed — the group had 9 members; `lic3` was removed and added back during the test |
| License assignment | Business Basic is assigned through the group | Passed — `labuser1` showed the license as inherited by group-based licensing |
| App access | Licensed app opens | Passed — a licensed lab user opened Outlook on the web (see [01-onboarding](../evidence/01-onboarding/05-outlook-signin.png)) |
| License removal | User loses the license when removed from the group | Passed — `lic3` showed **Licenses (0)** |
| License count | Seat returns to the pool | Passed — 12 of 25 assigned before removal, 11 of 25 after |
| Restore | Re-adding the user restores the license | Passed — `lic3` showed Business Basic again after re-adding |

## Rollback

- Add the user back to `Lic-M365-BusinessStandard`.
- Wait for the license to reassign.
- If the license does not return, check for another direct assignment on the user.

## Evidence

| Step | File |
|------|------|
| Group members | [`01-group-members.PNG`](../evidence/03-licenses/01-group-members.PNG) |
| License inherited from the group | [`02-license-inherited.PNG`](../evidence/03-licenses/02-license-inherited.PNG) |
| Assigned count before removal (12 of 25) | [`03-license-count-before.PNG`](../evidence/03-licenses/03-license-count-before.PNG) |
| License removed from the user | [`04-user-license-removed.PNG`](../evidence/03-licenses/04-user-license-removed.PNG) |
| Assigned count after removal (11 of 25) | [`05-license-count-after.PNG`](../evidence/03-licenses/05-license-count-after.PNG) |
| License restored after re-adding | [`06-license-restored.PNG`](../evidence/03-licenses/06-license-restored.PNG) |

## Notes and limits

- Group-based licensing is the only method documented here.
- The trial tenant has 25 Business Basic seats; 12 were assigned before the removal test.
- App-level access after license removal was not tested separately; the check was the user's **Licenses and apps** page and the seat count.
- Do not claim procurement, license purchasing, or cost optimization.
- This is a trial tenant, not a production licensing model.
