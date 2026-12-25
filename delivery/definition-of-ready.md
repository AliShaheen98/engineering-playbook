# Definition of Ready

A work item enters development only when it meets this standard. The purpose is to prevent expensive guessing, not to add paperwork.

## Checklist

- [ ] **Outcome:** states who benefits and what changes for them
- [ ] **Acceptance criteria:** written and testable ([guide](acceptance-criteria.md))
- [ ] **Business rules:** include at least one worked example
- [ ] **Design:** screens or API contract available where relevant
- [ ] **Dependencies:** identified, with an owner for each
- [ ] **Data and access:** who can see and change this is known
- [ ] **Size:** can be completed and reviewed within a few days
- [ ] **Open questions:** none that would change the implementation

## Example

| Not ready | Ready |
|---|---|
| "Add discounts" | "A manager can apply a percentage discount from 1 to 30 to an open order. The discount is recorded with the manager's name. Closed orders cannot be changed." |

## When Something Is Not Ready

| Situation | Action |
|---|---|
| A small detail is missing | Ask, record the answer in the item, continue |
| A rule is unclear | Return it to discovery with a specific question |
| The approach is unknown | Create a time-boxed investigation with a written output |
| It is urgent anyway | Start, but write down the assumption and who accepted the risk |
