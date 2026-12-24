# Evidence - 24 Entra Connect Sync

**Checked:** 2026-12-13  
**Runbook:** [24 - Entra Connect sync (lab)](../../runbooks/24-entra-connect-sync.md)

| File | What it shows | What it proves |
|------|---------------|----------------|
| [`01-ad-ou-test-user.PNG`](01-ad-ou-test-user.PNG) | On-prem AD: OU `LabSync` with a test user | The OU and test user targeted for scoped sync exist |
| [`02a-ad-ds-connect.PNG`](02a-ad-ds-connect.PNG) | Entra Connect wizard: connecting the on-premises forest `bash.local` | The AD DS forest was added to the sync configuration |
| [`02b-ou-filtering.PNG`](02b-ou-filtering.PNG) | `Domain and OU filtering` with `Sync selected domains and OUs` and only `LabSync` ticked | The connector scope is limited to the lab OU |
| [`02c-optional-features.PNG`](02c-optional-features.PNG) | `Optional features` with only `Password hash synchronization` ticked | PHS was the only authentication/feature option enabled |
| [`02-sync-policy-summary.md`](02-sync-policy-summary.md) | Sanitized export of the Entra Connect sync policy | PHS only, `mS-DS-ConsistencyGuid` anchor, scope limited to `OU=LabSync` |
| [`03-sync-verified.PNG`](03-sync-verified.PNG) | Entra admin center: user `syncuser1` filtered on `On-premises sync enabled` | The AD user is present in the tenant as a synced object |
| [`05-onprem-attributes.PNG`](05-onprem-attributes.PNG) | Entra admin center: `On-premises` block for `syncuser1` - sync enabled `Yes`, last sync `Dec 13, 2026, 3:33 PM`, UPN `su1@bash.local`, domain `bash.local` | The object is synced from the on-premises directory with a real sync timestamp. The DN column is truncated in the UI; the full DN is shown in `04-connector-space.PNG` |
| [`04-connector-space.PNG`](04-connector-space.PNG) | Synchronization Service Manager: connector space for `bash.local` (5 distinguished names) | The connector imported only the expected scoped objects |

Lab domain `bash.local` is a fictional lab domain and is visible in these screenshots; it is not redacted.
## Diagram

- [24-entra-connect-sync-diagram.svg](24-entra-connect-sync-diagram.svg)

