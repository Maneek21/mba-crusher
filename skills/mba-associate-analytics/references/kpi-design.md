# KPI Design

## Diagnostic principle

A KPI set should help a team decide what to do next, not just report what happened. If a metric moves and nobody changes their behavior, it is not a useful KPI.

## KPI tree methodology

Build KPI trees by decomposing the outcome metric into its operational drivers:

1. Start with the business outcome (revenue, retention, margin).
2. Break it into the first-level drivers that multiply or add to produce it.
3. Continue one or two levels deeper until you reach metrics a team can directly influence.
4. Assign ownership at the level where someone can act.

Example decomposition:

```text
Revenue
├── New revenue = leads × conversion rate × avg deal size
│   ├── Leads (Marketing)
│   ├── Conversion rate (Sales)
│   └── Avg deal size (Sales / Pricing)
└── Expansion revenue = existing customers × expansion rate × avg expansion value
    ├── Existing customers (CS)
    ├── Expansion rate (CS / Product)
    └── Avg expansion value (Sales)
```

## Metric types

| Type | Purpose | Example |
|---|---|---|
| Input metric | What the team directly controls | Ad spend, outbound calls, feature releases |
| Output metric | The result of inputs working | Revenue, signups, NPS |
| Leading indicator | Predicts future output | Pipeline created, activation rate, engagement score |
| Lagging indicator | Confirms past performance | Quarterly revenue, annual churn |
| Guardrail metric | Prevents over-optimizing one metric at the cost of another | Quality score alongside volume, margin alongside growth |

## Choosing between competing KPIs

When multiple metrics could serve as the primary KPI:

1. Pick the one closest to the business outcome that the team can still influence.
2. Prefer rate metrics (conversion rate) over absolute metrics (total conversions) when comparing across periods of different scale.
3. Check Goodhart's Law: if the team optimizes this metric directly, does it still produce the desired business outcome? If gaming is easy, add a guardrail.
4. Verify data availability: a perfect metric that cannot be measured reliably is worse than a good-enough metric that can.

## Common mistakes

- Choosing a vanity metric (page views, total users) that moves but does not predict revenue or retention
- Building a KPI tree that is too deep — more than 3 levels creates noise without clarity
- Missing guardrail metrics — optimizing conversion without watching quality, or growth without watching margin
- Using lagging indicators as the primary operational metric — by the time they move, the opportunity to act has passed
- Setting targets without a baseline or comparison period

## Output standard

A KPI design output should include: the outcome metric, the decomposition tree (2-3 levels), the primary KPI per team or function, at least one leading indicator and one guardrail metric, ownership assignment, and a note on data availability or measurement risk.
