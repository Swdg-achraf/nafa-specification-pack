# Q-011 — MVP search engine (PostgreSQL/PostGIS or a dedicated engine): decision brief

**Status:** DECIDED 2026-12-26 — PostgreSQL with PostGIS is the MVP search engine; no dedicated
search engine; see §0.
**Owner:** product owner, with architecture/backend input.
**Bounded by:** Q-013 / D-013 (the approved Data Model V1 artifact, v1.2: `service_categories`,
`provider_services`, `provider_profiles.trust_score`, `provider_availability`,
`provider_service_areas.center_lat/center_lon/radius_km`, `user_addresses.center_lat/center_lon`;
"no new tables until proven"), `docs/06-features/search/README.md`,
`docs/02-architecture/scalability.md` (step 4 PostgreSQL optimization, step 5 dedicated search
"if necessary"), Q-005 (trust thresholds — open), Q-004 / Q-008 (hosting — Q-008 open), plan
tasks P0-03, P4-08, P5-01 to P5-04, P9-06.

---

## 0. Outcome — DECIDED 2026-12-26

**Option A adopted: PostgreSQL with PostGIS is the MVP search engine; no dedicated search
engine.**

- **Engine:** PostgreSQL alone, with the **PostGIS** extension for proximity. Category filtering
  (`SEARCH-001`), proximity (`SEARCH-002`), availability (`SEARCH-003`) and trust filtering
  (`SEARCH-004`, thresholds still Q-005) are SQL queries over the existing tables; results stay
  paginated. Text search, if needed, uses PostgreSQL built-ins.
- **Proximity:** coordinates already exist as `numeric(9,6)` columns
  (`provider_service_areas.center_lat/center_lon` with `radius_km`,
  `user_addresses.center_lat/center_lon`). The proximity filter uses PostGIS (`ST_DWithin` on a
  `geography` point); the search slice chooses the form — expression index or stored geography
  column — and, if a column is added, that is a schema **v1.3** decision. `radius_km` is the
  provider's declared area; the client's search radius is a query parameter.
- **PostGIS is enabled by migration** (extension creation) when the search slice lands, in dev,
  CI (Testcontainers) and production, so the proximity SQL is tested against the real extension.
  No spatial index exists in v1.2 (only `ix_provider_service_areas_provider`).
- **No dedicated search engine in the MVP:** no OpenSearch / Elasticsearch / Meilisearch /
  Typesense, no outbox-to-index synchronisation, no second datastore to operate.
- **No new table** is created by this answer: search and geo stay queries over existing tables
  (Q-013 discipline).
- **Re-evaluation triggers** (a new recorded decision, per scalability step 5, not a silent
  switch): query latency or throughput beyond the P9-06 budgets after PostgreSQL optimisation
  (step 4); relevance needs SQL cannot deliver (multi-criteria ranking, typo tolerance,
  synonyms, language-specific stemming); geo volume or extent beyond PostgreSQL/PostGIS index
  budgets.
- **Data protection:** search runs on data already held in the PostgreSQL database; it adds no
  transfer and no processor by itself (hosting stays governed by Q-004 / Q-008).

The rest of this brief is kept as the record of what was weighed.

---

## 1. What the question actually means

### 1.1 As written

From `OPEN_QUESTIONS.md`:

> **Q-011 | Search |** Is PostgreSQL/PostGIS sufficient for MVP search, or is a dedicated search
> engine required?

It blocked `P4-08` (USER-003 address and location) and `P5-02` (SEARCH-002 proximity filter).

### 1.2 What the pack already fixes

- `docs/06-features/search/README.md`: "Search providers by category, proximity, availability,
  trust and other approved filters." — "PostGIS is a likely extension when geospatial query
  requirements justify it; dedicated search infrastructure is not an MVP assumption."
- `docs/02-architecture/scalability.md`: progression — modular monolith, horizontal API
  scaling, Redis/cache/workers, "PostgreSQL optimization and replicas where justified",
  "Dedicated search if necessary", then targeted service extraction.
