# 22 — SharePoint File Delete and Restore (Recycle Bin)

**Status:** Tested 2026-12-07; evidence captured  
**Last verified:** 2026-12-07  
**Scope:** Lab tenant only

## When to use this

A user reports that a file in SharePoint was deleted by mistake and needs to be restored.

## What was tested

- Deleted `Lab-SharePoint-Test.docx` from `Lab-Docs` in the `Lab-Operations` SharePoint site.
- Confirmed the file appeared in the site Recycle bin.
- Restored the file from the Recycle bin and confirmed it returned to `Lab-Docs`.

## Triage order

1. Confirm the site, library/folder, file name, and who deleted it (if known).
2. Check the folder/library to confirm the file is missing.
3. Check the site **Recycle bin** (and second-stage recycle bin if needed / available).
4. Restore the file.
5. Confirm the file is back in the original location and the user can open it.

## Steps

### 1. Confirm deletion

1. Open the SharePoint site and library/folder.
2. Confirm the file is no longer present.

### 2. Find the file in Recycle bin

1. Open **Recycle bin** from the site navigation.
2. Locate the deleted file.

### 3. Restore

1. Select the file.
2. Click **Restore**.
3. Return to the original folder and confirm the file is back.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| File deleted | File no longer visible in `Lab-Docs` | Passed — file missing after deletion |
| File in Recycle bin | Deleted file appears in site Recycle bin | Passed — `Lab-SharePoint-Test.docx` visible in Recycle bin |
| Restore | File returns to original location | Passed — file restored to `Lab-Docs` |

## Rollback / cleanup

- If the file was restored by mistake, delete it again only with confirmation.
- Keep test/lab files separate from real user data.


## Diagram

- [Flow diagram (SVG)](../evidence/22-sharepoint-recycle-bin/22-sharepoint-recycle-bin-diagram.svg)

## Evidence

| Step | File |
|------|------|
| Flow diagram (SVG) | [22-sharepoint-recycle-bin-diagram.svg](../evidence/22-sharepoint-recycle-bin/22-sharepoint-recycle-bin-diagram.svg) |
| File deleted from folder | [`01-file-deleted.PNG`](../evidence/22-sharepoint-recycle-bin/01-file-deleted.PNG) |
| File visible in Recycle bin | [`02-file-in-recycle-bin.PNG`](../evidence/22-sharepoint-recycle-bin/02-file-in-recycle-bin.PNG) |
| File restored to folder | [`03-file-restored.PNG`](../evidence/22-sharepoint-recycle-bin/03-file-restored.PNG) |

## Notes and limits

- This was a basic site Recycle bin restore test in a Teams-connected SharePoint site.
- No second-stage recycle bin, retention policy, eDiscovery hold, or admin-level SharePoint restore was tested or claimed.
- Restore behavior and retention can vary by tenant policy. 

