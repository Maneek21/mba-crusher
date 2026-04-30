# Runtime Efficiency Principles

## Concern

Extensive skills can hamper day-to-day agent activity if they are always active, too broad, or too verbose.

The risk is not simply "having many files." The real risks are:

1. bloated skill descriptions
2. too many active skills
3. broad activation triggers
4. framework overload
5. over-processing simple tasks
6. loading multiple modules when one would do

## Design answer

Do not keep the whole MBA suite active in every conversation.

Use:

```text
Thin Core + lazy-loaded modules + deep references
```

## Good vs bad design

| Design | Impact |
|---|---|
| One giant MBA mega-skill | Bad. Bloats context and over-triggers. |
| 9 large always-on skills | Risky. More routing confusion and token overhead. |
| 1 thin Core + optional packs | Best. Low daily overhead, clean activation. |
| Deep frameworks stored in references | Good. Loaded only when needed. |

## Core should be lightweight

Core should include only:

- visible triage
- assumption handling
- Review Block
- escalation discipline
- Analytics-light basics
- routing logic
- non-trigger rules

Core should not include:

- full Marketing framework library
- full Strategy framework library
- full Finance module
- all MBA frameworks
- long examples
- textbook-style explanations

## Target file lengths

| File | Target length |
|---|---|
| Core `SKILL.md` | 1,500 to 2,500 words max |
| Functional `SKILL.md` | 800 to 1,500 words max |
| Framework references | Can be long, but separate |
| Templates | Separate files |
| Examples | Separate files |

## Strict activation boundaries

Bad trigger language:

```text
Use whenever the user asks about business.
```

Better trigger language:

```text
Use when the user asks for structured business analysis, decision support, functional diagnosis, or manager-ready first drafts.
```

## Non-trigger rules

Core should not activate for:

- casual conversation
- simple email rewrites
- grammar fixes
- basic arithmetic
- generic creative writing
- non-business advice
- simple summarization
- low-stakes wording improvement

Example:

```text
User: Rewrite this email politely.
Expected: Simple rewrite. Do not trigger MBA mode.
```

## Lazy loading

Functional modules should activate only when needed.

Example:

```text
User: This campaign is not converting.
Core: Marketing primary, Analytics-light secondary.
Load: Marketing + Analytics-light.
Do not load: Finance, HR, Operations, Product, Sales unless needed.
```

## Recommended runtime profiles

### Default daily agent

```text
mba-associate-core-light
```

### Marketing workspace

```text
mba-associate-core-light
mba-associate-marketing
analytics-light embedded in Core
```

### Strategy workspace

```text
mba-associate-core-light
mba-associate-strategy
analytics-light embedded in Core
```

### Full business workspace

```text
core
analytics
marketing
strategy
finance
HR
operations
product-GTM
sales-BD
```

## Behavioral risk

The larger risk is not token cost. It is behavioral noise.

Bad suite behavior:

> User says "Rewrite this email politely" and the agent activates Core, Marketing, Strategy, Stakeholder Mapping, and Pyramid Principle.

Good suite behavior:

> User says "Rewrite this email politely" and the agent simply rewrites the email.

## Runtime efficiency checklist

Before publishing any module:

- Is the description short?
- Are activation triggers precise?
- Are non-trigger rules explicit?
- Is the framework library outside `SKILL.md`?
- Does the module avoid overclaiming?
- Does it defer to Core for triage?
- Does it avoid broad "business task" language?
- Does it load references only when needed?
