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
