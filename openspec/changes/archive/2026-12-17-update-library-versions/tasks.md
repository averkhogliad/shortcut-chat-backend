# Tasks

## 1. Update dependency versions

- [x] 1.1 Update the parent POM properties to the latest stable versions: Spring Boot 4.2.0, Kotlin 2.5.0, ShedLock 7.12.0, Kotest 6.2.7, MockK 1.14.13, `loki-logback-appender` 2.1.1. Keep already-latest versions (Testcontainers 2.0.5, `java-uuid-generator` 5.2.0, `hypersistence-tsid` 2.1.4, Jakarta Mail API 2.1.5).
- [x] 1.2 Manage Logback 1.6.8 explicitly in `dependencyManagement` (`logback-classic`, `logback-core`) because `loki-logback-appender` 2.1.1 requires it and Spring Boot 4.2.0 BOM manages 1.6.6.
- [x] 1.3 Update `maven-surefire-plugin` to 3.7.0 in `pluginManagement`. Keep `ktlint-maven-plugin` 3.7.1, Maven 3.9.16, Maven Wrapper 3.3.4, and Java 17 unchanged.
- [x] 1.4 Confirm module POMs declare no explicit third-party versions; no module POM changes required.

## 2. Update specs and context

- [x] 2.1 Add the `platform/stack` spec delta in `openspec/changes/update-library-versions/specs/platform/stack/spec.md` with the updated versions.
- [x] 2.2 Update `.agents/context/backend.md` version facts to the new versions.

## 3. Verification

- [x] 3.1 Run `.\mvnw.cmd clean verify` (Docker required for Testcontainers tests). Fix compile/test issues caused by the upgrade, or record environment limitations.
- [x] 3.2 Run `openspec validate update-library-versions --strict`.
- [x] 3.3 After verification, archive the change and sync the `platform/stack` spec.
