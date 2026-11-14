# AUTH-002 — Login/session

## Description
The system shall authenticate users through the configured identity provider.

## Status
DRAFT — derived from the architecture baseline; product/legal details may require approval.

## Actors
See feature/domain documentation.

## Acceptance Criteria
- [ ] Invalid credentials do not create an authenticated session.
- [ ] Protected APIs reject missing/invalid credentials.

## Security
Server-side authorization and validation are mandatory.

## Tests
Create test cases using `AUTH-002-Txx`.

## Notes
Do not invent missing business rules. Record material ambiguity in `OPEN_QUESTIONS.md`.
