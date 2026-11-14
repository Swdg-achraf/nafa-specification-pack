# ADR-013 — Toolchain and Pinned Version Baseline

## Status
APPROVED — implementation baseline, 2026-11-10. Recorded at project owner request; it pins versions inside the existing ADR-002 / ADR-011 baseline and changes neither the technology choice nor any product rule.

## Context
ADR-011 requires the backend to be built on Kotlin + Spring Boot and states that dependency versions must be pinned centrally and documented, with no dynamic versions. Neither ADR-011 nor `docs/02-architecture/backend.md` named a Java version, and no concrete version set existed, so "the approved Java toolchain" in `tasks/backend-initialization-v1.1.md` (TASK-BE-001) had no single authoritative meaning. TASK-BE-001 therefore had to select a mutually compatible stable set; this ADR records that selection so later tasks cannot silently diverge from it.

## Decision
The backend build toolchain and version baseline is:

| Component | Version | Pinned in |
|---|---|---|
| Java toolchain | 21 (LTS) | `apps/backend/build.gradle.kts` (`jvmToolchain(21)`) |
| Gradle (wrapper) | 9.6.0 | `apps/backend/gradle/wrapper/gradle-wrapper.properties` (with `distributionSha256Sum`) |
| Kotlin Gradle Plugin | 2.3.21 | `apps/backend/gradle/libs.versions.toml` |
| Spring Boot (plugin and `spring-boot-dependencies` BOM) | 4.1.2 | `apps/backend/gradle/libs.versions.toml` |

Rules attached to this baseline:

1. Versions are declared only in `gradle/libs.versions.toml`; repositories are declared centrally in `settings.gradle.kts` (`FAIL_ON_PROJECT_REPOS`).
2. Dynamic versions (`+`, `latest.release`) and unpinned container tags remain prohibited.
3. `./gradlew` is the only build entry point; the distribution checksum stays pinned.
4. The Spring Boot Gradle plugin is applied once an application main class exists (TASK-BE-002); TASK-BE-001 constrained versions through the BOM only, because `bootJar` cannot resolve a main class in a source-less project.
5. Patch upgrades within Spring Boot 4.1.x and Kotlin 2.3.x are allowed together with their documentation; changing the Java toolchain major version, the Spring Boot minor version, the Kotlin minor version or the Gradle major version requires a new ADR.

### Addendum — formatting toolchain (TASK-BE-009, 2026-11-10)

Step 1 of `docs/09-devops/ci-cd.md` (format/lint) had no tool assigned, so TASK-BE-009 selected one
inside the existing baseline; no technology choice or product rule changes:

| Component | Version | Pinned in |
|---|---|---|
| ktlint Gradle plugin | 14.2.0 | `apps/backend/gradle/libs.versions.toml` |
| ktlint engine | 1.8.0 | `apps/backend/gradle/libs.versions.toml` |

Rules 1–3 above apply unchanged: the versions live only in the catalog, are not dynamic, and
`./gradlew` stays the only entry point (`ktlintCheck` is bound to `check`). Changing the ktlint
major version, or replacing both tools together, requires a new decision.

## Compatibility evidence
- Spring Boot 4.1.2 system requirements: Java 17+ (compatible up to Java 27) and Gradle 8.14 or later, including 9.x.
- Kotlin Gradle Plugin 2.3.21: fully supported Gradle range up to 9.6.0, which is the wrapper version retained.
- Spring Boot 4.1 manages Kotlin 2.3.21, so plugin, compiler and stdlib stay aligned with the BOM that governs the other dependencies.

## Consequences
The build is reproducible on any machine with a JDK 21 (`JAVA_HOME` or a resolved toolchain) and needs no local Gradle installation. Dependency versions for every later module are constrained by the Spring Boot BOM instead of being restated per module. The baseline stays within ADR-002 and ADR-011, so no other ADR is superseded by this one.

## Reversal
A replacement requires a new approved ADR.
