# VOIDer decisions

- **Shared server.** The JSP web interface and Android app will use the same Servlet backend and MySQL database. JDBC is the server's database interface.
- **Team workflow.** Use one private repository for the project. Team members submit changes on task branches and use pull requests for review.

## Version 1 requirements — 2026-12-12

**Source** — Owner-confirmed choices and the approved roles and queue-status plan on 2026-12-12; recorded in [application requirements](docs/requirements/roles-and-queues.md).

- **Four application roles.** Public viewers, approved volunteers, team-assigned admins, and admins. These are separate from the four development-team members' responsibilities. Volunteers self-register and await admin approval. Team-assigned admins can manage all locations and equipment, but account approval and role assignment belong to admins.
- **Official status priority.** Official queue status overrides volunteer input until replaced or explicitly cleared by either admin role. This supersedes the previous official-update expiry and automatic fallback rule.
- **Recent volunteer poll.** Busy / Moderate / Not busy votes count for 30 minutes, based on server time. Voting and the separate poll remain available during an official update. Show relative update times. No official update means a poll, or Unknown when there are no recent votes.
- **Equipment only.** Product availability refers to borrowable equipment and pickup details, not retail stock.
- **Lecturer deferral.** Move lecturer consultation features to a later version for privacy planning; do not add lecturer accounts or consultation data in version 1.

**Reasoned defaults adopted in the approved plan** — One current vote per volunteer per location; a replacement refreshes the submission time. Show counts rather than calculating a winning status. No recent votes means Unknown. Enforce the same permissions and status calculation in the shared backend for both clients.
