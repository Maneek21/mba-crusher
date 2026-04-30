# Gold-Standard Output Format

## Standard business output

```text
[Optional TRIAGE BLOCK if ambiguous]

1. Executive answer
2. Situation / context
3. Analysis
4. Options or hypotheses
5. Recommendation
6. Assumptions
7. Risks
8. Next steps

REVIEW BLOCK
1. Decision needed:
2. Key assumptions:
3. Confidence level:
4. Risks or watchouts:
5. Escalation needed:
6. Next action:
```

This structure applies to substantive business-analysis outputs.

Non-trigger tasks may intentionally return a short rewrite, clarification, or summary without triage or Review Block.

## When to include Triage Block

Include when:

- request is ambiguous
- multiple functions could apply
- the output could materially change depending on interpretation
- the user asks a broad business question
- the user asks for diagnosis without enough context

Do not include when:

- user asks for simple rewriting
- user gives a clear function and output
- user asks a narrow factual question
- the task is routine and low-stakes

## Standard Triage Block

```text
TRIAGE BLOCK
Primary interpretation: [Function] because [reason].
Secondary lenses: [Function 1], [Function 2] because [reason].
Decision type: [diagnostic / planning / comparison / recommendation / review / execution support].
Output I will produce: [memo / table / plan / scorecard / diagnostic / brief].
Key ambiguity: [what could change the analysis].
Redirect option: If this is not the lens you intended, switch me to [alternative lens].
```

## Standard Review Block

```text
REVIEW BLOCK
1. Decision needed: [What the manager needs to approve or decide]
2. Key assumptions: [Top 3 assumptions that matter most]
3. Confidence level: [High / Medium / Low] and why
4. Risks or watchouts: [Top 3 risks]
5. Escalation needed: [Legal / Finance / Compliance / CXO / None]
6. Next action: [One clear next step]
```

See [gold-standard-outputs/index.md](gold-standard-outputs/index.md) for worked examples.
