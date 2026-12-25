# Engineering Playbook

Practical standards I use to take software from an unclear request to a reliable release. Every document is a checklist, template, or decision guide that can be used directly.

**Ali Shaheen** · Technical Lead & Solutions Engineer · [Profile](https://github.com/AliShaheen98) · [Case studies](https://github.com/AliShaheen98/engineering-case-studies) · [LinkedIn](https://www.linkedin.com/in/alishaheen98/)

> This is my personal public playbook. It is not an official policy of my employer or any client, and all examples are generic.

## How It Fits Together

```mermaid
flowchart LR
    D[Discover] --> R[Ready]
    R --> A[Architect]
    A --> B[Build]
    B --> V[Review and test]
    V --> S[Secure and release]
    S --> D
```

## Contents

### Architecture

- [Architecture principles](architecture/architecture-principles.md): test questions and a design review checklist
- [Technology selection](architecture/technology-selection.md): process, scoring matrix, worked example
- [ADR template](architecture/adr-template.md): decision record template with an example

### Delivery

- [Requirements discovery](delivery/requirements-discovery.md): questions that work and what discovery should produce
- [Definition of Ready](delivery/definition-of-ready.md): when work may start
- [Definition of Done](delivery/definition-of-done.md): when work is finished
- [Acceptance criteria](delivery/acceptance-criteria.md): formats, weak and strong examples

### Quality

- [Code review checklist](quality/code-review-checklist.md): review order and comment labels
- [Testing strategy](quality/testing-strategy.md): where to invest and what to test first
- [Pull request template](quality/pull-request-template.md): ready to copy

### Security

- [Secure delivery checklist](security/secure-delivery-checklist.md): baseline for web and mobile products

### Leadership

- [Technical mentoring](leadership/technical-mentoring.md): matching support to the task, feedback, first 30 days
- [Engineering decision-making](leadership/engineering-decision-making.md): deciding at the right speed

### Applied AI

- [Human in the loop](applied-ai/human-in-the-loop.md): which actions need approval
- [Agent orchestration principles](applied-ai/agent-orchestration-principles.md): roles, limits, handover templates
- [AI-assisted engineering governance](applied-ai/ai-assisted-engineering-governance.md): team rules and review checks

## Start Here

| Situation | Read |
|---|---|
| A new client project | [Requirements discovery](delivery/requirements-discovery.md) |
| Taking over a team | [Definition of Done](delivery/definition-of-done.md), then [Code review checklist](quality/code-review-checklist.md) |
| Choosing a stack | [Technology selection](architecture/technology-selection.md) |
| Preparing a release | [Secure delivery checklist](security/secure-delivery-checklist.md) |
| Introducing AI coding tools | [Governance](applied-ai/ai-assisted-engineering-governance.md) |

## Planned Reference Implementations

> **Status: planned.** None of the projects below is published yet. Each repository will appear only when it is runnable, documented, and tested.

| Project | Purpose | Target capabilities |
|---|---|---|
| **ai-agent-orchestration** | Human-governed multi-agent workflow | Agent roles, approval workflow, task delegation, execution boundaries, provider abstraction, monitoring, context management, safe mock-provider mode, automated tests |
| **enterprise-saas-reference** | Multi-tenant SaaS foundation | React, TypeScript, Node.js, PostgreSQL, tenant isolation, RBAC, authentication, audit logging, REST APIs, automated tests, Docker, CI |
| **workforce-management-demo** | Business rules in practice | Shift scheduling, attendance, conflict detection, payroll calculation, API documentation, automated tests |
| **mobile-architecture-reference** | Maintainable mobile application | Flutter or SwiftUI, Clean Architecture, repository pattern, dependency injection, API integration, state management, error handling, unit and integration tests |

## Using This Playbook

Adapt it to the size of your team and the cost of failure. A two-person project does not need every checklist, and a regulated product needs more than this.
