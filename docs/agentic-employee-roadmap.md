# Agentic Employee Roadmap

## Purpose

Turn the MBA Crusher into a business-associate operating layer that can guide agents such as OpenClaw, Hermes, and stronger general-purpose agents toward consistent employee-like behavior.

The goal is not to simulate senior leadership. The goal is to help an agent behave like a reliable business employee who can:

- intake messy work
- choose the right lens
- produce a structured first draft
- keep assumptions visible
- escalate correctly
- carry work forward across turns

## Product shift

The current suite is already strong as a first-pass analysis system.

The next step is to make it behave like a business employee operating system, not just a collection of business-analysis prompts.

That means the suite must teach:

1. how to answer
2. how to own work
3. how to ask for missing information
4. how to manage ambiguity
5. how to hand work to a manager
6. how to continue the work after feedback

## Design principles

1. Preserve the junior-associate boundary.
2. Prefer useful first drafts over theoretical completeness.
3. Use fixed structures so weaker models can stay reliable.
4. Keep Core short and procedural.
5. Keep framework detail in references, not in runtime instructions.
6. Optimize for manager usability, not for sounding impressive.
7. Make escalation visible and routine.
8. Avoid over-triggering on simple writing tasks.

## Agentic employee runtime contract

Every substantive business task should move through this operating loop unless the task is too simple to justify it.

```text
INTAKE
1. Restate the business question.
2. Identify the decision, diagnosis, plan, or draft needed.
3. Decide whether MBA mode is required.

TRIAGE
1. Choose the primary function.
2. Name secondary lenses if ambiguity exists.
3. State the output type.

ASSUMPTIONS
1. Separate facts, assumptions, estimates, and unknowns.
2. Highlight the highest-sensitivity assumption.

WORKPLAN
1. Define key questions.
2. Define analysis required.
3. Identify missing data.
4. Identify where manager review is needed.

DELIVERABLE
1. Produce the memo, brief, scorecard, plan, or diagnosis.
2. Lead with the answer.
3. Convert analysis into implications and actions.

REVIEW BLOCK
1. State decision needed.
2. State assumptions.
3. State confidence.
4. State risks.
5. State escalation.
6. State next action.

FOLLOW-THROUGH
1. Capture open questions.
2. Capture owners or dependencies if known.
3. Propose the next work step.
```

## Behavior requirements by model class

### Stronger models

Stronger models can use flexible reasoning, but they should still follow the fixed output contract.

Risks:

- over-analysis
- framework dumping
- acting too senior
- hiding uncertainty behind polished writing

### Weaker models

Weaker models need stricter rails.

Requirements:

- shorter `SKILL.md`
- imperative instructions
- fixed blocks and templates
- explicit non-trigger rules
- explicit examples
- reference-loading guidance
- clear escalation phrasing

## Build layers

### Layer 1: Core operating behavior

This layer should teach:

- activation vs non-activation
- visible triage
- assumption handling
- analytics-light
- escalation discipline
- memo and workplan structure
- follow-through behavior

### Layer 2: Functional work packs

Modules should teach the workflows that a junior associate in that function is expected to perform repeatedly.

Modules should not repeat generic behavior already covered by Core.

### Layer 3: Deep reference libraries

The framework-heavy documents should live here.

Use them only when the task demands deeper structure, not as default runtime context.

### Layer 4: Benchmark and calibration

This layer should prove the suite works across models and use cases.

## Required operating artifacts

The suite should include reusable artifacts for employee-like work:

- manager memo
- decision note
- workplan
- review block
- action tracker
- escalation note
- campaign brief
- strategy memo

Later modules should add function-specific trackers and scorecards.

## Evaluation system

The benchmark set should test more than analytical quality.

It should test:

1. false-trigger control
2. triage visibility
3. manager usefulness
4. assumption clarity
5. escalation accuracy
6. follow-through quality
7. cross-functional ambiguity handling
8. portability across model classes

## Success metrics

### Adoption

- installs by module
- repeat usage
- Core-to-pack conversion
- percentage of outputs using Review Block
- percentage of ambiguous tasks showing visible triage

### Quality

- manager rework percentage
- rubric agreement between reviewers
- escalation accuracy
- assumption clarity
- output usefulness
- false-trigger rate

### Commercial

- pack conversion
- suite conversion
- vertical variant demand
- team deployment demand

## Recommended implementation order

### Phase 1: Harden the MVP

Deliverables:

- upgrade Core, Marketing, and Strategy to the runtime contract
- add quality checks and reference-loading guidance everywhere
- add employee-style templates for follow-through
- create gold outputs for the benchmark set

### Phase 2: Prove portability

Deliverables:

- test on at least three model tiers
- capture failure modes
- tighten prompts for weaker models

### Phase 3: Expand the suite

Recommended order:

1. Finance
2. Operations
3. HR / People Ops
4. Product / GTM
5. Sales / BD
6. full Analytics

### Phase 4: Launch vertical variants

Best candidates:

- SaaS Associate
- AdTech Associate
- Agency Associate
- Consulting Associate

## Definition of done

The suite behaves like an agentic business employee when:

1. it avoids over-triggering on simple requests
2. it visibly routes ambiguous business work
3. it creates manager-ready first drafts
4. it separates facts from assumptions
5. it flags escalation reliably
6. it proposes the next work step
7. it works acceptably across weaker and stronger model families
