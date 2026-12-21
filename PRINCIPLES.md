# Principles — AI-consumable system-pattern documentation

**Version 0, 2026-11-17. Extended from `PRINCIPLES.md` in `tweldy/low-resource-vision`.**

The low-resource-vision principles were derived from measurement-finding documentation (research outputs with discrete verdicts and reproductions). These principles extend that framework to **system-pattern documentation** — infrastructure scaffolding that an AI applies to a specific environment to produce a working system.

Several principles carry forward unchanged. Several need adaptation because the deliverable is different. New principles are added where the pattern-level use case requires them.

## Carried forward from low-resource-vision (summarized)

- **P1 — Immediate exit on negative match.** First lines of a pattern state the problem shape. A reader whose problem is not in that shape leaves having read almost nothing.
- **P2 — Radical honesty, including the errors.** Patterns record known failure modes and prior wrong approaches, not only the current recommended approach.
- **P3 — Low ambiguity.** No narrative order, no non-local antecedents, no idiom in load-bearing text, no verdict without mechanism.
- **P4 — Need to know.** Carry what a decision requires; the discursive long-form belongs elsewhere.
- **P5 — Declare lossiness.** A pattern omits by design; the omissions are named.
- **P6 — Mark provenance, not confidence.** Attribute claims to their source; distinguish measured values from recommended defaults from author opinion.
- **P7 — Falsifiability is the trust model.** Every claim about behavior has a verification step that can be run.
- **P8 — One source of truth, enforced check.** The structured representation is canonical; prose is derived; a checker verifies no drift.
- **P9 — Safety: the format can be weaponized.** A pattern library is an authoritative-looking information source that AI agents consume. The trust model has to come from outside the file.
- **P10 — Do not ask a model whether your format helps.** Measure consumption outcomes; do not trust AI self-reports.
- **P11 — Identifiers are permanent once published.** A pattern's id does not get reused.
- **P12 — A measurement decays; date it.** Patterns name the environment they were validated against.
- **P13 — Record the edge of what you tested.** Explicit statement of the untested adjacent cases.

The original source: https://github.com/tweldy/low-resource-vision/blob/main/PRINCIPLES.md

## Adapted for pattern documentation

### P14 — Generalization is the point; specialization is the user's job

A pattern that specifies a complete system is a copy-paste, not a pattern. A pattern that specifies the problem shape, the approach, the gotchas, and the verification — leaving the specific column lists, table names, bucket URIs, credentials, and sizing to the user — is a pattern.

**Rule:** every concrete value in a pattern should be either (a) a placeholder with explicit naming, (b) a default with its applicable scope, or (c) an invariant that cannot be changed without breaking the pattern. Mark which is which.

**Failure mode:** a "pattern" that only works if the user has the author's exact tables, exact column types, exact data volume. That is a case study, useful but mislabeled.

### P15 — Code examples are modifiable, not canonical

Code in a pattern is a demonstration of shape. It is not meant to be dropped into a user's codebase unchanged. Comments make the modifiable parts explicit. Imports and dependencies are shown but not assumed.

**Rule:** every code example in a pattern carries inline comments indicating which lines are shape (do not change) and which lines are parameters (change for your environment).

**Failure mode:** users copy code without reading the pattern and discover the modifiable parts only through runtime failure.

### P16 — Gotchas are first-class content

The failure modes you learned about by stepping on them are more valuable than the success path you landed on. A pattern that does not document gotchas is a demonstration of competence; a pattern that does document them is a transfer of hard-won experience.

**Rule:** every pattern ships with a `gotchas.md` or equivalent section. Each gotcha has: what it is, when it bites, how to detect it, how to work around it. Gotchas are not listed as bullet points; they are structured records like findings.

**Failure mode:** a gotcha discovered by a pattern user in production, which could have been named in the pattern, costs the industry orders of magnitude more than the author's effort to document it.

### P17 — Scaffolding, not orchestration

A pattern describes HOW to approach a class of problem. It does not describe the orchestration of multiple patterns into a complete system. That composition is the system-design work, done by the human and AI in context of the specific environment.

**Rule:** a pattern stays scoped to one class of problem. Multi-pattern compositions are documented in `playbooks/` (future) rather than inside a pattern.

