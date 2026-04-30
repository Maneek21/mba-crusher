# Pipeline Diagnosis

## Diagnostic principle

Pipeline health is three dimensions — coverage, velocity, and quality — and most pipeline problems are diagnosed on the wrong one. A pipeline with 4x coverage but 10% win rate has a quality problem, not a volume problem. A pipeline with strong conversion but 9-month cycles has a velocity problem. Diagnose the dimension before prescribing the fix.

## Pipeline coverage

Coverage ratio = total weighted pipeline / quota or target.

| Coverage ratio | Interpretation | Typical action |
|---|---|---|
| Below 2x | Critical — not enough pipeline to hit target even with strong conversion | Urgent top-of-funnel investment |
| 2-3x | Thin — achievable only with above-average win rates | Accelerate sourcing; qualify harder to improve win rate |
| 3-4x | Healthy for mid-market / SMB with shorter cycles | Monitor stage conversion; don't over-source |
| 4-5x | Healthy for enterprise with longer cycles and lower win rates | Focus on velocity and deal progression |
| Above 6x | Possible quality problem — pipeline may be inflated with stale or unqualified deals | Clean the pipeline; audit stage criteria |

Rules: weight pipeline by stage probability (e.g., discovery at 10%, proposal at 40%, negotiation at 70%). Unweighted pipeline totals overstate health. Re-calculate monthly — stale pipeline inflates coverage without adding real opportunity.

## Pipeline velocity

Sales velocity = (number of opportunities × win rate × average deal size) / average sales cycle length.

This single formula shows the four levers that drive revenue:

| Lever | How to improve | Watch out for |
|---|---|---|
| Number of opportunities | More sourcing, better top-of-funnel | Adding unqualified deals inflates count without improving velocity |
| Win rate | Better qualification, stronger demos, competitive positioning | Improving win rate by only pursuing easy deals reduces total revenue |
| Average deal size | Upsell, multi-product, larger segments | Larger deals often have longer cycles — net velocity may not improve |
| Cycle length | Faster qualification, multi-threading, exec sponsorship, removing procurement friction | Rushing deals can reduce win rate |

Velocity is the diagnostic that connects activity to revenue. If velocity is declining, identify which of the four levers moved and why.

## Stage conversion analysis

Map conversion rate between each consecutive stage:

```text
Stage              Deals    Conversion to next
Qualified lead     120      —
Discovery          84       70%
Solution design    42       50%
Proposal           28       67%
Negotiation        18       64%
Closed won         11       61%
```

The biggest absolute or relative drop identifies the bottleneck stage. In this example, discovery → solution design (50%) is the weakest conversion — investigate whether the issue is qualification quality, demo effectiveness, or buyer engagement.

Compare stage conversion across reps, segments, and time periods. If one rep converts at 30% where others convert at 60%, the problem is rep-specific, not systemic.

## Concentration risk

| Risk type | How to measure | Threshold |
|---|---|---|
| Deal concentration | Top 3 deals as % of total pipeline value | Above 40% = high risk — one slip kills the quarter |
| Rep concentration | Top rep as % of total pipeline value | Above 30% = single-point-of-failure risk |
| Segment concentration | One industry or company size as % of pipeline | Above 50% = vulnerability to sector-specific downturns |
| Stage concentration | % of pipeline value in one stage | Heavy late-stage with weak early-stage = future quarter gap |

## Diagnostic sequence

1. **Is coverage adequate?** If no → volume problem. Fix sourcing.
2. **Is conversion healthy at each stage?** If no → quality or execution problem. Find the bottleneck stage.
3. **Is velocity trending up or down?** If down → identify which lever declined.
4. **Is the pipeline concentrated?** If yes → diversification problem. Spread sourcing.
5. **Is stage aging normal?** If deals are stuck in one stage for longer than the historical average → progression problem. Investigate blockers.

## Common mistakes

- Reporting total pipeline value without weighting by stage probability — gives a false sense of security
- Treating all pipeline as equal when a few large speculative deals inflate the number
- Adding more top-of-funnel when the real problem is mid-funnel conversion
- Not cleaning stale deals — pipeline that hasn't moved in 60+ days should be audited or removed
- Diagnosing a "pipeline problem" when the issue is forecast accuracy — the pipeline may be fine but the commit calls are wrong

## Output standard

A pipeline diagnosis should include: the coverage ratio (weighted), stage conversion rates with the bottleneck identified, velocity calculation with the weakest lever flagged, concentration risk assessment, the diagnostic conclusion (volume / quality / velocity / concentration problem), and the recommended corrective action matched to the diagnosis.
