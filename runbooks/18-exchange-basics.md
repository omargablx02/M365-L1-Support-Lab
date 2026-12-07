# 18 — Exchange Basics (Mailbox Overview, Delegation, Email Apps)

**Status:** Tested 2026-12-07; evidence captured  
**Last verified:** 2026-12-07  
**Scope:** Lab tenant only

## When to use this

A support engineer needs to locate a user mailbox in Exchange Admin Center, check delegation permissions, or review mailbox email app settings.

## What was tested

- Opened `labuser1` mailbox in Exchange Admin Center (Overview).
- Reviewed mailbox delegation permissions (Send as / Send on behalf / Full access).
- Opened **Manage email apps settings** for the mailbox.

## Triage order

1. Confirm the affected mailbox/user.
2. Check mailbox status/overview in Exchange Admin Center.
3. If the issue is access/delegation, review Send as / Send on behalf / Full Access.
4. If the issue is client access, review email app settings (OWA/Outlook mobile/desktop protocols as applicable).
5. Make only the approved change, then verify.

## Steps

### 1. Mailbox overview

1. Open Exchange Admin Center: `https://admin.exchange.microsoft.com`.
2. Go to **Recipients** → **Mailboxes**.
3. Open `labuser1` and review the Overview page.

### 2. Delegation

1. Open the **Delegation** tab for `labuser1`.
2. Review Send as / Send on behalf / Full access sections.

### 3. Email app settings

1. From mailbox settings, open **Manage email apps settings**.
2. Review the available app access toggles.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Mailbox found | `labuser1` mailbox opens in EAC | Passed — mailbox overview opened |
| Delegation visible | Delegation permissions are visible | Passed — delegation tab reviewed |
| Email apps visible | Email app settings are visible | Passed — email apps settings opened |

## Rollback / cleanup

- No settings were changed in this runbook.
- If a future change is made, revert to the previously captured setting and recheck access.

## Evidence

| Step | File |
|------|------|
| Mailbox overview | [`01-mailbox-overview.PNG`](../evidence/18-exchange-basics/01-mailbox-overview.PNG) |
| Delegation permissions | [`02-mailbox-delegation.PNG`](../evidence/18-exchange-basics/02-mailbox-delegation.PNG) |
| Email apps settings | [`03-email-apps.PNG`](../evidence/18-exchange-basics/03-email-apps.PNG) |

## Notes and limits

- This is a basic Exchange admin-center navigation/visibility check (read-only).
- No mailbox permissions, mail flow, or email app settings were changed.
- This does not claim advanced Exchange administration (transport rules, connectors, role administration, or migrations).
