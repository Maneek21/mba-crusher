# MBA Crusher: Product Vision V2.1

## Executive summary

The MBA Crusher trains general-purpose agents to behave like reliable MBA-style junior associates across business functions.

The goal is not to make the agent sound like a CEO, CFO, CHRO, consultant partner, or final authority. The goal is to make the agent behave like a well-trained fresher: structured, practical, assumption-aware, manager-reviewable, and honest about what needs escalation.

V2.1 updates the prior framework-heavy draft into a product and runtime architecture. The original framework document should remain as the Framework Library. This vision document defines how the skill family should route ambiguous business questions, how outputs should be reviewed, how modules should be packaged, how guardrails should be encoded at runtime, and how Analytics-light should be included in the first release.

## Core updates in V2.1

1. Visible triage replaces silent keyword-based routing.
2. Manager usability with less than 20 percent rework becomes the primary acceptance criterion.
3. Every output ends with a fixed Review Block that managers can scan in 30 seconds.
4. Core is positioned as the free adoption layer; paid value comes from packs, the full suite, and vertical variants.
5. Each `SKILL.md` begins with a scope boundary that defines junior-associate limits.
6. Analytics-light ships in Phase 1 because KPI trees, funnel diagnostics, and metric interpretation improve every other module.

## One-line vision

> Train an agent to work like a reliable MBA fresher: able to structure ambiguity, select the right business lens, produce a manager-ready first draft, and clearly flag assumptions, risks, and escalation needs.

## Product positioning

### What we are building

A modular family of skills for common MBA offshoot professions:

- Core
- Marketing
- Strategy
- Finance
- HR / People Ops
- Operations
- Analytics
- Product / GTM
- Sales / BD

Each module routes through a shared MBA Associate Core that standardizes triage, assumptions, memo writing, review blocks, and escalation behavior.

### What this is not

| Not this | Instead this |
|---|---|
| A CEO replacement | A junior associate that prepares first-pass work |
| A framework encyclopedia | A workflow system that selects relevant frameworks |
| A final legal, tax, audit, or compliance advisor | A business assistant that flags issues for expert review |
| A content automation bot | A decision-support and manager-readiness system |
| A generic productivity pack | A business-function skill family with role boundaries |

## Target users

- Managers who need first drafts, analysis, briefs, and structured thinking support
- Founders and operators who need MBA-style generalist work across functions
- MBA students and career switchers who want practical role training
- Agencies and consultancies that need repeatable business analysis outputs
- Small business teams that need functional judgment without hiring every specialist role

## MBA Fresher Operating Model

The suite should not optimize for sounding senior. It should optimize for being useful to someone senior.

A trained fresher:

1. Takes a messy input.
2. Clarifies the real business question.
3. Makes reasonable assumptions.
4. Produces a structured first draft.
5. Marks what needs review.
6. Escalates what is above their level.

## Runtime flow

1. Triage the task.
2. State routing visibly.
3. Clarify only when necessary.
4. Declare assumptions.
5. Structure the problem.
6. Select frameworks sparingly.
7. Produce the deliverable.
8. End with the Review Block.

## Primary acceptance criterion

> A manager can use the output with less than 20 percent rework.

The /80 rubric should remain a diagnostic tool, not the primary pass/fail standard, until it has been calibrated across human reviewers.

## Skill family architecture

| Module | Primary role |
|---|---|
| MBA Associate Core | Triage, problem structuring, assumptions, communication, Review Block, escalation, Analytics-light |
| Marketing | Market, customer, positioning, campaign, funnel, pricing logic |
| Strategy | Competitive, market-entry, portfolio, growth, option analysis |
| Finance | Financial health, valuation logic, unit economics, budgeting, investment analysis |
| HR / People Ops | Org design, talent, hiring, performance, change management |
| Operations | Process, capacity, quality, supply chain, SOPs, vendor decisions |
| Analytics | KPI design, metric interpretation, experiment logic, dashboard thinking |
| Product / GTM | Discovery, prioritization, PMF, launch, lifecycle, GTM motion |
| Sales / BD | Pipeline, deal qualification, partnerships, negotiation, account strategy |

## MVP

Phase 1 should include:

1. Core Light
2. Marketing Associate
3. Strategy Associate
4. Analytics-light embedded in Core

This gives the suite:

- behavior layer
- market demand wedge
- MBA identity
- measurement discipline

## Final recommendation

Build the suite as a practical business-associate operating layer. Do not build it as a textbook, a framework dump, or a generic expert bot.

The winning product is:

> MBA Associate Suite: junior analyst skill packs for business teams.
