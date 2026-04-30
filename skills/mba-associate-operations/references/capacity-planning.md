# Capacity Planning

## Diagnostic principle

Capacity planning answers: can the system handle the demand it will face, with enough buffer to absorb variability? Most capacity failures come not from average demand exceeding average capacity, but from variability spikes hitting a system with no buffer. Plan for variability, not just averages.

## Core capacity math

**Utilization rate** = actual throughput / maximum capacity.

| Utilization | What happens | Rule of thumb |
|---|---|---|
| Below 70% | Underutilized — possible overstaffing or low demand | Acceptable if demand is growing or variable |
| 70-85% | Healthy operating range — enough buffer for variability | Target zone for most operations |
| 85-95% | Danger zone — small demand spikes cause delays, queues build, quality drops | Trigger for capacity expansion planning |
| Above 95% | Overloaded — queues grow exponentially, lead times explode, errors increase | Immediate intervention needed |

The relationship between utilization and wait time is non-linear. Going from 80% to 90% utilization roughly doubles average wait time. Going from 90% to 95% doubles it again. This is why "running at 95% efficiency" sounds good but produces terrible outcomes.

## Little's Law

**WIP = Throughput × Cycle Time**

This is the fundamental relationship in any process:
- WIP (work in progress): how many items are in the system at any time
- Throughput: how many items complete per unit of time
- Cycle time: how long each item takes from start to finish

Practical use: if cycle time increases but throughput stays flat, WIP must be increasing — work is piling up somewhere. If you want to reduce cycle time without reducing throughput, you must reduce WIP (fewer things in progress at once).

## Buffer sizing

Buffers protect against variability. The more variable the demand or the process, the larger the buffer needed.

| Source of variability | Buffer type | Sizing logic |
|---|---|---|
| Demand spikes (seasonal, campaign-driven) | Capacity buffer — keep utilization below 85% | Size based on historical peak-to-average ratio |
| Process variability (rework, exceptions, complexity) | Time buffer — build slack into schedules | Size based on standard deviation of cycle time |
| Supply variability (staff absence, vendor delays) | Inventory or cross-training buffer | Size based on lead time to replace or reroute |

Rule: if you cannot quantify the variability, a 15-20% buffer on top of average demand is a reasonable starting point. If you can quantify it, use the peak-to-average ratio from the last 6-12 months.

## Capacity expansion triggers

| Signal | What it means | Response |
|---|---|---|
| Utilization above 85% for 3+ consecutive periods | Structural capacity gap, not a spike | Plan expansion: hire, automate, or outsource |
| Cycle time increasing while throughput is flat | Queue building — system is absorbing demand through delays | Identify the bottleneck; add capacity at the constraint |
| Quality metrics declining alongside rising volume | Team is cutting corners to keep up | Reduce load or add capacity before quality degrades further |
| Rework rate increasing | Hidden capacity loss — effective capacity is lower than it appears | Fix the root cause of rework before adding capacity |

## Demand forecasting for capacity

Capacity planning requires a demand forecast. Build it from:

1. **Baseline demand:** trailing 3-6 month average, adjusted for known trends.
2. **Planned demand changes:** campaigns, product launches, seasonal patterns, new customer onboarding.
3. **Variability range:** peak vs average ratio. If demand regularly spikes 2x above average, capacity must handle the spike, not the average.
4. **Growth trajectory:** if demand is growing 10% month-over-month, capacity that is adequate today will be insufficient in 3 months.

## Common mistakes

- Planning for average demand without accounting for variability — the system fails on spikes, not averages
- Treating high utilization as efficiency instead of a risk signal
- Adding capacity at a non-bottleneck step — this increases WIP at the bottleneck without improving throughput
- Ignoring rework as a capacity drain — if 20% of output requires rework, effective capacity is 80% of theoretical
- Hiring as the default response when the real constraint is a process bottleneck, tool limitation, or handoff delay
- Confusing busy with productive — high utilization of a step that adds no value is waste, not capacity usage

## Output standard

A capacity analysis should include: demand forecast with variability range, current capacity and utilization rate, the bottleneck step or role, buffer adequacy assessment, expansion trigger analysis, recommended action (add capacity, reduce demand, fix the bottleneck, or increase buffer), and the timeline before the constraint becomes critical.
