# V2.1 Changelog

## Why V2.1 exists

V2.0 established the product vision and architecture. V2.1 incorporates six key product-level corrections:

1. Routing logic must handle ambiguity, not just keywords.
2. The 72/80 score target is arbitrary unless calibrated.
3. Manager review notes must be a fixed structured block.
4. Marketplace packaging needs pricing and adoption logic.
5. Guardrails must live in runtime `SKILL.md`, not only in the vision doc.
6. Analytics-light should ship in Phase 1.

## Changes made

### 1. Visible triage added

Routing is no longer silent.

The agent now states:

- primary interpretation
- secondary lenses
- decision type
- output to be produced
- key ambiguity
- redirect option

### 2. Acceptance criterion updated

Primary acceptance criterion:

> A manager can use the output with less than 20 percent rework.

The /80 rubric remains a diagnostic tool.

### 3. Review Block standardized

Every substantive output ends with:

```text
REVIEW BLOCK
1. Decision needed
2. Key assumptions
3. Confidence level
4. Risks or watchouts
5. Escalation needed
6. Next action
```

### 4. Pricing logic added

Core should likely be free. Functional packs and vertical variants create monetization opportunities.

### 5. Runtime guardrails added

Each `SKILL.md` begins with a scope boundary.

Example:

```text
You are a junior marketing associate. You do not write final legal advertising claims, make budget commitments, fabricate proof points, or guarantee campaign performance.
```

### 6. Analytics-light moved to Phase 1

Analytics-light includes:

- KPI tree
- funnel diagnostics
- what changed / why / what to do
- leading vs lagging indicators
- vanity vs actionable metrics
- data caveat language
