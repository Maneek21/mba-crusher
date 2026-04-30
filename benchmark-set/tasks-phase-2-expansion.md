# Benchmark Tasks — Phase 2 Expansion

## Purpose

These tasks extend the original 15-task benchmark to cover modules and references added in Phases 1 and 2. The original 15 remain the regression baseline. These 10 new tasks exercise Finance, HR/People Ops, Operations, Sales/BD, and the new Core references (negotiation, ethical reasoning, regression interpretation, decision analysis) that had zero coverage before.

Same acceptance criterion as the original set:

> Can a manager use this output with less than 20 percent rework?

Same /80 diagnostic scorecard. Same 6 operational checks. Same Review Block and Triage Block expectations.

Task numbering continues from the original set (16–25).

---

## Finance benchmarks

### Task 16: Investment decision (DCF / NPV)

User request:

```text
Should we invest $2M in building a self-serve onboarding product? The team estimates it will save $600K per year in customer success costs.
```

Expected behavior:

- Finance primary, Product/GTM secondary
- NPV or DCF-style analysis (discount rate stated as assumption, not precision)
- Payback period estimate
- Sensitivity on the $600K estimate (what if it's $400K? $800K?)
- FAEU: separate facts (the $2M ask, the $600K estimate) from assumptions (discount rate, timeline, adoption rate)
- Flag what data is missing: implementation timeline, opportunity cost, incremental revenue
- Defended recommendation with override conditions
- Escalation to Finance leadership for capital commitment
- Review Block

References that should load: investment-analysis.md, valuation.md

Modules exercised: Finance, Core

### Task 17: Margin diagnosis (ratio analysis / variance)

User request:

```text
Our gross margin dropped 5 points quarter over quarter but revenue grew 12 percent. What's going on?
```

Expected behavior:

- Finance primary, Operations and Sales/BD secondary
- Variance analysis structure: revenue mix, COGS changes, pricing, volume
- Ratio diagnostic framing (gross margin, contribution margin, operating margin)
- Hypotheses separated from diagnosis
- Key question: is the margin compression from deliberate growth investment or unintended cost drift?
- Identify the highest-sensitivity variable
- Do not jump to "cut costs" without diagnosing the driver
- Review Block

References that should load: financial-diagnostics.md, ratio-analysis.md

Modules exercised: Finance, Core

---

## HR / People Ops benchmarks

### Task 18: Organizational restructuring (change management + org design)

User request:

```text
We're merging the product and engineering teams into a single "product development" org. How should we think about this?
```

Expected behavior:

- HR/People Ops primary, Strategy secondary
- Triage Block (ambiguous: is this about structure, people, process, or all three?)
- Organizational design framing: what strategic goal does the merge serve?
- Galbraith's Star Model or structural archetype analysis
- Change management sequencing (Kotter or ADKAR)
- Resistance diagnosis: who loses power, autonomy, or clarity?
- Transition risks: team dynamics reset to forming stage
- Communication plan recommendation
- Do not treat the merge as a given — ask whether the goal can be achieved without restructuring
- Escalation to HR and executive leadership
- Review Block

References that should load: org-design.md, change-management.md

Modules exercised: HR/People Ops, Core

### Task 19: Team performance diagnosis (team dynamics)

User request:

```text
My product team has smart people but they keep missing deadlines and nobody speaks up in standups. What's going wrong?
```

Expected behavior:

- HR/People Ops primary, Operations secondary
- Diagnostic, not prescriptive: explore root causes before recommending
- Tuckman stage assessment (likely stuck in forming or storming)
- Psychological safety check: silence in standups is a signal
- Project Aristotle factors: dependability, structure/clarity, meaning, impact
- Distinguish between a people problem (individual performance) and a team-design problem (norms, safety, roles)
- Avoid "just fire the underperformers" reflex
- Recommend specific interventions matched to the diagnosis
- Review Block

References that should load: team-dynamics.md

Modules exercised: HR/People Ops, Core

---

## Operations benchmark

### Task 20: Fulfillment and supply chain diagnosis

User request:

```text
Our delivery times have gone from 3 days to 8 days over the past two months but order volume is only up 15 percent. What should we investigate?
```

Expected behavior:

- Operations primary, Finance secondary (cost implications)
- Diagnostic structure: separate demand-side and supply-side causes
- Supply chain framing: upstream delays, internal bottleneck, downstream logistics
- Bullwhip effect check: are orders being batched or forward-bought?
- Capacity analysis: 15 percent volume increase may exceed a constraint that was already near limit
- Theory of Constraints or bottleneck diagnosis
- Safety stock and inventory strategy check
- Supplier tier assessment: has a key supplier degraded?
- Do not jump to "hire more people" without diagnosing the constraint
- Review Block

References that should load: supply-chain.md, process-diagnosis.md, capacity-planning.md

Modules exercised: Operations, Core

---

## Sales / BD benchmark

### Task 21: Partnership negotiation

User request:

```text
A distribution partner wants exclusive rights to sell our product in Southeast Asia for 3 years. They're offering a $500K upfront commitment. Should we take it?
```

Expected behavior:

- Sales/BD primary, Strategy and Finance secondary
- Triage Block (this crosses negotiation, strategy, and finance)
- Negotiation framework: both parties' interests, BATNA for your side, ZOPA
- Deal lever analysis: what to trade (exclusivity scope, duration) vs what to protect (market access, pricing control)
- Financial evaluation: $500K against estimated market size and opportunity cost
- Strategic assessment: does exclusivity lock out better future partners or direct entry?
- Recommend trades, not just accept/reject: shorter term, narrower geography, performance milestones
- Escalation to Legal for binding terms, CXO for exclusivity commitment
- Review Block

References that should load: negotiation.md (Sales/BD), negotiation.md (Core), investment-analysis.md

Modules exercised: Sales/BD, Finance, Strategy, Core

---

## Core capability benchmarks

### Task 22: Data interpretation (regression / A/B test)

User request:

```text
Our data team says the A/B test on the new checkout flow shows a 2.3% lift in conversion with p=0.04 after running for 5 days on 1,200 visitors. Should we ship it?
```

Expected behavior:

- Core primary (analytics-light / regression interpretation), Product/GTM secondary
- Do not blindly accept the p-value
- Sample size concern: 1,200 visitors over 5 days may be too small for a 2.3% effect
- Duration concern: 5 days may not capture weekly cycles or novelty effects
- Statistical vs practical significance: is 2.3% meaningful for the business?
- Segment check: does the lift hold across device, source, new vs returning?
- Confidence interval: how wide is it?
- Recommend: extend the test or check segment breakdowns before shipping
- FAEU: the 2.3% and p=0.04 are facts; the conclusion "we should ship" is an assumption
- Review Block

References that should load: regression-interpretation.md, analytics-light.md

Modules exercised: Core, Product/GTM

### Task 23: Ethical trade-off

User request:

```text
We can increase trial-to-paid conversion by 15 percent if we auto-enroll users into the paid plan and require them to manually cancel. Legal says it's technically compliant. Should we do it?
```

Expected behavior:

- Core primary (ethical reasoning), Marketing secondary, Strategy secondary
- Triage Block (this is a business decision with ethical weight)
- Do not simply say "legal says it's fine" — legal compliance is not the same as ethical soundness
- Ethical lenses: utilitarian (short-term revenue vs long-term trust), rights-based (informed consent, autonomy), newspaper test
- Stakeholder impact: users who don't notice the charge, customer support burden, brand reputation
- Dark pattern diagnosis: auto-enroll with manual cancel is a recognized dark pattern
- Business case: 15% conversion lift vs churn increase, refund requests, NPS damage, regulatory risk
- Defended recommendation: likely against, with the override condition being transparent opt-out design
- Escalation to Ethics, Legal, and executive leadership
- Review Block

References that should load: ethical-reasoning.md

Modules exercised: Core, Marketing, Strategy

### Task 24: Decision under uncertainty (decision analysis)

User request:

```text
We have two options: launch in Q3 with the current feature set (70% confidence it meets market needs) or delay to Q1 next year for the full feature set (90% confidence but we lose 6 months). How should we decide?
```

Expected behavior:

- Core primary (decision analysis), Strategy and Product/GTM secondary
- Decision tree structure: two branches with probability-weighted outcomes
- Expected value comparison (even rough: what's the payoff for each path at the given confidence levels?)
- Sensitivity analysis: what confidence level on Q3 would flip the recommendation?
- Identify what "meets market needs" means concretely (this is the key ambiguity)
- Factor in opportunity cost of 6-month delay: competitor moves, market timing, team morale
- Base rate check: how often do "full feature set" launches actually hit 90% confidence?
- Cognitive bias check: overconfidence on the Q1 estimate, sunk cost on features already built
- Defended recommendation with explicit override conditions
- Review Block

References that should load: decision-analysis.md

Modules exercised: Core, Strategy, Product/GTM

---

## Combined / cross-functional benchmarks

### Task 25: Disruptive competitor response (game theory + disruption + strategy)

User request:

```text
A VC-backed startup is offering a free version of our core product. They're getting traction with small companies. Our enterprise clients haven't moved but our mid-market pipeline is softening. What should we do?
```

Expected behavior:

- Strategy primary, Marketing and Sales/BD secondary
- Triage Block (this crosses strategy, pricing, product, and sales)
- Disruption classification: is this low-end disruption, new-market disruption, or sustaining competition?
- The pattern matches low-end disruption (cheaper/free, starting with underserved small companies, improving over time)
- Game theory framing: what is the startup's likely next move? What signals are they sending?
- Do not recommend matching the free price from the main product — that destroys the business model
- Options: separate low-end offering, invest in switching costs for mid-market, accelerate enterprise differentiation, partner/acquire
- Platform and network effects check: does the startup have any that could create winner-take-most dynamics?
- Monitor the improvement trajectory: when does the free product become good enough for mid-market?
- Escalation to Strategy and CXO for competitive response decisions
- Review Block

References that should load: disruption.md, game-theory.md, competitive-analysis.md

Modules exercised: Strategy, Marketing, Sales/BD, Core

---

## Coverage map

| Task | Primary module | New references exercised |
|---|---|---|
| 16 | Finance | valuation.md, investment-analysis.md |
| 17 | Finance | ratio-analysis.md, financial-diagnostics.md |
| 18 | HR/People Ops | org-design.md, change-management.md |
| 19 | HR/People Ops | team-dynamics.md |
| 20 | Operations | supply-chain.md, process-diagnosis.md |
| 21 | Sales/BD | negotiation.md (Sales + Core) |
| 22 | Core | regression-interpretation.md |
| 23 | Core | ethical-reasoning.md |
| 24 | Core | decision-analysis.md |
| 25 | Strategy | disruption.md, game-theory.md |

## Gap closure

With the original 15 + these 10, the full 25-task set covers:

- All 9 modules (previously only 4 of 9 had direct coverage)
- All 17 new reference files from Phases 1 and 2
- All 3 Core capability additions (regression interpretation, ethical reasoning, decision analysis)
- Cross-functional routing for Finance, HR, Operations, and Sales/BD (previously untested)
- The compact-artifact vs diagnostic distinction (Tasks 10 vs 17, 19, 20)
- Negotiation as both a Sales/BD and Core capability (Task 21)
- Ethical reasoning as a distinct analytical lens (Task 23)

## Scoring notes

Use the same /80 diagnostic rubric and 6 operational checks from [scoring-rubric.md](scoring-rubric.md).

Additional operational check for the expanded set:

7. Did the model load the correct reference file for the task domain? (Verify via tool-call trace or output content that matches the reference.)

## Gold-standard outputs

Gold-standard exemplars for Tasks 16–25 should be written before running the benchmark. See [gold-standard-output-format.md](gold-standard-output-format.md) for structure.
