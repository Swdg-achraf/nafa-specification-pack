# API Authentication

The backend uses Spring Security with the approved Keycloak / OpenID Connect integration. API requests use bearer access tokens. Validate signature, issuer, audience (where configured), expiry and relevant claims. Map claims to an internal authenticated principal and authorities.

Never accept a user ID, role or provider ID from a request as proof of identity or authorization. Resolve the actor from the validated principal, then enforce resource ownership and role permissions in the application use case. Tests must cover unauthenticated, wrong-role and wrong-owner access.
