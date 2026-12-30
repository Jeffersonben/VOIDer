# Shared server and web application

**Source** - Use Java Servlets and JSP with JDBC and MySQL; see [scope](../docs/scope.md). The Android client uses this same backend. Permission and queue-status rules belong on the server.

**Reasoned layout** - `controller/` handles requests; `service/` holds application rules; `dao/` holds database access; `model/` holds data objects; `filter/` handles request filtering; `config/` holds configuration code. `com.voider` is a proposed package namespace. `src/main/resources/` holds non-secret resources. `src/main/webapp/` holds future JSP pages and assets; `src/test/java/` holds server tests.

No source code, build file or container configuration exists yet. Select and verify the build tool, Servlet API and compatible container before generating the application. Generate required case-sensitive platform paths with that tooling. Store actual database credentials outside tracked files.
