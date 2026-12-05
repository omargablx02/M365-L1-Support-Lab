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

The user was **not deleted**. Session revocation is an Entra ID action and was not part of this lab. Tenant domain cropped.
