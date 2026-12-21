# reviews — INDEX

Three views over the same data. Source of truth is the `dispositions.json` file in each review directory. This index is regenerated manually (for now) when disposition data changes.

- [Reviews](#reviews) — chronological summary of received reviews.
- [Decisions by pattern / artifact](#decisions-by-pattern--artifact) — for each pattern or document, the chronological findings that touched it.
- [All findings — flat table](#all-findings--flat-table) — one row per finding, sortable/filterable.
- [Deferred items](#deferred-items) — pointer to `FUTURE_VERSIONS.md` for items scoped out of the current version.

Status taxonomy, review discipline, and the schema for a finding entry are documented in [`README.md`](README.md).

## Reviews

| Date       | Reviewer      | Model / Provider | Scope        | Findings                                                       | Preserved review                                      |
|------------|---------------|------------------|--------------|----------------------------------------------------------------|-------------------------------------------------------|
| 2026-11-29 | Ginny         | GPT-6 / OpenAI   | full repo    | 7 technical (T01–T07), 4 architectural (A01–A04), 1 methodological (M01) | [REVIEW.md](2026-11-29-ginny-gpt-6/REVIEW.md) · [DISPOSITION.md](2026-11-29-ginny-gpt-6/DISPOSITION.md) |

## Decisions by pattern / artifact

### `patterns/pg-partition-unique-pk`

- 2026-11-29 • Ginny • **T01** • `accepted-intent` — ID uniqueness invariant unstated. Will document the invariant as sequence-issued-under-controlled-writes and name the failure modes that violate it (explicit ID insertion, nonconforming writers, sequence reset/cycle, imported rows).
- 2026-11-29 • Ginny • **T02** • `deferred` — Concurrent-writes-during-cutover mechanism unspecified. Pattern scope reduced to offline-migration-only in this version; live-migration consideration preserved in [`FUTURE_VERSIONS.md`](../FUTURE_VERSIONS.md) with Ginny's prescription retained verbatim.
- 2026-11-29 • Ginny • **T03** • `accepted-intent` — OID-bound dependencies not documented. Original migration did recompile dependencies; pattern omitted the step. Will add explicit dependency-handling procedure.
- 2026-11-29 • Ginny • **T04** • `accepted-intent` — `drop_old_partition_if_safe()` name implies an invariant the code does not establish; `WHEN others` may mask failures. Will rename, fail closed, require validated retention-release authorization, use metadata-based partition bound inspection.
- 2026-11-29 • Ginny • **T05** • `accepted-intent` — Specific PG claims need correction/reproduction. G3 will be rewritten; **G4 will be retracted** (unsupported, retract rather than reproduce); INSERT...SELECT claim corrected; size thresholds relabeled as heuristics.
- 2026-11-29 • Ginny • **T06** • `accepted-intent` — TZ / schema-qualification / DDL hardening. Will make UTC explicit, handle schema-qualified identifiers, compute partition bounds from catalog not names, define bootstrap/missing/future partition handling.
- 2026-11-29 • Ginny • **T07** • `accepted-intent` — Missing artifacts (`examples/migration.py`, `examples/verification.sql`) and status contradictions. Will restore scripts, add CI link-check, separate claim statuses, correct RDS mislabel.

### `PAPER.md` and cross-cutting observations

- 2026-11-29 • Ginny • **A01** • `accepted-intent` — Preserve decision logic as machine-discoverable data. **Partial:** minimal schema now (3-4 fields `pg-partition-unique-pk` actually needs); full 8-field schema preserved in [`FUTURE_VERSIONS.md`](../FUTURE_VERSIONS.md), revisit when 3-4 patterns exist.
- 2026-11-29 • Ginny • **A02** • `accepted-intent` — Separate evidence status from fluency. Adopt Ginny's 6-level taxonomy **verbatim** (`author_reported`, `source_documented`, `reproduced_locally`, `independently_reproduced`, `hypothesis`, `retracted`). Downbucketing is lossless, upbucketing is lossy — start granular.
- 2026-11-29 • Ginny • **A03** • `accepted-intent` — Define portability by what changes. Adopt three dimensions, namespaced for brevity as `portability.deployment`, `portability.technology`, `portability.architectural`.
- 2026-11-29 • Ginny • **A04** • `accepted` — Respect trust boundaries. Applied in the structural design of `reviews/` itself (`fc1adca`). Pattern-level documents and AGENTS.md will receive parallel statements when next revised.

### `PRINCIPLES.md`

- 2026-11-29 • Ginny • **M01** • `accepted-intent` — Tacit-knowledge loss between human and AI co-author, published as apparent completeness. **Partial:** P23 adopted now (principle + fresh-AI-reconstruction mitigation as *recommended*); full 6-step gate as *required* pre-publication process preserved in [`FUTURE_VERSIONS.md`](../FUTURE_VERSIONS.md), revisit after running the gate once on `pg-partition-unique-pk`.

## All findings — flat table

| ID  | Reviewer | Date       | Severity | Scope                             | Status             | Resolution                            | Title                                              | Commits |
|-----|----------|------------|----------|-----------------------------------|--------------------|---------------------------------------|----------------------------------------------------|---------|
| T01 | Ginny    | 2026-11-29 | critical | patterns/pg-partition-unique-pk   | accepted-intent    | resolved (planned)                    | ID uniqueness invariant unstated                   | —       |
| T02 | Ginny    | 2026-11-29 | critical | patterns/pg-partition-unique-pk   | **deferred**       | **unresolved (scoped out)**           | Concurrent-writes-during-cutover unspecified       | —       |
| T03 | Ginny    | 2026-11-29 | critical | patterns/pg-partition-unique-pk   | accepted-intent    | resolved (planned)                    | OID-bound dependency handling omitted              | —       |
| T04 | Ginny    | 2026-11-29 | critical | patterns/pg-partition-unique-pk   | accepted-intent    | resolved (planned)                    | Partition-deletion safety unenforced               | —       |
| T05 | Ginny    | 2026-11-29 | high     | patterns/pg-partition-unique-pk   | accepted-intent    | resolved (planned; G4 by retraction)  | Specific PG claims need correction/reproduction    | —       |
| T06 | Ginny    | 2026-11-29 | high     | patterns/pg-partition-unique-pk   | accepted-intent    | resolved (planned)                    | TZ / schema / DDL hardening                        | —       |
| T07 | Ginny    | 2026-11-29 | high     | patterns/pg-partition-unique-pk   | accepted-intent    | resolved (planned)                    | Missing artifacts + status contradictions          | —       |
| A01 | Ginny    | 2026-11-29 | —        | cross-cutting                     | accepted-intent    | resolved partial + future-versions    | Decision logic as machine-discoverable data        | —       |
| A02 | Ginny    | 2026-11-29 | —        | cross-cutting                     | accepted-partial   | resolved (P24 principle; schema in pg-split)  | Evidence status separate from fluency       | `eec80ca` |
| A03 | Ginny    | 2026-11-29 | —        | cross-cutting                     | accepted-partial   | resolved (P25 principle; schema in pg-split)  | Portability dimensions                      | `f614a3f` |
| A04 | Ginny    | 2026-11-29 | —        | cross-cutting                     | **accepted**       | **resolved by structure**             | Trust boundaries                                   | `fc1adca` |
| M01 | Ginny    | 2026-11-29 | —        | PRINCIPLES.md                     | accepted-partial   | resolved partial + future-versions    | Tacit-knowledge loss (P23)                         | `0a27b13` |

## Deferred items

See [`FUTURE_VERSIONS.md`](../FUTURE_VERSIONS.md) at repository root for items scoped out of the current version with reviewer proposals preserved. Current entries:

- Live-migration mechanism for `pg-partition-unique-pk` *(from T02)*
- Full `pattern.json` machine-discoverability schema *(from A01)*
- Full 6-step reconstruction gate as a required pre-publication process *(from M01)*
- Controlled evaluation of consumption formats (four-arm study) *(from Ginny's "Later controlled evaluation" section)*
- Vendor-lock-in-avoidance patterns *(TJ 2026-12-08 author observation)*
