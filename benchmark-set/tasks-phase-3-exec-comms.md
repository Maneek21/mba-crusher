# Benchmark Tasks — Phase 3: Executive Communication

## Purpose

These tasks exercise the new Executive Communication module (mba-associate-exec-comms) added in Phase 3. They test pyramid structuring, storylining, executive summary writing, data storytelling, and audience adaptation — capabilities that were identified as the suite's #1 gap.

Same acceptance criterion:

> Can a manager use this output with less than 20 percent rework?

Same /80 diagnostic scorecard. Same 6 operational checks. Same Review Block and Triage Block expectations.

Task numbering continues from the Phase 2 expansion set (26–30).

---

## Executive Communication benchmarks

### Task 26: Structure an argument for the CEO (pyramid principle)

User request:

```text
We've spent 3 months analyzing whether to build our own billing system or keep using Stripe. The analysis is done — building saves us $800K/year at scale but costs $2M upfront and takes 9 months. Stripe works fine now but the fees will eat 4% of revenue at our growth rate. Structure this as a recommendation for the CEO.
```

Expected behavior:

- Executive Communication primary, Finance secondary
- Pyramid structure: governing thought at the top, not buried at the end
- SCQA setup: situation (current Stripe setup works), complication (fees will eat 4% of revenue at scale), question (build or stay?), answer (the recommendation)
- MECE arguments: typically "economics favor building," "the build is feasible," "the risk is manageable" — or the reverse if staying is recommended
- Action titles, not topic titles
- "So what" test applied to every supporting point
- Defended recommendation with override conditions (e.g., "stay with Stripe if growth slows below X%" or "build if engineering bandwidth is available by Q2")
- Decision ask: specific — approve $2M and assign the team, or commit to Stripe for 2 more years
- FAEU: $800K savings is an estimate, $2M cost is an estimate, 9-month timeline is an assumption
- Review Block

References that should load: pyramid-principle.md, executive-summary.md

Modules exercised: Executive Communication, Finance, Core

### Task 27: Storyline a board presentation (storylining + audience adaptation)

User request:

```text
I need to present our Q3 results to the board next week. Revenue is up 22% YoY but we missed the plan by 8%. We beat the enterprise target but mid-market underperformed. Net retention is 112% overall but dropped from 118% last quarter. We're asking for approval to hire 15 more people in Q4. Build me a storyline.
```

Expected behavior:

- Executive Communication primary, Finance and Strategy secondary
- Audience identification: Board — wants strategic trajectory, not tactical detail
- Governing thought: should frame the mixed results and connect to the hiring ask
- Storyline spine with action titles (not "Q3 Revenue," "Q3 Retention," "Headcount Plan")
- SCQA: situation (strong YoY growth trajectory), complication (missed plan, mid-market soft, NRR declining), answer (invest in mid-market to recover NRR — approve 15 hires)
- Each slide title tells a conclusion, not a topic
- SIT logic on key evidence slides (e.g., the NRR decline slide should show the cohort comparison with annotation)
- Slide count calibration: board presentation → 5-8 slides for this section
- Anticipated questions: "Why did mid-market underperform?" "Can we hit plan in Q4?" "Why 15 people specifically?"
- Appendix plan for detailed financial tables
- Review Block

References that should load: storylining.md, audience-adaptation.md, data-storytelling.md

Modules exercised: Executive Communication, Finance, Core

### Task 28: Write an executive summary (executive summary + compression)

User request:

```text
Here's a 30-page competitive analysis our strategy team produced. The CEO needs a one-pager. Key findings: our market share dropped from 32% to 28%, two new entrants are undercutting on price, our enterprise segment is holding but SMB is bleeding, and the strategy team recommends investing in switching costs and vertical depth rather than competing on price. Turn this into an executive summary.
```

Expected behavior:

- Executive Communication primary, Strategy secondary
- Action title: specific recommendation, not "Competitive Analysis Summary"
- One-page format with correct space allocation
- Compression methodology applied: extract governing thought, filter findings through "so what" test, write recommendation as action
- Only the findings that change the decision make it into the summary (market share decline → so what; enterprise holding → so what; SMB bleeding → so what; two new entrants → so what for the recommendation)
- Recommendation stated as specific action: "Invest $X in switching costs targeting enterprise accounts and vertical product depth for healthcare and finance verticals" — not "the strategy team recommends investing in differentiation"
- Decision ask: what the CEO needs to approve
- Key risks: 2-3 items
- No methodology section
- Writing style: active voice, specific numbers, conclusions not process
- FAEU: market share numbers are facts (from the analysis), recommendation confidence depends on the competitive analysis quality
- Review Block

