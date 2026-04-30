# Unit Economics

## Diagnostic principle

Unit economics answers a single question: does acquiring and serving one customer create more value than it costs? If the answer is no, growth makes the problem worse, not better. Every unit economics analysis should separate the "does it work today?" question from the "will it work at scale?" question.

## Core metrics

| Metric | Definition | Watch out for |
|---|---|---|
| CAC (Customer Acquisition Cost) | Total sales and marketing spend / new customers acquired | Blended CAC hides channel-level differences |
| LTV (Customer Lifetime Value) | Revenue per customer × gross margin × average lifespan | Sensitive to churn assumptions — small changes in retention dramatically change LTV |
| Payback period | Months until cumulative gross margin from a customer equals CAC | Ignores time value of money; use for operational planning, not investment decisions |
| Contribution margin | Revenue − direct variable costs (COGS + direct support + direct infrastructure) | Often confused with gross margin; contribution margin includes all variable costs, not just COGS |
| LTV:CAC ratio | LTV / CAC | Industry rule of thumb: >3x is healthy, <1x is unsustainable, 1-3x depends on growth stage and capital efficiency |

## Blended vs channel CAC

Blended CAC (total spend / total customers) obscures critical information. Always break down by channel:

```text
Channel        Spend      Customers    CAC
Organic        $0         400          $0
Paid Search    $80,000    200          $400
Paid Social    $60,000    100          $600
Outbound       $120,000   50           $2,400
Blended        $260,000   750          $347
```

The blended CAC of $347 looks healthy. But outbound CAC is $2,400 — which may or may not be justified by higher LTV from those customers. Always check whether high-CAC channels produce higher-LTV customers.

## LTV calculation methods

| Method | When to use | Limitation |
|---|---|---|
| Simple LTV: ARPU × gross margin × (1 / churn rate) | Early stage, limited data, quick estimates | Assumes constant churn and revenue — often overstates |
| Cohort-based LTV: Sum actual revenue by cohort over observed lifespan, then project | Sufficient historical data (12+ months) | Projection beyond observed data is still an assumption |
| Discounted LTV: Cohort-based but discounted at cost of capital | Investment decisions, payback comparisons | Adds complexity; use when comparing against capital allocation alternatives |

Rule: if the LTV calculation assumes retention that has not been observed for that duration, label it as a projection and show the sensitivity.

## Contribution margin waterfall

For subscription or recurring businesses, build the contribution margin per customer from the top:

```text
Revenue per customer/month:       $100
- COGS (hosting, infrastructure):  -$15
= Gross margin:                    $85
- Direct support cost:              -$10
- Direct onboarding cost (amortized): -$5
= Contribution margin:             $70  (70%)
```

This is the margin that matters for unit economics. Operating expenses (G&A, R&D, marketing overhead) sit above the unit level and are not included.

## Payback period methodology

Payback = CAC / (monthly contribution margin per customer).

For businesses with usage-based or expansion revenue, payback accelerates over time — use the cumulative contribution margin curve rather than a simple division.

A payback period longer than the average customer lifespan means the business loses money on each customer. A payback period longer than 18 months in a venture-backed context usually requires either very high retention or a strong expansion revenue thesis.

## Common mistakes

- Using optimistic retention assumptions without observed cohort data to support them
- Mixing gross margin and contribution margin — reporting unit economics on gross margin overstates profitability by excluding variable costs like support
- Treating blended CAC as representative when one channel dominates spend and another dominates customer volume
- Ignoring servicing costs (support, implementation, customer success) that scale with customer count
- Calculating LTV:CAC ratio with simple LTV while using fully loaded CAC — the numerator and denominator should use consistent cost definitions
- Assuming unit economics improve at scale without evidence — some costs (support, infrastructure) scale linearly with customers

## Output standard

A unit economics summary should include: CAC by channel (not just blended), LTV with the method and assumptions stated, LTV:CAC ratio, payback period, contribution margin waterfall, the sensitivity on the highest-impact variable (usually churn or CAC), segment-level differences if known, and the implication for growth investment or pricing.
