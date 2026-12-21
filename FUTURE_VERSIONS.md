# FUTURE_VERSIONS.md — Deferred decisions and ideas

Items parked for consideration in future versions of the library. Each entry records: what was deferred, why, the source, and what would trigger revisiting.

This file is part of the review-and-disposition methodology documented in [`reviews/README.md`](reviews/README.md). Deferred findings have a disposition entry with status `deferred` or disposition text that explicitly scopes part of the finding out; both point here when applicable.

The purpose is **preservation without silent dropping**. A reviewer's thoughtful proposal that we scope out of the current version is not "closed without action" — it is live for future consideration, with the reasoning for the deferral recorded alongside the proposal itself.

## Entry schema

Each entry contains:

- **Title** — short descriptive name.
- **Source** — reviewer + date (for findings), or author + date (for author-originated ideas).
- **Deferred because** — explicit reasoning for not addressing in the current version.
- **Revisit when** — concrete trigger that would reopen the question.
- **Retained from reviewer / retained framing** — the proposal in the original author's words (or faithful summary), preserved so the future revisit does not have to reconstruct it.

---

## Live-migration mechanism for `pg-partition-unique-pk`

- **Source:** Ginny (GPT-6, OpenAI), 2026-11-29 review finding T02.
- **Deferred because:** The current pattern scope is reduced to offline migration only. The author does not reliably recall the original implementation's live-migration mechanism, and we chose pattern-scope reduction over fabrication. Keeping the pattern simple enough to evaluate the methodology was the controlling goal.
- **Revisit when:** Either (a) the original mechanism is recovered from git history or old branches, or (b) a clean-room live-migration variant is designed and independently validated.
- **Retained from reviewer:** *"Batch copy plus rename is not a complete migration protocol for actively written tables. Specify exact strategy (write freeze, change capture/replay, synchronized dual writes, or validated alternative); state ordering, transaction boundaries, replay watermark, reconciliation, rollback and write-resume criteria. Test under sustained concurrent insert/update/delete workload through backfill and cutover; compare data and invariants, not just counts."*

## Full `pattern.json` machine-discoverability schema

- **Source:** Ginny (GPT-6, OpenAI), 2026-11-29 review finding A01.
- **Deferred because:** With only one pattern in the library, speculative schema design risks baking in assumptions that break the second pattern. A minimal schema evolves with use; a full schema specified in isolation is precisely the kind of "apparent completeness" the methodology is supposed to guard against.
- **Revisit when:** 3-4 patterns exist in the library and concrete schema needs have emerged from their use.
- **Retained from reviewer:** *"Pattern selection should answer cheaply: `matches?`, `anti_matches?`, `prerequisites?`, `required_invariants?`, `known_failures?`, `verification?`, `provenance?`, `next_artifact?`. Use a small structured manifest as an index; retrieve code, tests, and longer rationale only when applicable. Measure total retrieval/decision cost rather than minimizing JSON size in isolation."*

## Full 6-step reconstruction gate as a required pre-publication process

- **Source:** Ginny (GPT-6, OpenAI), 2026-11-29 review finding M01 (reconstruction gate section).
- **Deferred because:** Formalizing a 6-step process before running it once is premature. P23 (adopted in the current revision) establishes the principle and the fresh-AI reconstruction mitigation as recommended practice. Whether the full gate becomes a required pre-publication process depends on whether running it once on `pg-partition-unique-pk` demonstrates that it catches real gaps.
- **Revisit when:** The 6-step gate has been executed at least once on an existing pattern and the results evaluated.
- **Retained from reviewer:** *"(1) Recover actual implementation artifacts; annotate verified vs remembered. (2) Make all operational invariants explicit. (3) Add runnable fixtures and deterministic tests for each documented invariant and major gotcha. (4) Give a fresh AI only the repository (no conversation context) and ask it to reconstruct the system, predict failure modes, run tests in isolation. (5) Reconcile findings; retain negative tests; record exact source revision and environment. (6) Only then compare documentation formats or seek multi-model validation."*

## Controlled evaluation of consumption formats (four-arm study)

- **Source:** Ginny (GPT-6, OpenAI), 2026-11-29 review ("Later controlled evaluation" section).
- **Deferred because:** The study design is sound and would materially strengthen the library's empirical claims. We decline to run it now because (a) with one pattern, sample size is insufficient; (b) the required infrastructure (prompt harness, grading rubric, cross-session seed control, multiple-model access) is substantial; (c) the result would not inform current revision work.
- **Revisit when:** The library has 4-5 patterns and we have a reason to compare consumption formats (e.g., a disagreement about whether the structured index or the prose carries the load).
- **Retained from reviewer:** *"Use four arms: `no repo`, `prose`, `structured-index+linked artifacts`, `full bundle`. Keep task, model/tool access, environment, and grading rubric consistent. Test positive matches and negative matches. Measure correctness, invariants preserved, unsupported assumptions, defect detection, recovery, tokens/tool calls, latency, and human-review cost. Repeat trials across models and seeds/sessions. Prior feedback should be hidden until an independent judgment is recorded."*

