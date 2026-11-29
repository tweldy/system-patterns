# Pattern: [short name — three to six words]

**Pattern id:** `pattern-slug` (never reused; see P11 in `../../PRINCIPLES.md`)
**Date validated:** YYYY-MM-DD
**Environment this was validated against:** (e.g., PostgreSQL 16.14, Airflow 2.9, S3-compatible object storage)
**Authors:** [human author], [AI model if co-created]

## Problem shape — exit here if this isn't yours

In 200 words or less: what is the class of problem this pattern solves? A reader whose problem is not this shape should be able to leave cleanly after reading this section.

## When to use

- Intent phrases that an AI consumer might match against. Phrased from the agent's perspective.
- "I am about to [verb] [thing] with [constraint]."
- "I need to [outcome] when [precondition]."

## When NOT to use

- Explicit anti-patterns: cases where this pattern looks like it fits but will produce the wrong outcome.
- Named failure modes that should trigger looking at a different pattern instead.

## Approach

The strategy in 2-5 numbered steps. Each step names what is done and why — mechanism, not just verdict.

1. Step one with its reason.
2. Step two with its reason.
3. Step three with its reason.

## Required decisions (user-specific)

Each decision lists:
- **What you decide** — the specific choice a user must make
- **What informs the decision** — factors to consider
- **Default if unsure** — a recommended starting point

Examples:

### Decision 1: [specific choice]
- What informs: [considerations]
- Default: [recommended starting point]

## Reference implementation

Pointers to `examples/` with notes on which pieces are shape (do not change) and which are parameters (change for your environment). Inline comments in the examples themselves do this at the line level.

## Verification

Specific tests a user runs to confirm the pattern was applied correctly in their environment:

1. Run [specific command / query]. Expect [specific output shape].
2. Check [specific condition]. Expect [specific result].

If verification fails, see `gotchas.md` for likely causes.

## Gotchas

Summary pointer to `gotchas.md`. Each gotcha is a structured record with: what, when, detect, workaround.

## Portability

Summary pointer to `portability.md`. Lists which stacks this pattern has been tested on and with what results.

## Edge cases not covered

- Explicit statement of adjacent cases this pattern does NOT address.
- "If your situation is X, this pattern does not apply; see [other pattern]."

## References

Pointer to `references.md`. External documentation, tools, and prior art.

## What is intentionally NOT in this pattern

- Things outside the pattern's scope that a reader might expect.
- Related patterns handled elsewhere.
- Decisions deliberately left to the human-AI collaboration rather than the pattern.
