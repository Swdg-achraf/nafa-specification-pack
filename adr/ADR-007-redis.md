# ADR-007-redis

## Status
APPROVED — architecture baseline

## Context
NAFA requires a secure and evolvable implementation while keeping initial operational complexity manageable.

## Decision
Redis is used for cache and asynchronous workloads, not as financial source of truth.

## Consequences
The decision is binding unless superseded by a later approved ADR.

## Reversal / Review
A new ADR is required to replace this decision.
