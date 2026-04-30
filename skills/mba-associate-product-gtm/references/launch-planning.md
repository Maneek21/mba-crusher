# Launch Planning

## Diagnostic principle

A launch is not an event — it is a sequence of readiness gates, each of which must pass before advancing. Most launch failures come from skipping a gate (shipping before support is ready, scaling before the message is validated) or conflating two different launch types. Diagnose which type of launch you're running and what must be ready before go.

## Learning launch vs revenue launch

| Dimension | Learning launch | Revenue launch |
|---|---|---|
| Primary objective | Validate assumptions, gather market signal | Hit revenue or adoption targets |
| Audience | Narrow segment, early adopters, design partners | Broad target market or defined ICP |
| Success metric | Activation rate, retention, qualitative feedback, Sean Ellis signal | Revenue, pipeline, market share, conversion rate |
| Acceptable failure mode | Product doesn't resonate — pivot or iterate | Underperformance against target — investigate and optimize |
| Scale | Intentionally limited (50-200 users, 1 geography, 1 channel) | Full GTM motion |
| Reversibility | High — can pull back without brand damage | Lower — market has expectations, competitors react |

The most common launch mistake is running a revenue launch when you should be running a learning launch. If PMF is unproven, retention curve shape is unknown, or the ICP is assumed rather than validated, run a learning launch first.

## Three readiness gates

Every launch should pass three gates. Evaluate each independently:

### Gate 1: Product readiness
- Core use case works reliably for the target segment
- Critical bugs and data-loss risks are resolved
- Performance meets user expectations (load time, reliability)
- The "first value moment" is reachable within the expected time window (minutes for self-serve, days for enterprise)

### Gate 2: Market readiness
- Target segment is defined and reachable through available channels
- Core message is tested (at minimum: landing page conversion, ad click-through, or sales pitch feedback)
- Proof elements exist (case study, pilot results, data, or credible social proof)
- Pricing is validated or explicitly labeled as provisional
- Competitive positioning is clear — you know what you're saying and what you're NOT claiming

### Gate 3: Operational readiness
- Sales or self-serve onboarding flow is functional
- Support team is briefed and staffed for expected volume (plan for 2-3x the optimistic estimate)
- Documentation, help content, and FAQs exist for the most common questions
- Internal teams (CS, sales, marketing, engineering) are aligned on timeline, messaging, and escalation paths
- Measurement infrastructure is in place — you can track the metrics that determine success

A gate that is not ready is a launch risk, not a launch blocker — but the team must consciously accept the risk rather than discovering it post-launch.

## Launch phasing

| Phase | Purpose | Advance when |
|---|---|---|
| Soft launch (alpha/beta) | Test core experience with friendly users. Find critical issues. | Core use case works. First users retain or give clear feedback. No catastrophic failures. |
| Controlled expansion | Widen to target segment through 1-2 channels. Validate message and conversion. | Activation and retention metrics meet thresholds. Support can handle volume. Conversion rate is within 70% of target. |
| Full launch | Open to full market. Scale marketing and sales. | Unit economics are validated. Operational systems handle volume. Message-market fit is confirmed across channels. |

Do not skip phases unless you have strong evidence from prior launches in this market. Each phase generates data that de-risks the next.

## Launch risk classification

| Risk category | Examples | Mitigation |
|---|---|---|
| Product risk | Core feature breaks under load; edge cases cause data loss | Load testing, staged rollout, feature flags, rapid rollback plan |
| Market risk | Message doesn't resonate; target segment doesn't activate | A/B test messaging pre-launch; start with narrow segment and validate |
| Operational risk | Support overwhelmed; onboarding bottleneck; billing errors | Staff to 2-3x expected volume; dry-run onboarding; test billing flow end-to-end |
| Competitive risk | Competitor launches similar product same week; price undercut | Monitor competitive signals; have contingency messaging ready |
| Timing risk | Market event, holiday, or internal dependency delays launch | Build 1-2 week buffer; define a hard launch window and a soft fallback date |

## Common mistakes

- Treating the launch date as the goal instead of launch readiness — shipping on time to an unready market wastes the moment
- Running a full GTM launch before learning launch data confirms PMF and message-market fit
- Not staffing support for peak post-launch volume — the first 48 hours set the tone for user experience
- Launching to "everyone" instead of a defined segment — broad launches dilute signal and make it impossible to diagnose what worked
- Skipping measurement setup — if you can't track activation, retention, and conversion from day one, you can't iterate
- Announcing internally before external readiness is confirmed — creates pressure to ship before gates are passed

## Output standard

A launch plan should include: the launch type (learning vs revenue), the three readiness gates with pass/fail assessment, the phasing plan with advancement criteria, the risk classification with mitigations, the measurement plan (what metrics, what thresholds, what review cadence), and escalation to Product/GTM leadership for any gate that is not ready but the team proposes to proceed anyway.
