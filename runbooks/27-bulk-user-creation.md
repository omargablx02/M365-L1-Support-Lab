# 27 - Bulk user creation from CSV (admin center)

**Status:** Tested 2026-12-20 and 2026-12-21; 6 users created across two CSV imports, success confirmations and one licence check captured  
**Last verified:** 2026-12-21  
**Scope:** Lab tenant only

## When to use this

Several new starters need accounts at the same time (a new branch, a seasonal intake, a department move) and creating them one by one in the single-user form is too slow. This runbook covers the CSV import in the Microsoft 365 admin center: filling Microsoft's template, importing it, and confirming the accounts were created.

## Background (study)

- The admin center offers a bulk path next to the single-user form: **Users** > **Active users** > **Add multiple users**.
- The wizard expects the CSV template it offers for download. It validates the column set and the address format before it creates anything.
- Passwords can be auto-generated, and the wizard shows each generated password once, on the results page.
- A licence can be applied in the same wizard, so the accounts are usable at first sign-in.

## Lab design decisions

| Item | Value | Reason |
|------|-------|--------|
| Import method | CSV import from **Add multiple users** | One pass for several users instead of repeating the single-user form |
| Template | The sample CSV downloaded from the wizard, header unchanged | The wizard checks the columns it supplied; a shortened header is rejected |
| Username format | Full UPN including the tenant's `onmicrosoft.com` suffix | The lab has no custom verified domain, and the wizard needs a complete address |
| Password | Auto-generated, with "require change on first sign-in" | Nobody handles the password; the user sets their own at first sign-in |
| Licence | Microsoft 365 Business Basic | The licence used for every other lab user |
| Users in this test | 6, across IT, Sales, Finance and Warehouse, created as two imports of 3 | Small batches, still enough to exercise the import twice |

## Prerequisites

- A global admin or user admin account in the lab tenant.
- Enough Microsoft 365 Business Basic licences for the number of users in the file.
- The CSV template downloaded from the wizard itself. Do not start from a header of your own.
- A CSV editor that keeps commas as delimiters. If Excel is used, save as **CSV (Comma delimited)**, not as a text file with semicolons.
- A place to record the generated passwords for handover, outside this repository.

## Steps

### 1. Download the template

1. Open `admin.microsoft.com` as an admin.
2. Go to **Users** > **Active users**.
3. Choose **Add multiple users**.
4. On the first page of the wizard, download the sample CSV file it offers.

### 2. Fill the template

1. Open the sample CSV.
2. Keep the header row exactly as supplied. Do not rename, reorder, or delete any column.
3. Leave the columns that are not needed in place. An empty cell is accepted; a removed column is not.
4. Enter one user per row: display name, first name, last name, job title, department, office, and the other fields the template asks for.
5. In the **Username** column, write the complete UPN, including the tenant suffix: `<username>@<tenant>.onmicrosoft.com`.
6. Save the file as a comma-delimited CSV.

Users in this test:

| Display name | Job title | Department | Office |
|--------------|-----------|------------|--------|
| Nasser Al Harthy | Sales Executive | Sales | Head Office |
| Huda Al Riyami | Finance Assistant | Finance | Head Office |
| Yousuf Al Balushi | Warehouse Supervisor | Warehouse | Branch |
| Hassan Al Lawati | IT Support Technician | IT | Head Office |
| Noor Al Zadjali | Sales Coordinator | Sales | Head Office |
| Salim Al Maskari | Warehouse Assistant | Warehouse | Branch |

### 3. Import and set the options

1. Back in the wizard, upload the saved CSV.
2. Check that every row is parsed into the right columns and that each Username shows the full address.
3. Choose **Auto-generate password** and tick the option to require a password change on first sign-in.
4. Choose the licence: **Microsoft 365 Business Basic**.
5. Continue to the review page and submit the import.

### 4. Capture the result

1. On the results page, confirm the count: the wizard reported **You added 3 users** on each of the two runs.
2. Confirm the three accounts are listed with their passwords masked.
3. Take the evidence screenshot before closing the page.
4. Copy the generated passwords into the handover record. They are shown once and cannot be read again from the admin center.

