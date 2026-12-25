# Acceptance Criteria

Criteria are the agreement between the person who asks and the person who builds. Write them before implementation.

## Format

Use whichever is clearer.

**Scenario format**, for behavior with conditions:

```gherkin
Given a worker is already assigned to a shift from 16:00 to 22:00
When a supervisor assigns them to another shift from 20:00 to 23:00 on the same day
Then the assignment is rejected
And the supervisor sees which existing shift conflicts
```

**Rule list**, for simple constraints:

- The daily wage accepts values from 0 up to the configured maximum.
- Only managers can edit a wage after attendance is confirmed.

## Weak and Strong Criteria

| Weak | Strong |
|---|---|
| The page loads fast | Search results appear within 2 seconds for a list of 10,000 records |
| Invalid input is handled | An empty phone number shows "Enter a phone number" and keeps the other fields |
| Admins can manage users | An admin can create, deactivate, and reactivate users, but cannot delete them |

## Coverage Checklist

- [ ] The normal path
- [ ] Boundary values: zero, one, maximum, one over the maximum
- [ ] Empty, missing, and duplicate data
- [ ] A user without permission
- [ ] Failure of a dependency
- [ ] Two people acting at the same time, where it matters

## Calculation Rules Need Worked Examples

Agree on numbers with the customer before writing code.

| Hours worked | Daily wage | Late deduction | Expected pay |
|---:|---:|---:|---:|
| 8 | 100 | 0 | 100 |
| 8 | 100 | 10 | 90 |
| 0 (absent) | 100 | 0 | 0 |

These rows can become automated tests directly.
