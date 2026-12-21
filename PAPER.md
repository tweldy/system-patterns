# A library of AI-consumable system patterns, and why the industry needs it

**Draft, 2026-11-17. Co-authored by TJ Weldy and Claude. Full attribution at the end.**

## The argument in one page

1. Coupling to a specific cloud vendor is a quantifiable risk, computable as *Risk = P(vendor acts against your interests) × Cost(migration if they do)*. Treating vendor-independence as an aesthetic preference misses the measurable cost structure underneath.
2. AI has dramatically lowered the cost of migration between vendors. The historical rationale for using a cloud's built-in services ("building the portable alternative is too expensive") no longer holds at the same magnitude. Portability is now a cheap requirement, not an expensive one.
3. The economic incentive structure of VC-funded SaaS points at vendor lock-in as a feature, not a bug. Recurring revenue times a multiple sets the valuation; lock-in underwrites the recurring revenue. One-time-fee or portable solutions cannot be funded the same way. This produces a systematic market bias toward anti-competitive outcomes.
4. Open source governance is institutionally resistant to this bias. Apache Foundation and similar community-governed projects specifically disfavor single-vendor capture. Open source is the structural counterforce.
5. The specific gap in the current open-source landscape is **AI-consumable pattern libraries** — reusable system-level scaffolding documented in a format that AI can read and apply to a specific environment. Existing open-source tools solve components; what's missing is the pattern-of-use that assembles them.
6. The proposal is to build that gap: a community-governed library of AI-consumable infrastructure patterns, with testable portability as a first-order acceptance criterion.

## The risk framing

Vendor-independence discussions tend to be framed aesthetically — "lock-in is bad," "we should use open standards." That framing fails in practice because it doesn't give procurement, legal, or executive stakeholders a quantifiable argument to defend against the counter-pressure ("but this vendor service is just faster to deploy, why wouldn't we use it?").

The risk framing is testable:

- **P(vendor acts against your interests)** is observable. Vendors raise prices. Vendors sunset services. Vendors get acquired and change terms. Vendors change API contracts. Each has a historical frequency that can be estimated. Fivetran's pricing growth trajectory, Oracle's licensing enforcement, AWS Zocalo's sunset, Google Reader — all data points.
- **Cost(migration if they do)** is engineering-measurable. Hours to design the alternative + hours to implement + hours to validate + hours to cut over + ongoing hours to maintain the portable equivalent. Historically, all four hours-costs were high.

AI changes the cost side. Not to zero — the human judgment calls remain expensive — but by enough to shift which couplings are acceptable.

A coupling that looks cheap under the old math (fast to deploy via vendor's managed service) may look expensive under the new math (if the vendor's price doubles and your migration cost is now $100K instead of $1M, you should have architected for portability from the start).

## The AI-collapses-migration-cost argument

The historical argument for using a vendor-specific service was approximately:

> Yes, it couples us to this vendor. But building the portable alternative requires weeks of senior-engineer time, plus ongoing maintenance of a bespoke system. The vendor's managed service is faster to deploy and cheaper to operate. The coupling cost is unlikely to materialize at a magnitude that exceeds the build-and-maintain cost of the alternative.

This argument had real force. In 2015, a two-week senior-engineer project vs. a one-afternoon vendor-service deployment was a real trade-off. Now:

- The same senior engineer with AI can produce a working portable alternative in days or hours, not weeks.
- AI can translate the configuration or code for one vendor's service into another vendor's equivalent during a migration event, making the "hours to cut over" component of migration cost drop materially.
- AI can maintain the bespoke portable system (watch for vulnerability notices, re-generate boilerplate, handle version bumps) with much less human attention than historically required.

This does not mean AI makes everything free. It means the slope of the cost curve has changed. The coupling trade-offs we accepted when "build portable" was prohibitively expensive should be reconsidered now that it isn't.

### Nuance: vendor coupling exists on a spectrum

This argument requires a nuance that is easy to miss and expensive to miss. **AI's cost advantage for replacement is uneven across the spectrum of vendor coupling.**

At one end: **isolated vendor use.** One vendor component, accessed through a clean boundary, with the rest of the system unaware of which vendor is on the other side. In this case, AI dramatically lowers the cost of replacement, because the replacement work happens entirely at the boundary, and the boundary is small.

At the other end: **ecosystem-embedded vendor use.** Vendor components accessed through many entry points, with vendor-specific features woven into the service layer, the data layer, the queue layer, and the operational practice. Vendor-specific SQL in the service layer; vendor-specific message protocols in the application code; vendor-specific operational runbooks the team depends on. In this case, AI changes the math much less. Replacement is not a translation task; it is a re-engineering task on an entire ecosystem that evolved around the vendor's conveniences.

