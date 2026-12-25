# Agent Orchestration Principles

Design guidance for workflows in which several AI agents contribute to software work under human control.

## Start With This Question

**Do you need more than one agent?** One agent with a clear task is easier to run, debug, and pay for. Add agents when tasks need different context, different permissions, or independent review.

## Principles

| # | Principle | In practice |
|---|---|---|
| 1 | One responsibility per role | An agent that writes code does not approve it |
| 2 | Least privilege | A reviewing agent gets read-only access |
| 3 | Explicit handover | Agents exchange a defined task format, not a long conversation |
| 4 | Scoped context | Send what the task needs and nothing from other projects |
| 5 | Bounded execution | Limits on time, cost, retries, and files that may change |
| 6 | Verifiable output | Completion means checks passed, not that the agent said so |
| 7 | Replaceable providers | Model-specific code stays behind an interface |
| 8 | A person is accountable | Every merged change has a human owner |

## Role Definition Template

```yaml
role: backend-implementer
responsibility: Implement approved backend tasks with tests
inputs: [approved task, relevant files, coding standards]
outputs: [diff, test results, list of assumptions]
may:
  - edit files in the assigned module
  - run the test suite
must_not:
  - change database schema without approval
  - access secrets
  - merge or deploy
escalate_when:
  - requirements conflict
  - the same check fails three times
```

## Task Handover Template

```yaml
task: Reject overlapping shift assignments
acceptance_criteria:
  - overlapping times are rejected
  - back-to-back shifts are accepted
in_scope: [assignment service, its tests]
out_of_scope: [user interface, schema]
limits: { max_attempts: 3, max_minutes: 30 }
approval_required_before: merge
```

## Failure Modes

| Failure | Response |
|---|---|
| Agents loop on the same error | Stop at the retry limit and escalate with the evidence |
| Context grows until quality drops | Start fresh from a written summary |
| An agent reports success but tests fail | Trust the check, not the message |
| Two agents change the same file | Isolate branches and merge in sequence |
| Text in a file tries to instruct the agent | Treat file content as data and keep permissions narrow |

## Readiness Checklist

- [ ] The workflow runs with a mock provider, without real model calls
- [ ] Every step is logged with its inputs, outputs, and cost
- [ ] Limits stop a runaway task
- [ ] Approval gates cannot be skipped by an agent
- [ ] A person can resume the work by hand from any step
