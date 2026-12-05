# Security Baseline Audit

**Status:** Reviewed 2026-12-05; read-only evidence captured  
**Scope:** Read-only review of the lab tenant  
**Last reviewed:** 2026-12-05

## Goal

Record the tenant's visible security posture without changing production-like settings, and separate what the trial license actually provides from what would require another license.

## What was reviewed

- Microsoft Secure Score and the top recommended actions.
- Global Administrator role assignments.
- Interactive sign-in activity.
- License and feature inventory.
- MFA registration at user level (observed during onboarding; no tenant-wide enforcement).

## Checks

### 1. Microsoft Secure Score

- Open Microsoft Defender → **Secure Score**.
- Record the overall score and the category breakdown.
- Open **Recommended actions** and record the top items.
- Note which recommendations are available in this license and which are not.
- Do not apply a recommendation without a separate test and a rollback plan.

### 2. Admin roles

- Review the users with administrative roles.
- Confirm that every admin account is a lab account.
- Record whether any admin account is also a daily-use mailbox.
- Do not remove the last global admin.

### 3. MFA registration

- Check whether the tenant exposes an MFA registration report.
- Record how many lab users have registered a method.
- Do not enforce MFA until a break-glass path and a rollback plan exist.

### 4. Sign-in activity

- Open the interactive sign-in logs.
- Record failed, interrupted, and successful sign-ins with their timestamps.
- Note whether risk detections require a higher license.
- Do not guess at a cause without log evidence.

### 5. License and feature inventory

- List the active subscriptions.
- Record which security features are exposed in the admin center.
- Mark unavailable features as "not included in this lab license" rather than "not configured."

## Findings

| Area | Finding | Evidence | License limitation | Next step |
|------|---------|----------|--------------------|-----------|
| Secure Score | Overall **46.44%**; Identity 86.89%, Data 0%. The top recommendations are impersonation and phishing protection actions in Exchange Online Protection, each worth about 3% or less and all still open. | [`01-secure-score.PNG`](../evidence/09-security-baseline/01-secure-score.PNG), [`02-top-actions.PNG`](../evidence/09-security-baseline/02-top-actions.PNG) | Business Basic exposes these actions, but some related controls need Defender for Office 365 P1/P2 | Pick one action at a time, test it, and keep a rollback path. Do not claim implementation from a review. |
| Admin roles | One **Global Administrator** assignment, on the lab admin account. All accounts are lab accounts. | [`03-admin-roles.PNG`](../evidence/09-security-baseline/03-admin-roles.PNG) | Not applicable | Keep at least two admins available and avoid assigning Global Administrator to a daily-use mailbox. |
| MFA registration | One lab user registered **Microsoft Authenticator** during first sign-in. This is user-level registration, not a tenant-wide policy. | Observed during onboarding (runbook 01); no separate report screenshot | Tenant-wide MFA enforcement through Conditional Access needs Entra ID P1/P2 | Keep it as user registration and do not claim enforcement. |
| Sign-in activity | Interactive logs are available. On 04-Dec there were two failed Outlook Web sign-ins for `lic3` (expected, because sign-in was blocked) and one interrupted sign-in for `labuser4`. Lab users otherwise show successful Outlook Web sign-ins. | [`04-sign-in-activity.PNG`](../evidence/09-security-baseline/04-sign-in-activity.PNG) | Risk detections and Identity Protection reports need Entra ID P2 | Follow up only with log evidence; do not guess at a cause. |
| License inventory | Microsoft 365 Business Basic trial, **25 seats**, 11 assigned at review time. No Entra ID P1/P2 add-on was used in this lab. | [`05-license-count.PNG`](../evidence/08-offboarding/05-license-count.PNG) (runbook 08) | Business Basic only | Export the evidence before the trial ends; do not claim features from a higher license. |

## Rules

- Read-only unless a separate lab change is planned.
- No production or customer data.
- No screenshots of billing, payment, or license keys.
- No IP addresses in published screenshots.
- No claim that a security feature is implemented when it was only reviewed.
- No claim of Conditional Access, Intune, Defender, or Sentinel administration from this lab.
