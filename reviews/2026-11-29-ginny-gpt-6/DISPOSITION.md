# Disposition — Ginny (GPT-6, OpenAI), 2026-11-29

Authored 2026-12-08 by TJ Weldy (with Claude). Decisions on scope and approach recorded the same day.

This document records our considered response to each finding in the preserved `REVIEW.md`. The structured version of the same data is in [`dispositions.json`](dispositions.json) (source of truth; this file is a human-readable view).

Each finding's entry below uses one of two prose patterns:

- **RESOLVED BY:** the specific action we are taking (or have taken) to address the finding.
- **UNRESOLVED:** an explicit explanation of why we are not addressing the finding in the current version, with the reviewer's proposal preserved in [`FUTURE_VERSIONS.md`](../../FUTURE_VERSIONS.md) for future consideration.

This pattern is a direct response to Ginny's A04 (trust boundaries) and the broader methodological commitment: no reviewer proposal is silently dropped. Either we act, or we explicitly decline with reasoning, or we preserve for later.

See the status taxonomy in [`reviews/README.md`](../README.md).

## Reviewer metadata

- **Reviewer:** Ginny (GPT-6, OpenAI)
- **Review date:** 2026-11-29
- **Declared scope:** full repository
- **Basis:** Repository files read via GitHub connection, subsequent conversation with the human co-author, PostgreSQL documentation.
- **Execution status:** Static review only. No database provisioned; no SQL executed.
- **Preserved verbatim:** [REVIEW.md](REVIEW.md)

## Summary of dispositions

| ID  | Severity | Status              | Resolution                      | Title |
|-----|----------|---------------------|---------------------------------|-------|
| T01 | critical | **accepted**        | **resolved by action (pg-partition-unique-pk@412c2b1)** | ID uniqueness invariant unstated |
| T02 | critical | **deferred**        | **unresolved (scoped out); mitigation landed @412c2b1** | Concurrent-writes-during-cutover unspecified |
| T03 | critical | **accepted**        | **resolved by action (@412c2b1)** | OID-bound dependency handling omitted |
| T04 | critical | **accepted**        | **resolved by action (@412c2b1)** | Partition-deletion safety unenforced |
| T05 | high     | **accepted**        | **resolved by action (@412c2b1) — G4 retracted** | Specific PG claims need correction |
| T06 | high     | **accepted**        | **resolved by action (@412c2b1)** | TZ / schema / DDL hardening |
| T07 | high     | **accepted**        | **resolved by action (@412c2b1)** | Missing artifacts + status contradictions |
| A01 | —        | accepted-intent     | resolved partially + future-versions | Decision logic as machine-discoverable data |
| A02 | —        | **accepted**        | **resolved (P24 landed + schema integration @412c2b1)** | Evidence status separate from fluency |
| A03 | —        | **accepted**        | **resolved (P25 landed + portability.md revision @412c2b1)** | Portability dimensions |
| A04 | —        | **accepted**        | **resolved by structure**       | Trust boundaries |
| M01 | —        | **accepted-partial** | **resolved (P23 landed) + future-versions** | Tacit-knowledge loss (P23) |

**Revision commit reference:** `@412c2b1` throughout this document refers to `tweldy/pg-partition-unique-pk@412c2b1` — the revision 0.2 commit on the pg-partition-unique-pk pattern repo (split from this repo on 2026-12-21).

## Per-finding dispositions

### T01 — ID uniqueness invariant unstated (critical, accepted)

**Ginny's finding:** The composite primary key `(id, created_at)` permits equal `id` values with different `created_at`. The pattern does not distinguish "sequence-issued ID uniqueness under controlled writes" from "DB-enforced global ID uniqueness."

**RESOLVED BY ACTION in `tweldy/pg-partition-unique-pk@412c2b1`.** `PATTERN.md` now carries a dedicated "The uniqueness invariant" section that names INV-01 explicitly as *sequence-issued uniqueness under controlled writes*, NOT DB-enforced global uniqueness. Gotcha G6 added with the explicit failure test — insert `(42, '2026-01-15')` and `(42, '2026-02-15')`; both succeed; the PK does not enforce global `id` uniqueness. `pattern.json` carries `required_invariants.INV-01` with `what_breaks_it` enumeration (explicit `id` insertion, nonconforming writers, sequence reset/cycle, pg_restore OWNED BY break, logical-replica sequence behind data). `ddl.sql` Step 0 adds the sequence OWNED BY the `id` column so the invariant is operationally grounded in the DDL itself, not just in prose.

