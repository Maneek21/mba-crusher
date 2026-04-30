# Prioritization

## Diagnostic principle

Prioritization is a resource allocation decision under constraint. The value is not in scoring — it is in making the tradeoff explicit. If every item scores "high impact," the framework has failed. A useful prioritization forces choices by revealing what you give up when you choose something else.

## Before scoring: the constraint check

Scoring is only useful if the constraint is clear. Before ranking options, establish:

| Constraint type | Question | Why it matters |
|---|---|---|
| Resource constraint | How many eng-weeks, dollars, or people-hours are available? | Without a budget, every project "fits" |
| Time constraint | Is there a deadline, launch window, or dependency? | Time-sensitive items may outrank higher-impact items |
| Dependency constraint | Does anything block or unlock other work? | A lower-impact item that unblocks 3 others may be the highest-leverage choice |
| Strategic constraint | Does leadership have a stated priority this quarter? | Alignment to strategy is a filter, not a scoring dimension — misaligned items are excluded, not downranked |

If the constraint isn't defined, the first job is to define it. Prioritization without a constraint is just a wish list with numbers.

## RICE framework — with calibration

| Component | Definition | How to estimate | Common failure |
|---|---|---|---|
| Reach | How many users/customers/deals will this affect in a defined time period? | Use actual data — MAU, segment size, pipeline count. Specify the period. | Saying "all users" without a number |
| Impact | How much will it move the target metric per person reached? | Use a 4-point scale: 3 = massive, 2 = high, 1 = medium, 0.5 = low. Anchor to past examples. | Giving everything a 3 because it "could be" high impact |
| Confidence | How sure are you about the reach and impact estimates? | 100% = backed by data. 80% = strong signal. 50% = intuition. Below 50% = guess. | Not adjusting — most estimates deserve 50-80%, not 100% |
| Effort | Person-weeks (or person-months) to ship, including design, eng, QA, and rollout | Get the estimate from the team doing the work, not the requester | Underestimating by 2-3x because only "building" is counted, not testing, docs, and rollout |

**RICE score = (Reach × Impact × Confidence) / Effort**

### Worked example

| Option | Reach (users/quarter) | Impact | Confidence | Effort (person-weeks) | RICE Score |
|---|---|---|---|---|---|
| Onboarding redesign | 5,000 | 2 | 80% | 6 | 1,333 |
| API rate-limit increase | 200 | 3 | 90% | 2 | 270 |
| Dashboard export feature | 1,200 | 1 | 70% | 4 | 210 |
| Enterprise SSO | 50 | 3 | 60% | 8 | 11 |

RICE says onboarding redesign wins by a wide margin. But this is where judgment starts, not ends — SSO scores low on RICE but may be a binary gate for enterprise deals worth $500K each. That's a strategic constraint override, and the prioritization note should say so explicitly.

## When to override the score

Scoring is an input to the decision, not the decision. Override when:

| Override reason | Example | How to handle |
|---|---|---|
| Strategic gate | Feature is required to enter a segment (e.g., SOC 2, SSO, HIPAA) | Flag as "strategic prerequisite" — evaluate separately from RICE |
| Dependency unlock | Low-score item unblocks 3 higher-score items | Score the package, not the individual item |
| Time decay | Opportunity disappears after a date (partnership window, regulatory deadline) | Apply time-sensitivity filter before scoring |
| Technical debt | Not a feature but a reliability or velocity investment | Evaluate on cost-of-delay: what breaks or slows down if deferred? |

Document every override with the reasoning. The goal is not to avoid overrides but to make them visible.

## Stakeholder alignment

Prioritization fails politically more often than analytically. When multiple stakeholders disagree:

1. **Align on criteria first, then score.** If stakeholders debate the ranking, they're often disagreeing about what matters, not about the scores. Resolve the criteria weights before scoring.
2. **Separate "must-do" from "should-do."** Force stakeholders to identify no more than 2-3 items as non-negotiable. Everything else is subject to tradeoff.
3. **Make the tradeoff visible.** Instead of "we recommend A, B, C," say "choosing A and B means not doing D and E this quarter. Here's what that costs us."
4. **Distinguish voice from vote.** Engineering, design, sales, and customers all have input. The product owner (or whoever owns the roadmap) makes the call. The prioritization note should be clear about who decides.

## Common mistakes

- Scoring every item without defining the constraint — produces a ranked list that still doesn't answer "what fits in the quarter?"
- Giving every item high impact because the requester is senior — this is politics, not prioritization
- Treating the RICE score as the decision instead of an input — the score reveals tradeoffs, the human makes the call
- Not re-prioritizing when the constraint changes — a new hire, a shifted deadline, or a lost customer changes the math
- Prioritizing only new features while ignoring debt, infrastructure, and reliability — these compete for the same resources and must be on the same list
- Presenting a priority list without showing what was cut and why — stakeholders need to see the tradeoff, not just the winners

## Output standard

A prioritization note should include: the constraint (resource, time, or strategic), the options scored with methodology visible, the recommended priority order with the top 2-3 items clearly identified, explicit tradeoffs (what is NOT being done and what that costs), any score overrides with reasoning, and escalation to the decision-maker for any items where stakeholders disagree.
