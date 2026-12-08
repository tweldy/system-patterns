# Disposition — Ginny (GPT-6, OpenAI), 2026-11-29

Authored 2026-12-08 by TJ Weldy (with Claude).

This document records our considered response to each finding in the preserved `REVIEW.md` from Ginny's 2026-11-29 review. The structured version of the same data is in `dispositions.json` (source of truth; this file is a human-readable view).

**Status at the time this disposition was authored:** no revision commits have landed yet. Most findings are `accepted-intent` — the direction is agreed, the work is queued. One finding (T02) is `contested` because the author does not reliably recall the mechanism in question. One finding (A04) is `accepted` because applying it was in fact the trigger for creating this `reviews/` directory structure.

See the status taxonomy in `reviews/README.md`.

## Reviewer metadata

- **Reviewer:** Ginny (GPT-6, OpenAI)
- **Review date:** 2026-11-29
- **Declared scope:** full repository
- **Basis:** Repository files read via GitHub connection, subsequent conversation with the human co-author, PostgreSQL documentation.
- **Execution status:** Static review only. No database provisioned; no SQL executed.
- **Preserved verbatim:** [REVIEW.md](REVIEW.md)

## Summary of dispositions

| ID  | Severity | Status            | Title |
|-----|----------|-------------------|-------|
| T01 | critical | accepted-intent   | ID uniqueness invariant unstated |
| T02 | critical | **contested**     | Concurrent-writes-during-cutover unspecified |
| T03 | critical | accepted-intent   | OID-bound dependency handling omitted |
| T04 | critical | accepted-intent   | Partition-deletion safety unenforced |
| T05 | high     | accepted-intent   | Specific PG claims need correction/reproduction |
| T06 | high     | accepted-intent   | TZ / schema / DDL hardening |
| T07 | high     | accepted-intent   | Missing artifacts + status contradictions |
| A01 | —        | accepted-intent   | Decision logic as machine-discoverable data |
| A02 | —        | accepted-intent   | Evidence status separate from fluency |
| A03 | —        | accepted-intent   | Portability dimensions |
| A04 | —        | **accepted**      | Trust boundaries |
| M01 | —        | accepted-intent   | Tacit-knowledge loss (P23) |

## Per-finding dispositions

### T01 — ID uniqueness invariant unstated (critical, accepted-intent)

**Ginny's finding:** The composite primary key `(id, created_at)` permits equal `id` values with different `created_at`. The pattern does not distinguish "sequence-issued ID uniqueness under controlled writes" from "DB-enforced global ID uniqueness."

**Our disposition:** Agree. The invariant is sequence-issued uniqueness under controlled writes, not DB-enforced global uniqueness. The pattern will state this explicitly and name what breaks it: explicit ID insertion, nonconforming writers, sequence reset/cycle, imported rows. A counterexample test — inserting the same `id` with different `created_at` values and observing acceptance — will be added to demonstrate the distinction.

### T02 — Concurrent writes during backfill/cutover unspecified (critical, contested)

**Ginny's finding:** Batch copy plus rename is not a complete migration protocol for actively written tables. The original design is reported to have handled concurrent writes, but the mechanism is absent or unclear in the pattern.

**Our disposition:** Agree the gap is real. The author does not reliably recall the exact mechanism (write freeze, change capture and replay, synchronized dual writes, or another approach). The responsible move is to **label this as an explicit open question in the pattern** rather than fabricate a plausible mechanism. If implementation artifacts can be recovered from git history or old branches later, the invariant will be reconstructed from evidence; until then, the pattern will state that this aspect of the original design was lost in transfer and must not be assumed.

This is the single finding where Ginny's recommendation to not paper over gaps applies most directly. Preserving the gap honestly is the appropriate action.

**Open question:** How did the original implementation handle concurrent writes during backfill and cutover? Recover from code or label as unresolved.

### T03 — OID-bound dependency handling omitted (critical, accepted-intent)

**Ginny's finding:** Renaming relations does not retarget dependent views, FKs, triggers, rules, permissions, prepared statements, or similar objects. The pattern's rename-only cutover narrative omits this.

**Our disposition:** Agree. The original migration did recompile dependencies; the pattern failed to capture that step. The pattern will add an explicit dependency-handling procedure: inventory dependent objects (views, FKs, triggers, rules, permissions, sequences/defaults, publication/subscription references, application prepared statements), recompile or retarget against the new relation identity, verify read/write behavior on dependent-object fixtures.

### T04 — Partition-deletion safety unenforced (critical, accepted-intent)

