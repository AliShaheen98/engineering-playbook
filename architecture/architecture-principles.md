# Architecture Principles

Use these when starting a design or reviewing one. Each principle has a test question. If the team cannot answer it, the design is not ready.

| # | Principle | Test question |
|---|---|---|
| 1 | Requirements justify structure | Which requirement does this component exist for? |
| 2 | Start with the simplest design that meets known needs | What breaks if we remove this layer? |
| 3 | Keep business rules in one place | Where would a new developer look for this rule? |
| 4 | Make boundaries explicit | What does each side promise the other? |
| 5 | Design for failure | What does the user see when this dependency is down? |
| 6 | Secure by default | Who can call this, and what happens if they should not? |
| 7 | Prefer reversible decisions | How expensive is it to change our mind in six months? |

## Choosing a Structure

| Situation | Reasonable default |
|---|---|
| One team, one product, evolving domain | Modular monolith |
| Parts with clearly different scaling or release needs | Separate only those parts |
| Several organizations sharing one platform | Shared application with strict tenant scoping |
| Short-lived internal tool | Smallest stack the team already knows |

Distribution is a cost. Pay for it when a specific requirement demands it.

## Design Review Checklist

- [ ] The problem and its users are described in plain language
- [ ] Non-functional requirements are written down (security, availability, data retention, performance)
- [ ] Data ownership is clear for every entity
- [ ] External dependencies are listed with their failure behavior
- [ ] Authentication and authorization points are marked
- [ ] The riskiest assumption is named, with a plan to test it
- [ ] Significant decisions are recorded using the [ADR template](adr-template.md)

## Warning Signs

- A component is justified by what it might be needed for later.
- Two services must always be deployed together.
- The diagram has no failure paths.
- Nobody can say which system owns a piece of data.
