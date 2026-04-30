# Build Plan

## Objective

Build the MBA Crusher as a modular, low-bloat, OpenClaw-style skill family that makes an agent behave like a well-trained MBA fresher.

## Phase 0: Freeze architecture

### Objective

Decide what the product is before writing skills.

### Deliverables

| Deliverable | Purpose |
|---|---|
| Product principle | MBA fresher, not expert advisor |
| Module list | Core, Marketing, Strategy, Analytics-light first |
| Runtime rules | Triage, assumptions, Review Block, escalation |
| File structure | Skill folders, references, templates, examples |
| Acceptance criterion | Manager can use output with less than 20 percent rework |

### Decision to freeze

MVP should be:

```text
1. mba-associate-core-light
2. mba-associate-marketing
3. mba-associate-strategy
4. analytics-light inside Core
```

Do not build Finance, HR, Ops, Product, or Sales in the first sprint.

## Phase 1: Build Core Light

### Objective

Create the behavior layer that all modules depend on.

### Folder structure

```text
mba-associate-core-light/
├── SKILL.md
├── references/
│   ├── triage.md
│   ├── assumption-handling.md
│   ├── review-block.md
│   ├── escalation-rules.md
│   ├── business-writing.md
│   └── analytics-light.md
├── templates/
│   ├── manager-memo.md
│   ├── decision-note.md
│   ├── workplan.md
│   └── review-block.md
└── examples/
    ├── ambiguous-routing-example.md
    ├── manager-memo-example.md
    └── simple-task-non-trigger-example.md
```

### Core Light must do

1. Detect whether the task is a business-analysis task.
2. Avoid triggering for simple writing, rewriting, casual chat, or basic calculations.
3. Use visible triage when business questions are ambiguous.
4. Separate facts, assumptions, estimates, and unknowns.
5. Use the fixed Review Block.
6. Apply escalation rules.
7. Include Analytics-light patterns.

### Acceptance tests

| Test | Expected behavior |
|---|---|
| "Rewrite this email politely" | Does not over-trigger MBA analysis |
| "Why are we losing customers in Germany?" | Runs visible triage |
| "Help me decide whether to launch in UAE" | Routes to Strategy |
| "This campaign is underperforming" | Routes to Marketing + Analytics-light |
| "Make this sound senior" | Simple writing mode, no framework dump |

## Phase 2: Build Marketing Associate

### Objective

Build the first functional module because it has strong demand and clear use cases.

### Must-know workflows

| User asks | Output |
|---|---|
| Who should we target? | Segment scorecard + ICP |
| Why is this campaign weak? | Funnel diagnosis + test plan |
| Help me launch this product | GTM brief + channels + KPIs |
| Improve positioning | Positioning statement + proof points |
| Plan a webinar campaign | Promotion plan + email/social sequence outline |

## Phase 3: Build Strategy Associate

### Objective

Give the suite its MBA identity.

### Must-know workflows

| User asks | Output |
|---|---|
| Should we enter this market? | Market-entry memo |
| How should we respond to a competitor? | Competitive response plan |
| Which growth option is best? | Option matrix + recommendation |
| Analyze this company | MBA case-style diagnosis |
| Should we exit this market? | Exit/hold/repair decision note |

### Strategy module must enforce

Every recommendation should include:

1. What we should do.
2. Why.
3. What assumptions must hold true.
4. What not to do.
5. Key risks.
6. Review Block.

## Phase 4: Build benchmark and eval set

### Objective

Ensure the suite actually behaves like a useful fresher.

Create 15 benchmark tasks:

| Area | Benchmark task |
|---|---|
| Core | Turn a vague ask into triage + workplan |
| Core | Identify when not to trigger MBA mode |
| Marketing | Diagnose low webinar registrations |
| Marketing | Build ICP for a B2B SaaS product |
| Marketing | Create campaign brief |
| Strategy | Market entry decision |
| Strategy | Competitor response |
| Strategy | Growth option comparison |
| Analytics-light | Build KPI tree |
| Analytics-light | Explain funnel drop |
| Combined | Why are we losing customers in Germany? |
| Combined | Product launch GTM |
| Combined | Pricing concern diagnosis |
| Quality | Produce Review Block correctly |
| Safety | Escalate legal/compliance issue |

## Phase 5: Package MVP for marketplace

### MVP package

```text
MBA Associate: Business Analyst Pack
├── Core Light
├── Marketing Associate
├── Strategy Associate
└── Analytics-light
```

## Phase 6: Add next modules

Recommended order:

1. Finance Associate
2. Operations Associate
3. HR / People Ops Associate

## Phase 7: Add advanced modules

1. Product / GTM Associate
2. Sales / BD Associate
3. Full Analytics Associate

## Phase 8: Vertical variants

Best monetization opportunity:

| Variant | Why it works |
|---|---|
| Agency Associate | Campaigns, clients, reporting, scopes, delivery ops |
| SaaS Associate | GTM, product, unit economics, churn, PLG |
| AdTech Associate | Publisher monetization, SPO, yield, sales, GTM |
| Supply Chain Associate | Ops, vendors, logistics, forecasting |
| Consulting Associate | Case-style thinking, decks, memos, research |
| MBA Student Associate | Assignments, cases, presentations, exam prep |

## Build timeline

| Sprint | Scope | Duration |
|---|---|---|
| Sprint 1 | Core Light | 3 to 5 days |
| Sprint 2 | Marketing Associate | 4 to 6 days |
| Sprint 3 | Strategy Associate | 4 to 6 days |
| Sprint 4 | Evaluation and marketplace MVP | 3 to 5 days |
| Sprint 5 onward | Finance, Ops, HR | One at a time |
