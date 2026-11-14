# Environments and Configuration

Environments: `local`, `test`, `staging`, `production`. Use Spring profiles and environment variables. Commit `.env.example` with variable names and safe placeholders only. Never commit credentials, signing keys or provider secrets. Production secrets must be injected by the deployment environment/secret manager. Configuration must fail fast when a required production variable is missing; do not silently fall back to insecure defaults.
