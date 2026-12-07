# 17 — SharePoint Basics (Team Site, Library, File)

**Status:** Tested 2026-12-07; evidence captured  
**Last verified:** 2026-12-07  
**Scope:** Lab tenant only

## When to use this

A user needs help confirming a Teams-connected SharePoint site, creating a folder in a document library, or saving a file in SharePoint.

## What was tested

- Opened the SharePoint site connected to the `Lab-Operations` team.
- Created a folder named `Lab-Docs` in the site document library.
- Created a Word document named `Lab-SharePoint-Test` inside the folder.

## Triage order

1. Confirm which site/library the user means (team site vs communication site).
2. Confirm the user has permission to access/create content.
3. Check the correct site and document library (usually **Documents**).
4. Create/test the folder or file.
5. Verify the item appears in the expected location.

## Steps

### 1. Confirm the team site

1. Open SharePoint Admin Center: `https://admin.microsoft.com/sharepoint`.
2. Go to **Sites** → **Active sites**.
3. Open the `Lab-Operations` site (Teams-connected site).

### 2. Create a folder

1. Open the site.
2. Go to **Documents**.
3. Create a new folder: `Lab-Docs`.

### 3. Create a file

1. Open `Lab-Docs`.
2. Create a new Word document: `Lab-SharePoint-Test`.
3. Confirm the file appears in the folder.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Team site found | `Lab-Operations` SharePoint site is available | Passed — team site opened |
| Folder created | `Lab-Docs` folder exists in Documents | Passed — folder created |
| File created | Word file exists inside `Lab-Docs` | Passed — `Lab-SharePoint-Test` created |

## Rollback / cleanup

- Delete the test file/folder if not needed.
- Do not delete the team site unless the whole lab team is being removed.

## Evidence

| Step | File |
|------|------|
| Team site details | [`01-team-site.PNG`](../evidence/17-sharepoint-basics/01-team-site.PNG) |
| Folder in Documents library | [`02-document-library-folder.PNG`](../evidence/17-sharepoint-basics/02-document-library-folder.PNG) |
| File inside folder | [`03-file-in-folder.PNG`](../evidence/17-sharepoint-basics/03-file-in-folder.PNG) |

## Notes and limits

- This is a basic SharePoint document-library test on a Teams-connected site.
- No site permissions model changes, sharing policies, retention, external sharing, or library advanced settings were configured or claimed.
- The Word file name/content is lab-only test data.
