# Evidence — 03 Licenses and Group Access

**Tested:** 2026-12-03  
**Runbook:** [03 — Licenses and group access](../../runbooks/03-licenses-and-groups.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-group-members.PNG`](01-group-members.PNG) | `Lic-M365-BusinessStandard` member list | Users are members of the licensing group |
| [`02-license-inherited.PNG`](02-license-inherited.PNG) | A user's **Licenses and apps** page | Business Basic is inherited from the group |
| [`03-license-count-before.PNG`](03-license-count-before.PNG) | Assigned count: 12 of 25 | Baseline before the removal test |
| [`04-user-license-removed.PNG`](04-user-license-removed.PNG) | `lic3` with **Licenses (0)** | Removing the user from the group removes the license |
| [`05-license-count-after.PNG`](05-license-count-after.PNG) | Assigned count: 11 of 25 | The seat returned to the pool |
| [`06-license-restored.PNG`](06-license-restored.PNG) | `lic3` with Business Basic again | Re-adding the user restores the license |

App-level access after license removal was not tested separately; the check was the user's license page and the seat count. Tenant domain cropped.
