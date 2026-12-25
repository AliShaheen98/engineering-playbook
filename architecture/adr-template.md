# Architecture Decision Record Template

Copy the template into `docs/adr/NNNN-short-title.md`. Write one record per decision and keep it to about a page. Do not edit an accepted record to change its meaning. Supersede it with a new one.

---

```markdown
# ADR-NNNN: Short decision title

- Date: YYYY-MM-DD
- Deciders: names or roles

## Context
What is happening, which requirement or constraint forces a decision,
and what happens if we do nothing.

## Decision
We will ...

## Alternatives Considered
| Option | Why it was not chosen |
|---|---|
| | |

## Trade-offs
What we gain, and what we knowingly give up.

## Consequences
What becomes easier, what becomes harder, and what follow-up work exists.

## Security Implications
New data, access paths, secrets, or dependencies, and how they are controlled.
Write "None identified" only after checking.

## Validation
How we will know this was right: a test, a measurement, or a review date.

## Review Status
Proposed | Accepted | Superseded by ADR-NNNN | Rejected
Next review: YYYY-MM-DD
```

---

## Example

**ADR-0007: Enforce tenant scope in the data access layer**

**Context.** The platform serves several organizations from one database. Tenant filters are currently written by hand in each query.

**Decision.** We will apply the tenant filter in a shared data access layer that takes the tenant from the authenticated session.

**Alternatives Considered**

| Option | Why it was not chosen |
|---|---|
| Keep manual filters | One missed filter exposes another organization's data |
| One database per tenant | Stronger isolation, but more operational work than current needs justify |

**Trade-offs.** We gain consistency and lose some freedom when writing custom queries.

**Consequences.** Existing queries must be migrated. Reports that cross tenants need a separate, restricted path.

**Security Implications.** Reduces the risk of cross-tenant access. The shared layer becomes security-critical and needs senior review on every change.

**Validation.** Automated tests attempt cross-tenant reads and writes on every endpoint and must fail to access data.

**Review Status.** Accepted. Review when a customer requires dedicated storage.
