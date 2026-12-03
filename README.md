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
| 02 | [Sign-in and password troubleshooting](runbooks/02-sign-in-and-password.md) | Tested 2026-12-02; block/unblock + sign-in evidence; password reset not tested |
| 03 | [Licenses and group access](runbooks/03-licenses-and-groups.md) | Tested 2026-12-03; group license add/remove evidence captured |
| 04 | [Shared mailbox and delegation](runbooks/04-shared-mailbox.md) | Tested 2026-12-03; receive and Send as evidence captured |
| 05 | [Distribution list and delivery](runbooks/05-distribution-list.md) | Tested 2026-12-04; delivery to both members evidenced |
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
| Account state before blocking | [`01-account-state.PNG`](evidence/02-sign-in/01-account-state.PNG) |
| Sign-in blocked (admin) | [`02_block_signin.PNG`](evidence/02-sign-in/02_block_signin.PNG) |
| Sign-in denied (user) | [`03-blocked-signin.PNG`](evidence/02-sign-in/03-blocked-signin.PNG) |
| Unblocked (admin) | [`04-unblocked-account.PNG`](evidence/02-sign-in/04-unblocked-account.PNG) |
| Sign-in restored and mail received | [`05-signin-restored.PNG`](evidence/02-sign-in/05-signin-restored.PNG) |
| Shared mailbox — Read and manage | [`01-full-access.PNG`](evidence/04-shared-mailbox/01-full-access.PNG) |
| Shared mailbox — Send as | [`02-send-as.PNG`](evidence/04-shared-mailbox/02-send-as.PNG) |
| Shared mailbox — test message sent | [`03-send-test.PNG`](evidence/04-shared-mailbox/03-send-test.PNG) |
| Shared mailbox — test message received | [`04-receive.PNG`](evidence/04-shared-mailbox/04-receive.PNG) |
| Shared mailbox — sender is the mailbox | [`05-send-as-result.PNG`](evidence/04-shared-mailbox/05-send-as-result.PNG) |
| Licensing group — members | [`01-group-members.PNG`](evidence/03-licenses/01-group-members.PNG) |
| Licensing group — license inherited | [`02-license-inherited.PNG`](evidence/03-licenses/02-license-inherited.PNG) |
| License count before removal | [`03-license-count-before.PNG`](evidence/03-licenses/03-license-count-before.PNG) |
| License removed from the user | [`04-user-license-removed.PNG`](evidence/03-licenses/04-user-license-removed.PNG) |
| License count after removal | [`05-license-count-after.PNG`](evidence/03-licenses/05-license-count-after.PNG) |
| License restored after re-adding | [`06-license-restored.PNG`](evidence/03-licenses/06-license-restored.PNG) |
| Distribution list — members | [`01-members.PNG`](evidence/05-distribution-list/01-members.PNG) |
| Distribution list — delivery in labuser2 inbox | [`02-delivery-labuser2.PNG`](evidence/05-distribution-list/02-delivery-labuser2.PNG) |
| Distribution list — delivery in labuser1 inbox | [`03-delivery-labuser1.PNG`](evidence/05-distribution-list/03-delivery-labuser1.PNG) |

## Status

Public as of 02-Dec-2026. Runbooks 01, 02, 03, 04, 05, and 07 have tested evidence with screenshots. Runbooks 06 and 08 still need their evidence.