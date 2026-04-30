# Financial Diagnostics

## Diagnostic principle

Do not stop at "profit is down." Financial diagnosis means isolating which driver moved, by how much, and whether the cause is structural or temporary. The goal is to give a manager a clear picture of where the money went — not just that it went.

## Revenue variance decomposition

When revenue changes, separate the drivers:

| Driver | Question | Example |
|---|---|---|
| Price | Did average selling price change? | Discounting, price increase, contract renegotiation |
| Volume | Did the number of units or deals change? | Demand shift, capacity constraint, seasonality |
| Mix | Did the proportion of high-margin vs low-margin products shift? | New product cannibalization, channel shift, customer segment shift |
| Discounts | Did discount depth or frequency change? | Quarter-end deals, competitive pressure, sales incentives |
| One-time items | Is there a non-recurring revenue event distorting the comparison? | Large deal, credit adjustment, recognition timing |

Always decompose in this order: price × volume × mix. If the answer is "all three moved a little," the diagnosis is incomplete — find which one explains the majority of the variance.

## Margin bridge analysis

A margin bridge walks from last period's margin to this period's margin, quantifying each contributing factor:

```text
Prior period gross margin: 62%
- Price erosion:           -1.5pp
- Volume leverage:         +0.8pp
- COGS increase:           -2.3pp
- Mix shift:               -1.0pp
- One-time adjustment:     -1.0pp
= Current gross margin:    57%
```

Build the bridge with the largest drivers first. If you cannot quantify a driver precisely, state the estimated range and label it as an assumption.

## Margin diagnosis sequence

1. **Revenue change:** Up or down? Driven by price, volume, or mix?
2. **Gross margin change:** COGS movement — input costs, labor, supplier terms, or efficiency?
3. **Operating expense change:** Fixed cost growth, headcount additions, or variable cost scaling?
4. **Contribution by segment:** Which product line, channel, or geography is dragging margin? Which is holding?
5. **Temporary vs structural:** Is the margin pressure from a one-time event (inventory write-down, legal settlement) or an ongoing shift (input cost inflation, competitive pricing pressure)?

## Variance analysis framework

| Comparison type | When to use | Watch out for |
|---|---|---|
| Actual vs plan | Budget accountability, forecast accuracy | Was the plan realistic? A miss against a bad plan is not informative |
| Current vs prior period | Trend detection, momentum assessment | Seasonality can distort period-over-period comparisons |
| Segment vs segment | Finding outliers, diagnosing concentration risk | Ensure segments are sized comparably; a tiny segment's variance may be noise |
| Year-over-year | Controlling for seasonality | Business model changes may make YoY comparison misleading |

For each variance, answer: is the miss revenue-driven, cost-driven, or both? Is the issue concentrated in one segment or broad? What changed operationally or commercially that explains the variance?

## Common mistakes

- Diagnosing a "revenue problem" when the real issue is margin (revenue grew but at lower margins — total profit still fell)
- Treating mix shift as a pricing problem — if the same products sell at the same prices but the mix shifts to lower-margin products, price is not the issue
- Ignoring denominator effects — reporting COGS percentage increase when the real cause is revenue decline (COGS dollars stayed flat)
- Accepting "market conditions" as a root cause without quantifying the impact or separating company-specific factors
- Conflating temporary margin pressure (one-time inventory cost) with structural margin decline (input cost permanently higher)

## Output standard

A financial diagnostic should include: the metric that changed and the magnitude, the variance bridge showing each driver's contribution, the comparison basis used (actual vs plan, period vs period, or segment), the distinction between structural and temporary causes, what is known vs assumed, what requires Finance review, and the next action to confirm or resolve.
