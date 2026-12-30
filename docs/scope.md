# VOIDer scope

- **Platform and users.** Develop VOIDer as a web and Android application that allows students to check availability at the playground, canteen, medical center, library, COOP shop, study hall, and ESU room.
- **Core features.** Enable public visitors to view queue status and search for borrowable equipment, its availability, and pickup location. Product availability means borrowable equipment only; canteen and COOP product stock is outside version 1.
- **Availability updates.** Approved volunteers submit Busy / Moderate / Not busy votes that count for 30 minutes. Team-assigned admins and admins publish official queue statuses that remain primary until replaced or cleared. Keep the recent volunteer poll visible separately. Without an official status, show the poll; without recent votes, show **Unknown**.
- **Accounts.** Viewers need no account. Volunteers register and require admin approval before voting. Team-assigned admins manage all locations and equipment listings. Admins also manage accounts, approvals, role assignments, and all app data. See [application requirements](requirements/roles-and-queues.md).
- **Later version.** Defer lecturer consultation features until their privacy requirements have been addressed. Version 1 does not collect or display lecturer consultation data.

## Module requirements

Use JSP for the web pages, Java Servlets for the shared backend, and JDBC to access MySQL. The Android app uses the same backend. Check role-based permissions on the server, including which records each account can update. Demonstrate five users working at the same time across web and Android.

**Source** — Campus locations, stack, server access controls, and five-user concurrency follow the team's existing scope and description of the module brief. Version 1 roles, voting choices, update lifetimes, equipment-only availability, and lecturer deferral follow the owner's confirmed requirements on 2026-12-12. Detailed defaults are identified in the linked requirements.
