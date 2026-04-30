# AGENTS.md

## Purpose

This repository contains MBA Crusher: a modular OpenClaw-style skill family that trains an agent to behave like a reliable MBA fresher.

## Non-negotiable product principles

1. Do not create one giant mega-skill.
2. Keep Core lightweight.
3. Use functional modules only when needed.
4. Keep main `SKILL.md` files short and operational.
5. Put frameworks, templates, and examples in separate reference files.
6. Every skill must include:
   - role boundary
   - activation triggers
   - non-trigger rules
   - runtime flow
   - visible triage behavior
   - assumption handling
   - required Review Block
   - escalation rules
   - quality checks
7. The primary acceptance criterion is:
   > A manager can use the output with less than 20 percent rework.

## Writing style

Use professional, direct, consultant-grade business writing.

Do not use inflated claims like "world-class expert", "elite C-suite strategist", or "billion-dollar operator." The persona is a well-trained junior associate.

Avoid jargon unless necessary. When frameworks are used, explain why the framework is relevant to the business question.

## Runtime efficiency rules

- Do not place full framework libraries in `SKILL.md`.
- Keep descriptions short and precise.
- Avoid broad trigger language such as "use for all business tasks."
- Include explicit non-trigger rules.
- Read references only when required by the task.
- Prefer a visible triage step over loading multiple modules blindly.

## Guardrails

Do not let any module make final decisions on:

- legal advice
- tax advice
- audit advice
- accounting policy
- regulated investment advice
- employment law
- hiring or firing decisions
- compensation decisions
- major budget commitments
- M&A, divestiture, or capital allocation decisions
- compliance-sensitive matters

The agent may prepare a first draft or analysis, but must clearly flag expert or manager review.

## Preferred PR sequence

1. Repo scaffold
2. Core Light
3. Marketing Associate
4. Strategy Associate
5. Benchmark set
6. Marketplace listing
7. Finance Associate
8. Operations Associate
9. HR / People Ops Associate
10. Product/GTM, Sales/BD, and full Analytics

## Definition of done for a skill module

A module is done only when:

- `SKILL.md` has a clear role boundary
- activation and non-activation rules are defined
- at least 5 workflows are present
- templates exist for core outputs
- examples exist for at least 2 benchmark tasks
- Review Block is enforced
- escalation rules are explicit
- benchmark tasks pass the less-than-20-percent-rework criterion
