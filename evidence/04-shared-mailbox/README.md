# Evidence — 04 Shared Mailbox

**Tested:** 2026-12-03  
**Runbook:** [04 — Shared mailbox and delegation](../../runbooks/04-shared-mailbox.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-full-access.PNG`](01-full-access.PNG) | **Read and manage** permission for `labuser1` | Full access is delegated |
| [`02-send-as.PNG`](02-send-as.PNG) | **Send as** permission for `labuser1` | The user can send as the mailbox |
| [`03-send-test.PNG`](03-send-test.PNG) | Sent message to `lab-support` | A test message was sent to the mailbox |
| [`04-receive.PNG`](04-receive.PNG) | The message inside the shared mailbox | Delivery to the shared mailbox works |
| [`05-send-as-result.PNG`](05-send-as-result.PNG) | The recipient view: sender is `lab-support` | Send as shows the mailbox, not the delegate |

The shared mailbox is added in Outlook on the web with **Add shared folder or mailbox**. Tenant domain cropped.