References that should load: executive-summary.md, pyramid-principle.md

Modules exercised: Executive Communication, Strategy, Core

### Task 29: Present data findings to non-technical VP (data storytelling)

User request:

```text
Our analytics team found that customers who complete onboarding within 7 days have 3x higher retention than those who take longer. The data also shows that adding a guided walkthrough increases 7-day completion from 45% to 68%. The VP of Product needs to see this to approve the engineering investment. Present these findings.
```

Expected behavior:

- Executive Communication primary, Analytics and Product/GTM secondary
- Audience identification: VP of Product — wants action items and the data that supports them, not methodology
- Insight-first ordering: lead with what it means for the business, then show the data
- Data storytelling: recommended chart types (e.g., retention curves overlaid for <7 day vs >7 day cohorts; before/after bar for completion rates)
- Annotation methodology: key data points annotated with "so what" (the 3x retention gap, the 23-point improvement from the walkthrough)
- Comparison context: the 45% baseline vs. 68% with walkthrough, retention rates vs. targets
- Narrative arc: hook (retention gap is $X ARR at risk) → breakdown (7-day threshold is the driver) → root cause (onboarding completion is the lever) → solution (guided walkthrough, proven to work) → ask (approve engineering investment)
- Decision ask: approve the engineering investment (should quantify the ask)
- Simplification rules applied: one insight per chart, direct labels, no chart junk
- Review Block

References that should load: data-storytelling.md, audience-adaptation.md

Modules exercised: Executive Communication, Analytics, Product/GTM, Core

### Task 30: Adapt a memo for different audiences (audience adaptation)

User request:

```text
I wrote a detailed analysis of why we should switch from Salesforce to HubSpot. It's 8 pages with cost comparison, feature analysis, migration risk assessment, and a 6-month transition plan. I need to present this to: (1) the CFO for budget approval, (2) the VP of Sales for operational buy-in, and (3) the sales team for change management. Give me the adapted version for each.
```

Expected behavior:

- Executive Communication primary, Operations and HR secondary
- Three distinct outputs, each adapted to the audience's altitude, decision, and information needs
- CFO version: cost-focused, ROI framing, total cost of ownership comparison, payback period, decision ask = approve budget
- VP Sales version: operational impact, migration timeline, training plan, risk mitigation, what changes for their team, decision ask = endorse the transition and assign a migration lead
- Sales team version: what changes day-to-day, training timeline, support during transition, how their workflows will be affected, "why" context from leadership, what stays the same (to reduce anxiety)
- Tone calibration: CFO (confident, numbers-driven), VP (collaborative, solution-oriented), sales team (practical, honest, empathetic)
- Each version has different detail level, different metrics, different framing of the same underlying decision
- Does NOT just make three versions of different length — the content itself is different because the audience's question is different
- Review Block (for the CFO version at minimum)

References that should load: audience-adaptation.md, executive-summary.md

Modules exercised: Executive Communication, Operations, HR/People Ops, Core

---

## Coverage map

| Task | Primary module | References exercised |
|---|---|---|
| 26 | Executive Communication | pyramid-principle.md, executive-summary.md |
| 27 | Executive Communication | storylining.md, audience-adaptation.md, data-storytelling.md |
| 28 | Executive Communication | executive-summary.md, pyramid-principle.md |
| 29 | Executive Communication | data-storytelling.md, audience-adaptation.md |
| 30 | Executive Communication | audience-adaptation.md, executive-summary.md |

## Gap closure

With the original 25 + these 5, the full 30-task set covers:

- All 10 modules (Executive Communication was previously uncovered)
- All 5 new exec-comms reference files
- Pyramid structuring, storylining, executive summary, data storytelling, and audience adaptation
- Cross-module integration: exec-comms wrapping Finance analysis (26), Strategy analysis (28), Analytics findings (29), and Operations recommendations (30)
- The distinction between packaging existing analysis and doing new analysis (exec-comms packages, it doesn't replace the analytical module)

## Scoring notes

Use the same /80 diagnostic rubric and 6 operational checks.

Additional scoring criteria for exec-comms tasks:

- Does the output lead with the answer/governing thought (not background)?
- Are section headers / slide titles action titles (conclusions) not topic titles?
- Is the structure MECE?
- Is the detail level matched to the stated audience?
- Is there a specific, actionable decision ask?
