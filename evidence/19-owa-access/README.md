# Evidence — 19 Outlook on the web (OWA) Access Toggle

**Tested:** 2026-12-07  
**Runbook:** [19 — OWA access toggle](../../runbooks/19-owa-access-toggle.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-owa-enabled-baseline.PNG`](01-owa-enabled-baseline.PNG) | `labuser2` email app settings with OWA enabled | Baseline before change |
| [`02-owa-disabled.PNG`](02-owa-disabled.PNG) | Outlook on the web disabled | The change was applied |
| [`03-owa-blocked.PNG`](03-owa-blocked.PNG) | `labuser2` OWA sign-in attempt shows generic “Something went wrong” page | Access failed after OWA was disabled (observed result) |
| [`04-owa-restored.PNG`](04-owa-restored.PNG) | Outlook on the web enabled again | Rollback completed |

Tenant domain cropped.
