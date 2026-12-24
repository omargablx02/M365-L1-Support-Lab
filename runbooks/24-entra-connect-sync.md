# 24 - Entra Connect Sync (lab)

**Status:** Tested 2026-12-13 - PHS sync, OU-scoped to `LabSync`  
**Last verified:** 2026-12-13  
**Scope:** Lab domain controller + lab tenant only

## When to use this

A hybrid setup question such as: "why does an on-prem AD user not appear in Microsoft 365?" This runbook covers the minimum lab hybrid identity path: an AD OU with one test user, synced to the lab tenant with Azure AD Connect / Entra Connect.

## Background (study)

- MS-100 V06 covered identity models as concepts: cloud-only, Same Sign-On, and hybrid identity with Azure AD Connect (plus ADFS/token-based authentication as a separate model).
- This runbook only implements the **Password Hash Synchronization (PHS)** path. No ADFS, no federation, no seamless SSO, no pass-through authentication.

## Lab design decisions

| Item | Value | Reason |
|------|-------|--------|
| Sync method | Password Hash Synchronization (PHS) | Simplest hybrid path; no extra on-prem infrastructure |
| Sync scope | OU `LabSync` only (OU filtering, Custom install) | Keep the tenant clean; only intentional lab objects sync |
| Tenant admin account | Not synced | Kept cloud-only to avoid locking out tenant administration |
| Domain | On-prem AD domain only, not added/verified in M365 | No owned public domain in this lab |

## Prerequisites

- Domain controller VM running, domain healthy (`dcdiag` clean enough for lab use).
- OU `LabSync` exists with at least one test user (see evidence 01).
- A global admin account in the lab tenant.
- Entra Connect installer downloaded on the server, and outbound HTTPS to Microsoft endpoints allowed.

## Steps

1. Confirm the DC is up and the OU/test user are present:
   `Get-ADOrganizationalUnit -Filter "Name -eq 'LabSync'"`
   `Get-ADUser -Filter * -SearchBase "OU=LabSync,DC=bash,DC=local"`
2. On the server, run the Entra Connect installer and choose **Customize** (not Express).
3. Install required components, then **Connect to Microsoft Entra ID** and sign in with the lab tenant global admin.
4. On **Connect your directories**, add the on-prem AD forest (create a new AD account for sync).
5. On the sign-in configuration page, leave the UPN suffixes as they are. The on-prem suffix is not verified in the tenant, so continue with *Continue without matching all UPN suffixes*.
6. On **Uniquely identifying your users**, keep the default source anchor (`mS-DS-ConsistencyGuid`).
7. On **Domain and OU filtering**, select **Sync selected domains and OUs** and tick only `LabSync` - everything else stays unchecked, including `LostAndFound`.
8. On **Optional features**, leave federation, pass-through authentication and seamless SSO off; keep only **Password hash synchronization** ticked.
9. Finish the wizard with **Configure** and let the initial import/sync complete.
10. Run `Start-ADSyncSyncCycle -PolicyType Delta` and confirm it returns `Success`.
11. Verify in the Microsoft Entra admin center that the test user exists with `On-premises sync enabled` = `Yes`.

## Verification

| Check | Expected result | Actual result |
|------|-----------------|---------------|
| OU and test user in AD | OU `LabSync` and test user found | Passed 2026-12-09 (evidence 01) |
| Entra Connect installed | Connector installed, sync service running | Passed 2026-12-13 - version `2.6.92.0`, service `ADSync` running |
| First sync cycle | Initial sync completes without blocking error | Passed - `Start-ADSyncSyncCycle -PolicyType Delta` returned `Success`, all run profiles `success` |
| Sync scope | Only `LabSync` objects synced | Passed - exported policy shows inclusion `OU=LabSync,DC=bash,DC=local` only |
| Test user in tenant | Synced user visible in Microsoft Entra admin center | Passed 2026-12-13 - user `syncuser1` listed with `On-premises sync enabled` = `Yes` (evidence 03) |
| On-premises attributes | User shows on-premises values and a real last sync time | Passed - `On-premises sync enabled` = `Yes`, last sync `Dec 13, 2026, 3:33 PM`, UPN `su1@bash.local`, domain `bash.local` (evidence 05) |

## Rollback

- Disable the sync schedule or uninstall Entra Connect on the server.
- In the tenant, delete the synced test user (or move it out of scope and re-run sync) before removing the connector.
- No tenant-wide identity configuration is changed by this lab.


## Diagram

- [Flow diagram (SVG)](../evidence/24-entra-connect-sync/24-entra-connect-sync-diagram.svg)

## Evidence

| Step | File |
|------|------|
| Flow diagram (SVG) | [24-entra-connect-sync-diagram.svg](../evidence/24-entra-connect-sync/24-entra-connect-sync-diagram.svg) |
| AD OU `LabSync` + test user | [`01-ad-ou-test-user.PNG`](../evidence/24-entra-connect-sync/01-ad-ou-test-user.PNG) |
| On-premises forest connected (`bash.local`) | [`02a-ad-ds-connect.PNG`](../evidence/24-entra-connect-sync/02a-ad-ds-connect.PNG) |
| OU scope: `Sync selected domains and OUs`, only `LabSync` ticked | [`02b-ou-filtering.PNG`](../evidence/24-entra-connect-sync/02b-ou-filtering.PNG) |
| Optional features: `Password hash synchronization` only | [`02c-optional-features.PNG`](../evidence/24-entra-connect-sync/02c-optional-features.PNG) |
| Configuration summary (sanitized) | [`02-sync-policy-summary.md`](../evidence/24-entra-connect-sync/02-sync-policy-summary.md) |
| Synced user visible in the tenant | [`03-sync-verified.PNG`](../evidence/24-entra-connect-sync/03-sync-verified.PNG) |
| On-premises attributes of the synced user (last sync time, UPN, domain) | [`05-onprem-attributes.PNG`](../evidence/24-entra-connect-sync/05-onprem-attributes.PNG) |
| Connector space objects (5 distinguished names) | [`04-connector-space.PNG`](../evidence/24-entra-connect-sync/04-connector-space.PNG) |

## Notes and limits

- Lab-only. Not a production hybrid identity deployment.
- PHS only: no federation, no ADFS, no PTA, no seamless SSO.
- The first configuration pass had the whole domain in scope; it was corrected to `OU=LabSync` only, then a delta sync ran.
- No public domain was added or verified in the tenant; synced users sign in with a `*.onmicrosoft.com` UPN because `bash.local` is not a verified domain.
- Do not claim Exchange hybrid, mail flow coexistence, or writeback (password/device/group) - none of these are configured here.



