# Deployment Profiles

## Purpose

As per plan, this document defines how to load the MBA Associate MVP with the least runtime noise and the highest practical usefulness.

Use these profiles when configuring OpenClaw, Hermes, or stronger general-purpose agents for business work.

## MVP baseline lock

The current MVP baseline is now locked around:

- `mba-associate-core-light`
- `mba-associate-marketing`
- `mba-associate-strategy`
- analytics-light behavior embedded in Core

Supported supervised-production floor:

- Anthropic: Sonnet-class or stronger
- OpenAI: GPT-5.4-class or stronger

Do not treat Haiku-class or GPT-5.4-mini-class as the default benchmark-sensitive production floor.

## Core principle

Do not load the whole suite by default.

Use:

```text
Thin Core + only the function pack needed for the current workspace
```

This keeps triggering cleaner, reduces framework bloat, and makes weaker models more reliable.

## Profile 1: Core-Only Assistant

### Load

- `mba-associate-core-light`

### Best for

- general business assistant behavior
- messy incoming requests
- manager-ready first drafts
- workplans
- decision notes
- triage and escalation

### Do not use as default for

- specialized campaign diagnosis
- deep strategy comparison
- full finance or operations work

### Best model fit

- Hermes-style agents
- smaller open-weight models
- general workplace assistants

### Why it works

This is the safest default daily profile because it gives the agent structure, triage, assumptions, and escalation discipline without overloading it.

## Profile 2: Marketing Analyst Workspace

### Load

- `mba-associate-core-light`
- `mba-associate-marketing`

### Best for

- campaign diagnosis
- ICP work
- positioning
- launch briefs
- funnel analysis
- GTM support with a marketing lens

### Best model fit

- OpenClaw-style agents assigned to growth or GTM work
- stronger assistants working in a marketing workspace

### Runtime note

Do not add Strategy by default unless the tasks repeatedly include market-entry, portfolio, or competitive-choice questions.

## Profile 3: Strategy Analyst Workspace

### Load

- `mba-associate-core-light`
- `mba-associate-strategy`

### Best for

- market entry
- competitor response
- growth option comparison
- strategic decision memos
- case-style business diagnosis

### Best model fit

- OpenClaw- or Hermes-style agents assigned to founder, chief of staff, or strategy support work
- stronger models doing business planning

### Runtime note

Do not add Marketing by default unless the work repeatedly depends on messaging, ICP, or funnel decisions.

## Profile 4: Business Analyst Pack

### Load

- `mba-associate-core-light`
- `mba-associate-marketing`
- `mba-associate-strategy`

### Best for

- founders and operators handling cross-functional business requests
- agencies or consultancies doing mixed analysis work
- combined tasks such as pricing concerns, launch planning, and region-specific churn diagnosis

### Best model fit

- stronger general-purpose models
- carefully managed mid-tier agents with good trigger discipline

### Runtime note

This is the right pack for mixed business work, but it should not be the default load for weaker models if the daily workload is mostly simple writing or admin support.

## Profile 5: Executive Support Workspace

### Load

- `mba-associate-core-light`
- add one functional module based on the executive's dominant workflow

### Best for

- chiefs of staff
- founder support
- manager-facing memo drafting
- structured follow-through and escalation

### Why this matters

For executive support, the key behavior is usually not more frameworks. It is:

- better triage
- cleaner assumptions
- clearer next actions
- stronger escalation discipline

## Profile 6: Finance Analyst Workspace

### Load

- `mba-associate-core-light`
- `mba-associate-finance`

### Best for

- margin diagnosis
- unit economics
- forecasts
- budget variance
- project or investment-style evaluation

## Profile 7: Operations Workspace

### Load

- `mba-associate-core-light`
- `mba-associate-operations`

### Best for

- process bottlenecks
- SOP design
- capacity planning
- vendor evaluation
- practical workflow improvements

## Profile 8: HR / People Ops Workspace

### Load

- `mba-associate-core-light`
- `mba-associate-hr-people-ops`

### Best for

- role design
- candidate comparisons
- onboarding plans
- attrition diagnosis
- manager-facing people notes

## Profile 9: Product / GTM Workspace

### Load

- `mba-associate-core-light`
- `mba-associate-product-gtm`

### Best for

- idea validation
- feature prioritization
- PMF questions
- launch planning
- product decision support

## Profile 10: Sales / BD Workspace

### Load

- `mba-associate-core-light`
- `mba-associate-sales-bd`

### Best for

- account research
- deal review
- partnership screening
- pipeline diagnosis
- commercial next-step planning

## Profile 11: Analytics Workspace

### Load

- `mba-associate-core-light`
- `mba-associate-analytics`

### Best for

- KPI design
- metric interpretation
- funnel analysis
- cohort analysis
- experiment readouts

## Profile 12: Full Business Workspace

### Load

- `mba-associate-core-light`
- `mba-associate-marketing`
- `mba-associate-strategy`
- `mba-associate-finance`
- `mba-associate-operations`
- `mba-associate-hr-people-ops`
- `mba-associate-product-gtm`
- `mba-associate-sales-bd`
- `mba-associate-analytics`

### Best for

- mixed founder or operator support
- cross-functional business analysis
- consulting-style internal work

### Runtime note

This profile is powerful but should be used carefully. For weaker models, prefer a smaller workspace-specific profile whenever possible.

## Model-tier guidance

### Weaker models

Use:

- Core-only by default
- one additional module only inside a dedicated workspace

Avoid:

- loading multiple functional modules together unless the task mix truly demands it

### Mid-tier models

Use:

- Core-only for general assistance
- Marketing or Strategy profile for focused work
- Business Analyst Pack only in mixed business contexts

### Stronger models

Use:

- any of the profiles above

Still enforce:

- visible triage
- no over-triggering
- no framework dumping
- junior-associate role boundary

## Routing guidance by task shape

| Task shape | Best profile |
|---|---|
| vague business question | Core-only |
| campaign weakness or ICP | Marketing Analyst |
| market entry or competitor move | Strategy Analyst |
| pricing concern across functions | Business Analyst Pack |
| GTM plan with multiple business lenses | Business Analyst Pack |
| simple rewrite or wording task | no special profile needed beyond Core default discipline |

## Phase status

As per plan, deployment profiles now exist for the full planned build.

Best current validation depth remains highest on the original MVP and benchmark pack. The later-added modules are structurally complete and ready for the next calibration cycle.

The MVP profiles above are now the locked runtime recommendation for supervised production use.
