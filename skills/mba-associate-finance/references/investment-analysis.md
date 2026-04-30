# Investment Analysis

## Diagnostic principle

Investment analysis is a comparison problem under uncertainty: does this project create more value than the alternatives, given what we know and what we are assuming? The goal is not a precise number but a structured argument for or against, with visible assumptions and explicit conditions under which the recommendation flips.

## Investment evaluation lenses

Use multiple lenses to evaluate a project — no single metric tells the full story:

| Lens | What it measures | Best for |
|---|---|---|
| NPV | Total value created after discounting future cash flows to present value | Comparing projects of different sizes and durations |
| IRR | The discount rate at which NPV equals zero (implied return rate) | Quick comparison against hurdle rate or cost of capital |
| Payback period | Time required to recover the initial investment | Cash-constrained decisions; operational planning |
| Discounted payback | Payback adjusted for time value of money | More accurate than simple payback for longer-horizon projects |
| Strategic fit | How well the project aligns with company priorities and capabilities | Capturing value that financial metrics miss (learning, optionality, positioning) |
| Reversibility | How easily the investment can be unwound if assumptions are wrong | Risk management; favoring staged investments over all-in bets |

## NPV methodology

1. **Estimate incremental cash flows** for each year (typically 3-5 years). Include only cash flows that change because of this investment — not existing revenue or costs.
2. **Choose a discount rate.** Use WACC if the project matches the company's risk profile. Use a higher rate for riskier projects. State the rate as an assumption and show sensitivity.
3. **Calculate terminal value** if cash flows extend beyond the projection period (perpetuity growth method or exit multiple). Be cautious — terminal value often drives 50-70% of total NPV.
4. **Sum discounted cash flows** including the initial investment (negative cash flow at year 0).
5. **Interpret:** NPV > 0 means the project creates value above the cost of capital. NPV < 0 means it destroys value at the assumed discount rate.

Rule: never present a single NPV number. Always show the sensitivity on the top 2-3 assumptions.

## IRR limitations

IRR is useful as a quick hurdle-rate comparison but has known problems:

- It assumes cash flows are reinvested at the IRR itself, which is often unrealistic for high-IRR projects.
- Multiple IRRs can exist if cash flows change sign more than once (invest, earn, invest again).
- IRR favors smaller, shorter projects over larger, longer ones that create more total value.
- Use NPV as the primary decision metric; use IRR as a supplementary check.

## Payback variants

| Variant | Calculation | Use when |
|---|---|---|
| Simple payback | Investment / annual cash flow | Quick screening; cash-constrained decisions |
| Discounted payback | Investment / discounted annual cash flow | When payback exceeds 2 years and time value matters |
| Cumulative payback | Track cumulative cash flows until they turn positive | When cash flows vary significantly year to year |

A payback period exceeding the expected useful life of the investment is a red flag. Payback alone does not measure total value created — a project with a 1-year payback that generates nothing afterward is not necessarily better than a 3-year payback that generates returns for 10 years.

## Build-vs-buy framing

Many investment decisions are really build-vs-buy-vs-partner decisions. Evaluate all three:

- **Build:** Higher upfront cost, full control, longer time to value. Justified when the capability is core and differentiated.
- **Buy (acquire or license):** Faster to market, lower customization, ongoing cost. Justified when the capability is important but not a core differentiator.
- **Partner:** Lowest commitment, least control, fastest to test. Justified when the market is uncertain and reversibility matters.

## What must be true

For any investment recommendation, state these assumptions explicitly:

- **Revenue or savings assumption:** What volume, price, or cost reduction is the business case built on?
- **Margin assumption:** What is the incremental margin on the new revenue or savings?
- **Cost assumption:** What is the total implementation cost, including internal resources, opportunity cost, and ongoing operating cost?
- **Timing assumption:** When do cash flows begin? What could delay them?
- **Adoption assumption:** If the investment requires customer or internal adoption, what adoption rate is assumed?

## Sensitivity analysis

Identify the 1-2 variables that most change the NPV or payback, and show the range:

```text
Variable             Bear case    Base case    Bull case    NPV impact
Adoption rate        40%          65%          85%          High — flips NPV negative below 45%
Implementation cost  $2.5M        $2.0M        $1.8M        Medium
Revenue per user     $80/mo       $100/mo      $120/mo      Medium
Discount rate        12%          10%          8%           Low — NPV stays positive in all cases
```

State the breakeven point: "The project breaks even at an adoption rate of 45%. Below that, NPV is negative."

## Common mistakes

- Treating NPV as a precise prediction rather than a structured estimate under assumptions
- Using IRR as the sole decision metric without checking whether NPV tells a different story
- Ignoring opportunity cost — the investment should be compared against the next-best alternative use of the capital, not against doing nothing
- Underestimating implementation cost and timeline (the "planning fallacy" — projects typically cost more and take longer than estimated)
- Double-counting benefits: if the same revenue improvement appears in both the marketing budget and the investment case, it is counted twice
- Ignoring cannibalization: new product revenue that comes partly from existing product customers is not fully incremental

## Output standard

An investment analysis should include: the decision framed as a comparison (invest vs alternative), NPV and/or payback with stated discount rate and time horizon, the "what must be true" assumption table, sensitivity on the top 2-3 variables with breakeven points, strategic fit and reversibility assessment, the recommended action with override conditions, and escalation to Finance for capital commitments above the associate's authority.
