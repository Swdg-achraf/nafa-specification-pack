# AUTH-001 — Account registration

## Description
The system shall support creation of a user account subject to approved validation rules.

## Status
APPROVED — 2026-11-12. Rules decided in `docs/06-features/authentication/auth-001-registration-decision.md`
(phone and email mandatory, hard duplicate rejection with case-insensitive email uniqueness,
activation gated on `email_verified_at`, number reserved after deletion), schema consequence
artifact v1.1.

## Actors
See feature/domain documentation.

## Acceptance Criteria
- [x] AUTH-001-T01 Registration without a phone number is rejected with `400 VALIDATION_FAILED`.
- [x] AUTH-001-T02 A phone already used is rejected with `409` and a field error; no row is created.
- [x] AUTH-001-T03 An email already used, in any letter case, is rejected with `409`; no row is created.
- [x] AUTH-001-T04 A successful registration creates the Keycloak user and the local row with
      `idp_subject` set from the validated token, `status = ACTIVE`, `email_verified_at = NULL`, and
      the email stored lower-cased.
- [x] AUTH-001-T04b An unverified account is refused on business endpoints with `403` and the stable
      `ACCOUNT_NOT_VERIFIED` code, while reading its own profile still works.
- [x] AUTH-001-T05 If the local insert fails, the Keycloak user is deleted (compensation); no orphan
      identity remains.
- [x] AUTH-001-T06 No password, token, or full phone number appears in logs or error responses.

Tests: `RegistrationEndpointTest` (T01–T06) and `AccountActivationGateTest` (T04b).

## Security
Server-side authorization and validation are mandatory.

## Tests
Create test cases using `AUTH-001-Txx`.

## Notes
Do not invent missing business rules. Record material ambiguity in `OPEN_QUESTIONS.md`.

Still open, and deliberately not invented here: rate limiting of the registration endpoint (no
policy yet), SMS/OTP delivery (Q-001), and the write side of `email_verified_at` (the verification
callback belongs to the verification story, not to registration).

Verified against Keycloak 26.8.2 while implementing T04: the `VERIFY_EMAIL` required action makes
the provider refuse the login itself (`invalid_grant: Account is not fully set up`), which
contradicts D3 (login succeeds, the account is refused on business endpoints). Registration
therefore creates the account with `emailVerified = false` and **no** pending action, and the
verification round-trip — sending the email, then recording the instant — belongs to AUTH-002.
The development realm also declares `firstName`/`lastName` as optional attributes: NAFA does not
ask for a name at registration (no column exists), and Keycloak's default profile would otherwise
also block the login.
