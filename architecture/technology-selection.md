# Technology Selection

A short process for choosing a framework, database, platform, or vendor and being able to defend the choice.

## Process

1. **State the need** in one sentence, without naming a technology.
2. **List hard constraints:** budget, deadline, hosting rules, compliance, existing systems.
3. **Shortlist two or three options.** Include the option of using what you already have.
4. **Score them** with the matrix below.
5. **Test the biggest risk** with a time-boxed prototype.
6. **Record the decision** as an [ADR](adr-template.md).

## Scoring Matrix

Score each option from 1 (poor) to 5 (strong). Set the weights before scoring, not after.

| Criterion | Weight | Option A | Option B |
|---|---:|---:|---:|
| Fit to the actual requirement | 5 | | |
| Team experience | 4 | | |
| Security and maintenance record | 4 | | |
| Operating cost and effort | 3 | | |
| Hiring and handover | 3 | | |
| Exit cost | 2 | | |

The matrix structures the conversation. It does not make the decision.

## Worked Example

> **Need:** store orders, customers, and payments with reliable reporting.

| Option | Strength | Concern |
|---|---|---|
| Relational database | Strong consistency, natural fit for related records | Schema migrations need care |
| Document database | Flexible structure, fast to start | Reporting across related records becomes application work |

**Decision:** relational. The data is highly related and reporting is a stated requirement. Flexibility is not.

## Stop Conditions

Pause the selection when:

- The only argument is popularity.
- Nobody on the team has used it and the deadline is fixed.
- The license or pricing model is not understood.
- There is no answer to "how do we leave?"
