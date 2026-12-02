# 07 — Service Health Triage

**Status:** Tested 2026-12-02; evidence captured  
**Last verified:** 2026-12-02  
**Scope:** Lab tenant only

## When to use this

A user reports that Microsoft 365 is slow, unavailable, or missing email, and you need to check whether Microsoft already knows about it.

## Steps

1. Open `admin.microsoft.com`.
2. Go to **Health** → **Service Health**.
3. Check **All services** or the affected service.
4. Open any active incident or advisory.
5. Record the title, start time, affected service, and user impact.
6. Check whether the issue is regional or tenant-specific.
7. Tell the user what is known and what is not known.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Service Health | Page loads with current status | Passed — page loaded and listed every service with its current status |
| Incident | Details are readable | Passed — one advisory opened with issue ID, status, start time, impact, root cause, and the next update time |
| Scope | Affected service and region are clear | Passed — three affected services were listed; no regional breakdown was shown |
| Communication | User receives a factual update | Passed — update drafted from the template below using the published details only |

## What was observed on 02-Dec-2026

- No active **incident** was listed.
- Advisories were present: Exchange Online (1), Microsoft 365 suite (5), Microsoft Purview (1), Microsoft Teams (1).
- The remaining services were **Healthy**, including Microsoft Entra, OneDrive, Microsoft 365 apps, Microsoft 365 for the web, Forms, Bookings, Stream, Viva, Basic Mobility and Security, and Power Automate in Microsoft 365.
- An advisory is not an outage. It is Microsoft informing customers about a known issue that may affect some users.

### Advisory opened

| Field | Value |
|-------|-------|
| Title | Some users may be unable to view organization information in multiple Microsoft 365 services |
| Issue ID | MO1557494 |
| Affected services | Exchange Online, Microsoft 365 suite, Microsoft Teams |
| Status | Service degradation |
| Issue type | Advisory |
| Start time | 17-Nov-2026, 5:45 PM (GMT+2) |
| Last update seen | 02-Dec-2026, 1:12 AM (GMT+2) |
| Next update | 08-Dec-2026, 2:00 AM (GMT+2) |
| User impact | Organization Explorer may appear empty or missing organizational information in Teams, Outlook desktop, and Outlook on the web |

Microsoft's published current status at the time of the check: the previous mitigation did not work as expected, and the team is adding service-side logging to find why the code path does not return the expected data.

## User update template

```text
Microsoft is currently reporting an issue with [service].
Started: [time]
Impact: [what users may see]
We are monitoring the service status and will update you when Microsoft publishes more information.
```

### Example written from the advisory above

```text
Microsoft has an open advisory that may affect how organization information is displayed.
Affected services: Exchange Online, Microsoft 365 suite, Microsoft Teams
Started: 17 November 2026, 5:45 PM (GMT+2)
What users may see: Organization Explorer may be empty, or organizational details may not show in Teams and Outlook.
This is an advisory, not a confirmed outage for our tenant. Mail flow is not reported as affected.
Next Microsoft update: 8 December 2026, 2:00 AM (GMT+2).
```

## Notes and limits

- Service Health shows Microsoft's view, not proof that a specific user is affected.
- Do not claim an incident is resolved until Microsoft marks it resolved and a user test passes.
- This runbook is read-only; it does not change tenant settings.
- The advisory above is Microsoft-published information. The lab did not reproduce the user impact and does not claim it.
- Never promise a fix time; only quote Microsoft's next-update time.

## Evidence

| Item | File |
|------|------|
| All services and their current status | [`01-service-health.PNG`](../evidence/07-service-health/01-service-health.PNG) |
| Advisory details | [`02-service-health-advisory.PNG`](../evidence/07-service-health/02-service-health-advisory.PNG) |
