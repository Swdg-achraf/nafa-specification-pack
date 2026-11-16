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

| Step | Job | Command / tool |
|---|---|---|
| 1. format/lint | `format-and-static-checks` | `./gradlew ktlintCheck` (ktlint engine pinned in `gradle/libs.versions.toml`) |
| 2. unit tests | `tests` | `./gradlew test` (JUnit 5) |
| 3. integration tests | `tests` | same task; Testcontainers starts PostgreSQL/Redis on the runner's Docker daemon |
| 4a. secret scanning | `secret-scan` | gitleaks over the full history (scanner version pinned) |
| 4b. static analysis | `sast` | Semgrep Community Edition, `p/kotlin` + `p/java`, `--severity ERROR --error` |
| 5. build | `build` | `./gradlew bootJar -x test`, artifact uploaded |
| gate | `ci-required` | fails closed unless every job above reported `success` |
| 6–8. deployment and smoke tests | — | out of scope until an environment exists |

`ktlintCheck` is also bound to Gradle's `check` task, so `./gradlew build` enforces step 1 locally,
not only in CI.

Dependency advisories are **not** a CI job: they come from Dependabot (alerts and update pull
requests) as configured in `.github/dependabot.yml`.

### Why steps 4a/4b are hand-rolled

GitHub's own secret scanning and code scanning (CodeQL) require GitHub Secret Protection and
GitHub Code Security, priced per active committer, and are available for private repositories only
on a paid plan or under an organisation. Both are refused on a private repository owned by a Free
personal account. gitleaks and Semgrep CE give the same *category* of check for free on that
repository, at the cost of depth:

- gitleaks is pattern-based and runs against the git history;
- Semgrep CE is pattern/taint based and single-file oriented, without CodeQL's interprocedural
  analysis over compiled bytecode. Most `p/kotlin` Pro rules also require a Semgrep account, so
  only the public subset applies.

`.github/workflows/codeql.yml` is kept as an explicit tombstone: it no longer runs on pull requests
or pushes (a skipped job counts as a successful check on GitHub, so the previous `if:` guard made
it look green while analysing nothing). It now runs on manual dispatch only, fails with an
explanation, and performs the real analysis only if the repository variable `ENABLE_CODEQL` is set
to `true` — i.e. once the repository is public or the account holds GitHub Code Security.

### Enforcement — what is and is not guaranteed

`ci-required` **reports**; it does not **block**. Making it a required check needs branch protection
or a repository ruleset, which answers `403` for a private repository on a Free personal account.
Consequences to keep in mind on this repository:

- a direct push to `main` is never prevented, only visible afterwards;
- a failing `ci-required` can be merged anyway by whoever has write access;
- no push protection exists: a secret is detected after it reached GitHub and must be rotated.

The gate is therefore a convention of this repository, recorded here so that "the CI is green" is
never read as "merging is impossible without green CI". Restoring a real lock requires a paid plan
(GitHub Pro unlocks rulesets on a private personal repository; Team or higher for an organisation)
or a different host whose Free tier protects private branches.