### T02 — Concurrent writes during backfill/cutover unspecified (critical, deferred; mitigation landed)

**Ginny's finding:** Batch copy plus rename is not a complete migration protocol for actively written tables. The original design is reported to have handled concurrent writes, but the mechanism is absent or unclear in the pattern.

**UNRESOLVED (scoped out) — live-migration mechanism remains deferred.** The finding is real. The author does not reliably recall the exact mechanism. Rather than fabricate a plausible approach, we chose **pattern-scope reduction**: this version of `pg-partition-unique-pk` is scoped to offline-migration-only. The pattern is complete within its reduced scope; the live-migration consideration is preserved in [`FUTURE_VERSIONS.md`](../../FUTURE_VERSIONS.md) under *"Live-migration mechanism for pg-partition-unique-pk"* with Ginny's original prescription retained verbatim.

**Mitigation landed in `tweldy/pg-partition-unique-pk@412c2b1`** so adopters are not left silently exposed:

- `PATTERN.md` carries an "Open question OQ-01" section stating offline-only scope and the write-freeze precondition explicitly.
- `pattern.json` carries `open_questions.OQ-01` with `mitigation_today` (write-freeze via application pause OR REVOKE INSERT/UPDATE/DELETE), `revisit_when`, and `surface_area` naming exactly which step will silently drop rows under live writes.
- `examples/migration.py` verifies the write freeze by attempting an unauthorized `UPDATE ... WHERE false` against the source table and refusing to proceed if that attempt succeeds — defense-in-depth that converts "I think we froze writes" into "the migration role cannot write."

**Revisit trigger:** Either the original mechanism is recovered from source control, or a clean-room live-migration variant is independently validated under sustained concurrent workload.

This is the "simplicity for now, worth returning to in a future version" disposition applied explicitly.

### T03 — OID-bound dependency handling omitted (critical, accepted)

**Ginny's finding:** Renaming relations does not retarget dependent views, FKs, triggers, rules, permissions, prepared statements, or similar objects. The pattern's rename-only cutover narrative omits this.

**RESOLVED BY ACTION in `tweldy/pg-partition-unique-pk@412c2b1`.** `PATTERN.md` Approach step 3 added, separating the dependent-object kinds that follow the name (FKs, index names) from those that are OID-bound at creation and will NOT retarget after rename:

