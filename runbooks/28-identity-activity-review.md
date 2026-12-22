# 28 - Identity Activity Review (Entra audit and sign-in logs)

**Status:** Tested 2026-12-21 - audit log filter, event detail, and sign-in review; read-only
**Last verified:** 2026-12-21
**Scope:** Lab tenant only (`<tenant>.onmicrosoft.com`)

## When to use this

Someone asks who created or changed a user in the tenant, or who signed in and from where. Typical L1 questions: "Who added this account?", "Which admin made this change?", "Did anyone sign in yesterday?"

Two logs answer this, and they answer different questions:

- **Audit logs** record changes made to the tenant: users created or updated, group and role changes, licence assignments.
- **Sign-in logs** record authentication activity: who signed in, to which application, from which address, and whether it succeeded.

This runbook is read-only. It covers both logs in the Microsoft Entra admin center and how to read the fields that matter for a support answer.

## Background

| Log | Question it answers | Where | Example from this lab |
|------|---------------------|-------|-----------------------|
| Entra audit logs | Who changed what in the tenant, and when | `entra.microsoft.com` > **Audit logs** | 6 `Add user` events from two CSV imports |
| Entra sign-in logs | Who authenticated, to what, from where, with what result | `entra.microsoft.com` > **Sign-in logs** | Admin sessions across several Microsoft applications |
| Purview unified audit log | Cross-workload activity in one search (Exchange, SharePoint, Teams, Entra) | `purview.microsoft.com` > **Solutions** > **Audit** | Not usable in this tenant (see Troubleshooting) |

A change and the sign-in that caused it are two separate records. The audit event tells you what changed and which account changed it. The authentication panel of that same event tells you which session made the change. The sign-in log tells you about every authentication, including the ones that changed nothing.

**Interactive versus non-interactive sign-ins**

- **Interactive**: a person typed credentials and completed any prompt at a sign-in page. One event per real sign-in.
- **Non-interactive**: a client obtained a token without a prompt, using an existing session or refresh token. Background token refresh, mail and Teams clients, and portal calls all produce these. One user can generate many per day.

In this lab the interactive tab held 2 events in 24 hours, while the non-interactive tab held most of the volume. Do not conclude "nobody signed in" from an empty or near-empty interactive tab. Check the non-interactive tab before answering.

## Lab design decisions

| Item | Value | Reason |
|------|-------|--------|
| Log source | Entra audit and sign-in logs | Purview audit returned no usable results in this tenant |
| Audit date range | Last 24 hours | The question was about the two recent bulk imports |
| Audit filter | Activity = `Add user` | Narrow the grid to one change type before reading it |
| Sign-in date range | Last 7 days | Longest window the licence keeps (see Notes and limits) |
| Tenant naming | `<tenant>.onmicrosoft.com` | Keep the real suffix out of the repo |

## Prerequisites

- An account that can read audit and sign-in logs in the tenant. In this lab the global admin account was used.
- Access to the Microsoft Entra admin center (`entra.microsoft.com`).
- A known time window for the question, or the licence retention window if the question is open-ended.
- Screenshots taken with the tenant suffix and every UPN masked before they are committed.

## Steps

1. Write the question down before opening anything. "Who created users in the last day" and "who signed in this week" lead to different logs and different filters.

2. Try the Purview unified audit log first: `purview.microsoft.com` > **Solutions** > **Audit**. This is the single search that would cover Entra plus the workloads in one place.

3. In this tenant the Purview page showed the banner `Sorry, we're having trouble figuring out if activity is being recorded. Try refreshing the page` and returned nothing usable. Record the banner, then move to Entra. Do not enable audit recording or change tenant settings to work around it.

4. Open the Microsoft Entra admin center: `entra.microsoft.com` > **Audit logs**.

5. Set **Date range** to **Last 24 hours**, then use **Add filter** > **Activity** and select `Add user`. Read the grid columns: Date, Service, Category, Activity, Status, and the target.

