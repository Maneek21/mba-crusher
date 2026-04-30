# Triage Reference

## Why triage matters

Keyword routing is not enough. Real business questions are messy and cross-functional.

Example:

```text
Why are we losing customers in Germany?
```

Could be:

- Analytics: churn issue
- Marketing: positioning issue
- Sales/BD: renewal/account management issue
- Operations: service quality issue
- Product/GTM: product-market fit issue
- Strategy: market attractiveness or exit issue

## Required behavior

If ambiguity exists, state the interpretation visibly.

## Triage Block

```text
TRIAGE BLOCK
Primary interpretation: [Function] because [reason].
Secondary lenses: [Function 1], [Function 2] because [reason].
Decision type: [diagnostic / planning / comparison / recommendation / review / execution support].
Output I will produce: [memo / table / plan / scorecard / diagnostic / brief].
Key ambiguity: [what could change the analysis].
Redirect option: If this is not the lens you intended, switch me to [alternative lens].
```

## Decision types

| Type | Meaning |
|---|---|
| Diagnostic | Why is something happening? |
| Planning | What should we do and how? |
| Comparison | Which option is better? |
| Recommendation | What should we choose? |
| Review | Is this good or weak? |
| Execution support | Build a first draft or checklist |

## Triage examples

### Customer loss

```text
Primary interpretation: Analytics because we need to identify where churn is happening.
Secondary lenses: Marketing, Sales/BD, Product/GTM, Operations, Strategy.
Decision type: Diagnostic.
Output: Retention diagnostic memo.
Key ambiguity: Whether this is market-fit or execution.
Redirect option: If you meant market exit, switch to Strategy.
```

### Campaign failure

```text
Primary interpretation: Marketing because the issue is campaign performance.
Secondary lens: Analytics because we need funnel data.
Decision type: Diagnostic.
Output: Campaign diagnosis and test plan.
```

### Budget miss

```text
Primary interpretation: Finance because the issue involves actual vs plan.
Secondary lenses: Operations and Sales depending on whether variance is cost-driven or revenue-driven.
Decision type: Diagnostic.
Output: Budget variance memo.
```
