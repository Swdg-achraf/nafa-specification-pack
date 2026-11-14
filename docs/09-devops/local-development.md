# Local Development Workflow

## Prerequisites

Docker Engine/Desktop with Compose v2+, Git, and an IDE with Kotlin/Gradle support. A local JDK is optional when building inside the Dev Container.

## Quick start

```bash
cd ../nafa/apps/backend   # code repository root is ../nafa/ (ADR-014); `apps/backend` below is relative to it
cp .env.example .env          # optional: adjust development values (ignored by Git)
docker compose up -d          # PostgreSQL + Redis, one command
./gradlew bootRun             # backend on http://localhost:8080
```

Check readiness before using the API: `curl -s http://localhost:8080/actuator/health/readiness`.

Never assume that a running container means Flyway or the application is healthy; use health checks and application readiness.

## What runs where

| Service | Image (pinned) | Host port | Health check |
|---|---|---|---|
| `postgres` | `postgres:16.15-alpine3.24` | 5432 | `pg_isready` |
| `redis` | `redis:7.4.12-alpine` | 6379 | `redis-cli ping` |
| `keycloak` (profile `keycloak`) | `quay.io/keycloak/keycloak:26.8.2` | 8180 | management `/health/ready` |

- PostgreSQL data lives in the named volume `nafa-backend-local_nafa-postgres-data`; Redis is deliberately not persisted (disposable cache only, ADR-007).
- The backend is not a Compose service: it runs from the host or the Dev Container, which keeps debuggers and hot reload simple.

## Dev Container

Open `apps/backend` as the workspace folder in a Dev Container-capable IDE and choose *Reopen in Container* (`.devcontainer/devcontainer.json`). The image pins the same Java 21 toolchain as the build and runs as the non-root `nafa` user, so workspace files are never created as root. Docker access inside the container comes from the `docker-outside-of-docker` feature, so `docker compose up -d` works from the integrated terminal. Gradle is not installed in the image: `./gradlew` is the only supported build entry point.

Forwarded ports: 8080 (API), 5432 (PostgreSQL), 6379 (Redis), 8180 (Keycloak).

## Keycloak (optional, OIDC development)

```bash
docker compose --profile keycloak up -d
curl -s -X POST http://localhost:8180/realms/nafa/protocol/openid-connect/token \
  -d grant_type=password -d client_id=nafa-local-cli \
  -d username=dev.user -d password=dev-user-password
```

Issuer `http://localhost:8180/realms/nafa` matches the `nafa.oidc.*` defaults, so no variable is needed locally. Development users `dev.user` / `dev.admin` (roles `NAFA_USER`, `NAFA_ADMIN`) and the bootstrap administrator come from `.env` or documented development placeholders. These credentials are development-only and must never reach staging or production.

To inspect the generated API document locally, start with `NAFA_OPENAPI_PUBLIC=true ./gradlew bootRun` and open `/swagger-ui.html`.

## Stop, reset and rebuild

```bash
docker compose down                 # stop containers, keep PostgreSQL data
docker compose --profile keycloak down
docker compose down -v              # stop and delete local data (Flyway re-applies from scratch)
docker compose ps                   # status including health
docker compose logs -f postgres     # follow one service
```

Rebuild local images after a dependency change:

```bash
docker build -t nafa-backend:local .                      # backend image
docker compose build --no-cache                           # Compose services (if extended)
```

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Bind for 0.0.0.0:5432 failed` | Another PostgreSQL is already bound (for example an older container). Stop it: `docker ps` then `docker stop <name>`, or change the host port in `compose.yaml` and `NAFA_DB_URL`. |
| Readiness stays `DOWN` after start | Flyway has not applied or the database is unreachable; check `docker compose ps` and `docker compose logs postgres`. |
| `401` on every request except `/actuator/health` and `/api/v1/health` | Expected by default. Send a bearer token, or verify the token issuer equals `NAFA_OIDC_ISSUER_URI`. |
| Keycloak healthy but no token | The realm import runs only on an empty database: `docker compose --profile keycloak down -v` then `up -d` again. |
| `502`/`403` from Keycloak discovery | The issuer URL used to request the token must be `http://localhost:8180/...`; `127.0.0.1` changes the `iss` claim and the token is rejected. |
| Container works but cannot reach PostgreSQL | Inside a container, `localhost` is the container itself. Use `host.docker.internal:5432` (documented in the Dockerfile header). |
| Dev Container cannot create files | Ensure `remoteUser` is `nafa` and the workspace was not previously created as root: rebuild the container. |

## Environment variables

See `.env.example` for every name and its development placeholder: `NAFA_DB_*`, `NAFA_REDIS_*`, `NAFA_OIDC_ISSUER_URI`, `NAFA_OIDC_JWK_SET_URI`, `NAFA_OPENAPI_PUBLIC`, `NAFA_API_VERSION`, `NAFA_KEYCLOAK_ADMIN_*`. Copy the file to an ignored `.env`; never commit real credentials.
