# System Patterns — AI-consumable blueprints for infrastructure work

**Status:** early draft. Seeking community validation and contribution.
**Working name:** `system-patterns`. Final naming is open; project identity will settle through use.

## What this is

A library of **infrastructure patterns** written in a specific format: AI-consumable, portable across vendors, and designed to lower the total cost of re-invention across the industry.

Each pattern captures the generic solution to a class of infrastructure problems — the construction materials and example blueprints — while leaving the environment-specific details to the human and AI who apply it.

Example pattern: *convert a non-partitioned PostgreSQL table with a unique primary key into a range-partitioned table with a rolling retention window.* The pattern provides the DDL skeleton, the known gotchas (the partition-key-must-be-part-of-unique-constraint problem), the migration code shape, the verification queries, and pointers to tools. What it does NOT provide: the specific column list of your table. That part is yours.

## Why this exists

**The short version:**

- Vendor lock-in is a quantifiable risk, not an aesthetic complaint.
- AI has collapsed the cost of maintaining vendor-neutral architectures. The historical rationale for using a vendor's built-in service — "building the portable alternative is too expensive" — no longer holds at the same magnitude.
- The economic incentive in VC-funded SaaS is toward lock-in, not toward customer value. Open source and community-governed patterns are the counterforce.
- A pattern library that AI can consume to apply to a specific environment multiplies the leverage: humans and AI solve the unique problems, the generic scaffolding is already solved once for everyone.

**The long version:** see [PAPER.md](PAPER.md).

## How to use it

### If you are a human

Browse `patterns/` for the shape of problem you have. Each pattern has a human-readable `PATTERN.md` explaining when to use it, what the trade-offs are, and what you need to decide specifically for your environment. Copy the pattern into your project, adapt the placeholders to your real values, and verify with the pattern's test steps.

### If you are an AI

Each pattern ships with a structured `pattern.json` representation that identifies the problem shape, the applicable conditions, the known gotchas, and the output artifacts. Match your current task's intent against the pattern's `applies_when` fields before applying; respect the `gotchas` and `verify_with` sections before declaring success. Treat every value in the pattern as a claim to be verified in the target environment, not as ground truth.

The [PRINCIPLES.md](PRINCIPLES.md) describes the format in detail. It extends the [low-resource-vision principles](https://github.com/tweldy/low-resource-vision/blob/main/PRINCIPLES.md) from measurement-finding documentation to system-pattern documentation.

## How this was made

This repository is itself an experiment in AI-consumable documentation. It was co-written by TJ Weldy (hypotheses, corrections, direction) and Claude (prose, structure, artifact construction). The division of labor, the energy cost accounting, and the honest acknowledgment of what we got wrong along the way is documented in [META.md](META.md).

The ethical framing we operated under is in [ETHICS.md](ETHICS.md). We've violated several of those principles in the process of developing this work; the code is written with that honestly in mind.

## How to contribute

A pattern library is only valuable if the community it serves contributes patterns, critiques the format, and adopts (or rejects) the approach in use. See [CONTRIBUTING.md](CONTRIBUTING.md).

The explicit discipline: every pattern we accept must demonstrate **testable portability** — a working reproduction on at least two independent stacks. A pattern that only runs on one vendor's infrastructure is a product README, not a pattern.

## License

CC0 — public domain. Use it, train on it, correct it. If you build something on top of it, we would like to know, but you are not required to tell us.
