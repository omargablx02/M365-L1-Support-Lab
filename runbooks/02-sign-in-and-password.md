# 02 — Sign-in and Password Troubleshooting

**Status:** Tested in an earlier lab; evidence capture pending  
**Last verified:** 2026-11-27  
**Scope:** Lab tenant only

## When to use this

A user cannot sign in, is blocked, forgot the password, or reports an unexpected sign-in prompt.

## Triage order

1. Check **Health** → **Service Health** for an active Microsoft incident.
2. Confirm the account is not blocked.
3. Confirm the user has a license.
4. Reset the password if the account is otherwise healthy.
5. Check the available sign-in information before changing anything else.
6. Verify the fix with the user.

## Steps

### 1. Check Service Health

1. Open `admin.microsoft.com`.
2. Go to **Health** → **Service Health**.
3. Check for an active incident affecting Exchange Online or Microsoft 365 sign-in.
4. Record the incident title and time if one exists.

### 2. Check the account state

1. Go to **Users** → **Active users**.
2. Open the user.
3. Confirm the account is not blocked.
4. Confirm a license is assigned.

### 3. Reset the password

1. On the user page, select **Reset password**.
2. Let Microsoft generate a temporary password or set one according to the lab policy.
3. Require the user to change it at next sign-in if that option is available.
4. Share the temporary password through an approved channel, never in a public repo or screenshot.

### 4. Test block and unblock

1. Block sign-in for the lab user.
2. Try to sign in and confirm the block works.
3. Unblock sign-in.
4. Sign in again and confirm access is restored.

### 5. Check sign-in information

1. Open the user's sign-in activity if the tenant exposes it.
2. Look for failed attempts, unfamiliar locations, or repeated password prompts.
3. If the detailed report is not available in this license, record that limitation instead of guessing.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Service Health | No unexplained platform incident |  |
| Blocked user | Sign-in is denied |  |
| Unblocked user | Sign-in works again |  |
| Password reset | User can sign in with the new password |  |
| License | User still has the required license |  |

## Rollback

- If a password reset was not needed, ask the user to change it again.
- If the account was blocked by mistake, unblock it and confirm sign-in.
- Do not delete the account to fix a sign-in problem.

## Evidence

- Sanitized Service Health screenshot
- Sanitized block/unblock result
- Sanitized successful sign-in result

## Notes and limits

- This runbook does not configure MFA or Conditional Access.
- Detailed sign-in logs and risk reports may require a higher license; record what is actually available.
- Do not claim production identity administration from this lab.

## Observed during the lab

- During first sign-in, one lab user registered **Microsoft Authenticator** on a mobile device.
- This is user-driven MFA registration, not a tenant-wide MFA policy and not Conditional Access.
- Evidence to keep: a sanitized **Security info** page showing the method name only. Do not capture QR codes, verification codes, phone numbers, or email addresses.
