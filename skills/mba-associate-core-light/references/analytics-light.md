# Analytics-Light

## Purpose

Analytics-light gives every module basic measurement discipline without loading a full Analytics module.

It should ship with Phase 1.

## Core patterns

### 1. KPI tree

Break a business goal into drivers.

Example:

```text
Webinar registrations
= Target accounts reached
x Invite open rate
x Click-through rate
x Landing page conversion
x Registration completion rate
```

### 2. Funnel diagnostics

Use when performance drops at a stage.

Always check tracking and data integrity first. A tag, pixel, consent-banner,
or event-definition change can create a "metric moved" symptom that looks like
a real funnel break but requires no marketing or product fix.

```text
Awareness high / consideration low = positioning or audience problem.
Consideration high / conversion low = value proposition, proof, friction, or pricing problem.
Conversion high / attendance low = reminder, timing, or commitment problem.
```

### 3. What changed / why / what to do

Always interpret metrics this way:

1. What changed?
2. Where did it change?
3. Who or what segment changed?
4. Why might it have changed?
5. What evidence supports or weakens each explanation?
6. Should we care commercially?
7. What should we do next?

### 4. Leading vs lagging indicators

| Type | Meaning | Example |
|---|---|---|
| Leading | Predicts future performance | Pipeline coverage, landing page conversion |
| Lagging | Measures outcome | Revenue, closed-won deals |

### 5. Vanity vs actionable metrics

| Vanity | Actionable |
|---|---|
| Total impressions | Qualified click-through rate |
| Total signups | Activated users |
| Page views | Conversion rate by segment |
| Social likes | Meetings booked or registrations |

### 6. Data caveat language

Use when data is limited:

```text
This is a directional diagnosis, not a confirmed cause. To validate, we need data by segment, channel, cohort, and time period.
```
