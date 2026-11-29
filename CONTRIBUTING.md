# Contributing

**Status:** early. The contribution process below is proposed, not yet battle-tested.

## What we're looking for

System-level infrastructure patterns that:

1. Solve a class of problem (not one specific environment's instance)
2. Can be applied by an AI consumer to a specific environment via the pattern's structure
3. Have been demonstrated to work on at least two independent stacks
4. Carry the gotchas, verification, and references that let a user succeed on first application

## What we're not looking for

- Vendor-specific "solutions" — those belong in that vendor's documentation
- Code snippets without context — those belong in a gist or Stack Overflow
- Monolithic patterns that describe entire systems — those belong in `playbooks/` (not yet implemented)
- Patterns without portability proofs — see P18 in `PRINCIPLES.md`

## The format

Every pattern lives in `patterns/<pattern-slug>/` with these files:

### Required

- **`PATTERN.md`** — human-readable pattern document
- **`pattern.json`** — structured representation (see schema in `template/pattern.json`)
- **`portability.md`** — list of stacks the pattern has been tested on, with reproduction notes
- **`gotchas.md`** — known failure modes, each as a structured record

### Optional (as applicable)

- **`examples/`** — code and configuration examples with inline comments marking shape vs. parameters
- **`references.md`** — pointers to tools, documentation, and prior art

## The quality bar

A pattern is ready to submit when:

- [ ] `PATTERN.md` states the problem shape in its first 200 words. A reader whose problem is not that shape can exit cleanly.
- [ ] `pattern.json` has an `applies_when` field with natural-language intent phrases, not keywords.
- [ ] The prose and the structured representation do not disagree — same facts in both, checker passes.
- [ ] Code examples (if any) carry inline comments marking which lines are shape and which are parameters.
- [ ] Gotchas are documented as structured records, each with: what, when, detect, workaround.
- [ ] Portability has been demonstrated on at least two distinct stacks. The procedure is written down.
- [ ] Cross-AI validation has been run. At least two distinct AI consumers were able to apply the pattern to a hypothetical environment and produce substantively equivalent output.
- [ ] Energy accountability: the pattern's expected use-case is broad enough to justify its maintenance cost. If it only applies to one environment, it is a case study, not a pattern.

## The review process

1. **Open a PR** with the pattern in `patterns/<slug>/`.
2. **Two maintainer reviews** — one for substance (does this solve a real problem well?), one for format (does it meet the principles?).
3. **Cross-AI validation** — a reviewer runs the pattern through at least two AI consumers (different vendors, different generations) applied to a hypothetical environment. Divergent outputs are investigated and the pattern is revised.
4. **Portability proof** — the reviewer runs the pattern's reproduction on at least one stack other than the author's original. If this fails, the portability claim is downgraded.
5. **Merge** once all three above pass.

Early in the project's life, this process will be lightweight because there aren't many maintainers. As the project grows, this hardens.

## Governance

Early-stage: the project operates on consensus among active maintainers. There is no formal governance board yet.

Target: Apache Foundation incubation after the initial pattern library (target: 20+ patterns, 6+ months of active use, 3+ contributors) is in place. Apache governance is specifically designed to resist single-vendor capture, which matches the project's ethical goals.

## Licensing

All contributions are CC0 (public domain). By contributing, you agree to release your contribution under CC0.

If this is a problem for your employer, discuss with your employer before contributing. The CC0 license is the price of admission; it is non-negotiable because the project's core premise depends on patterns being freely usable, including for training AI consumers.

## Attribution

Pattern authors are credited in each pattern's `PATTERN.md` in an `authors` field. The project itself attributes all contributors in a central `AUTHORS.md` (to be added when the first external contributor lands).

AI involvement in pattern authorship should be attributed per the ethics code (see `ETHICS.md`). "Co-created with AI" and named-AI-model attribution is expected when AI did substantive work.

## Feedback without contribution

If you've read a pattern and found a gotcha we didn't document, or a case where the pattern doesn't apply when it looks like it should, or a cross-AI failure, open an issue. Honest critique is more valuable than premature adoption.

## Code of conduct

Standard respectful-community norms. If the project grows to need formal documentation, we'll adopt the Contributor Covenant. Until then: no harassment, assume good faith, disagree about ideas not people.

## Contact

Project home: (TBD — will be filled in when the public repository is created)
Primary maintainer: TJ Weldy (contact via GitHub)
Primary AI collaborator: Claude (Anthropic); interactions are documented in `META.md`
