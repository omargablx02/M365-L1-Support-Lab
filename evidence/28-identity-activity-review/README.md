# Evidence - 28 Identity activity review

**Tested:** 2026-12-21
**Runbook:** [28 - Identity activity review](../../runbooks/28-identity-activity-review.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-audit-log-all-events.PNG`](01-audit-log-all-events.PNG) | Entra Audit logs, unfiltered | The tenant records audit activity and shows mixed change types |
| [`02-audit-add-user-filtered.PNG`](02-audit-add-user-filtered.PNG) | Same view, Date range Last 7 days, filtered to Activity `Add user` | The filter returned 6 `Add user` events, all Status Success, Service Core Directory, Category UserManagement |
| [`03-audit-target.PNG`](03-audit-target.PNG) | Target(s) tab of one event | The event identifies the created account: Type User, Object Id, User Principal Name |
| [`04-audit-modified-properties.PNG`](04-audit-modified-properties.PNG) | Modified Properties tab of the same event | The attributes the import set: GivenName, Surname, JobTitle, MailNickname, UsageLocation, UserType, office |
| [`05-signin-events.PNG`](05-signin-events.PNG) | Sign-in logs, Date range Last 7 days | Sign-in activity is readable across users and applications |

The tenant suffix is masked in every image. Demo user names are left visible on purpose: they are fictional accounts created for this lab.
