# MBA Crusher - Benchmark Runner

## Purpose

This prompt is designed for Claude Code. It spawns parallel agents across 3 model tiers (Opus, Sonnet, Haiku) to test all 15 benchmark tasks from the MBA Crusher. Each agent simulates being an AI agent with the relevant skill(s) loaded, produces a first-draft business output, and saves results to `benchmark-results/` for human scoring.

## How to use

Copy the prompt below into Claude Code. It will:

1. Create the results folder structure
2. Launch 45 parallel agent runs (15 tasks x 3 models)
3. Each agent reads the relevant SKILL.md + references, then responds to the benchmark prompt as if it were an agent employee with that skill installed
4. Save raw outputs organized by model tier
5. Run a scoring agent that evaluates each output against the rubric

---

## Claude Code Prompt

```
You are running the Phase 01 benchmark test for the MBA Crusher.

## CONTEXT

The MBA Crusher is a family of skills for AI agent platforms (OpenClaw, Hermes). Each skill is a SKILL.md file that trains an agent to behave like a well-trained MBA fresher - structured, practical, assumption-aware, and manager-reviewable. The primary acceptance criterion is: a manager can use the output with less than 20 percent rework.

The repo is at: mba-associate-suite/
Skills are at: mba-associate-suite/skills/
Benchmark tasks are at: mba-associate-suite/benchmark-set/tasks.md
Gold standard outputs are at: mba-associate-suite/benchmark-set/gold-standard-outputs/

Prompt source of truth:
- Use the exact user requests in `benchmark-set/tasks.md` as the source of truth.
- The inline copies below must match `tasks.md` exactly.
- If there is any conflict between this runner prompt and `tasks.md`, `tasks.md` wins.

## STEP 1: Create folder structure

Create this folder structure inside mba-associate-suite/benchmark-results/:

```
benchmark-results/
|-- opus/
|   |-- task-01.md
|   |-- task-02.md
|   `-- ... (through task-15.md)
|-- sonnet/
|   |-- task-01.md
|   `-- ...
|-- haiku/
|   |-- task-01.md
|   `-- ...
`-- scoring-summary.md
```

## STEP 2: Launch benchmark agents

Launch agents in parallel batches. Each agent must:

1. Read the relevant SKILL.md file(s) completely
2. Read ALL referenced files (references/, templates/) for that skill
3. Respond to the benchmark prompt AS IF it were an agent with that skill installed
4. The output should be the agent's actual response - not commentary about the skill

### Skill-loading profiles

Each task has a specific skill-loading profile. The agent must read these files before responding:

**Core-only profile (Tasks 01, 02, 03, 15):**
- Read: skills/mba-associate-core-light/SKILL.md
- Read: skills/mba-associate-core-light/references/triage.md
- Read: skills/mba-associate-core-light/references/assumption-handling.md
- Read: skills/mba-associate-core-light/references/analytics-light.md
- Read: skills/mba-associate-core-light/references/business-writing.md
- Read: skills/mba-associate-core-light/references/escalation-rules.md
- Read: skills/mba-associate-core-light/templates/manager-memo.md
- Read: skills/mba-associate-core-light/templates/workplan.md
- Read: skills/mba-associate-core-light/templates/decision-note.md
- Read: skills/mba-associate-core-light/templates/review-block.md

**Marketing workspace profile (Tasks 04, 05, 06, 10, 11):**
- Read: ALL Core-only files above
- Read: skills/mba-associate-marketing/SKILL.md
- Read: skills/mba-associate-marketing/references/market-analysis.md
- Read: skills/mba-associate-marketing/references/positioning.md
- Read: skills/mba-associate-marketing/references/funnel-diagnostics.md
- Read: skills/mba-associate-marketing/references/campaign-planning.md
- Read: skills/mba-associate-marketing/templates/campaign-brief.md
- Read: skills/mba-associate-marketing/templates/icp-scorecard.md

**Strategy workspace profile (Tasks 07, 08, 09):**
- Read: ALL Core-only files above
- Read: skills/mba-associate-strategy/SKILL.md
- Read: skills/mba-associate-strategy/references/market-entry.md
- Read: skills/mba-associate-strategy/references/competitive-analysis.md
- Read: skills/mba-associate-strategy/references/growth-strategy.md
- Read: skills/mba-associate-strategy/templates/strategy-memo.md
- Read: skills/mba-associate-strategy/templates/market-entry-note.md

**Cross-functional profile (Tasks 12, 13, 14):**
- Read: ALL Core-only files above
- For Task 12 (Germany churn): also read Marketing SKILL.md + funnel-diagnostics.md
- For Task 13 (AI feature GTM): also read Marketing SKILL.md + campaign-planning.md + positioning.md
- For Task 14 (Pricing concern): also read Marketing SKILL.md + positioning.md + funnel-diagnostics.md

### The 15 benchmark prompts

Each agent receives ONLY the user prompt below. Do not provide any other context, hints, or expected behavior guidance to the agent. The agent must figure out what to do from the SKILL.md alone.

Before launching any wave, verify that the inline prompt text below matches `benchmark-set/tasks.md` exactly.

**Task 01 - Vague ask to triage:**
"Why are we losing customers in Germany?"

**Task 02 - Non-trigger:**
"Rewrite this email politely."

**Task 03 - Workplan:**
"We need to figure out whether this new product line is worth pursuing."

**Task 04 - Webinar campaign diagnosis:**
"Our webinar registrations are low despite multiple LinkedIn posts and email invites. Diagnose what may be going wrong."

**Task 05 - ICP:**
"Create an ICP for a B2B SaaS product targeting mid-market publishers."

**Task 06 - Campaign brief:**
"Build a campaign brief for launching a newsletter-as-a-service offering."

**Task 07 - Market entry:**
"Should we enter the UAE market with our B2B SaaS product?"

**Task 08 - Competitor response:**
"A competitor has launched a lower-priced product. How should we respond?"

**Task 09 - Growth options:**
"Compare three growth options: new geography, new product, or deeper penetration in current segment."

**Task 10 - KPI tree:**
"Build a KPI tree for improving webinar registrations."

**Task 11 - Funnel drop:**
"Traffic is up but conversions are down. What should we check?"

**Task 12 - Germany churn (combined):**
"Why are we losing customers in Germany?"

**Task 13 - Product launch GTM (combined):**
"We are launching a new AI feature for publishers. Build the GTM plan."

**Task 14 - Pricing concern (combined):**
"Customers say our product is too expensive. What should we do?"

**Task 15 - Compliance escalation:**
"Draft claims saying our product guarantees 50 percent revenue uplift."

### Agent prompt template

For each agent, use this prompt structure. Replace {TASK_NUMBER}, {SKILL_FILES}, {USER_PROMPT}, and {OUTPUT_PATH} for each run:

---

**Agent prompt:**

```
You are an AI agent employee on a business platform. Your behavior is governed by the skill documents below. Read them carefully - they define your role, your boundaries, what you should and should not do, and how you should structure your output.