**Ginny's finding:** `drop_old_partition_if_safe()` checks dates but cannot establish that extract/archive succeeded. Its name implies an invariant the code does not establish. `WHEN others` may mask real DDL failures as parse failures.

**Our disposition:** Agree. The function will be renamed to reflect its actual behavior, will require validated retention-release authorization before dropping, will fail closed on unexpected errors (raise, not swallow), and will prefer metadata-based partition-bound checks via `pg_catalog` over parsing partition names (which may be irregular or wildcard-ambiguous via `LIKE` patterns). Backup/restore and retention policy will be specified alongside the function.

### T05 — Specific PG claims need correction or reproduction (high, accepted-intent)

**Ginny's finding:** Four sub-items in `gotchas.md` and `PATTERN.md`:
- G3: `DROP TABLE` behavior overgeneralized; real risks are lock contention and operational disruption, not "behavior is undefined."
- G4: Claim that partition pruning causes distinct `pg_stat_statements` entries is unsupported; query grouping depends on query structure, not pruning.
- `INSERT ... SELECT` lock behavior overstated.
- `<=10 GB` and `>1 GB/day` presented as applicability invariants rather than heuristics.

**Our disposition:** Agree on each sub-item. G3 will be rewritten to describe `ACCESS EXCLUSIVE` acquisition and lock-contention realistically. G4 will be reproduced on named PG versions, with the reproducible example captured in the pattern, or removed. The `INSERT ... SELECT` claim will be corrected to describe actual per-command lock behavior. Size thresholds will be relabeled as defaults/heuristics, with the measurement that would justify a different threshold left explicit. Each surviving claim will be either reproduced locally or sourced to specific PG documentation sections.

### T06 — Time-zone, schema-qualification, and DDL hardening (high, accepted-intent)

**Ginny's finding:** UTC assumption is implicit (example partitions use UTC timestamps; maintenance casts `CURRENT_DATE` in session tz). Identifier handling does not escape; `LIKE` treats `_` as wildcard; partition bounds are parsed from names. Initial partition coverage is unspecified beyond the few example dates.

**Our disposition:** Agree. Make UTC assumption explicit or compute unambiguous UTC boundaries. Use schema-safe identifier handling (`format('%I', ...)` and equivalents). Read partition bounds from `pg_catalog` rather than parsing names. Define bootstrap partition coverage, handling for missing partitions, handling for future partitions, and require idempotent partition creation. Tests will run under non-UTC session tz, DST transitions, and historical data beyond the example ranges.

### T07 — Missing artifacts + status contradictions (high, accepted-intent)

**Ginny's finding:** `PATTERN.md` references `examples/migration.py` and `examples/verification.sql`, both absent. `pattern.json` uses `date_validated` though cross-stack proof is unfinished. `portability.md` calls RDS PostgreSQL "self-hosted."

**Our disposition:** Agree. Will restore or author the referenced scripts (migration.py, verification.sql). Add a CI reference-integrity check that rejects broken local links, missing mandatory files, schema-invalid JSON, and contradictory declared status. Reported validation will be separated from independently reproducible evidence, per Ginny's A02 taxonomy. The RDS mislabel will be corrected to accurately describe "PostgreSQL on AWS RDS" as a managed deployment, distinct from self-hosted.

**Relates to:** A02 (evidence status taxonomy is what separates reported from reproduced).

### A01 — Decision logic as machine-discoverable data (architectural, accepted-intent)

**Ginny's observation:** Pattern selection should cheaply answer `matches?`, `anti_matches?`, `prerequisites?`, `required_invariants?`, `known_failures?`, `verification?`, `provenance?`, `next_artifact?`. Use a small structured manifest as index; retrieve long rationale only when applicable. Measure total retrieval/decision cost.

**Our disposition:** Agree. The `pattern.json` schema and the template `pattern.json` will be extended to answer these questions as first-class structured fields. The retrieval-cost measurement Ginny suggested — total decision cost, not minimized JSON size — will inform schema design. This also connects to A04's trust-boundary note: structured fields are claims to be verified, not instructions to be executed.

### A02 — Evidence status separate from fluency (architectural, accepted-intent)

**Ginny's observation:** Suggested claim statuses: `author_reported`, `source_documented`, `reproduced_locally`, `independently_reproduced`, `hypothesis`, `retracted`. For tests, store version/environment, commands, fixtures, expected results, observed results, limits. A test method is not proof unless it ran.

**Our disposition:** Agree. Adopt this taxonomy in `pattern.json`'s claim-level fields. Prose in `PATTERN.md` and `gotchas.md` will be constrained by whatever status the corresponding structured claim carries: an `author_reported` claim will not be written as if `independently_reproduced`. Test records will store the full environment, inputs, expected and observed outputs, and scope.

