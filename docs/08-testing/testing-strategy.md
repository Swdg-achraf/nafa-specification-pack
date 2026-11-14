# Testing Strategy — Incremental Backend Testing

## Principle

Tests are added with each implemented backend capability. Smoke and Integrity checks completed before this implementation phase are accepted as the baseline. A standalone PostgreSQL Test Suite V1 is explicitly out of scope for now.

## Test levels

1. **Domain unit tests:** state transitions, invariants, calculations and rejection paths; no Spring context required.
2. **Application tests:** use-case orchestration, authorization decisions, idempotency and event emission using test doubles where appropriate.
3. **Persistence/integration tests:** Spring Boot test slices or focused integration tests with Testcontainers PostgreSQL; add Redis container only for behavior that truly depends on Redis.
4. **API/security tests:** request validation, status/error contract, authentication, roles and object ownership.
5. **Architecture tests:** module dependency rules and forbidden package access.

## Risk-based rigor

Highest rigor: Identity/authorization, Booking lifecycle, Payment, Escrow, Refund, Trust and Disputes. Include duplicate request, retry, concurrent transition, invalid state and unauthorized actor cases where applicable.

## Minimum per feature

- happy path;
- invalid input;
- unauthorized/wrong-owner path;
- invalid state transition;
- duplicate/retry path where command is retryable;
- persistence constraint/migration test where schema is changed.

Do not create a broad test framework before a real use case needs it. Keep tests close to the module under test.
