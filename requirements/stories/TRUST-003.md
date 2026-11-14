# TRUST-003 — Versioned trust score

## Description
Trust score calculations shall be versioned.

## Status
DRAFT — derived from the architecture baseline; product/legal details may require approval.

## Actors
See feature/domain documentation.

## Acceptance Criteria
- [ ] A score references its rule/model version.
- [ ] A new version does not silently overwrite historical meaning.

## Security
Server-side authorization and validation are mandatory.

## Tests
Create test cases using `TRUST-003-Txx`.

## Notes
Do not invent missing business rules. Record material ambiguity in `OPEN_QUESTIONS.md`.
