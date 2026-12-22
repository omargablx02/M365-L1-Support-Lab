# 26 - Billing, Health & Support (MS-100 V08, Read-only)

**Status:** Reviewed 2026-12-12; read-only evidence captured 2026-12-13  
**Last verified:** 2026-12-13  
**Scope:** Lab tenant only (read-only orientation)

## Source (study)

- Video: MS-100 V08 - "08 Microsoft365 MS 100 Billing By Khaled Rezk | Arabic" (user-provided)
- Link: https://www.youtube.com/watch?v=MkIpuvZeREg&list=PLJU57i8PATZXphXsNca5pfj8hN78kFCKO&index=8

## What the video covered (as noted)

- Microsoft 365 Admin mobile app access (signed in on mobile; limited admin views such as Exchange/Teams and user management areas).
- Cloud Shell (skipped in lab due to "No valid subscriptions found").
- Billing > Your products: subscription details (example: Microsoft 365 Business Basic, licenses used/total).
- Billing > Licenses: available/assigned licenses and users.
- Purchase services (mentioned; not found/used in this lab).
- Bills & payments: invoices / amounts due.
- Billing accounts.
- Payment methods.
- Billing notifications.
- Support: create support request, view service requests, Microsoft Surface support.
- Health > Message center: service updates/announcements.

## What was checked in the lab (read-only)

- Microsoft 365 Admin mobile app was installed and signed in on mobile (lab). Admin Center mobile view was observed (limited areas such as Exchange/Teams and users). No screenshot captured in repo.
- Opened Microsoft 365 admin center > Billing > Your products.
- Opened Microsoft 365 admin center > Billing > Licenses.
- Opened Microsoft 365 admin center > Health > Message center.
- Billing/Health/Support areas were reviewed as study notes from the video; no purchases, no billing changes, and no support ticket was submitted as part of this repo evidence.

No tenant billing settings were changed. No purchase was made. No support request was created.

## Verification

| Check | Expected result | Actual result |
|------|-----------------|---------------|
| Admin mobile app sign-in (lab) | App opens and shows admin areas available on mobile | Passed (user-reported); no screenshot captured |
| Your products page | Page opens and shows subscription/product details | Passed - page opened (screenshot captured, sensitive data blurred/cropped) |
| Licenses page | Page opens and shows available/assigned licenses | Passed - page opened (screenshot captured, sensitive data blurred/cropped) |
| Message center page | Page opens and shows service update messages | Passed - page opened (screenshot captured, sensitive data blurred/cropped) |
| Bills & payments / Billing accounts / Payment methods / Billing notifications | Pages show billing-related info/settings | Reviewed (study/read-only, no screenshots) |
| Support / View service requests | Support request flow and request tracking visible | Reviewed (study/read-only, no screenshots) |

## Evidence

| Step | File |
|------|------|
| Your products page | [`01-your-products.PNG`](../evidence/26-billing-health-support/01-your-products.PNG) |
| Licenses page | [`02-licenses.PNG`](../evidence/26-billing-health-support/02-licenses.PNG) |
| Message center page | [`03-message-center.PNG`](../evidence/26-billing-health-support/03-message-center.PNG) |

## Notes and limits

- Read-only study runbook. No billing, payment, purchase, or tenant configuration changes were made.
- Cloud Shell was not used because the lab showed "No valid subscriptions found".
- "Purchase services" was mentioned in the video but was not located/used in this lab.
- Mobile Admin app observation was user-reported; no mobile screenshot captured.
- Screenshots were cropped/blurred to remove tenant/billing/personal data.
