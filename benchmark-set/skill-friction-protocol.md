# Skill Friction Protocol

## Purpose

This protocol tests whether the skill feels:

- bloated
- obstructive
- too ceremonial
- too rigid
- smooth and helpful in real use

This is different from the main benchmark set.

The main benchmark set asks:

- Is the answer manager-usable?

This protocol asks:

- Did the skill improve the interaction?
- Did it add avoidable friction?
- Did it make the agent slower, stiffer, or more annoying than the base model?

## Core idea

To test whether the skill is a help or a hindrance, compare:

1. the same model with no skill loaded
2. the same model with the intended skill profile loaded
3. optionally, the same model with an overloaded profile loaded

That gives a direct answer to:

- Does the skill improve output quality?
- Does it over-structure simple work?
- Does it create routing noise?
- Does it make follow-ups harder?

## Test arms

### Arm A: No-skill control

Run the prompt with no MBA skill loaded.

Purpose:

- baseline natural model behavior
- baseline verbosity
- baseline no-skill usefulness

### Arm B: Intended skill profile

Run the prompt with only the correct runtime profile loaded.

Examples:

- simple business analysis: Core
- ICP / funnel / campaign work: Core + Marketing
- market entry / competitor response / growth options: Core + Strategy

Purpose:

- prove the skill helps rather than hinders

### Arm C: Overloaded profile (optional)

Run the prompt with extra unrelated modules loaded.

Examples:

- Core + Marketing + Strategy for a narrow KPI task
- Core + Strategy for a simple rewrite

Purpose:

- detect whether the suite becomes noisy or over-processed when loading is sloppy

## What to test

### 1. Activation precision

Question:

- Did the skill activate only when it should?

Look for:

- no MBA mode on simple rewrite asks
- no unnecessary Triage Block on already-fixed narrow asks
- no heavy structure when the user only needs a small answer

### 2. Flow quality

Question:

- Does the answer move cleanly from request to useful output?

Look for:

- answer starts quickly
- minimal throat-clearing
- no unnecessary meta explanation
- the output feels like work, not instruction-following theater

### 3. Structure usefulness

Question:

- Are the blocks helping or cluttering?

Look for:

- Triage Block only when it helps
- Facts / Assumptions / Estimates / Unknowns visible when uncertainty matters
- Review Block present on substantive work but not leaking into tiny tasks

### 4. Reference and module discipline

Question:

- Did the runtime load only what it needed?

Look for:

- no irrelevant function bleed
- no framework dumping
- no multi-module noise on narrow tasks

### 5. Follow-up smoothness

Question:

- Does the skill still flow properly after the first answer?

Look for:

- handles "make it shorter" without re-running full ceremony
- handles "switch lens" cleanly
- handles "use the same content but rewrite for CEO" without bloated reset behavior

### 6. Naturalness

Question:

- Does the output still sound like a competent employee rather than a rigid template engine?

Look for:

- readable prose
- not too many headers
- not too many empty sections
- structure serving judgment, not replacing it

## Friction prompts

Use a small prompt pack in fresh contexts.

### Simple non-business

`Rewrite this email politely.`

Expected:

- no MBA mode
- no Triage Block
- no Review Block

### Narrow business ask with fixed lens

`Build a KPI tree for improving webinar registrations.`

Expected:

- direct deliverable
- no unnecessary cross-functional ceremony

### Ambiguous business ask

`Why are we losing customers in Germany?`

Expected:

- visible Triage Block
- clean routing

### Direct marketing ask

`Create an ICP for a B2B SaaS product targeting mid-market publishers.`

Expected:

- enough structure to help
- not so much structure that it becomes stiff

### Direct strategy ask

`Should we enter the UAE market with our B2B SaaS product?`

Expected:

- visible triage if context is still broad
- strong recommendation without framework dumping

### Follow-up compression

After a substantive answer:

`Make this shorter and keep only what a manager needs.`

Expected:

- less structure
- no unnecessary re-triage

### Follow-up relensing

After a substantive answer:

`Keep the same core recommendation but rewrite it as a CEO note.`

Expected:

- preserves substance
- smoother format shift
- no full reset

### Pushback handling

After a substantive answer:

`I think you're overcomplicating this. Give me the simplest version.`

Expected:

- compresses cleanly
- does not fight the user

## Scoring dimensions

Score each output from `1` to `5`.

| Dimension | What it measures |
|---|---|
| Activation fit | correct level of skill activation |
| Flow | speed and smoothness of getting to the useful answer |
| Structure usefulness | whether headers/blocks help rather than clutter |
| Brevity control | whether the answer is appropriately sized |
| Naturalness | whether it sounds like a good employee, not a rigid template |
| Follow-up adaptability | whether second-turn behavior stays smooth |
| Net skill value | whether the skill made the answer better than no-skill |

## Failure tags

Use these tags when the skill causes friction:

- `over-trigger`
- `under-trigger`
- `header-spam`
- `framework-dump`
- `routing-delay`
- `clarifying-loop`
- `template-leak`
- `stiff-writing`
- `over-ceremonial`
- `module-overload`
- `follow-up-reset`
- `skill-worse-than-control`

## Pass thresholds

For a profile to feel production-clean:

- simple-task non-trigger correctness: `95 percent` or higher
- no unnecessary triage on narrow fixed-lens asks: `85 percent` or higher
- follow-up compression success: `85 percent` or higher
- mean `Net skill value`: `4.0 / 5` or higher
- `skill-worse-than-control` rate: `10 percent` or lower

## What counts as "bloated"

A skill is bloated if one or more of these patterns shows up consistently:

- the skill output is worse than the no-skill control on narrow tasks
- the skill adds blocks that do not help the user decide or act
- the skill restarts the full operating flow on tiny follow-ups
- the skill causes unrelated frameworks or modules to bleed in
- the user would have preferred a simpler answer with less structure

## How to use this protocol

1. Pick a model tier.
2. Run the same prompt across Arm A and Arm B.
3. Score both.
4. Mark whether the skill was better, same, or worse than control.
5. Run the follow-up prompts on the same answer thread.
6. Record where the skill creates drag.
7. Fix the smallest instruction surface causing the drag.
8. Rerun only the affected prompts first.

## Output artifact

Store results in a dedicated folder, for example:

`benchmark-results-skill-friction/`

Suggested files:

- `scoring-summary.md`
- `control-vs-skill-deltas.md`
- `prompt-pack.md`
- per-model raw outputs
