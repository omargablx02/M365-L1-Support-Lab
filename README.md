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

- 5 lab users in a trial tenant
- Security group and group-based licensing
- Shared mailbox with delegated access
- Distribution list and delivery test
- Service Health checks
- Read-only security baseline review
- One lab user registered Microsoft Authenticator during first sign-in (user registration, not tenant-wide enforcement)

## Runbooks

| # | Runbook | Status |
|---|---------|--------|
| 01 | [User onboarding](runbooks/01-onboarding.md) | Tested 2026-12-02; evidence captured |
| 02 | [Sign-in and password troubleshooting](runbooks/02-sign-in-and-password.md) | Tested in an earlier lab; evidence capture pending |
| 03 | [Licenses and group access](runbooks/03-licenses-and-groups.md) | Tested in an earlier lab |
| 04 | [Shared mailbox and delegation](runbooks/04-shared-mailbox.md) | Permissions tested; send/receive test pending |
| 05 | [Distribution list and delivery](runbooks/05-distribution-list.md) | Send test completed 27-Nov-2026 |
| 06 | [Mail flow and message trace](runbooks/06-mail-flow.md) | Planned |
| 07 | [Service Health triage](runbooks/07-service-health.md) | Tested 2026-12-02 against a real advisory; evidence captured |
| 08 | [User offboarding](runbooks/08-offboarding.md) | Planned |
| 09 | [Security baseline audit](security/baseline-audit.md) | In progress |

## What this is not

- Not production Microsoft 365 administration
- Not an MFA or Conditional Access implementation claim
- Not a ticketing system or ITIL claim
- Not evidence of firewall, VPN, or endpoint security administration

## Evidence rules

- Screenshots are cropped or blurred to remove the tenant domain, email addresses, and any personal data.
- No credentials, recovery codes, billing pages, or license keys are committed.
- Each runbook has a verification section; a screenshot of a menu is not proof that the task worked.

## Evidence

| Step | Screenshot |
|------|------------|
| User created | [`01-create.png`](evidence/01-create.png) |
| Licensing group membership | [`02-group.png`](evidence/02-group.png) |
| Distribution list membership | [`03-distribution.png`](evidence/03-distribution.png) |
| Business Basic inherited from the group | [`04-license.png`](evidence/04-license.png) |
| Outlook on the web opened | [`05-signin.png`](evidence/05-signin.png) |
| Service Health — all services | [`01-service-health.PNG`](evidence/07-service-health/01-service-health.PNG) |
| Service Health — advisory MO1557494 | [`02-service-health-advisory.PNG`](evidence/07-service-health/02-service-health-advisory.PNG) |

## Status

Public as of 02-Dec-2026. Runbook 01 has tested evidence: five screenshots covering account creation, licensing group, distribution list, inherited license, and a working Outlook session. Runbooks 02–08 still need their evidence.