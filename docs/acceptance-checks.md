# Version 1 acceptance checklist

**Source** — Derived from the owner's approved [roles and queue requirements](requirements/roles-and-queues.md), 2026-12-12. **Reasoned** — The scenarios below are proposed checks, not executed test results. All are pending application implementation. Record actual commands, environment, output, and client observations when run.

| ID | Scenario | Expected result |
|---|---|---|
| AC-01 | Browse without logging in on web and Android; attempt direct protected requests | Public queue and equipment reads succeed; vote, official-status, equipment-write, and account-management requests are denied |
| AC-02 | Register as a volunteer; attempt voting before and after admin approval | Account starts pending; pending vote is denied; approved volunteer can vote. Registration cannot grant approval or an admin role |
| AC-03 | Approved volunteer attempts equipment edits, official updates, approvals, and role changes | Backend denies each action, including direct requests that bypass the UI |
| AC-04 | One volunteer votes twice at one location, then at another; repeat with overlapping submissions | First location has one current vote with the latest accepted submission time; second location is independent; no duplicate current votes |
| AC-05 | Check votes immediately before and exactly at 30 minutes using controlled server time | Vote counts before the boundary and is excluded at the boundary; screen refresh and client-clock changes do not renew it |
| AC-06 | Submit votes across all three choices; include a tie, one vote, and no recent votes | Counts and total agree; no winning status is invented; no official status and no recent votes displays Unknown |
| AC-07 | Publish Busy officially while most volunteers choose Not busy; submit another vote | Busy remains primary with Verified by admin and its update age; voting works and the separate poll updates below it |
| AC-08 | Advance server time beyond 30 minutes and beyond one hour after an official update | Official status stays active; only volunteer votes expire; the official timestamp continues to show its actual age |
| AC-09 | Replace then clear an official status, once with recent votes and once without | Replacement updates official value and time; clearing immediately reveals current counts or Unknown; no official badge remains |
| AC-10 | Team-assigned admin edits official statuses and equipment at different locations; attempts account approval and role assignment | All locations are editable; account management and role assignment are denied |
| AC-11 | Admin approves a volunteer, assigns a role, edits equipment, and publishes/clears an official status | Each authorised operation persists and appears consistently in both clients after refresh |
| AC-12 | Search for available equipment and a nonexistent item without login | Availability and pickup details are visible for a match; no-match result is clear |
| AC-13 | Inspect screens, data fields, and demo fixtures | No version 1 lecturer consultation flow or real lecturer consultation data; fixtures use synthetic records |
| AC-14 | Run the five-session scenario in the weekly plan | Valid writes persist without duplicate current votes; both clients agree after refresh |

## Five-session demonstration

Use five separate sessions across web and Android: one public viewer searches equipment, two approved volunteers vote for the same location, one team-assigned admin updates its official status, and one admin approves a separate pending sample volunteer account. The pending account is a fixture, not a sixth active session. Verify saved data and refresh both clients. Check denial cases, volunteer expiry, and clearing separately so concurrent actions do not obscure the expected result.
