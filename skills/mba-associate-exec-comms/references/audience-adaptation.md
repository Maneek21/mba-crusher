# Audience Adaptation

## Diagnostic principle

The same message delivered at the wrong altitude fails. A board wants strategic implications; a VP wants action items and trade-offs; an IC wants methodology and detail. Audience adaptation is not dumbing down — it is calibrating what information the audience needs to make their specific decision, and removing everything else.

## Audience decision matrix

| Audience | Their primary question | What they need from you | What they don't need |
|---|---|---|---|
| Board of directors | "Is the company on the right trajectory? What are the major risks?" | Strategic implications, material risks, trend lines, governance issues | Tactical details, methodology, project-level updates |
| CEO / C-suite | "Should we do this? What's the trade-off? What resources does it require?" | Recommendation with evidence, resource ask, timeline, key risks, decision ask | Detailed analysis, step-by-step methodology, comprehensive data |
| VP / Senior Director | "How should we execute this? What are the trade-offs between approaches? What do I need to unblock?" | Action plan, option comparison, resource allocation, dependencies, escalation items | Background they already know, strategy justification they've already approved |
| Director / Manager | "What specifically needs to happen, who owns it, and by when?" | Detailed plan, owners, milestones, risk mitigation, metrics to track | High-level strategy rationale, board-level framing |
| IC / Working team | "How exactly do we do this? What's the methodology?" | Technical detail, process steps, tools, edge cases, examples | Executive framing, budget justification, strategic context |

## Detail calibration

### The altitude rule

Each audience level operates at a different altitude. Match your communication:

| Altitude | Time horizon | Metric granularity | Decision scope |
|---|---|---|---|
| Board | Years | Revenue, growth rate, market share, risk exposure | Strategic direction, major investments, governance |
| C-suite | Quarters to years | Revenue, margin, pipeline, headcount, key initiatives | Resource allocation, strategy execution, org changes |
| VP | Months to quarters | Team OKRs, project milestones, conversion rates, capacity | Prioritization, staffing, cross-functional coordination |
| Director/Manager | Weeks to months | Sprint velocity, campaign metrics, individual performance | Task allocation, process improvement, escalation |
| IC | Days to weeks | Code commits, ticket counts, experiment results, daily metrics | Execution approach, technical decisions |

### What to include at each level

**Board presentation:**
- 5-8 slides maximum for your section
- Trend lines, not snapshots (show direction, not just current state)
- Only metrics that indicate strategic health
- Risks framed as "what could change the trajectory"
- Ask: approve strategic direction or major resource commitment

**C-suite briefing:**
- One-pager or 10-15 minute verbal briefing
- Recommendation with supporting evidence (3-4 key findings)
- Resource and budget implications
- Trade-offs: what you're not doing and why
- Ask: approve recommendation, allocate resources, remove blockers

**VP working session:**
- Detailed plan with timelines, owners, dependencies
- Option comparison if approach isn't decided
- Risk mitigation plan
- Ask: align on approach, assign resources, prioritize against other work

**IC team briefing:**
- Full methodology and technical detail
- Examples, edge cases, tools
- Clear ownership and handoffs
- Ask: confirm feasibility, surface concerns, commit to timeline

## Adaptation techniques

### For upward communication (IC → executive)

| Technique | What it does | Example |
|---|---|---|
| Compress | Remove detail that doesn't change the decision | "We tested 3 approaches and Method B was 40% faster" not the full comparison of all 3 |
| Elevate | Translate operational metrics into business impact | "This reduces deployment time from 4 hours to 20 minutes" → "This means we can ship features same-day instead of next-week" |
| Quantify | Turn qualitative observations into numbers | "Engineering is frustrated with the tool" → "Engineers spend 6 hours/week on workarounds, equivalent to $400K/year in lost productivity" |
| Connect to their priority | Frame in terms of what the executive cares about this quarter | "This improves code quality" → "This reduces the P0 incident rate that's been in every board deck for 3 quarters" |

### For downward communication (executive → team)

| Technique | What it does | Example |
|---|---|---|
| Contextualize | Explain the "why" behind the decision | "We're prioritizing retention over new features because board committed to 93% retention by Q4" |
| Decompose | Break strategic direction into actionable tasks | "International expansion" → "Phase 1: UK channel partner pilot, 50 accounts, $200K budget, Q2-Q3" |
| Make the ask concrete | Translate strategy into the specific thing the team needs to do | "Focus on mid-market" → "Ship the mid-market onboarding flow by March 1 and measure 30-day activation" |

### For lateral communication (peer to peer)

| Technique | What it does | Example |
|---|---|---|
| Lead with the ask | Peers are busy — say what you need in the first sentence | "I need your team to prioritize the API integration by March 1. Here's why..." |
| Show mutual benefit | Explain why this helps them, not just you | "This integration unblocks 3 of your team's Q2 OKRs as well" |
| Propose, don't impose | Offer a solution they can modify rather than a demand | "I'm proposing we split the work: your team handles auth, mine handles data sync. Does that work?" |

## Tone calibration

| Audience | Appropriate tone | Avoid |
|---|---|---|
| Board | Confident, concise, strategic. State conclusions directly. | Hedging, excessive caveats, tactical detail |
| C-suite | Direct, evidence-based, action-oriented. Show you've done the work. | Tentative language, presenting options without a recommendation |
| VP | Collaborative, solution-oriented. Acknowledge trade-offs openly. | Oversimplifying, hiding complexity they'll need to manage |
| IC / team | Detailed, honest, practical. Explain the "why" and the "how." | Corporate speak, vague direction, pretending certainty where there's ambiguity |

## Anticipated questions

Before any executive presentation, prepare answers for questions the audience is likely to ask. Map by audience level:

