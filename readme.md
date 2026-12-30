# VOIDer

Campus queue status and borrowable-equipment availability for web and Android.

**Source** - The approved scope and team assignments are in [scope](docs/scope.md), [requirements](docs/requirements/roles-and-queues.md), [decisions](decisions.md), and the [four-week plan](docs/four-week-plan.md). The web pages use JSP; both clients use one Java Servlet backend with JDBC and MySQL. Lecturer consultation is deferred.

**Reasoned** - This starter folder layout organizes future work. It contains documentation and placeholders, not a runnable application. Build tools, dependency versions, servlet container and Android configuration remain to be selected and verified. No dependencies or SDK components were downloaded.

| Folder | Purpose |
|---|---|
| server/ | Shared Servlet backend, JSP pages, JDBC and server tests |
| android/ | Android client and future local/device tests |
| database/ | Schema, synthetic demo seeds and migrations |
| docs/ | Approved requirements, assignments, designs, team notes and evidence |
| tests/ | Manual, integration and automated acceptance checks |
| scripts/ | Future repeatable setup and verification commands |
| .github/ | Pull request template |

Start with the [CLI team guide](docs/github-guide.md). Copy the four [Week 1 task drafts](docs/week-1-issues/member-01.md) into GitHub issues and assign their owners. See the [acceptance checklist](docs/acceptance-checks.md) for expected behaviour; those checks are pending.

Publish this folder as one private repository. Initialize Git inside this folder before staging files; verify that the Git root ends in `/VOIDer/project`. Keep credentials, real student data and local SDKs out of Git. Placeholder files keep otherwise empty directories in Git and can be removed when real files are added.
