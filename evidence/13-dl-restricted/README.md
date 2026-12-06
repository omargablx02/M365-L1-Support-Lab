# Evidence — 13 Distribution List Sender Restriction

**Tested:** 2026-12-06  
**Runbook:** [13 — DL sender restriction](../../runbooks/13-dl-restricted.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-baseline-delivery-management.PNG`](01-baseline-delivery-management.PNG) | `lab-dl` delivery management before changes | The original setting was recorded |
| [`02-restricted-to-labuser1.PNG`](02-restricted-to-labuser1.PNG) | Only `labuser1` allowed as specified sender | The restriction was applied |
| [`03-rejected-or-ndr.PNG`](03-rejected-or-ndr.PNG) | `labuser2` blocked from sending to `lab-dl` | An unauthorized sender was rejected |
| [`04-setting-restored.PNG`](04-setting-restored.PNG) | Delivery management returned to baseline | The change was rolled back |
| [`05-delivery-after-restore.PNG`](05-delivery-after-restore.PNG) | Test message delivered after restore | The fix/success was verified |

Tenant domain cropped.
