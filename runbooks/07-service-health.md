# 07 — Service Health Triage

**Status:** Read-only review completed 2026-11-26  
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
| Service Health | Page loads with current status |  |
| Incident | Details are readable |  |
| Scope | Affected service and region are clear |  |
| Communication | User receives a factual update |  |

## User update template

```text
Microsoft is currently reporting an issue with [service].
Started: [time]
Impact: [what users may see]
We are monitoring the service status and will update you when Microsoft publishes more information.
```

## Notes and limits

- Service Health shows Microsoft's view, not proof that a specific user is affected.
- Do not claim an incident is resolved until Microsoft marks it resolved and a user test passes.
- This runbook is read-only; it does not change tenant settings.
