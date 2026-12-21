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
| T01 | critical | accepted-intent     | resolved (planned action)       | ID uniqueness invariant unstated |
| T02 | critical | **deferred**        | **unresolved (scoped out)**     | Concurrent-writes-during-cutover unspecified |
| T03 | critical | accepted-intent     | resolved (planned action)       | OID-bound dependency handling omitted |
| T04 | critical | accepted-intent     | resolved (planned action)       | Partition-deletion safety unenforced |
| T05 | high     | accepted-intent     | resolved (planned action — G4 by retraction) | Specific PG claims need correction |
| T06 | high     | accepted-intent     | resolved (planned action)       | TZ / schema / DDL hardening |
| T07 | high     | accepted-intent     | resolved (planned action)       | Missing artifacts + status contradictions |
| A01 | —        | accepted-intent     | resolved partially + future-versions | Decision logic as machine-discoverable data |
| A02 | —        | **accepted-partial** | **resolved (P24 landed; schema integration at pg-split)** | Evidence status separate from fluency |
| A03 | —        | **accepted-partial** | **resolved (P25 landed; schema integration at pg-split)** | Portability dimensions |
| A04 | —        | **accepted**        | **resolved by structure**       | Trust boundaries |
| M01 | —        | **accepted-partial** | **resolved (P23 landed) + future-versions** | Tacit-knowledge loss (P23) |

## Per-finding dispositions

### T01 — ID uniqueness invariant unstated (critical, accepted-intent)

**Ginny's finding:** The composite primary key `(id, created_at)` permits equal `id` values with different `created_at`. The pattern does not distinguish "sequence-issued ID uniqueness under controlled writes" from "DB-enforced global ID uniqueness."

**RESOLVED BY:** The invariant is sequence-issued uniqueness under controlled writes, not DB-enforced global uniqueness. Pattern will state this explicitly and name what breaks it: explicit ID insertion, nonconforming writers, sequence reset/cycle, imported rows. A counterexample test — inserting the same `id` with different `created_at` values and observing acceptance — will be added to demonstrate the distinction.

### T02 — Concurrent writes during backfill/cutover unspecified (critical, deferred)

**Ginny's finding:** Batch copy plus rename is not a complete migration protocol for actively written tables. The original design is reported to have handled concurrent writes, but the mechanism is absent or unclear in the pattern.

**UNRESOLVED (scoped out):** The finding is real. The author does not reliably recall the exact mechanism. Rather than fabricate a plausible approach or label the pattern as having an open gap, we chose **pattern-scope reduction**: this version of `pg-partition-unique-pk` is scoped to offline-migration-only. The pattern is complete within its reduced scope; the live-migration consideration is a known omission preserved in [`FUTURE_VERSIONS.md`](../../FUTURE_VERSIONS.md) under *"Live-migration mechanism for pg-partition-unique-pk"* with Ginny's original prescription retained verbatim.

**Revisit trigger:** Either the original mechanism is recovered from git history / old branches, or a clean-room live-migration variant is independently validated.

This is the "simplicity for now, worth returning to in a future version" disposition applied explicitly. Keeping the pattern simple enough to evaluate the methodology was the controlling goal.

### T03 — OID-bound dependency handling omitted (critical, accepted-intent)

**Ginny's finding:** Renaming relations does not retarget dependent views, FKs, triggers, rules, permissions, prepared statements, or similar objects. The pattern's rename-only cutover narrative omits this.

**RESOLVED BY:** The original migration did recompile dependencies; the pattern failed to capture that step. The pattern will add an explicit dependency-handling procedure: inventory dependent objects (views, FKs, triggers, rules, permissions, sequences/defaults, publication/subscription references, application prepared statements), recompile or retarget against the new relation identity, verify read/write behavior on dependent-object fixtures.

### T04 — Partition-deletion safety unenforced (critical, accepted-intent)

**Ginny's finding:** `drop_old_partition_if_safe()` checks dates but cannot establish that extract/archive succeeded. Its name implies an invariant the code does not establish. `WHEN others` may mask real DDL failures as parse failures.

**RESOLVED BY:** Function will be renamed to reflect its actual behavior, will require validated retention-release authorization before dropping, will fail closed on unexpected errors (raise, not swallow), and will prefer metadata-based partition-bound checks via `pg_catalog` over parsing partition names. Backup/restore and retention policy will be specified alongside the function. If catalog-based bound reading adds more complexity than the pattern's scope warrants, a documented caveat approach may be substituted, with the catalog-based approach moved to `FUTURE_VERSIONS.md`.

### T05 — Specific PG claims need correction or reproduction (high, accepted-intent)

**Ginny's finding:** Four sub-items in `gotchas.md` and `PATTERN.md`:

- G3: `DROP TABLE` behavior overgeneralized
- G4: Claim that partition pruning causes distinct `pg_stat_statements` entries is unsupported
- `INSERT ... SELECT` lock behavior overstated
- `<=10 GB` and `>1 GB/day` presented as applicability invariants rather than heuristics

