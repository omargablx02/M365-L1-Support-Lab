# Runbooks

Status and evidence links live in the [main README](../README.md#runbooks), so there is one place to update.

| File | Purpose |
|------|---------|
| [00-runbook-template.md](00-runbook-template.md) | Template for a new runbook |
| [01-onboarding.md](01-onboarding.md) | Create a user, license, and first sign-in |
| [02-sign-in-and-password.md](02-sign-in-and-password.md) | Block, unblock, and password triage |
| [03-licenses-and-groups.md](03-licenses-and-groups.md) | Group-based licensing |
| [04-shared-mailbox.md](04-shared-mailbox.md) | Shared mailbox and delegation |
| [05-distribution-list.md](05-distribution-list.md) | Distribution list and delivery test |
| [06-mail-flow.md](06-mail-flow.md) | Message trace and forwarding |
| [07-service-health.md](07-service-health.md) | Service Health triage |
| [08-offboarding.md](08-offboarding.md) | Offboarding checklist |
| [09-security-baseline.md](../security/baseline-audit.md) | Security baseline audit (read-only) |
| [10-ndr.md](10-ndr.md) | NDR / undeliverable mail (L2 troubleshooting) |
| [11-send-on-behalf.md](11-send-on-behalf.md) | Send as vs Send on behalf (L2 troubleshooting) |
| [12-signin-incident.md](12-signin-incident.md) | Sign-in incident mini-case (L2 troubleshooting) |
| [13-dl-restricted.md](13-dl-restricted.md) | Distribution list sender restriction (L2 troubleshooting) |
| [14-inbox-rule-missing-mail.md](14-inbox-rule-missing-mail.md) | Missing mail caused by inbox rule (L2 troubleshooting) |
| [15-auto-reply-oof.md](15-auto-reply-oof.md) | Automatic replies / out of office |
| [16-teams-basics.md](16-teams-basics.md) | Teams basics (team, members, channel message) |
| [17-sharepoint-basics.md](17-sharepoint-basics.md) | SharePoint basics (team site, folder, file) |
| [18-exchange-basics.md](18-exchange-basics.md) | Exchange basics (mailbox overview, delegation, email apps) |
| [19-owa-access-toggle.md](19-owa-access-toggle.md) | Outlook on the web (OWA) access toggle (change + rollback) |
| [20-audit-log-status.md](20-audit-log-status.md) | Audit log search / recording status check (read-only) |
| [21-calendar-sharing.md](21-calendar-sharing.md) | Calendar sharing (Outlook) |
| [22-sharepoint-recycle-bin.md](22-sharepoint-recycle-bin.md) | SharePoint file delete and restore (Recycle bin) |
| [23-admin-portals-identity-map.md](23-admin-portals-identity-map.md) | Admin portals & identity map (MS-100 V06, read-only) |
| [24-entra-connect-sync.md](24-entra-connect-sync.md) | Entra Connect PHS sync scoped to `LabSync` (lab) |
| [25-add-domain-name.md](25-add-domain-name.md) | Add domain name pages reviewed (read-only) |
| [26-billing-health-support.md](26-billing-health-support.md) | Billing, health & support pages reviewed (read-only) |

## Structure

Every runbook follows the same sections:

1. Status and last verified date
2. When to use this
3. What was tested
4. Steps
5. Verification table with the actual result
6. Rollback
7. Evidence table
8. Notes and limits

A runbook is not marked tested until the verification table has a real result for each row and the screenshots are linked from its evidence folder.
