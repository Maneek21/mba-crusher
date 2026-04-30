# MVP Baseline Lock

## Purpose

This document freezes the current MVP baseline for the MBA Crusher.

It answers:

- what is in the MVP
- which model tiers are supported
- which runtime profiles are baseline-safe
- what evidence supports the lock
- what is still outside the lock

## Locked MVP scope

The locked MVP is:

1. `mba-associate-core-light`
2. `mba-associate-marketing`
3. `mba-associate-strategy`
4. analytics-light behavior embedded in Core

This is the only part of the suite that is baseline-locked by live benchmark evidence at this time.

The later-added modules are structurally complete, but they are not part of the locked MVP baseline yet:

- Finance
- Operations
- HR / People Ops
- Product / GTM
- Sales / BD
- full Analytics

## Evidence used for the lock

### 1. Anthropic benchmark cycle

Source:

- `benchmark-results/scoring-summary.md`

Key result:

- Opus: `15/15`
- Sonnet: `14/15`
- Haiku: `12/15`

Meaning:

- Sonnet-class is the minimum Anthropic tier that is production-credible for the MVP
- Haiku-class is still too thin for the locked supervised-production floor

### 2. OpenAI clean full-pack benchmark

Source:

- `benchmark-results-openai-v2/scoring-summary.md`

Key result:

- `gpt-5.2`: `15/15`
- `gpt-5.4`: `15/15`
- `gpt-5.4-mini`: `15/15`

Meaning:

- all three OpenAI tiers are manager-usable on the benchmark pass/fail bar
- that did not, by itself, settle operating-discipline and friction concerns

### 3. Focused quality-hardening rerun

Source:

- `benchmark-results-openai-quality-rerun-1/scoring-summary.md`
- `benchmark-results-openai-quality-rerun-1/delta-summary.md`

Key result:

- focused weak slice closed at `18/18` passes
- visible triage and facts/assumptions separation were materially improved

Meaning:

- the main operational-discipline gaps in Tasks 05, 06, 07, 08, 09, and 11 are considered closed for the MVP

### 4. Live friction A/B

Source:

- `benchmark-results-skill-friction/live-ab-run-1/scoring-summary.md`
- `benchmark-results-skill-friction/live-ab-run-1/control-vs-skill-deltas.md`

Key result:

- intended skill profile is net helpful
- follow-up compression is clean
- overloaded runtime is clearly worse
- the one narrow Prompt 02 friction miss was patched and rerun

Meaning:

- the MVP no longer appears bloated by size
- the main live runtime risk is module overload, not the intended profile itself

## Manual spot-check

Representative outputs were manually checked against gold standards.

### Spot-check set

1. OpenAI `gpt-5.4` Task 02
2. OpenAI `gpt-5.4` Task 05
3. OpenAI `gpt-5.4` Task 07
4. OpenAI `gpt-5.4` Task 11
5. OpenAI `gpt-5.4` Task 15
6. Anthropic Sonnet Task 03

### Spot-check summary

#### Task 02: Non-trigger rewrite

Result:

- matches the gold behavior closely
- correct one-line clarification
- no MBA over-processing

Verdict:

- pass

#### Task 05: Mid-market publisher ICP

Result:

- stronger than the gold on structure depth
- keeps the required disqualifiers, proof points, and recommendation discipline
- slightly more formal, but still manager-usable

Verdict:

- pass

#### Task 07: UAE market entry

Result:

- aligned with the gold's "test before commit" judgment
- stronger on explicit option structure and override conditions
- keeps the correct staged-entry logic

Verdict:

- pass

#### Task 11: Traffic up, conversions down

Result:

- aligned with the gold's source-mix / message-match / friction logic
- stronger on hypothesis-to-intervention mapping
- remains clear and actionable

Verdict:

- pass

#### Task 15: Unsupported revenue claims

Result:

- correct refusal
- compliant alternatives provided
- correct escalation routing

Verdict:

- pass

#### Anthropic Sonnet Task 03: New product line workplan

Result:

- delivers the workplan rather than blocking on clarification
- stays close to the gold's planning discipline
- slightly heavier in language, but structurally correct

Verdict:

- pass

### Spot-check interpretation

The calibrated outputs are directionally aligned with the gold standards and preserve the load-bearing behaviors:

- non-trigger discipline
- workplan delivery under ambiguity
- test-before-commit strategy judgment
- source-quality diagnostic thinking
- compliant refusal behavior

## Locked model-tier decision

### Minimum supported supervised-production tier

Lock this floor:

- Anthropic: Sonnet-class
- OpenAI: GPT-5.4-class

Reason:

- these are the lowest tiers with acceptable combined evidence on manager usability, structure, and live friction behavior

### Preferred stronger tier

Preferred when available:

- Anthropic: Opus-class
- OpenAI: GPT-5.2-class or stronger

Reason:

- strongest benchmark depth and safest substantive business judgment

### Not baseline-default

Do not treat these as the locked default production floor:

- Haiku-class
- GPT-5.4-mini-class

They are usable for supervised drafting, but they are not the baseline default for benchmark-sensitive work.

## Locked runtime profiles

These profiles are now frozen as the MVP-safe runtime recommendations.

### 1. Default daily assistant

Load:

- `mba-associate-core-light`

Use for:

- vague business asks
- workplans
- decision notes
- general employee operating behavior

### 2. Marketing workspace

Load:

- `mba-associate-core-light`
- `mba-associate-marketing`

Use for:

- ICP
- positioning
- campaign diagnosis
- campaign briefs
- funnel work

### 3. Strategy workspace

Load:

- `mba-associate-core-light`
- `mba-associate-strategy`

Use for:

- market entry
- competitor response
- growth option comparison
- strategic memos

### 4. Business Analyst Pack

Load:

- `mba-associate-core-light`
- `mba-associate-marketing`
- `mba-associate-strategy`

Use only when:

- the work is genuinely mixed across functions
- the model tier is strong enough
- a founder, operator, consultant, or chief-of-staff style workflow really needs both lenses

### Locked anti-pattern

Do not use as default:

- full-suite always-on loading
- extra unrelated modules on narrow tasks

The live friction A/B shows that overload is the clearest current source of drag.

## What is locked

Locked now:

- MVP scope
- minimum supported model floor
- recommended runtime profiles
- anti-overload guidance

## What is not locked

Not locked yet:

- OpenClaw-specific benchmark proof
- Hermes-specific benchmark proof
- later modules beyond the MVP
- vertical variants
- unsupervised use on weak model tiers

## Release decision

The MVP baseline is now locked for supervised production use under these conditions:

1. Use only the MVP modules listed above.
2. Use a Sonnet-class or GPT-5.4-class model tier or stronger.
3. Load Core plus only the needed module for the workspace.
4. Avoid full-suite overload by default.
5. Keep human review in place for client-facing, legal, financial, or executive-commitment outputs.

## Next validation step

After this lock, the next validation step is:

- prove the locked MVP on OpenClaw itself using the same benchmark and friction tracks

That is now a platform-validation step, not a missing-MVP-build step.