## Multi-tenant partition management (candidate pattern repo)

- **Source:** TJ Weldy, 2026-12-20 observation during system-patterns revision work.
- **Shape (sketch):** For a multi-tenant Postgres database, externalize tenant-partition management into:
  - **`tenants` table** (concrete name per environment; conceptually: holds `<tenant-key>` values). Already exists in most multi-tenant schemas.
  - **`managed_partitions` config table** — one row per parent-table-that-gets-partitioned-per-tenant. Replaces the common pattern of hardcoded `customer_partitioned_tables TEXT[]` arrays scattered in functions. Suggested columns:
    - `source_schema` (where the parent table lives; default `public` or similar)
    - `source_table` (the table being partitioned per tenant)
    - `partition_schema` (where partitions live; `parts` is a nice default)
    - `partition_prefix` (override for simplified partition names when the parent table name is unwieldy — e.g., `big_ugly_tenant_10012` instead of `really_really_verbose_table_name_that_someone_else_created_and_youll_never_rename_tenant_10012`)
    - `tenant_key_column` (the column the partition keys on)
    - `enabled` (for suspending without deleting)
  - **Trigger on `tenants` INSERT** — reads `managed_partitions`, iterates, creates one partition per managed table for the new tenant.
  - **Mirror trigger on `tenants` DELETE** (optional) — drops partitions when a tenant is removed.
- **Deferred because:** parallel workstream to the current capture/ingest/consume pattern sequence. Different layer (operational infrastructure, not CDC). Likely its own pattern repo (`pg-multitenant-partition-mgmt` or similar). Full design, including the column enumeration, specific trigger shape, and rollback/retroactive-adoption mechanics, deserves its own session.
- **Revisit when:** current system-patterns revision sequence completes, OR an immediate need (new HR multi-tenant table) prompts it sooner.
- **Reference code (pre-pattern):** TJ's existing implementation at `~/source/dl-db-sync/flyway/postgres/` — specifically the `trig_customer_after_insert.sql` wrapper trigger and the `add_customer_data_partition.sql` function with its hardcoded `customer_partitioned_tables` array. The function has a typo (`CEATE`) in TJ's working copy — flagged for TJ's separate fix. The pattern work extracts the hardcoded array into `managed_partitions`.
- **Candidate repo name:** `pg-multitenant-partition-mgmt` or `pg-tenant-partitions`. Short form preferred.

## Vendor-lock-in-avoidance patterns

- **Source:** TJ Weldy, 2026-12-08 observation during the Ginny disposition work.
- **Deferred because:** Opens a substantial economics discussion out of scope for the current `PAPER.md` thesis. The parallel observation is real and important: AI can accelerate decoupling AND, with equal ease, accelerate deeper vendor entanglement. The pattern-library approach to this problem — concrete patterns for avoiding lock-in — is itself a future workstream. Expanding the paper to address the two-way effect of AI on vendor coupling would wander into the weeds and open a thesis-sized discussion that is not required for the central argument.
- **Revisit when:** At least one lock-in-avoidance pattern has been drafted. Candidates noted in the revision queue:
  - *Data access layer separating service logic from vendor-specific query dialect.*
  - *Scope vendor usage to isolated components.*
- **Retained framing (TJ):** *"For vendor products, use this repository as a guide for avoiding lock-in."*

## `drop_old_partition_if_safe()` sub-item — partition-bound reading via `pg_catalog`

(Entry reserved; may be promoted here depending on how the T04 revision resolves. If reading partition bounds from the catalog adds more complexity than the pattern's scope warrants, the simpler name-parsing approach may stay with a documented caveat, and catalog-based reading moves here.)

---

## How this file relates to the review methodology

A review's `dispositions.json` entry has a `status` field. When the status is `deferred`, the `disposition` text should point to the entry here that preserves the reviewer's proposal. When the status is `accepted-partial` (we did some of it, not all), the `disposition` text explains what was done now and what was scoped to future work, with the scoped-out portion preserved here.

The invariant is that **no reviewer proposal gets silently dropped**. Either it is addressed, or it is explicitly declined with reasoning, or it is preserved here for future consideration. This is the mechanism by which the repository earns its claim to methodological coherence.
