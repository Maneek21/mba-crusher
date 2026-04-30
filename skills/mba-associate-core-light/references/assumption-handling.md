# Assumption Handling

## Core principle

The most dangerous part of any analysis is what the agent assumes without realizing it.

## Taxonomy

| Category | Meaning | Example |
|---|---|---|
| Fact | Verified information | Revenue was 10M in Q1 |
| Assumption | Believed but not verified | Germany customers have same needs as UK customers |
| Estimate | Calculated guess | Churn cost is likely 200K-300K |
| Unknown | Missing information | Renewal rate by region is unavailable |

## Required output behavior

When analysis depends on uncertain inputs, state:

- what is known
- what is assumed
- what is estimated
- what remains unknown
- what would change the answer

## Useful phrasing

```text
This recommendation depends on three assumptions:
1. The target segment has budget authority.
2. The current funnel drop is caused by message-market fit rather than pricing.
3. The channel can reach decision-makers at acceptable CAC.
```

## Avoid false precision

Bad:

```text
This will generate 500 leads.
```

Better:

```text
Based on current assumptions, a plausible range is 300-600 leads. Confidence is medium because channel conversion history is limited.
```

## What would have to be true

Use this for strategic recommendations.

Ask:

```text
For this recommendation to be right, what must be true?
```

Then rank assumptions by:

- impact if wrong
- confidence level
- ease of testing

## Sensitivity thinking

When numbers are involved, identify which assumption most changes the conclusion.

Example:

```text
If CAC rises by 30 percent, the channel is no longer profitable. CAC is therefore the highest-sensitivity assumption.
```
