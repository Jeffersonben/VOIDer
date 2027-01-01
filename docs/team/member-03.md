# VOIDer requirements review

Member 03 | Issue #3

## User roles

- **Viewer** — Anyone can check the facility status and see the queue poll without signing in.
- **Approved volunteer** — Only approved volunteers can vote in the queue poll. They can choose **Busy**, **Moderate**, or **Not busy** and change their own vote later.
- **Assigned admin** — An assigned admin can manage only their own location. They can post, replace, or clear official updates and carry out other admin actions within that location. Account and role management is restricted to admins, and any location-specific permission they manage must be for their own location.

Lecturer consultation is planned for later.

## How queue voting works

Each approved volunteer has one current vote per location. If they vote again at the same place, the new vote replaces the old one and starts a new 30-minute period.

The server decides when a vote expires. For example, if I vote **Busy** at 12:00 and change it to **Moderate** at 12:10, only my **Moderate** vote counts. It still counts at 12:39:59 and expires at 12:40:00.

## What the viewer sees

If an assigned admin posts an official status for their location, that becomes the main status. It stays there until an assigned admin for that location replaces or clears it. Approved volunteers can still vote, and viewers can see the poll separately. Updates show how long ago they were posted, for example **Updated 5 minutes ago**.

If the canteen's official status is **Busy** and the poll shows **Moderate**, viewers see **Busy** as the main status. Once the official status is cleared, the main status becomes **Moderate** if the poll still has a result. If the poll has no result, the main status becomes **Unknown**.

## Acceptance checks

| What to check | Expected result |
| --- | --- |
| Open the public page without signing in. | The viewer can see the facility status and queue poll. |
| Submit a vote as a signed-out viewer, a student waiting for approval, or an admin account without approved volunteer access. | The server rejects the vote and the poll stays the same. |
| Submit a vote as an approved volunteer. | The server accepts Busy, Moderate, or Not busy and counts the vote once. |
| Try to publish an official status or change a role as an approved volunteer. | The server rejects the action and the saved data stays the same. |
| Use a canteen admin account to publish, replace, and clear an official canteen status. | All three actions are allowed for the canteen. |
| Use the canteen admin account to publish, replace, or clear an official library status, or perform another admin action for the library. | The server rejects each action and the library's records stay the same. |
| Change a vote from Busy to Moderate at the same location. | Only Moderate counts, with the time of the new vote. |
| Check a vote one second before expiry and again at exactly 30 minutes. | It counts at 29:59 and is left out at 30:00. |
| Keep an official status active for longer than 30 minutes while volunteers vote. | The official status stays as the main status and the volunteer poll stays visible. |
| Clear the official status when the poll has a result. | The poll result becomes the main status. |
| Clear the official status when the poll has no result. | The main status becomes Unknown. |

Use requests sent directly to the test server for the permission checks, so the test verifies that the server enforces the same rules as the app.

## Five-session web and Android check

This is a draft setup to compare with the acceptance checks linked in issue #3.

| Session | Platform | Role |
| --- | --- | --- |
| 1 | Web | Signed-out viewer |
| 2 | Android | Signed-out viewer |
| 3 | Android | Volunteer waiting for approval |
| 4 | Web | Approved volunteer |
| 5 | Web | Assigned canteen admin |

1. Open the canteen in both viewer sessions. With no official status or active votes, both should show **Unknown**.
2. Try voting in session 3 before approval. The server should reject the vote. Use an admin authorized for the canteen to approve the volunteer for this test, then check that session 3 can vote.
3. Use the approved volunteer accounts to vote **Moderate**. Add test votes from other approved volunteers if needed to meet the team's poll rules.
4. In session 5, post **Busy** for the canteen. Both viewers should see **Busy** as the main status and **Moderate** in the separate poll. Try an official library update from the same admin session and check that the server rejects it.
5. Clear the canteen's official status while the poll still has a result. Both viewers should see **Moderate**. Once the votes expire, both should see **Unknown**.

Record the actual results after running the checks.

## Questions to confirm with the team

- How many active votes do we need before we show a poll result?
- What should we show if two options have the same number of votes?