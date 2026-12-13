# Configuration summary - Entra Connect (sanitized)

**Captured:** 2026-12-13  
**Method:** Exported synchronization policy from the Entra Connect server, then reduced to non-identifying settings only.  
**Runbook:** [24 - Entra Connect sync](../../runbooks/24-entra-connect-sync.md)

| Setting | Value |
|---------|-------|
| Entra Connect version | `2.6.92.0` |
| Authentication method | `PasswordHashSynchronization` (PHS only) |
| Source anchor | `mS-DS-ConsistencyGuid` |
| UPN attribute | `userPrincipalName` |
| User matching | `AlwaysProvision` |
| Sync scope - included | `OU=LabSync,DC=bash,DC=local` |
| Sync scope - excluded | rest of `DC=bash,DC=local` + `CN=LostAndFound` |
| Scheduler | delta sync every 30 minutes (default) |
| Staging mode | disabled |

## Not included on purpose

The raw policy export contains tenant identifiers, admin account, host names, and connector account names. None of that is published here.

## Notes

- First configuration pass had the whole domain in scope (`DC=bash,DC=local`). It was corrected to `OU=LabSync` only via `Customize synchronization options`, then a delta sync ran.
- No federation, no pass-through authentication, no seamless SSO, no writeback features.
- Tenant admin account stays cloud-only (not synced).
