# Source of Truth

## Purpose

Define how Freebuff resolves conflicting or incomplete information.

## Precedence

When artifacts conflict, use this order:
1. Latest explicitly approved product/business decisions and requirements.
2. Approved data model/schema artifacts and invariants for data structure.
3. Approved ADRs.
4. API/event contracts.
5. Domain/business rules.
6. Architecture and data implementation documents.
7. Feature specifications.
8. UX documentation.
9. README/general documentation.
10. Existing code.

A newer approved artifact supersedes an older baseline only for the scope it explicitly addresses. Do not infer that a technical update changes product behavior.

If two artifacts at the same precedence level conflict, do not guess. Record the conflict in `OPEN_QUESTIONS.md` with both artifact paths and the implementation impact.

## Status vocabulary

- `DRAFT`: proposal not approved.
- `APPROVED`: authoritative.
- `DEPRECATED`: retained for history only.
- `OPEN`: unresolved.
- `TBD`: intentionally unspecified.

## Approved data artifacts

The governing **Data Model V1 / PostgreSQL Schema V1** is
`nafa/db/schema/nafa_postgresql_schema_v1_corrige.sql`, **APPROVED v1.0 (2026-11-12)**, adopted by
decision D-013 and recorded in `adr/ADR-015-data-model-v1-adoption.md`. This is the artifact that
precedence 2 above refers to.

## Agent rule

Before creating or altering database tables, inspect the latest approved Data Model V1 and PostgreSQL Schema V1 artifacts available in the repository/project. This engineering pack does not authorize inventing a replacement schema. The artifact above is the one to consult; changing it requires a new recorded decision and a version bump.
