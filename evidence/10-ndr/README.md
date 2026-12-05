# Evidence — 10 NDR / Undeliverable Mail

**Tested:** 2026-12-05  
**Runbook:** [10 — NDR / undeliverable mail](../../runbooks/10-ndr.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-ndr-message.PNG`](01-ndr-message.PNG) | An NDR returned to `labuser1` for a test message to a non-existent address | The sender receives a bounce, and the NDR identifies the recipient as not found |

The test used a non-existent mailbox name. Tenant domain and email addresses were cropped before publishing.