6. The filter returned 6 events, all with Status `Success`, Service `Core Directory`, Category `UserManagement`, Activity `Add user`:

   | When (local) | Count | Source |
   |--------------|-------|--------|
   | 2026-12-20 22:17 | 3 | First CSV bulk import of 3 users |
   | 2026-12-21 11:42 | 3 | Second CSV bulk import of 3 users |

   The count matching the imports is the check that the filter caught the whole change set and nothing else.

7. Open one event and read the **Target(s)** panel. It shows Type `User`, an Object Id, and the User Principal Name of the account that was created. The Object Id is the stable identifier to quote in a ticket; the UPN is the readable one and must be masked in screenshots.

8. In the same event, read the **Modified Properties** panel. It lists what the operation set on the object: `GivenName`, `JobTitle`, `MailNickname`, `Surname`, `UsageLocation` (`EG`), `UserPrincipalName`, `UserType` (`Member`), `PhysicalDeliveryOfficeName` (`Branch`), plus an `Included Updates` list. This is the fastest way to answer "what exactly did the import change?" without opening the user object.

9. Open the **Authentication** panel of the same event. It shows the session behind the change: Display Name `Microsoft Office 365 Portal`, Object Id, Tenant Id, Session Id, Device Id, Unique Token Identifier, Issued at `2026-12-21T09:30:50Z`, IP address `2603:1020:206:1000::10`, the User Principal Name of the admin, and User-Agent `O365AdminPortal`.

10. Read that panel in UTC and convert before matching it to the grid. `09:30:50Z` is 11:30:50 local (UTC+2), roughly 11 minutes before the 11:42 local batch. The grid shows local time, the panel shows UTC, so an unconverted comparison looks like a mismatch.

11. Open **Sign-in logs** in the same portal. Set **Date range** to **Last 7 days**.

12. Review **User sign-ins (interactive)** first, then **User sign-ins (non-interactive)**. The 7-day view returned many events across more than one user, all with Status `Success`, all from the same client IP, across these applications: Microsoft App Access Panel, Microsoft Graph, My Signins, Microsoft password, Azure Portal, Microsoft 365 Security and Compliance, M365 Admin Services.

13. Read a sign-in row for the four fields a support answer needs: the user, the application, the IP address, and the status. The IP is what ties a set of events to one location or one network.

14. Correlate. An audit event at 11:42 local with an admin UPN and an O365AdminPortal user agent should line up with interactive sign-ins from the same IP in the same window. If they do not, the change came from somewhere else and the question is no longer routine.

15. Record the result in the verification table below, then mask the tenant suffix in every screenshot before committing it.

## Troubleshooting

- **Purview audit returns nothing usable.** In this tenant the Audit page showed the recording-status banner and no results, so Entra audit logs were used instead. Why Purview was unavailable was not established, and this runbook does not claim a cause. Try a refresh once, then fall back to Entra and note the banner in the evidence. Runbook [20](20-audit-log-status.md) covers the same banner as a readiness check.
- **The audit grid is empty.** Check the date range and the filter before assuming nothing happened. A filter on Activity plus a short range is easy to set wrong. Widen to Last 7 days with no activity filter and re-check.
- **Times do not line up.** The grid is local time and the event panels show UTC. Convert before comparing.
- **The events you want are gone.** Sign-in logs are kept for the licence window only (7 days here). If the question is older than that, the sign-in evidence no longer exists and the answer has to be built from audit logs alone.

## Verification

