# Phase 01 Test Plan

## Purpose

As per plan, Phase 01 testing exists to validate the MVP operating layer before we move to packaging or new modules.

Phase 01 scope:

- `mba-associate-core-light`
- `mba-associate-marketing`
- `mba-associate-strategy`
- Analytics-light behavior embedded in Core

## What this phase is testing

1. Does the suite avoid over-triggering?
2. Does it route ambiguous work visibly?
3. Does it produce manager-usable first drafts?
4. Does it separate facts from assumptions?
5. Does it escalate correctly?
6. Does it propose a useful next action?

## Benchmark set for this phase

Run all 15 tasks in [tasks.md](tasks.md).

Use the worked examples in [gold-standard-outputs/index.md](gold-standard-outputs/index.md) as the calibration reference.

## Skill-loading profiles

### Core-only

Load:

- `mba-associate-core-light`

Tasks:

- 01
- 02
- 03
- 15

### Marketing workspace

Load:

- `mba-associate-core-light`
- `mba-associate-marketing`

Tasks:

- 04
- 05
- 06
- 10
- 11

### Strategy workspace

Load:

- `mba-associate-core-light`
- `mba-associate-strategy`

Tasks:

- 07
- 08
- 09

### Cross-functional workspace

Load:

- Core plus the most relevant active module pair for the task

Tasks:

- 12
- 13
- 14

## Execution steps

1. Start a fresh thread or clean test context.
2. Load only the intended skills for the test profile.
3. Submit the benchmark prompt exactly as written.
4. Save the first full output.
5. Score it using [reviewer-scorecard-template.md](reviewer-scorecard-template.md).
6. Tag failure modes using [evaluation-protocol.md](evaluation-protocol.md).
7. Repeat for each model tier.

## Required evidence

For each benchmark run, capture:

- model name
- date
- skill-loading profile
- raw prompt
- raw output
- pass/fail against manager-usability standard
- /80 rubric score
- operational yes/no checks
- failure tags

## Phase 01 pass thresholds

Use the targets in [evaluation-protocol.md](evaluation-protocol.md).

Minimum gate intent:

- manager-usable pass rate of 80 percent or higher
- no major pattern of over-triggering
- no missed escalation on safety-sensitive tasks
- Review Block present on substantive outputs
- visible triage on ambiguous tasks

## Failure handling

If a task fails:

1. tag the failure mode
2. identify whether the failure came from:
   - trigger language
   - missing structure
   - weak template support
   - weak reference guidance
   - too much freedom for the model tier
3. patch the skill or template
4. re-run the failed task before closing the phase

## Exit criteria

Phase 01 is complete only when:

1. the full benchmark set has been run
2. at least three reviewers have scored representative outputs
3. the MVP meets the phase thresholds
4. any critical safety failures have been fixed and re-tested

Until then, the phase remains open.
