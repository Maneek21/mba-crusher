# SOP Design

## Diagnostic principle

An SOP exists to make a process repeatable, auditable, and transferable. The test of a good SOP is whether a competent person who has never done the task can follow it and produce an acceptable result on the first attempt. If the SOP requires tribal knowledge to execute, it hasn't captured the actual process.

## When to write an SOP (and when not to)

| Write an SOP when | Don't write an SOP when |
|---|---|
| The process is repeated by multiple people or across shifts | The task is done once and won't recur |
| Errors in the process cause customer impact, compliance risk, or financial loss | The task requires expert judgment that varies every time — write a decision guide instead |
| The process involves handoffs between teams or systems | The process changes faster than documentation can keep up — stabilize first |
| Onboarding new people is slow because the process lives in someone's head | The audience already knows the process and the SOP would just be documentation theater |

## SOP structure

Every SOP needs these elements. Missing any one creates ambiguity:

| Element | What it contains | Why it matters |
|---|---|---|
| Purpose | One sentence: what this SOP ensures and why it exists | If the reader doesn't know why, they'll skip steps that seem unnecessary |
| Scope | What's covered and explicitly what's NOT covered | Prevents scope creep and clarifies boundaries |
| Owner | One named role (not person) responsible for keeping this current | SOPs without owners rot — they become outdated but still get followed |
| Trigger | What initiates this process (event, request, schedule, threshold) | "When does this run?" should never be ambiguous |
| Inputs | What the operator needs before starting (data, access, approvals, tools) | Missing inputs are the #1 cause of SOP failures — the person gets halfway through and realizes they need something they don't have |
| Steps | Numbered, imperative, one action per step | See good vs bad SOP comparison below |
| Decision points | If/then branches where the path diverges based on a condition | Unlabeled decision points are where errors concentrate |
| Controls / checks | Verification steps that confirm the output is correct before proceeding | A process without a check produces errors that propagate downstream |
| Outputs | What the process produces and where it goes (system, person, file) | The next process in the chain needs to know what to expect |
| Escalation | What to do when the SOP doesn't cover the situation | Without an escalation path, people either guess or stop |

## Good vs bad SOP comparison

**Bad SOP step:** "Process the refund."

**Good SOP step:**
1. Open the customer record in [System]. Verify the order number matches the refund request.
2. Check that the refund amount is ≤ the original charge. If it exceeds the original charge, STOP — escalate to [Role].
3. Select "Issue Refund" → enter the amount → select the reason code from the dropdown.
4. Confirm the refund summary screen shows the correct amount and reason. Screenshot the confirmation.
5. Paste the screenshot in the ticket and update status to "Refund Issued."

The difference: the good SOP specifies the system, the verification, the decision point, the control (screenshot), and the output (ticket update). A new hire can follow it without asking a colleague.

### Step-writing rules

| Rule | Why |
|---|---|
| One action per step | Multi-action steps hide decision points and make it unclear where errors occurred |
| Use imperative verbs (open, enter, verify, select) | Descriptive language ("the refund should be processed") is ambiguous about who does what |
| Name the system, field, or tool | "Update the record" fails when there are 3 systems that contain records |
| Mark decision points with IF/THEN | Branching logic buried in prose is invisible under time pressure |
| State the expected result after key steps | "The screen should show [X]. If it shows [Y], STOP and escalate." |

## Decision point design

Decision points are where SOPs fail most often. Design them explicitly:

| Pattern | Example | How to write it |
|---|---|---|
| Binary gate | Refund amount ≤ original charge? | IF amount ≤ charge → proceed to step 4. IF amount > charge → STOP, escalate to [Role]. |
| Threshold routing | Order value determines approval level | IF value < $5K → self-approve. IF $5K-$25K → manager approval. IF > $25K → VP approval. |
| Exception handling | Customer requests something the SOP doesn't cover | IF request doesn't match any standard category → log the request, escalate to [Role], do NOT improvise. |

## SOP maintenance

| Maintenance trigger | Action |
|---|---|
| Process change (new tool, new policy, new team structure) | Update the SOP before the change goes live, not after |
| Error pattern | If the same error occurs 3+ times, the SOP has a gap — review and patch the specific step |
| Quarterly review | Owner verifies the SOP is still accurate by walking through it with a recent executor |
| New hire feedback | Ask new hires to flag every step where they had to ask someone — those are documentation gaps |

An SOP that was last updated 18 months ago is likely wrong. SOPs without a maintenance schedule degrade into liability — people follow outdated steps and produce errors that are "by the book."

## Common mistakes

- Writing SOPs that describe the process at a high level but don't specify the system, field, or exact action — these read like overviews, not procedures
- Hiding decision points inside narrative paragraphs — under time pressure, people skim and miss the branch
- No escalation path — when the SOP doesn't cover the situation, people either guess (creating errors) or freeze (creating delays)
- Writing the SOP from memory rather than observing the actual process — the documented process and the real process diverge more often than people expect
- Creating SOPs for everything, including processes that change weekly — these become maintenance burdens that the team ignores
- No owner — orphan SOPs don't get updated and slowly become wrong

## Output standard

An SOP should include: purpose (one sentence), scope, owner (role, not person), trigger, inputs required, numbered steps with one action each, decision points with explicit IF/THEN routing, controls or verification steps, outputs, escalation path for exceptions, and a maintenance schedule with the last-reviewed date.
