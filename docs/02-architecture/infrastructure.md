# Infrastructure — MVP

## 1. Local development topology

Docker Compose provides reproducible local dependencies:
- PostgreSQL;
- Redis;
- Keycloak (for OIDC integration development when required by the task);
- optional S3-compatible object storage only when a feature needs it;
- NAFA backend may run from the IDE/Dev Container or as a Compose service.

The local topology must be documented and start with one command. Do not require Kubernetes.

## 2. Environment separation

Profiles: `local`, `test`, `staging`, `production`. Configuration is injected through environment variables. Never commit real credentials. Local credentials must be explicitly documented as development-only.

## 3. Docker requirements

- Pin image versions; avoid `latest` tags.
- Use health checks for stateful dependencies.
- Persist local PostgreSQL data in a named volume.
- Keep internal service ports private where possible; expose only developer-required ports.
- Use a non-root runtime user in the production backend image where feasible.
- Build a reproducible image from the Gradle wrapper.
- Do not bake secrets into image layers.

## 4. Production evolution

Production requires TLS termination, secret management, database backup/restore validation, monitoring, alerting, controlled migrations and a rollback/forward-fix procedure. Hosting provider, region, RTO/RPO and HA design remain open decisions.

## 5. Scaling

Start with one backend deployment and managed/controlled PostgreSQL and Redis. Scale API instances horizontally only when observed demand justifies it. Kubernetes is not an MVP requirement.

## 6. Data location and transfers (Q-004, decided 2026-12-26)

Hosting outside Burkina Faso is allowed, subject to the Q-008 provider and region choice, with an
**ARCOD prior authorisation** for the transfer as a launch gate, confidentiality and reversibility
clauses, and encryption at rest and in transit. No sensitive data and no identifying health data
leave the country. The operating entity stays neutral until counsel decides it
(`docs/04-data/q-004-regulatory-privacy-decision.md`).
