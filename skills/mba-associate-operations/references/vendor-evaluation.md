# Vendor Evaluation

## Diagnostic principle

Vendor evaluation is a total-cost-of-ownership decision, not a purchase-price comparison. The cheapest vendor often becomes the most expensive when you include implementation, switching costs, operational overhead, and risk. The goal is to select the vendor that minimizes total cost and risk over the expected relationship duration, not the one with the lowest line-item price.

## Total Cost of Ownership (TCO)

TCO captures all costs across the vendor lifecycle:

| Cost category | What to include | What people miss |
|---|---|---|
| Acquisition costs | License/subscription fees, setup fees, procurement process time, legal review | Internal time spent evaluating — if you're comparing 7 vendors, the evaluation itself is expensive |
| Implementation costs | Integration engineering, data migration, configuration, training, parallel-run period | Opportunity cost — what the team ISN'T building while they're integrating |
| Operating costs | Ongoing subscription, per-seat or usage fees, maintenance, support tier costs | Overage charges, price escalation at renewal, costs that scale with usage |
| Switching costs | Data export, re-integration, retraining, productivity dip during transition | Contractual lock-in (multi-year terms, exit fees), data portability limitations |
| Risk costs | Vendor failure/acquisition probability, security incident exposure, compliance gaps | Concentration risk if this vendor also powers other critical systems |

### TCO worked example

| Cost element | Vendor A | Vendor B |
|---|---|---|
| Annual license | $48,000 | $36,000 |
| Implementation (one-time) | $15,000 | $45,000 |
| Annual support (Tier 2) | Included | $12,000 |
| Integration engineering (internal, one-time) | 2 weeks ($20,000) | 6 weeks ($60,000) |
| Estimated switching cost if we leave after 2 years | $30,000 | $80,000 |
| **2-year TCO** | **$161,000** | **$249,000** |
| **3-year TCO** | **$209,000** | **$297,000** |

Vendor B's lower license price is overwhelmed by implementation and switching costs. This is the most common vendor evaluation mistake — the lowest sticker price loses on TCO.

## Weighted scoring framework

For decisions involving multiple stakeholders and criteria, use weighted scoring:

| Criterion | Weight | How to assess |
|---|---|---|
| Functional fit | 25-30% | Does the product solve the stated requirements? Demo against your use cases, not their standard demo. Score on "must-have" features first. |
| TCO | 20-25% | Full lifecycle cost per the TCO framework above |
| Implementation risk | 15-20% | Time to value, integration complexity, dependency on vendor professional services, reference checks on implementation experience |
| Reliability / performance | 10-15% | SLA terms, uptime history, performance benchmarks, incident response track record |
| Vendor viability | 5-10% | Financial stability, customer concentration, roadmap alignment, acquisition risk |
| Support quality | 5-10% | Response times, escalation paths, dedicated vs pooled support, self-service resources |
| Security / compliance | Pass/fail | SOC 2, GDPR, HIPAA, or whatever your requirements mandate — this is a gate, not a weighted criterion |

### Scoring method

Score each vendor 1-5 on each criterion. Multiply by weight. The total is a comparison tool, not a decision — a vendor that scores highest overall but fails security/compliance is still disqualified.

| | Weight | Vendor A | Vendor B | Vendor C |
|---|---|---|---|---|
| Functional fit | 30% | 4 (1.2) | 5 (1.5) | 3 (0.9) |
| TCO | 25% | 4 (1.0) | 2 (0.5) | 5 (1.25) |
| Implementation risk | 20% | 3 (0.6) | 4 (0.8) | 3 (0.6) |
| Reliability | 15% | 4 (0.6) | 4 (0.6) | 3 (0.45) |
| Vendor viability | 10% | 3 (0.3) | 5 (0.5) | 2 (0.2) |
| **Weighted total** | | **3.7** | **3.9** | **3.4** |

Vendor B scores highest but has the worst TCO. The decision depends on whether functional fit advantage justifies the cost premium — that's the tradeoff the evaluation note should make explicit.

## Reference check methodology

Vendor-provided references are curated — they'll always be positive. Maximize value by:

1. **Ask for references matching your profile.** Same industry, similar size, similar use case. A reference from a 10,000-person enterprise is irrelevant if you're a 50-person startup.
2. **Ask implementation questions, not satisfaction questions.** "How long did implementation actually take vs. the estimate?" "What surprised you?" "What would you do differently?"
3. **Ask about support under stress.** "Describe a time something broke. How did the vendor respond? How long to resolution?"
4. **Ask the dealbreaker question.** "Knowing what you know now, would you choose this vendor again? Why or why not?"
5. **Back-channel when possible.** Ask your network for unscripted opinions from actual users, not the reference contact the vendor hand-picked.

## Build vs. buy vs. partner

Before evaluating external vendors, confirm that buying is the right path:

| Option | Choose when | Avoid when |
|---|---|---|
| Build in-house | The capability is a core differentiator; you need deep customization; the market has no adequate solution | You're building commodity infrastructure; engineering bandwidth is already constrained |
| Buy (vendor) | The capability is table-stakes, not a differentiator; proven vendors exist; time-to-value matters | Vendor lock-in is unacceptable for a core system; no vendor fits your requirements without heavy customization |
| Partner / outsource | You need the capability temporarily or intermittently; a partner has specialized expertise you lack | The capability is long-term critical and you're creating a permanent dependency |

## Common mistakes

- Comparing vendors on sticker price instead of TCO — the cheapest license is often the most expensive relationship
- Evaluating too many vendors — 3-4 serious candidates is optimal. More than 5 exhausts the team and delays the decision without improving it.
- Letting the vendor control the demo — they show their strengths, not your use cases. Run the evaluation against YOUR scenarios.
- Ignoring switching costs — the most dangerous vendor lock-in is the one you don't quantify until you try to leave
- Weighting all criteria equally — if functional fit is make-or-break, give it 30%. If cost is the primary constraint, weight TCO higher. Equal weights produce mushy results.
- Not involving end users in evaluation — the people who use the tool daily catch usability issues that leadership and procurement miss

## Output standard

A vendor evaluation should include: the requirements (must-have vs nice-to-have), the TCO analysis for each finalist, the weighted scorecard with scores and rationale per criterion, the reference check findings, the build-vs-buy-vs-partner justification (if applicable), the recommended vendor with the key tradeoff explained, risks of the chosen vendor with mitigations, and items requiring procurement or legal review before signing.
