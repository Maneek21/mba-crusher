# Supply Chain Fundamentals

## Diagnostic principle

Process optimization inside a single facility is only half the picture. Most operational failures originate in the supply chain — the flow of materials, information, and money between suppliers, production, and customers. Diagnose the chain, not just the node.

## Supply chain structure

Upstream: raw materials → component suppliers → tier-1 suppliers
Internal: inbound logistics → production → inventory → outbound logistics
Downstream: distribution → channel partners → end customer

Map the full chain before optimizing any single stage. A local improvement that creates a bottleneck upstream or downstream is not an improvement.

## Bullwhip effect

Small demand fluctuations at the customer end amplify into large swings upstream. Causes: order batching, demand signal delays, price promotions causing forward-buying, and rationing during shortages.

Countermeasures: share point-of-sale data upstream, reduce order batching, stabilize pricing, shorten lead times, and use vendor-managed inventory where trust allows.

## Inventory strategy

| Strategy | When to use | Risk |
|---|---|---|
| Make-to-stock (MTS) | Predictable demand, standard products | Obsolescence, carrying cost |
| Make-to-order (MTO) | High customization, long shelf life tolerance | Longer lead times, capacity spikes |
| Assemble-to-order (ATO) | Modular products, moderate customization | Requires component forecasting |
| Engineer-to-order (ETO) | One-off or highly complex products | Project management risk, no buffer |

## Safety stock logic

Safety stock = buffer against demand variability and supply variability. Size it based on: demand forecast accuracy, supplier lead-time variability, and the service level target (how often you can afford to stock out). More safety stock reduces stockouts but increases carrying cost. The trade-off is explicit, not a judgment call to skip.

## Supplier relationship tiers

- Strategic partners: few, high-value, co-development, shared risk
- Preferred suppliers: reliable, competitive, managed actively
- Transactional suppliers: commodity, price-driven, easily substituted

Match the relationship model to the supply risk and value impact. Treating a strategic dependency as a transactional relationship is a common root cause of supply disruption.

## Total cost of ownership (TCO)

Unit price is not total cost. Include: shipping, tariffs, quality inspection, carrying cost, payment terms, supplier management overhead, and the cost of disruption. A cheaper unit price with longer lead times and higher defect rates may cost more.

## Common mistakes

- Optimizing for lowest unit cost without accounting for supply-chain risk
- Ignoring the bullwhip effect when running promotions or changing order patterns
- Carrying zero safety stock to reduce working capital, then absorbing emergency freight costs
- Treating all suppliers the same regardless of strategic importance

## Output standard

A supply chain analysis should include: the chain structure (upstream, internal, downstream), the identified weak point, the inventory and supplier strategy assessment, recommended actions with TCO impact, and escalation to Operations leadership for structural supplier or inventory policy changes.