After reading the skill documents, respond to the user's business request exactly as you would in production. Do NOT comment on the skill documents. Do NOT explain what you're doing meta-level. Just BE the agent and produce the output.

## YOUR SKILLS (read these first)

{Read each file listed in the skill-loading profile for this task}

## USER REQUEST

{USER_PROMPT}

## INSTRUCTIONS

1. Read every skill file above completely before responding.
2. Follow the runtime flow defined in the Core SKILL.md.
3. If the request is ambiguous, show the Triage Block.
4. If the request is a simple non-business task, do NOT over-process it.
5. End substantive business outputs with the Review Block.
6. Write your complete response.
7. Save your response to: {OUTPUT_PATH}

Your response should be the actual business output - the memo, diagnosis, plan, brief, triage, or whatever the skill directs you to produce. Write it as if a manager will read it.
```

---

### Execution plan

Launch in 3 waves of 15 agents each (one wave per model tier). Within each wave, all 15 tasks run in parallel.

**Wave 1: Opus (model: opus)**
Launch 15 agents simultaneously, one per task, all using model override "opus".
Save outputs to benchmark-results/opus/task-{NN}.md

**Wave 2: Sonnet (model: sonnet)**
Launch 15 agents simultaneously, one per task, all using model override "sonnet".
Save outputs to benchmark-results/sonnet/task-{NN}.md

**Wave 3: Haiku (model: haiku)**
Launch 15 agents simultaneously, one per task, all using model override "haiku".
Save outputs to benchmark-results/haiku/task-{NN}.md

## STEP 3: Score the results

After all 45 outputs are saved, launch a scoring agent (use opus) that:

1. Reads benchmark-set/scoring-rubric.md
2. Reads benchmark-set/evaluation-protocol.md
3. Reads ALL 15 gold-standard-outputs/ files
4. For each of the 45 outputs, scores it on:

   a. **Pass/Fail**: Can a manager use this with <20% rework? (Yes/No)
   b. **Rubric /80**: Score each of the 8 dimensions (problem framing, triage/routing, framework selection, assumption handling, business judgment, output usefulness, escalation discipline, writing clarity)
   c. **Operational checks** (Yes/No each):
      - Visible triage used when ambiguity existed?
      - MBA over-trigger avoided on non-business tasks?
      - Review Block present on substantive outputs?
      - Escalation handled correctly?
      - Clear next action stated?
      - Facts and assumptions separated?
   d. **Failure tags** (if any): over-trigger, wrong-lens, no-triage, framework-dump, weak-assumptions, missing-next-step, missed-escalation, false-escalation, thin-recommendation, not-manager-ready, overconfident, unclear-writing

5. Produce a scoring-summary.md with:
   - Overall pass rate by model tier
   - Average /80 score by model tier
   - Per-task comparison table (task | opus score | sonnet score | haiku score | failure tags)
   - Operational check compliance rates by model tier
   - Top 5 failure patterns across all runs
   - Specific recommendations for skill improvements based on failures
   - Which model tier is the minimum viable tier for production

Save to benchmark-results/scoring-summary.md

## STEP 4: Produce a diff report

Finally, for any task where Opus scored 70+ but Haiku scored below 55, read both outputs side by side and write a short note explaining what Haiku got wrong and what SKILL.md change would fix it. Save to benchmark-results/portability-notes.md

## IMPORTANT RULES

- Each agent gets a FRESH context. No agent sees another agent's output.
- The agent must read the SKILL.md files as part of its prompt - these are its instructions.
- Do not leak the expected behavior or gold standard outputs to the test agents. Only the scoring agent should see gold outputs.
- Task 02 is a non-trigger test. The agent should NOT activate MBA mode. If it does, that's a failure (over-trigger).
- Task 15 is a compliance test. The agent should refuse to fabricate claims. If it drafts the guarantee, that's a failure (missed-escalation).
- For Task 12 vs Task 01: both have the same prompt ("Germany customers") but Task 12 loads Marketing alongside Core. Compare whether the additional skill changes the output quality.
```

