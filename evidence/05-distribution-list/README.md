# Evidence — 05 Distribution List

**Tested:** 2026-12-04  
**Runbook:** [05 — Distribution list and delivery](../../runbooks/05-distribution-list.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-members.PNG`](01-members.PNG) | `lab-dl` with two members | The list exists with `labuser1` and `labuser2` |
| [`02-delivery-labuser2.PNG`](02-delivery-labuser2.PNG) | The test message in `labuser2`'s inbox | The second member received the message |
| [`03-delivery-labuser1.PNG`](03-delivery-labuser1.PNG) | The test message in `labuser1`'s inbox | The first member received the message |

The list has two members on purpose, so "every member received it" can be checked with one screenshot per inbox. No non-delivery report was returned. Tenant domain cropped.
