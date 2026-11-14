# ADR-012 — Transactional Outbox for Reliable Domain Event Publication

## Status
APPROVED — implementation baseline, 2026-11-09

## Context
NAFA has business workflows where a committed database change must trigger follow-up work (notifications, trust updates, escrow workflow coordination or external event publication). Publishing directly to Redis or another broker before/after a database commit can lose or duplicate events.

## Decision
When reliable asynchronous publication is required, write an outbox record in the same PostgreSQL transaction as the business state change. A dispatcher publishes pending records and records delivery/retry status. Consumers must be idempotent because delivery is at-least-once. PostgreSQL is the durable source of truth; Redis may support transport but is not the authoritative event store.

Do not force every in-process interaction through the outbox. Use direct application interfaces or in-process domain events when synchronous coordination is required and no external reliability boundary exists.

## Consequences
Outbox schema, retention, retry/backoff and monitoring are required when the first asynchronous workflow is implemented. Event payloads must be versioned and avoid unnecessary sensitive data.

## Reversal
A replacement requires a new approved ADR.
