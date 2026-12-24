# Evidence

One folder per runbook. Each folder has a short README that says what every screenshot shows and what it proves.

| Runbook | Folder | Screenshots |
|---------|--------|-------------|
| 01 Onboarding | [01-onboarding](01-onboarding/README.md) | 5 |
| 02 Sign-in and password | [02-sign-in](02-sign-in/README.md) | 7 |
| 03 Licenses and group access | [03-licenses](03-licenses/README.md) | 6 |
| 04 Shared mailbox | [04-shared-mailbox](04-shared-mailbox/README.md) | 5 |
| 05 Distribution list | [05-distribution-list](05-distribution-list/README.md) | 3 |
| 06 Mail flow | [06-mail-flow](06-mail-flow/README.md) | 3 |
| 07 Service Health | [07-service-health](07-service-health/README.md) | 2 |
| 08 User offboarding | [08-offboarding](08-offboarding/README.md) | 7 |
| 09 Security baseline | [09-security-baseline](09-security-baseline/README.md) | 4 |
| 10 NDR / undeliverable mail | [10-ndr](10-ndr/README.md) | 1 |
| 11 Send on behalf | [11-send-on-behalf](11-send-on-behalf/README.md) | 3 |
| 12 Sign-in incident | [12-signin-incident](12-signin-incident/README.md) | 1 |
| 13 DL sender restriction | [13-dl-restricted](13-dl-restricted/README.md) | 5 |
| 14 Inbox rule / missing mail | [14-inbox-rule](14-inbox-rule/README.md) | 4 |
| 15 Auto-reply / OOF | [15-auto-reply](15-auto-reply/README.md) | 3 |
| 16 Teams basics | [16-teams-basics](16-teams-basics/README.md) | 2 |
| 17 SharePoint basics | [17-sharepoint-basics](17-sharepoint-basics/README.md) | 3 |
| 18 Exchange basics | [18-exchange-basics](18-exchange-basics/README.md) | 3 |
| 19 OWA access toggle | [19-owa-access](19-owa-access/README.md) | 4 |
| 20 Audit log status check | [20-audit-log](20-audit-log/README.md) | 1 |
| 21 Calendar sharing | [21-calendar-sharing](21-calendar-sharing/README.md) | 2 |
| 22 SharePoint recycle bin restore | [22-sharepoint-recycle-bin](22-sharepoint-recycle-bin/README.md) | 3 |
| 23 Admin portals & identity map | [23-admin-portals-identity](23-admin-portals-identity/README.md) | 6 |
| 24 Entra Connect sync (lab) | [24-entra-connect-sync](24-entra-connect-sync/README.md) | 7 |
| 25 Add domain name (read-only) | [25-add-domain](25-add-domain/README.md) | 2 |
| 26 Billing, health & support (read-only) | [26-billing-health-support](26-billing-health-support/README.md) | 3 |
| 27 Bulk user creation | [27-bulk-user-creation](27-bulk-user-creation/README.md) | 3 |
| 28 Identity activity review | [28-identity-activity-review](28-identity-activity-review/README.md) | 5 |

## Naming

```text
NN-<short-name>.png

01-members.PNG
02-delivery-labuser2.PNG
```

Numbers run in capture order inside the folder. The folder name already identifies the runbook, so the numbers do not need to match the runbook step numbers.

## Before uploading

- Crop or blur the tenant domain.
- Remove email addresses or replace them with `labuser1`.
- Remove browser tabs, bookmarks, and profile names.
- Remove billing, payment, and license key pages.
- Check the image at full size, not just the thumbnail.
- Do not crop or edit a screenshot after it is committed; replace it only if it exposes a domain or an address.

## What not to upload

- Passwords, recovery codes, or access tokens
- Real customer data
- Production tenant screenshots
- Raw exports that contain domains or personal data
