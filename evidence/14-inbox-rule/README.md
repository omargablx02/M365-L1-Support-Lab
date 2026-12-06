# Evidence — 14 Missing Mail Caused by Inbox Rule

**Tested:** 2026-12-06  
**Runbook:** [14 — Missing mail caused by inbox rule](../../runbooks/14-inbox-rule-missing-mail.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-rule-created.PNG`](01-rule-created.PNG) | Outlook rule: subject includes `RULETEST` → move to Junk Email | The cause was configured |
| [`02-message-moved-to-junk.PNG`](02-message-moved-to-junk.PNG) | Test message in Junk Email | The symptom was reproduced (mail "missing" from Inbox) |
| [`03-rule-removed.PNG`](03-rule-removed.PNG) | Rule removed/disabled | The cause was fixed |
| [`04-delivered-to-inbox-after-fix.PNG`](04-delivered-to-inbox-after-fix.PNG) | Test message delivered to Inbox after fix | Success after remediation |

Tenant domain cropped.
