# Pattern catalog

Patterns are published in their own repositories so they can be adopted à la carte. This file is the index — a pointer to each pattern repo plus the layer it operates in.

The `system-patterns` repository holds the methodology framework (`PAPER.md`, `PRINCIPLES.md`), the review-and-disposition infrastructure (`reviews/`), and this catalog. The `patterns/template/` subdirectory in this repo is a shared scaffold for authors starting new pattern repos.

## Layers

Patterns are organized in a composable architecture. Users assemble a working system by picking one pattern from each applicable layer that fits their environment.

- **Layer 0 — Database infrastructure.** Table shapes, partitioning strategies, metadata-driven schema management. Not pipeline-specific; the foundation that capture-layer patterns build on.
- **Layer 1 — Capture.** Source → event stream. Trigger-based CDC, WAL-based CDC, log-based CDC, external CDC agents.
- **Layer 2 — Ingest.** Event stream → durable analytics store (typically Iceberg on S3-compatible object storage).
- **Layer 3 — Consume.** Durable analytics store → vendor-specific compute (DuckDB/MotherDuck, Polars, Databricks, Snowflake, Spark, whatever).

Patterns in one layer declare how they interface with adjacent layers. A capture pattern names the event shape it produces; an ingest pattern names the event shape it consumes. Composability is this coherence of interfaces across layer boundaries.

## Catalog

### Layer 0 — Database infrastructure

| Pattern | Repo | Status |
|---|---|---|
| Partition a non-partitioned table with unique PK (PostgreSQL) | [`tweldy/pg-partition-unique-pk`](https://github.com/tweldy/pg-partition-unique-pk) | **early-draft, revision pending** (T01-T07 from 2026-11-29 review) |
| Metadata-driven multi-tenant partition management (PostgreSQL) | [`tweldy/pg-partition-mgmt`](https://github.com/tweldy/pg-partition-mgmt) | **empty — content pending** (design captured in [`FUTURE_VERSIONS.md`](../FUTURE_VERSIONS.md)) |

### Layer 1 — Capture

| Pattern | Repo | Status |
|---|---|---|
| Trigger-based CDC emitting JSON events (PostgreSQL) | [`tweldy/pg-cdc-triggers`](https://github.com/tweldy/pg-cdc-triggers) | **scaffolding only** (README + LICENSE; pattern content pending) |

*(Also planned: `sqlserver-cdc-triggers`, `pg-cdc-wal`, `sqlserver-native-cdc`.)*

### Layer 2 — Ingest

*(No patterns published yet. Planned: `events-to-iceberg` — Python worker, PyIceberg, S3-compatible object storage, filesystem catalog.)*

### Layer 3 — Consume

*(No patterns published yet. Planned: `iceberg-to-motherduck`, `iceberg-to-polars`, `iceberg-to-databricks`.)*

### Operational / cross-cutting candidates

*(Captured in [`FUTURE_VERSIONS.md`](../FUTURE_VERSIONS.md) at repo root pending draft.)*

- **Default partition as failsafe** — small focused pattern for time-partitioned tables with external partition-create jobs.
- **Gated retention with downstream verification** — source retention bounded by downstream durability confirmation. Generalizes beyond CDC.

## Working with patterns from the catalog

**To adopt a pattern:**

1. Clone the pattern's repo (not this one).
2. Read its `README.md`, then `PATTERN.md`, then `gotchas.md`.
3. Verify the pattern applies to your problem via its `pattern.json` `applies_when` / `anti_matches` fields.
4. Copy the pattern scaffolding (DDL, scripts, examples) into your project, adapt placeholders to your environment.
5. Run the pattern's verification steps before relying on it.

**To contribute a new pattern:**

1. Copy `patterns/template/` from this repo into a new repo named per the pattern's layer and problem shape.
2. Fill in `PATTERN.md`, `pattern.json`, `gotchas.md`, `portability.md`, `examples/`, `README.md`.
3. Follow the methodology in this repo's `PRINCIPLES.md` (especially P14-P25) and `CONTRIBUTING.md`.
4. Publish the repo, submit a PR against this `INDEX.md` adding an entry.
5. Reviews of your pattern land in the pattern's own `reviews/` directory (not this repo's `reviews/`, which is scoped to cross-cutting methodology reviews).
