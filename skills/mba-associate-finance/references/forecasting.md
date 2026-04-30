# Forecasting

## Diagnostic principle

A forecast is a structured argument about the future, not a prediction. Its value comes from making assumptions visible and identifying which variables matter most — not from the precision of the topline number. A good forecast helps a manager decide what to monitor, where to invest, and when to course-correct.

## Driver-based forecasting

Build forecasts from operating drivers, not topline guesses. Each line item should trace back to a measurable input that the business can observe or influence.

| Business type | Revenue driver chain | Cost driver chain |
|---|---|---|
| SaaS | Leads → opportunities → wins → ACV × customers × retention | Headcount × comp + infrastructure per user + CAC per channel |
| E-commerce | Traffic × conversion × AOV × purchase frequency | COGS per unit + fulfillment per order + marketing per acquisition |
| Services | Pipeline → proposals → wins × average engagement size | Utilization × headcount × average cost per hour |

Rule: every driver should be either an observable metric or a stated assumption. If a driver is assumed, label it and show the sensitivity.

## Top-down vs bottom-up reconciliation

| Approach | How it works | Strength | Weakness |
|---|---|---|---|
| Top-down | Start from market size → share → revenue | Good for reasonableness check and board-level framing | Hides operational detail; easy to be optimistic |
| Bottom-up | Start from team capacity, pipeline, or unit-level activity → aggregate | Grounded in operational reality | May miss market ceiling or macro trends |

Best practice: build bottom-up for the operating forecast, then cross-check against a top-down market-sizing frame. If the two diverge significantly, investigate whether the gap is a capacity constraint, a market assumption error, or an unrealistic growth expectation.

## Scenario structure

Use three scenarios with explicit probability weighting when the decision depends on the range of outcomes, not just the midpoint:

| Scenario | Purpose | Construction |
|---|---|---|
| Base case | Most likely outcome given current trends and plans | Use current run rates with planned changes. This should feel achievable, not aspirational |
| Upside case | What happens if key bets pay off | Change 1-2 drivers favorably. State what must go right |
| Downside case | What happens if key risks materialize | Change 1-2 drivers unfavorably. State what could go wrong |

If probability weighting is useful for the decision (e.g., investment go/no-go), assign subjective probabilities and label them as estimates: "Base 60%, Upside 20%, Downside 20%."

## Rolling forecasts vs annual budgets

| Method | When to use |
|---|---|
| Annual budget | Accountability framework, board governance, compensation targets |
| Rolling forecast (re-forecast quarterly or monthly) | Operational planning in fast-changing environments; supplements the annual budget rather than replacing it |

In practice, most businesses need both: an annual budget for governance and a rolling forecast for operational decision-making. The rolling forecast updates assumptions each cycle; the budget stays fixed as a benchmark.

## Forecast accuracy measurement

Track forecast accuracy to improve over time:

- **Mean Absolute Percentage Error (MAPE):** Average of |actual − forecast| / actual. Simple to compute. Distorted by small denominators.
- **Bias check:** Is the forecast consistently high or consistently low? Persistent bias suggests a systematic assumption error.
- **Variance by time horizon:** Compare 30-day forecast accuracy vs 90-day vs annual. Shorter horizons should be more accurate; if they are not, the forecasting process has an input-quality problem.

## Assumption documentation

Every forecast should include an explicit assumption table:

```text
Assumption                  Value        Source         Sensitivity
Monthly lead volume         2,400        CRM trailing 3mo   High — drives revenue
Lead-to-opp conversion      22%          CRM trailing 6mo   Medium
Win rate                    18%          Estimated           High — not enough history
Average deal size           $28K         CRM trailing 12mo   Low — stable
Monthly churn               2.5%         Observed cohorts    High — drives LTV
```

Label each assumption as observed (from data), estimated (calculated from partial data), or assumed (judgment call). Highlight the 2-3 assumptions with the highest sensitivity.

## Common mistakes

- Building a topline forecast without driver decomposition — "revenue will grow 30%" is not a forecast, it is a hope
- Using only the base case without showing how sensitive the result is to key assumptions
- Treating the forecast as a target rather than a decision tool — the forecast should inform what to do, not just what to promise
- Failing to update assumptions when new data arrives (running on stale inputs)
- False precision: projecting revenue to the dollar when the key assumption has a 30% uncertainty range
- Confusing the budget (a commitment) with the forecast (an estimate) — they serve different purposes and should be tracked separately

## Output standard

A forecast output should include: the driver model with each input sourced or labeled as an assumption, base/upside/downside scenarios with the 1-2 drivers that change between them, the assumption table with sensitivity ranking, a top-down cross-check if applicable, and the key monitoring points that would trigger a re-forecast.
