# Search & Geo

Search providers by category, proximity, availability, trust and other approved filters.

## Engine (Q-011, decided 2026-12-26)

Record: `q-011-search-engine-decision.md`.

- **PostgreSQL + PostGIS** is the MVP search engine; **no dedicated search engine** (no
  OpenSearch / Elasticsearch / Meilisearch / Typesense, no sync pipeline) in the MVP.
- **Category, availability and trust filters** (`SEARCH-001`, `SEARCH-003`, `SEARCH-004`) are SQL
  queries over the existing tables; trust thresholds stay in Q-005.
- **Proximity** (`SEARCH-002`) uses PostGIS `ST_DWithin` on an indexed geography point, built
  from the existing `numeric(9,6)` coordinates (`provider_service_areas.center_lat/center_lon`,
  `user_addresses.center_lat/center_lon`); the search slice chooses expression index or stored
  geography column — a schema v1.3 decision if a column is added. `radius_km` is the provider's
  declared area; the client's search radius is a query parameter.
- **PostGIS is enabled by migration** when the search slice lands (dev, CI Testcontainers,
  production); no spatial index exists in v1.2.
- **No new table** is created by this decision; text search uses PostgreSQL built-ins.
- **Re-evaluate** (scalability step 5, on evidence only): latency/throughput beyond the P9-06
  budgets after PostgreSQL optimisation, relevance needs SQL cannot deliver, geo volume beyond
  index budgets.
