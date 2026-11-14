# ADR-014 — Repository layout and working directory

## Status
APPROVED — 2026-11-12. Recorded at project owner request ("définir le répertoire de travail où
seront stockées notre code"). It fixes where source lives; it changes no product rule, module
boundary or approved technology.

## Context
Through TASK-BE-009 the backend was generated directly inside the specification pack
(`NAFA_Engineering_Specification_Pack_v1.1/apps/backend/`). That location was never meant to hold
code: the pack's own `README.md` describes `apps/backend/` as "target backend application location;
specification only, no generated application source in this pack", and `PACK_METADATA.json` declares
the pack an `approved-engineering-baseline` with a change policy tracked in `CHANGELOG_v1.1.md`.
Keeping a Gradle build, a Docker image definition and 51 tests inside an approved baseline document
set makes every code change look like a change to the specification, and it left three problems:

1. **No repository root.** The pack is not a git repository, so the CI workflow authored in
   TASK-BE-009 has never been able to run.
2. **Build artifacts inside the specification.** `build/`, `.gradle/` and `.kotlin/` were sitting
   next to `adr/` and `docs/`.
3. **Scattered inputs.** The candidate PostgreSQL schema sat loose at the workspace root, outside
   any application, and the contracts were mixed into the pack with the documentation.

## Decision
The workspace is `C:\NAFA\NAFA_DEV_Env`. Inside it:

| Path | Role |
|---|---|
| `nafa/` | **Working directory for all code**, intended as the git repository root |
| `NAFA_Engineering_Specification_Pack_v1.1/` | Read-only specification reference (docs, ADRs, tasks, contracts origin) |
| `UX-Design/` | Design deliverables, not code |
| `.toolchain/` | Local JDK/Gradle used by builds; never committed |

Layout inside `nafa/`:

```text
nafa/
├── .github/workflows/backend-ci.yml   CI (was authored in the pack, moved unchanged)
├── apps/backend/                      Kotlin + Spring Boot backend
├── apps/admin/                        placeholder
├── apps/mobile/                       placeholder (Flutter, not started)
├── contracts/                         authoritative REST and event contracts
└── db/schema/                         candidate Data Model V1 artifact (Q-013, not yet approved)
```

Rules attached to this layout:

1. `contracts/` has **one** copy, here. The pack keeps its documentation references to
   `contracts/openapi.yaml` relative to the repository root; duplicating the file would guarantee
   drift. `OpenApiContractTest` resolves it by searching upward from `user.dir`, which still works
   because the file is now a direct parent of `apps/backend/`.
2. `db/schema/nafa_postgresql_schema_v1_corrige.sql` is **input material for Q-013**, not an
   approved schema. Nothing may be migrated from it until the decision is recorded and the artifact
   is marked `APPROVED` with a version and date (see `docs/04-data/q-013-data-model-v1-decision.md`).
3. Specification documents stay in the pack. Code documentation lives in `apps/backend/README.md`;
   the two are cross-referenced, never copied.
4. `./gradlew` remains the only build entry point, from `nafa/apps/backend`.
5. Build output, `.env`, secrets and `.toolchain/` are ignored by `nafa/.gitignore`.

## Consequences
- The CI workflow works as authored: its `working-directory: apps/backend` is relative to the
  repository root, which is now `nafa/`.
- Task statuses and reports in the pack still say `apps/backend/...`; that path now means
  `nafa/apps/backend/...`. The mapping is stated here once instead of rewriting every approved
  report.
- Since the pack is no longer the code root, its `apps/` directories were emptied of source: the
  specification returns to describing the target structure only.
- A git repository still has to be initialized in `nafa/` before the workflow can run on GitHub;
  this ADR records the intent, it does not create the repository.

## Reversal
Moving the code back into the pack, or splitting `contracts/` per application, requires a new
approved ADR.
