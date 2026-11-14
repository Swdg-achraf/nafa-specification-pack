# CI/CD

Minimum pipeline:
1. format/lint
2. unit tests
3. integration tests
4. security/dependency checks
5. build
6. staging deployment
7. smoke tests
8. controlled production deployment

Rollback must be considered for production changes.

## Implemented baseline (TASK-BE-009)

Steps 1–5 run in `.github/workflows/backend-ci.yml` (triggered by pull requests, pushes to `main`
and manual dispatch), from `apps/backend`, on Temurin JDK 21 with the pinned Gradle wrapper:

| Step | Command |
|---|---|
| 1. format/lint | `./gradlew ktlintCheck` (ktlint engine pinned in `gradle/libs.versions.toml`) |
| 2. unit tests | `./gradlew test` (JUnit 5) |
| 3. integration tests | same task; Testcontainers starts PostgreSQL/Redis on the runner's Docker daemon |
| 4. security/dependency checks | **not implemented** — needs an approved tool and an advisory policy |
| 5. build | `./gradlew bootJar -x test`, artifact uploaded |
| 6–8. deployment and smoke tests | out of scope until an environment exists |

`ktlintCheck` is also bound to Gradle's `check` task, so `./gradlew build` enforces step 1 locally,
not only in CI.
