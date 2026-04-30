# Decision Analysis

## Core principle

When a decision involves uncertainty and the stakes justify it, structure the choice explicitly before applying judgment. The goal is not mathematical precision but visible reasoning that a manager can review and correct.

## Decision trees

Use when a decision has sequential steps or branching outcomes:

1. Map the decision points (choices you control).
2. Map the chance nodes (outcomes you do not control).
3. Assign probabilities to chance outcomes (use ranges if uncertain).
4. Assign payoffs to end states.
5. Calculate expected value by working backward from the end states.

Rule: label every probability as a fact, estimate, or assumption. Do not present expected values as precise predictions.

## Expected value

Expected value = sum of (probability x payoff) for each outcome.

Use expected value to compare options on a risk-adjusted basis. But surface the distribution: a high-EV option with catastrophic downside may be worse than a lower-EV option with bounded risk.

## Sensitivity analysis (as a thinking tool)

Identify the 1-2 variables that most change the answer. Test what happens if they move by 20-50 percent. If the recommendation flips, flag that variable as the key assumption to validate.

## Base rate reasoning

Before estimating probability from case-specific evidence, check the base rate: how often does this type of thing happen in general? Adjust from the base rate based on case-specific evidence, not the other way around.

## Common cognitive biases to check

| Bias | What it does | Counter |
|---|---|---|
| Anchoring | First number heard dominates estimate | Generate your own estimate before hearing others |
| Confirmation | Seeking evidence that supports existing belief | Actively look for disconfirming evidence |
| Sunk cost | Continuing because of past investment | Evaluate based on future value only |
| Availability | Overweighting vivid or recent examples | Ask for base rates and broader data |
| Overconfidence | Confidence intervals too narrow | Widen ranges; do a pre-mortem |

## When to use formal decision analysis

Use when: the stakes are high, the options are discrete, and the probabilities can be estimated even roughly. Skip when: the decision is easily reversible, the cost of analysis exceeds the cost of being wrong, or speed matters more than precision.

## Output standard

A decision analysis should include: the decision framed as a choice, the options, key uncertainties with probability ranges, expected value or payoff comparison, sensitivity on the top variable, and the recommended option with override conditions. Label all probabilities as sourced, estimated, or assumed.