| Audience | Likely questions |
|---|---|
| Board | "What's the worst case?" "How does this compare to competitors?" "What's the timeline to impact?" |
| CEO | "Why now?" "What are we not doing if we do this?" "What's the ask?" |
| CFO | "What's the ROI?" "What happens to margins?" "How confident is the forecast?" |
| VP | "Who's doing this?" "What dependencies exist?" "How does this affect our other priorities?" |

Prepare 1-2 sentence answers for each. Having prepared answers signals competence; being surprised by predictable questions signals the opposite.

## Worked walkthrough — same decision, three audiences

**Decision:** Switch CRM from Salesforce to HubSpot. Total cost savings: $180K/year. Migration takes 6 months. Risk: 2-3 weeks of reduced sales productivity during cutover.

### Version 1: CFO (budget approval)

> **Switching to HubSpot saves $180K/year with a 9-month payback on migration costs**
>
> Current Salesforce contract: $420K/year. HubSpot equivalent: $240K/year. Migration cost (one-time): $135K including consulting, training, and data migration.
>
> Payback: 9 months. 3-year TCO savings: $405K.
>
> Risk: 2-3 week productivity dip during cutover, estimated at $45K in delayed pipeline. Net Year 1 savings after migration costs and productivity dip: $0. Net Year 2+: $180K/year.
>
> Decision needed: Approve $135K migration budget and $240K HubSpot contract.

**Why this works for a CFO:** Numbers-first. TCO framing. Payback period. Risks quantified in dollars. No feature comparison (the CFO doesn't care about the CRM feature set).

### Version 2: VP Sales (operational buy-in)

> **We're moving from Salesforce to HubSpot — here's the transition plan and what changes for your team**
>
> Why: $180K/year savings and better integration with marketing automation. The CFO has approved the budget.
>
> What changes: New interface (training in Week 1-2), slightly different pipeline stages (mapped to current workflow with 2 adjustments), new reporting dashboards (built before cutover).
>
> What stays the same: Pipeline data migrates fully. Historical deal records preserved. Commission tracking unchanged.
>
> Timeline: Training in March, parallel run in April, full cutover May 1. Your team has a dedicated support channel for 60 days post-cutover.
>
> Risk: 2-3 week adjustment period. We've scheduled cutover for our historically lowest-volume month.
>
> Ask: Endorse the transition with your team and assign Sarah as the sales-side migration lead.

**Why this works for a VP Sales:** Operational impact first. What changes vs. what stays the same (reduces anxiety). Timeline with their team's involvement clear. The "why" is brief because the VP needs to know it's happening, not re-approve the decision.

### Version 3: Sales team (change management)

> **We're switching to HubSpot starting March 1 — training starts next week**
>
> Why we're doing this: The company is consolidating tools to save costs and improve our marketing-to-sales handoff. Leadership has approved this, and your feedback shaped the migration plan.
>
> What happens when:
> - **Next week:** 2-hour training session (scheduled for Tuesday 2pm). Hands-on, not lecture.
> - **March:** You'll use both systems in parallel. Log deals in HubSpot, but Salesforce stays available as backup.
> - **April:** Salesforce access ends. HubSpot is the primary system.
>
> What stays the same: Your pipeline data, deal history, and contacts all migrate. Commission calculations don't change.
>
> What's different: The interface looks different but the workflow is almost identical. The main changes are [2 specific workflow differences with screenshots].
>
> If you get stuck: Dedicated Slack channel #hubspot-help for the first 60 days. Sarah is your team's migration point person.
>
> Your feedback matters: After the first 2 weeks, we'll run a quick survey to catch pain points and fix them fast.

**Why this works for the sales team:** Day-to-day focus. Specific dates and actions. Emotional reassurance (what stays the same). Practical support (Slack channel, point person). "Why" is brief and connects to their experience ("your feedback shaped the plan"). No financial justification or strategic framing — they don't need it.

### What this walkthrough demonstrates

The three versions share the same underlying decision but differ in:

| Dimension | CFO | VP Sales | Sales team |
|---|---|---|---|
| Lead with | Financial impact | Operational impact | Personal impact |
| Key metric | TCO, payback period | Timeline, workflow changes | Training schedule, support plan |
| Decision ask | Approve budget | Endorse transition, assign lead | Show up to training, use the new tool |
| Tone | Analytical, confident | Collaborative, pragmatic | Practical, empathetic |
| Detail on "why" | Minimal (they care about numbers) | Brief (they need context, not re-approval) | Brief (connects to their experience) |
| Risks framed as | Dollar impact | Timeline disruption | What to do if stuck |

This is not three versions of different lengths. It is three genuinely different communications because each audience's question is different.

## Common mistakes

- Presenting at one altitude regardless of audience — detail that's appropriate for an IC meeting overwhelms a board; strategic framing that works for a CEO frustrates an engineering team
- Treating "executive-ready" as "remove all detail" — executives want less detail but more insight; compression without adding the "so what" produces a thinner document, not a better one
- Not having a decision ask — communication without an ask is informational. Executive time is too expensive for information that doesn't lead to a decision.
- Using the same deck for different audiences — a board deck and a VP working session require different content, not just different levels of detail
- Assuming the audience knows the context — even executives who approved the strategy 3 months ago may need a 1-sentence reminder before you present the update
- Over-hedging with a senior audience — "We think perhaps it might be worth considering" signals low confidence. Say "We recommend X" and let the risks section handle the caveats.

## Output standard

Audience-adapted communication should include: the audience level identified, the decision the audience needs to make, the content calibrated to that audience's altitude (detail level, metric granularity, time horizon), the appropriate tone, anticipated questions with prepared answers, and a clear decision ask matched to the audience's authority level.
