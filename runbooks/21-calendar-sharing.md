# 21 — Calendar Sharing (Outlook)

**Status:** Tested 2026-12-07; evidence captured  
**Last verified:** 2026-12-07  
**Scope:** Lab tenant only

## When to use this

A user needs to share their Outlook calendar with another user or needs access to view a colleague's calendar.

## What was tested

- Shared `labuser1` calendar with `labuser2` with **Can view all details** permission.
- Added/opened `labuser1` calendar from `labuser2` Outlook calendar view.

## Triage order

1. Confirm who owns the calendar and who needs access.
2. Confirm the required permission level (availability only vs view details vs edit/delegate).
3. Share the calendar from Outlook (owner side).
4. Add/open the shared calendar (recipient side).
5. Verify the recipient can see the expected details.

## Steps

### 1. Share the calendar (owner)

1. Sign in to Outlook Web as `labuser1`.
2. Open **Calendar** → **Sharing and permissions**.
3. Add `labuser2`.
4. Select permission: **Can view all details**.
5. Save/share.

### 2. Open the shared calendar (recipient)

1. Sign in to Outlook Web as `labuser2`.
2. Open **Calendar** → **Add calendar** → **Add from directory** / add person's calendar.
3. Select `labuser1`.
4. Confirm the shared calendar appears and opens.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Calendar shared | `labuser2` listed with “Can view all details” | Passed — permission set on `labuser1` calendar |
| Shared calendar opened | `labuser2` can open `labuser1` calendar | Passed — `labuser1` calendar visible in `labuser2` calendar view |

## Rollback / cleanup

- Remove `labuser2` from calendar sharing permissions.
- Remove the added calendar from `labuser2` view if needed.

## Evidence

| Step | File |
|------|------|
| Calendar sharing permission set | [`01-calendar-shared.PNG`](../evidence/21-calendar-sharing/01-calendar-shared.PNG) |
| Shared calendar opened by recipient | [`02-shared-calendar-opened.PNG`](../evidence/21-calendar-sharing/02-shared-calendar-opened.PNG) |

## Notes and limits

- This was a basic internal calendar sharing test in Outlook Web.
- No calendar delegate/editor role, meeting-forwarding delegate, or external sharing was configured or claimed.
- The test confirms visibility/access setup; no private meeting-content scenario was tested.
