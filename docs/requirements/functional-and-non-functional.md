# Version 1 functional and non-functional requirements

Prepared 2026-12-12. This document contains nine functional requirements and nine non-functional requirements across all four application roles, not nine per role. The application remains at the planning stage; none of these requirements is a claim of implemented behaviour.

**Source** — The agreed [roles and queue requirements](roles-and-queues.md), [scope](../scope.md), and [decisions](../../DECISIONS.md). These are local Markdown sources without page numbers; section names and requirement IDs are the citations. **Reasoned** labels identify proposed quality targets that still need team review; they do not change the agreed scope.

For example, allowing an approved volunteer to submit Busy is a functional requirement: it describes what the app does. Requiring the server to reject the same action from an unapproved account is an access-control quality requirement: it describes how securely the app must behave.

## Four application roles

| Role | Login requirement | Responsibility |
|---|---|---|
| Viewer | None | View queue status, polls, equipment availability, and pickup locations |
| Volunteer | Login and admin approval before voting | Submit or replace their queue votes; cannot modify equipment or official status |
| Team-assigned admin | Login | Manage official queue statuses and equipment at all locations; cannot manage accounts or roles |
| Admin | Login | All team-assigned admin actions plus accounts, approvals, roles, and other app data |

**Source** — [Public access and accounts](roles-and-queues.md#public-access-and-accounts). Viewer is the public-access role, not a stored account. All authenticated roles retain public viewing access. The diagram's inheritance expresses shared actions, not account-role assignment. An admin does not inherit volunteer voting rights through these relationships.

## Nine functional requirements

All nine rows are **Source**, consolidated from the cited agreed requirements, including their explicitly adopted planning defaults.

| ID | Requirement: the system shall… | Roles / execution | Source section |
|---|---|---|---|
| FR-01 | Display each location's queue information publicly, with an official status taking priority, its **Verified by admin** label and update age, a separate volunteer poll, and **Unknown** when neither official status nor recent votes exists. | All four roles | [Official status and display priority](roles-and-queues.md#official-status-and-display-priority) |
| FR-02 | Let visitors search borrowable equipment and view its availability and pickup location; display a clear result when no equipment matches. | All four roles | [Equipment and deferred features](roles-and-queues.md#equipment-and-deferred-features) |
| FR-03 | Allow a visitor to register as a volunteer, creating a pending account that cannot vote until an admin approves it. | Prospective volunteer | [Public access and accounts](roles-and-queues.md#public-access-and-accounts) |
| FR-04 | Authenticate volunteer, team-assigned admin, and admin accounts before access to protected actions. Login alone shall not grant volunteer approval. | Three authenticated roles | [Public access and accounts](roles-and-queues.md#public-access-and-accounts) |
| FR-05 | Let an approved volunteer submit Busy, Moderate, or Not busy for a location. A new submission replaces that volunteer's current vote at that location and refreshes its timestamp, including during an active official update. | Approved volunteer | [Volunteer poll](roles-and-queues.md#volunteer-poll) |
| FR-06 | Calculate and display counts for each voting choice and the total, counting only votes younger than 30 minutes using server time; show the latest counted submission's age and do not invent a winning status. | Automatic behaviour supporting public viewing | [Volunteer poll](roles-and-queues.md#volunteer-poll) |
| FR-07 | Let either admin role publish, replace, or clear an official Busy, Moderate, or Not busy status at any location. Keep it authoritative without automatic expiry; clearing reveals the current poll or Unknown. | Team-assigned admin and admin | [Official status and display priority](roles-and-queues.md#official-status-and-display-priority) |
| FR-08 | Let either admin role manage borrowable-equipment listings, availability, and pickup details across all locations. | Team-assigned admin and admin | [Public access and accounts](roles-and-queues.md#public-access-and-accounts), [Equipment](roles-and-queues.md#equipment-and-deferred-features) |
| FR-09 | Let admins manage accounts, approve volunteers, assign roles, and maintain all application data, including location records. Team-assigned admins shall not receive account-management or role-assignment privileges. | Admin only | [Public access and accounts](roles-and-queues.md#public-access-and-accounts) |

## Nine non-functional requirements

These describe security, consistency, reliability, and other qualities. Proposed numeric targets are **Reasoned**, not previously agreed performance claims. All verification below is future acceptance work.

| ID | Quality requirement | Acceptance measure | Provenance |
|---|---|---|---|
| NFR-01 | **Access security:** the shared backend shall validate authentication, role, and applicable volunteer approval on every protected operation. | Direct requests as public, pending, and unauthorised accounts are denied without modifying data; registration cannot elevate privileges. | **Source** — [Public access and accounts](roles-and-queues.md#public-access-and-accounts) |
| NFR-02 | **Concurrent use:** the app shall support at least five simultaneous sessions across web and Android without losing valid distinct submissions. | Run the five-session demonstration; accepted writes persist and are visible after refresh. | **Source** — [Module requirements](../scope.md#module-requirements), [five-session demonstration](../acceptance-checks.md#five-session-demonstration) |
| NFR-03 | **Data integrity:** repeated or overlapping votes from one volunteer shall not create multiple current votes for the same location. | Concurrent replacements leave one current record and at most one contribution to the poll for that volunteer/location. | **Source** — adopted defaults in [Volunteer poll](roles-and-queues.md#volunteer-poll) |
| NFR-04 | **Cross-client consistency:** both clients shall use the same backend permissions, official priority, and server-time voting calculation. | For the same persisted data and time reference, web and Android show matching official values and counts; client-clock changes cannot extend votes. | **Source** — [Official status and display priority](roles-and-queues.md#official-status-and-display-priority) |
| NFR-05 | **Persistence reliability:** acknowledged changes shall survive a normal application-server restart without partial or corrupted records. | Save votes, equipment changes, approvals, and an official status; restart the server and check persistence. Votes may expire naturally during the restart. | **Reasoned** — proposed persistence acceptance target for the agreed MySQL backend |
| NFR-06 | **Usability:** public queue information and equipment search shall each be reachable within three user actions from the home screen; status meaning shall be readable as text without relying on colour. | Walk through both clients from home; count actions and verify text labels for all three statuses and the official badge. | **Reasoned** — proposed usability target |
| NFR-07 | **Response time:** at least 95% of public status and equipment-search requests shall complete within two seconds during the five-session demo on a documented test network. | Measure at least 100 requests per read operation, record client/server/network conditions, and calculate the 95th-percentile response time. | **Reasoned** — proposed measurable performance target, not an existing benchmark |
| NFR-08 | **Privacy:** public status responses shall contain aggregate counts rather than volunteer identities or account details; version 1 shall not collect lecturer consultation data. | Inspect public responses and screens for identifying account fields; confirm no lecturer consultation forms or data records are introduced. | **Reasoned** — proposed aggregation/privacy rule; **Source** — lecturer deferral in [Equipment and deferred features](roles-and-queues.md#equipment-and-deferred-features) |
| NFR-09 | **Maintainability:** permissions, vote expiry, and official-status priority shall have one authoritative backend implementation with automated regression checks. | Review that both clients call the shared backend; run permission, exact-expiry-boundary, duplicate-vote, and official-clearing checks when implemented. | **Source** — shared backend in [Decisions](../../DECISIONS.md); **Reasoned** — proposed maintainability criterion, aligned with the weekly automation assignment |

## Use case diagram

A use case is an action the application provides to an actor, meaning a person or role interacting with it. The rectangle is VOIDer's boundary; ovals are actions. Solid lines show participation. Hollow triangle arrows point to a role whose actions are inherited. The dashed **include** arrow means that viewing queue information also calculates the recent volunteer poll.

![VOIDer version 1 UML use case diagram](../diagrams/voider-use-case.png)

- [Vector diagram](../diagrams/voider-use-case.svg)
- [Editable PlantUML source](../diagrams/voider-use-case.puml)

**Reasoned** — Diagram structure consolidates FR-01 through FR-09. Registration is performed by a prospective volunteer before approval; the Volunteer actor covers that registration journey. Login is a prerequisite for protected actions, not an action repeated automatically on every request. FR-06 is included by FR-01 because poll calculation is system behaviour, not an independent human role. Lecturers are intentionally absent from version 1.

The [existing acceptance checklist](../acceptance-checks.md) covers functional scenarios. NFR-05 through NFR-09 add proposed quality checks; their targets must be reviewed before treating them as committed delivery criteria.
