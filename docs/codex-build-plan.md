# Codex Build Plan

## Can Codex build this?

Yes. Codex can build this if the work is broken into PR-sized chunks.

Do not ask Codex:

```text
Build the full MBA Crusher.
```

That is too broad.

Ask Codex to build in structured phases.

## Codex role

Use Codex like a junior developer, not a product owner.

Codex can:

- create the repo structure
- write `SKILL.md` files
- create references
- create templates
- create examples
- draft benchmark tasks
- add README and marketplace listing
- refactor long files for shorter runtime
- create PRs
- run checks

Human review should own:

- product judgment
- framework correctness
- activation boundaries
- marketplace positioning
- compliance/guardrail review
- final quality bar

## PR sequence

### PR 1: Repo scaffold

Create:

```text
mba-associate-suite/
├── README.md
├── AGENTS.md
├── marketplace-listing.md
├── docs/
│   ├── product-vision-v2-1.md
│   ├── runtime-efficiency-principles.md
│   └── skill-authoring-guide.md
├── benchmark-set/
│   ├── tasks.md
│   ├── scoring-rubric.md
│   └── gold-standard-outputs/
└── skills/
    ├── mba-associate-core-light/
    ├── mba-associate-marketing/
    └── mba-associate-strategy/
```

### PR 2: Core Light skill

Build:

```text
skills/mba-associate-core-light/
├── SKILL.md
├── references/
│   ├── triage.md
│   ├── assumption-handling.md
│   ├── analytics-light.md
│   ├── escalation-rules.md
│   └── business-writing.md
├── templates/
│   ├── manager-memo.md
│   ├── decision-note.md
│   └── review-block.md
└── examples/
    ├── ambiguous-routing-example.md
    └── simple-task-non-trigger-example.md
```

### PR 3: Marketing Associate

Build Marketing `SKILL.md`, workflows, templates, and examples.

### PR 4: Strategy Associate

Build Strategy `SKILL.md`, market-entry memo, option matrix, competitor response template, and examples.

### PR 5: Benchmark set

Build eval tasks, scoring rubric, and gold-standard output format.

## Suggested Codex prompt for PR 1

```text
Build PR 1 for the MBA Crusher.

Goal:
Create the initial repository scaffold for a modular OpenClaw-style skill family that trains an agent to behave like a reliable MBA fresher.

Important principles:
- Do not build one giant mega-skill.
- Core must be lightweight.
- Functional modules must be lazy-loaded.
- Main SKILL.md files should be short and route to references/templates.
- Every skill must include role boundary, activation triggers, non-trigger rules, runtime flow, Review Block, and escalation rules.
- The product acceptance criterion is: manager can use the output with less than 20 percent rework.

Create:
1. README.md
2. AGENTS.md with repo standards for future Codex tasks
3. marketplace-listing.md
4. docs/product-vision-v2-1.md
5. docs/runtime-efficiency-principles.md
6. docs/skill-authoring-guide.md
7. benchmark-set/tasks.md
8. benchmark-set/scoring-rubric.md
9. skill folders for:
   - mba-associate-core-light
   - mba-associate-marketing
   - mba-associate-strategy

Do not fully implement Marketing and Strategy yet. Only scaffold them with placeholder README files and TODOs.
```

## Suggested Codex prompt for PR 2

```text
Build PR 2: implement mba-associate-core-light.

Use the product vision and runtime efficiency docs.

Create:
- skills/mba-associate-core-light/SKILL.md
- references/triage.md
- references/assumption-handling.md
- references/analytics-light.md
- references/escalation-rules.md
- references/business-writing.md
- templates/manager-memo.md
- templates/decision-note.md
- templates/review-block.md
- examples/ambiguous-routing-example.md
- examples/simple-task-non-trigger-example.md

Requirements:
- Keep SKILL.md lightweight, under 2,500 words.
- Include role boundary.
- Include activation triggers and non-trigger rules.
- Include visible Triage Block.
- Include fixed Review Block.
- Include escalation rules.
- Include Analytics-light summary.
- Do not include full MBA framework libraries in SKILL.md.
```
