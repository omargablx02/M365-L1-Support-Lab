# 12 — Sign-in Incident Mini-case (L2 troubleshooting)

**Status:** Reviewed 2026-12-05; evidence captured  
**Last verified:** 2026-12-05  
**Scope:** Lab tenant only, read-only review

## When to use this

A user reports that sign-in failed, or an admin needs to explain a failed sign-in using the available logs and the account state.

## What was reviewed

- Reviewed interactive sign-in log failures for `lic3` in Entra sign-in logs.
- Correlated the failures with the offboarding test where `lic3` was blocked and a real sign-in attempt was refused (runbook 08).
- No tenant setting was changed during this review.

## Triage order

1. Confirm the symptom and the exact time.
2. Check the account state first (blocked, deleted, license, password reset).
3. Check Service Health for a platform incident.
4. Open Entra **Sign-in logs** and filter by the user.
5. Record the status, app, time, and the visible failure reason.
6. Match the log evidence to the account state before taking action.
7. Apply the smallest fix and verify with a new sign-in.

## Case

| Field | Value |
|---|---|
| User | `lic3` (lab account) |
| Symptom | Sign-in failed during the offboarding test window |
| Evidence | Multiple **Failure** entries for `lic3` in interactive sign-in logs (One Outlook Web) |
| Account state | `lic3` was set to **Sign-in blocked** during runbook 08 |
| User-facing message | "Your account has been locked. Contact your support person to unlock it, then try again." (runbook 08) |
| Admin action taken earlier | Block sign-in as part of offboarding; later the account remained blocked after the test |
| Result | The failures are consistent with the blocked-account offboarding test. No tenant-wide sign-in issue was assumed. |

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Log shows failed attempts | Sign-in log records failures for the user | Passed — filtered interactive sign-in logs show multiple Failure entries for `lic3` (One Outlook Web) |
| Account state explains the symptom | User state matches the incident | Passed — `lic3` was blocked during offboarding and a real sign-in attempt returned the locked-account message |
| Scope is controlled | No unrelated tenant issue is claimed | Passed — review stayed limited to the lab user and existing offboarding evidence |

## Rollback

- No change was made in this runbook. If access had to be restored, the fix would be to unblock the account and confirm a successful sign-in.

## Evidence

| Step | File |
|------|------|
| Filtered sign-in failures for `lic3` | [`01-lic3-failure-log.PNG`](../evidence/12-signin-incident/01-lic3-failure-log.PNG) |
| Account blocked (offboarding) | [`../08-offboarding/01-block-signin.PNG`](../evidence/08-offboarding/01-block-signin.PNG) |
| Locked-account message shown to user | [`../08-offboarding/02-signin-denied.PNG`](../evidence/08-offboarding/02-signin-denied.PNG) |

## Notes and limits

- This is a read-only L2-style triage note: symptom, log evidence, account state, conclusion.
- The sign-in log details page can contain tenant/user identifiers (UPN, object IDs, tenant IDs, session/token identifiers, IP). Those details were not published.
- The blocked-account user message and the sign-in log error details can be shown differently by different surfaces; record both when available and do not guess beyond the evidence.
- Do not claim Conditional Access, Identity Protection, or SIEM investigation from this lab.
