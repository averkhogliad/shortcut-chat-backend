# Spec Delta

## MODIFIED Requirements

### Requirement: Language and framework versions

The backend SHALL use Java 17, Kotlin 2.5.0, Spring Boot 4.2.0 (Jackson 3, `tools.jackson.*`; JSON annotations remain `com.fasterxml.jackson.annotation`), and Maven 3.9.16 through Maven Wrapper 3.3.4.

#### Scenario: Build toolchain

- **WHEN** the project is built
- **THEN** it SHALL use the Maven wrapper and the declared Java and Kotlin versions.

### Requirement: Supporting libraries

The backend SHALL use ShedLock 7.12.0, `java-uuid-generator` 5.2.0, Jakarta Mail API 2.1.5, and `loki-logback-appender` 2.1.1 with Logback 1.6.8.

#### Scenario: Scheduled jobs

- **WHEN** a scheduled job needs a distributed lock
- **THEN** it SHALL use ShedLock.

### Requirement: Test stack

Tests SHALL use Kotest 6.2.7, MockK 1.14.13, JUnit Platform, and Testcontainers 2.0.5 where infrastructure is required.

#### Scenario: Unit test

- **WHEN** a test covers pure logic
- **THEN** it SHALL run without Docker.