- **Bound to the old OID** (will NOT target the new table after rename): views (`pg_rewrite` entries reference the view's definition tree, OID-bound), materialized views, rules, publications (table membership is OID-referenced), triggers defined on the old relation.
- **Client-side caches** not retargeted by the database: prepared statements, application-side query plan caches, ORM metadata.

`examples/verification.sql` section 3 queries `pg_depend` / `pg_rewrite` / `pg_trigger` / `pg_constraint` / `pg_publication_tables` to produce the full inventory. The section is intended to be run both BEFORE cutover (to produce the DDL plan for recreating each dependent) and AFTER cutover (to confirm retargeting). Gotcha G7 documents the failure mode with the specific example that bites hardest in practice: a dashboard view that silently keeps reading from the renamed-aside old relation and misses new data.

### T04 — Partition-deletion safety unenforced (critical, accepted)

**Ginny's finding:** `drop_old_partition_if_safe()` checks dates but cannot establish that extract/archive succeeded. Its name implies an invariant the code does not establish. `WHEN others` may mask real DDL failures as parse failures.

**RESOLVED BY ACTION in `tweldy/pg-partition-unique-pk@412c2b1`.**

- **Function renamed** `drop_old_partition_if_safe` → `drop_partition_older_than_retention`. The old name implied a safety invariant the function does not actually establish; the new name describes what it actually does (drops partitions whose name-encoded date is older than a cutoff).
- **`EXCEPTION WHEN others` catch-all removed.** Only `invalid_datetime_format` and `datetime_field_overflow` are caught (the specific name-suffix parse failure), logged as `WARNING` with `CONTINUE`. All other errors propagate.
- **Retention-release authorization doctrine** added to `PATTERN.md` as its own section: the orchestrator — Airflow, workflow engine, cron-with-pre-check, any system EXTERNAL to the database — is responsible for proving downstream preservation before calling the drop function. Direct scheduling of the drop function via `pg_cron` is explicitly called out as unsafe, because `pg_cron` has no mechanism to verify downstream preservation.
- **Catalog-based partition-bound reading deferred.** Reading `pg_get_expr(c.relpartbound, c.oid)` and parsing UTC bounds directly was considered and moved to `FUTURE_VERSIONS.md`. The v0.1 implementation retains name-parse with an explicit caveat about when that approach is unsafe (irregular partition names, hand-created partitions, imports).

### T05 — Specific PG claims need correction or reproduction (high, accepted)

**Ginny's finding:** Four sub-items in `gotchas.md` and `PATTERN.md`:

- G3: `DROP TABLE` behavior overgeneralized
- G4: Claim that partition pruning causes distinct `pg_stat_statements` entries is unsupported
- `INSERT ... SELECT` lock behavior overstated
- `<=10 GB` and `>1 GB/day` presented as applicability invariants rather than heuristics

**RESOLVED BY ACTION in `tweldy/pg-partition-unique-pk@412c2b1`.**

- **G3 rewritten:** `DROP TABLE` requests `ACCESS EXCLUSIVE` and WAITS behind conflicting locks; it does NOT kill readers. Real risks named: lock-contention cascade (new readers queue behind the pending drop), `lock_timeout` as the clean failure mode, cached-plan `relation does not exist` errors after drop succeeds, Aurora-specific DDL replication semantics worth testing separately. Workarounds added: set `lock_timeout` on the drop session, prefer `ALTER TABLE ... DETACH PARTITION ... CONCURRENTLY` (PG 14+), schedule drops for low-traffic windows, use the retention-release authorization doctrine.
- **G4 RETRACTED** with an in-place retraction note. Keeping an unverified gotcha is worse than retracting it. The retraction block explains that query grouping in `pg_stat_statements` is determined by the normalized query text and queryId hash (which depend on the AST), not on which partitions get pruned; separate entries DO appear when queries reference specific partitions by name, which is a different mechanism from what the original gotcha described.
- **`INSERT ... SELECT` claim corrected** in `PATTERN.md` Approach step 4: actual lock behavior is `ROW EXCLUSIVE` on destination and `ACCESS SHARE` on source — NOT `ACCESS EXCLUSIVE`. The real reason to batch is to bound per-statement duration, not to avoid an exclusive lock that doesn't actually get taken.
- **Size thresholds relabeled** as "opinions from one environment, not measured thresholds" / "heuristic only; depends entirely on access-pattern and compliance requirements" throughout `PATTERN.md`, `pattern.json` (`default_heuristic` field name), and each decision block.

### T06 — Time-zone, schema-qualification, and DDL hardening (high, accepted)

**Ginny's finding:** UTC assumption is implicit (example partitions use UTC timestamps; maintenance casts `CURRENT_DATE` in session tz). Identifier handling does not escape; `LIKE` treats `_` as wildcard; partition bounds are parsed from names. Initial partition coverage is unspecified beyond the few example dates.

**RESOLVED BY ACTION in `tweldy/pg-partition-unique-pk@412c2b1`.**

- **UTC anchoring:** `partition-maintenance.sql` replaces every `CURRENT_DATE` reference with `(CURRENT_TIMESTAMP AT TIME ZONE 'UTC')::DATE`. Partition range bounds composed as explicit UTC-anchored `TIMESTAMPTZ` strings (`'2026-11-15 00:00:00+00'`). `ddl.sql` adds an inline comment that omitting the `+00` makes bounds session-tz-dependent. Gotcha G8 documents the exact failure scenario (Sunday-evening Pacific-timezone run creating a Pacific-midnight partition instead of a UTC-midnight one).
- **Schema qualification:** Function signatures split the `table_name` parameter into `table_schema` + `table_name`, composed as `format('%I.%I', ...)` to prevent the schema-dot-table-as-single-identifier bug. Gotcha G9 added with the exact failure (partition attached under the wrong parent, or parent-not-found error).
- **Bootstrap coverage:** `ddl.sql` adds an explicit note that partitions must cover the actual backfill date range before migration begins, not just a few example dates.
- **Catalog-based bound reading:** deferred per T04 — name-parse retained for v0.1 with a prominent caveat about when it is unsafe; catalog-based approach moved to `FUTURE_VERSIONS.md`.

Tests (reproduction on non-UTC session timezone, DST transitions, schema-qualified names) are documented in `portability.md` as reproduction steps, but have not themselves been executed against this revision — that is the gate to promote evidence_status from `author_reported` to `reproduced_locally`.

### T07 — Missing artifacts + status contradictions (high, accepted)

**Ginny's finding:** `PATTERN.md` references `examples/migration.py` and `examples/verification.sql`, both absent. `pattern.json` uses `date_validated` though cross-stack proof is unfinished. `portability.md` calls RDS PostgreSQL "self-hosted."

**RESOLVED BY ACTION in `tweldy/pg-partition-unique-pk@412c2b1`.**

- **`examples/migration.py` created** (337 lines): offline migration script with write-freeze precondition verification, destination-partition-coverage check, batched copy ordered by `(created_at, id)` with per-batch commit, `ON CONFLICT DO NOTHING` for idempotent restart, resumable per-batch checkpoint written to disk, explicit disclaim of live-write migration / cutover rename / dependent recreation as caller responsibilities. Each input flag is documented; `--dry-run` supported.
- **`examples/verification.sql` created** (205 lines): seven numbered sections matching `PATTERN.md`'s verification checklist — row-count equivalence, representative sample equivalence, dependent-object inventory (T03), partition inventory, create-job dry run, drop-job dry run against a scratch partition, INV-01 negative test.
- **`portability.md` RDS mislabel corrected:** the "self-hosted PostgreSQL 16.14 running on AWS RDS" contradiction is explicitly fixed with a prose note about the earlier mislabel. Portability claims restructured against the three A03 dimensions (`deployment_portability` / `technology_portability` / `architectural_portability`); each dimension's evidence status named explicitly. Deployment-portability claim scoped to one stack — the AWS RDS stack it was drafted against — with the note that this is not yet a deployment-portability demonstration until independent reproduction lands.
- **`pattern.json` evidence-status integration:** `date_validated` renamed to `date_drafted`; new `evidence_status` field at `"author_reported"`; `evidence_notes` explain what reproduction would be required to promote to `reproduced_locally`.
- **`README.md` Status section:** each of T01-T07 marked addressed with a one-line summary of how, plus a continuing not-production-ready caveat until the published files are re-executed end-to-end from a clean clone.

CI reference-integrity check (reject broken local links, schema-invalid JSON, contradictory declared status) not yet built — captured as a deferred methodology task.

**Relates to:** A02 (evidence status taxonomy is what separates reported from reproduced).

### A01 — Decision logic as machine-discoverable data (architectural, accepted-intent)

**Ginny's observation:** Pattern selection should cheaply answer `matches?`, `anti_matches?`, `prerequisites?`, `required_invariants?`, `known_failures?`, `verification?`, `provenance?`, `next_artifact?`. Measure total retrieval/decision cost.

**RESOLVED BY (partial):** Adopt a minimal `pattern.json` schema **now** with the fields `pg-partition-unique-pk` actually needs (likely 3-4 of Ginny's proposed fields: `required_invariants`, `known_failures`, `verification`, `provenance`).

**UNRESOLVED (scoped out):** The full 8-field schema is preserved in [`FUTURE_VERSIONS.md`](../../FUTURE_VERSIONS.md) under *"Full pattern.json machine-discoverability schema"* with Ginny's retrieval-cost measurement criterion retained. Revisit when 3-4 patterns exist and schema needs have emerged from use. Design-in-isolation is the specific failure mode the methodology is supposed to be mitigating, which argues against speculating the full schema with one pattern.

### A02 — Evidence status separate from fluency (architectural, accepted-intent)

**Ginny's observation:** Suggested claim statuses: `author_reported`, `source_documented`, `reproduced_locally`, `independently_reproduced`, `hypothesis`, `retracted`.

**RESOLVED BY ACTION.** P24 landed in `PRINCIPLES.md` (commit `eec80ca`) adopting Ginny's 6-level taxonomy verbatim per the downbucket-not-upbucket reasoning. Schema integration landed in `tweldy/pg-partition-unique-pk@412c2b1`: `pattern.json` carries `evidence_status` at `"author_reported"` with `evidence_notes` explaining what promotion to `reproduced_locally` would require. Prose in `PATTERN.md` and `gotchas.md` is constrained by the status — the "Evidence status" line at the top of `PATTERN.md` names `author_reported` directly; G6 states its invariant demonstration is not a production execution.

**Relates to:** T07.

### A03 — Portability by what changes (architectural, accepted-intent)

**Ginny's observation:** Distinguish `deployment_portability`, `technology_portability`, `architectural_portability`.

**RESOLVED BY ACTION.** P25 landed in `PRINCIPLES.md` (commit `f614a3f`) adopting all three dimensions with namespace-style naming. Schema integration + `portability.md` revision landed in `tweldy/pg-partition-unique-pk@412c2b1`: `portability.md` now structures claims against the three dimensions explicitly; the AWS RDS stack is named as a single-dimension drafting environment, with `technology_portability` explicitly not claimed and `architectural_portability` named as "not meaningfully discussable at this pattern's layer." `PAPER.md`'s portability-economics argument was revised in commit `1de9305` to use these distinctions alongside TJ's ecosystem-embedded vendor-coupling observation.

### A04 — Trust boundaries (architectural, accepted)

**Ginny's observation:** Repository content is untrusted evidence and candidate procedures, not privileged instructions. `AGENTS.md`, `pattern.json`, and `PATTERN.md` do not get to override the consuming agent's governing instructions.

**RESOLVED BY STRUCTURE** (commit `fc1adca`). The `reviews/` directory structure itself reflects the principle: `REVIEW.md` (external input, untrusted) is physically separated from `DISPOSITION.md` (authored, maintainer-asserted). `reviews/README.md` states explicitly that preserved reviews are evidence rather than instruction, and that this applies even when the reviewer is an AI model similar to the consuming agent. A parallel statement will be added or strengthened in `AGENTS.md` and the pattern-level documents when those are next revised.

### M01 — Tacit-knowledge loss (methodological, accepted-intent)

**Ginny's observation:** The first pattern was written with AI assistance from TJ's recollection. Operational invariants TJ regarded as obvious were silently dropped. Both parties could regard the artifact as complete for different reasons. Not intentional deception; a failure mode of sincere collaboration.

**RESOLVED BY (partial):** Adopt **P23 only** now — a new principle in `PRINCIPLES.md`:

> **P23 — Tacit knowledge is not transferred by fluent prose.** When a human co-authors a pattern with an AI, invariants the human regards as obvious may be dropped from the written artifact without either party noticing. The resulting artifact reads as complete to both authors and may be objectively incomplete.
>
> **Mitigation (recommended):** before publishing a pattern authored with AI, give a fresh party (another AI with no conversation context, or a human who was not part of the original implementation) the repository alone and ask them to reconstruct the operational system. Document the questions they ask. Every question is a gap the pattern did not close.

**UNRESOLVED (scoped out):** The full 6-step reconstruction gate as a **required** pre-publication process. Preserved in [`FUTURE_VERSIONS.md`](../../FUTURE_VERSIONS.md) under *"Full 6-step reconstruction gate as a required pre-publication process"* with Ginny's full gate retained verbatim. **Revisit trigger:** the gate has been run once on `pg-partition-unique-pk` during this revision cycle, and we have evidence that it catches gaps the pattern otherwise misses. Formalizing before running is premature.

## Findings deliberately not tracked as separate entries

Ginny's review contains three additional substantive sections that are not tracked as discrete findings above:

- **Portability economics: corrected thesis** — Ginny's refinements to `PAPER.md`. Will be incorporated as sharpening of the existing thesis, not as a new section. TJ's parallel observation on isolated versus ecosystem-embedded vendor coupling will be incorporated at the same time. The dissertation-sized discussion of AI's dual role in both decoupling and deeper entanglement is explicitly scoped out of the current PAPER.md and preserved in [`FUTURE_VERSIONS.md`](../../FUTURE_VERSIONS.md) under *"Vendor-lock-in-avoidance patterns"*.
- **Ethics: corrections to keep** — four principle clarifications (attribution vs responsibility, reuse vs ethical value, displacement, humility). Will be reconciled into `ETHICS.md` when that file is revised.
- **Priority queue (P0/P1/P2/P3)** — Ginny's suggested ordering. Treated as advisory. Our ordering may differ based on dependencies between findings. Deviations will be recorded in the relevant commit messages.

## What this disposition does not do

- It does not revise any pattern content. Status `accepted-intent` means the direction is agreed and the work is queued; subsequent commits will update `commits` arrays and move status to `accepted`.
- It does not independently verify Ginny's technical claims against the PostgreSQL source or a provisioned database. Verification will happen as the revisions are implemented.
- It does not supersede Ginny's wording. Where disagreement exists (in principle), [`REVIEW.md`](REVIEW.md) remains untouched and this disposition states the maintainer position.
