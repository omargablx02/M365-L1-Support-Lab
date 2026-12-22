# Evidence - 27 Bulk user creation

**Tested:** 2026-12-20 and 2026-12-21  
**Runbook:** [27 - Bulk user creation from CSV](../../runbooks/27-bulk-user-creation.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-users-added-batch1.PNG`](01-users-added-batch1.PNG) | The wizard's results page, first import | The import created 3 accounts in one pass |
| [`02-users-added-batch2.PNG`](02-users-added-batch2.PNG) | The wizard's results page, second import | The same method worked a second time for 3 more accounts |
| [`03-active-users.PNG`](03-active-users.PNG) | A new user's page, Licenses and apps tab | The account exists in the tenant and carries the Microsoft 365 Business Basic licence |
| [`sample-users.csv`](sample-users.csv) | A neutral sample of the same layout | The column layout, with no real tenant data |

Tenant suffix and email addresses masked in every screenshot.

## About the CSV in this folder

`sample-users.csv` is a neutral sample. It uses `<tenant>.onmicrosoft.com` as a placeholder suffix and holds none of the accounts, UPNs, or passwords from the session. The operational file that was actually imported is not in this repository.

Generated passwords were never saved here, and they cannot be read again from the admin center once the results page is closed.