**RESOLVED BY:** 

- G3: rewritten to describe `ACCESS EXCLUSIVE` acquisition and lock-contention realistically
- G4: **retracted** rather than reproduced. The claim is unsupported, we lack a reproduction, and retraction is both faster and more honest than keeping an unverified gotcha. The retraction will be noted in-pattern (removed with a one-line note that an earlier version made the claim; link back to this disposition).
- `INSERT ... SELECT`: corrected to describe actual per-command lock behavior
- Size thresholds: relabeled as defaults/heuristics, with the measurement that would justify a different threshold left explicit

Each surviving claim will be either reproduced locally or sourced to specific PG documentation sections.

### T06 — Time-zone, schema-qualification, and DDL hardening (high, accepted-intent)

**Ginny's finding:** UTC assumption is implicit (example partitions use UTC timestamps; maintenance casts `CURRENT_DATE` in session tz). Identifier handling does not escape; `LIKE` treats `_` as wildcard; partition bounds are parsed from names. Initial partition coverage is unspecified beyond the few example dates.

**RESOLVED BY:** Make UTC assumption explicit or compute unambiguous UTC boundaries. Use schema-safe identifier handling (`format('%I', ...)` and equivalents). Read partition bounds from `pg_catalog` rather than parsing names. Define bootstrap partition coverage, handling for missing partitions, handling for future partitions, require idempotent partition creation. Tests will run under non-UTC session tz, DST transitions, and historical data beyond the example ranges.

### T07 — Missing artifacts + status contradictions (high, accepted-intent)

**Ginny's finding:** `PATTERN.md` references `examples/migration.py` and `examples/verification.sql`, both absent. `pattern.json` uses `date_validated` though cross-stack proof is unfinished. `portability.md` calls RDS PostgreSQL "self-hosted."

**RESOLVED BY:** Will restore or author the referenced scripts (`migration.py`, `verification.sql`). Add a CI reference-integrity check that rejects broken local links, missing mandatory files, schema-invalid JSON, and contradictory declared status. Reported validation will be separated from independently reproducible evidence, per Ginny's A02 taxonomy. The RDS mislabel will be corrected.

**Relates to:** A02 (evidence status taxonomy is what separates reported from reproduced).

### A01 — Decision logic as machine-discoverable data (architectural, accepted-intent)

**Ginny's observation:** Pattern selection should cheaply answer `matches?`, `anti_matches?`, `prerequisites?`, `required_invariants?`, `known_failures?`, `verification?`, `provenance?`, `next_artifact?`. Measure total retrieval/decision cost.

**RESOLVED BY (partial):** Adopt a minimal `pattern.json` schema **now** with the fields `pg-partition-unique-pk` actually needs (likely 3-4 of Ginny's proposed fields: `required_invariants`, `known_failures`, `verification`, `provenance`).

**UNRESOLVED (scoped out):** The full 8-field schema is preserved in [`FUTURE_VERSIONS.md`](../../FUTURE_VERSIONS.md) under *"Full pattern.json machine-discoverability schema"* with Ginny's retrieval-cost measurement criterion retained. Revisit when 3-4 patterns exist and schema needs have emerged from use. Design-in-isolation is the specific failure mode the methodology is supposed to be mitigating, which argues against speculating the full schema with one pattern.

### A02 — Evidence status separate from fluency (architectural, accepted-intent)

**Ginny's observation:** Suggested claim statuses: `author_reported`, `source_documented`, `reproduced_locally`, `independently_reproduced`, `hypothesis`, `retracted`.

**RESOLVED BY:** Adopt Ginny's 6-level taxonomy **verbatim**. Reasoning (TJ's): downbucketing (collapsing categories later) is lossless; upbucketing (splitting categories later) is lossy because the original distinction is gone. Starting with Ginny's more granular set preserves future optionality to collapse. Prose in `PATTERN.md` and `gotchas.md` will be constrained by whatever status the corresponding structured claim carries — an `author_reported` claim will not be written as if `independently_reproduced`. Test records will store the full environment, inputs, expected and observed outputs, and scope.

**Relates to:** T07.

### A03 — Portability by what changes (architectural, accepted-intent)

**Ginny's observation:** Distinguish `deployment_portability`, `technology_portability`, `architectural_portability`.

**RESOLVED BY:** Adopt all three dimensions. Field naming is namespaced for brevity: `portability.deployment`, `portability.technology`, `portability.architectural` (not `deployment_portability` / etc. — the prefix is redundant with the namespace). Each pattern's `portability.md` will name which dimension is being claimed and what evidence supports it. Two-stacks evidence will be scoped to the dimension actually exercised. `PAPER.md`'s portability-economics argument will be revised to use these distinctions in combination with TJ's parallel observation on isolated versus ecosystem-embedded vendor coupling.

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