| Check | Expected result | Actual result |
|-------|-----------------|---------------|
| Purview unified audit log usable | Audit search returns events | Failed - recording-status banner shown, no usable results; Entra audit logs used instead |
| Audit log search with Activity = `Add user`, Last 24 hours | User-creation events listed | Passed 2026-12-21 - 6 events, all Status `Success`, Service `Core Directory`, Category `UserManagement` |
| Event count matches the change that was made | 6 events = 2 CSV imports of 3 users | Passed - 3 events at 2026-12-20 22:17 local, 3 at 2026-12-21 11:42 local |
| Event detail identifies the target | Target(s) shows Type `User`, Object Id, and the account UPN | Passed - all three fields present on the opened event |
| Event detail shows what changed | Modified Properties lists the attributes set by the import | Passed - `GivenName`, `JobTitle`, `MailNickname`, `Surname`, `UsageLocation` (`EG`), `UserPrincipalName`, `UserType` (`Member`), `PhysicalDeliveryOfficeName` (`Branch`), plus `Included Updates` |
| Change can be tied to an admin session | Authentication panel shows admin identity, session, IP, and client | Passed - `Microsoft Office 365 Portal`, Session Id, Issued at `2026-12-21T09:30:50Z`, IP `2603:1020:206:1000::10`, User-Agent `O365AdminPortal` |
| Sign-in activity visible for Last 7 days | Sign-in events listed across users and applications | Passed - many events, more than one user, all `Success`, client IP captured, 7 applications |
| Interactive and non-interactive tabs both reviewed | Both tabs read, not just the default one | Passed - interactive showed 2 events in 24 hours; non-interactive held the volume |
| Failed sign-in visible and filterable | A failed sign-in row can be found and read | Not tested - no failed sign-in occurred during this session |

## Rollback

- No changes were made. Both logs are read-only views, and nothing in this runbook alters tenant configuration.
- If a future run enables audit recording or changes log retention to get around a blocker, that is a tenant setting change: record it and revert it with the tenant owner's approval.

## Evidence

| Step | File |
|------|------|
| Audit logs, unfiltered | [`01-audit-log-all-events.PNG`](../evidence/28-identity-activity-review/01-audit-log-all-events.PNG) |
| Audit logs filtered to Activity = `Add user` - the 6 creation events | [`02-audit-add-user-filtered.PNG`](../evidence/28-identity-activity-review/02-audit-add-user-filtered.PNG) |
| Event detail, Target(s) tab - which account was created | [`03-audit-target.PNG`](../evidence/28-identity-activity-review/03-audit-target.PNG) |
| Event detail, Modified Properties tab - the attributes set | [`04-audit-modified-properties.PNG`](../evidence/28-identity-activity-review/04-audit-modified-properties.PNG) |
| Sign-in logs, Last 7 days, across users and applications | [`05-signin-events.PNG`](../evidence/28-identity-activity-review/05-signin-events.PNG) |
| Purview recording-status banner (already captured) | [`01-audit-recording-status.PNG`](../evidence/20-audit-log/01-audit-recording-status.PNG) |

The tenant suffix must be masked in every image in this folder. Demo user names are left visible on purpose: they are fictional accounts created for this lab. The tenant is written as `<tenant>.onmicrosoft.com` everywhere in the repo.

## Notes and limits

- Read-only runbook. No tenant setting, user object, or audit configuration was changed.
- The Purview unified audit log was not usable in this tenant during the session. The cause was not established, so this runbook does not attribute one.
- Failed sign-ins were not tested. No failed sign-in occurred, so nothing here shows that a failure is filtered, labelled, or read correctly. Do not claim failed-sign-in coverage from this runbook.
- Sign-in log retention on this tenant's licence is 7 days. That is the practical limit: a sign-in question older than a week cannot be answered from the portal. Audit log retention is longer but was not measured here, so export anything that has to survive.
- Only the two user sign-in tabs were reviewed. Service principal sign-ins and managed identity sign-ins were not, so this is not a review of application or workload authentication.
- The audit review covered one activity (`Add user`). Other change types (update, delete, group and role changes) were not exercised.
- The two IP addresses in the steps are the lab admin's own from these sessions. Blur them as well if you prefer not to publish them.
- Do not claim: compromise investigation, identity governance or access review, Conditional Access or MFA analysis, or a complete audit of tenant activity. This runbook shows how to read two logs and answer a specific question from them.
