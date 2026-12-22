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

## Multi-tenant partition management — `pg-partition-mgmt` (empty repo, content pending)

- **Source:** TJ Weldy, 2026-12-20 observation during system-patterns revision work; design-question answers from 2026-12-21.
- **Scope (v0.1):** LIST partitioning on a tenant-key column only. Sub-partitioning (nested RANGE × LIST or similar) is out of scope for the first version — captured explicitly in the roadmap below.
- **Scope-limit rationale (TJ 2026-12-21, applying P23):** "I haven't dealt with sub-partitions in PostgreSQL like I have Oracle and not very recently so the level of guidance and 'this can work' assurance I can provide falls below the honesty level that's required for this to be a purposeful solution." Correctly identifies that fluent prose about sub-partition handling would exceed the author's actual confidence. Pattern remains honest by scoping it out explicitly.
- **Shape (v0.1):** For a multi-tenant Postgres database, externalize tenant-partition management into:
  - **`tenants` table** (concrete name per environment; conceptually: holds `<tenant-key>` values). Already exists in most multi-tenant schemas.
  - **`managed_partitions` config table** — one row per parent-table-that-gets-partitioned-per-tenant. Replaces the common pattern of hardcoded `customer_partitioned_tables TEXT[]` arrays scattered in functions. Columns (refined 2026-12-21):
    - `source_schema` (where the parent table lives)
    - `source_table` (the table being partitioned per tenant)
    - `partition_schema` (where partitions live; `parts` is a suggested default)
    - `partition_prefix` (nullable override for simplified partition names when the parent table name is unwieldy)
    - `tenant_key_column` (the column in the parent that partition-keys per tenant)
    - `partition_strategy` (v0.1 constrained to `LIST`; enum for future `RANGE` / `HASH` with sub-partition support)
    - `delete_action` enum **`drop` | `archive` | `nothing`** (TJ 2026-12-21):
      - `drop` — partition dropped, data gone. For non-sensitive data where retention is explicitly waived.
      - `archive` — partition detached to `<source_schema>_archive.<source_table>_<tenant_key>` (per-schema archive, because two documents tables in two different schemas can't share one archive).
      - `nothing` — tenant row deleted; partition left in place. Operator will clean up manually.
    - `enabled` (for suspending without deleting)
  - **Trigger on `tenants` INSERT** — reads `managed_partitions WHERE enabled`, iterates, creates one partition per managed table for the new tenant. **Idempotency (TJ 2026-12-21):** `CREATE IF NOT EXISTS`; if partition exists, log a loggable non-fatal warning. Fail-closed on other errors.
  - **Trigger on `tenants` DELETE** — reads `managed_partitions`, iterates, applies each row's `delete_action` for that tenant's partition.
  - **Monitoring view** (TJ 2026-12-21, "a real win"): joins `tenants`, `managed_partitions`, and `pg_inherits` so operators can see "which tenant has which partitions on which tables" in one query.
- **Operational discipline (TJ 2026-12-21):** `managed_partitions` and `tenants` are heavily protected tables. Any UI that writes them should be a **two-stage gated workflow**:
  1. The user proposes an action (e.g., "add tenant X").
  2. The system renders a reflection of all actions that WILL be taken (inserts, deletes, archival paths, partition names).
  3. An approval step confirms execution. Ideally the approver is a different person from the proposer.
  Rationale: "this would be a 'nuke my database if you screw it up' level interaction in the wrong scenario, and even a minor mistake here is some non-significant cleanup."
- **DDL permissions:** the trigger function runs `SECURITY DEFINER` as a DBA-owned role. Application users don't have DDL rights directly; the function runs with elevated rights while the tenant-insert itself runs in the user's transaction.
- **Composes with:** `pg-partition-unique-pk` (the current partitioning-retrofit pattern). This pattern assumes the parent table is ALREADY partitioned. If a table needs to BE partitioned first, apply the retrofit pattern, then register the result in `managed_partitions`.
- **Roadmap / v1+ considerations:**
  - Sub-partition support (RANGE × LIST, HASH × DATE, etc.) — complex; needs author to have reproducible confidence
  - Partition-name template strings (e.g. `"{prefix}_{tenant_id}"`) for custom formats beyond prefix+underscore+key
  - Archive retention policy (drop archived partitions after N months)
  - Bulk tenant onboarding semantics (per-row trigger slow for large N; evaluate statement-level trigger pattern)
  - Soft-delete handling (tenants marked inactive rather than deleted — likely no partition action but worth naming explicitly)
- **Deferred because:** parallel workstream to the current capture/ingest/consume pattern sequence. Different layer (operational infrastructure, not CDC). Its own pattern repo.
- **Repo name:** `pg-partition-mgmt` (chosen 2026-12-21). Created empty on GitHub at `github.com/tweldy/pg-partition-mgmt`; content pending draft. The earlier working name `tenant-partitions` was rejected because it foregrounded "tenant" when the pattern's real shape is metadata-driven partition management (tenancy is one use case, not the pattern's identity).
- **Revisit when:** current system-patterns revision sequence completes, OR an immediate need (new HR multi-tenant table) prompts it sooner.
- **Reference code (pre-pattern):** TJ's existing implementation at `~/source/dl-db-sync/flyway/postgres/` — specifically the `trig_customer_after_insert.sql` wrapper trigger and the `add_customer_data_partition.sql` function with its hardcoded `customer_partitioned_tables` array. The function has a typo (`CEATE`) in TJ's working copy — flagged separately. The pattern work extracts the hardcoded array into `managed_partitions`.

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
