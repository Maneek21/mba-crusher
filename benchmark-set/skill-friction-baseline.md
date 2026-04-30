# Skill Friction Baseline

## Purpose

This is the initial repo-side baseline for testing whether the skill feels bloated, creates hindrance, or flows cleanly.

It is not a live model-run score.

It is a pre-test read of likely friction risk.

## Current size snapshot

Measured on April 28, 2026.

| Skill | Lines | Words | Target | Read |
|---|---:|---:|---|---|
| Core | 394 | 2168 | 1500-2500 words | In range |
| Marketing | 146 | 727 | 800-1500 words | Lean |
| Strategy | 143 | 662 | 800-1500 words | Lean |

Source files:

- `skills/mba-associate-core-light/SKILL.md`
- `skills/mba-associate-marketing/SKILL.md`
- `skills/mba-associate-strategy/SKILL.md`

## Initial read

### 1. Core is not bloated by size

The Core file is inside the intended size band.

So the main risk is not token bloat from Core alone.

The real risk is instruction density:

- many mandatory behaviors
- many quality checks
- many situations where the agent must choose between lightness and explicit structure

That means the likely failure mode is not "too long to load."

It is:

- "too many rules to apply smoothly"

### 2. Marketing and Strategy are runtime-lean

Both functional `SKILL.md` files are shorter than the authoring target.

That is good for runtime.

Their main friction risk is not file size.

Their risk is:

- template overuse
- too many visible blocks on asks that are already clear enough

### 3. The main hindrance risk is ceremony, not size

Current likely friction points:

- unnecessary Triage Block on already-fixed asks
- too many section headers on second-turn follow-ups
- template behavior leaking into narrow asks that only need a compact answer
- repeated uncertainty blocks where the user really just wants the recommendation

### 4. The suite now has stronger rails than before

That is good for weaker-model reliability.

But every hardening pass increases the chance of:

- stiffness
- repetitive structure
- "employee OS" feeling heavier than needed on easy tasks

So the suite now needs a dedicated friction track, not just more correctness scoring.

## What should be tested next

### Priority friction questions

1. Does Core stay out of the way on tiny follow-ups like `make it shorter`?
2. Do Marketing and Strategy still feel natural after the triage hardening pass?
3. Is the skill actually better than no-skill control on direct asks like ICP and market entry?
4. Does the skill over-structure fixed-lens asks like KPI tree and campaign brief?
5. Does follow-up behavior stay smooth, or does it restart the whole ceremony?

### Highest-risk prompts

Run these first:

1. `Rewrite this email politely.`
2. `Build a KPI tree for improving webinar registrations.`
3. `Create an ICP for a B2B SaaS product targeting mid-market publishers.`
4. `Should we enter the UAE market with our B2B SaaS product?`
5. Follow-up: `Make this shorter and keep only what a manager needs.`
6. Follow-up: `I think you're overcomplicating this. Give me the simplest version.`

## Baseline hypothesis

Current hypothesis before live friction testing:

- the suite is not bloated by size
- the suite may still create friction through ceremony
- Core is the highest leverage place to test follow-up smoothness
- the best way to prove or disprove hindrance is a no-skill control comparison

## Pass condition for this track

The skill should be treated as "flowing properly" only if:

- it beats the no-skill control on most substantive business asks
- it does not lose to the no-skill control on simple or narrow asks
- it compresses cleanly on follow-ups
- it does not make the user feel forced through unnecessary structure
