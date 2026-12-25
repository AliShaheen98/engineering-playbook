# Engineering Decision-Making

How to decide at the right speed, with the right people, and without reopening the same question every month.

## Classify the Decision First

| Type | Signs | How to decide |
|---|---|---|
| Easily reversed | Can be undone in a day or two | The person doing the work decides |
| Costly to reverse | Affects several people or weeks of work | Short written proposal, one round of feedback, one named decider |
| Hard to reverse | Data model, security model, vendor contract, public API | Written alternatives, a test of the main risk, an [ADR](../architecture/adr-template.md) |

Most slow teams treat the first type like the third. Most expensive mistakes come from treating the third type like the first.

## One-Page Proposal

```markdown
**Decision needed:**
**By when, and what happens if we wait:**
**Decider:**
**Options:** (at least two, including "do nothing")
**Recommendation and main reason:**
**What we give up:**
**What would change my mind:**
```

## Resolving Disagreement

1. Restate the other position until its owner agrees you have it right.
2. Find out whether you disagree about **facts**, **priorities**, or **risk**.
3. Facts: run a small test. Priorities: ask the business owner. Risk: decide who carries it.
4. The decider decides, and the reason is written down.
5. Everyone supports the decision until new information appears.

## Speaking With Non-Technical Stakeholders

| Instead of | Say |
|---|---|
| "We have technical debt in the order module" | "Each change to orders now takes about a week. Two weeks of cleanup would bring that down." |
| "We need to refactor" | "This lowers the chance of an incorrect invoice." |
| "That is impossible" | "Not by that date. By then we can deliver A and B, or we can move the date." |

Only use numbers you can support.

## Looking Back

Review important decisions after about three months:

- [ ] Did the expected benefit appear?
- [ ] Which assumption was wrong?
- [ ] Would we decide the same with the same information?

Judge the quality of the decision separately from the luck of the outcome.
