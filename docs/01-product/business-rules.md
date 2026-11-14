# Business Rules — Baseline

## Service lifecycle

A service engagement progresses through explicit states. Exact final state names must follow the approved state machine.

## Payment

A client payment must be validated server-side.
Provider callbacks must be verified.
Financial operations must be idempotent and auditable.

## Escrow

A successful payment can enter escrow when business and provider conditions are satisfied.
A dispute can freeze the escrow workflow.
Release/refund outcomes must be recorded.

## Reviews

Reviews should be associated with completed/eligible services.
The Trust Engine must not be reduced to a simple star average.

## Trust

Trust signals may include identity verification, history, quality, reliability, disputes, competence and abnormal behavior.
The exact scoring formula remains open.

## Confirmed constants (2026-11-12)

The following values were approved explicitly and are now product rules, not implementation
choices. They are enforced as database constraints in the Data Model V1 artifact:

- **Service request expiry:** a submitted request expires 14 days after submission
  (`service_requests`: `expires_at = submitted_at + interval '14 days'`). An expired request can no
  longer be accepted.
- **No-show waiting time:** a provider may only be declared no-show after at least 60 minutes of
  waiting (`service_executions.no_show_wait_minutes >= 60`), following the approved NO_SHOW evidence
  option B.

Any change to either value requires a new recorded decision; it must not be edited as a side effect
of another task.

## Privacy

Collect only data necessary for the declared purpose and avoid exposing precise private location unnecessarily.