**Failure mode:** monolithic patterns that describe entire systems. They don't transfer because the specifics of the system are in the pattern.

### P18 — Portability is a tested property, not a claimed one

A pattern may not claim portability without demonstrating it. The demonstration is a working reproduction on at least two independent stacks (two cloud vendors, or one cloud and one on-premises, or two different versions of the same technology that differ substantively).

**Rule:** every accepted pattern includes `portability.md` with: which stacks it has been tested against, the test procedure, and the result of running the reproduction on each.

**Failure mode:** patterns that are nominally portable but have never been tested outside the author's environment. These calcify into single-stack patterns disguised as portable ones.

## New principles specific to AI-consumable patterns

### P19 — The AI reads the structured representation; the human reads the prose

A pattern has two readers with different needs. The structured `pattern.json` is the authoritative machine-readable representation. The prose `PATTERN.md` is the human-readable explanation. Both derive from the same facts; neither replaces the other.

**Rule:** facts live in the structured representation and are quoted into the prose. Changing a fact changes the structured file; the prose regenerates. A checker verifies no drift.

**Failure mode:** an AI acts on the prose's loose language and gets a different answer than acting on the structured facts. One should be authoritative.

### P20 — Pattern matching is intent-driven, not keyword-driven

An AI selects a pattern by matching its current task's intent against the pattern's `applies_when` fields. Intent is captured as a list of natural-language phrases describing what the agent is about to do, not as keywords.

**Rule:** the `applies_when` field in `pattern.json` contains short natural-language intent phrases, deliberately phrased from the agent's perspective. Keywords are brittle; intent generalizes.

**Failure mode:** an AI matches on keywords ("postgres", "partition") and applies a pattern to a wrong-shape problem. Intent phrasing ("I am about to partition a large table that has a unique primary key") is more selective.

### P21 — Cross-AI validation is part of acceptance

A pattern is AI-consumable only if more than one AI can correctly apply it. The validation is part of pattern acceptance.

**Rule:** before merging, a pattern is run through at least two distinct AI consumers (different vendors, different model versions) applied to the same hypothetical environment. Both must produce substantively equivalent outputs. Divergences are investigated and the pattern is revised.

**Failure mode:** a pattern that works for Claude but not GPT, or vice versa. "AI-consumable" has to mean more than "one AI's consumable."

### P22 — Energy accountability

AI-assisted work has real compute cost and real attention cost (reader time, maintainer time). A pattern is accepted only if its expected re-use value exceeds its creation + maintenance cost.

**Rule:** each pattern names its expected use-cases and estimates applicability frequency. Patterns that apply to one specific environment-of-one are case studies, published elsewhere; patterns that apply broadly are library-worthy.

**Failure mode:** a library that accrues patterns with no re-use because every pattern is bespoke. The energy cost exceeds the aggregate benefit.

### P23 — Tacit knowledge is not transferred by fluent prose

When a human co-authors a pattern with an AI, invariants the human regards as obvious may be dropped from the written artifact without either party noticing. The human fills gaps unconsciously from remembered implementation; the AI never had the fact; fluent prose creates apparent completeness. The resulting artifact reads as complete to both authors and may be objectively incomplete.

This is not proof of intentional deception. It is a failure mode of sincere human-AI collaboration. It generalizes beyond patterns to any human-AI co-authorship where the human has load-bearing experience the AI lacks.

**Rule:** before publishing a pattern authored with AI, give a fresh party (another AI with no conversation context, or a human who was not part of the original implementation) the repository alone and ask them to reconstruct the operational system. Document the questions they ask. Every question is a gap the pattern did not close.

**Failure mode:** apparent-completeness artifacts that confidently teach incomplete practice, at scale.

*Attribution: the observation framework was supplied by a 2026-11-29 independent review of this repository (preserved verbatim in `reviews/`); explicit labeling as a transferable failure mode added during the disposition. The review also prescribed a 6-step reconstruction gate (recover artifacts; make invariants explicit; add runnable fixtures; fresh-AI reconstruction attempt; reconcile; only then multi-model validation). That gate is recommended-not-required in this version pending a working demonstration — see `FUTURE_VERSIONS.md`.*

### P24 — Evidence status is tracked per claim