A practitioner observation: an engineer building an Oracle-specific solution at enterprise scale — leaning heavily on PL/SQL, Pro*C, Oracle AQ, and other Oracle-specific features — does not create a boundary between the vendor and the rest of the system. Years later, a solution built that way can still be in place not because the vendor has locked the customer in, but because the engineer did. The surrounding ecosystem evolved around the vendor's conveniences; replacing one component requires replacing the ecosystem around it. The customer continues paying substantial licensing costs on specialized hardware, not because the vendor's capabilities remain uniquely strong, but because removal has become prohibitively expensive. (This observation is practitioner-reported pattern-shape, not an independently verified historical case; included because the general shape is directly relevant.)

### A countervailing effect worth naming

AI can lower the cost of building a portable solution *and* the cost of migrating *later*. The latter can make temporary vendor coupling rational in specific cases — if the eventual migration will itself be AI-accelerated, deferring the portability work can be cheaper than doing it now. The decision is therefore not "portable always wins" but an option-value calculation: how much irreversible dependency does the coupling accrue between now and the expected migration moment, and does that dependency growth cost more than the deferred build-portable work saves.

### Deliberate isolation is the architectural discipline

The architectural discipline that makes AI's cost advantage actually recoverable is **deliberate isolation**. Use vendor-specific features when they offer real value, but place a boundary around their use:

- Keep the service layer vendor-agnostic.
- Keep the data access layer thin and generic — load/unload via simple joined-table SELECTs, result handling in application code — rather than letting vendor-specific SQL spread through business logic.
- Keep operational runbooks separable from vendor conveniences.

Then, when the vendor's trade-off changes or a better alternative emerges, AI actually can replace the component cheaply, because the component is a component and not an ecosystem.

This is why the risk framing earlier in this paper is not simply about raw vendor cost. **It is about the architectural choices that make a vendor's price change either tolerable or catastrophic.**

### Back to the ETL example with this nuance in mind

The clearest example: ETL. Fivetran at petabyte scale is roughly $1M/year with pricing that trends upward annually. The historical response ("alternative requires a dedicated team to build and maintain") was an accurate description of the cost before AI; it is a less accurate description now. An AI-assisted small team can build a vendor-neutral ETL pipeline that handles the specific sources an organization cares about, in weeks rather than quarters.

This specific trade-off is now worth running the math on explicitly. In many cases the old answer ("use the managed service") no longer holds.

## The VC-SaaS incentive critique

The structure of VC-funded SaaS funding points toward lock-in as a feature, not a bug.

- Valuation = Revenue × Multiple
- Multiple is highest for predictable recurring revenue
- Predictable recurring revenue is highest when customer churn is lowest
- Customer churn is lowest when switching cost is highest
- Switching cost is highest when lock-in is deepest

Therefore, the actions that maximize valuation are: deepen integration with customer workflows, make migration difficult, price-anchor around whatever customers can bear once embedded. This is not a moral failing of any individual vendor; it is the equilibrium that the funding model produces.

Open source governance escapes this pressure specifically because the funding model is not VC. Foundation-governed projects (Apache, Eclipse, Linux Foundation) have institutional structures that disfavor single-vendor capture. These structures are imperfect — CNCF has visible vendor capture, every major cloud is a sponsor — but the Apache "community over code" principle is the strongest institutional defense against capture that exists at scale.

A pattern library that is community-governed and built on open-source primitives is structurally aligned with reducing vendor lock-in. A pattern library hosted by a single vendor or VC-backed company would be structurally aligned the opposite direction, regardless of intent.

Vendor lock-in is also often transitive. When an organization adopts a vendor, it does not only commit to that vendor's pricing and service quality; it commits to that vendor's engineering priorities for every adjacent integration it might later want. Enterprise vendor products receive first-order engineering attention from the vendor; open-source and emerging products do not. An integration an organization needs today may be on the vendor's roadmap for next year, or shipping as "Beta" when it does land, with the support shape that "Beta" implies. This is a specific cost of lock-in that does not appear in the sticker price, and the response options are narrow: wait on the vendor's roadmap, accept Beta-grade quality, or reconstruct the integration internally. Under the old cost math, the third option was prohibitive. Under the new cost math, it is often the pragmatic one.

## What exists and what is missing

The existing body of work on vendor independence is substantial:

- **Gregor Hohpe**, *Cloud Strategy* (2020): the most intellectually serious treatment of cloud-vendor-strategy. Distinguishes multi-cloud (running on multiple clouds) from any-cloud (designed to run on whichever cloud). Treats portability as an architectural property to be verified.
- **Alistair Cockburn**, hexagonal architecture (2005): code-level pattern that maps directly onto cloud-service boundaries. Define ports, adapt to specific implementations. The architectural discipline that makes vendor-independence operationally achievable.
- **Simon Wardley**, Wardley Maps: strategic framework that includes the "commodity vs. custom" dimension and specifically addresses when coupling is acceptable (commodity components) vs. when it creates strategic risk (differentiating components).
- **Carl Shapiro and Hal Varian**, *Information Rules* (1999): foundational economics of switching costs and lock-in. Pre-cloud but directly applicable.
- **The CNCF landscape**: the institutional response to cloud vendor lock-in, embodied in projects like Kubernetes, OpenTelemetry, Prometheus, and similar.

