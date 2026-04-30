# Cohort and Funnel Analysis

## Diagnostic principle

Cohort analysis answers "is performance changing over time for comparable groups?" Funnel analysis answers "where in the journey are we losing people?" Together they separate structural trends from stage-specific problems.

## Cohort analysis

### Cohort construction

A cohort is a group of users or customers defined by when they started (sign-up week, purchase month, onboarding quarter). The key rule: compare like with like. A January cohort measured at 90 days is only comparable to a February cohort also measured at 90 days.

### Retention curves

| Pattern | What it means | Likely cause |
|---|---|---|
| Steep early drop, then flattens | Normal — most products lose casual users early, then retain engaged ones | Focus on activation to reduce early drop |
| Steady decline with no flattening | Product is not finding long-term value for any segment | PMF concern — investigate whether any segment retains well |
| Recent cohorts worse than older ones | Quality of new users declining, or product/onboarding regression | Check acquisition channel mix, onboarding changes, or product regressions |
| Recent cohorts better than older ones | Improvements are working — product or onboarding is getting stronger | Validate that the improvement holds at longer time horizons |

### What to check in cohort analysis

1. **Cohort size:** Are cohorts large enough for the comparison to be meaningful?
2. **Channel mix:** Did the acquisition channel mix change between cohorts? A shift from organic to paid can explain retention changes without any product issue.
3. **Maturity matching:** Only compare cohorts at the same age (30-day, 60-day, 90-day). Do not compare a 90-day-old cohort's retention to a 30-day-old cohort's.
4. **Segment breakdown:** Check whether the cohort-level trend holds within key segments (plan type, company size, geography).

## Funnel analysis

### Funnel diagnosis methodology

1. **Map the stages:** Define each stage with a precise event (page view, button click, form submit, payment). Ambiguous stage definitions make diagnosis impossible.
2. **Measure stage-to-stage conversion:** Calculate the drop-off between each consecutive pair.
3. **Find the biggest drop:** The stage with the largest absolute or relative loss is usually the first place to investigate.
4. **Segment the drop:** Does the drop affect all users equally or concentrate in a specific source, device, plan, or user type?
5. **Diagnose the cause:** Use the drop pattern to generate hypotheses.

### Common funnel drop patterns

| Drop location | Likely causes | First investigation |
|---|---|---|
| Top of funnel (awareness → visit) | Targeting, messaging, channel mismatch | Check ad relevance, keyword intent, audience definition |
| Mid-funnel (visit → signup/trial) | Value proposition unclear, friction, trust gaps | Review landing page, CTA clarity, social proof |
| Activation (signup → first value) | Onboarding confusion, time-to-value too long | Map the first-run experience, check completion rates |
| Conversion (trial → paid) | Pricing, feature gaps, insufficient proof of value | Survey churned trials, check feature usage before conversion |
| Expansion (paid → upsell) | Unclear upgrade path, no perceived additional value | Check upgrade trigger visibility, segment by usage level |

### Handoff analysis

Many funnel drops occur at handoffs between teams or systems — marketing to sales, self-serve to assisted, free to paid. Check whether the handoff timing, communication, and experience are causing friction that neither team owns.

## Common mistakes

- Comparing cohorts at different maturity points and concluding performance changed
- Ignoring channel mix shifts when diagnosing cohort degradation
- Treating funnel stages as independent when a change at stage 1 (e.g., looser targeting) causes the drop at stage 3
- Averaging funnel conversion rates across segments that behave very differently
- Diagnosing a "conversion problem" when the real issue is traffic quality (the funnel is working, the inputs are wrong)

## Output standard

A cohort or funnel analysis should include: the cohort definition or funnel stages with precise event definitions, the observed pattern (table or curve), the segmentation that isolates the issue, ranked hypotheses for the cause, and the next test or analysis that would confirm the diagnosis.
