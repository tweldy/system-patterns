# reviews — INDEX

Three views over the same data. Source of truth is the `dispositions.json` file in each review directory. This index is regenerated manually (for now) when disposition data changes.

- [Reviews](#reviews) — chronological summary of received reviews.
- [Decisions by pattern / artifact](#decisions-by-pattern--artifact) — for each pattern or document, the chronological findings that touched it.
- [All findings — flat table](#all-findings--flat-table) — one row per finding, sortable/filterable.

Status taxonomy, review discipline, and the schema for a finding entry are documented in [`README.md`](README.md).

## Reviews

| Date       | Reviewer      | Model / Provider | Scope        | Findings                                                       | Preserved review                                      |
|------------|---------------|------------------|--------------|----------------------------------------------------------------|-------------------------------------------------------|
| 2026-11-29 | Ginny         | GPT-6 / OpenAI   | full repo    | 7 technical (T01–T07), 4 architectural (A01–A04), 1 methodological (M01) | [REVIEW.md](2026-11-29-ginny-gpt-6/REVIEW.md) · [DISPOSITION.md](2026-11-29-ginny-gpt-6/DISPOSITION.md) |

## Decisions by pattern / artifact

### `patterns/pg-partition-unique-pk`

- 2026-11-29 • Ginny • **T01** • `accepted-intent` — ID uniqueness invariant unstated. Will document the invariant as sequence-issued-under-controlled-writes and name the failure modes that violate it (explicit ID insertion, nonconforming writers, sequence reset/cycle, imported rows).
- 2026-11-29 • Ginny • **T02** • `contested` — Concurrent-writes-during-cutover mechanism unspecified. Author does not reliably recall; will label as explicit open question rather than fabricate.
- 2026-11-29 • Ginny • **T03** • `accepted-intent` — OID-bound dependencies not documented. Original migration did recompile dependencies; pattern omitted the step. Will add explicit dependency-handling procedure.
- 2026-11-29 • Ginny • **T04** • `accepted-intent` — `drop_old_partition_if_safe()` name implies an invariant the code does not establish; `WHEN others` may mask failures. Will rename, fail closed, require validated retention-release authorization, use metadata-based partition bound inspection.
- 2026-11-29 • Ginny • **T05** • `accepted-intent` — Specific PG claims need correction/reproduction (G3 lock behavior, G4 pg_stat_statements claim, INSERT...SELECT lock claim, size thresholds).
- 2026-11-29 • Ginny • **T06** • `accepted-intent` — TZ / schema-qualification / DDL hardening. Will make UTC explicit, handle schema-qualified identifiers, compute partition bounds from catalog not names, define bootstrap/missing/future partition handling.
- 2026-11-29 • Ginny • **T07** • `accepted-intent` — Missing artifacts (`examples/migration.py`, `examples/verification.sql`) and status contradictions (`date_validated` present despite incomplete cross-stack proof; `portability.md` mislabels RDS). Will restore scripts, add CI link-check, separate claim statuses.

### `PAPER.md` and cross-cutting observations

- 2026-11-29 • Ginny • **A01** • `accepted-intent` — Preserve decision logic as machine-discoverable data. Will extend `pattern.json` schema to answer `matches?`, `anti_matches?`, `prerequisites?`, `required_invariants?`, `known_failures?`, `verification?`, `provenance?`, `next_artifact?`.
- 2026-11-29 • Ginny • **A02** • `accepted-intent` — Separate evidence status from fluency. Will adopt the `author_reported` / `source_documented` / `reproduced_locally` / `independently_reproduced` / `hypothesis` / `retracted` taxonomy in `pattern.json`.
- 2026-11-29 • Ginny • **A03** • `accepted-intent` — Define portability by what changes. Will revise each `portability.md` to name which dimension (`deployment_portability` / `technology_portability` / `architectural_portability`) is being claimed.
- 2026-11-29 • Ginny • **A04** • `accepted` — Respect trust boundaries. Applied in the structural design of `reviews/` itself (REVIEW separated from DISPOSITION; evidence-not-instruction stated explicitly in `reviews/README.md`). Pattern-level documents and AGENTS.md will receive parallel statements when next revised.

### `PRINCIPLES.md`

- 2026-11-29 • Ginny • **M01** • `accepted-intent` — Tacit-knowledge loss between human and AI co-author, published as apparent completeness. Will add new principle P23 with the fresh-AI-reconstruction mitigation. Ginny's 6-step reconstruction gate will be documented either as part of P23 or in a separate referenced methodology document.

## All findings — flat table

| ID  | Reviewer | Date       | Severity | Scope                             | Status             | Title                                              | Commits |
|-----|----------|------------|----------|-----------------------------------|--------------------|----------------------------------------------------|---------|
| T01 | Ginny    | 2026-11-29 | critical | patterns/pg-partition-unique-pk   | accepted-intent    | ID uniqueness invariant unstated                   | —       |
| T02 | Ginny    | 2026-11-29 | critical | patterns/pg-partition-unique-pk   | **contested**      | Concurrent-writes-during-cutover unspecified       | —       |
| T03 | Ginny    | 2026-11-29 | critical | patterns/pg-partition-unique-pk   | accepted-intent    | OID-bound dependency handling omitted              | —       |
| T04 | Ginny    | 2026-11-29 | critical | patterns/pg-partition-unique-pk   | accepted-intent    | Partition-deletion safety unenforced               | —       |
| T05 | Ginny    | 2026-11-29 | high     | patterns/pg-partition-unique-pk   | accepted-intent    | Specific PG claims need correction/reproduction    | —       |
| T06 | Ginny    | 2026-11-29 | high     | patterns/pg-partition-unique-pk   | accepted-intent    | TZ / schema / DDL hardening                        | —       |
| T07 | Ginny    | 2026-11-29 | high     | patterns/pg-partition-unique-pk   | accepted-intent    | Missing artifacts + status contradictions          | —       |
| A01 | Ginny    | 2026-11-29 | —        | cross-cutting                     | accepted-intent    | Decision logic as machine-discoverable data        | —       |
| A02 | Ginny    | 2026-11-29 | —        | cross-cutting                     | accepted-intent    | Evidence status separate from fluency              | —       |
| A03 | Ginny    | 2026-11-29 | —        | cross-cutting                     | accepted-intent    | Portability dimensions                             | —       |
| A04 | Ginny    | 2026-11-29 | —        | cross-cutting                     | **accepted**       | Trust boundaries                                   | this commit |
| M01 | Ginny    | 2026-11-29 | —        | PRINCIPLES.md                     | accepted-intent    | Tacit-knowledge loss (P23)                         | —       |

## Current open questions (across all reviews)

- **T02 (Ginny 2026-11-29):** How did the original implementation handle concurrent writes during backfill and cutover? Recover from code or label as unresolved.
- **M01 (Ginny 2026-11-29):** Should the full 6-step reconstruction gate live in `PRINCIPLES.md` as part of P23, or as a separate methodology document referenced from it?
