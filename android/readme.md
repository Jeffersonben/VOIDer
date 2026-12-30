# Android client

**Source** - Android uses the shared Servlet backend; see [scope](../docs/scope.md).

**Reasoned** - `app/src/main/java/com/voider/` and `app/src/main/res/` reserve space for client code and resources. `app/src/test/` reserves local tests. Build versions, application ID and package namespace are provisional until the Android project is generated. No manifest, Gradle build, wrapper, SDK or dependencies are included. This folder cannot build yet.

Generate device tests and required platform paths with the Android tooling when build setup begins; preserve its case-sensitive names such as `androidTest` and `AndroidManifest.xml`. Do not download SDK components as part of this folder setup.
