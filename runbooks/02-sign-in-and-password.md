# 02 — Sign-in and Password Troubleshooting

**Status:** Tested 2026-12-02; evidence captured  
**Last verified:** 2026-12-02  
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
| Service Health | No unexplained platform incident | Passed — no active incident; advisories only (see runbook 07) |
| Blocked user | Sign-in is denied | Passed — sign-in showed "Your account has been locked. Contact your support person to unlock it, then try again." |
| Unblocked user | Sign-in works again | Passed — account unblocked, then signed in and received mail |
| Password reset | User can sign in with the new password | Not tested in this pass |
| License | User still has the required license | Passed — Microsoft 365 Business Basic inherited through the licensing group |

## Rollback

- If a password reset was not needed, ask the user to change it again.
- If the account was blocked by mistake, unblock it and confirm sign-in.
- Do not delete the account to fix a sign-in problem.

## Evidence

| Step | File |
|------|------|
| Account not blocked, license present | [`01-account-state.PNG`](../evidence/02-sign-in/01-account-state.PNG) |
| Admin view: sign-in blocked | [`02_block_signin.PNG`](../evidence/02-sign-in/02_block_signin.PNG) |
| User sign-in denied | [`03-blocked-signin.PNG`](../evidence/02-sign-in/03-blocked-signin.PNG) |
| Admin view after unblock | [`04-unblocked-account.PNG`](../evidence/02-sign-in/04-unblocked-account.PNG) |
| Sign-in restored and mail received | [`05-signin-restored.PNG`](../evidence/02-sign-in/05-signin-restored.PNG) |

## Notes and limits

- This runbook does not configure MFA or Conditional Access.
- Detailed sign-in logs and risk reports may require a higher license; record what is actually available.
- Do not claim production identity administration from this lab.

## Observed during the lab

- After **Block sign-in**, the account page shows a **Sign-in blocked** label and the button changes to **Unblock sign-in**.
- The blocked user sees: *"Your account has been locked. Contact your support person to unlock it, then try again."*
- The unblock confirmation says changes may take up to 15 minutes to apply; in this lab the user could sign in again shortly after.
- Blocking does not stop mail delivery to the mailbox and does not delete data.
- During first sign-in, one lab user registered **Microsoft Authenticator** on a mobile device.
- This is user-driven MFA registration, not a tenant-wide MFA policy and not Conditional Access.
- Evidence to keep: a sanitized **Security info** page showing the method name only. Do not capture QR codes, verification codes, phone numbers, or email addresses.
