# Security Architecture

## Identity and authentication

Keycloak / OpenID Connect is the identity baseline. Spring Security validates bearer JWTs and maps trusted claims to application authorities. The backend must not trust role names or user IDs supplied in request bodies when they can be derived from the authenticated principal.

## Authorization

- Enforce authentication and authorization on the server.
- Apply object-level authorization for every resource read/write (BOLA/IDOR prevention).
- Separate client, provider, support/reviewer and administrator permissions.
- Check permissions in application use cases; controller annotations are an additional boundary, not the only check.
- Deny by default.

## API protection

TLS in production, strict CORS allowlist, request validation, rate limiting for sensitive endpoints, safe security headers, bounded payload sizes and consistent error responses. Do not return stack traces or internal SQL/provider details.

## Secrets and external providers

Secrets are environment/secret-manager supplied. Mobile Money credentials remain server-side. Provider callbacks must be authenticated/verified using the provider's supported mechanism and reconciled against server-side transaction references and amount/currency/merchant context. Never trust callback payload alone.

## Sensitive data and location

Collect the minimum data required. Distinguish public service area from precise private address/location. Expose precise location only to authorized parties and only when the workflow requires it. Avoid logging exact location, identity documents, tokens or payment credentials.

## Audit

Record actor, action, target, timestamp, correlation ID and relevant before/after state references for critical actions. Audit data must be append-oriented and access-controlled. Do not use logs as the only audit record.

## Privacy and compliance (Q-004, decided 2026-12-26)

The governing framework is Burkina Faso **law 037-2026/ALP** and its regulator **ARCOD**. These
controls are launch gates (Q-004 brief, `docs/04-data/q-004-regulatory-privacy-decision.md` §0):

- **Processing register** — one entry per purpose (account, booking, payment, messaging, trust
  score, reviews, dispute, audit/security, fraud), with basis, retention and recipients.
- **Breach notification** — detect and qualify an incident, notify ARCOD **within 48 hours** of
  discovery when rights or freedoms may be at risk, inform users when the risk is high, and keep a
  breach register.
- **Data-subject rights** — a documented path for access, rectification, deletion, portability
  where applicable and **contestation of automated reasoning**; answer **within two months at
  most**; pass corrections on to recipients.
- **Impact assessment** before enabling the Trust Score V1 and the AI-assisted dispute processing;
  **DPO designation** recorded as a decision (designated or not, and why).
- **Consent and legal-basis wording** per purpose; processor contracts with confidentiality,
  security, reversibility and a sub-processor list.
- **Human validation** of automated outcomes (already the dispute rule); the Trust Score reasoning
  stays explicable and contestable.
- **Transfers abroad** — ARCOD prior authorisation, encryption at rest and in transit, no sensitive
  data and no identifying health data leave Burkina Faso. The operating entity stays neutral until
  counsel decides it.
