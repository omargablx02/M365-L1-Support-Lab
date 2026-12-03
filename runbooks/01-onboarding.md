# 01 — User Onboarding

**Status:** Tested 2026-12-02; evidence captured  
**Last verified:** 2026-12-02  
**Scope:** Lab tenant only

## When to use this

A new starter needs an account, a license, group access, and a working sign-in.

## Inputs

- Display name
- Username
- Usage location
- Security group: `Lic-M365-BusinessStandard`
- Distribution list for the team
- License: Microsoft 365 Business Basic

## Steps

### 1. Create the user

1. Open `admin.microsoft.com`.
2. Go to **Users** → **Active users** → **Add a user**.
3. Fill in the display name, username, and usage location.
4. Do not assign a license on the first screen if group-based licensing is used.
5. Save the user.

### 2. Add the user to the licensing group

1. Go to **Teams & groups** → **Active teams & groups** → **Security groups**.
2. Open `Lic-M365-BusinessStandard`.
3. Add the new user as a member.
4. Confirm the user appears in the member list.

### 3. Add the user to the distribution list

1. Go to **Teams & groups** → **Active teams & groups** → **Distribution lists**.
2. Open the team distribution list.
3. Add the new user as a member.

### 4. Confirm the license

1. Go back to **Users** → **Active users**.
2. Open the new user.
3. Check **Licenses and apps**.
4. Confirm Microsoft 365 Business Basic is assigned through the group.

### 5. Verify sign-in

1. Open a private browser window.
2. Sign in as the new lab user.
3. If prompted, complete MFA registration with Microsoft Authenticator.
4. Confirm the user can open Outlook on the web.
5. Confirm the user can see the expected apps.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Account exists | User appears in Active users | Passed — `labuser6` created and listed in Active users (02-Dec-2026) |
| Group membership | User is in `Lic-M365-BusinessStandard` | Passed — user appears in the licensing group member list |
| License | Business Basic is assigned | Passed — Microsoft 365 Business Basic inherited through group-based licensing |
| Sign-in | User can sign in | Passed — user signed in; Microsoft Authenticator registered on first sign-in |
| Mail | User can open Outlook on the web | Passed — Outlook on the web opened with an empty inbox |

## Rollback

- Remove the user from the licensing group.
- Remove the user from the distribution list.
- Block sign-in or delete the user if the account was created by mistake.

## Evidence

| Step | File |
|------|------|
| User created | [`01-user-created.png`](../evidence/01-onboarding/01-user-created.png) |
| Added to the licensing group | [`02-group-membership.png`](../evidence/01-onboarding/02-group-membership.png) |
| Added to the distribution list | [`03-distribution-membership.png`](../evidence/01-onboarding/03-distribution-membership.png) |
| Business Basic inherited from the group | [`04-license-inherited.png`](../evidence/01-onboarding/04-license-inherited.png) |
| Outlook on the web opened | [`05-outlook-signin.png`](../evidence/01-onboarding/05-outlook-signin.png) |

These are the screenshots as captured, only renamed. Do not edit or re-crop them; replace a file only if it shows a domain or an email address.

## Notes and limits

- The new user is a standard user and cannot open the Microsoft 365 admin center. Admin tasks must be done from the admin account; this is expected behavior, not a fault.
- The tenant domain must be cropped or blurred in every screenshot.
- This is a trial tenant, not production administration.
- Do not claim Intune, Autopilot, or device management from this runbook.
