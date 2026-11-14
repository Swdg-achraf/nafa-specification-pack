# Dev Container Specification

Provide a `.devcontainer/devcontainer.json` and development image for a reproducible backend workspace. The workspace must include the approved Java toolchain, Kotlin/Gradle support and common shell/debugging tools. Docker Compose should provide PostgreSQL and Redis; Keycloak may be included when the identity integration task requires it.

Requirements:
- One documented command/path to open the workspace in a Dev Container-capable IDE.
- Gradle wrapper is the only supported build entry point (`./gradlew`).
- Container user should avoid creating root-owned workspace files.
- Forward only developer-required ports (backend, PostgreSQL, Redis, Keycloak when enabled).
- Do not bake secrets into the image; use local environment variables or ignored env files.
- Document start, stop, reset-local-data and troubleshooting steps in `docs/09-devops/local-development.md`.
