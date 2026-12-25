# AI-Assisted Engineering Governance

A lightweight policy a small team can adopt and adapt. It assumes AI tools are useful and that engineers remain responsible for the result.

## Team Rules

1. **You own what you submit.** "The AI wrote it" is not an explanation.
2. **You can explain every line.** If not, it is not ready for review.
3. **The same standards apply.** Tests, review, and security checks do not change.
4. **Only approved tools see company or client code.**
5. **Contribution is disclosed** when AI produced a significant part of a change.

## What May Be Shared With an AI Tool

| Data | Default |
|---|---|
| Public code and documentation | Allowed |
| Internal source code | Only approved tools with suitable data terms |
| Client code | Only when the contract or client permits it |
| Personal data | No. Use synthetic data |
| Secrets and credentials | Never |

## Where AI Helps, and Where to Slow Down

| Usually a good fit | Needs extra care |
|---|---|
| Test scaffolding and edge-case ideas | Authentication and authorization |
| Explaining unfamiliar code | Payment and payroll calculations |
| Mechanical refactoring with test coverage | Concurrency |
| Documentation drafts | Database migrations |
| First-pass review comments | Unfamiliar libraries, which may not exist |

## Reviewing AI-Generated Changes

- [ ] It solves the actual requirement, not a similar one
- [ ] Every dependency exists, is maintained, and has an acceptable license
- [ ] APIs are used as documented for the installed version
- [ ] Tests check behavior and were not weakened to pass
- [ ] Nothing outside the requested scope was changed
- [ ] Error handling is real and does not hide failures
- [ ] Authorization is present on new endpoints

## Measuring Value Honestly

Track a few signals and compare them with your own baseline:

- Time from start to merged, for similar kinds of work
- Defects found after merge
- Rework within two weeks
- Reviewer time

Lines of code and number of prompts are not measures of value.

## If Something Goes Wrong

1. Contain it: revert or disable.
2. Rotate any exposed secret and inform the owner.
3. Find which check should have caught it.
4. Improve that check rather than blaming the tool or the person.
