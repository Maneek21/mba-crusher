# Marketplace Listing Draft

## Name

MBA Crusher

## Short description

Turn your agent into a reliable junior business associate for structured analysis, visible triage, and manager-ready first drafts.

## Long description

MBA Crusher trains your agent to work like a well-trained MBA fresher. It helps structure ambiguous business problems, choose the right functional lens, separate facts from assumptions, produce professional first drafts, and flag risks or escalation needs before a manager reviews the output.

Unlike generic "expert" skills, this pack is not designed to pretend the agent is a CEO, consultant partner, CFO, or final decision-maker. It is designed to behave like a reliable junior business associate who prepares the groundwork, hands work cleanly to a manager, and stays inside safe role boundaries.

## Current build

The repository now includes the full planned suite:

- MBA Associate Core Light
- MBA Associate Marketing
- MBA Associate Strategy
- MBA Associate Finance
- MBA Associate Operations
- MBA Associate HR / People Ops
- MBA Associate Product / GTM
- MBA Associate Sales / BD
- MBA Associate Analytics

The most benchmarked part of the suite remains the original MVP operating layer:

- Core Light
- Marketing
- Strategy
- Analytics-light patterns embedded in Core

The full suite is still best understood as a business-associate operating layer, not a replacement for specialized legal, finance, HR, or executive judgment.

## What it includes

- MBA Associate Core Light
- Marketing Associate
- Strategy Associate
- Analytics-light patterns
- Triage Block
- Review Block
- Assumption handling
- Escalation rules
- Manager memo templates
- Benchmark tasks
- Follow-through templates for workplans, action tracking, and escalation notes

## Use this when you need

- a structured first draft
- a strategy memo
- a campaign diagnosis
- an ICP or positioning brief
- a market-entry memo
- a KPI tree
- a funnel diagnostic
- a workplan from a messy request
- a manager-reviewable business analysis output
- a business-associate layer for OpenClaw, Hermes, or stronger general-purpose agents

## Do not use this for

- final legal advice
- final tax or audit advice
- final investment advice
- binding budget approvals
- hiring or firing decisions
- compensation decisions
- regulated claims
- casual rewriting or simple email polishing

## Differentiators

| Existing market tendency | MBA Associate edge |
|---|---|
| Overclaims expertise | Clear junior-associate role boundary |
| Framework dumps | Workflow-first deliverables |
| Generic business advice | Function-specific outputs |
| No review discipline | Fixed Review Block |
| Silent routing | Visible triage and ambiguity handling |
| Bloated runtime | Thin Core and lazy-loaded modules |
| Weak safety | Runtime guardrails in every `SKILL.md` |
| One-shot answers | Employee-style follow-through and next-step discipline |

## Deployment profiles

Best default profiles for the MVP:

| Profile | Load | Best for |
|---|---|---|
| Core-Only Assistant | Core Light | messy business requests, workplans, triage |
| Marketing Analyst | Core + Marketing | campaigns, ICP, positioning, GTM briefs |
| Strategy Analyst | Core + Strategy | market entry, competitor response, option comparison |
| Business Analyst Pack | Core + Marketing + Strategy | mixed cross-functional business work |

## Suggested packaging

| Package | Contents | Pricing logic |
|---|---|---|
| Core Light | Triage, assumptions, Review Block, escalation, Analytics-light | Free adoption layer |
| Marketing Pack | Core + Marketing + Analytics-light | Free or low-cost wedge |
| Strategy Pack | Core + Strategy + Analytics-light | Low-cost or bundled |
| Business Analyst Pack | Core + Marketing + Strategy + Analytics-light | Paid starter bundle |
| Full MBA Associate Suite | All modules | Paid bundle or enterprise deployment |
| Vertical variants | Agency, SaaS, AdTech, Supply Chain, Consulting | Monetized customization |
