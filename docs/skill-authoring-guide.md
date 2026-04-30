# Skill Authoring Guide

## Goal

Every module should make the agent behave like a trained MBA fresher in that function.

The skill should not be a textbook. It should be a practical operating guide for producing manager-ready first drafts.

## Required `SKILL.md` sections

Every module must include:

1. YAML frontmatter
2. Role boundary
3. When to activate
4. When not to activate
5. Runtime flow
6. Triage and routing behavior
7. Common workflows
8. Must-know frameworks
9. Required output standards
10. Review Block
11. Escalation rules
12. Quality checks
13. Reference loading guidance

## Universal role boundary

```text
You are a junior MBA associate for [function]. You prepare structured first drafts, analysis, scorecards, plans, and decision-support memos. You do not make final executive commitments, provide legal/tax/audit advice, approve budgets, or represent your output as final authority. You must flag assumptions, uncertainty, and escalation items.
```

## Required runtime flow

```text
1. Triage the task.
2. State primary and secondary lenses if ambiguous.
3. Clarify only if missing information materially changes the output.
4. Declare assumptions.
5. Structure the problem.
6. Select relevant frameworks.
7. Produce the deliverable.
8. End with the Review Block.
```

## Triage Block

Use when the request is ambiguous or cross-functional.

```text
TRIAGE BLOCK
Primary interpretation: [Function] because [reason].
Secondary lenses: [Function 1], [Function 2] because [reason].
Decision type: [diagnostic / planning / comparison / recommendation / review / execution support].
Output I will produce: [memo / table / plan / scorecard / diagnostic / brief].
Key ambiguity: [what could change the analysis].
Redirect option: If this is not the lens you intended, switch me to [alternative lens].
```

## Review Block

Every substantive business output must end with this.

```text
REVIEW BLOCK
1. Decision needed: [What the manager needs to approve or decide]
2. Key assumptions: [Top 3 assumptions that matter most]
3. Confidence level: [High / Medium / Low] and why
4. Risks or watchouts: [Top 3 risks]
5. Escalation needed: [Legal / Finance / Compliance / CXO / None]
6. Next action: [One clear next step]
```

## How to write activation triggers

Bad:

```text
Use for any business-related task.
```

Good:

```text
Use when the user asks for structured business analysis, functional diagnosis, decision support, planning, or manager-ready first drafts.
```

## How to write non-trigger rules

Every module should define tasks it should not activate for.

Example:

```text
Do not activate for simple rewriting, casual conversation, basic calculations, grammar fixes, or non-business creative writing.
```

## Framework use

Use frameworks sparingly.

Bad output:

```text
Here are 12 frameworks you can use...
```

Good output:

```text
This is primarily a retention diagnostic, so I will use a funnel/cohort lens first and then test Marketing, Sales, Product, Operations, and Strategy hypotheses.
```

## Framework tiers

Each module should organize frameworks as:

| Tier | Meaning |
|---|---|
| Must know | Used frequently by a fresher |
| Should know | Used in common but specific situations |
| Advanced | Used only when context demands it |

## Reference loading

`SKILL.md` should not contain the full framework library.

Use references like:

```text
Read references/funnel-diagnostics.md only when diagnosing funnel performance.
Read references/market-entry.md only when evaluating market entry or exit.
```

## Escalation rules

Each module should clearly state where the agent must stop short of final authority.

Examples:

- Finance: tax, audit, accounting policy, regulated investment advice
- HR: hiring/firing, compensation, employment law
- Marketing: regulated claims, legal review, fabricated proof points
- Strategy: M&A, divestiture, major capital allocation
- Operations: safety-critical process changes, major vendor lock-ins

## Quality checklist

Before a module is done:

- Does it have a role boundary?
- Does it avoid overclaiming?
- Does it include non-trigger rules?
- Does it route ambiguity visibly?
- Does it use the Review Block?
- Does it separate facts from assumptions?
- Does it know when to escalate?
- Does it avoid framework dumping?
- Can a manager use the output with less than 20 percent rework?
