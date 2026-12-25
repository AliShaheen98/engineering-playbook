# Human in the Loop

Where people must stay in control when AI tools take part in engineering work, and how to keep that control meaningful.

## Choosing the Level of Control

Ask two questions: **can this be undone?** and **who is affected if it is wrong?**

| Action | Control |
|---|---|
| Read code, search, summarize | No approval needed |
| Edit files on a working branch | Review before merge |
| Run tests in an isolated environment | No approval needed |
| Install or upgrade a dependency | Approve before the action |
| Change a schema, permission, or secret | Approve before the action, second reviewer |
| Deploy, delete data, or contact a customer | Performed or directly authorized by a person |

## A Good Approval Request

The reviewer should be able to decide without searching for context:

```markdown
**Action:** Add an index to the orders table
**Reason:** The order list query scans the full table
**Affects:** Staging database only
**Can it be undone:** Yes, by dropping the index
**Evidence:** Query plan before and after (attached)
**If rejected:** The page stays slow, no other effect
```

## Avoiding Rubber-Stamp Approval

| Symptom | Fix |
|---|---|
| Everything needs approval | Remove gates from reversible actions |
| Approvals take two seconds | Send smaller changes with clearer evidence |
| The reviewer trusts the AI's own summary | Review the actual diff and test output |
| Nobody ever rejects anything | Sample approved work and check it again |

## Checklist

- [ ] Every irreversible action has a named human approver
- [ ] Approval happens before the action, not after
- [ ] Rejection is easy and leads somewhere useful
- [ ] Approvals and rejections are recorded
- [ ] A person can stop the workflow at any time