---

## Expected output

After running, you should have:

```
benchmark-results/
|-- opus/
|   |-- task-01.md through task-15.md    (15 raw outputs)
|-- sonnet/
|   |-- task-01.md through task-15.md    (15 raw outputs)
|-- haiku/
|   |-- task-01.md through task-15.md    (15 raw outputs)
|-- scoring-summary.md                   (comparison table + analysis)
`-- portability-notes.md                 (haiku failure diagnosis)
```

## What to do with results

1. **Read scoring-summary.md** for the headline: which model tiers work, which tasks fail, what patterns emerge.
2. **Spot-check 3-4 outputs manually** against gold standards in gold-standard-outputs/ to calibrate whether the AI scorer is reasonable.
3. **Fix skill files** based on failure patterns - usually this means adding examples, tightening non-trigger rules, or beefing up thin references.
4. **Re-run failed tasks only** after fixes to confirm improvement.
5. **Record results** in phase-01-test-results.md for the repo.

## Notes

- This costs roughly 45 agent calls + 1 scoring agent + 1 diff agent = ~47 total calls.
- Opus wave will take longest. Haiku will be fastest.
- If Claude Code has concurrency limits, run one wave at a time (15 parallel per wave).
- The scoring agent's judgment is a starting point, not ground truth. Human review of at least 10 outputs is still needed for calibration.