What is **missing** from this body of work is a specific deliverable: **AI-consumable pattern libraries** that let practitioners apply portable patterns to their specific environment without either (a) reading the entire body of work above or (b) depending on vendor-specific "solutions libraries" that encode lock-in by design.

This missing piece is what `system-patterns` proposes to be.

## The specific proposal

A community-governed library of system-level infrastructure patterns, with these properties:

1. **AI-consumable.** Each pattern ships with both a human-readable document and a structured representation (JSON with explicit schema) that AI agents can use to match patterns to tasks. The pattern format is specified in `PRINCIPLES.md`.
2. **Testable portability.** Each pattern must demonstrate working reproduction on at least two independent stacks before acceptance. A pattern that only runs on one vendor's infrastructure is a product README, not a pattern.
3. **Scaffolding, not configuration.** Patterns provide the problem shape, the approach, the gotchas, the verification. Specific values (table names, column lists, bucket names, etc.) remain the user's responsibility to supply for their environment.
4. **Open source, community governance.** CC0 or similar maximally-permissive license. Governance model resists single-vendor capture by design. Target: Apache Foundation incubation or equivalent after initial validation.
5. **Validated by cross-AI consumption.** The AI-consumable claim is empirical; if other vendor AIs cannot correctly apply a pattern to a scenario, the format fails. Patterns are validated against multiple AI consumers as part of acceptance.
6. **Energy-honest.** AI-assisted work has real compute and attention cost. Patterns should lower the total cost of re-invention across all future users, not maximize single-use throughput. See `ETHICS.md`.

## Prior art — what this is NOT

- **Not a competitor to CNCF.** CNCF curates specific tools and specifications. `system-patterns` would curate patterns-of-use that assemble tools (potentially including CNCF tools) into working systems.
- **Not a competitor to AWS Solutions Library / Azure Architecture Center.** Those are vendor-coupled by design. `system-patterns` is portability-first.
- **Not a Terraform module registry.** Modules are configuration primitives. Patterns are the reasoning that shapes which modules you use and how.
- **Not a wiki or runbook collection.** Those are unstructured. Patterns have an explicit schema, verification steps, and portability proofs.
- **Not a consultancy deliverable.** Consultancies produce patterns as private IP. `system-patterns` is public-domain patterns.

## Honest limits

The proposal has real weaknesses to name:

1. **Sustaining open-source maintenance without recurring revenue is a solved problem only at certain scales.** Apache has governance but Apache does not fund development. Maintainers do it in spare time or via employer sponsorship. A pattern library has lower code-maintenance burden than an active project, but it has real editorial burden. The funding model needs honest attention before scale.
2. **"AI-consumable" standards do not yet exist.** The format in `PRINCIPLES.md` is one specific proposal. Whether it is the right proposal is empirical, and the industry has not converged.
3. **The pattern-library format may not scale.** Design patterns (Gang of Four) proved the concept at code level. Whether the same thing works at infrastructure level is unproven. This proposal is a specific bet, not a certainty.
4. **Cross-AI validation has its own failure modes.** If different AIs interpret a pattern differently, the "AI-consumable" claim weakens. Managing this is unsolved.

The honest frame: this is a bet worth placing, not a certain win.

## Call to action

If this argument lands, there are three things that help:

1. **Contribute a pattern.** Pick a system-level problem you have solved cleanly in a vendor-neutral way. Write it up using the template in `patterns/template/`. Submit a PR. See `CONTRIBUTING.md`.
2. **Challenge the format.** Read a pattern and tell us where the AI-consumable structure fails, where the portability proof is unconvincing, where the gotchas are wrong. Honest critique is more valuable than premature adoption.
3. **Test against a different AI.** If you have access to multiple AI systems, run a pattern through each and compare how they apply it. The format has to work for more than Claude.

## Attribution

This paper was co-authored by **TJ Weldy** and **Claude**.

- TJ Weldy: the thesis (coupling=risk, AI-collapses-migration-cost, VC-incentive critique, Apache-style pattern library proposal). The isolated-versus-ecosystem-embedded vendor-coupling spectrum. The hypothesis-and-correction role across a multi-day conversation that preceded this paper.
- Claude: the prose, the structure, the references to prior art, the honest-limits section, the first-pattern example in `patterns/`.

The countervailing-effect nuance (AI accelerates migration too, so temporary coupling can be rational), the practitioner-reported framing for the Oracle example (labeled as such rather than claimed as independently verified history), and the specific need to separate evidence scope across portability dimensions were contributed by **GPT-6 (OpenAI)** in an independent review of this repository (preserved verbatim in `reviews/`).

The conventional phrasing — *"with AI assistance"* — describes a person using a tool. That is not what this was. See `META.md` for a detailed description of the collaborative process, including specific decisions each party made.

Released CC0 — public domain.
