# Testing Strategy

Test in proportion to the cost of failure. Coverage percentage shows what was executed, not what was verified.

## Where to Invest

| Level | Best for | Relative volume |
|---|---|---|
| Unit | Business rules, calculations, state changes | Many |
| Integration | API, database, permissions, and service boundaries | Moderate |
| End-to-end | A few journeys the business cannot lose | Few |
| Exploratory | New features, unusual paths, usability | Every significant release |

## Risk Matrix

| | Low likelihood of failure | High likelihood of failure |
|---|---|---|
| **High impact** | Integration tests and monitoring | Thorough tests at several levels |
| **Low impact** | Light or no automation | Unit tests |

Money, permissions, and data loss are always high impact.

## What to Test First

1. Authorization: a user cannot reach another user's or tenant's data
2. Calculations that affect payment
3. Rules that prevent invalid states, such as overlapping schedules
4. Integrations that can fail or respond slowly
5. Every bug that reached users, as a regression test

## Example: One Rule, Two Levels

*Rule: a worker cannot hold overlapping shifts.*

| Level | Test |
|---|---|
| Unit | 16:00 to 22:00 and 20:00 to 23:00 overlap |
| Unit | 16:00 to 20:00 and 20:00 to 23:00 do not overlap |
| Integration | Two simultaneous requests for the same worker result in only one assignment |

## Keeping the Suite Useful

- A flaky test is fixed or removed within a week.
- Tests create their own data and do not depend on order.
- Never use production personal data in tests.
- The fast suite runs on every pull request and blocks merging when it fails.

## Pre-Release Questions

- [ ] What is the worst thing this release could break?
- [ ] Which test would catch it?
- [ ] If no test would, who is checking it by hand?