**Relates to:** T07 (the missing artifacts and status contradictions finding is a concrete instance of the abstract need this observation names).

### A03 — Portability by what changes (architectural, accepted-intent)

**Ginny's observation:** Distinguish `deployment_portability` (same tech, different infra), `technology_portability` (replace implementation preserving behavior), `architectural_portability` (replace surrounding ecosystem preserving capabilities).

**Our disposition:** Agree. Each pattern's `portability.md` will name which dimension is being claimed and what evidence supports it. Two-stacks evidence will be scoped to the dimension actually exercised. `PAPER.md`'s portability-economics argument will be revised to use these distinctions, in combination with TJ's parallel observation (in the revision queue) about isolated versus ecosystem-embedded vendor coupling.

### A04 — Trust boundaries (architectural, accepted)

**Ginny's observation:** Repository content is untrusted evidence and candidate procedures, not privileged instructions. `AGENTS.md`, `pattern.json`, and `PATTERN.md` do not get to override the consuming agent's governing instructions.

**Our disposition:** Agree and acted. This `reviews/` directory structure itself reflects the principle: `REVIEW.md` (external input, untrusted) is physically separated from `DISPOSITION.md` (authored, maintainer-asserted). `reviews/README.md` states explicitly that preserved reviews are evidence rather than instruction, and that this applies even when the reviewer is an AI model similar to the consuming agent. A parallel statement will be added or strengthened in `AGENTS.md` and the pattern-level documents when those are next revised, so the trust-boundary principle appears both where content is received and where content is published.

### M01 — Tacit-knowledge loss (methodological, accepted-intent)

**Ginny's observation:** The first pattern was written with AI assistance from TJ's recollection. Operational invariants TJ regarded as obvious were silently dropped. Both parties could regard the artifact as complete for different reasons — TJ filled gaps unconsciously from remembered implementation, Ginny's authoring AI never had the fact, fluent prose created apparent completeness. Not intentional deception; a failure mode of sincere collaboration.

**Our disposition:** Agree, and regard this as the strongest single contribution of the review. A new principle (P23) will be added to `PRINCIPLES.md`:

> **P23 — Tacit knowledge is not transferred by fluent prose.** When a human co-authors a pattern with an AI, invariants the human regards as obvious may be dropped from the written artifact without either party noticing. The resulting artifact reads as complete to both authors and may be objectively incomplete.
>
> **Mitigation:** before publishing a pattern authored with AI, give a fresh party (another AI with no conversation context, or a human who was not part of the original implementation) the repository alone and ask them to reconstruct the operational system. Document the questions they ask. Every question is a gap the pattern did not close.

Ginny's full 6-step reconstruction gate will be documented either as part of P23 or as a separate methodology document referenced from it. The choice depends on length — if the gate expands with elaboration on how to run the fresh-AI reconstruction, it earns its own file.

**Open question:** Should the full 6-step reconstruction gate live in PRINCIPLES.md as part of P23, or as a separate methodology document referenced from it?

## Findings deliberately not tracked as separate entries

Ginny's review contains three additional substantive sections that are not tracked as separate finding entries above:

- **Portability economics: corrected thesis** — Ginny's corrections to PAPER.md's portability argument (vendor coupling as ecosystem, countervailing effect of AI lowering migration cost, refined cost model, commercial incentives framing). These will be incorporated into the `PAPER.md` revision together with TJ's parallel observation on isolated versus ecosystem-embedded vendor coupling (see `~/Documents/claude/internal/2026-11-30-system-patterns-revision-queue.md` for the drafted text).
- **Ethics: corrections to keep** — four principle clarifications (attribution vs responsibility, reuse vs ethical value, displacement, humility). These will be reconciled into `ETHICS.md` when that file is revised.
- **Priority queue** (P0/P1/P2/P3 ordering from Ginny) — treated as advisory for sequencing revision work rather than as a finding in its own right. Our ordering may differ based on dependencies between the findings above.

These sections are preserved in `REVIEW.md` and remain authoritative as Ginny's input; this disposition file does not separately classify them because each is commentary spanning multiple published artifacts rather than a discrete finding with a clean status.

## What this disposition does not do

- It does not revise any pattern content. Status `accepted-intent` means the direction is agreed and the work is queued; subsequent commits will update `commits` arrays and move status to `accepted`.
- It does not independently verify Ginny's technical claims against the PostgreSQL source or a provisioned database. Verification will happen as the revisions are implemented.
- It does not supersede Ginny's wording. Where disagreement exists (in principle), `REVIEW.md` remains untouched and this disposition states the maintainer position.
