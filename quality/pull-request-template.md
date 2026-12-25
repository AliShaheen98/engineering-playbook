# Pull Request Template

Copy the block below into `.github/pull_request_template.md` in your repository.

```markdown
## What and Why
<!-- The problem and the change, in two or three sentences. Link the work item. -->

## How to Verify
1.
2.

## Risk
- [ ] Changes authentication, permissions, or personal data
- [ ] Changes the database schema
- [ ] Changes a public API
- [ ] None of the above

Rollback plan:

## Checks
- [ ] Acceptance criteria met
- [ ] Tests added or updated
- [ ] I reviewed my own diff
- [ ] No secrets or personal data included
- [ ] Documentation updated, or not needed

## AI Assistance
- [ ] AI tools contributed to this change, and I understand and have verified the result

## Screenshots
<!-- For visible changes. Use test data only. -->
```

## Example of a Good Description

> **What and why.** Supervisors could assign a worker to two overlapping shifts, which later produced incorrect attendance. The assignment service now rejects overlaps and returns the conflicting shift.
>
> **How to verify.** Assign a worker from 16:00 to 22:00, then try 20:00 to 23:00 on the same day. The second request should be rejected with the first shift shown.
>
> **Risk.** No schema change. Rollback is a normal revert.

## Rules of Use

- A reviewer should understand the change without asking the author.
- If the "What" section needs the word "also", consider splitting the pull request.
- Leave a risk box unticked only after checking.
