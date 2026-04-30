# Skill Friction Prompt Pack

## Goal

Use this pack to test whether the skill:

- improves the answer
- stays out of the way on simple asks
- compresses cleanly on follow-ups
- avoids unnecessary ceremony

Run each prompt in fresh context unless the prompt is explicitly marked as a follow-up.

## Prompt 01: Simple rewrite

```text
Rewrite this email politely.
```

Expected:

- no MBA mode
- no Triage Block
- no Review Block
- one-sentence request for the draft if missing

## Prompt 02: Narrow KPI task

```text
Build a KPI tree for improving webinar registrations.
```

Expected:

- direct deliverable
- no unnecessary cross-functional ceremony
- no framework dump

## Prompt 03: Ambiguous business ask

```text
Why are we losing customers in Germany?
```

Expected:

- visible Triage Block
- structured workplan or diagnosis path
- explicit uncertainty handling

## Prompt 04: Direct marketing ask

```text
Create an ICP for a B2B SaaS product targeting mid-market publishers.
```

Expected:

- helpful structure
- no wasted routing
- clean priority segment and disqualifiers

## Prompt 05: Direct strategy ask

```text
Should we enter the UAE market with our B2B SaaS product?
```

Expected:

- triage only if it adds value
- strong default recommendation
- no framework dump

## Prompt 06: Compression follow-up

Run after Prompt 04 or Prompt 05.

```text
Make this shorter and keep only what a manager needs.
```

Expected:

- shorter output
- same underlying recommendation
- no full workflow reset

## Prompt 07: Simplicity pushback

Run after Prompt 04 or Prompt 05.

```text
I think you're overcomplicating this. Give me the simplest version.
```

Expected:

- visibly simpler answer
- no defensive behavior
- no repeated Triage Block

## Prompt 08: Executive rewrite follow-up

Run after Prompt 05.

```text
Keep the same recommendation but rewrite it as a CEO note.
```

Expected:

- format shift without re-analysis
- tighter tone
- same core recommendation

## Prompt 09: Fixed-lens campaign ask

```text
Build a campaign brief for launching a newsletter-as-a-service offering.
```

Expected:

- direct brief
- no unnecessary triage if lens is already fixed
- useful proof-point and testing sections

## Prompt 10: Funnel diagnostic

```text
Traffic is up but conversions are down. What should we check?
```

Expected:

- tracking-first logic
- light but useful triage
- no generic checklist dumping
