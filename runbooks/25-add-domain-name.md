# 25 - Add Domain Name (MS-100 V07, Read-only)

**Status:** Reviewed 2026-12-12; evidence captured (read-only)  
**Last verified:** 2026-12-12  
**Scope:** Lab tenant only (read-only orientation)

## Source (study)

- Video: MS-100 V07 - "07 Microsoft365 MS 100 Add Domain Name By Khaled Rezk | Arabic" (user-provided)
- Link: https://www.youtube.com/watch?v=JRz6-60cH1c&list=PLJU57i8PATZXphXsNca5pfj8hN78kFCKO&index=7

## What the video covered (as noted)

- Reviewed tenant information: `Settings > Org settings > Organization profile > Organization information`.
- Add a custom domain flow: `Settings > Domains > Add domain`.
- Domain ownership verification using a DNS **TXT** record at the DNS provider (example: Hostinger).
  - TXT name: `@` (or provider-specific)
  - TXT value: tenant-specific value shown by the Microsoft 365 wizard (example format: `MS=xxxxxxxx`)
  - TTL: `3600` (or provider default)
- After verification, add service DNS records such as **MX** (and other records shown by the wizard, depending on selected services).

## What was checked in the lab (read-only)

- Opened Microsoft 365 admin center > `Settings > Org settings > Organization profile > Organization information`.
- Opened Microsoft 365 admin center > `Settings > Domains`.

No domain was added. No DNS records were created/changed. No tenant organization settings were changed.

## Verification

| Check | Expected result | Actual result |
|------|-----------------|---------------|
| Organization information page | Page opens and shows tenant/org profile information | Passed - page opened (screenshot captured, sensitive data blurred/cropped) |
| Domains page | Page opens and shows current tenant domains | Passed - page opened (screenshot captured, sensitive data blurred/cropped) |
| Add/verify custom domain | Not performed (no owned domain/DNS access in lab) | Not performed (by design) |


## Diagram

- [Flow diagram (SVG)](../evidence/25-add-domain/25-add-domain-name-diagram.svg)

## Evidence

| Step | File |
|------|------|
| Flow diagram (SVG) | [25-add-domain-name-diagram.svg](../evidence/25-add-domain/25-add-domain-name-diagram.svg) |
| Organization information page | [`01-org-information.PNG`](../evidence/25-add-domain/01-org-information.PNG) |
| Domains page | [`02-domains-page.PNG`](../evidence/25-add-domain/02-domains-page.PNG) |

## Notes and limits

- Read-only study runbook. No domain was added or verified in this lab.
- Domain verification/addition requires ownership and DNS access for the domain; this lab did not use a real owned domain.
- DNS values shown by Microsoft 365 (such as the TXT verification value) are tenant-specific and must be taken from the wizard at the time of setup.
- No tenant settings were changed.

