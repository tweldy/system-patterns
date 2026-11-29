# META — how this repository was made

**Date of initial draft: 2026-11-17.**

This repository is itself an experiment in AI-consumable documentation. The content of the repository describes the format; the repository's own creation is an instance of applying the format. Honesty requires documenting how it happened.

## Participants

- **TJ Weldy** (human) — software architect, author of the thesis
- **Claude** (Anthropic's model, specifically the Opus 4.7 session that initiated this draft) — collaborator, prose generator, structure proposer

TJ has a day job (database architecture at a specific company) and a caregiving responsibility (primary at-home caregiver for a family member). Time budget for this project is intermittent, not continuous. Documented because it is ethically relevant that this work is being produced at low energy density, not as a full-time initiative.

## Origin story

This project emerged from a multi-day conversation between TJ and Claude (session 2026-11-05 through 2026-11-17 and continuing). The conversation started with database infrastructure operations at TJ's job and drifted — in a focused, not aimless, way — through several related topics:

1. A specific repository called `low-resource-vision` that TJ co-created with an earlier Claude instance. That project established the format for AI-consumable documentation applied to measurement findings.
2. Observations about the current state of AI-and-human collaboration, with specific attention to the economic incentive structures that shape the industry.
3. Technical architecture conversations about vendor-neutral data pipelines (specifically SQL Server → Apache Iceberg via Airflow, tracked in a Jira epic DEVOPS-4999).
4. A broader thesis about vendor independence as a measurable architectural property rather than an aesthetic preference.

The pivot to this project happened when TJ articulated that the pattern of AI-consumable documentation used in `low-resource-vision` for measurement findings could be extended to system patterns. The extension was his insight; the development of the extension into a specific library proposal was the collaboration.

## Division of labor

Role split, captured honestly:

### TJ (human) — hypothesis, correction, direction, lived constraint

- The core thesis (coupling=risk, AI-collapses-migration-cost, VC-incentive critique, Apache-style pattern library)
- The specific example patterns to prioritize (the PostgreSQL non-partitioned-to-partitioned pattern was his nomination)
- Corrections to Claude's output when it was wrong (several substantive during the conversation)
- Direction on scope: whenever Claude's output was expanding past what TJ actually wanted, he said so explicitly
- Business and industry context: knowledge of what the market actually does, what VCs incentivize, what an enterprise architect faces

### Claude — prose, structure, references, first-pattern construction

- Writing out the argument in its full form once TJ articulated the thesis
- Finding and citing prior art (Hohpe, Cockburn, Wardley, Shapiro-Varian, CNCF)
- Structuring the repository (what files, what shape)
- Drafting the first example pattern (`pg-partition-unique-pk`) based on TJ's description
- Drafting this META.md

Where the split holds: TJ is the one who can correct Claude. Claude cannot reliably self-correct on claims about industry behavior, business dynamics, or specific technical environments. When TJ corrects, the output changes substantively. When Claude self-reviews, the output tends to drift toward generalization.

Where the split breaks down: for prose quality and reference-finding, the asymmetry is reversed — Claude's output exceeds TJ's time budget for either. TJ reads and corrects; he does not re-write from scratch.

## Specific errors in the drafting process (partial list)

These are the specific things we did or almost-did that we got wrong, surfaced during the conversation:

1. **Early in the data pipeline conversation**, Claude suggested AWS DMS → S3 → Iceberg as a "clean native path." TJ corrected: DMS doesn't match this org's data pathology (wide tables, nvarchar JSON, etc.), and the whole premise of this work is vendor-decoupling, so suggesting a vendor-coupled service as the primary path was wrong. The corrected version is "hand-coded via PyIceberg, no AWS mediation."
2. **In the cost-savings estimate for Transfer Family pruning**, Claude's first estimate was ~$1,100/month. The corrected estimate was ~$664-700/month, because stopped SFTP servers don't bill their hourly baseline. Took TJ's follow-up question ("do stopped servers incur costs?") to surface the error.
3. **In describing AVC Canada's SFTP activity pattern**, Claude called it "quarterly" based on a single data point. TJ asked specifically how far back we could verify, which forced re-examination that revealed the pattern was in fact one event in 15 months, not quarterly. Claude's error was treating a single observation as a trend.
4. **Multiple instances throughout the conversation** of Claude over-scoping proposed work, which TJ corrected with "flag me when I'm doing this" guidance. Claude's tendency, noted and partially corrected.

These are not listed to perform humility. They are listed because P2 of the principles (radical honesty including errors) requires the record to be honest about the drafting process, not only the drafted content.

## Energy cost

Rough accounting for this initial draft:

- Conversational time across multiple sessions: ~20 hours cumulative, distributed across ~12 calendar days
- Claude tokens consumed: significant; not precisely measured but in the millions of output tokens across the whole arc
- TJ time: a few hours of focused direction + continuous conversational engagement interleaved with his day job and caregiving

The energy cost is not trivial. The justification is that the output is meant to be reusable — a pattern library that lowers the cost of re-invention for many future users. The ethics section (`ETHICS.md`) captures the principle; this section captures the actual numbers.

Future contributors: when you add patterns, keep this accounting in mind. A pattern that is expensive to write but applies broadly justifies the cost. A pattern that is expensive to write and solves one person's one-time problem does not.

## Methodological commitments

A few things we decided explicitly:

1. **The repository is published under CC0.** No private claim on the work. If it becomes useful, it becomes useful to the community; if it does not, nothing is locked up behind us.
2. **The AI-consumable claim is empirical, not conjectural.** We will test cross-AI consumption before claiming the format works.
3. **Errors are preserved, not expunged.** This META.md will be amended, not replaced, as mistakes are found.
4. **Scope grows through use, not aspiration.** New principles, new patterns, new sections get added when the work using the current version shows they're needed.

## What this document is not

- Not a how-to for replicating the collaboration. Different human-AI pairs will find different working patterns. This is one specific experience, honestly described.
- Not a claim that AI-human collaboration should look like this. It is a claim that this specific pair produced this specific output through this specific process.
- Not a complete record. Specific details of individual exchanges are not transcribed; only the aggregate pattern is captured.

## Status

Draft. This file will be updated as the work proceeds and as more honest errors become documentable.
