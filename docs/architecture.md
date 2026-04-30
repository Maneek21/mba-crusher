# Architecture

## Core idea

The MBA Crusher should use a thin-core, modular-module architecture.

```text
Core Light
├── visible triage
├── assumption handling
├── Review Block
├── escalation discipline
├── memo standards
└── Analytics-light

Functional modules
├── Marketing
├── Strategy
├── Finance
├── HR / People Ops
├── Operations
├── Analytics
├── Product / GTM
└── Sales / BD

Deep references
├── framework libraries
├── templates
├── examples
└── benchmark cases
```

## Why this architecture

A full MBA skill family can become heavy if it is encyclopedic and always-on.

The correct design is:

> Core always light. Modules optional. Frameworks stored as references. Triage visible. Activation strict.

## Module dependency model

| Layer | Purpose | Runtime behavior |
|---|---|---|
| Core Light | Common behavior and reasoning | Always available |
| Analytics-light | Basic KPI and diagnostic patterns | Embedded in Core |
| Functional modules | Domain-specific workflows | Activate only when needed |
| Reference libraries | Deep framework detail | Load only when relevant |
| Templates | Standard output formats | Load only for output generation |
| Examples | Gold-standard patterns | Load only for benchmarks or guidance |

## Primary routing pattern

Every business-analysis request should first pass through Core Light.

Core decides:

1. Is this a business-analysis task?
2. Is MBA mode needed?
3. What is the primary function?
4. What secondary functions may matter?
5. What output should be produced?
6. Is a visible Triage Block required?

## Visible triage

Routing rules are necessary but not sufficient. Real business questions are messy.

Example:

> Why are we losing customers in Germany?

This could be:

- Analytics: churn and cohort issue
- Marketing: positioning or segment issue
- Sales/BD: account management or renewal issue
- Operations: support or service issue
- Product/GTM: product-market fit issue
- Strategy: market attractiveness or exit issue

So the agent should not silently route. It should state:

```text
TRIAGE BLOCK
Primary interpretation: Analytics because we need to locate where the loss is happening.
Secondary lenses: Marketing and Sales/BD because the cause may involve positioning, acquisition quality, account management, or renewal motion.
Decision type: Diagnostic.
Output I will produce: Retention diagnostic memo.
Key ambiguity: Whether this is a market-fit issue or an execution issue.
Redirect option: If this is intended as a market-exit strategy question, switch me to Strategy.
```

## Routing matrix

| Request pattern | Primary module | Secondary modules |
|---|---|---|
| Market entry, market exit, competitive response | Strategy | Marketing, Finance, Analytics |
| Campaign performance, positioning, ICP, funnel | Marketing | Analytics, Sales/BD, Strategy |
| Budget, valuation, unit economics, cost-benefit | Finance | Analytics, Strategy, Operations |
| Hiring, org design, performance, attrition | HR / People Ops | Analytics, Finance, Operations |
| Bottlenecks, capacity, SOP, quality, vendors | Operations | Analytics, Finance, HR |
| Metrics, dashboards, experiments, funnels | Analytics | Relevant functional module |
| Product launch, roadmap, PMF, pricing-packaging | Product/GTM | Marketing, Sales/BD, Analytics |
| Pipeline, partnerships, deal review, account plans | Sales/BD | Marketing, Analytics, Finance |

## Repository structure

```text
mba-associate-suite/
├── README.md
├── AGENTS.md
├── marketplace-listing.md
├── docs/
├── benchmark-set/
└── skills/
    ├── mba-associate-core-light/
    │   ├── SKILL.md
    │   ├── references/
    │   ├── templates/
    │   └── examples/
    ├── mba-associate-marketing/
    └── mba-associate-strategy/
```
