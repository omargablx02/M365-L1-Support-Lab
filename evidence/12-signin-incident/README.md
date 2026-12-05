# Evidence — 12 Sign-in Incident Mini-case

**Reviewed:** 2026-12-05 (read-only)  
**Runbook:** [12 — Sign-in incident mini-case](../../runbooks/12-signin-incident.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-lic3-failure-log.PNG`](01-lic3-failure-log.PNG) | Interactive sign-in logs filtered to `lic3`, showing multiple **Failure** entries | The failed sign-ins were recorded in Entra sign-in logs |

This case reuses offboarding evidence for the account state:

- [`../08-offboarding/01-block-signin.PNG`](../08-offboarding/01-block-signin.PNG) — `lic3` was blocked
- [`../08-offboarding/02-signin-denied.PNG`](../08-offboarding/02-signin-denied.PNG) — the user saw the locked-account message

Tenant domain and IP address were cropped/hidden. No sign-in details page containing IDs or UPN was published.
