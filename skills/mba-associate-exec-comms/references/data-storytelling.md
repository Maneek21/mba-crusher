# Data Storytelling

## Diagnostic principle

Data storytelling is the discipline of turning analysis into narrative. The most common failure is presenting data without interpretation — showing a chart and expecting the audience to draw the conclusion. The analyst's job is to extract the insight and present the data as evidence for that insight, not to display the data and hope the audience figures it out.

## The insight-first rule

Every data point presented to an executive audience must follow this order:

1. **Insight** (what the data means — the action title or headline)
2. **Evidence** (the chart, table, or number that proves it)
3. **Implication** (what this means for the decision)

**Wrong order:** "Here's our Q3 retention data. [chart] As you can see, it's declining."
**Right order:** "Q3 retention dropped to 88%, driven by mid-market churn. [chart showing the segment breakdown] This means our onboarding redesign should prioritize mid-market accounts."

The wrong order makes the audience do the work. The right order does the work for them.

## Chart selection

Choose the chart type based on what relationship you're showing, not what looks visually interesting:

| Relationship | Best chart type | Why | Avoid |
|---|---|---|---|
| Comparison across categories | Horizontal bar | Easy to read, labels are legible, natural ranking | Pie chart (hard to compare similar-sized slices) |
| Change over time | Line chart | Shows trends, inflection points, and trajectory | Bar chart for >8 time periods (too crowded) |
| Part-of-whole | Stacked bar or treemap | Shows composition and relative size | Pie chart with >5 slices (unreadable) |
| Correlation | Scatter plot | Shows relationship between two variables | Line chart (implies causation and time) |
| Distribution | Histogram or box plot | Shows spread, central tendency, outliers | Bar chart (shows counts, not distribution shape) |
| Single number (KPI) | Big number with context | Immediate comprehension | Chart (overcomplicates a single metric) |
| Flow or process | Waterfall or Sankey | Shows how a total breaks down through stages | Pie chart (can't show sequence) |

### The pie chart rule

Avoid pie charts in executive communication. Use them only when showing 2-3 slices where one dominates (e.g., 70/20/10 split) and the audience needs to see that one category is the majority. For anything more complex, a horizontal bar chart is more readable.

## Annotation methodology

An unannotated chart is an unfinished chart. Annotations are how you embed the insight directly into the visual:

| Annotation type | When to use | Example |
|---|---|---|
| Callout arrow | Highlight a specific data point that matters | Arrow pointing to the Q3 dip: "Mid-market churn spike — 3x the rate of enterprise" |
| Reference line | Show a target, threshold, or benchmark | Horizontal line at 92%: "Target retention rate" |
| Shaded region | Highlight a time period or range | Shaded area over Q2-Q3: "Post-pricing-change period" |
| Data label on key points | Emphasize specific values without making the audience estimate from the axis | "88%" directly on the Q3 data point |
| Trend line or slope | Show the direction and rate of change | Dotted trend line extending into Q4: "If current trend continues" |

### Annotation rules

1. **Annotate the insight, not the data.** Don't label every data point — label the 1-2 points that support your argument.
2. **Annotations replace the need for a paragraph of explanation.** If you find yourself writing "As shown in the chart above..." the chart needs better annotation, not a paragraph.
3. **Use color to direct attention.** Highlight the data series that matters in a strong color; gray out everything else. The audience's eye goes to the color first.

## The comparison principle

Data gains meaning through comparison. A number without context is just a number.

| Comparison type | What it provides | Example |
|---|---|---|
| vs. prior period | Trend direction | "Retention dropped from 93% to 88% QoQ" |
| vs. target/plan | Performance against expectation | "5 points below the 93% target" |
| vs. benchmark | External context | "Industry median is 90%; we're now below median" |
| vs. segment | Where the problem or opportunity lives | "Enterprise retention is 95%; mid-market is 82%" |
| vs. cohort | Whether the underlying behavior is changing | "Q1 cohort retained at 91% at month 6; Q3 cohort retained at 84%" |

**Rule:** Every metric in an executive presentation needs at least one comparison. "Revenue is $12M" is meaningless. "Revenue is $12M, 8% above plan and 22% above Q3 last year" tells the audience whether to celebrate or worry.

## Simplification rules

Executive audiences have limited time and attention. Simplify without distorting:

| Rule | What it means | Example |
|---|---|---|
| One insight per chart | Each chart makes one point. If a chart makes two points, split it. | Don't put revenue trend and margin trend on the same chart unless the relationship between them IS the insight |
| Remove chart junk | No gridlines unless they aid reading, no 3D effects, no decorative elements | Every pixel should encode data or aid comprehension |
| Round aggressively | $11.8M, not $11,847,392. Executives think in orders of magnitude. | Exception: when the precise number matters (headcount, contract value) |
| Limit data series | 2-3 series maximum per chart. If you need more, split into multiple charts or use small multiples. | A line chart with 8 lines is unreadable |
| Label directly | Put labels on the data, not in a separate legend. Legends force the eye to jump back and forth. | Put "Enterprise" and "Mid-market" at the end of their respective lines |

## Narrative arc for data presentations

When presenting multiple data points that build an argument, sequence them as a narrative:

1. **Hook:** The one number that creates urgency or surprise ("Retention dropped 5 points this quarter")
2. **Breakdown:** Where the problem lives ("The drop is concentrated in mid-market accounts acquired after the pricing change")
3. **Root cause:** Why it's happening ("Onboarding completion for mid-market dropped from 78% to 51%")
4. **Implication:** What it means if unaddressed ("At current trajectory, this costs $2.4M in ARR by year-end")
5. **Recommendation:** What to do ("Invest $400K in onboarding redesign targeting mid-market, launching by Jan 15")

This follows the SCQA structure from the pyramid principle — the data tells a story with tension and resolution.

## Common mistakes

- Showing data without interpretation — the audience sees a chart but doesn't know what to conclude
- Leading with methodology ("We pulled data from three sources and ran a cohort analysis...") instead of the insight — executives care about what you found, not how you found it
- Too many charts — a 20-slide deck with 18 charts is a data dump, not a story. Select the 5-6 charts that prove the argument.
- No comparison context — a number without a benchmark, trend, or target is meaningless
- Overcomplicating the visual — a simple bar chart with one annotation communicates faster than a multi-layered dashboard
- Annotating everything instead of the insight — the audience doesn't know where to look when every data point is highlighted

## Output standard

Data storytelling output should include: the insight stated first (action title), the chart or visual that proves it (selected for the right relationship type), annotations that embed the "so what" directly in the visual, comparison context (at least one of: vs. prior, vs. plan, vs. benchmark, vs. segment), and the implication for the decision. Every chart should be readable in under 10 seconds.
