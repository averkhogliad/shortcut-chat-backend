# Proposal

## Why

The backend modules use several outdated explicit dependency and plugin versions. All version management is centralized in the parent POM, so the update applies to every module without editing module POMs.

## What Changes

- Update the parent POM versions to the latest stable releases: Spring Boot 4.2.0, Kotlin 2.5.0, ShedLock 7.12.0, Kotest 6.2.7, MockK 1.14.13, `loki-logback-appender` 2.1.1, `maven-surefire-plugin` 3.7.0.
- Manage Logback 1.6.8 explicitly (`logback-classic` and `logback-core`): `loki-logback-appender` 2.1.1 requires Logback 1.6.8, while Spring Boot 4.2.0 BOM manages 1.6.6.
- Keep already-latest stable versions unchanged: Testcontainers 2.0.5, `java-uuid-generator` 5.2.0, `hypersistence-tsid` 2.1.4, Jakarta Mail API 2.1.5, `ktlint-maven-plugin` 3.7.1, Maven 3.9.16 through Maven Wrapper 3.3.4, Java 17. Do not take milestones or release candidates: Jakarta Mail API 2.2.0-M1 and Maven 4.0.0-rc are not adopted.
- Actualize `.agents/context/backend.md` with the resulting versions. No module POM changes are required because module POMs inherit versions from the parent.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `platform/stack`: pin the updated language, framework, supporting-library, and test-stack versions (Spring Boot 4.2.0, Kotlin 2.5.0, ShedLock 7.12.0, `loki-logback-appender` 2.1.1 with Logback 1.6.8, Kotest 6.2.7, MockK 1.14.13); unchanged pins stay as specified.

## Impact

- **Code**: root `pom.xml` only. Module POMs inherit the updated versions.
- **Docs**: `.agents/context/backend.md` version facts.
- **Specs**: `platform/stack` delta with the updated versions.
- **Tests**: Spring Boot, Spring Framework, Spring Kafka, Jackson, and Kotlin upgrades change the managed stack; full `.\mvnw.cmd clean verify` is required (Docker is required for Testcontainers tests).
