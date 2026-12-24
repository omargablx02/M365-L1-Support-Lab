# Evidence — 06 Mail Flow and Message Trace

**Tested:** 2026-12-05  
**Runbook:** [06 — Mail flow and message trace](../../runbooks/06-mail-flow.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-message-trace.PNG`](01-message-trace.PNG) | Message trace result for `labuser1` → `lab-dl` | The trace found the message; status **Expanded** |
| [`02-forwarding.PNG`](02-forwarding.PNG) | `labuser2` **Mail** tab | Email forwarding is **None** |
| [`03-retest-delivered.PNG`](03-retest-delivered.PNG) | The retest message in `labuser2`'s inbox | A new message is delivered normally |

**Expanded** is the expected status when a message is sent to a distribution list: Exchange expanded the list to its members. Per-member delivery is shown in [05-distribution-list](../05-distribution-list/README.md).

Tenant domain cropped; no credentials.
## Diagram

- [06-mail-flow-diagram.svg](06-mail-flow-diagram.svg)

