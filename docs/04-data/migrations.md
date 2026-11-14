# Flyway Migration Rules

## Ownership and location

Flyway is the only approved schema-evolution mechanism. Keep migrations under `src/main/resources/db/migration/` and configure Flyway explicitly. Use one globally ordered migration stream for the single MVP database; prefix descriptions with the owning module to retain ownership visibility.

## Naming

Use Flyway versioned naming:

```text
V001__platform_create_shared_primitives.sql
V002__identity_create_user_identity_reference.sql
V003__users_create_user_profile.sql
V004__providers_create_provider_profile.sql
```

The examples illustrate naming only; actual schema names and entities must follow the approved Data Model V1 artifacts when supplied. Never reuse or edit a migration that has been applied in a shared environment. Add a new migration instead.

## Rules

- Hibernate schema generation must be `validate` (or disabled) outside disposable local experiments; never use `update` in staging/production.
- Migrations must be deterministic and safe to run once.
- Add constraints and indexes with the table/relationship they protect.
- Review potentially destructive migrations and provide a controlled rollout plan.
- Do not put application data seeding for production into schema migrations unless it is required reference data and documented.
- Test migration startup against PostgreSQL in focused integration tests as the relevant module is implemented.
- Do not create a standalone PostgreSQL Test Suite V1 now; integrate migration tests incrementally.

## Schema organization

Use clear module ownership in table names and migration descriptions. Whether physical PostgreSQL schemas are split per module is an implementation detail to settle during backend initialization; do not change the approved Data Model V1 table names/relations without documenting the impact. Prefer one schema initially unless an approved data artifact specifies otherwise.
