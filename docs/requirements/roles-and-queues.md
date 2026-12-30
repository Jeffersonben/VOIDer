# Version 1 application roles and queue requirements

**Source** — Owner-confirmed choices and approved plan, 2026-12-12, recorded in [decisions](../../DECISIONS.md). Requirements below describe intended behaviour, not verified application functionality. Defaults derived during planning are labelled separately. No external course source or page applies to these project requirements.

## Public access and accounts

| Role | Login | Permissions |
|---|---|---|
| Viewer | No | Read queue statuses, volunteer polls, equipment availability, and pickup locations |
| Volunteer | Yes; admin approval required before voting | Read public data and submit queue votes; cannot edit equipment or official statuses |
| Team-assigned admin | Yes | Read public data and publish, replace, or clear official statuses and manage equipment listings at all locations |
| Admin | Yes | Manage all app data, accounts, volunteer approvals, and role assignments, including all official-status and equipment actions |

Viewers are unauthenticated visitors, not stored accounts. Volunteer self-registration creates an account pending admin approval. Pending volunteers cannot vote. Team-assigned admins cannot approve volunteers, assign roles, or manage accounts. Registration must not allow users to grant themselves approval or an admin role.

The shared Servlet backend must check login, current approval, and role permissions on every protected operation. Both JSP web and Android use these checks; hiding a client button alone does not enforce permission. Application roles are separate from [development-team responsibilities](../member-roles.md).

## Volunteer poll

- Choices are **Busy**, **Moderate**, and **Not busy** for each location in [scope](../scope.md).
- A vote counts while its age is less than 30 minutes. At exactly 30 minutes it no longer counts. Use server time and a server-recorded submission timestamp, not the client's clock.
- Keep voting enabled even while an official status is active. Show the poll separately below that status, labelled as volunteer reports.
- Show all three counts and the recent-vote total, for example **Busy: 7 · Moderate: 2 · Not busy: 1 — 10 recent votes**. Show a relative timestamp for the latest counted volunteer submission, such as **Latest volunteer report 10 minutes ago**. Hide that timestamp when no votes count.

**Reasoned defaults adopted in the approved plan** — Each approved volunteer has one current vote per location. A new submission replaces their earlier choice and refreshes its timestamp, including when the same choice is submitted again. Preserve one current vote under overlapping submissions. Show counts without deriving a winning queue status, even for a tie or a single vote. An expired vote may remain stored but must not contribute to counts.

## Official status and display priority

- Either admin role can publish, replace, or clear an official **Busy / Moderate / Not busy** status at any location.
- An official status has no automatic expiry. It remains primary until replaced or cleared, regardless of volunteer votes or elapsed time.
- Display the official value with **Verified by admin** and its relative update time, for example **Busy · Verified by admin · Updated 10 minutes ago**. This badge identifies an official input; it does not imply an independent check.
- Without an official status, show the recent volunteer poll. Do not label the poll admin-verified.
- Clearing the official status reveals the current volunteer poll, not a stored earlier poll. If no votes count, show **Unknown — no recent volunteer reports**. With an official status and no recent votes, keep the official status primary and show **No recent volunteer reports** below it.
- The backend supplies official status, its update timestamp, recent counts, the latest counted vote timestamp, and server time consistently to both clients. Relative times must describe submission age; rendering a timestamp or refreshing the screen must not renew a vote or an official update.

**Reasoned implementation requirement** — Calculate each status response using one server-time reference so expiry, total counts, and latest-vote timestamps agree at the 30-minute boundary. Final endpoint names and database schema belong to application implementation.

## Equipment and deferred features

Public visitors can search borrowable equipment and view availability and pickup location, including a clear no-match result. Both admin roles can manage listings across all locations. Volunteers cannot change equipment availability. Retail stock, borrowing transactions, and reservations are not added by these requirements.

Lecturer consultation features are deferred to the next version for privacy planning. Do not collect consultation data or introduce a lecturer role in version 1. A later version must revisit lecturer access and privacy before implementation.

See the [acceptance checklist](../acceptance-checks.md) for implementation verification. No application endpoints, schema, or running clients exist yet.
