# Evidence — 02 Sign-in and Password

**Tested:** 2026-12-02 and 2026-12-05  
**Runbook:** [02 — Sign-in and password troubleshooting](../../runbooks/02-sign-in-and-password.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-account-state.PNG`](01-account-state.PNG) | The user's sign-in status before the change | The account was not blocked at the start |
| [`02_block_signin.PNG`](02_block_signin.PNG) | **Block sign-in** enabled in the admin center | The admin can block the account |
| [`03-blocked-signin.PNG`](03-blocked-signin.PNG) | The message the user gets after blocking | The block reaches the user sign-in page |
| [`04-unblocked-account.PNG`](04-unblocked-account.PNG) | The account unblocked | The admin can restore access |
| [`05-signin-restored.PNG`](05-signin-restored.PNG) | Sign-in working and mail received | Access is fully restored |
| [`06-password-change-required.PNG`](06-password-change-required.PNG) | **Update your password** after the reset | The reset forced a change at next sign-in |
| [`07-signin-after-reset.PNG`](07-signin-after-reset.PNG) | Outlook after the password change | The user can sign in with the new password |

The blocked sign-in message was: "Your account has been locked. Contact your support person to unlock it, then try again."

The temporary password from the reset was never captured or written down in the repository. Tenant domain cropped.
