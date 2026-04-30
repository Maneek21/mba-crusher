# Market Analysis

## Diagnostic principle

Market analysis answers: how big is the opportunity, who specifically are we targeting, and is the market structure favorable? The most common failure is top-down sizing that produces large numbers but no actionable insight. A useful market analysis connects size to segments to strategy — it tells you not just how big the market is but where to compete and where not to.

## Market sizing methodology

### Top-down vs bottom-up

| Approach | How it works | When to use | Weakness |
|---|---|---|---|
| Top-down | Start with total industry revenue, narrow by filters (geography, segment, product type) to reach addressable market | Quick orientation; useful for investor decks and initial scoping | Every filter is an assumption — small errors compound into wildly wrong numbers |
| Bottom-up | Count the number of potential customers × what each would pay × realistic penetration rate | Operational planning; pricing decisions; go-to-market resourcing | Requires data on customer count and willingness to pay, which may not exist for new markets |
| Triangulated | Do both and reconcile the difference | Any serious sizing exercise | More work, but the gap between top-down and bottom-up reveals your biggest assumption |

**Rule:** Always present bottom-up alongside top-down. If the two differ by more than 3x, investigate which assumptions are wrong.

### TAM / SAM / SOM — with methodology

| Level | Definition | How to calculate | Common error |
|---|---|---|---|
| TAM (Total Addressable Market) | Total revenue if you captured 100% of the market for your product category | Industry reports + adjust for product category scope. Or: total potential customers × average annual revenue per customer. | Using TAM from a different product category ("the HR software market is $30B" when you sell a niche compliance tool) |
| SAM (Serviceable Addressable Market) | The portion of TAM you can actually reach with your current product, channels, and geography | TAM filtered by: segments you serve, geographies you operate in, price points compatible with your offering | Not filtering aggressively enough — SAM should be genuinely reachable, not aspirational |
| SOM (Serviceable Obtainable Market) | The realistic share of SAM you can capture in the planning horizon (1-3 years) | SAM × realistic market share based on competitive position, go-to-market capacity, and category maturity | Assuming 10-20% share in a market where the leader has 40% and you have no brand — realistic SOM for a new entrant is often 1-5% in Year 1 |

### Worked bottom-up sizing example

**Product:** Project management tool for mid-market SaaS companies (50-500 employees)

| Step | Calculation | Number |
|---|---|---|
| Total mid-market SaaS companies in the US | Industry database count | 12,000 |
| × % that use a PM tool (penetration rate) | Survey data: 70% | 8,400 |
| × % reachable through our channels (SAM filter) | We sell through content + PLG, reaching ~40% | 3,360 |
| × average annual contract value | $8,000/year based on pricing model | — |
| = SAM | 3,360 × $8,000 | $26.9M |
| × realistic Year 1 share (SOM) | 2% (new entrant, no brand) | $538K |

This produces a number that's operationally useful — you can work backward from $538K to determine how many leads, demos, and conversions you need.

## Segmentation methodology

Segments are useful only if they lead to different strategies. A segment that gets the same message, same channel, and same product as every other segment isn't a segment — it's a label.

### Segmentation criteria

| Criterion | What it measures | Why it matters for strategy |
|---|---|---|
| Need intensity | How acute is the problem for this segment? | High-need segments convert faster and pay more — prioritize them |
| Willingness to pay | What is this segment's price sensitivity? | Determines pricing strategy and which segments are profitable |
| Accessibility | Can you reach this segment through available channels? | A large segment you can't reach is not an opportunity — it's a fantasy |
| Growth trajectory | Is this segment growing, stable, or shrinking? | Growing segments are more forgiving of mistakes; shrinking segments are zero-sum |
| Competitive intensity | How many alternatives does this segment have? | Low-competition segments offer higher margins and faster adoption |
| Strategic fit | Does serving this segment build capabilities that help with other segments? | Segments that create compounding advantages are worth more than their direct revenue |

### Segment prioritization

After scoring segments, force-rank them. The output is not "we serve everyone" but "we lead with Segment A, expand to Segment B in Q3, and deliberately ignore Segment C for now." If you can't name a segment you're NOT pursuing, you haven't segmented.

## Market maturity assessment

Market maturity determines strategy — what works in a growth market fails in a mature one:

| Stage | Characteristics | Strategy implication | Key risk |
|---|---|---|---|
| Emerging | Few competitors; category undefined; buyers need education; no established purchasing criteria | Invest in category creation and education; define the buying criteria in your favor; tolerate low conversion while the market learns | The market may not materialize — education cost is high and payoff is uncertain |
| Growth | Market is validated; multiple competitors entering; buyers have budget but are choosing vendors | Capture share fast — invest in distribution, sales, and brand; compete on product completeness and go-to-market execution | Over-investing in a market that plateaus earlier than expected |
| Mature | Market leaders established; growth has slowed; buyers have strong preferences and switching costs | Differentiate on vertical depth, price, or experience; defend margins; expand through adjacencies | Competing on features in a market where switching costs protect incumbents |
| Declining | Market is shrinking (tech shift, regulation, buyer behavior change) | Harvest cash, reduce investment, find the "next curve," or exit | Investing in a market that's disappearing — the returns decline faster than the cost structure adjusts |

## Common mistakes

- Using TAM as the headline number when SAM or SOM is what matters for planning — TAM impresses, SOM plans
- Top-down sizing without bottom-up validation — the numbers look big but aren't grounded in actual customer counts and pricing
- Segmenting by demographics without checking that segments actually behave differently — if all segments buy the same way, the segmentation is useless
- Ignoring competitive intensity when sizing the opportunity — a $1B market with an entrenched monopolist and high switching costs is not a $1B opportunity
- Treating market maturity as fixed when it shifts — COVID moved several markets from mature to growth overnight; AI is doing the same now
- Not naming which segments to ignore — resource allocation requires saying no, not just saying yes to everything

## Output standard

A market analysis should include: the sizing (TAM/SAM/SOM) with methodology visible (top-down and bottom-up), the segmentation with criteria and prioritization (which segments to pursue, in what order, and which to ignore), the market maturity assessment with strategy implications, the key assumptions and what would change the analysis if they're wrong, and the "so what" — what this analysis means for go-to-market prioritization, pricing, and resource allocation.
