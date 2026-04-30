# Example: Storylining a Retention Presentation

## User request

```text
I need to present our Q3 retention analysis to the VP of Product. Build me a storyline for a 15-minute presentation. We found that retention dropped from 93% to 88%, the problem is concentrated in mid-market accounts, and the root cause is onboarding completion dropped after we changed the pricing tiers.
```

## Expected output outline

1. Triage: Executive Communication primary (building a storyline), Analytics secondary (retention data).
2. Audience identification: VP of Product — wants action items, trade-offs, and enough data to make a resourcing decision. Does not need board-level strategic framing or IC-level methodology.
3. Governing thought: "Mid-market retention dropped to 88% due to onboarding failure after the pricing change — invest $400K in onboarding redesign to recover by Q1."
4. Storyline spine (action titles, not topic titles):

```text
1. [SITUATION] Q2 retention was 93%, on target and stable across segments
2. [COMPLICATION] Q3 retention dropped to 88% — concentrated in mid-market, not enterprise
3. [ANSWER] Onboarding redesign targeting mid-market recovers retention by Q1
4. [Argument 1] The 5-point drop is entirely mid-market — enterprise retention held at 95%
5.   Mid-market 30-day retention fell from 91% to 82% while enterprise stayed flat
6.   New mid-market cohorts are churning 2x faster than pre-pricing-change cohorts
7. [Argument 2] Root cause is onboarding — completion dropped from 78% to 51% after pricing change
8.   New tier structure routes mid-market to a self-serve flow that lacks guided setup
9.   Mid-market accounts that complete onboarding retain at 94% — the product works, the path to value is broken
10. [Argument 3] Onboarding redesign pays back in 4 months
11.  Estimated $2.4M ARR at risk if current trajectory continues
12.  Proposed investment: $400K for dedicated mid-market onboarding flow, 8-week build
13. [Next steps] Approve budget and assign 2 engineers by end of this week
14. [Decision ask] $400K investment + 2 engineers for 8 weeks
```

5. SIT logic on key evidence slides (e.g., slide 5):
   - Title (Therefore): "New mid-market cohorts churn 2x faster than pre-pricing-change cohorts"
   - Body (Situation): Cohort retention curves — pre-change and post-change overlaid
   - Annotation (Implication): Arrow at month 3 divergence: "Post-change cohorts drop below 80% by month 3"
6. Anticipated questions for VP:
   - "Can we fix this without a full redesign?" (Answer: quick fix is adding guided setup wizard — reduces scope to 4 weeks but only recovers ~60% of the gap)
   - "What's the impact on the Q4 roadmap?" (Answer: 2 engineers for 8 weeks means Feature X slips to Q1)
7. Appendix plan: detailed cohort data, pricing tier comparison, full retention waterfall.
8. Review Block.

## What makes this a good storyline

- Spine reads as a complete narrative — you understand the full argument from titles alone
- Every slide title is an action title (conclusion) not a topic title
- 14 slides for a 15-minute presentation — appropriately paced
- Data storytelling: charts annotated with insight, not just displayed
- Audience-calibrated: VP gets action items and trade-offs, not board-level strategy or IC-level methodology
- Decision ask is concrete: $400K, 2 engineers, 8 weeks
