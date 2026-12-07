# 20 — Audit Log Search / Recording Status Check (Read-only)

**Status:** Checked 2026-12-07; evidence captured  
**Last verified:** 2026-12-07  
**Scope:** Lab tenant only

## When to use this

You need to confirm whether audit logging is available before investigating mailbox/admin activity in Purview Audit.

## What was checked

- Opened Microsoft Purview Audit search.
- Attempted to search for `labuser2` (last 24 hours).
- Captured the page status/warning shown by Purview.

## Observed result

- Purview showed: `Sorry, we're having trouble figuring out if activity is being recorded. Try refreshing the page.`
- The page also showed `Start recording user and admin activity`.
- No audit search results were collected as evidence in this check.
- No settings were changed.

## Triage / next steps

1. Refresh the Audit page and confirm the banner/status.
2. If audit recording is not started, only enable it with proper authorization (tenant/admin decision).
3. After recording is enabled, allow time for events to appear, then rerun the search and capture results.
4. If recording is enabled but results are missing, verify date range, keywords, workload, and permissions.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Audit page opened | Audit search page loads | Passed — Audit page opened |
| Search attempted | Search can be run for `labuser2` | Attempted — page showed recording-status warning |
| Recording status confirmed | Clear “recording on” or results shown | Not confirmed — warning displayed and “Start recording user and admin activity” was visible |

## Rollback / cleanup

- No changes were made.

## Evidence

| Step | File |
|------|------|
| Audit page / recording status warning | [`01-audit-recording-status.PNG`](../evidence/20-audit-log/01-audit-recording-status.PNG) |

## Notes and limits

- This runbook documents a readiness/status check only.
- It does **not** prove audit events were recorded or returned for `labuser2`.
- Audit recording was not enabled during this test.
