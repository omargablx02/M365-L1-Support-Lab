# Evidence — 08 User Offboarding

**Tested:** 2026-12-05  
**Runbook:** [08 — User offboarding](../../runbooks/08-offboarding.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-block-signin.PNG`](01-block-signin.PNG) | `lic3` with **Sign-in blocked** | The admin blocked sign-in |
| [`02-signin-denied.PNG`](02-signin-denied.PNG) | The locked-account message on sign-in | The block reaches the user |
| [`03-mailbox-shared.PNG`](03-mailbox-shared.PNG) | `lic3` mailbox type **Shared** | The mailbox was preserved as shared |
| [`04-license-removed.PNG`](04-license-removed.PNG) | `lic3` with **Licenses (0)** | The license was removed |
| [`05-license-count.PNG`](05-license-count.PNG) | 11 of 25 assigned | The seat returned to the pool |
| [`06-shared-access.PNG`](06-shared-access.PNG) | Adding `labuser1` with **Read and manage** on `lic3` | A delegate can open the shared mailbox |
| [`07-mail-delivered.PNG`](07-mail-delivered.PNG) | A new message inside the `lic3` shared mailbox | Mail still arrives after the license is removed |

The user was **not deleted**. Because sign-in is blocked, the shared mailbox was opened from `labuser1` with delegate access, not by signing in as `lic3`. Session revocation is an Entra ID action and was not part of this lab. Tenant domain cropped.
