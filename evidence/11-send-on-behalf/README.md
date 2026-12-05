# Evidence — 11 Send on Behalf

**Tested:** 2026-12-05  
**Runbook:** [11 — Send on behalf](../../runbooks/11-send-on-behalf.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-delegation.PNG`](01-delegation.PNG) | `Labsupport` mailbox permissions with **Send on behalf** granted | The delegate permission was configured |
| [`02-received.PNG`](02-received.PNG) | A received message that still appeared as `lab-support` only | An early retest was ambiguous after Send as was removed |
| [`03-received-on-behalf-only.PNG`](03-received-on-behalf-only.PNG) | A received message showing **`labuser1 on behalf of lab-support`** | Send on behalf works when the message is sent with that permission |

Tenant domain cropped.
