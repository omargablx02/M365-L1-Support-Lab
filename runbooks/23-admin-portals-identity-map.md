# 23 — Admin Portals & Identity Map (MS-100 V06, Read-only)

**Status:** Reviewed 2026-12-08; evidence captured  
**Last verified:** 2026-12-08  
**Scope:** Lab tenant only (read-only orientation)

## Source (study)

- Video: MS-100 V06 — “06 Microsoft365 MS 100 Identity Model By Khaled Rezk | Arabic” (user-provided)
- Link: https://www.youtube.com/watch?v=O2Oi4Fz5IKY&list=PLJU57i8PATZXphXsNca5pfj8hN78kFCKO&index=6

## What the video covered (as noted)

- Microsoft 365 admin portals and their roles (Identity, Exchange, SharePoint, Teams, Security/Purview).
- Identity concepts: Same Sign-On, Azure AD Connect, and ADFS/token-based authentication flow (on-prem) as concepts.

## What was checked in the lab (read-only)

- Opened Microsoft 365 admin center.
- Opened Microsoft Entra admin center.
- Opened Exchange admin center.
- Opened SharePoint admin center.
- Opened Teams admin center.
- Opened Microsoft Purview portal.

No tenant-wide identity configuration, hybrid sync, or ADFS/on-prem setup was performed.

## Portal map (quick reference)

| Portal | Use (basic) |
|--------|-------------|
| Microsoft 365 admin center | Users, groups, licenses, billing, service health, tenant-wide admin entry point |
| Microsoft Entra admin center | Identity: users, groups, roles, sign-in/authentication-related identity objects |
| Exchange admin center | Mailboxes, recipients, mail flow, permissions, email app settings |
| SharePoint admin center | Sites, sharing/storage policies, SharePoint administration |
| Teams admin center | Teams policies/settings, meetings/messaging/voice-related admin areas |
| Microsoft Purview | Compliance/audit/eDiscovery/data governance-related portals (as available) |

## Verification

| Check | Expected result | Actual result |
|------|-----------------|---------------|
| M365 admin center | Portal opens | Passed — portal opened |
| Entra admin center | Portal opens | Passed — portal opened |
| Exchange admin center | Portal opens | Passed — portal opened |
| SharePoint admin center | Portal opens | Passed — portal opened |
| Teams admin center | Portal opens | Passed — portal opened |
| Purview portal | Portal opens | Passed — portal opened |

## Evidence

| Step | File |
|------|------|
| Microsoft 365 admin center | [`01-m365-admin-center.PNG`](../evidence/23-admin-portals-identity/01-m365-admin-center.PNG) |
| Entra admin center | [`02-entra-admin-center.PNG`](../evidence/23-admin-portals-identity/02-entra-admin-center.PNG) |
| Exchange admin center | [`03-exchange-admin-center.PNG`](../evidence/23-admin-portals-identity/03-exchange-admin-center.PNG) |
| SharePoint admin center | [`04-sharepoint-admin-center.PNG`](../evidence/23-admin-portals-identity/04-sharepoint-admin-center.PNG) |
| Teams admin center | [`05-teams-admin-center.PNG`](../evidence/23-admin-portals-identity/05-teams-admin-center.PNG) |
| Purview portal | [`06-purview-portal.PNG`](../evidence/23-admin-portals-identity/06-purview-portal.PNG) |

## Notes and limits

- This is a read-only orientation runbook (portal map / study note), not a configuration change.
- Hybrid identity topics mentioned in the video (Same Sign-On, Azure AD Connect, ADFS/token flow on-prem) were **not** implemented in this lab.
- No tenant settings were changed.