- **Schema v1.2** (Q-013 artifact): `provider_service_areas` stores `center_lat`, `center_lon`
  (`numeric(9,6)`) and `radius_km`; `user_addresses` stores `center_lat`, `center_lon`
  (coordinates only with explicit user consent); `provider_profiles.trust_score`,
  `provider_services` (`category_id`, `active`, `declared_competences`), `provider_availability`
  (`starts_at`, `ends_at`, `is_available`), `service_categories`, `reviews`. Indexes exist for
  `provider_services(category_id, active)` and `provider_availability(provider_id, starts_at)`;
  none is spatial.
- **Q-013 §6 gating matrix**: "Search & Geo | — (queries only) | Q-011 (PostGIS adequacy) |
  yes; no new tables until proven".
- **Q-013 / D-013**: the SQL artifact governs; a schema change needs a new decision and a
  version bump.

### 1.3 The options

| | Option | What it means | Assessment |
|---|---|---|---|
| **A — adopted** | **PostgreSQL + PostGIS** | Enable the PostGIS extension; proximity with `ST_DWithin` / geography and a spatial index; category, availability and trust filters in SQL; PostgreSQL text search if free text is needed | One datastore, one backup/restore path (P9-02), transactions and consistency for free, identical dev/CI/prod; the scale of the MVP is a regional services marketplace, not a web index; fits scalability steps 1–4 |
| **B** | **PostgreSQL without PostGIS** | Compute distance in application code (haversine) over `numeric` lat/lon | No extension to install, but no spatial index and no geo query in the database; proximity means scanning candidate providers; a rewrite is likely when P5-02 grows |
| **C** | **Dedicated search engine from the MVP** | OpenSearch / Elasticsearch / Meilisearch / Typesense, fed by the outbox | More relevance tooling, but a second datastore to operate, back up and secure, a sync pipeline and its lag, a new failure mode, and a processor to document; scalability puts it at step 5 "if necessary" and the search README says it is not an MVP assumption |

### 1.4 Recommendation

Option A. It keeps one source of truth (ADR-003), avoids premature operational cost
(scalability step 5, Q-013 "no new tables until proven") and still gives real geospatial
queries through the standard PostgreSQL extension. Revisit only on evidence, with the triggers
of §0.

### 1.5 What changes when it is answered

- `OPEN_QUESTIONS.md`: Q-011 → DECIDED; the "blocks" row becomes decided.
- `docs/06-features/search/README.md`: decision recorded.
- `requirements/backlog.md`: SEARCH-001 to SEARCH-004 reference the decision.
- Execution dossier and workbook: Q-011 row, P0-03 (closed), P4-08 and P5-02 unblocked.
- Schema: no change now; the search slice enables PostGIS by migration and adds the spatial
  index (schema v1.3 decision if a column is added).
- Still open next to it: Q-005, Q-006, Q-008, Q-009, Q-012.

### 1.6 Sources consulted (2026-12-26)

- `docs/06-features/search/README.md`, `docs/02-architecture/scalability.md`,
  `adr/ADR-003-database.md`.
- `nafa/db/schema/nafa_postgresql_schema_v1_corrige.sql` (v1.2) and
  `docs/04-data/q-013-data-model-v1-decision.md` §6.
- PostgreSQL documentation: PostGIS extension, `ST_DWithin`, geography types; PostgreSQL
  full-text search.

---

## 2. Restated so it can be answered

> **Q-011:** is PostgreSQL/PostGIS sufficient for MVP search, or is a dedicated search engine
> required?

One line per choice:

1. **Engine** — A (PostgreSQL + PostGIS) / B (PostgreSQL without PostGIS) / C (dedicated engine
   from the MVP): __________
2. **If A: PostGIS for proximity** — yes (extension + spatial index in the search slice) / no
   (haversine in code): __________
3. **Re-evaluation** — on evidence (latency beyond P9-06 budgets, relevance needs SQL cannot
   deliver, geo volume): yes / no: __________

---

## 3. One-line summary

**Recommendation: PostgreSQL with PostGIS for MVP search — proximity via `ST_DWithin` and a
spatial index, no dedicated engine until evidence requires it.**
