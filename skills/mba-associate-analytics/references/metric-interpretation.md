# Metric Interpretation

## Diagnostic principle

Metric interpretation is a diagnostic discipline, not a reporting task. The goal is to move from "what happened" to "what should we do about it" — without overclaiming causation along the way.

## Diagnostic sequence

Work through these steps in order. Do not skip to "why" before establishing "what" and "where."

1. **What changed?** State the metric, the direction, the magnitude, and the time period. "Trial-to-paid conversion dropped from 14% to 9% between March and April."
2. **Where did it change?** Break down by segment, channel, geography, product, or cohort. Is the change broad or concentrated?
3. **Who changed?** Identify the user or customer segment driving the shift. New users? Enterprise vs SMB? A specific acquisition cohort?
4. **Why might it have changed?** Generate hypotheses. Rank by plausibility and testability. Separate internal causes (product change, pricing, campaign shift) from external causes (seasonality, competitor move, market event).
5. **How strong is the evidence?** Rate each hypothesis: confirmed by data, supported by data, plausible but untested, or speculative.
6. **Should we care?** Assess commercial impact. A 5% drop in a metric that drives $10K/month is different from the same drop in one that drives $10M/month.
7. **What should we do next?** Recommend the specific analysis, test, or action that would resolve the uncertainty.

## Evidence hierarchy

| Evidence type | Strength | Example |
|---|---|---|
| Randomized experiment (A/B test) | Strongest | Controlled test isolating the variable |
| Natural experiment | Strong | Policy change affecting one region but not another |
| Segmented analysis | Moderate | Metric moved only for users who saw the new flow |
| Correlation | Weak | Metric moved at the same time as a product change |
| Anecdote | Weakest | "I heard from a customer that..." |

Always state which level of evidence supports each hypothesis.

## Data quality checks

Before interpreting a metric, verify:

- **Definition consistency:** Has the metric definition changed? A "conversion" that now includes a different event will break comparisons.
- **Tracking integrity:** Were there logging gaps, tag changes, or instrumentation failures?
- **Denominator changes:** A rate metric can move because the numerator changed or because the denominator changed. Check both.
- **Seasonality and calendar effects:** Compare to the same period last year, not just the prior period.
- **Outlier contamination:** A single large account or bot traffic can distort aggregates. Check medians alongside means.

## Common mistakes

- Treating a metric movement as a crisis before checking whether it is within normal variance
- Jumping to "why" before confirming "where" — diagnosing a company-wide problem when only one segment moved
- Confusing a denominator shift with a performance change (e.g., conversion "drops" because unqualified traffic increased)
- Presenting correlation as causation without stating the evidence level
- Ignoring base rates: a 50% increase from 2 to 3 is not meaningful; a 5% increase from 10,000 to 10,500 might be

## Output standard

A metric interpretation memo should include: the metric and the change observed, the segmentation that localizes the change, ranked hypotheses with evidence levels, the commercial significance, data quality caveats if relevant, and the next specific action to confirm or resolve.