A pattern makes many claims — about correctness, about behavior, about performance, about portability. Each claim has a different level of evidence behind it. "This runs" is different from "this is faster" is different from "this is portable across RDS and self-hosted." Conflating evidence levels misleads consumers who need to know what to re-verify in their environment.

Evidence-status taxonomy (six levels):

- `author_reported` — the author claims this from recollection, judgment, or domain experience. No independent verification.
- `source_documented` — the claim is traceable to a documented source (vendor docs, paper, specification). The source is cited.
- `reproduced_locally` — the author ran the test in their environment. The environment and result are recorded.
- `independently_reproduced` — someone other than the author ran the test in a different environment. Both environments and results are recorded.
- `hypothesis` — explicitly unverified; expected but not tested. Named as such so consumers know it is a guess.
- `retracted` — the claim was previously made and is no longer made. Preserved for historical traceability.

**Rule:** every claim in `pattern.json` carries an `evidence_status` field with one of the six values. Prose in `PATTERN.md` and `gotchas.md` is constrained by the status — an `author_reported` claim is not written as if it were `independently_reproduced`.

**Rule (downbucket, not upbucket):** collapse categories later if the finer granularity does not pay off (downbucket is lossless). Do not start with a coarser taxonomy and split categories later (upbucket is lossy — the original distinction is gone). Start at this granularity.

**Failure mode:** prose that reads as measured performance but is backed by `author_reported` evidence. A consumer applies the pattern expecting validation that was never done.

*Attribution: taxonomy proposed by the 2026-11-29 independent review (preserved verbatim in `reviews/`); adopted here as a principle.*

### P25 — Portability is a dimension, not a scalar

A pattern is portable along specific axes. Claiming "this pattern is portable" without specifying along what axis is meaningless at best, misleading at worst. Three distinct dimensions, each with its own test shape:

- **`portability.deployment`** — same technology on alternative infrastructure (e.g., PostgreSQL on AWS RDS vs. PostgreSQL self-hosted on bare metal). The code is unchanged; the environment is different.
- **`portability.technology`** — replace the implementation technology while preserving externally visible behavior (e.g., same CDC event shape and semantics across PostgreSQL triggers and SQL Server triggers). The code is different; the behavior is preserved.
- **`portability.architectural`** — replace the surrounding ecosystem of interacting services while preserving required system capabilities (e.g., Kafka + Flink + Elasticsearch replaced by Pulsar + Beam + OpenSearch while preserving the system's observable boundary behavior).

**Rule:** `pattern.json` declares which dimension(s) the pattern claims under a `portability` object keyed by explicit dimension name. `portability.md` documents the test evidence per claimed dimension.

**Rule (evidence scope):** evidence for one dimension does NOT imply evidence for another. A pattern tested on RDS and self-hosted of the same engine has `portability.deployment` evidence but has not demonstrated `portability.technology` unless also tested on a different engine with the same behavior preserved.

**Rule (naming):** namespace-style keys (`portability.deployment`, not `deployment_portability`). The prefix `portability.` is namespace, not suffix repetition. Keeps `pattern.json` readable when multiple dimensions are declared together.

**Failure mode:** "portable" patterns tested only on one engine in one deployment, documented as broadly portable. Consumers adopt expecting cross-engine behavior and discover at integration time that the "portability" was just RDS-vs-self-hosted of the same engine.

*Attribution: taxonomy proposed by the 2026-11-29 independent review (preserved verbatim in `reviews/`); adopted here as a principle. Namespace-style key naming chosen for brevity in `pattern.json`.*

## Open questions

- Should the structured `pattern.json` be a specific JSON schema, or should it be a format negotiated per-pattern? Current working answer: a specific schema with escape hatches, specified separately in `schema/`.
- How are pattern versions handled when the underlying technology evolves? Current working answer: patterns have an `applies_to` field naming specific versions; new versions get new patterns, old patterns are kept as historical records.
- What is the right review burden for pattern acceptance? Current working answer: two maintainer reviews + one cross-AI validation pass + one portability-proof run. Open to revision.

## Status

This is an operating proposal. These principles will be revised based on use. Several of them exist because we noticed something was going wrong and named it; others exist because we expected something would go wrong and named it preemptively. The second category is more likely to be wrong.

Corrections welcome.
