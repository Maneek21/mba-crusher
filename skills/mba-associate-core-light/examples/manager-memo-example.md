# Example: Manager Memo

## User request

```text
This campaign is underperforming. Can you diagnose it?
```

## Output pattern

```text
Subject: Initial diagnosis of campaign underperformance

Context:
The campaign is underperforming relative to expected registrations.

Question:
Where is the campaign breaking, and what should we test first?

Key finding:
The most likely issue is not overall reach but message-market fit or landing page conversion. We need funnel-stage data to confirm.

Analysis:
1. If impressions are low, the issue is reach or targeting.
2. If clicks are low, the issue is creative, audience relevance, or offer.
3. If clicks are high but registrations are low, the issue is landing page, proof, value proposition, or friction.
4. If registrations are high but attendance is low, the issue is commitment, timing, or reminder cadence.

Recommendation:
Pull funnel data by channel and run two tests: one message-angle test and one landing-page proof/friction test.

REVIEW BLOCK
1. Decision needed: Confirm whether to diagnose by funnel stage before changing campaign spend.
2. Key assumptions: Current tracking is accurate; audience targeting is unchanged; campaign goal is registrations.
3. Confidence level: Medium because the diagnosis depends on missing funnel data.
4. Risks or watchouts: We may misdiagnose the issue if traffic quality differs by channel.
5. Escalation needed: None.
6. Next action: Pull impressions, CTR, landing conversion, and registration completion by channel.
```
