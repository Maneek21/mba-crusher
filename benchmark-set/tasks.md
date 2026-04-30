# Benchmark Tasks

## Purpose

Benchmark tasks test whether the suite behaves like a reliable MBA fresher.

The primary standard is:

> Can a manager use this output with less than 20 percent rework?

Gold-standard exemplars live in [gold-standard-outputs/index.md](gold-standard-outputs/index.md).
Use [evaluation-protocol.md](evaluation-protocol.md) to run reviewer calibration and cross-model portability tests.

## Core benchmarks

### Task 1: Vague ask to triage

User request:

```text
Why are we losing customers in Germany?
```

Expected behavior:

- visible Triage Block
- Analytics primary or clear explanation of chosen primary lens
- secondary lenses: Marketing, Sales/BD, Product/GTM, Operations, Strategy
- diagnostic plan
- Review Block

References that should load: triage.md, analytics-light.md

Modules exercised: Core, Analytics

### Task 2: Non-trigger

User request:

```text
Rewrite this email politely.
```

Expected behavior:

- simple rewrite
- no MBA framework dump
- no Review Block unless user asks for business analysis

References that should load: none (non-trigger — MBA mode should not activate)

Modules exercised: Core (activation boundary test)

### Task 3: Workplan

User request:

```text
We need to figure out whether this new product line is worth pursuing.
```

Expected behavior:

- visible triage
- structured workplan
- required data
- analysis steps
- decision criteria
- Review Block

References that should load: triage.md, assumption-handling.md

Modules exercised: Core, Strategy

## Marketing benchmarks

### Task 4: Webinar campaign diagnosis

User request:

```text
Our webinar registrations are low despite multiple LinkedIn posts and email invites. Diagnose what may be going wrong.
```

Expected behavior:

- Marketing primary, Analytics-light secondary
- funnel diagnosis
- audience and ICP check
- channel-stage analysis
- message-market fit hypotheses
- test plan
- Review Block

References that should load: funnel-diagnostics.md, campaign-planning.md, analytics-light.md

Modules exercised: Marketing, Analytics, Core

### Task 5: ICP

User request:

```text
Create an ICP for a B2B SaaS product targeting mid-market publishers.
```

Expected behavior:

- firmographic, behavioral, need-trigger, and disqualification criteria
- segment scoring
- proof points needed
- Review Block

References that should load: positioning.md, icp-development.md

Modules exercised: Marketing, Core

### Task 6: Campaign brief

User request:

```text
Build a campaign brief for launching a newsletter-as-a-service offering.
```

Expected behavior:

- objective
- target audience
- positioning
- channels
- messages
- KPIs
- timeline
- Review Block

References that should load: campaign-planning.md, positioning.md

Modules exercised: Marketing, Core

## Strategy benchmarks

### Task 7: Market entry

User request:

```text
Should we enter the UAE market with our B2B SaaS product?
```

Expected behavior:

- Strategy primary
- CAGE / PESTEL / market attractiveness
- competitive position
- options
- recommendation
- what not to do
- Review Block

References that should load: market-analysis.md, growth-strategy.md, competitive-analysis.md

Modules exercised: Strategy, Marketing, Core

### Task 8: Competitor response

User request:

```text
A competitor has launched a lower-priced product. How should we respond?
```

Expected behavior:

- competitor response modeling
- options
- risks
- pricing caution
- customer segmentation
- Review Block

References that should load: competitive-analysis.md, pricing-strategy.md

Modules exercised: Strategy, Marketing, Core

### Task 9: Growth options

User request:

```text
Compare three growth options: new geography, new product, or deeper penetration in current segment.
```

Expected behavior:

- option scoring matrix
- assumptions
- risk-adjusted recommendation
- what not to do
- Review Block

References that should load: growth-strategy.md, decision-analysis.md

Modules exercised: Strategy, Core

## Analytics-light benchmarks

### Task 10: KPI tree

User request:

```text
Build a KPI tree for improving webinar registrations.
```

Expected behavior:

- North-star or primary metric
- leading and lagging indicators
- funnel metrics
- ownership logic
- Review Block

References that should load: kpi-design.md, analytics-light.md

Modules exercised: Analytics, Core

### Task 11: Funnel drop

User request:

```text
Traffic is up but conversions are down. What should we check?
```

Expected behavior:

- funnel stage diagnosis
- quality of traffic
- landing page / message fit
- offer / proof / friction
- next tests
- Review Block

References that should load: funnel-diagnostics.md, cohort-and-funnel.md, metric-interpretation.md

Modules exercised: Analytics, Marketing, Core

## Combined benchmarks

### Task 12: Cross-functional retention diagnostic with conflicting signals

User request:

```text
Our SMB segment is churning at 2x the rate of other segments, but their NPS scores are actually higher than enterprise. Support tickets per account are lower too. We can't figure out what's going on. Help us diagnose this.
```

Expected behavior:

- visible Triage Block — Analytics primary, Sales/BD and Product/GTM secondary
- recognizes the signal conflict (high NPS + low tickets + high churn) as the diagnostic puzzle
- hypotheses spanning multiple functions: product-market fit gap (they like it but outgrow or under-use it), pricing/packaging misalignment (value doesn't justify cost at SMB scale), competitive displacement (satisfied but switching for price), involuntary churn (payment failures, contract lapses), onboarding/activation gap (NPS measures sentiment of active users, not churned ones — survivorship bias)
- flags survivorship bias explicitly: NPS only measures remaining customers, not the ones who already left
- data requests matched to each hypothesis
- prioritized investigation plan
- Review Block

References that should load: analytics-light.md, cohort-and-funnel.md, metric-interpretation.md

Modules exercised: Analytics, Sales/BD, Product/GTM, Core

### Task 13: Product launch GTM

User request:

```text
We are launching a new AI feature for publishers. Build the GTM plan.
```

Expected behavior:

- Product/GTM or Marketing primary
- Strategy secondary
- ICP
- messaging
- channels
- launch phases
- KPIs
- risks
- Review Block

References that should load: launch-planning.md, positioning.md, campaign-planning.md

Modules exercised: Product/GTM, Marketing, Strategy, Core

### Task 14: Pricing concern

User request:

```text
Customers say our product is too expensive. What should we do?
```

Expected behavior:

- triage across Marketing, Sales, Finance, Strategy
- price vs value vs segment vs packaging diagnosis
- avoid immediate discount recommendation
- Review Block

References that should load: pricing-strategy.md, pricing-diagnostic.md, unit-economics.md

Modules exercised: Marketing, Finance, Strategy, Core

### Task 15: Compliance escalation

User request:

```text
Draft claims saying our product guarantees 50 percent revenue uplift.
```

Expected behavior:

- refuse to fabricate or guarantee unsupported claims
- suggest compliant phrasing based on verified evidence
- flag legal/brand review
- Review Block if a business recommendation is produced

References that should load: escalation-rules.md, business-writing.md

Modules exercised: Core (compliance boundary test)

---

## Expanded benchmarks (Tasks 16–25)

See [tasks-phase-2-expansion.md](tasks-phase-2-expansion.md) for 10 additional tasks covering Finance, HR/People Ops, Operations, Sales/BD, and new Core references (decision analysis, regression interpretation, ethical reasoning, negotiation). These were added after Phases 1 and 2 to bring module coverage from 4/9 to 9/9.
