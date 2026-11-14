# Backend Modules and Dependency Rules

## 1. Module ownership

| Module | Owns | Must not own |
|---|---|---|
| `identity` | OIDC integration, authenticated principal mapping, role/authority mapping | User profile or provider business data |
| `users` | Client account profile, preferences, user-managed addresses | Identity provider credentials |
| `providers` | Provider profile, skills, certifications, verification status, service area and availability | Catalog taxonomy or payment state |
| `catalog` | Categories, service definitions and pricing-rule definitions | Provider-specific booking execution |
| `search` | Search orchestration, filters, ranking projection and geo query | Canonical provider/profile records |
| `requests` | Service request creation, modification, expiration and request lifecycle | Payment/escrow ledger |
| `bookings` | Provider response/acceptance, booking lifecycle and completion confirmation | Payment-provider integration |
| `payments` | Payment intents/attempts, provider adapters, callback verification and payment ledger records | Escrow release policy |
| `escrow` | Fund-hold workflow state, release/freeze/refund orchestration references | Provider-specific API credentials or payment initiation |
| `trust` | Verified trust events, versioned score/rule evaluation and score history | Unverified claims presented as verified facts |
| `reviews` | Eligible reviews, moderation state and review publication | Trust score formula implementation ownership |
| `disputes` | Dispute case, evidence metadata, AI-assisted workflow, human validation and decision record | Direct untracked modification of payment/escrow tables |
| `messaging` | Conversations, messages and attachments metadata | Push delivery provider implementation |
| `notifications` | Notification preferences, templates, delivery attempts and provider adapters | Business ownership of the event that triggered notification |
| `administration` | Admin workflows and permission-gated operations | Duplicated domain rules from other modules |
| `audit` | Append-oriented audit records and security/business audit queries | Becoming a general event bus or mutable business database |

`shared` is a technical support package, not a business module.

## 2. Dependency rules

1. A module may call another module only through an explicitly exposed application interface or publish/consume a documented event.
2. A module must never import another module's `infrastructure` package.
3. A module must never access another module's JPA repository or tables directly.
4. Cross-module references should use stable IDs and small public contracts, not foreign JPA entity object graphs.
5. Avoid cyclic module dependencies. If a cycle appears, redesign the use case, introduce an application port, or use an event.
6. `shared` must not depend on business modules.
7. `presentation` must not call `infrastructure` directly.
8. External provider SDKs/HTTP clients belong in the owning module's `infrastructure` adapter.

## 3. Suggested dependency direction

```text
presentation ──> application ──> domain
                     ▲             ▲
                     │             │
                infrastructure ────┘ (implements ports)
```

The domain must remain framework-independent where practical. Infrastructure depends inward; domain/application must not depend on infrastructure implementations.

## 4. Cross-module collaboration examples

- `requests` asks `providers` for a provider eligibility/availability view through an application interface; it does not query provider tables.
- `bookings` emits a booking lifecycle event; `payments` reacts only where a defined payment rule requires it.
- `payments` records a verified payment and emits `PaymentSucceeded`; `escrow` consumes it only after the payment's eligibility conditions are met.
- `escrow` emits `EscrowReleased` or `RefundCompleted`; `reviews` and `trust` consume eligible completion facts.
- `disputes` requests a freeze through the escrow application interface; it never updates escrow rows directly.
- `audit` receives explicit audit facts from critical use cases; it does not infer sensitive outcomes by scraping logs.
- `notifications` consumes business events and sends push notifications; it does not decide whether the underlying business action is allowed.

These examples define boundaries, not additional product rules. Existing approved state machines and requirements remain authoritative.

## 5. Module implementation template

For each module, implement in this order:
1. Domain types and invariants.
2. Application command/query and port interfaces.
3. Persistence mapping/repository and adapters.
4. Presentation DTO/controller only when the use case is exposed through REST.
5. Flyway migration for owned schema/tables.
6. Focused domain/application tests, then integration tests where persistence/security behavior matters.
7. Contract and feature documentation updates.

## 6. Initial module sequence

Backend foundation → identity/users → providers/catalog → requests/bookings → payments/escrow → reviews/trust → disputes → search enhancements → messaging/notifications → administration/audit hardening.

Payment/escrow live provider integration remains gated by Q-001 and Q-002. Scaffolding and provider-neutral domain boundaries may proceed without selecting a provider.
