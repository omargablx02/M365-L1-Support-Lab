# Security Baseline Audit

**Status:** In progress  
**Scope:** Read-only review of the lab tenant  
**Last reviewed:** 2026-11-27

## Goal

Record the tenant's visible security posture without changing production-like settings, and separate what the trial license actually provides from what would require another license.

## Checks

### 1. Microsoft Secure Score

- Open the Microsoft 365 admin center.
- Go to **Security** or the Secure Score page if it is available.
- Record the current score and the top three recommendations.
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

- Check the available sign-in logs.
- Record failed sign-ins and any unusual location.
- Note whether detailed risk reports require a higher license.
- Do not guess at a cause without log evidence.

### 5. License and feature inventory

- List the active subscriptions.
- Record which security features are exposed in the admin center.
- Mark unavailable features as "not included in this lab license" rather than "not configured."

## Findings template

| Area | Finding | Evidence | License limitation | Next step |
|------|---------|----------|--------------------|-----------|
| Secure Score |  |  |  |  |
| Admin roles |  |  |  |  |
| MFA registration |  |  |  |  |
| Sign-in activity |  |  |  |  |
| License inventory |  |  |  |  |

## Rules

- Read-only unless a separate lab change is planned.
- No production or customer data.
- No screenshots of billing, payment, or license keys.
- No claim that a security feature is implemented when it was only reviewed.
- No claim of Conditional Access, Intune, Defender, or Sentinel administration from this lab.
