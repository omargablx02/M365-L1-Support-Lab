# 19 — Outlook on the web (OWA) Access Toggle (Change + Rollback)

**Status:** Tested 2026-12-07; evidence captured  
**Last verified:** 2026-12-07  
**Scope:** Lab tenant only

## When to use this

A user reports they cannot open Outlook on the web, or an admin needs to temporarily disable/enable Outlook on the web for a mailbox.

## What was tested

- Captured baseline email app settings for `labuser2` (**Outlook on the web** enabled).
- Disabled **Outlook on the web** for `labuser2` and saved.
- Attempted to sign in to Outlook on the web as `labuser2` in an InPrivate window and captured the result.
- Re-enabled **Outlook on the web** (rollback) and saved.

## Triage order

1. Confirm the affected mailbox and the exact symptom/client.
2. In Exchange Admin Center, open the mailbox and review **Manage email apps settings**.
3. Confirm whether **Outlook on the web** is enabled or disabled.
4. Apply only the approved change, then retest.
5. Roll back the test change and confirm the original state.

## Steps

### 1. Capture baseline

1. Exchange Admin Center → **Recipients** → **Mailboxes** → `labuser2`.
2. Open **General** → **Manage email apps settings**.
3. Confirm **Outlook on the web** is enabled.

### 2. Disable OWA

1. Turn **Outlook on the web** off.
2. Save.

### 3. Test access

1. Open an InPrivate window.
2. Sign in to `https://outlook.office.com` as `labuser2`.
3. Capture the result.

### 4. Restore (rollback)

1. Return to **Manage email apps settings** for `labuser2`.
2. Turn **Outlook on the web** back on.
3. Save.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Baseline | Outlook on the web is enabled | Passed — baseline captured (enabled) |
| OWA disabled | Setting saved as disabled | Passed — Outlook on the web disabled and saved |
| OWA sign-in after disable | User cannot access Outlook on the web | Passed (observed error) — sign-in attempt showed a generic “Something went wrong” page (no explicit disabled-app message shown) |
| OWA restored | Setting returned to enabled | Passed — Outlook on the web re-enabled and saved |

## Rollback

- Re-enable **Outlook on the web** in **Manage email apps settings**.
- Save and retest sign-in.

## Evidence

| Step | File |
|------|------|
| Baseline (OWA enabled) | [`01-owa-enabled-baseline.PNG`](../evidence/19-owa-access/01-owa-enabled-baseline.PNG) |
| OWA disabled | [`02-owa-disabled.PNG`](../evidence/19-owa-access/02-owa-disabled.PNG) |
| Sign-in result after disable | [`03-owa-blocked.PNG`](../evidence/19-owa-access/03-owa-blocked.PNG) |
| OWA restored | [`04-owa-restored.PNG`](../evidence/19-owa-access/04-owa-restored.PNG) |

## Notes and limits

- This was a controlled lab change with rollback.
- The blocked sign-in produced a generic error page in this test; other environments may show a different message. The evidence records the observed result only.
- No other email app settings were changed.
- This does not claim Conditional Access, MFA, or tenant-wide OWA policy administration.
