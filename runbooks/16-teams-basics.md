# 16 — Teams Basics (Team, Members, Channel Message)

**Status:** Tested 2026-12-07; evidence captured  
**Last verified:** 2026-12-07  
**Scope:** Lab tenant only

## When to use this

A user needs a new Teams team, members added, or confirmation that a team/channel is ready for collaboration.

## What was tested

- Created a private team named `Lab-Operations` in Teams (web).
- Added `labuser1` and `labuser2` as team members.
- Posted a test message in the **General** channel.

## Triage order

1. Confirm the request (team name, owner, privacy, members).
2. Confirm the requester is allowed to request/create the team (lab: admin-created).
3. Create the team with the correct privacy setting.
4. Add members/owners as requested.
5. Verify members can see the team and post in the expected channel.

## Steps

### 1. Create the team

1. Sign in to Teams web as admin.
2. **Teams** → **Join or create a team** → **Create team**.
3. Choose **From scratch** → **Private**.
4. Name: `Lab-Operations`.
5. Description: `Lab team for Microsoft 365 support practice` (optional).
6. First channel: `General`.

### 2. Add members

1. Add `labuser1` and `labuser2` as **Members**.
2. Open team **Manage team** / **Members**.
3. Confirm the members appear.

### 3. Post a test message

1. Open `Lab-Operations` → **General**.
2. Post a short test message.
3. Confirm the message is visible in the channel.

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| Team created | Private team `Lab-Operations` exists | Passed — team created |
| Members added | `labuser1` and `labuser2` are members | Passed — both members visible in team |
| Channel message | Message posts in General channel | Passed — test message posted in General |

## Rollback / cleanup

- Remove test members or delete the test team if it is no longer needed.
- Remove test messages if cleanup is required.

## Evidence

| Step | File |
|------|------|
| Team created and members visible | [`01-team-created-members.PNG`](../evidence/16-teams-basics/01-team-created-members.PNG) |
| Test message in General channel | [`02-channel-message.PNG`](../evidence/16-teams-basics/02-channel-message.PNG) |

## Notes and limits

- This is a basic Teams collaboration setup test (team creation, membership, channel post).
- No Teams admin policies, messaging policies, external access, guest access, private channels, meetings, voice, or app governance were configured or claimed.
- The test used Teams web in a lab tenant.
