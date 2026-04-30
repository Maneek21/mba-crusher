# Regression Interpretation and Quantitative Literacy

## Diagnostic principle

The associate does not run regressions but must interpret them. When a manager shares data analysis, dashboards, or research findings, the associate needs to read the numbers correctly, spot common errors, and ask the right follow-up questions.

## Reading regression output

A regression estimates the relationship between a dependent variable (what you are trying to explain) and one or more independent variables (what might explain it).

Key terms in plain English:

- Coefficient: the estimated effect of one unit of change in the independent variable on the dependent variable, holding other variables constant. "For every additional dollar of ad spend, revenue increases by $3.20" — the 3.20 is the coefficient.
- P-value: the probability of seeing this result if the variable actually had no effect. Below 0.05 is conventionally "statistically significant." It does not mean the effect is large or important — only that it is unlikely to be noise.
- R-squared: how much of the variation in the outcome the model explains. An R² of 0.40 means 40 percent of the variation is explained; 60 percent is not. Higher is better, but a low R² does not mean the model is useless — it means other factors matter too.
- Confidence interval: the range within which the true coefficient likely falls. Wide intervals mean low precision.
- "Controlling for": the model holds other variables constant when estimating each coefficient. "Controlling for company size, industry, and region" means the estimate isolates the effect beyond those factors.

## Correlation vs causation

Correlation means two things move together. Causation means one causes the other. Most business data shows correlation, not causation. Before acting on a correlation, ask:

1. Is there a plausible mechanism? (Why would X cause Y?)
2. Could there be a confounding variable? (Z causes both X and Y)
3. Could the direction be reversed? (Y causes X, not X causes Y)
4. Is there an experiment or natural experiment that isolates the effect?

## A/B test interpretation

An A/B test (randomized controlled experiment) is the strongest evidence for causation. To interpret results correctly:

- Sample size: was it large enough for the expected effect size? Small samples produce noisy results.
- Statistical significance: p < 0.05 by convention, but also check the confidence interval width.
- Practical significance: a statistically significant 0.1 percent lift may not be worth acting on.
- Duration: did the test run long enough to capture weekly cycles and novelty effects?
- Segmentation: did the effect differ across segments? An average lift may hide a win in one segment and a loss in another.

## Common statistical fallacies

| Fallacy | What happens | How to catch it |
|---|---|---|
| Simpson's paradox | A trend in subgroups reverses when groups are combined | Always check the analysis by key segments |
| Survivorship bias | Only analyzing successes, ignoring failures | Ask: who or what is missing from this data? |
| Regression to the mean | Extreme results naturally move toward the average next period | Compare against a control, not against the previous extreme |
| Cherry-picking time windows | Choosing start/end dates that make the trend look good | Ask for the full time series and test multiple windows |
| Confusing significance with importance | Reporting a p-value without effect size | Always ask: how big is the effect, not just is it real? |

## Common mistakes

- Treating a correlation in a dashboard as a causal relationship and recommending action on it
- Ignoring sample size when interpreting A/B test results
- Reporting statistical significance without practical significance
- Accepting a regression result without asking what variables were controlled for

## Output standard

When interpreting quantitative evidence, state: what the analysis shows, how strong the evidence is (experiment > regression > correlation > anecdote), what alternative explanations exist, what would make the conclusion more or less trustworthy, and what additional data or analysis would resolve the uncertainty.
