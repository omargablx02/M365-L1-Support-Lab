# Microsoft 365 L1 Support Lab

**Omar Ashraf** — IT Support Engineer  
[LinkedIn](https://www.linkedin.com/in/omar-gablx02/) · [Portfolio](https://omargablx02.github.io/portfolio/)

> **Lab / self-study.** This work was done in a time-limited **Microsoft 365 Business Basic trial tenant**. It is not production Microsoft 365 administration. All accounts, mailboxes, and groups are lab-only. No customer data, real company domains, or production tenant information are included.

## Why this lab

L1 support tickets usually start with a few basic questions:

- Can the user sign in?
- Does the account have the right license?
- Can the user open the shared mailbox?
- Did the email actually arrive?
- Is Microsoft reporting an incident?

This repo turns those questions into repeatable runbooks with a clear verification step for each one.

## Scope

- Lab user accounts in a trial tenant, including 6 created by the CSV import in runbook 27
- Security group and group-based licensing
- Shared mailbox with delegated access
- Distribution list and delivery test
- Service Health checks
- Read-only security baseline review
- One lab user registered Microsoft Authenticator during first sign-in (user registration, not tenant-wide enforcement)
- Exchange, Teams, SharePoint, and Outlook on the web (OWA) basics
- Entra Connect PHS sync scoped to the lab OU `LabSync`
- Read-only admin portals, domain-name, and billing/health reviews

## Runbooks

| # | Runbook | Status |
|---|---------|--------|
| 01 | [User onboarding](runbooks/01-onboarding.md) | Tested 2026-12-02; evidence captured |
| 02 | [Sign-in and password troubleshooting](runbooks/02-sign-in-and-password.md) | Tested 2026-12-02 and 2026-12-05; block/unblock, password reset, and sign-in evidenced |
| 03 | [Licenses and group access](runbooks/03-licenses-and-groups.md) | Tested 2026-12-03; group license add/remove evidence captured |
| 04 | [Shared mailbox and delegation](runbooks/04-shared-mailbox.md) | Tested 2026-12-03; receive and Send as evidence captured |
| 05 | [Distribution list and delivery](runbooks/05-distribution-list.md) | Tested 2026-12-04; delivery to both members evidenced |
| 06 | [Mail flow and message trace](runbooks/06-mail-flow.md) | Tested 2026-12-05; trace, forwarding, and retest evidenced |
| 07 | [Service Health triage](runbooks/07-service-health.md) | Tested 2026-12-02 against a real advisory; evidence captured |
| 08 | [User offboarding](runbooks/08-offboarding.md) | Tested 2026-12-05; block, shared mailbox, license removal evidenced |
| 09 | [Security baseline audit](security/baseline-audit.md) | Reviewed 2026-12-05 (read-only); Secure Score, admin roles, and sign-in activity evidenced |
| 10 | [NDR / undeliverable mail (L2)](runbooks/10-ndr.md) | Tested 2026-12-05; NDR reason captured |
| 11 | [Send on behalf (L2)](runbooks/11-send-on-behalf.md) | Tested 2026-12-05; delegate-on-behalf result evidenced |
| 12 | [Sign-in incident mini-case (L2)](runbooks/12-signin-incident.md) | Reviewed 2026-12-05; log failures correlated with blocked-account evidence |
| 13 | [DL sender restriction (L2)](runbooks/13-dl-restricted.md) | Tested 2026-12-06; restricted sender blocked, setting restored, delivery confirmed |
| 14 | [Missing mail caused by inbox rule (L2)](runbooks/14-inbox-rule-missing-mail.md) | Tested 2026-12-06; rule moved mail to Junk, removed, delivery confirmed |
| 15 | [Automatic replies / OOF](runbooks/15-auto-reply-oof.md) | Tested 2026-12-06; OOF enabled, auto-reply received, OOF disabled |
| 16 | [Teams basics](runbooks/16-teams-basics.md) | Tested 2026-12-07; private team created, members added, channel message posted |
| 17 | [SharePoint basics](runbooks/17-sharepoint-basics.md) | Tested 2026-12-07; team site found, folder and Word file created |
| 18 | [Exchange basics](runbooks/18-exchange-basics.md) | Tested 2026-12-07; mailbox overview, delegation, and email app settings reviewed |
| 19 | [OWA access toggle (change + rollback)](runbooks/19-owa-access-toggle.md) | Tested 2026-12-07; OWA disabled, access failed, OWA restored |
| 20 | [Audit log status check (read-only)](runbooks/20-audit-log-status.md) | Checked 2026-12-07; recording status warning captured, no changes made |
| 21 | [Calendar sharing](runbooks/21-calendar-sharing.md) | Tested 2026-12-07; calendar shared and opened by recipient |
| 22 | [SharePoint file delete and restore](runbooks/22-sharepoint-recycle-bin.md) | Tested 2026-12-07; file deleted, found in Recycle bin, restored |
| 23 | [Admin portals & identity map (MS-100 V06)](runbooks/23-admin-portals-identity-map.md) | Reviewed 2026-12-08; admin portals mapped, read-only (no hybrid identity changes) |
| 24 | [Entra Connect sync (lab)](runbooks/24-entra-connect-sync.md) | Tested 2026-12-13; Entra Connect PHS, OU-scoped to `LabSync`, synced user verified in tenant |
| 25 | [Add domain name (MS-100 V07, read-only)](runbooks/25-add-domain-name.md) | Reviewed 2026-12-12; org info and domains pages reviewed, no domain added/verified |
| 26 | [Billing, health & support (MS-100 V08, read-only)](runbooks/26-billing-health-support.md) | Reviewed 2026-12-12; read-only evidence captured 2026-12-13 (Your products, Licenses, Message center) |
| 27 | [Bulk user creation from CSV](runbooks/27-bulk-user-creation.md) | Tested 2026-12-20 and 2026-12-21; 6 users created across two CSV imports, with success confirmations and a licence check captured |
| 28 | [Identity activity review (Entra audit and sign-in logs)](runbooks/28-identity-activity-review.md) | Tested 2026-12-21 (read-only); audit log filter, event detail and sign-in review evidenced |

Each runbook has a matching evidence folder — see [evidence/README.md](evidence/README.md).

## What this is not

- Not production Microsoft 365 administration
- Not an MFA or Conditional Access implementation claim
- Not a ticketing system or ITIL claim
- Not evidence of firewall, VPN, or endpoint security administration

## Evidence rules

- Screenshots are cropped or blurred to remove the tenant domain, email addresses, and any personal data.
- No payment methods, card numbers, billing addresses, invoice data, license keys, credentials, or recovery codes are committed.
- Each runbook has a verification section; a screenshot of a menu is not proof that the task worked.

## Evidence

| Runbook | Evidence folder | Screenshots |
|---------|-----------------|-------------|
| 01 Onboarding | [01-onboarding](evidence/01-onboarding/README.md) | 5 |
| 02 Sign-in and password | [02-sign-in](evidence/02-sign-in/README.md) | 7 |
| 03 Licenses and group access | [03-licenses](evidence/03-licenses/README.md) | 6 |
| 04 Shared mailbox | [04-shared-mailbox](evidence/04-shared-mailbox/README.md) | 5 |
| 05 Distribution list | [05-distribution-list](evidence/05-distribution-list/README.md) | 3 |
| 06 Mail flow | [06-mail-flow](evidence/06-mail-flow/README.md) | 3 |
| 07 Service Health | [07-service-health](evidence/07-service-health/README.md) | 2 |
| 08 User offboarding | [08-offboarding](evidence/08-offboarding/README.md) | 7 |
| 09 Security baseline | [09-security-baseline](evidence/09-security-baseline/README.md) | 4 |
| 10 NDR / undeliverable mail | [10-ndr](evidence/10-ndr/README.md) | 1 |
| 11 Send on behalf | [11-send-on-behalf](evidence/11-send-on-behalf/README.md) | 3 |
| 12 Sign-in incident | [12-signin-incident](evidence/12-signin-incident/README.md) | 1 |
| 13 DL sender restriction | [13-dl-restricted](evidence/13-dl-restricted/README.md) | 5 |
| 14 Inbox rule / missing mail | [14-inbox-rule](evidence/14-inbox-rule/README.md) | 4 |
| 15 Auto-reply / OOF | [15-auto-reply](evidence/15-auto-reply/README.md) | 3 |
| 16 Teams basics | [16-teams-basics](evidence/16-teams-basics/README.md) | 2 |
| 17 SharePoint basics | [17-sharepoint-basics](evidence/17-sharepoint-basics/README.md) | 3 |
| 18 Exchange basics | [18-exchange-basics](evidence/18-exchange-basics/README.md) | 3 |
| 19 OWA access toggle | [19-owa-access](evidence/19-owa-access/README.md) | 4 |
| 20 Audit log status check | [20-audit-log](evidence/20-audit-log/README.md) | 1 |
| 21 Calendar sharing | [21-calendar-sharing](evidence/21-calendar-sharing/README.md) | 2 |
| 22 SharePoint recycle bin restore | [22-sharepoint-recycle-bin](evidence/22-sharepoint-recycle-bin/README.md) | 3 |
| 23 Admin portals & identity map | [23-admin-portals-identity](evidence/23-admin-portals-identity/README.md) | 6 |
| 24 Entra Connect sync (lab) | [24-entra-connect-sync](evidence/24-entra-connect-sync/README.md) | 7 |
| 25 Add domain name (read-only) | [25-add-domain](evidence/25-add-domain/README.md) | 2 |
| 26 Billing, health & support (read-only) | [26-billing-health-support](evidence/26-billing-health-support/README.md) | 3 |
| 27 Bulk user creation | [27-bulk-user-creation](evidence/27-bulk-user-creation/README.md) | 3 |
| 28 Identity activity review | [28-identity-activity-review](evidence/28-identity-activity-review/README.md) | 5 |

Each folder has a short README that says what every screenshot proves.

## Status

Public as of 02-Dec-2026. Runbooks 01-08 and the read-only 09 security baseline have tested evidence with screenshots. Runbooks 10-22 are also documented with evidence (lab only); 23-26 cover admin portals, Entra Connect sync, domains and billing/health (24 tested, 23/25/26 read-only); 27 covers bulk user creation from CSV (tested) and 28 a read-only Entra audit and sign-in log review (tested).
