# Experimentation

## Diagnostic principle

An experiment should reduce uncertainty about a business decision, not just produce numbers. Before designing a test, state the decision it will inform: "If the result is X, we do A; if Y, we do B." If no decision changes based on the outcome, the experiment is not worth running.

## Experiment design checklist

Before launching, confirm:

1. **Hypothesis:** A specific, falsifiable prediction. "Changing the CTA from 'Start Free Trial' to 'See It In Action' will increase click-through rate by at least 5%."
2. **Primary metric:** The single metric that determines success. Define it precisely before the test starts.
3. **Guardrail metrics:** Metrics that must not degrade. Example: testing a more aggressive upsell flow — primary metric is upgrade rate, guardrail is churn rate.
4. **Randomization unit:** User, session, account, or device. Must match the level at which the experience differs.
5. **Control group:** What the test group is compared against. Ideally, the current experience — not another variant.
6. **Sample size:** Enough to detect the minimum effect size that would be worth acting on. Underpowered tests waste time.
7. **Duration:** Long enough to capture weekly cycles (minimum 1-2 full business weeks) and wash out novelty effects.

## Types of experiments

| Type | When to use | Watch out for |
|---|---|---|
| A/B test (randomized) | Clear hypothesis, sufficient traffic, measurable metric | Requires adequate sample size and clean randomization |
| Before/after (pre-post) | Cannot randomize, or testing a global change | Cannot separate the treatment effect from time trends or external events |
| Multivariate test | Testing multiple variables simultaneously | Requires much larger sample; interaction effects are hard to interpret |
| Holdout test | Measuring incremental impact of an ongoing program (e.g., marketing spend) | Requires discipline to maintain the holdout long enough |

## Sample size and duration rules of thumb

- Smaller expected effects require larger samples. A 1% lift needs roughly 100x the sample of a 10% lift to detect reliably.
- Minimum duration: 7 days to capture day-of-week effects. 14 days is safer for most business contexts.
- Do not stop a test early because the result "looks significant" — early peeking inflates false positive rates.
- If traffic is low, consider a longer test over a smaller minimum detectable effect rather than accepting a noisy result.

## Interpreting results

| Concept | What it means | What to do |
|---|---|---|
| Statistical significance (p < 0.05) | The result is unlikely to be random noise | Check practical significance before acting |
| Practical significance | The effect is large enough to matter for the business | Compare the lift against the cost of implementation and opportunity cost |
| Confidence interval | The range within which the true effect likely falls | If the interval includes zero or a negative value, the result is uncertain |
| Segment effects | The average effect may hide wins in one segment and losses in another | Always check results by key segments (device, source, user type) |

## Post-test decision framework

- **Clear win (significant, practical, no guardrail violations):** Ship it.
- **Significant but small effect:** Weigh implementation cost against incremental value. Sometimes not worth the engineering effort.
- **Inconclusive (not significant):** Extend the test if feasible, or accept that the effect is too small to detect and move on.
- **Guardrail violation:** Do not ship regardless of primary metric improvement. Investigate the trade-off.
- **Mixed segment results:** Consider shipping to winning segments only, or redesign the treatment.

## Common mistakes

- Running a test without pre-defining the success metric and decision rule
- Stopping early based on a "promising" interim result (peeking problem)
- Testing too many variants with insufficient traffic, producing no conclusive result
- Ignoring guardrail metrics — winning on conversion while increasing churn or support load
- Treating a before/after comparison as equivalent to a randomized test
- Reporting statistical significance without practical significance or confidence interval width

## Output standard

An experiment readout should include: the hypothesis tested, the design (type, randomization unit, sample size, duration), the primary result with confidence interval, guardrail metric results, segment breakdowns if relevant, the interpretation (evidence strength), and the recommended action with rationale.
