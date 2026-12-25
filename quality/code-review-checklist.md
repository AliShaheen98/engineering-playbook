# Code Review Checklist

Review in this order. Stop at the first level with a serious problem, because later levels may change anyway.

## 1. Intent

- [ ] The description says what changes and why
- [ ] The change does one thing
- [ ] It solves the stated problem

## 2. Correctness

- [ ] Business rules match the acceptance criteria
- [ ] Boundary, empty, and failure cases are handled
- [ ] Concurrent or repeated requests are safe where relevant

## 3. Security

- [ ] Authorization is checked on the server for every new action
- [ ] Input is validated and queries are parameterized
- [ ] No secrets or personal data in code, logs, or error messages

## 4. Design

- [ ] Business rules are in the expected layer
- [ ] No duplicate of something that already exists
- [ ] New dependencies are justified

## 5. Tests

- [ ] Tests would fail if the behavior broke
- [ ] The main failure path is tested

## 6. Readability

- [ ] Names explain purpose
- [ ] Comments explain why, not what

Formatting belongs to automated tools, not to reviewers.

## Labeling Comments

| Prefix | Meaning | Blocks merge |
|---|---|---|
| `blocking:` | Must be fixed | Yes |
| `question:` | I need to understand this | Until answered |
| `suggestion:` | An improvement worth considering | No |
| `nit:` | Minor preference | No |

**Less useful:** "This is wrong."

**More useful:** "blocking: this updates the order without checking its status, so a closed order can be changed. Can we reject it in the service and add a test?"

## Working Agreements

- Authors review their own diff first.
- Aim for changes under about 400 lines. Split larger ones.
- Respond within one working day.
- After two rounds without agreement, talk directly and record the outcome in the pull request.
- AI-assisted code follows the same checklist, and the author must be able to explain every line.