## Troubleshooting

| Message | Cause | Fix |
|---------|-------|-----|
| "This file isn't formatted correctly. Make sure the file uses commas as delimiters between the columns and has 15 columns." | The header row was replaced with a shorter, self-made set of columns (in this session: Username, Display name, First name, Last name, Job title, Department, Office). The wizard validates against the template it supplied. | Download the template again and fill that file. Keep the header exactly as supplied, leave the columns that are not needed empty, and confirm the file was saved as comma-delimited. |
| "Email address incomplete or has invalid characters." | The header was correct, but the **Username** column held bare usernames with no domain. | Write the full UPN in every Username cell, ending in `@<tenant>.onmicrosoft.com`. |

A rejected file creates no accounts. Fix the file and upload it again; there is nothing to clean up between attempts.

## Verification

| Check | Expected result | Actual result |
|------|-----------------|---------------|
| Template used | The CSV is the wizard's own sample, header unchanged | Passed 2026-12-21 - template downloaded from the wizard and kept as supplied (15 columns) |
| CSV accepted | The wizard imports all rows without a validation error | Passed 2026-12-21 - third attempt accepted, no format or address error |
| Users created | Success confirmation reports the expected number of accounts | Passed 2026-12-21 - "You added 3 users", three accounts listed with masked passwords |
| Accounts in Active users | The three accounts are listed with the expected UPNs | Passed 2026-12-21 - account listed in Active users with the Business Basic licence (03-active-users.PNG) |
| Licence assignment | Microsoft 365 Business Basic is listed under **Licenses and apps** | Verified 2026-12-21 for one account - Microsoft 365 Business Basic ticked, 8 of 25 licences still available |
| Password behaviour | First sign-in prompts for a password change | To verify - needs a sign-in as one of the new users; not tested |
| Mail access | A new user can open Outlook on the web | To verify - not tested |

## Rollback

- Wrong users imported: go to **Users** > **Active users**, select the accounts, and choose **Delete users**. Deleting the account releases the licence.
- Wrong licence: change it per user under **Licenses and apps** before deciding whether to delete the account.
- Lost password: generated passwords cannot be read again after the results page is closed. Reset the password for that user instead.
- Nothing tenant-wide is changed by this runbook, so there is no wider rollback.

## Evidence

| Step | File |
|------|------|
| Neutral sample CSV (placeholder suffix, no real data) | [`sample-users.csv`](../evidence/27-bulk-user-creation/sample-users.csv) |
| Success confirmation, first batch of 3 | [`01-users-added-batch1.PNG`](../evidence/27-bulk-user-creation/01-users-added-batch1.PNG) |
| Success confirmation, second batch of 3 | [`02-users-added-batch2.PNG`](../evidence/27-bulk-user-creation/02-users-added-batch2.PNG) |
| User page showing the assigned licence | [`03-active-users.PNG`](../evidence/27-bulk-user-creation/03-active-users.PNG) |

Mask the tenant suffix and any real email address in all three screenshots before committing them. The tenant is written as `<tenant>.onmicrosoft.com` throughout this runbook for the same reason.

## Notes and limits

- Lab-only. Six accounts in a trial tenant, created in two imports of three, not a production onboarding process.
- 15 columns is what this wizard required on the day of the test. It is not a general rule: the number comes from Microsoft's current template and can change. The part to keep unchanged is the header the wizard supplies.
- The import created the accounts and carried the licence selected in the wizard. The licence assignment and the first-sign-in password change are listed as to verify above, not as passed.
- No group-based licensing, no distribution list membership, and no MFA registration is covered here. For a single user with group-based licensing, see [01-onboarding.md](01-onboarding.md).
- Do not claim that the new accounts signed in, that mail flow works for them, or that the CSV layout is fixed across tenants.
- The working CSV used in the session held the real tenant suffix and the real UPNs and was not committed. The copy in the evidence folder is a neutral sample.
